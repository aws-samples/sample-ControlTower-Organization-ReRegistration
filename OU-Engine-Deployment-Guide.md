# OU Engine: Deployment and Operations Guide

A step-by-step walkthrough for deploying the Organizational Units Engine (`Source/OrganizationalUnits-Engine.yaml`) and running it through a full organization re-registration.

This guide is the **recommended path**. It makes choices for you and explains the reasoning, rather than describing every possible configuration. For the concepts behind the solution, the Accounts Engine, and the Closed Account Sentinel, see the [README](README.md). For the full list of parameters, see the [Parameter reference](#parameter-reference) at the end.

---

## Table of Contents

* [What you are about to do](#what-you-are-about-to-do)
* [Before you start](#before-you-start)
  * [1. Confirm where you are deploying](#1-confirm-where-you-are-deploying)
  * [2. Confirm the landing zone is healthy](#2-confirm-the-landing-zone-is-healthy)
  * [3. Build your skip list](#3-build-your-skip-list)
  * [4. Choose a first OU](#4-choose-a-first-ou)
  * [5. Download the template](#5-download-the-template)
* [Recommended parameter values](#recommended-parameter-values)
* [Step 1: Deploy the stack with the automation switched off](#step-1-deploy-the-stack-with-the-automation-switched-off)
* [Step 2: Confirm what was deployed](#step-2-confirm-what-was-deployed)
* [Step 3: Confirm portfolio access](#step-3-confirm-portfolio-access)
* [Step 4: Arm the automation and start the first OU](#step-4-arm-the-automation-and-start-the-first-ou)
* [Step 5: Watch it run](#step-5-watch-it-run)
* [Step 6: Know when it has finished](#step-6-know-when-it-has-finished)
* [If something fails](#if-something-fails)
* [Pausing and resuming](#pausing-and-resuming)
* [Cleanup](#cleanup)
* [Parameter reference](#parameter-reference)

---

## What you are about to do

You are going to deploy one CloudFormation stack into your Control Tower management account, then specify the first OU to re-register. From that point the stack re-registers every remaining Control Tower managed OU on its own, one at a time, driven by Control Tower [lifecycle events](https://docs.aws.amazon.com/controltower/latest/userguide/lifecycle-events.html).

The sequence is deliberately split into "deploy" and "enable":

| Phase | What happens | Why it is separate |
| --- | --- | --- |
| Deploy (Step 1) | Resources are created. Nothing is re-registered. The EventBridge rule is created in a disabled state. | Lets you review IAM roles and confirm portfolio access before any OU is touched. |
| Enable (Step 4) | The rule is enabled and one OU is kicked off. | A single switch you control, with a known starting point. |

**Time required:** about 15 minutes of hands-on work. The automation itself then runs unattended. Each OU re-registration takes Control Tower a while to complete, and OUs are processed strictly one at a time, so a large organization can take hours or days of wall-clock time. This is a Control Tower service behavior and cannot be parallelized.

**What the automation walks:** every OU under every root, in top-down AWS Organizations order. It skips the Root itself, the `core` OU (discovered from the landing zone manifest, not hardcoded), any OU in your skip list, any OU already carrying one of the automation tags, any OU that is not Control Tower managed, and any OU already under change.

> ### Do not manually re-register an OU while the automation is running.
> Control Tower allows only one OU re-registration at a time. A manual re-registration mid-run conflicts with the operation in flight.

---

## Before you start

### 1. Confirm where you are deploying

The stack must go into:

* **The Control Tower management account:** It calls AWS Organizations, Control Tower, and Service Catalog APIs that only work from there.
* **Your landing zone home Region:** Control Tower lifecycle events are delivered in the home Region, so the EventBridge rule only sees them there.

Check the Region selector in the console before you do anything else. Deploying to the wrong Region produces a stack that creates cleanly and then never triggers, which is an annoying thing to debug.

### 2. Confirm the landing zone is healthy

In the Control Tower console, open the landing zone settings and note the version, then open the **Organization** page and review the state of your OUs and accounts.

You are looking for two things:

* **The OUs marked with "Update Available/Required":** These are what you are here to fix.
* **Any OU or account in an error state:** These are what you need to work around. The automation is most predictable when every account is in a non-error state, so deal with these now or add them to the skip list in the next step.

If your landing zone was recently updated, expect OU baselines to be behind the new landing zone version (The AWSControlTowerBaseline status for these OUs show **Update Required**). That is normal and is what the recommended `AutoUpdateBaseLine` setting handles. See [table of baselines](https://docs.aws.amazon.com/controltower/latest/userguide/table-of-baselines.html) for the version mapping.

### 3. Build your skip list

Note down the OU IDs you want the automation to leave alone, as a comma-separated list, for example `ou-ab12-12345678,ou-ab12-87654321`.

Good candidates:

* OUs with accounts in an error state that you have not finished remediating.
* OUs containing anything you are not ready to have re-baselined.

The skip list is not permanent. Remove an ID from the parameter later and the OU becomes eligible again on the next pass.

### 4. Choose a first OU

Pick one Control Tower managed OU to start the chain. Choose a **small, low-risk OU**, such as a sandbox or non-production OU with few accounts. You get a complete end-to-end signal from it before the automation moves on to anything that matters.

Record its OU ID. It must not appear in your skip list. If it does, the kickoff is skipped and nothing starts.

### 5. Download the template

Download the [Source/OrganizationalUnits-Engine.yaml](https://github.com/aws-samples/sample-ControlTower-Organization-ReRegistration/blob/main/Source/OrganizationalUnits-Engine.yaml) from this repository. You will upload it directly in Step 1, so a local copy is all you need.

---

## Recommended parameter values

Use these values for a first run. The reasoning for each is in the [Parameter reference](#parameter-reference).

| Parameter (console label) | Recommended value | Why |
| --- | --- | --- |
| Enable the EventBridge Rule | `false` | Deploy inert. You will switch this on in Step 4. |
| Reset Operation Started Tag | `ResetEnabledBaselineStart` (default) | No reason to change it. |
| Reset Operation Completed Tag | `ResetEnabledBaselineComplete` (default) | No reason to change it. |
| Auto-associate Lambda role with Account Factory portfolio | `true` | The automation cannot reset baselines without this association. Letting the stack handle it removes a manual step that is easy to forget. |
| Auto-update incompatible baseline | `true` | After a landing zone update, OU baselines are usually incompatible, and `ResetEnabledBaseline` fails against an incompatible baseline. With `true` the automation runs `UpdateEnabledBaseline` first. With `false` those OUs are silently skipped. |
| Ignore OU re-registration failures | `No` | On a first run you want the automation to stop at the first failure so you can look at it. Switch to `Yes` once you trust the run. |
| Organizational Unit ID to reset first | *(leave empty)* | Supplying this now would start the automation immediately, before you have confirmed portfolio access. |
| comma-separated list of OU IDs to skip | your list from step 3, or empty | Keeps known-bad OUs out of the run. |
| Optional comma-separated email recipients | your email or a distribution list | You get notified on re-registration failure. Strongly recommended. |

**One naming constraint:** the stack name is used as a prefix for IAM role and Lambda function names, and the longest generated name adds 27 characters. Keep the stack name to **37 characters or fewer**, and under 30 for comfort. `ct-ou-reregistration` is a good choice.

---

## Step 1: Deploy the stack with the automation switched off

1. Sign in to the **Control Tower management account** and select your **home Region**.
2. Open the **CloudFormation** console.
3. Choose **Create stack**, then **With new resources (standard)**.
4. Under **Specify template**, choose **Upload a template file**, select `OrganizationalUnits-Engine.yaml`, and choose **Next**.
5. Enter a **Stack name**, for example `ct-ou-reregistration`.
6. Fill in the parameters using the [recommended values](#recommended-parameter-values) above. The parameter screen is grouped into the main settings and an "Optional parameters" section, and looks like this:

   ![OU engine parameters](Images/OU-Parameters-Recommended.png)

7. Choose **Next**. 
8. On the **Configure stack options** page, select the acknowledgement that CloudFormation may create IAM resources, then choose **Next**.
8. On the review page, verify the details, then choose **Submit**.
9. Wait for the stack to reach **CREATE_COMPLETE**. This usually takes a few minutes.

If you supplied email recipients, each address now receives an SNS subscription confirmation. **Open it and confirm the subscription**.

---

## Step 2: Confirm what was deployed

Open the stack's **Outputs** tab. Use these values rather than guessing resource names, since everything is prefixed with your stack name.

| Output | What you will use it for |
| --- | --- |
| `OUBaselineAutomationFunctionName` | The function that does the work. |
| `OUBaselineAutomationLogGroupName` | Where you watch progress. `/aws/lambda/<stack-name>-ou-baseline-automation`. |
| `OUBaselineAutomationRoleArn` | The role that must have portfolio access. Its name ends in `-ou-eng`. |
| `OptionalControlsResetStateMachineArn` | Step Functions state machine, used only for OUs that have optional controls enabled. |
| `EventBridgeTargetDeadLetterQueueUrl` | Where lifecycle events land if the function could not be invoked. Should stay empty. |
| `OrganizationalUnitsTagsCleanupFunctionName` | Used at cleanup time. |

Then confirm the automation is disabled: open the **EventBridge** console, find the rule **<YourStackName>-RegisterOrganizationalUnitRule-**, and check that its state is **Disabled**.

  ![EventBridge rule status](Images/EventBridge-Rule-Status.png)

---

## Step 3: Confirm portfolio access

The automation calls Control Tower baseline APIs that require its IAM role to be associated with the AWS Control Tower Account Factory Portfolio in Service Catalog. If this association is missing, re-registration fails.

1. Open the **Service Catalog** console in the same Region.
2. Open **Portfolios** and select the **AWS Control Tower Account Factory Portfolio**.
3. Under the portfolio, select the **Access** tab. Confirm the role ending in **`-ou-eng`** is listed as a principal.

  ![Confirm Portfolio Access](Images/Step3-ConfirmPortfolioAccess.png)
  
If you set `AutoAddLambdaRoleToPortoflioAccess` to `true`, it should already be there. If it is not, review the portfolio access Lambda's log group (`PortfolioAccessLogGroupName` in the stack Outputs) before going further.

If you set the parameter to `false` because your organization manages portfolio access separately, **add the association now**, before Step 4.

---

## Step 4: Enable the automation and start the first OU

You now enable the EventBridge rule and give the automation its starting OU. Both happen in one stack update.

1. In the **CloudFormation** console, select your stack, choose **Update stack** and select **Make a direct update**.
2. Choose **Use existing template**, then **Next**.
3. Change exactly two parameters:
   * **Enable the EventBridge Rule** to `true`
   * **Organizational Unit ID to reset first** to the OU ID you chose earlier, for example `ou-ab12-12345678`
4. Choose **Next** through the remaining pages, acknowledge the IAM capability, and **Submit**.

When the update completes, the stack enables the EventBridge rule and a custom resource invokes the automation against that one OU. From there, each OU completion produces a Control Tower lifecycle event, the rule catches it, and the automation picks the next eligible OU. The automation continues on its own from here.

---

## Step 5: Watch it run

You have four useful vantage points. The log group is the most informative.

### CloudWatch Logs

Open the log group from `OUBaselineAutomationLogGroupName`. Messages you should expect to see, and what each one means:

| Log message | Meaning |
| --- | --- |
| `Built ordered OU list containing N OUs in true top-down Organizations service order` | The automation has enumerated your OUs. `N` tells you the size of the job. |
| `Detected core OU ou-xxxx from manifest accounts ...` | The core OU was identified from the landing zone manifest and will be left alone. |
| `Selected next eligible OU ou-xxxx (Name) at position N/M ...` | The OU now being worked on, and how far through the list it is. This is your progress indicator. |
| `Started baseline action for OU ou-xxxx. Ops: ...` | `ResetEnabledBaseline` or `UpdateEnabledBaseline` has been invoked. |
| `Started ResetEnabledControl for ... OperationIdentifier=...` | An optional control is being reset, ahead of the baseline operation. |
| `Tagged OU ou-xxxx with ResetEnabledBaselineStart=...` | The OU is marked as started and will not be picked up again. |
| `Skipping OU ou-xxxx at position N/M because it is configured in OUsToSkip` | Your skip list is being honored. |
| `Skipping OU ou-xxxx at position N/M because it is already under change` | Expected and harmless. Control Tower is busy with that OU. |
| `Skipping OU ou-xxxx ... because baseline action is blocked: incompatible-baseline-auto-update-disabled` | The OU baseline is incompatible and `AutoUpdateBaseLine` is `false`. This OU will not be processed until you set that parameter to `true`. |
| `No eligible OU found after scanning N OUs` | Nothing left to do. See [Step 6](#step-6-know-when-it-has-finished). |

### Control Tower console

The **Organization** page shows each OU's state. OUs that previously reported mixed governance should clear as the automation works through them.

### AWS Organizations tags

Open any processed OU in the **AWS Organizations** console and look at its tags. The automation uses two:

* `ResetEnabledBaselineStart`, applied when the operation is invoked, with a timestamp value.
* `ResetEnabledBaselineComplete`, applied when the lifecycle event reports success.

An OU carrying either tag is not reprocessed. These tags are how the automation keeps its place, which also means they are what you clean up at the end.

### Step Functions

If your OUs have optional controls enabled, the state machine from `OptionalControlsResetStateMachineArn` shows one execution per OU. Its execution history is the clearest view of control-by-control progress.

---

## Step 6: Know when it has finished

The automation is done when all of the following are true:

1. The log group shows `No eligible OU found after scanning N OUs` and no newer activity.
2. Every OU you expected to process carries the `ResetEnabledBaselineComplete` tag.
3. The Control Tower **Organization** page displays no OUs with **Update Available/Required**.
4. The **Regions** filed under the OU details page in Control Tower no longer displays **Mixed governance**.

Two things worth checking before you call it complete:

* **The dead-letter queue:** Open the queue from `EventBridgeTargetDeadLetterQueueUrl` and confirm it has no messages. Anything sitting there is a lifecycle event the function never processed, which means the chain may have stopped early.
* **Your skip list:** Any OU you excluded in step 3 is still un-remediated. Remediate it, remove it from `OUsToSkip` with a stack update, and restart the automation as described below.

---

## If something fails

An OU re-registration can fail for many reasons, most of which originate in the accounts under it rather than in this automation.

**What the stack does:** with `IgnoreErrorsOfReRegistration` set to `No`, the automation pauses instead of moving to the next OU. If you configured email recipients, you get an SNS notification. Notifications are sent whenever recipients are configured, regardless of this parameter.

**How to recover:**

1. Read the failure. Start with the Control Tower console for the OU's error, then the automation log group for what it was attempting.
2. Fix the underlying problem. If it is not obvious, engage AWS Support with the Control Tower error.
3. If you want to move on and come back to it, add the OU ID to `OUsToSkip` via a stack update.
4. Restart the automation, which needs one fresh lifecycle event. Either:
   * update the stack with a new value for **Organizational Unit ID to reset first**, or
   * [re-register](https://docs.aws.amazon.com/controltower/latest/userguide/update-multiple-accounts.html) one OU manually in the Control Tower console.

Either action produces the lifecycle event the rule is waiting for, and the automation resumes picking up where it left off. Already-tagged OUs are not redone.

---

## Pausing and resuming

To stop the automation, update the stack and set **Enable the EventBridge Rule** to `false`. The rule is disabled and no further OUs are picked up. Any operation already in flight inside Control Tower continues to completion, since it is Control Tower doing that work, not this stack.

To resume, set it back to `true` and supply a fresh kickoff: either a new value for **Organizational Unit ID to reset first**, or a manual OU re-registration.

---

## Cleanup

Do these in order.

### 1. Remove the automation tags

The tags are the automation's bookkeeping and are not removed by deleting the stack. Clear them first, or they stay on your OUs indefinitely.

Invoke the cleanup function named in the `OrganizationalUnitsTagsCleanupFunctionName` output. No payload is needed beyond `{}`.

From the console, open the function and use **Test** with a `{}` event payload:

![Invoking the Lambda from the console](Images/lambda-console.png)

Or from the CLI. The function name is generated by CloudFormation, so read it from the stack outputs rather than constructing it:

```bash
STACK=<your-stack-name>

FUNCTION=$(aws cloudformation describe-stacks \
  --stack-name "$STACK" \
  --query "Stacks[0].Outputs[?OutputKey=='OrganizationalUnitsTagsCleanupFunctionName'].OutputValue" \
  --output text)

aws lambda invoke \
  --function-name "$FUNCTION" \
  --payload '{}' \
  response.json
cat response.json
```

The function logs one line per OU it cleans, in the form `Removed ['ResetEnabledBaselineStart', 'ResetEnabledBaselineComplete'] from ou-xxxx`.

### 2. Delete the stack

Delete the CloudFormation stack in the usual way. If the portfolio access Lambda was deployed, stack deletion also disassociates the automation role from the Account Factory portfolio.

---

## Parameter reference

All nine parameters, with the console label shown in the CloudFormation parameter screen.

| Parameter | Console label | Allowed values | Default | Description |
| --- | --- | --- | --- | --- |
| `EnableEventRule` | Enable the EventBridge Rule | `true`, `false` | `false` | Controls whether the rule is created ENABLED or DISABLED. While `false`, the automation never continues on its own. |
| `TagStartedKey` | Reset Operation Started Tag | any string | `ResetEnabledBaselineStart` | Tag key marking an OU as started. An OU carrying it is not reprocessed. |
| `TagCompletedKey` | Reset Operation Completed Tag | any string | `ResetEnabledBaselineComplete` | Tag key marking an OU as completed, with the lifecycle event timestamp as the value. |
| `AutoAddLambdaRoleToPortoflioAccess` | Auto-associate Lambda role with Account Factory portfolio | `true`, `false` | `false` | `true` creates a helper Lambda and custom resource that associate the automation role with the Account Factory portfolio, and disassociate it on stack deletion. With `false` you must do this yourself before arming. |
| `AutoUpdateBaseLine` | Auto-update incompatible baseline | `true`, `false` | `false` | `true` runs `UpdateEnabledBaseline` when an OU's baseline is incompatible with the current landing zone version, then resets optional controls. `false` skips such OUs. |
| `IgnoreErrorsOfReRegistration` | Ignore OU re-registration failures | `Yes`, `No` | `No` | `Yes` continues to the next OU after a failed re-registration. `No` pauses the automation. |
| `AutomationTargetOrganizationalUnitId` | Organizational Unit ID to reset first | empty, or `ou-xxxx-xxxxxxxx` | empty | When set, a custom resource kicks off that OU. Ignored if the ID is in `OUsToSkip`, in which case nothing starts. |
| `OUsToSkip` | OU IDs to skip | empty, or comma-separated OU IDs | empty | Fully excluded until removed from the parameter. |
| `SNSNotificationEmails` | Email recipients for failure notifications | empty, or comma-separated addresses | empty | Subscribes recipients to failure notifications. Each address must confirm its subscription. |

### Related reading

* [Mixed governance in AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/mixed-governance.html)
* [Control Tower lifecycle events](https://docs.aws.amazon.com/controltower/latest/userguide/lifecycle-events.html)
* [Baselines and landing zone version compatibility](https://docs.aws.amazon.com/controltower/latest/userguide/table-of-baselines.html)
* [Re-registering OUs with APIs](https://docs.aws.amazon.com/controltower/latest/userguide/walkthrough-baseline-steps.html)
* [README](README.md) for architecture, the Accounts Engine, the Closed Account Sentinel, and FAQs
