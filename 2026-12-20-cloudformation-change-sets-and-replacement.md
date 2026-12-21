# CloudFormation change sets and replacement (2026-12-20)

## The problem
I could not explain what a change set tells you, or when an update deletes and rebuilds a resource. I also mixed up change sets, drift detection, AWS Config and CloudTrail.

## What I built (deleted the same day)

| Step | What I did | What I saw |
|---|---|---|
| Template | Wrote `lab.yaml` with one SNS topic (TopicName and DisplayName) | A recipe file, nothing in AWS yet |
| Stack | `aws cloudformation create-stack` from that file | `CREATE_COMPLETE` |
| Change set 1 | Changed only `DisplayName` in a copy and ran `create-change-set` | Action Modify, Replacement False |
| Change set 2 | Changed only `TopicName` in a copy and ran `create-change-set` | Action Modify, Replacement True |
| Console | Stack, Change sets tab, JSON changes | `requiresRecreation: Always` on `TopicName`, `policyAction: ReplaceAndDelete` |
| Cleanup | `delete-stack`, then `describe-stacks` | "Stack does not exist" |

## Steps
1. Write the template, then create the stack from it (`create-stack --template-body file://lab.yaml`).
2. Edit a copy of the template and run `create-change-set` with the new file. This only saves a preview, the stack does not change.
3. Read the preview with `describe-change-set --query "Changes[].ResourceChange.[Action,LogicalResourceId,Replacement]"`.
4. Only `execute-change-set` applies it. I deleted the stack instead.

## Breaks and wrong guesses

| What happened | What I learned |
|---|---|
| I thought the change set had already changed the stack | It is only a preview. The stack keeps running the old template until you execute it |
| I thought both changes would be Replacement False | A label (`DisplayName`) updates in place. The name (`TopicName`) cannot be renamed, so AWS builds a new topic and deletes the old one |
| I thought lab3.yaml was the same as lab2.yaml | I made it from the original, so it changed a different property. Same place (the template), different property, different result |
| I thought the topic was the point of the exercise | The topic is only the practice object. The skill is reading what an update will do |

## What I learned
- A template is the recipe, a stack is what was built from it, a change set is a preview of an update to a stack that already exists.
- Action tells you the resource is touched. Replacement True means it will be deleted and rebuilt, so data inside is lost.
- In the JSON, look at `replacement` for "will it be replaced" and at `requiresRecreation` for "which property forces it".
- Change set: what will an update change? Drift detection: does the real resource still match the template? AWS Config: is it compliant with a rule, and what did it look like over time? CloudTrail: who did it?
- You do not need CloudFormation for a one-off. It is for repeatable, safe updates, and clean deletes.

## Check yourself
1. A change set says Replacement True on a production database. What do you do and why?
2. Someone edited a security group in the console. Which tool shows that the stack no longer matches its template?
3. In the change set JSON, which field names the property that forces the rebuild?
