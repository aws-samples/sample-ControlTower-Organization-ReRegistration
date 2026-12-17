# ControlTower Organization Re-Registration Automation

![AWS](https://img.shields.io/badge/AWS-Control%20Tower-blue)
![IaC](https://img.shields.io/badge/IaC-CloudFormation-orange)
![Architecture](https://img.shields.io/badge/Architecture-Event--Driven-green)
![Scale](https://img.shields.io/badge/Scale-Enterprise-red)
![Version](https://img.shields.io/badge/Version-4.1-blue)

> **Disclaimer:** Code is provided as-is to demonstrate a concept or workflow for AWS customers. You are responsible for ensuring it meets your requirements and for thoroughly reviewing and testing it in a sandbox environment before deploying to production.

> This project implements a scalable, event-driven automation framework to re-register AWS Control Tower environments regardless of the status of Accounts Or Organizational Units. It automates Organizational Unit re-registration and account updates using lifecycle events, EventBridge, and Lambda, ensuring consistent baseline and control enforcement across large multi-account organizations while minimizing manual operational overhead
---

> **Deploying for the first time?** See the [OU Engine Deployment and Operations Guide](OU-Engine-Deployment-Guide.md) for a prescriptive, console-based walkthrough with recommended parameter values. This README covers the architecture and the full configuration surface.

## Table of Contents

* [OU Engine Deployment and Operations Guide](OU-Engine-Deployment-Guide.md)
* [Overview](#overview)
  * [Understanding the Mixed Governance Problem](#understanding-the-mixed-governance-problem)
  * [Understanding the issue at scale](#why-this-becomes-challenging-at-scale)
  * [The Automation Strategy](#the-automation-strategy)
  * [ResetEnabledBaseline behavior](#resetenabledbaseline-behavior)
  * [Console vs API Behavior](#console-vs-api-behavior)
* [Prerequisites](#prerequisites)
* [Architecture-Overview](#architecture-overview)
  * [Services](#services)
  * [Architecture](#architecture)
    * [Organizational Unit](#organizational-units)
      * [Organizational Units Engine Behavior Deep-Dive](#organizational-units-engine-deployment-behavior-deep-dive)
      * [Organizational Units Engine Deployment Configuration](#ou-engine-deployment-configuration)
    * [Accounts](#accounts)
      * [Accounts Engine Behavior Deep-Dive](#accounts-engine-deployment-behavior-deep-dive)
      * [Accounts Engine Deployment Configuration](#accounts-engine-deployment-configuration)
    * [Closed Account Sentinel](#closed-account-sentinel)
      * [Closed Account Sentinel Deployment Configuration](#closed-account-sentinel-deployment-configuration)
      * [Closed Account Sentinel Modes](#cas-parameter-4)
         * [Scanning Mode](#scanning-mode)
         * [SC ( service catalog ) clean up mode](#sc-clean-up-mode)
* [FAQs](#faqs)
* [Cleanup](#cleanup)
* [Tenets](#tenets)
* [Revisions](#revisions)
* [Notices](#notices)
* [Authors](#authors)
* [Security](#security)
* [License](#license)

---

# Overview

## Automating OU Re-Registration to Address Mixed Governance in AWS Control Tower

Updating your Control Tower landing zone should be a routine operation. However, when issues arise afterward, especially in large organizations, the experience can quickly become frustrating.

One of the most common side effects of modifying landing zone Region settings, whether adding or removing Regions, is the introduction of **Mixed Governance** across Organizational Units where additional controls are enabled.

Let’s walk through why this happens, why it becomes operationally challenging at scale, and how we can automate the remediation process safely and effectively.

---

## Understanding the Mixed Governance Problem

When you update your landing zone and modify Region settings:

* The OU configuration is updated.
* The child accounts under those OUs do not automatically receive the same update.

This creates configuration drift between:

* The OU baseline
* The enrolled accounts

That discrepancy is what results in **Mixed Governance**.

The [documented resolution](https://docs.aws.amazon.com/controltower/latest/userguide/mixed-governance.html) is simple:

> Re-register the OU to repair mixed governance by resetting regional controls.

Re-registering forces Control Tower to synchronize the OU and all of its child accounts.

---

## Why This Becomes Challenging at Scale

In smaller environments, this is straightforward.

In larger organizations with:

* Hundreds of Organizational Units
* Thousands of accounts

It becomes significantly more complex.

Only one Organizational Unit can be re-registered at a time, which makes the process operationally challenging in large environments.

Additionally, Control Tower does not allow controls to be enabled while an Organizational Unit is in a state of Mixed Governance. This limitation can introduce compliance concerns, especially when new controls must be deployed quickly to meet governance or regulatory requirements.

You can imagine the operational overhead after each landing zone update if every OU must be manually re-registered one by one.

Clearly, automation becomes not just helpful, but necessary.

---

<a id="automation-strategy"></a>

# The Automation Strategy

To address this, the solution helps automate the re-registration process.

The [Article](https://docs.aws.amazon.com/controltower/latest/userguide/walkthrough-baseline-steps.html) does an excellent job explaining how to re-register OUs using APIs. We build on that foundation and extend it into a fully automated, event-driven solution that updates all Control Tower managed accounts.

However, there is an important detail that is often overlooked.

---

## ResetEnabledBaseline behavior

When `ResetEnabledBaseline` executes, it handles **baseline updates only**. It does not reset or re-apply optional controls that may already be enabled on the Organizational Unit.

This distinction is critical.

---

## Understanding the Difference Between Baselines and Controls

Now that we know `ResetEnabledBaseline` only addresses the baseline, let’s examine why that matters.

For greenfield organizations, this may not introduce issues. If no optional regional controls have been enabled, resetting the baseline is usually sufficient.

However, in brownfield environments where multiple optional regional controls are already enabled, resetting the baseline alone can reintroduce Mixed Governance. This happens because:

* Baselines are reset.
* Optional controls are not reset.
* Account-level configurations may remain inconsistent.

This is one of the most common causes of persistent Mixed Governance after API-driven automation.

---

## Console vs API Behavior

| Action                | Console | API |
| --------------------- | ------- | --- |
| Baseline Update       | ✅       | ✅   |
| Control Re-evaluation | ✅       | ❌   |

This solution bridges that gap using automation.


When you re-register an Organizational Unit through the **Control Tower console**, both:

* Baseline updates
* Control re-evaluations

are handled automatically.

When using APIs, the behavior is different. Baseline and control operations are distinct, and `ResetEnabledBaseline` does not cover both.

As mentioned earlier, our goal is to build a fully automated end-to-end solution that ensures the entire organization is properly updated following a landing zone change.

![Important](https://img.shields.io/badge/IMPORTANT-Automation%20Behavior-red?style=for-the-badge&logo=github)

> ## Organizational Unit Engine V4.0 supports resetting optional controls first and then invoking `ResetEnabledBaseline`. This effectively simulates the same process performed through the Control Tower console, but in a fully automated manner. If optional controls are enabled, using only Organizational Unit Engine V4.0 is sufficient.

---

# Prerequisites

Before deploying this solution, ensure:

1. A functional Control Tower environment.
2. **All accounts must** be in a non-error state to ensure a smooth automation workflow. Please refer to **[FAQs](#faqs-7)** if you would like to exclude specific OUs or accounts from the automation.
3. Sufficient permissions to deploy the CloudFormation stack and all associated resources.
4. Sufficient permissions to create the IAM roles defined in the template.

---

# Architecture-Overview

## Services

The solution utilizes:

* Control Tower [Lifecycle Events](https://docs.aws.amazon.com/controltower/latest/userguide/lifecycle-events.html)
* Amazon EventBridge
* AWS Lambda
* AWS Organizations
* AWS Service Catalog
* CloudWatch Logs
* IAM
* CloudFormation

---

## Architecture
### Organizational Units
Let’s take a look at the organizational unit Automation workflow. The diagram below illustrates the components that we will deep-dive into.
![alt text](Images/CT-Org-ReReg-OU.png)

---

  ## Organizational Units Engine Deployment Behavior Deep-Dive
  
  ![Important](https://img.shields.io/badge/IMPORTANT-READ%20CAREFULLY-red?style=for-the-badge&logo=github)

> ## **Organizational Unit Engine starting from V4.0 supports resetting optional controls and invoking `ResetEnabledBaseline`.**
> ### **If optional controls are enabled, using only Organizational Unit Engine >=V4.0 is sufficient. The following explains the automation flow.**
1. If the enabled baseline is incompatible and `AutoUpdateBaseLine` is set to `true`:

   * The automation starts `UpdateEnabledBaseline` first.
   * The automation waits for the `UpdateEnabledBaseline` operation to reach the `SUCCEEDED` state.
   * Optional controls are then reset after the enabled baseline upgrade completes successfully to avoid baseline version mismatch issues during the reset operation.
   * Once completed, the automation proceeds to the next OU.

2. If the enabled baseline is already compatible:

   * The automation starts `ResetEnabledBaseline`.
   * The automation waits for the `ResetEnabledBaseline` or `RegisterOrganizationalUnit` operation to reach the `SUCCEEDED` state.
   * Optional controls are then reset if any optional controls are enabled on the OU.
   * Once completed, the automation proceeds to the next OU.

3. If no optional controls are enabled:

   * No optional control reset workflow is started.
   * The automation either runs `ResetEnabledBaseline` directly or starts `UpdateEnabledBaseline` first if the enabled baseline is incompatible and `AutoUpdateBaseLine` is set to `true`.
   * Once completed, the automation proceeds to the next OU.

---

> ### **Please do not manually re-register the OU during this process to avoid any interruption or conflicting operations.**

   1. CloudFormation begins by deploying a set of mandatory resources. These resources are created regardless of the parameter configuration.
       1. CloudWatch Log Groups
          1. OrganizationalUnitsTagsCleanupLogGroup
          2. OUBaselineAutomationLogGroup
       2. Lambda Functions
          1. OUBaselineAutomationFunction
          2. OrganizationalUnitsTagsCleanupFunction
       3. IAM Roles
          1. OrganizationalUnitsTagsCleanupRole
          2. OUBaselineAutomationRole
       4. Lambda Permission Set
          1. PermissionForRegisterRuleToInvokeLambda
   2. The stack deploys additional resources based on the configuration provided. Let us take a closer look at the available parameters.
   ## OU Engine Deployment Configuration
  ![alt text](Images/OU-Parameters.png)
   
   1. Activate Or Deactivate The EventBridge Rule
      1. This parameter controls the status of the EventBridge rule (`RegisterOrganizationalUnitRule`).
      2. The default value is set to `false`. When set to `true`, the next `RegisterOrganizationalUnit` lifecycle event captured in CloudTrail will trigger the Lambda function `OUBaselineAutomationFunction`, and its logs will be stored in `OUBaselineAutomationLogGroup`.

   2. Operation Started Tag <a id="deep-dive-ou-21"></a>
      1. This is the tag key used by the Lambda function `OUBaselineAutomationFunction` to tag each OU it processes. The value consists of the timestamp when the Update API was invoked.
      2. The Lambda checks whether the OU already has this tag. If the tag is not present, the OU is treated as not yet updated and will be tagged after it has been processed. If the tag already exists, the OU will not be processed again.

   3. Operation Completed Tag <a id="deep-dive-ou-31"></a>

      1. When the Lambda function `OUBaselineAutomationFunction` is invoked by the EventBridge rule `RegisterOrganizationalUnitRule`, and only when the lifecycle status is `SUCCEEDED`, the payload provided by the rule contains the OU ID, as shown in the example below.

      ```json
      "serviceEventDetails": {
         "registerOrganizationalUnitStatus": {
               "organizationalUnit": {
                  "organizationalUnitName": "OU_NAME",
                  "organizationalUnitId": "ou-XXX-xntt4uap"
               },
               "state": "SUCCEEDED",
               "message": "AWS Control Tower successfully registered an organizational unit.",
               "requestedTimestamp": "2026-04-14T21:55:36+0000",
               "completedTimestamp": "2026-04-14T22:03:27+0000"
         }
      }
      ```

      2. The function `OUBaselineAutomationFunction` tags the OU from the event using the tag key you defined. The tag value is set to the timestamp captured in the lifecycle event.


   4. Auto-associate Lambda role with Account Factory portfolio

      1. This parameter controls whether the stack should create additional resources to automatically associate the execution role of `OUBaselineAutomationFunction` with the Account Factory portfolio.
      2. If set to `yes`, CloudFormation will create the following additional resources:

         * CloudWatch Log Group: `PortfolioAccessLogGroup`
         * IAM Role: `PortfolioAccessRole`
         * Lambda Function: `PortfolioAccessFunction`
         * Lambda Permission Set: `AllowCloudFormationInvokePortfolioAccess`
         * Custom Resource: `AutoAddOUEngineRoleToAccountFactoryPortfolio`
      3. The custom resource triggers the Lambda function `PortfolioAccessFunction` to add the execution role of `OUBaselineAutomationFunction` to the Account Factory portfolio. This enables the role to perform reset and update operations for enabled baselines.


   5. Auto-update incompatible baseline

      1. When the landing zone version is updated, the current baseline for all OUs except for the `core` and `root` may no longer be compatible with the updated landing zone version. If `ResetEnabledBaseline` is invoked in this state, the outdated baseline will be used and the operation will fail.
      2. In this scenario, `UpdateEnabledBaseline` must be used instead of `ResetEnabledBaseline`. If this parameter is set to `true`, the Lambda function `OUBaselineAutomationFunction` checks whether the enabled baseline is [compatible with the landing zone](https://docs.aws.amazon.com/controltower/latest/userguide/table-of-baselines.html). If it is not compatible, the function performs an update. Otherwise, it proceeds with a reset.

   6. List Of OUs To Skip <a id="ou-parameters-6"></a>

      1. A comma-separated list of OU IDs that the automation will completely ignore until they are removed from the parameter value.
      2. This parameter can be used to exclude OUs that are still undergoing remediation or investigation, allowing the automation to continue processing the remaining OUs without interruption.

   7. Ignore OU re-registration failures <a id="ou-parameters-7"></a>

      1. If set to `Yes`, the automation will continue running even if an OU fails during the re-registration process. Otherwise, the automation will pause when the re-registration process fails.

   8. Organizational Unit ID to reset first <a id="ou-parameters-8"></a>

      1. If a value is provided, the Lambda function will be updated to pass the OU ID accordingly.
      2. CloudFormation will also create the custom resource `StartAutomationCustomResourceWithPortfolioAccess` to trigger `OUBaselineAutomationFunction` and provide the OU ID specified in this parameter.
      3. If the OU ID provided exists in **[List Of OUs To Skip](#ou-parameters-6)**, the operation will be skipped and no OU will be re-registered. You must update the parameter value and provide an OU ID that is not included in **[List Of OUs To Skip](#ou-parameters-6)**.

   9. Email Recipients for SNS Notifications <a id="ou-parameters-9"></a>

      1. A comma-separated list of email addresses that will receive SNS notifications if any OU fails during the registration process.
      2. SNS notifications will be triggered whenever email recipients are configured, regardless of the value set for **[Ignore OU re-registration failures](#ou-parameters-7)**.



### Accounts

Let’s take a look at the Accounts Automation workflow. The diagram below illustrates the components that we will deep-dive into.

![alt text](Images/CT-Org-ReReg-diagram.png)

---

  ## Accounts Engine Deployment Behavior Deep-Dive
  > Note: We will deep-dive into each Lambda function’s logic separately. The section below focuses only on understanding how the provided configuration controls the behavior of the stack.

## Accounts Engine Deployment Behavior Deep-Dive

   1. CloudFormation begins by deploying a set of mandatory resources. These resources are created regardless of the parameter configuration. 
   
      1. CloudWatch Log Groups
   
         1. AccountsTagsCleanupLogGroup
         2. AccountsEngineLogGroup
      2. Lambda Functions
   
         1. AccountsEngineFunction
         2. AccountsTagsCleanupFunction
      3. IAM Roles
   
         1. AccountsEngineRole
         2. AccountsTagsCleanupRole
      4. Lambda Permission Set
   
         1. AllowEventBridgeInvokeEngine
         2. Event Bridge Rule
         3. AccountsUpdateSucceededRule

   2. All log groups created by the stack are configured with a **Retain** policy. This means they are not deleted when the stack is removed, allowing you to preserve logs for troubleshooting and audit purposes. 

   3. The stack deploys additional resources based on the configuration provided. Let us take a closer look at the available parameters. 
       ## Accounts Engine Deployment Configuration
      ![alt text](Images/Parameters.png)
   
      1. Activate Or Deactivate The EventBridge Rule
   
         1. This parameter controls the status of the EventBridge rule (`AccountsEngine-accounts-update-succeeded`). 
         2. The default value is set to `false`. When set to `true`, the next `UpdateManagedAccount` lifecycle event captured in CloudTrail will trigger the Lambda function `AccountsEngineFunction`, and its logs will be stored in `AccountsEngineLogGroup`. <a id="deep-dive-312"></a>

      2. Concurrent account operations
   
         1. This parameter defines how many accounts can be updated concurrently. The default is 5, which aligns with the documented Control Tower limit. This value can be increased up to a maximum of 10, subject to approved quota increases. 
         2. It is used by the Lambda function `AccountsEngineFunction` to ensure that no more than the configured number of accounts are in an “under change” state at any given time. 
   
      3. Update Operation Started Tag
   
         1. This is the tag key used by the Lambda function `AccountsEngineFunction` to tag each account it processes. The tag value includes the timestamp when the Update API was invoked, along with the Service Catalog provisioned product event record ID. 
         2. The Lambda checks whether the account already has this tag. If the tag is not present, the account is treated as not yet updated and will be tagged after the update API is invoked. If the tag already exists, the account will not be processed    again. 
   
      4. Update Operation Completed Tag
   
         1. When the Lambda function `AccountsEngineFunction` is invoked by the EventBridge rule `AccountsUpdateSucceededRule`, and only when the lifecycle status is `SUCCEEDED`, the payload includes the account ID and update details, as shown below. <a id="deep-dive-341"></a>
   
         ```json
         "serviceEventDetails": {
             "updateManagedAccountStatus": {
                 "organizationalUnit":{
                     "organizationalUnitName":"OU_NAME",
                     "organizationalUnitId":"ou-XXXX-l3zc8b3h"
                     },
                 "account":{
                     "accountName":"ACCOUNT_NAME",
                     "accountId":"ACCOUNT_ID"
                     },
                 "state":"SUCCEEDED",
                 "message":"AWS Control Tower successfully updated a managed account.",
                 "requestedTimestamp": "2026-04-14T21:55:36+0000",
                 "completedTimestamp": "2026-04-14T22:03:27+0000"
               }
         }
         ```
   
         2. The function `AccountsEngineFunction` then tags the account using the defined tag key. The tag value is set to the timestamp captured in the lifecycle event. 

      5. Identity Center region
   
         1. This parameter specifies the Region where the IAM Identity Center instance used by Control Tower is deployed. For Control Tower managed instances, this is typically the home Region. 
         2. If a self-managed Identity Center instance is used, it may reside in a different Region. In that case, provide the appropriate Region. 
         3. The Lambda function `AccountsEngineFunction` uses this value to retrieve user details such as `SSOUserEmail`, `SSOUserFirstName`, and `SSOUserLastName`. 

      6. List Of Accounts To Skip <a id="accounts-parameters-6"></a>

         1. A comma-separated list of Account IDs that the automation will completely ignore until they are removed from the parameter value.
         2. This parameter can be used to exclude accounts that are still undergoing remediation or investigation, allowing the automation to continue processing the remaining accounts without interruption.

      7. Account ID to update first <a id="accounts-parameters-7"></a>

         1. If the Account ID provided exists in **[List Of Accounts To Skip](#accounts-parameters-6)**, the operation will be skipped and Account will be updated. You must update the parameter value and provide ID that is not included in **[List Of Accounts To Skip](#accounts-parameters-6)**.
         2. The value must correspond to a Control Tower managed account in an active state. 
         3. If set to `false`, you must manually update at least one managed account to initiate the automation. 
         4. If a valid account ID is provided, the stack creates the following additional resources:<a id="deep-dive-363"></a>
   
            1. Lambda function: `AccountsStarterFunction`
            2. CloudWatch Log Group: `AccountsStarterLogGroup`
            3. Lambda Permission Set: `AllowCloudFormationInvokeStarter`
            4. Custom Resource: `StartAutomationCustomResourceWithPortfolioAccess` 
   
      8. Auto-associate Lambda role with Account Factory portfolio
   
         1. This parameter determines whether the stack automatically associates the IAM role `AccountsEngineRole` with the Account Factory portfolio. This enables the `AccountsEngineFunction` to call the `UpdateProvisionedProduct` API. 
         2. If set to `true`, the stack creates the following additional resources:<a id="deep-dive-372"></a>
   
            1. CloudWatch Log Group: `PortfolioAccessLogGroup`
            2. IAM Role: `PortfolioAccessRole`
            3. Lambda Function: `PortfolioAccessFunction`
            4. Custom Resource: `AutoAddEngineRoleToAccountFactoryPortfolio` 

---
  ## Lambda Functions Logic Deep-Dive


   1. AccountsEngineFunction <a id="lambda-logic-1"></a>
   
      1. As described in **[3.1.2](#deep-dive-312)** and **[3.4.1](#deep-dive-341)**, this Lambda is automatically invoked only when the EventBridge rule is enabled and the lifecycle update status is `SUCCEEDED`. 
      2. The Lambda function begins by checking whether the account is included in the **[List Of Accounts To Skip](#accounts-parameters-6)** parameter. If the account is present in the list, the operation is skipped, and you must provide a different account ID that is not included in the **[List Of Accounts To Skip](#accounts-parameters-6)** parameter.
      2. The function begins by retrieving the account ID from the incoming payload, then tags the account using the value defined for the `TagCompletedKey` parameter. The tag value is set to the timestamp included in the payload. 
      3. It then evaluates how many accounts are currently in an `UNDER_CHANGE` state and compares this count to the configured maximum (`MaxInChange`). If the number is below the limit, processing continues. Otherwise, the function exits gracefully and    logs that no update slots are currently available. 
      4. The function retrieves all accounts in the organization, sorts them by OU order, and identifies the first Control Tower managed account that does not have the `TagStartedKey` applied. 
      5. Once the next eligible account is identified, the function retrieves the associated provisioned product and locates the most recent successful event. Failed events are skipped until a successful one is found. 
      6. It then extracts `AccountEmail` and `SSOUserEmail` from the outputs of the successful provisioned product event. 
      7. The function queries IAM Identity Center in the Region specified by the `IdentityCenterRegion` parameter to retrieve `SSOUserFirstName` and `SSOUserLastName`. 
      8. A reverse lookup is performed to retrieve the `AccountName` using the account ID. 
      9. The function also retrieves the Organizational Unit ID and name where the account is currently registered. 
      10. With all required details collected, the function builds the parameter list:
   
          * AccountEmail
          * AccountName
          * ManagedOrganizationalUnit
          * SSOUserEmail
          * SSOUserFirstName
          * SSOUserLastName
      11. A final validation ensures the account is not currently in flight. If eligible, the function invokes `UpdateProvisionedProduct` using the prepared parameters. 
      12. Finally, the function tags the account using the `TagStartedKey`. The tag value combines the current timestamp with the provisioned product event record ID to improve traceability. 
   
   2. AccountsTagsCleanupFunction
   
      > This Lambda is deployed by default but is not triggered automatically. It is intended to be manually invoked to remove tags created by the automation. 
   
      1. The function lists all accounts in the organization and evaluates their tags. 
      2. If an account contains the `TagStartedKey`, it is removed. 
      3. If the `TagCompletedKey` is present, it is also removed. 
      4. No payload is required to invoke this function. A simple `{ }` payload is sufficient. <a id="deep-dive-24"></a>
      5. Example output:
   
      ```
      [INFO]	2026-03-02T19:14:36.696Z	ec0fa79f-1ab3-4be2-811c-7d943004d5d8	Removed ['UpdateStarted', 'UpdateCompleted'] from 111222333444
      [INFO]	2026-03-02T19:14:36.987Z	ec0fa79f-1ab3-4be2-811c-7d943004d5d8	Removed ['UpdateStarted', 'UpdateCompleted'] from 555666777888
      [INFO]	2026-03-02T19:14:37.299Z	ec0fa79f-1ab3-4be2-811c-7d943004d5d8	Removed ['UpdateStarted', 'UpdateCompleted'] from 111333444222
      [INFO]	2026-03-02T19:14:37.598Z	ec0fa79f-1ab3-4be2-811c-7d943004d5d8	Removed ['UpdateStarted', 'UpdateCompleted'] from 999666444111
      [INFO]	2026-03-02T19:14:38.036Z	ec0fa79f-1ab3-4be2-811c-7d943004d5d8	Removed ['UpdateStarted', 'UpdateCompleted'] from 777999888666
      ```
   
   3. PortfolioAccessFunction
   
      > This Lambda is created only when the parameter `AutoAddLambdaRoleToPortoflioAccess` is set to `true`, as described in **[3.7.2](#deep-dive-372)**. 
   
      1. The function retrieves the ARN of the IAM role `AccountsEngineRole`. 
      2. It supports three methods for discovering the Account Factory portfolio:
   
         1. Use a provided `PortfolioId` directly, which requires modifying the function to pass the parameter.
         2. If `AutomationTargetAccountId` is provided, retrieve the provisioned product for that account and extract the portfolio from its launch paths.
         3. Search all portfolios for names containing **account factory** (default behavior). 
      3. On Create or Update:
   
         1. The function discovers the portfolio ID.
         2. It invokes `associate_principal_with_portfolio()` to grant access to the IAM role `AccountsEngineRole`.
         3. To help avoid race conditions, a delay is introduced in the Lambda function. By default, this delay is set to 60 seconds and is controlled by the `StartupDelaySeconds` property. This behavior applies to both the Accounts Engine and the OUs Engine. 
      4. On Delete:
   
         1. The function extracts the portfolio ID and principal ARN from the `PhysicalResourceId`.
         2. It invokes `disassociate_principal_from_portfolio()` to revoke access for the IAM role. 
   
   4. AccountsStarterFunction
   
      > This Lambda is created only when the parameter `AutomationTargetAccountId` is provided with a Control Tower managed account ID, as described in **[3.6.3](#deep-dive-363)**. 
      1. The Lambda function begins by checking whether the account provided in **[Account ID to update first](#accounts-parameters-7)** is included in the **[List Of Accounts To Skip](#accounts-parameters-6)** parameter. If the account is present in the skip list, the operation is skipped and no account will be updated, and you must provide a different account ID to **[Account ID to update first](#accounts-parameters-7)** that is not included in **[List Of Accounts To Skip](#accounts-parameters-6)**.
      2. The function follows the same logic as **[AccountsEngineFunction](#lambda-logic-1)** but operates only on the specified account. 
      3. It handles a single account and does not perform organization-wide discovery. 
      4. Only the `TagStartedKey` is applied, as the function runs once for a single account. The `TagCompletedKey` is not used. 
      5. The function is not re-invoked by automation. 
      6. It uses the `AccountsEngineRole`, ensuring consistent permissions without introducing additional roles. 

### Closed Account Sentinel

Let’s take a look at the Closed Account Sentinel workflow. The diagram below illustrates the components.

![alt text](Images/ClosedAccountSentinel.png)

---

## Closed Account Sentinel Deployment Configuration

![alt text](Images/ClosedAccountSentinel-parameters.png)

CloudFormation begins by deploying a set of mandatory resources.

1. **Existing bucket** <a id="cas-parameter-1"></a>

   * This parameter specifies the existing S3 bucket that will store all CSV files generated by the automation in both modes.

2. **Scan version** <a id="cas-parameter-2"></a>

   * When this value is updated after the stack has been deployed, the stack triggers a new scan using the selected mode.

3. **Cleanup CSV S3 object URL** <a id="cas-parameter-3"></a>

   1. This parameter will used only when the stack parameter **Mode** is set to `ExecutionMode`.
   2. It specifies the CSV file that the automation will process.
   3. The CSV file does not need to reside in the same bucket defined in **[Existing bucket](#cas-parameter-1)**.

4. **Mode** <a id="cas-parameter-4"></a>

   * **Scanning Mode**  <a id="scanning-mode"></a>
     When selected, the following steps occur in order. If any step fails, the account is skipped:

     1. The automation identifies all suspended accounts using AWS Organizations APIs.
     2. The automation checks whether Control Tower baselines are enabled for each account.
     3. If the account has a Control Tower baseline enabled, it is logged in the CSV file. Accounts without enabled baselines are ignored.
     4. The automation scans all Control Tower StackSets and identifies all stack instances and associated regions for each account.
     5. The automation generates two CSV files:

        * `full-report-{timestamp}.csv`
        * `clean-up-{timestamp}.csv`
     6. `full-report-{timestamp}.csv` contains detailed information about each account. `clean-up-{timestamp}.csv` contains only the minimum required CSV structure compatible with the solution [CloudFormation-Stacksets-Cleanup](https://github.com/aws-samples/sample-CloudFormation-Stacksets-Cleanup) to clean up StackSet instances for suspended accounts and properly remove Control Tower StackSet references. <a id="cas-46"></a>
     7. All reports are stored in the bucket defined in **[Existing bucket](#cas-parameter-1)** using the stack name as the prefix.

   * **SC Cleanup Mode** <a id="sc-clean-up-mode"></a>

     When selected, the following steps occur in order. If any step fails, the account is skipped:

     1. **[Cleanup CSV S3 object URL](#cas-parameter-3)** must be provided. The object does not need to reside in the same bucket defined in **[Existing bucket](#cas-parameter-1)**.
     2. Either `full-report-{timestamp}.csv` or `clean-up-{timestamp}.csv` can be used in this mode. However, only `clean-up-{timestamp}.csv` is compatible with the solution [CloudFormation-Stacksets-Cleanup](https://github.com/aws-samples/sample-CloudFormation-Stacksets-Cleanup) for StackSet instance cleanup.
     3. The automation verifies that the account exists in AWS Organizations and is in a suspended state.
     4. The automation validates that the Control Tower baseline is enabled for the account.
     5. The automation checks whether a provisioned product exists for the account.
     6. If a provisioned product exists, it is deleted with the ignore flag set to `true`.
     7. A CSV file named `sc-cleanup-report-{timestamp}.csv` is generated containing all operation details, findings, and results.


---

## FAQs
1. What do I need to have in place to use this solution?

   * Please refer to [Prerequisites](#prerequisites) for the full list of requirements.

2. How do I restart the automation if accounts fail to update successfully?

   * This solution primarily relies on lifecycle events, as outlined in the **[Automation Strategy](#automation-strategy)**. The `MaxInChange` parameter is set to 5 by default. This means that up to 4 accounts may fail, while a single successful update is sufficient to trigger the automation again. The `AccountsEngineFunction` will continue processing accounts until the `MaxInChange` limit is reached.
   * If all accounts fail, it is recommended to review the Control Tower dashboard for errors and address any underlying issues first.
   * Once the issues have been resolved, you can manually update one managed account or update the `AutomationTargetAccountId` provided to the stack. This will generate a lifecycle event, which triggers the automation again and allows it to resume normal processing.

3. How do I restart the automation if OU fail to update successfully?

   * OU re-registration is limited to one OU at a time, which is a current service limitation and cannot be changed. It is recommended to review the Control Tower dashboard for errors and resolve any underlying issues first.
   * Once the issues have been resolved, you can manually re-register one managed OU or update the OU ID provided in the `AutomationTargetOrganizationalUnitId` parameter. This will generate a lifecycle event, which triggers the automation again and allows it to resume normal processing.


4. What if I do not want the stack to manage access to the Account Factory portfolio?

   * The solution is designed to be flexible. If you prefer to manage Account Factory portfolio access manually, please ensure that the necessary access is configured before triggering any automation. Provisioned products cannot be updated unless the principal is associated with the portfolio.
   * You can deploy the solution with the EventBridge rule set to `false`. This prevents the automation from triggering automatically. Additionally, do not provide a value for the `AutomationTargetAccountId` or `AutomationTargetOrganizationalUnitId` parameters, as doing so would immediately trigger an update for the specified account or OU.
   * After manually associating the `AccountsEngineRole` or `OUBaselineAutomationRole` with the Account Factory portfolio, update the stack and set the EventBridge rule to `true` to enable automation.
   * You may then either provide a Control Tower managed account ID for `AutomationTargetAccountId`, or manually update any managed account to trigger the automation. Similarly, you can provide the OU ID for `AutomationTargetOrganizationalUnitId`, or manually re-register a Control Tower managed OU.

5. How do I stop the automation?

   * Set the EventBridge rule to `false`. This prevents the automation from triggering automatically. If you wish to resume operations later, set the value back to `true`, then manually update one account or OU, or update the account ID or OU ID provided to the stack.

6. Account or OU registration is failing. Why, and how can I resume the automation?

   * A failing account or OU can be caused by a variety of reasons. It is recommended to start by reviewing the error codes and logs, or to work with AWS Support if additional assistance is required.
   * Once the issue has been resolved, the automation can be resumed by manually updating one account or OU, or by updating the value for the `AutomationTargetAccountId` or `AutomationTargetOrganizationalUnitId` parameter.

7. I have failed OUs and I am still working on remediation. Can I intentionally skip OUs/Accounts? <a id="faqs-7"></a>

   * Yes. Please refer to **[List Of OUs To Skip](#ou-parameters-6)** to exclude specific OUs from the automation.
   * You can also use **[List Of Accounts To Skip](#accounts-parameters-6)** to exclude individual accounts as needed.

8. How can I clean up suspended accounts that are still managed by Control Tower? <a id="faqs-8"></a>

   1. Please refer to **[Closed Account Sentinel](#closed-account-sentinel)** to help compile a list of all suspended accounts that are still managed by Control Tower by using **[Scanning Mode](#scanning-mode)**.
   2. To clean up Service Catalog provisioned products associated with the accounts, please refer to **[SC Cleanup Mode](#sc-clean-up-mode)**.
   3. The solution [CloudFormation-Stacksets-Cleanup](https://github.com/aws-samples/sample-CloudFormation-Stacksets-Cleanup) can then be used to clean up Control Tower StackSet instances. Please ensure that only **[clean-up-{timestamp}.csv](#cas-46)** is used when performing StackSet instance cleanup.

9. Is the solution GovCloud compatible? <a id="faqs-9"></a>

   1. Yes, the solution is GovCloud compatible.

10. Is the solution compatible with Automatic Account Enrollment? <a id="faqs-10"></a>

   1. Yes. OU Engine V4.0 supports resetting optional controls directly at the OU level, eliminating the need for provisioned products.

   
---

## Cleanup

* Begin by invoking the `AccountsTagsCleanupFunction` or `OrganizationalUnitsTagsCleanupFunction` to remove all tags created by the automation, as described in **[2.4](#deep-dive-24)**, No payload is required to invoke this function. A simple `{ }` payload is sufficient.
   Lambda function can be invoked through the AWS Console
   ![alt text](Images/lambda-console.png)
   
   Or simply through the command below
   ```bash
   aws lambda invoke   --function-name OrganizationalUnitsTagsCleanupFunction   --payload '{}'   response.json
   cat response.json
   ```
* Once the tags have been cleaned up, proceed with deleting the CloudFormation stacks. This will remove all resources deployed by the solution.
* If the `PortfolioAccessFunction` was deployed, access to the Account Factory portfolio will be revoked for the associated IAM roles as part of the cleanup process.

---

## Tenets

* **Works at any scale:** Designed to support organizations of any size by leveraging lifecycle events as the primary automation trigger.

* **Flexible:** The solution is intentionally configurable, allowing you to adjust parameters to align with your governance model and operational requirements while maintaining compliance.

* **Do no harm:** No destructive actions are performed against workloads. The only delete operations executed by the solution are limited to removing automation tags and revoking access to the Account Factory portfolio.

* **No assumptions:** The solution does not assume a specific configuration. It is important to review your internal limitations, service quotas, and governance policies in advance to ensure proper alignment.

---

## Revisions

- 2026-04-15 - Initial release.
- 2026-05-1  - Mitigate IAM Propagation Race in Portfolio Access Setup. 
- 2026-05-6  - V2 supporting OU/Accounts skip.
- 2026-05-8  - V3 Closed Account Sentinel support.
- 2026-05-12 - V4 Updating OU engine logic eleminating the need for accounts engine even for optional controls.
- 2026-05-22 - V4.1 Updating OU engine logic to handle enabled baseline version mismatch.
- 2026-12-17 - OU engine `EnableEventRule` now accepts `true`/`false` and defaults to `false`, matching the Accounts engine and this README. Added the OU Engine Deployment and Operations Guide.

## Notices

Customers are responsible for making their own independent assessment of the information in this Guidance. This Guidance: (a) is for informational purposes only, (b) represents AWS current product offerings and practices, which are subject to change without notice, and (c) does not create any commitments or assurances from AWS and its affiliates, suppliers or licensors. AWS products or services are provided “as is” without warranties, representations, or conditions of any kind, whether express or implied. AWS responsibilities and liabilities to its customers are controlled by AWS agreements, and this Guidance is not part of, nor does it modify, any agreement between AWS and its customers.

This library is licensed under the MIT-0 License. See the [LICENSE](LICENSE) file.

## Authors
- [Karim Omar, Senior Cloud Support Engineer](https://www.linkedin.com/in/karim-omar-374a2140a)
- [Jayid Alam, Senior Cloud Support Engineer](https://www.linkedin.com/in/jayid-07)

## Security

See [CONTRIBUTING](CONTRIBUTING.md#security-issue-notifications) for more information.

## License

This library is licensed under the MIT-0 License. See the LICENSE file.