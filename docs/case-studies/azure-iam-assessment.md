# Azure IAM assessment under a defined scope

## The problem

A team needs to decide whether a workload has the access it needs. An assessment must establish which identity, resources and access paths were examined before its findings can support that decision.

## My contribution

I defined the assessment question, ran an approved read-only Azure metadata collection from my terminal, and reviewed its results against the least-privilege objective. AI-assisted engineering helped prepare the collection, and a separate AI-assisted technical review checked the evidence. I decided what the findings supported and which access questions needed further verification.

## Engineering reasoning

I separated identity, resource scope and the evidence needed for each claim. Read-only collection reduced the risk of changing the environment during assessment. It also limited what could be concluded about behavior at runtime. A trustworthy report should say when effective access needs separate verification.

The following example is synthetic.

| Assessment question | Example evidence | What it supports |
|---|---|---|
| Which identity is in scope? | An agreed reference for a fictional reporting workload | The assessment has a defined subject. |
| What access is being assessed? | A record of an observed access assignment within the agreed scope | A finding about the assignment examined. |
| Can the workload perform the intended operation? | An approved observation of the operation | A bounded claim about that operation under the tested conditions. |

## Verified outcome and limits

The scoped metadata collection completed and its evidence was independently reviewed. The result supports observations within the assessed scope. Effective access across all paths, remediation and operational acceptance were outside that result.

## Transferable value

For an Azure integration or workload onboarding project, I can help define a least-privilege assessment, explain what each observation establishes and write a practical plan for verifying unresolved access questions.

## Further reading

[Azure role-based access control overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
