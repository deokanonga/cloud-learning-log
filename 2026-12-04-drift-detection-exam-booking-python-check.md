# CloudOps prep: drift detection, clean-up, exam booked, Python check

## The problem
A CloudFormation stack is meant to match its template, but someone can change a resource by hand in the console. The exam asks how to find out, and what happens when a stack is deleted. I finished yesterday's lab with a drift test and a full delete, then booked the real exam.

## What I did
| Piece | Setting |
|---|---|
| Stack | `deo-lab-cfn` in us-east-2, status UPDATE_ROLLBACK_COMPLETE from yesterday |
| Hand change | tag `purpose` on `LabBucket` changed from `cfn-lab` to `hacked` in the S3 console |
| Check | Stack actions, Detect drift, View drift details |
| Clean-up | Delete stack, then check S3 and SNS, then empty and delete a leftover bucket |
| Exam | CloudOps Engineer Associate (SOA-C03), Tue Dec 8, 12:00 PM Pacific |

## Steps
| Step | What I did | Why |
|---|---|---|
| 1 | Changed the tag by hand and predicted the stack would not notice | CloudFormation does not watch resources by itself |
| 2 | Ran Detect drift | It compares the template with the real resources |
| 3 | Read the results: `LabBucket` MODIFIED, `LabTopic` IN_SYNC | Only the resource I touched drifted |
| 4 | Read the details: `Tags.0.Value` expected `cfn-lab`, actual `hacked` | Shows expected versus actual, property by property |
| 5 | Deleted the stack | Deleting a stack deletes the resources it created |
| 6 | Checked S3 and SNS | Topic gone. The bucket list was stale until I refreshed, then the stack bucket was gone too |
| 7 | Found two leftover buckets | One is the `cf-templates` bucket CloudFormation makes for the console, the other held the template copy saved from template studio |
| 8 | Tried to delete the bucket with a file inside | S3 refused: not empty. Emptied it first, then deleted it |
| 9 | Claimed the 50% exam discount in Benefits and booked the exam | The discount is valid until 2029-11-02 |

## Breaks and wrong guesses
| What I thought | What is true | Why |
|---|---|---|
| CloudFormation notices a hand change by itself | It does not, the status stays UPDATE_ROLLBACK_COMPLETE until I run Detect drift | Drift detection is a check I start |
| Drift is like CloudTrail | It is closer to Config. It compares with the template and does not say who or when | CloudTrail = who, Config = what over time, drift = does it still match the template |
| The stack bucket was still there | The S3 console list was stale, a refresh showed it gone | Consoles can lag |
| All leftover buckets came from my template | Two came from the console itself and CloudFormation never deletes them | The console stores template copies |
| A bucket with a file can be deleted | It must be emptied first. In a stack this ends in DELETE_FAILED | S3 refuses a non-empty bucket |
| I can reschedule the exam any time | I must reschedule at least 24 hours before, or the fee is lost. Last moment: Mon Dec 7, 12:00 PM | Pearson VUE reschedule policy |

## What I learned
- Drift detection compares a stack with its template, one property at a time (expected vs actual)
- Detect drift is manual, deleting a stack removes what it created, and `DeletionPolicy: Retain` keeps a resource
- CloudTrail = who, Config = what over time, drift = does it still match my template
- Non-empty bucket: empty first, then delete
- Exam booking: reschedule or cancel at least 24 hours before the slot, the 50% discount is claimed under Benefits

## Python placement check
About 6 out of 15 (3 right, 6 half right, 6 not yet) after weeks away from Python.
| Weak spot | Questions |
|---|---|
| Counting from 0 and `range` | 3, 5 |
| How code flows: if/elif, `while True` and `break`, `return` vs `print` | 4, 10, 11 |
| Keys vs values, calling a function through a module | 6, 14 |
| Indentation | 12 |
| File modes `"a"` and `"w"`, `self` | 13, 15 |

The 3-line retest (range, indexing, two separate ifs) is still open.

## I can explain
- The difference between a drift check and CloudTrail or Config
- Why a stack delete can fail on a bucket that has files
- Why I must reschedule the exam 24 hours ahead

## Next
- Review the 11 mock misses on Sunday (about 30 minutes)
- Final new 65-question mock on Mon Dec 7 morning, before noon (80% or more keeps the slot)
- Docker 3 after the exam, command ladder Week 2 starts Mon Dec 7
