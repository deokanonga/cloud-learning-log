# CloudOps prep: CloudFormation stack, events and rollback

## The problem
CloudFormation was one of the hands-on gaps in my CloudOps practice tests. I had never written a template or watched a stack fail. Exam questions ask what happens during a failed update and when a stack rolls back, so I built a stack and broke it on purpose.

## What I built
| Piece | Setting |
|---|---|
| Template | `template.yaml`, written by hand in YAML on my VM |
| Resource 1 | `LabBucket`, an S3 bucket with all public access blocked and a tag, no fixed name (CloudFormation generates a unique one) |
| Resource 2 | `LabTopic`, an SNS topic with a fixed name |
| Output | the generated bucket name, with `!Ref LabBucket` |
| Stack | `deo-lab-cfn` in us-east-2, created from the console |

## Steps
| Step | What I did | Why |
|---|---|---|
| 1 | Wrote the template (`Resources`, `Properties`, `Outputs`) | A template lists what I want, CloudFormation builds it |
| 2 | Created the stack from the console | One text file became two real resources |
| 3 | Read the Events tab | Both resources started at the same second, the topic finished in 1 second, the bucket in 14 |
| 4 | Read the Resources and Outputs tabs | Logical ID (my name) versus Physical ID (the real resource) |
| 5 | Updated the stack with a third resource, `BadBucket`, named `BAD_NAME_UPPERCASE` | S3 bucket names cannot have uppercase letters or underscores, so it has to fail |
| 6 | Watched the Events tab | `BadBucket` CREATE_FAILED, rollback started, `BadBucket` deleted, stack `UPDATE_ROLLBACK_COMPLETE` |

## Breaks and wrong guesses
| What I thought | What is true | Why |
|---|---|---|
| The bucket and the topic are built one after the other | Resources that do not depend on each other are built in parallel | The stack completes when the last one is done |
| Logical ID is whatever AWS calls the resource | Logical ID is the name I wrote in the template. Physical ID is the real resource (name or ARN) | The template side versus the AWS side |
| My typo `aWS::S#::Bucket` would roll back | A typo in the resource type is caught while validating the template, before anything is built | Validation errors refuse the update, build errors roll back |
| A failed update damages the working resources | `LabBucket` and `LabTopic` stayed exactly as they were | The rollback only undoes the failed update |
| The stack name field can be edited when updating | It is read-only during an update | An update changes the existing stack |
| Copy in the VM, paste on my MacBook | The VM and the MacBook do not share a clipboard | Paste the template from the chat, or type it |

## What I learned
- A template (YAML) lists the resources, CloudFormation builds them as one stack
- Resources without dependencies are created in parallel, `!Ref` or `DependsOn` forces an order
- Failed update: automatic rollback, then `UPDATE_ROLLBACK_COMPLETE`, and the stack can be updated again
- Failed first creation: `ROLLBACK_COMPLETE`, the stack must be deleted and created again
- A change set previews what an update will do before you execute it
- YAML is picky about spaces, like Python is about indentation

## I can explain
- Why one template is better than clicking in the console 20 times
- The difference between a validation error and a rollback
- What Logical ID and Physical ID mean

## Also today
- Docker: redid RUN (while building) versus CMD (when a container starts) and the VM port versus the container port
- Command ladder Day 6: recap of week 1, 4 out of 5. Mixed up `ls -a` (hidden files) with `ls -l` (details)

## Next
- Drift detection: change a tag by hand, run Detect drift, then delete the stack
- Book the CloudOps exam slot for Tue Dec 8
- Python placement check
