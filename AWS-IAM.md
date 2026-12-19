
# ☁️ AWS IAM MASTER HANDBOOK

### From Zero to Professional | DevOps & Platform Engineering | Enterprise IAM Architecture

<p align="center"> <img src="https://img.shields.io/badge/AWS-IAM-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS IAM"> <img src="https://img.shields.io/badge/DevOps-Platform_Engineering-2496ED?style=for-the-badge" alt="DevOps"> <img src="https://img.shields.io/badge/Level-Beginner_to_Advanced-success?style=for-the-badge" alt="Beginner to Advanced"> <img src="https://img.shields.io/badge/Focus-Enterprise_Architecture-blueviolet?style=for-the-badge" alt="Enterprise Architecture"> </p>

<p align="center"> <b>A practical, architecture-driven AWS IAM handbook covering workforce access, flexible engineering teams, multi-account AWS environments, DevOps automation, workload identities, enterprise security and production troubleshooting.</b> </p>

---

# 📌 ABOUT THIS HANDBOOK

This handbook is designed to take you from an absolute beginner to an engineer capable of designing, implementing, troubleshooting and explaining AWS IAM in real-world DevOps and Platform Engineering environments.

It is not based on the assumption that every company has a rigid organizational structure.

Modern companies operate differently:

- A startup might have three developers, one QA engineer and one DevOps engineer.
- A growing startup might have developers deploying their own services.
- A QA engineer might need access to deploy builds into a testing environment.
- A developer might need permission to restart a development ECS service and inspect application logs.
- A DevOps engineer might manage infrastructure but not have access to application secrets.
- An SRE might troubleshoot production without having unrestricted deployment permissions.
- An MNC might have hundreds of AWS accounts, centralized security, multiple engineering departments and shared networking infrastructure.

**IAM must accommodate these different operating models without giving everyone unrestricted access.**

This handbook uses one fictional company, **CloudNova**, whose architecture evolves as the company grows.

We will begin with a small startup and gradually transform it into a multi-account enterprise.

## 🎯 Learning Objectives

By completing this handbook, you should be able to:

- Understand IAM users, groups, roles and policies.
- Write and interpret IAM JSON policies.
- Design permissions for multiple users and overlapping groups.
- Build flexible startup and enterprise IAM architectures.
- Understand RBAC, ABAC and hybrid access models.
- Implement IAM Identity Center and SSO.
- Understand trust policies, STS and AssumeRole.
- Understand `iam:PassRole`.
- Implement permissions boundaries.
- Understand SCPs and RCPs.
- Design multi-account AWS environments.
- Implement cross-account access.
- Share AWS infrastructure using AWS RAM.
- Design centralized networking and shared services.
- Secure GitHub Actions and Jenkins pipelines.
- Implement workload identity for EC2, Lambda, ECS and EKS.
- Integrate IAM with KMS and Secrets Manager.
- Manage IAM through Terraform.
- Troubleshoot complex AccessDenied errors.
- Implement policy-as-code and continuous IAM governance.
- Answer practical DevOps and Platform Engineering interview questions.

---

# 📚 COMPLETE TABLE OF CONTENTS

|Part|Subject|Chapters|
|---|---|---|
|I|IAM Fundamentals|01–07|
|II|Real-World Workforce Access|08–17|
|III|Enterprise Multi-Account Architecture|18–28|
|IV|Advanced IAM Engineering|29–38|
|V|DevOps and Platform Integrations|39–52|
|VI|Security and Governance|53–62|
|VII|Interview Preparation and Practical Projects|63–70|

## Part I — IAM Fundamentals

1. Understanding AWS IAM
2. IAM Users, Groups, Roles and Policies
3. IAM Policy JSON
4. Actions, Resources and ARNs
5. Managed Policies vs Inline Policies
6. Identity-Based vs Resource-Based Policies
7. IAM Policy Evaluation Engine

## Part II — Real-World Workforce Access

8. Micro-Startup IAM Architecture
9. Growing Startup IAM Architecture
10. Scale-Up IAM Architecture
11. MNC IAM Architecture
12. RBAC, ABAC and Hybrid Access
13. Developer, QA, DevOps and SRE Permissions
14. Project-Based and Environment-Based Access
15. IAM Identity Center and SSO
16. Identity Lifecycle and SCIM
17. Temporary Access, Contractors and JIT

## Part III — Enterprise Multi-Account Architecture

18. AWS Organizations
19. Organizational Units and Account Design
20. AWS Control Tower
21. Cross-Account AssumeRole
22. Resource-Based Cross-Account Access
23. AWS Resource Access Manager
24. Shared Services Architecture
25. Centralized Security and Logging
26. SCP and RCP
27. Permissions Boundaries
28. Data Perimeter Architecture

## Part IV — Advanced IAM Engineering

29. Trust Policies
30. STS and Temporary Credentials
31. Session Policies and Session Tags
32. Source Identity and External ID
33. iam:PassRole
34. Conditions and Advanced Policy Operators
35. Resource Policy Evaluation Exceptions
36. VPC Endpoint Policies
37. KMS Policies and Grants
38. Secrets Manager Access

## Part V — DevOps and Platform Engineering

39. GitHub Actions OIDC
40. Jenkins Workload Identity
41. Multi-Account CI/CD
42. Build, Deployment and Infrastructure Roles
43. Terraform IAM
44. CloudFormation IAM
45. EC2 Instance Profiles
46. Lambda Execution Roles
47. ECS Task and Execution Roles
48. EKS Pod Identity and IRSA
49. ECR Cross-Account Access
50. S3, SQS, SNS and EventBridge
51. RDS IAM Authentication
52. Systems Manager and Server Administration

## Part VI — Security and Governance

53. IAM Security Best Practices
54. CloudTrail and IAM Auditing
55. IAM Access Analyzer
56. Unused Permissions
57. Policy-as-Code
58. Automated Policy Validation
59. Privilege Escalation Prevention
60. Emergency Access and Break-Glass
61. Periodic Access Reviews
62. Continuous Compliance

## Part VII — Interview and Practical Preparation

63. Top 25 IAM Interview Questions
64. Advanced IAM Interview Questions
65. 15 Real-World Production Scenarios
66. 10 Hands-On Labs
67. Enterprise Capstone Project
68. Troubleshooting Decision Trees
69. Seven-Day Revision Guide
70. One-Page Cheat Sheet

---

# PART I — IAM FUNDAMENTALS

# 01. UNDERSTANDING AWS IAM

## 1.1 What is IAM?

IAM stands for Identity and Access Management.

It is the AWS service used to control:

- Who can access AWS.
- What actions they can perform.
- Which resources they can access.
- Under what conditions access is allowed.

Imagine a company with:

|Employee|Responsibility|
|---|---|
|Developer|Develops applications|
|QA Engineer|Tests applications|
|DevOps Engineer|Manages deployment|
|SRE|Monitors reliability|
|DBA|Manages databases|
|Security Engineer|Audits security|
|Finance|Reviews AWS costs|

Should all these employees receive administrator access?

No.

Each person needs permissions corresponding to their actual responsibilities.

## 1.2 Four Fundamental IAM Questions

Every authorization design should answer:

1. WHO is accessing AWS?
2. WHAT action are they trying to perform?
3. WHICH resource are they accessing?
4. UNDER WHAT CONDITIONS should the action be permitted?

Example:

A QA engineer can deploy a new application version to a testing ECS service but cannot modify production IAM roles.

That is IAM authorization.

## 1.3 Authentication vs Authorization

|Authentication|Authorization|
|---|---|
|Who are you?|What can you access?|
|Verifies identity|Determines permissions|
|SSO, login, federation|IAM policies and resource permissions|
|MFA|Allow and Deny decisions|

Example:

An employee signs in through the company's identity provider.

Authentication verifies the employee.

IAM Identity Center and AWS authorization policies determine which AWS accounts and resources that employee can access.

## 1.4 Important Distinction: Human vs Workload Identity

AWS access is not limited to employees.

There are several types of principals:

|Principal|Example|
|---|---|
|Human|Developer|
|Workload|ECS application|
|Pipeline|GitHub Actions|
|AWS service|Lambda service|
|External system|Vendor application|
|Cross-account role|Central deployment role|

A good IAM architecture treats these identities separately.

---

# 02. IAM USERS, GROUPS, ROLES AND POLICIES

## 2.1 IAM User

An IAM user represents an identity inside an AWS account.

Example:

text

```
AWS ACCOUNT
    |
    +---- john
    +---- david
    +---- mike
```

IAM users can have:

- Console passwords.
- Access keys.
- Attached identity-based policies.
- Group memberships.

Modern recommendation:

Use federation and IAM Identity Center for workforce access instead of creating permanent IAM users for every employee.

IAM users remain relevant in legacy environments and specific exceptional use cases.

## 2.2 IAM Groups

An IAM group is a collection of IAM users.

text

```
DEVELOPERS
    |
    +---- John
    +---- David
    +---- Sarah
```

Attach a policy to the Developers group.

All group members receive the permissions granted through that policy.

### Can one user belong to multiple groups?

Yes.

text

```
                   JOHN
                     |
          +----------+----------+
          |          |          |
      Developers   Project A   QA Support
```

John receives applicable permissions through all three groups.

This is useful when employees work across different projects.

### Can IAM groups contain other groups?

No.

IAM groups cannot be nested.

## 2.3 IAM Roles

A role is an identity that trusted principals can assume.

It provides temporary credentials.

mermaid

```
flowchart TD
    A[Developer] --> B[AssumeRole]
    B --> C[DeploymentRole]
    C --> D[Deploy Application]
```

Roles are used for:

- EC2.
- Lambda.
- ECS.
- EKS.
- Jenkins.
- GitHub Actions.
- Cross-account access.
- Third-party integrations.

## 2.4 IAM Policies

Policies are JSON documents that define permissions.

Example:

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-data/*"
    }
  ]
}
```

Meaning:

Allow reading objects in the specified S3 bucket.

## 2.5 Comparison

|Component|Purpose|
|---|---|
|IAM User|Individual AWS identity|
|IAM Group|Collection of IAM users|
|IAM Role|Assumable identity|
|IAM Policy|Permission document|
|Trust Policy|Defines who can assume a role|
|STS|Issues temporary credentials|

**Remember:** A role is not a group, and a group cannot assume a role merely because it contains users.

---

# 03. UNDERSTANDING IAM POLICY JSON

This is one of the most important DevOps interview topics.

## 3.1 Standard Structure

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3Read",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::company-data/*"
      ]
    }
  ]
}
```

## 3.2 Understand Each Element

|Element|Meaning|
|---|---|
|Version|Policy language version|
|Statement|Permission statement|
|Sid|Optional statement identifier|
|Effect|Allow or Deny|
|Action|AWS API actions|
|NotAction|Excluded actions|
|Resource|Resource ARN|
|NotResource|Excluded resources|
|Principal|Used in applicable resource-based policies|
|NotPrincipal|Principal exclusion in applicable resource policies|
|Condition|Additional authorization requirements|

## 3.3 Allow Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-data/*"
    }
  ]
}
```

## 3.4 Deny Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::company-data/*"
    }
  ]
}
```

## 3.5 Multiple Statements

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowRead",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::company-data",
        "arn:aws:s3:::company-data/*"
      ]
    },
    {
      "Sid": "DenyDelete",
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::company-data/*"
    }
  ]
}
```

A policy can contain multiple statements with different actions, resources and conditions.

## 3.6 Important Policy Writing Rules

- Use specific actions.
- Scope resources.
- Avoid unnecessary wildcards.
- Separate unrelated permissions.
- Use conditions where appropriate.
- Avoid placing unrelated access requirements in one enormous policy.
- Validate policies before deployment.

---

# 04. ACTIONS, RESOURCES AND ARNs

## 4.1 ARN Structure

General format:

text

```
arn:partition:service:region:account-id:resource
```

Examples:

text

```
arn:aws:s3:::company-data

arn:aws:s3:::company-data/*

arn:aws:iam::111122223333:role/DeploymentRole

arn:aws:ec2:ap-south-1:111122223333:instance/i-1234567890
```

## 4.2 Common AWS Actions

|Service|Action|Meaning|
|---|---|---|
|S3|s3:GetObject|Read object|
|S3|s3:PutObject|Upload object|
|S3|s3:DeleteObject|Delete object|
|S3|s3:ListBucket|List bucket|
|EC2|ec2:DescribeInstances|View instances|
|EC2|ec2:StartInstances|Start instances|
|ECS|ecs:UpdateService|Update service|
|ECR|ecr:PutImage|Push image|
|Lambda|lambda:InvokeFunction|Invoke function|
|IAM|iam:PassRole|Pass role to service|
|STS|sts:AssumeRole|Assume role|
|Secrets Manager|secretsmanager:GetSecretValue|Read secret|
|KMS|kms:Decrypt|Decrypt data|

## 4.3 Important S3 Distinction

Bucket ARN:

text

```
arn:aws:s3:::company-data
```

Object ARN:

text

```
arn:aws:s3:::company-data/*
```

Typically:

- `s3:ListBucket` uses the bucket ARN.
- `s3:GetObject` uses the object ARN.
- `s3:PutObject` uses the object ARN.

A common beginner mistake is using the bucket ARN for every S3 operation.

---

# 05. MANAGED POLICIES VS INLINE POLICIES

|Policy|Explanation|
|---|---|
|AWS managed|Maintained by AWS|
|Customer managed|Created and maintained by your organization|
|Inline|Embedded directly in an IAM identity|

## AWS Managed Policies

Example:

`ReadOnlyAccess`

These are convenient but can be broader than the intended workload requirement.

Review their scope before attachment.

## Customer Managed Policies

Examples:

text

```
CompanyDeveloperPolicy
CompanyDeploymentPolicy
CompanySecurityAuditPolicy
CompanyQAEnvironmentPolicy
```

Advantages:

- Reusable.
- Version controlled.
- Easier to review.
- Easier to maintain.
- Suitable for centralized governance.

## Inline Policies

Useful when a permission is tightly coupled to one identity.

However, reusable customer-managed policies are generally easier to govern at scale.

## Real-World Recommendation

Do not create a separate policy for every employee.

Build reusable permission components and assign them through appropriate roles, groups or permission sets.

---

# 06. IDENTITY-BASED VS RESOURCE-BASED POLICIES

## 6.1 Identity-Based Policy

Attached to:

- IAM user.
- IAM group.
- IAM role.

Example:

A deployment role can upload build artifacts to S3.

## 6.2 Resource-Based Policy

Attached to an AWS resource.

Examples:

- S3 bucket policy.
- SQS queue policy.
- SNS topic policy.
- KMS key policy.
- Lambda resource policy.

Example:

An S3 bucket allows a specific external AWS account to read approved objects.

## 6.3 Comparison

|Identity-Based|Resource-Based|
|---|---|
|Attached to identity|Attached to resource|
|Describes permissions of identity|Describes access to resource|
|Principal generally implicit|Principal specified|
|Role policy|Bucket policy|

## 6.4 Cross-Account Example

Account A:

text

```
111122223333
```

Account B:

text

```
444455556666
```

Account B owns an S3 bucket.

Account A needs to read objects.

A typical design includes:

1. Identity policy in Account A.
2. Bucket policy in Account B.
3. Applicable KMS permissions if encrypted with a customer-managed key.
4. Applicable organization restrictions.
5. Service-specific requirements.

Cross-account authorization must be correctly configured on the relevant sides.

---

# 07. IAM POLICY EVALUATION ENGINE

**Priority: Critical — One of the most important interview subjects.**

AWS supports multiple policy types.

These include:

- Identity-based policies.
- Resource-based policies.
- Permissions boundaries.
- SCPs.
- RCPs.
- Session policies.
- VPC endpoint policies.
- Service-specific resource policies.

Do not treat authorization as a simple universal intersection of every policy.

The result depends on the principal, resource, account relationship and policy type.

## 7.1 Basic Rules

1. Requests are generally implicitly denied by default.
2. An applicable Allow is required.
3. An applicable explicit Deny overrides an Allow.
4. Permissions boundaries limit applicable identity-based permissions.
5. SCPs establish organizational principal guardrails.
6. RCPs establish organizational resource guardrails.
7. Resource-based policies can independently grant access where AWS evaluation rules permit.
8. Session policies restrict applicable session permissions.

## 7.2 Basic Example

Policy A:

json

```
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

Policy B:

json

```
{
  "Effect": "Deny",
  "Action": "s3:DeleteObject",
  "Resource": "*"
}
```

Result:

The applicable S3 delete request is denied.

## 7.3 Policy Combination

|Policy combination|General behavior|
|---|---|
|Identity policy + same-account resource policy|Applicable grants can combine|
|Identity policy + boundary|Boundary limits identity permissions|
|Identity policy + session policy|Session policy limits applicable session permissions|
|Identity policy + SCP|Organization principal restrictions apply|
|Resource + RCP|Organization resource restrictions apply|
|VPC endpoint policy|Additional restriction for requests through endpoint|

Explicit Deny overrides applicable Allows.

## 7.4 Advanced Resource Policy Exception

This is a frequently misunderstood topic.

Consider two resource-policy grants.

**Grant A: IAM role ARN**

json

```
{
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::111122223333:role/DeveloperRole"
  },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::company-data/*"
}
```

**Grant B: Specific role-session ARN**

json

```
{
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:sts::111122223333:assumed-role/DeveloperRole/DeveloperSession"
  },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::company-data/*"
}
```

These grants can be evaluated differently.

A resource-based policy granting directly to a role session can grant permissions that are not limited by an implicit Deny in the role's identity policy, permissions boundary or session policy.

A grant to the IAM role ARN follows different boundary and session-policy behavior.

This is why resource-policy principal types matter.

**Interview takeaway:** Never assume every resource-based permission is automatically constrained by an implicit Deny in every identity policy or boundary.

## 7.5 Explicit Deny vs Implicit Deny

|Implicit Deny|Explicit Deny|
|---|---|
|No applicable Allow|Applicable Deny statement|
|Default behavior|Explicit policy instruction|
|Can be overcome by another applicable grant in some authorization paths|Overrides applicable Allows|

## 7.6 Troubleshooting Evaluation

When access fails, inspect:

1. Actual principal.
2. Action.
3. Resource.
4. Identity policy.
5. Resource policy.
6. Explicit Deny.
7. Permissions boundary.
8. SCP.
9. RCP.
10. Session policy.
11. VPC endpoint policy.
12. KMS authorization.
13. Service-specific authorization.

---

# PART II — REAL-WORLD WORKFORCE ACCESS

# 08. MICRO-STARTUP IAM ARCHITECTURE

Let's introduce our fictional company.

## CloudNova: Stage 1

The company has:

- 3 Developers.
- 1 QA Engineer.
- 1 DevOps Engineer.
- 1 Founder.

There is only one AWS account.

mermaid

```
flowchart TD
    A[CloudNova] --> B[AWS Account]
    B --> C[Development Resources]
    B --> D[Testing Resources]
    B --> E[Production Resources]
    A --> F[Small Engineering Team]
```

## 8.1 How Should Access Work?

A startup does not necessarily have separate departments with completely isolated responsibilities.

For example:

|Employee|Responsibilities|Required access|
|---|---|---|
|Developer A|Application development|Development deployment|
|Developer B|Backend and debugging|Development logs and S3|
|QA|Testing and verification|Testing deployment and logs|
|DevOps|Infrastructure and CI/CD|Infrastructure and deployment|
|Founder|Business oversight|Billing and selected read-only access|

## 8.2 Example: QA Needs Deployment Access

A common mistake is assuming QA should only receive read-only access.

Suppose QA needs to:

- Deploy a test build.
- Restart a testing service.
- Read application logs.
- Inspect ECS task health.
- Access approved test artifacts.

A QA role might require:

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "InspectTestingEnvironment",
      "Effect": "Allow",
      "Action": [
        "ecs:DescribeServices",
        "ecs:DescribeTasks",
        "ecs:ListTasks",
        "logs:DescribeLogStreams",
        "logs:GetLogEvents",
        "logs:FilterLogEvents"
      ],
      "Resource": "*"
    },
    {
      "Sid": "UpdateTestingService",
      "Effect": "Allow",
      "Action": [
        "ecs:UpdateService"
      ],
      "Resource": "arn:aws:ecs:ap-south-1:111122223333:service/testing-cluster/testing-api"
    }
  ]
}
```

This is an illustrative starting policy, not a complete ECS deployment policy.

The engineer may need additional permissions for task definitions, deployment tooling or passing an execution role.

The important lesson:

**Access should follow the required operation, not merely the employee's job title.**

## 8.3 Should Startups Use IAM Users?

A startup can begin with a simple structure, but it should still establish good identity practices.

Prefer:

- Identity Center when practical.
- MFA.
- Individual identities.
- Workload roles.
- Temporary credentials.
- GitHub OIDC.
- Separate production and development resources.

Avoid sharing one administrator account among all engineers.

---

# 09. GROWING STARTUP IAM ARCHITECTURE

CloudNova now has:

- 12 developers.
- 3 QA engineers.
- 2 DevOps engineers.
- 1 SRE.
- 1 DBA.

The company has multiple projects.

## 9.1 New Problem

Developers work across different applications.

text

```
Project Alpha
    |
    +-- Developer A
    +-- Developer B
    +-- QA A

Project Beta
    |
    +-- Developer C
    +-- Developer D
    +-- QA B
```

A single DeveloperPolicy is no longer sufficient.

## 9.2 Introduce Capability-Based Access

Instead of only defining:

text

```
Developer
QA
DevOps
```

Introduce reusable capabilities:

text

```
ApplicationLogsRead
DevelopmentDeploy
TestingDeploy
ArtifactUpload
ECSServiceRestart
S3ProjectReadWrite
RDSDevelopmentAccess
CloudWatchMetricsRead
```

An engineer receives the combination required for their responsibilities.

## 9.3 Example

Developer A:

text

```
Developer A
    |
    +-- ProjectAlpha
    +-- DevelopmentDeploy
    +-- ApplicationLogsRead
```

QA A:

text

```
QA A
    |
    +-- ProjectAlpha
    +-- TestingDeploy
    +-- TestArtifactRead
    +-- ApplicationLogsRead
```

DevOps:

text

```
DevOps
    |
    +-- InfrastructureManagement
    +-- DevelopmentDeploy
    +-- TestingDeploy
    +-- MonitoringAccess
```

These are conceptual permission components. In AWS, implement them through appropriately scoped roles, policies and Identity Center permission sets rather than treating arbitrary permission labels as native IAM groups.

## 9.4 Access Matrix

|Capability|Developer|QA|DevOps|SRE|
|---|---|---|---|---|
|Development deployment|Yes|Optional|Yes|Optional|
|Testing deployment|Optional|Yes|Yes|Optional|
|Application logs|Yes|Yes|Yes|Yes|
|Infrastructure changes|Limited|No|Yes|Controlled|
|Production read-only|Optional|Optional|Yes|Yes|
|Production deployment|Through pipeline|Through approved workflow|Controlled|Controlled|
|IAM administration|No|No|Restricted|No|

The actual matrix should be based on business requirements.

---

# 10. SCALE-UP IAM ARCHITECTURE

CloudNova now has:

- 60 engineers.
- Multiple applications.
- Multiple teams.
- Separate AWS environments.
- Centralized CI/CD.

We now introduce multiple AWS accounts.

mermaid

```
flowchart TD
    A[CloudNova AWS Organization]
    A --> B[Management]
    A --> C[Security]
    A --> D[Development]
    A --> E[Testing]
    A --> F[Staging]
    A --> G[Production]
    A --> H[Shared Services]
```

## 10.1 Why Multiple Accounts?

Separate accounts provide:

- Stronger isolation.
- Independent billing boundaries.
- Different operational responsibilities.
- Reduced accidental production access.
- Different security controls.
- Independent service quotas.
- Better organizational governance.

## 10.2 Example Access Matrix

|Team|Development|Testing|Staging|Production|
|---|---|---|---|---|
|Developers|Write/deploy|Limited|Read|No routine admin|
|QA|Test access|Deploy/test|Test access|Approved testing only|
|DevOps|Deploy/manage|Deploy/manage|Deploy/manage|Controlled deployment|
|SRE|Monitor|Monitor|Monitor|Troubleshoot|
|DBA|Development DB|Testing DB|Restricted DB|Controlled DB|
|Security|Audit|Audit|Audit|Audit|
|Finance|Billing|Billing|Billing|Billing|

Notice that access is not necessarily based on one department-to-one-account relationship.

The same employee may have different capabilities in different accounts.

---

# 11. MNC IAM ARCHITECTURE

A large enterprise may have:

- Multiple business units.
- Thousands of employees.
- Multiple AWS Organizations.
- Hundreds of AWS accounts.
- Central security teams.
- Central networking teams.
- Shared platform services.
- External contractors.
- Multiple identity providers.

## 11.1 Enterprise Architecture

mermaid

```
flowchart TD
    A[Corporate Identity Provider]
    A --> B[IAM Identity Center]
    B --> C[Workforce Groups]
    C --> D[Permission Sets]
    D --> E[AWS Organizations]
    E --> F[Security OU]
    E --> G[Infrastructure OU]
    E --> H[Application OU]
    E --> I[Sandbox OU]
    F --> J[Security Account]
    F --> K[Log Archive Account]
    G --> L[Network Account]
    G --> M[Shared Services Account]
    H --> N[Development Accounts]
    H --> O[Production Accounts]
    I --> P[Developer Sandbox]
```

## 11.2 Enterprise Identity Model

The company may use:

- Microsoft Entra ID.
- Okta.
- Another corporate identity provider.
- IAM Identity Center.
- SCIM provisioning.
- SAML federation.

Users are managed centrally.

AWS account assignments are controlled through Identity Center.

## 11.3 Important Design Principle

Do not create one IAM policy per department and assume the design will scale.

Separate:

1. Identity.
2. Organizational role.
3. Project membership.
4. Environment access.
5. Deployment capability.
6. Administrative responsibility.
7. Temporary elevated access.

These dimensions can overlap.

---

# 12. RBAC, ABAC AND HYBRID ACCESS

## 12.1 RBAC

Role-Based Access Control.

Permissions are associated with roles or responsibilities.

text

```
Developer -> Developer capabilities
QA        -> Testing capabilities
DevOps    -> Deployment capabilities
DBA       -> Database capabilities
```

Advantages:

- Easy to understand.
- Straightforward governance.
- Good for standardized responsibilities.

Disadvantages:

- Can create too many roles.
- Can become difficult when teams overlap.
- Requires maintenance as responsibilities change.

## 12.2 ABAC

Attribute-Based Access Control.

Permissions depend on attributes.

Examples:

text

```
Department=Engineering
Project=Alpha
Environment=Dev
CostCenter=1001
```

A user or role may have:

text

```
Project=Alpha
Environment=Dev
```

A resource may have:

text

```
Project=Alpha
Environment=Dev
```

An ABAC policy can compare the principal and resource attributes.

Example:

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProjectScopedAccess",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::company-projects/${aws:PrincipalTag/Project}/*"
    }
  ]
}
```

This example scopes access using a principal tag in the resource ARN.

## 12.3 Hybrid RBAC and ABAC

This is often the most practical approach.

Example:

text

```
Developer role
    +
Project=Alpha
    +
Environment=Dev
```

The role establishes the capability.

The attributes narrow the resource scope.

## 12.4 Important Security Requirement

Protect authorization-related tags.

If an engineer can freely change their own `Project` or `Environment` tags, they may be able to obtain access to other projects.

Tag governance must include:

- Restricted tag modification.
- Approved tag values.
- Controlled provisioning.
- Resource tagging standards.
- Auditing.
- Prevention of unauthorized privilege changes.

---

# 13. DEVELOPER, QA, DEVOPS AND SRE PERMISSIONS

This chapter is particularly important for DevOps interviews.

## 13.1 Developer

Possible responsibilities:

- Deploy application code.
- Read application logs.
- Restart development services.
- Upload development artifacts.
- Inspect metrics.
- Access development databases.

They generally should not receive unrestricted IAM administration.

## 13.2 QA Engineer

Possible responsibilities:

- Deploy test builds.
- Run integration tests.
- Restart testing services.
- Read logs.
- Inspect ECS tasks.
- Access test databases.
- Upload test artifacts.

QA may need more than read-only access.

## 13.3 DevOps Engineer

Possible responsibilities:

- Manage infrastructure.
- Maintain deployment pipelines.
- Update ECS services.
- Manage ECR repositories.
- Provision approved resources.
- Maintain Terraform.
- Troubleshoot infrastructure.

DevOps does not automatically need unrestricted production administrator permissions.

## 13.4 SRE

Possible responsibilities:

- Read production metrics.
- Inspect logs.
- Investigate incidents.
- Execute approved operational runbooks.
- Restart specific services.
- Manage incident automation.

An SRE may need temporary elevated permissions during an incident.

## 13.5 DBA

Possible responsibilities:

- Manage database infrastructure.
- Configure backups.
- Monitor database health.
- Perform migrations.
- Access database administration tools.

AWS infrastructure permissions and database-level permissions should be considered separately.

## 13.6 Security Engineer

Possible responsibilities:

- Read CloudTrail.
- Review IAM policies.
- Inspect security findings.
- Investigate configuration changes.
- Review external access.
- Audit production resources.

Audit access does not necessarily mean administrator access.

---

# 14. PROJECT-BASED AND ENVIRONMENT-BASED ACCESS

Suppose CloudNova has:

text

```
Project Alpha
Project Beta
Project Gamma
```

Each project has:

text

```
Development
Testing
Staging
Production
```

A developer may work on Alpha and Beta.

A QA engineer may work on Alpha and Gamma.

A DevOps engineer may maintain deployment pipelines for all projects.

## 14.1 Example Permission Design

|User|Project|Environment|Capability|
|---|---|---|---|
|John|Alpha|Development|Deploy|
|John|Beta|Development|Logs|
|Sarah|Alpha|Testing|Deploy|
|Sarah|Gamma|Testing|Test|
|Mike|All approved|Staging|Deployment|
|Alex|All|Production|Audit|

This is more realistic than assigning one permission set to every employee based solely on department.

## 14.2 Recommended Design

Use:

- Identity Center groups for workforce organization.
- Permission sets for reusable account access.
- ABAC for supported dynamic resource scoping.
- Dedicated deployment roles.
- Resource policies for resource sharing.
- Temporary elevation for exceptional tasks.

Do not force every dimension into one giant policy.

---

# 15. IAM IDENTITY CENTER AND SSO

## 15.1 What Is IAM Identity Center?

IAM Identity Center provides centralized workforce access to multiple AWS accounts and supported applications.

It is particularly useful for organizations with multiple accounts.

## 15.2 Architecture

mermaid

```
flowchart TD
    A[Corporate Identity Provider]
    A --> B[IAM Identity Center]
    B --> C[Groups]
    C --> D[Permission Sets]
    D --> E[Development Account]
    D --> F[Testing Account]
    D --> G[Production Account]
    E --> H[Provisioned IAM Role]
    F --> I[Provisioned IAM Role]
    G --> J[Provisioned IAM Role]
```

## 15.3 Important Components

|Component|Purpose|
|---|---|
|Identity source|Where workforce identities originate|
|Users|Individual employees|
|Groups|Collections of users|
|Permission sets|Reusable AWS account access configuration|
|Account assignments|Connect users/groups and permission sets to accounts|
|Provisioned roles|IAM roles created in assigned accounts|
|Attributes|Context for attribute-based access control|

## 15.4 Identity Sources

Organizations may use:

1. Identity Center's built-in identity store.
2. External SAML identity provider.
3. Active Directory integration through supported configurations.

## 15.5 SCIM

SCIM stands for System for Cross-domain Identity Management.

It supports identity provisioning and synchronization.

Example:

text

```
Employee joins company
       |
Corporate Identity Provider
       |
SCIM Provisioning
       |
IAM Identity Center
       |
AWS Account Assignment
```

When an employee leaves, the identity lifecycle process should remove or disable access appropriately.

Do not assume every identity change automatically removes every independently created AWS permission. Review the complete lifecycle.

## 15.6 Permission Sets

Example:

text

```
Developer
QAEngineer
DevOpsDeployment
SecurityAudit
ProductionReadOnly
DatabaseAdministrator
BillingReadOnly
```

A permission set can contain:

- AWS managed policies.
- Customer-managed policy references.
- Inline policy.
- Permissions boundary configuration.
- Session duration settings.

When assigned to an account, Identity Center provisions the corresponding IAM role.

## 15.7 Example Assignments

|Group|Permission Set|Account|
|---|---|---|
|Developers|Developer|Development|
|Developers|ReadOnly|Testing|
|QA|TestingEngineer|Testing|
|QA|ReadOnly|Development|
|DevOps|Deployment|Development|
|DevOps|Deployment|Staging|
|Security|SecurityAudit|Appropriate accounts|
|Finance|BillingReadOnly|Billing account|

## 15.8 Important Distinction

IAM groups and Identity Center groups are different.

|IAM Group|Identity Center Group|
|---|---|
|Contains IAM users|Represents workforce users|
|Account-level IAM construct|Centralized identity construct|
|Used for IAM user permissions|Used for account/application assignments|
|Cannot contain roles|Supports workforce access workflows|

---

# 16. IDENTITY LIFECYCLE AND SCIM

A proper IAM architecture must cover the employee lifecycle.

## 16.1 Joiner

An employee joins.

Process:

1. Create corporate identity.
2. Assign department and project attributes.
3. Provision Identity Center access.
4. Assign approved groups.
5. Assign AWS accounts and permission sets.
6. Verify MFA and access.
7. Record approval.

## 16.2 Mover

An employee changes teams.

Example:

text

```
Developer -> SRE
```

Process:

1. Remove old project assignments.
2. Remove outdated permissions.
3. Add new group membership.
4. Provision new account assignments.
5. Review temporary access.
6. Verify effective permissions.

A common security problem is permission accumulation.

## 16.3 Leaver

An employee leaves.

Process:

1. Disable corporate identity.
2. Revoke active sessions where applicable.
3. Remove Identity Center assignments.
4. Disable or remove exceptional IAM credentials.
5. Rotate shared credentials if any exist.
6. Review owned automation and resources.
7. Preserve audit records.

---

# 17. TEMPORARY ACCESS, CONTRACTORS AND JIT

## 17.1 What Is Just-in-Time Access?

Just-in-Time access provides elevated permissions only when needed and for a limited period.

Example:

A developer needs to investigate a production issue.

Instead of permanent production access:

text

```
Normal access
    |
    v
Request elevation
    |
Approval
    |
Temporary role/session
    |
Perform approved task
    |
Session expires
```

## 17.2 Contractor Access

A contractor should receive:

- A dedicated identity.
- A defined sponsor.
- Project-specific access.
- Expiration or review date.
- MFA.
- Temporary credentials.
- Restricted account assignments.

## 17.3 External ID

External ID is particularly useful in third-party role-assumption scenarios.

It helps protect against the confused deputy problem.

Example trust policy:

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:role/ExternalVendorRole"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "cloudnova-vendor-project-123"
        }
      }
    }
  ]
}
```

Use unique external IDs for appropriate third-party integrations.

An external ID is not a substitute for authentication or authorization.

---

# PART III — ENTERPRISE MULTI-ACCOUNT ARCHITECTURE

# 18. AWS ORGANIZATIONS

AWS Organizations centrally manages multiple AWS accounts.

## 18.1 Why Multiple Accounts?

- Security isolation.
- Environment separation.
- Centralized billing.
- Organizational governance.
- Reduced operational risk.
- Independent workloads.
- Resource ownership boundaries.

## 18.2 Architecture

mermaid

```
flowchart TD
    A[AWS Organization]
    A --> B[Management Account]
    A --> C[Security OU]
    A --> D[Infrastructure OU]
    A --> E[Applications OU]
    A --> F[Sandbox OU]
    C --> G[Security Account]
    C --> H[Log Archive Account]
    D --> I[Network Account]
    D --> J[Shared Services Account]
    E --> K[Development Account]
    E --> L[Testing Account]
    E --> M[Production Account]
```

## 18.3 Management Account

The management account owns the organization.

It should not be used as an ordinary workload account.

Protect it carefully.

## 18.4 Member Accounts

Separate accounts should host different operational responsibilities.

Examples:

- Development.
- Testing.
- Production.
- Security.
- Networking.
- Shared services.
- Logging.

---

# 19. ORGANIZATIONAL UNITS AND ACCOUNT DESIGN

An Organizational Unit is a logical grouping of AWS accounts.

Example:

text

```
Organization
    |
    +-- Security OU
    |      |
    |      +-- Security Account
    |      +-- Log Archive
    |
    +-- Infrastructure OU
    |      |
    |      +-- Network Account
    |      +-- Shared Services
    |
    +-- Application OU
    |      |
    |      +-- Development
    |      +-- Testing
    |      +-- Production
    |
    +-- Sandbox OU
```

## 19.1 SCP Inheritance

Policies attached to an OU can affect its child accounts.

A child OU or account can have additional policies.

The effective SCP permissions are determined by applicable policy inheritance and attachment.

## 19.2 Design Principle

Separate accounts based on meaningful isolation and governance requirements.

Do not create a new account for every small permission difference.

Conversely, do not place every workload into one account simply because it is easier to manage.

---

# 20. AWS CONTROL TOWER

AWS Control Tower helps establish and govern a multi-account landing zone.

## 20.1 What Is a Landing Zone?

A landing zone is a foundational multi-account AWS environment.

It commonly includes:

- Management account.
- Audit/security account.
- Log archive account.
- Organizational structure.
- Centralized governance.
- Account provisioning.
- Preventive and detective controls.

## 20.2 Architecture

mermaid

```
flowchart TD
    A[AWS Control Tower]
    A --> B[Management]
    A --> C[Log Archive]
    A --> D[Audit]
    A --> E[Application Accounts]
    E --> F[Development]
    E --> G[Testing]
    E --> H[Production]
```

## 20.3 Control Types

|Control|Purpose|
|---|---|
|Preventive|Restricts prohibited actions|
|Detective|Detects configuration violations|
|Proactive|Evaluates configurations before provisioning in supported workflows|

## 20.4 Interview Question

What is the difference between AWS Organizations and Control Tower?

**Answer:**

AWS Organizations provides multi-account management and policy-based governance.

Control Tower provides a managed approach to establishing and governing a multi-account landing zone using AWS Organizations and other AWS services.

---

# 21. CROSS-ACCOUNT ASSUMEROLE

Suppose a centralized pipeline deploys applications into several accounts.

mermaid

```
flowchart LR
    A[CI/CD Account]
    B[Development Account]
    C[Testing Account]
    D[Production Account]
    A -->|AssumeRole| B
    A -->|AssumeRole| C
    A -->|AssumeRole| D
```

## 21.1 Target Account Role

Create a role in the target account.

Example:

text

```
DeploymentRole
```

Trust policy:

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:role/CentralPipelineRole"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## 21.2 Source Account Permission

The source role needs permission to assume the target role.

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::444455556666:role/DeploymentRole"
    }
  ]
}
```

## 21.3 Target Role Permissions

Attach the required deployment permissions to the target role.

Do not attach unrestricted administrator permissions simply because it is a deployment role.

## 21.4 CLI

bash

```
aws sts assume-role \
  --role-arn arn:aws:iam::444455556666:role/DeploymentRole \
  --role-session-name CloudNovaDeployment
```

Check the resulting identity:

bash

```
aws sts get-caller-identity
```

---

# 22. RESOURCE-BASED CROSS-ACCOUNT ACCESS

Not every sharing requirement requires AssumeRole.

Some AWS services support resource-based access.

Example:

An S3 bucket in Account B allows a role from Account A to read objects.

Bucket policy:

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowApprovedExternalRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:role/ApplicationRole"
      },
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::cloudnova-shared-data/*"
    }
  ]
}
```

For cross-account access, the source principal also generally needs an identity policy permitting the action.

For SSE-KMS encrypted objects, KMS authorization must also be configured.

## 22.1 AssumeRole vs Resource Policy

|AssumeRole|Resource Policy|
|---|---|
|Principal assumes another identity|Principal accesses shared resource|
|Useful for broad target-account tasks|Useful for specific resource access|
|Temporary target-role credentials|Resource-specific authorization|
|Centralized target-role permissions|Resource owner controls access|

Choose the approach based on the service and business requirement.

---

# 23. AWS RESOURCE ACCESS MANAGER

AWS RAM stands for Resource Access Manager.

It allows supported resources to be shared across accounts.

Examples include:

- Transit Gateways.
- Subnets.
- Route 53 Resolver resources.
- Some other supported infrastructure resources.

## 23.1 Example

mermaid

```
flowchart TD
    A[Network Account]
    A --> B[Transit Gateway]
    B --> C[AWS RAM Resource Share]
    C --> D[Development Account]
    C --> E[Testing Account]
    C --> F[Production Account]
```

The network account owns the Transit Gateway.

Other accounts attach their VPCs to the shared infrastructure, subject to the resource's sharing model and permissions.

## 23.2 RAM vs IAM

|IAM|AWS RAM|
|---|---|
|Controls authorization|Shares supported resources|
|Defines what principals can do|Makes resources available to other accounts|
|Policies and roles|Resource shares|

RAM does not replace IAM authorization.

A shared resource still has its own access and operational controls.

---

# 24. SHARED SERVICES ARCHITECTURE

Large organizations commonly centralize some infrastructure.

Examples:

- Container registries.
- Monitoring.
- Logging.
- DNS.
- CI/CD tooling.
- Artifact repositories.
- Networking.
- Security services.

## 24.1 Example

mermaid

```
flowchart TD
    A[AWS Organization]
    A --> B[Shared Services Account]
    A --> C[Development]
    A --> D[Testing]
    A --> E[Production]
    B --> F[Central ECR]
    B --> G[CI/CD]
    B --> H[Monitoring]
    B --> I[Shared DNS]
    C --> F
    D --> F
    E --> F
```

## 24.2 Example: Central ECR

A central account stores Docker images.

Other accounts need permission to pull approved images.

This generally requires:

1. Repository resource policy.
2. Consumer identity permissions.
3. ECR authentication permissions.
4. Cross-account repository access.
5. Appropriate KMS permissions if customer-managed encryption is used.

## 24.3 Important Distinction

Resource sharing is not the same as giving every account administrative access to the owner account.

Give consumer accounts only the permissions needed to use the shared resource.

---

# 25. CENTRALIZED SECURITY AND LOGGING

A typical enterprise separates security and logging responsibilities.

mermaid

```
flowchart TD
    A[Development Account]
    B[Testing Account]
    C[Production Account]
    A --> D[Central Logging]
    B --> D
    C --> D
    D --> E[Log Archive Account]
    D --> F[Security Account]
```

## 25.1 CloudTrail

CloudTrail records AWS API activity.

It helps investigate:

- Who changed an IAM policy?
- Who assumed a role?
- Who deleted a resource?
- Who modified a security group?
- Which principal performed an operation?

## 25.2 Security Account

May contain:

- Security monitoring.
- GuardDuty administration.
- Security Hub aggregation.
- Access Analyzer administration.
- Incident response tooling.

## 25.3 Log Archive Account

Stores centralized audit records.

Protect it against unauthorized modification and deletion.

---

# 26. SCP AND RCP

## 26.1 Service Control Policy

An SCP establishes maximum permissions for principals in governed AWS Organization accounts.

It does not grant permissions.

Example:

A company wants to restrict workload operations to approved Regions.

Illustrative SCP:

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnapprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "route53:*",
        "cloudfront:*",
        "support:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "ap-south-1",
            "ap-southeast-1"
          ]
        }
      }
    }
  ]
}
```

This is an illustrative policy, not a production-ready Region restriction.

Global services and service-specific exceptions require careful consideration. The `NotAction` exception list must be reviewed and tested.

## 26.2 Resource Control Policy

An RCP establishes maximum permissions for supported resources in member accounts.

Think of:

- SCP: What can principals do?
- RCP: What access can resources permit?

|SCP|RCP|
|---|---|
|Principal-oriented|Resource-oriented|
|Restricts principal permissions|Restricts supported resource permissions|
|Applied through Organizations|Applied through Organizations|

RCP support is service-dependent.

Do not assume every resource type is governed by every RCP statement.

## 26.3 Important Exceptions

SCPs do not restrict the organization management account in the same manner as member accounts.

Service-linked roles are also treated specially.

Always review the current AWS Organizations documentation before relying on an SCP as a universal control.

---

# 27. PERMISSIONS BOUNDARIES

A permissions boundary establishes the maximum permissions that identity-based policies can grant to an IAM user or role.

## 27.1 Example

A developer is allowed to create development workload roles.

But the organization does not want those roles to receive arbitrary administrative permissions.

mermaid

```
flowchart TD
    A[Developer]
    A --> B[Create Workload Role]
    B --> C[Identity Policy]
    C --> D[Permissions Boundary]
    D --> E[Effective Identity Permissions]
```

## 27.2 Boundary Example

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

This is a simplified illustrative boundary.

## 27.3 Why Companies Use Boundaries

- Delegated IAM administration.
- Developer-created workload roles.
- Restricting excessive permissions.
- Approved role templates.
- Privilege escalation prevention.

## 27.4 Important

A boundary does not grant permissions by itself.

The identity policy and boundary must both permit the action for the normal identity-based authorization path.

Resource-based policies can have principal-specific exceptions, so boundaries must not be treated as universal restrictions on every authorization path.

---

# 28. DATA PERIMETER ARCHITECTURE

A data perimeter is a collection of controls designed to help ensure that access to data occurs only through approved identities, networks and resources.

## 28.1 Example Requirements

CloudNova wants:

- Only organization identities to access protected data.
- Workloads to use approved network paths.
- External principals to be restricted.
- S3 resources to be protected.
- Secrets access to be monitored.

## 28.2 Relevant Condition Keys

|Condition Key|Purpose|
|---|---|
|aws:PrincipalOrgID|Organization identity|
|aws:PrincipalAccount|Principal account|
|aws:ResourceOrgID|Resource organization|
|aws:SourceVpce|VPC endpoint|
|aws:SourceVpc|Source VPC|
|aws:PrincipalArn|Principal ARN|
|aws:PrincipalIsAWSService|AWS service principal context|

## 28.3 Example: Organization Restriction

An illustrative S3 bucket policy can deny access to principals outside the organization, subject to service-principal and service-integration requirements.

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideOrganization",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cloudnova-private-data/*",
      "Condition": {
        "StringNotEqualsIfExists": {
          "aws:PrincipalOrgID": "o-exampleorgid"
        },
        "BoolIfExists": {
          "aws:PrincipalIsAWSService": "false"
        }
      }
    }
  ]
}
```

This example is illustrative and must be tested against the actual service access paths, service principals, network conditions and AWS context keys.

Do not blindly deploy generic data-perimeter policies across all buckets.

---

# PART IV — ADVANCED IAM ENGINEERING

# 29. TRUST POLICIES

## 29.1 Trust Policy vs Permission Policy

|Trust Policy|Permission Policy|
|---|---|
|WHO can assume the role?|WHAT can the role do?|
|Attached as role trust relationship|Attached as role permissions|
|Defines trusted principal|Defines allowed actions|

## 29.2 EC2 Trust Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## 29.3 Lambda Trust Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## 29.4 ECS Trust Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ecs-tasks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## 29.5 GitHub OIDC Trust Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:cloudnova/application:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

The OIDC provider must exist in the AWS account.

Restrict trust to the intended repository, branch or protected environment.

---

# 30. STS AND TEMPORARY CREDENTIALS

STS stands for Security Token Service.

It issues temporary AWS credentials.

## 30.1 Architecture

mermaid

```
flowchart TD
    A[Principal]
    A --> B[Trust Relationship]
    B --> C[AssumeRole]
    C --> D[AWS STS]
    D --> E[Temporary Credentials]
    E --> F[Role Permissions]
```

## 30.2 CLI

bash

```
aws sts assume-role \
  --role-arn arn:aws:iam::111122223333:role/DeploymentRole \
  --role-session-name DevOpsSession
```

## 30.3 Verify Identity

bash

```
aws sts get-caller-identity
```

## 30.4 Why Temporary Credentials?

- Reduced long-lived secret exposure.
- Easier federation.
- Shorter credential lifetime.
- Better role-based access management.
- Better auditability.

---

# 31. SESSION POLICIES AND SESSION TAGS

## 31.1 Session Policies

A session policy can further restrict permissions associated with temporary credentials.

It does not normally expand the permissions of the role.

Example conceptual design:

text

```
Deployment Role
    |
    +-- Allows approved deployment actions
            |
            +-- Session Policy
                    |
                    +-- Restricts session to Project Alpha
```

## 31.2 Session Tags

Session tags provide attributes associated with an assumed role session.

Example:

text

```
Project=Alpha
Environment=Testing
Team=Platform
```

These can be used in ABAC policies where the relevant AWS service supports the context keys.

## 31.3 Why Use Session Tags?

- Dynamic project access.
- Temporary project assignments.
- Better audit context.
- Attribute-based resource restrictions.

Protect who can set or pass session tags.

---

# 32. SOURCE IDENTITY AND EXTERNAL ID

## Source Identity

Source identity helps identify the original identity associated with role sessions.

It can be useful for tracing federated access and role chaining.

Example conceptual flow:

text

```
Developer John
      |
Identity Federation
      |
Deployment Role
      |
Cross-Account Role
      |
Production Deployment
```

Source identity can help preserve attribution across supported role-assumption workflows.

## External ID

Used in appropriate third-party role-assumption scenarios.

It helps prevent confused deputy problems.

These mechanisms solve different problems:

|Mechanism|Purpose|
|---|---|
|Source identity|Trace the originating identity|
|External ID|Identify and protect third-party role assumption|
|Session tags|Carry authorization attributes|
|Role session name|Identify a particular assumed session|

---

# 33. iam:PassRole

One of the most important DevOps interview topics.

Suppose a deployment pipeline creates a Lambda function.

Lambda requires an execution role.

The pipeline must be authorized to pass the approved role to Lambda.

Example:

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/LambdaExecutionRole",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "lambda.amazonaws.com"
        }
      }
    }
  ]
}
```

## Important Distinction

|Action|Purpose|
|---|---|
|sts:AssumeRole|Obtain temporary credentials|
|iam:PassRole|Pass a role to an AWS service|
|iam:CreateRole|Create a role|
|iam:AttachRolePolicy|Attach a managed policy|

`iam:PassRole` is not an API that directly assumes a role.

## Common Interview Question

Why does a deployment pipeline fail when creating Lambda even though it has Lambda permissions?

Possible answer:

The pipeline may lack `iam:PassRole` for the Lambda execution role.

---

# 34. CONDITIONS AND ADVANCED POLICY OPERATORS

Conditions restrict when a statement applies.

## 34.1 Common Condition Keys

|Key|Purpose|
|---|---|
|aws:PrincipalArn|Principal ARN|
|aws:PrincipalTag|Principal attributes|
|aws:ResourceTag|Resource attributes|
|aws:RequestedRegion|Requested Region|
|aws:SourceIp|Source IP|
|aws:SourceVpce|VPC endpoint|
|aws:PrincipalOrgID|Organization ID|
|aws:MultiFactorAuthPresent|MFA context|
|iam:PassedToService|Service receiving role|
|sts:ExternalId|External ID|

Always verify whether a condition key is supported for the relevant action.

## 34.2 StringEquals

json

```
{
  "Condition": {
    "StringEquals": {
      "aws:RequestedRegion": "ap-south-1"
    }
  }
}
```

## 34.3 StringLike

json

```
{
  "Condition": {
    "StringLike": {
      "aws:PrincipalArn": "arn:aws:iam::111122223333:role/Developer*"
    }
  }
}
```

## 34.4 Null

Checks whether a context key is absent or present.

json

```
{
  "Condition": {
    "Null": {
      "aws:PrincipalTag/Project": "false"
    }
  }
}
```

This condition requires the specified tag key to be present.

## 34.5 IfExists

`IfExists` changes condition behavior when a context key is missing.

Use it carefully, especially in Deny statements.

## 34.6 ForAllValues and ForAnyValue

These operators evaluate multivalued condition keys.

- `ForAllValues`: Every value must satisfy the condition.
- `ForAnyValue`: At least one value must satisfy the condition.

Understand the behavior of missing keys and the use of `Null` when designing multivalued restrictions.

## 34.7 NotAction and NotResource

These can create powerful policies but are easy to misunderstand.

Avoid using them as shortcuts without carefully evaluating the complete action and resource set.

---

# 35. RESOURCE POLICY EVALUATION EXCEPTIONS

This chapter expands Chapter 7.

Remember:

The principal specified in a resource policy can affect how permissions boundaries and session policies apply.

Important distinctions:

1. IAM user ARN.
2. IAM role ARN.
3. IAM role-session ARN.
4. Wildcard Principal with `aws:PrincipalArn` conditions.

A resource policy granting directly to a role session can produce permissions that are not constrained by an implicit Deny in the identity policy, boundary or session policy.

A grant to a role ARN is evaluated differently.

A wildcard Principal with `aws:PrincipalArn` also has important boundary behavior.

**Interview rule:** Always identify the actual principal and the resource-policy grant type before reasoning about effective permissions.

---

# 36. VPC ENDPOINT POLICIES

A VPC endpoint policy controls which principals and resources can be accessed through that endpoint.

It does not replace IAM policies or destination resource policies.

## Example

A private S3 endpoint should permit access only to approved buckets.

mermaid

```
flowchart TD
    A[EC2 Workload]
    A --> B[VPC]
    B --> C[S3 VPC Endpoint]
    C --> D[Endpoint Policy]
    D --> E[S3 Bucket]
    E --> F[Bucket Policy]
```

A successful request may require:

- Identity authorization.
- Resource authorization.
- Endpoint policy authorization.
- Appropriate network configuration.

## Troubleshooting

If EC2 cannot access S3:

1. Check actual IAM identity.
2. Check IAM permissions.
3. Check bucket policy.
4. Check endpoint policy.
5. Check route and DNS configuration.
6. Check KMS if encrypted.

---

# 37. KMS POLICIES AND GRANTS

KMS is a common source of confusing AccessDenied errors.

## 37.1 Why KMS Matters

Suppose an application can read an S3 object but cannot decrypt it.

S3 access alone may not be sufficient.

The request may also require KMS authorization.

## 37.2 KMS Authorization

Important concepts:

- KMS key policy.
- IAM identity policies.
- KMS grants.
- Key administrators.
- Key users.
- Cross-account access.

## 37.3 Example Identity Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:DescribeKey"
      ],
      "Resource": "arn:aws:kms:ap-south-1:111122223333:key/EXAMPLE-KEY-ID"
    }
  ]
}
```

The key policy must also support the intended authorization model.

Do not assume attaching an IAM policy alone always grants access to a KMS key.

## 37.4 Cross-Account KMS

Cross-account KMS usage generally requires:

1. Key policy in owner account.
2. Identity permissions in consumer account.
3. Correct key ARN.
4. Correct Region.
5. Appropriate encryption-context requirements if configured.

---

# 38. SECRETS MANAGER ACCESS

Applications should not store database credentials directly in source code.

Use Secrets Manager or another approved secret-management mechanism.

## 38.1 Architecture

mermaid

```
flowchart TD
    A[ECS Application]
    A --> B[Task Role]
    B --> C[Secrets Manager]
    C --> D[Database Credentials]
    A --> E[RDS]
```

## 38.2 Example Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-south-1:111122223333:secret:prod/database-*"
    }
  ]
}
```

If the secret uses a customer-managed KMS key, appropriate decrypt authorization may also be required.

## 38.3 Best Practices

- Use dedicated workload roles.
- Restrict secret ARNs.
- Use KMS appropriately.
- Rotate credentials where supported.
- Avoid logging secrets.
- Monitor secret access.
- Separate production and non-production secrets.

---

# PART V — DEVOPS AND PLATFORM ENGINEERING

# 39. GITHUB ACTIONS OIDC

GitHub Actions needs AWS access to deploy applications.

Do not distribute permanent AWS access keys to the repository.

Use OIDC.

## 39.1 Architecture

mermaid

```
flowchart TD
    A[GitHub Repository]
    A --> B[GitHub Actions]
    B --> C[OIDC Token]
    C --> D[AWS STS]
    D --> E[Deployment Role]
    E --> F[ECR]
    E --> G[ECS]
```

## 39.2 Required Setup

1. Create OIDC provider in AWS.
2. Create IAM deployment role.
3. Configure trust policy.
4. Restrict repository and branch.
5. Grant deployment permissions.
6. Configure workflow.
7. Verify identity.
8. Test negative access.

## 39.3 Workflow

yaml

```
name: Deploy Application

on:
  push:
    branches:
      - main

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: ap-south-1

      - name: Verify identity
        run: aws sts get-caller-identity
```

For production:

- Pin third-party actions to reviewed commit SHAs.
- Protect deployment environments.
- Restrict who can approve production deployments.
- Restrict OIDC trust.
- Avoid broad repository wildcards.

---

# 40. JENKINS WORKLOAD IDENTITY

Jenkins can authenticate through several models.

|Jenkins deployment|Recommended identity approach|
|---|---|
|Jenkins on EC2|Instance profile role|
|Jenkins on ECS|Task role|
|Jenkins on EKS|Pod Identity or IRSA|
|External Jenkins|Supported federation or dedicated broker|
|Multi-account Jenkins|Source role plus target AssumeRole|

## Example

mermaid

```
flowchart TD
    A[Jenkins]
    A --> B[Workload Identity]
    B --> C[AWS STS]
    C --> D[Central Deployment Role]
    D --> E[Target Account Role]
```

Avoid storing permanent AWS credentials in every Jenkins agent.

---

# 41. MULTI-ACCOUNT CI/CD

A single pipeline can deploy to several accounts.

mermaid

```
flowchart TD
    A[GitHub or Jenkins]
    A --> B[OIDC]
    B --> C[Central Pipeline Role]
    C --> D[Development Role]
    C --> E[Testing Role]
    C --> F[Staging Role]
    C --> G[Production Role]
    G --> H[Approval Gate]
```

## Recommended Separation

|Role|Responsibility|
|---|---|
|BuildRole|Build artifacts|
|ECRPushRole|Publish container images|
|DevelopmentDeployRole|Deploy development|
|TestingDeployRole|Deploy testing|
|ProductionDeployRole|Deploy production|
|TerraformPlanRole|Generate infrastructure plans|
|TerraformApplyRole|Apply approved changes|

Not every organization needs all these roles, but separation helps establish clear authorization boundaries.

## Production Deployment

A production pipeline should have:

- Protected branches.
- Approval gates where required.
- Restricted OIDC trust.
- Dedicated target-account role.
- Narrow resource permissions.
- Auditable deployment sessions.

---

# 42. BUILD, DEPLOYMENT AND INFRASTRUCTURE ROLES

Do not assume one pipeline identity should perform every AWS operation.

A deployment pipeline may have several responsibilities.

mermaid

```
flowchart LR
    A[Source]
    A --> B[Build]
    B --> C[Artifact]
    C --> D[Deploy]
    D --> E[Runtime]
```

Possible identities:

|Stage|Identity|
|---|---|
|Build|BuildRole|
|Push image|ECRPushRole|
|Deploy ECS|ECSDeploymentRole|
|Create infrastructure|TerraformExecutionRole|
|Run application|ECS TaskRole|

This reduces the blast radius of compromised pipeline stages.

---

# 43. TERRAFORM IAM

IAM should be managed as code wherever practical.

## 43.1 Example

hcl

```
resource "aws_iam_policy" "developer_policy" {
  name = "DeveloperS3ReadPolicy"

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [{
      Effect = "Allow"

      Action = [
        "s3:GetObject",
        "s3:ListBucket"
      ]

      Resource = [
        "arn:aws:s3:::company-dev-data",
        "arn:aws:s3:::company-dev-data/*"
      ]
    }]
  })
}
```

## 43.2 Attach Policy to Role

hcl

```
resource "aws_iam_role_policy_attachment" "developer_attachment" {
  role       = aws_iam_role.developer.name
  policy_arn = aws_iam_policy.developer_policy.arn
}
```

## 43.3 Trust Policy

hcl

```
resource "aws_iam_role" "developer" {
  name = "DeveloperRole"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"

    Statement = [{
      Effect = "Allow"

      Principal = {
        AWS = "arn:aws:iam::111122223333:root"
      }

      Action = "sts:AssumeRole"
    }]
  })
}
```

This trust example allows the specified account principal to be trusted, but the source identity still needs appropriate permission to assume the role. A production design should usually narrow trust to specific principals or use an appropriately controlled federation model.

## 43.4 Production Workflow

text

```
Developer
   |
Git Pull Request
   |
Terraform Format
   |
Terraform Validate
   |
Policy Validation
   |
Security Review
   |
Terraform Plan
   |
Approval
   |
Terraform Apply
   |
Post-Deployment Audit
```

## 43.5 Important Practices

- Store IAM code in Git.
- Review permission changes.
- Protect Terraform state.
- Use dedicated execution roles.
- Avoid hardcoded credentials.
- Validate policies.
- Review Terraform plans.
- Separate plan and apply responsibilities where appropriate.

---

# 44. CLOUDFORMATION IAM

Understand:

- Execution roles.
- Service roles.
- `iam:PassRole`.
- Role creation.
- Stack permissions.
- Resource provisioning.
- SCP restrictions.

A CloudFormation stack may fail because:

- Missing `iam:CreateRole`.
- Missing `iam:PassRole`.
- Invalid trust policy.
- Permissions boundary requirements.
- SCP restrictions.
- Missing resource permissions.

Remember that CloudFormation service roles and the permissions of the principal initiating a stack operation are distinct authorization concerns.

---

# 45. EC2 INSTANCE PROFILES

EC2 applications should use IAM roles instead of permanent access keys.

mermaid

```
flowchart TD
    A[EC2 Instance]
    A --> B[Instance Profile]
    B --> C[IAM Role]
    C --> D[Temporary Credentials]
    D --> E[S3]
```

## Important Distinction

- IAM role contains trust and permission policies.
- Instance profile is the mechanism used to associate the role with an EC2 instance.

Check identity:

bash

```
aws sts get-caller-identity
```

Avoid storing permanent AWS credentials on EC2 instances.

---

# 46. LAMBDA EXECUTION ROLES

Lambda uses an execution role.

Typical permissions:

- CloudWatch Logs.
- S3.
- DynamoDB.
- SQS.
- Secrets Manager.
- KMS.

Example:

text

```
Lambda Function
      |
Execution Role
      |
S3 + CloudWatch + DynamoDB
```

The Lambda service must be trusted by the role.

The execution role should contain only the permissions required by the function.

---

# 47. ECS TASK AND EXECUTION ROLES

This distinction is frequently tested in interviews.

## 47.1 Task Execution Role

Used by ECS infrastructure and agents for operations such as:

- Pulling container images.
- Sending logs.
- Retrieving certain secrets during task startup.

## 47.2 Task Role

Used by application code running inside the container.

Examples:

- Read S3.
- Retrieve runtime secrets.
- Publish SQS messages.
- Access DynamoDB.

## 47.3 Comparison

|Task Execution Role|Task Role|
|---|---|
|ECS infrastructure operations|Application operations|
|Image pulls|Application S3 access|
|Log delivery|Runtime API calls|
|Startup secret retrieval in supported configurations|Application secret retrieval|

## 47.4 Troubleshooting Example

The container starts successfully but the application cannot read S3.

Check the task role first.

Do not automatically modify the execution role.

---

# 48. EKS POD IDENTITY AND IRSA

Kubernetes workloads need AWS permissions.

Avoid giving every workload the complete EC2 node role.

Two important mechanisms are:

- IAM Roles for Service Accounts (IRSA).
- EKS Pod Identity.

## 48.1 Architecture

mermaid

```
flowchart TD
    A[EKS Cluster]
    A --> B[Kubernetes Service Account]
    B --> C[Pod Identity or IRSA]
    C --> D[IAM Role]
    D --> E[AWS Service]
```

## 48.2 IRSA

Uses the EKS cluster's OIDC provider and a role trust relationship associated with the Kubernetes service account.

## 48.3 EKS Pod Identity

Provides a separate workload identity mechanism for supported EKS configurations.

## 48.4 Interview Question

Why should we avoid giving all pods the node role?

Because every workload could potentially obtain permissions intended for other applications.

Use individual workload identities and narrow permissions.

---

# 49. ECR CROSS-ACCOUNT ACCESS

A central account stores images.

Application accounts need to pull them.

mermaid

```
flowchart LR
    A[Build Account]
    A --> B[Central ECR]
    B --> C[Development ECS]
    B --> D[Testing ECS]
    B --> E[Production ECS]
```

Consider:

1. ECR repository policy.
2. Consumer identity permissions.
3. `ecr:GetAuthorizationToken`.
4. Repository pull actions.
5. Cross-account trust and authorization.
6. KMS permissions where applicable.

Do not confuse image publishing permissions with image pulling permissions.

---

# 50. S3, SQS, SNS AND EVENTBRIDGE

These services frequently use resource-based policies.

## S3

Use bucket policies for resource-level sharing.

## SQS

Use queue policies for producer and consumer access.

## SNS

Use topic policies for publisher and subscriber permissions.

## EventBridge

Use event bus resource policies for cross-account event publishing where supported.

## Example SQS Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowApprovedProducer",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:role/ProducerRole"
      },
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:ap-south-1:444455556666:cloudnova-events"
    }
  ]
}
```

The producer may also need identity permissions.

---

# 51. RDS IAM AUTHENTICATION

RDS IAM database authentication allows supported database engines and configurations to authenticate using IAM-generated tokens.

This does not mean every database operation is authorized through IAM.

There are two different layers:

|Layer|Responsibility|
|---|---|
|IAM|Database authentication token generation|
|Database permissions|SQL privileges and access control|

Example architecture:

mermaid

```
flowchart TD
    A[Application]
    A --> B[IAM Role]
    B --> C[Generate Authentication Token]
    C --> D[RDS]
    D --> E[Database User]
    E --> F[SQL Permissions]
```

A successful IAM authentication does not automatically provide unrestricted SQL access.

---

# 52. SYSTEMS MANAGER AND SERVER ADMINISTRATION

AWS Systems Manager can provide managed access and operational capabilities for supported EC2 instances.

Important permissions include:

- Session Manager access.
- Run Command.
- Automation.
- Parameter Store access.

Separate:

- Permission to start a session.
- Permission to execute commands.
- Permission to access secrets.
- Permission to modify infrastructure.

A developer who needs to inspect application logs should not automatically receive unrestricted shell access to production servers.

---

# PART VI — SECURITY AND GOVERNANCE

# 53. IAM SECURITY BEST PRACTICES

1. Prefer temporary credentials.
2. Use federation for workforce access.
3. Use MFA for appropriate human access.
4. Use least privilege.
5. Separate production and development.
6. Use dedicated workload roles.
7. Use OIDC for supported CI/CD platforms.
8. Restrict `iam:PassRole`.
9. Protect permissions boundaries.
10. Use SCP guardrails.
11. Evaluate RCP use cases.
12. Monitor CloudTrail.
13. Review external resource access.
14. Review unused permissions.
15. Validate policies.
16. Protect authorization-related tags.
17. Separate duties.
18. Conduct access reviews.
19. Avoid shared credentials.
20. Establish an emergency access process.

---

# 54. CLOUDTRAIL AND IAM AUDITING

CloudTrail is important for investigating AWS API activity.

Questions it can help answer:

- Who assumed this role?
- Who changed this policy?
- Who deleted this resource?
- Who modified a security group?
- Which principal accessed a service?

Useful event examples:

text

```
AssumeRole
CreateRole
AttachRolePolicy
PutRolePolicy
UpdateAssumeRolePolicy
CreateAccessKey
DeleteAccessKey
PassRole-related service activity
```

Not every authorization decision is necessarily represented by a straightforward event containing the full policy-evaluation explanation.

Combine CloudTrail with service logs, policy inspection and other diagnostics.

---

# 55. IAM ACCESS ANALYZER

IAM Access Analyzer helps identify and validate access.

Important capabilities include:

- External access analysis.
- Internal access analysis in supported configurations.
- Unused access analysis.
- Policy validation.
- Custom policy checks.
- Policy generation based on CloudTrail activity.

## Why Companies Use It

- Find resources shared externally.
- Detect unintended public access.
- Identify unused permissions.
- Validate policy changes.
- Improve least privilege.

Use it throughout the IAM lifecycle, not only during security audits.

---

# 56. UNUSED PERMISSIONS

Over time, permissions accumulate.

Example:

A developer changes projects but keeps old access.

A pipeline receives permissions for services it no longer uses.

An IAM role has not been assumed for months.

Review:

- Last accessed service.
- Last accessed action.
- Unused credentials.
- Unused roles.
- Unused policies.
- External access findings.

Do not automatically remove permissions solely because they appear unused over a short observation window.

Account for:

- Disaster recovery.
- Monthly jobs.
- Seasonal workloads.
- Rare operational procedures.
- Break-glass workflows.

---

# 57. POLICY-AS-CODE

IAM policies should be treated as application infrastructure.

Recommended workflow:

mermaid

```
flowchart TD
    A[Policy Change]
    A --> B[Git Pull Request]
    B --> C[JSON Validation]
    C --> D[IAM Access Analyzer]
    D --> E[Security Review]
    E --> F[Terraform Plan]
    F --> G[Approval]
    G --> H[Deployment]
    H --> I[Post Deployment Testing]
```

## Benefits

- Reviewable permission changes.
- Version history.
- Repeatable deployment.
- Automated checks.
- Easier rollback.
- Better auditability.

---

# 58. AUTOMATED POLICY VALIDATION

Important tools and techniques:

- IAM Access Analyzer policy validation.
- IAM Policy Simulator.
- Terraform validation.
- Static JSON validation.
- CI policy checks.
- CloudTrail-based policy generation.
- Custom security checks.

## Example Validation Commands

bash

```
aws accessanalyzer validate-policy \
  --policy-type IDENTITY_POLICY \
  --policy-document file://policy.json
```

For a resource policy, use the appropriate policy type and required resource type.

Always verify CLI syntax against the current AWS CLI documentation.

Validation can identify policy grammar errors and security findings, but it does not prove that the policy will work correctly in every live authorization scenario.

---

# 59. PRIVILEGE ESCALATION PREVENTION

Important risky permissions include:

text

```
iam:CreatePolicyVersion
iam:SetDefaultPolicyVersion
iam:AttachRolePolicy
iam:PutRolePolicy
iam:UpdateAssumeRolePolicy
iam:PassRole
iam:CreateAccessKey
iam:CreateLoginProfile
```

These permissions are not automatically unsafe in every context.

However, combinations of them can create privilege escalation paths.

## Recommended Controls

- Restrict role creation.
- Restrict trust policy modification.
- Restrict policy attachment.
- Protect boundary policies.
- Restrict `iam:PassRole`.
- Control access-key creation.
- Monitor IAM changes.
- Review escalation paths.

---

# 60. EMERGENCY ACCESS AND BREAK-GLASS

Production incidents sometimes require elevated access.

A good emergency access process includes:

1. Defined emergency identities or roles.
2. Strong authentication.
3. Approval where operationally possible.
4. Short session duration.
5. Alerting.
6. Detailed logging.
7. Post-incident review.
8. Removal of temporary access.

Do not permanently give everyone production administrator access because emergency access might occasionally be required.

---

# 61. PERIODIC ACCESS REVIEWS

Review:

- Employee access.
- Group membership.
- Project assignments.
- Production permissions.
- External principals.
- Workload roles.
- Unused permissions.
- Access keys.
- Trust policies.
- Permission boundaries.

Recommended triggers:

- Employee changes team.
- Employee leaves.
- New project begins.
- Application is retired.
- Production architecture changes.
- Contractor engagement ends.
- Security incident occurs.

---

# 62. CONTINUOUS COMPLIANCE

IAM governance is not a one-time project.

It is a continuous process.

mermaid

```
flowchart LR
    A[Design]
    A --> B[Implement]
    B --> C[Validate]
    C --> D[Deploy]
    D --> E[Monitor]
    E --> F[Review]
    F --> G[Refine]
    G --> A
```

A mature organization continuously reviews the relationship between:

- Human identities.
- Workload identities.
- Policies.
- Resource sharing.
- Organizational controls.
- Network paths.
- Temporary sessions.
- Audit records.

---

# PART VII — DEVOPS INTERVIEW PREPARATION

# 63. TOP 25 IAM INTERVIEW QUESTIONS

## Q1. What is IAM?

IAM controls who can access AWS and what actions they can perform.

## Q2. Difference between IAM user, group and role?

- User: Individual IAM identity.
- Group: Collection of IAM users.
- Role: Assumable identity providing temporary credentials.

## Q3. Can one IAM user belong to multiple groups?

Yes. Applicable permissions from multiple groups can combine.

## Q4. Can IAM groups be nested?

No.

## Q5. What is an IAM policy?

A JSON permission document.

## Q6. What is the difference between Allow and Deny?

Allow grants permission when applicable.

Explicit Deny overrides applicable Allows.

## Q7. What is implicit Deny?

The default result when no applicable Allow grants the requested action.

## Q8. What is the difference between identity and resource policies?

Identity policies attach to identities.

Resource policies attach to resources and identify principals.

## Q9. What is a permissions boundary?

A maximum-permissions control for applicable identity-based permissions.

## Q10. What is an SCP?

An organization-level principal permissions guardrail.

It does not grant permissions.

## Q11. What is an RCP?

An organization-level resource permissions guardrail for supported resources.

## Q12. What is AssumeRole?

An STS operation that provides temporary credentials for a role session.

## Q13. What is PassRole?

Authorization to pass an IAM role to an AWS service.

## Q14. What is a trust policy?

It defines which principals can assume a role.

## Q15. Why use temporary credentials?

They reduce reliance on long-lived credentials and improve federation and access management.

## Q16. What is IAM Identity Center?

A centralized workforce access service for AWS accounts and supported applications.

## Q17. What is ABAC?

Attribute-Based Access Control.

Permissions depend on attributes associated with principals and resources.

## Q18. What is RBAC?

Role-Based Access Control.

Permissions are associated with defined roles or responsibilities.

## Q19. How does cross-account AssumeRole work?

The source identity needs permission to assume the target role, and the target role must trust the source principal.

## Q20. Why can an S3 request fail despite an Allow policy?

Possible reasons:

- Explicit Deny.
- Bucket policy.
- Permissions boundary.
- SCP.
- RCP.
- Session policy.
- KMS.
- VPC endpoint policy.
- Incorrect ARN.

## Q21. What is GitHub OIDC?

Federated authentication that allows GitHub Actions to obtain temporary AWS credentials without storing permanent AWS access keys.

## Q22. Difference between ECS task role and execution role?

Execution role supports ECS infrastructure operations.

Task role provides permissions to application code.

## Q23. What is IRSA?

IAM Roles for Service Accounts, a way to associate Kubernetes service accounts with IAM roles using OIDC federation.

## Q24. What is AWS RAM?

A service for sharing supported AWS resources across accounts.

## Q25. How do you troubleshoot AccessDenied?

Identify the principal, action and resource, then inspect applicable identity, resource, boundary, organization, session, network and service-specific restrictions.

---

# 64. ADVANCED IAM INTERVIEW QUESTIONS

## Q1. Can a resource policy grant permissions beyond an identity policy?

In certain same-account resource-policy scenarios, yes.

The specified principal type matters.

A grant directly to a role session can behave differently from a grant to the role ARN.

## Q2. Does a permissions boundary grant permissions?

No.

It limits permissions that applicable identity-based policies can grant.

## Q3. Can an SCP grant access?

No.

It sets organizational permission limits.

## Q4. Can a developer create a role with AdministratorAccess if a boundary is enforced?

The boundary can restrict the role's identity-based permission ceiling, provided the creation and attachment controls are correctly enforced.

The organization must also prevent unauthorized boundary removal, policy modification and resource-policy privilege paths.

## Q5. Why might `iam:PassRole` be dangerous?

An overly broad PassRole permission may allow a principal to pass a powerful role to a service it can control.

## Q6. Can a VPC endpoint policy replace IAM?

No.

It acts as an additional access control for requests through the endpoint.

## Q7. Why does KMS have a separate key policy?

KMS key policies are central to authorization for KMS keys and determine how access is granted or delegated.

## Q8. How do you prevent a compromised GitHub repository from accessing production?

- Restrict OIDC subject.
- Use protected branches.
- Protect deployment environments.
- Use target-account roles.
- Scope production permissions.
- Require approvals where appropriate.
- Monitor role assumptions.

## Q9. How do you share a Transit Gateway across accounts?

Use AWS RAM and configure the required VPC attachments, route tables and network controls.

## Q10. How would you secure 500 engineers across 100 AWS accounts?

Use corporate federation, IAM Identity Center, groups, permission sets, account assignments, organizational guardrails, workload roles and continuous access reviews.

## Q11. What is the difference between SourceIdentity and ExternalId?

SourceIdentity helps trace the originating identity.

ExternalId helps identify a third-party role-assumption request and prevent confused deputy scenarios.

## Q12. Why use session tags?

They carry attributes into a role session and can support ABAC.

## Q13. Why might ECS image pull succeed but application S3 access fail?

Image pull generally uses the task execution role, whereas application S3 calls use the task role.

## Q14. Why might a Lambda function access S3 but fail to decrypt an object?

The role may have S3 access but lack the necessary KMS authorization.

## Q15. How would you manage IAM through Terraform?

Use reusable modules, Git review, validation, plans, approval workflows and dedicated execution roles.

---

# 65. FIFTEEN REAL-WORLD PRODUCTION SCENARIOS

## Scenario 1: QA Needs Deployment Access

**Problem:** QA needs to deploy builds into testing but should not receive DevOps administrator permissions.

**Solution:**

- Dedicated QA permission set.
- Testing deployment role.
- Restricted ECS services.
- Logs access.
- No unrestricted IAM administration.

## Scenario 2: Developer Needs Production Troubleshooting

**Problem:** Developer needs to investigate production logs.

**Solution:**

- Production read-only access.
- Specific CloudWatch log permissions.
- No routine infrastructure modification.
- Temporary elevation when required.

## Scenario 3: GitHub Can Push to ECR but Cannot Update ECS

**Problem:** Image publishing succeeds, deployment fails.

**Investigate:**

- `ecs:UpdateService`.
- `ecs:DescribeServices`.
- `ecs:RegisterTaskDefinition`.
- `iam:PassRole`.
- Target role trust.
- SCP restrictions.

## Scenario 4: ECS Cannot Read S3

**Problem:** Application receives AccessDenied.

**Investigate:**

- Task role.
- S3 identity policy.
- Bucket policy.
- Correct ARN.
- KMS authorization.
- Endpoint policy.

## Scenario 5: ECS Cannot Read Secrets

**Problem:** Application cannot retrieve database credentials.

**Investigate:**

- Task execution role versus task role.
- `secretsmanager:GetSecretValue`.
- Secret resource ARN.
- KMS permissions.
- Resource policy.
- Network access.

## Scenario 6: Developer Creates an Excessively Privileged Role

**Problem:** Developer creates a role with broad permissions.

**Solution:**

- Restrict IAM role creation.
- Enforce permissions boundaries.
- Restrict policy attachment.
- Restrict PassRole.
- Protect trust relationships.
- Monitor IAM changes.

## Scenario 7: One Pipeline Deploys to Four Accounts

**Problem:** Central CI/CD must deploy to development, testing, staging and production.

**Solution:**

- OIDC.
- Central source role.
- Target-account deployment roles.
- Cross-account trust.
- Environment-specific permissions.
- Production approval gates.

## Scenario 8: Developer Changes Teams but Retains Old Access

**Problem:** A developer moves from Alpha to Beta but retains Alpha permissions.

**Solution:**

- Identity lifecycle automation.
- SCIM synchronization where applicable.
- Group membership updates.
- Access review.
- Remove obsolete assignments.

## Scenario 9: External Contractor Needs AWS Access

**Problem:** Vendor requires temporary access to one application.

**Solution:**

- Federated identity.
- Dedicated role.
- External ID where appropriate.
- Narrow resource permissions.
- Session duration.
- Expiration and review.

## Scenario 10: Centralized ECR Sharing

**Problem:** Multiple accounts need images from one registry.

**Solution:**

- Central ECR.
- Repository resource policy.
- Consumer identity permissions.
- Cross-account authentication.
- KMS permissions where applicable.

## Scenario 11: S3 Access Works but KMS Decryption Fails

**Problem:** Application reads the object metadata but cannot decrypt object content.

**Solution:**

Inspect the KMS key policy, IAM permissions, encryption context and key ARN.

## Scenario 12: Production Incident Requires Elevated Access

**Problem:** SRE needs temporary elevated permissions.

**Solution:**

- Emergency access workflow.
- Approval where practical.
- Short-lived session.
- Alerting.
- Audit trail.
- Post-incident review.

## Scenario 13: Company Shares Networking Across Accounts

**Problem:** Multiple application accounts require centralized network connectivity.

**Solution:**

- Network account.
- Transit Gateway.
- AWS RAM.
- VPC attachments.
- Route-table controls.
- Network security.

## Scenario 14: Pod Can Access Node Metadata but Should Not Have Node Permissions

**Problem:** EKS workloads inherit excessive permissions from the node role.

**Solution:**

- EKS Pod Identity or IRSA.
- Dedicated workload roles.
- Restrict unnecessary metadata access.
- Narrow node permissions.

## Scenario 15: Production Access Works in Staging but Fails in Production

**Problem:** Same pipeline, different account.

**Investigate:**

- Target role trust.
- Account ID.
- OIDC subject.
- SCP.
- Permissions boundary.
- Target role policy.
- KMS.
- Resource policy.
- Environment-specific configuration.

---

# 66. TEN HANDS-ON LABS

> [!CAUTION] Use a dedicated AWS sandbox account. Do not experiment with production identities, production secrets or destructive permissions.

Each lab should be completed with both positive and negative testing.

## LAB 1 — IAM Users, Groups and Multiple Policies

**Difficulty:** Beginner

### Objective

Understand multiple group memberships.

### Setup

Create:

text

```
Groups:
    Developers
    QA
    ProjectAlpha
```

Create:

text

```
Users:
    John
    Sarah
    Mike
```

Membership:

text

```
John:
    Developers
    ProjectAlpha

Sarah:
    QA
    ProjectAlpha

Mike:
    Developers
```

Attach an S3 development policy to Developers.

Attach a project-specific policy to ProjectAlpha.

### Test

Check whether John receives permissions from both groups.

Check whether Mike receives only developer permissions.

### Expected Learning

IAM group permissions can combine for an IAM user.

---

## LAB 2 — Explicit Deny and Policy Evaluation

**Difficulty:** Beginner

### Allow Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*"
    }
  ]
}
```

### Deny Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::iam-training-bucket/*"
    }
  ]
}
```

### Test

Create a disposable test object.

Attempt deletion.

Expected result: The applicable explicit Deny prevents deletion.

Remove the Deny policy and test again.

---

## LAB 3 — ABAC Using Project Tags

**Difficulty:** Intermediate

### Objective

Restrict access according to Project attributes.

Create two test principals:

text

```
Principal A:
Project=Alpha

Principal B:
Project=Beta
```

Create S3 resources:

text

```
company-projects/Alpha/
company-projects/Beta/
```

Create a policy using principal tags.

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::company-projects/${aws:PrincipalTag/Project}/*"
    }
  ]
}
```

### Test

- Principal A accesses Alpha.
- Principal A attempts Beta.
- Principal B accesses Beta.
- Principal B attempts Alpha.

Expected result: Access is restricted according to the principal's Project tag.

---

## LAB 4 — EC2 Workload Identity

**Difficulty:** Intermediate

### Objective

Use an EC2 role instead of access keys.

Steps:

1. Create IAM role.
2. Select EC2 trusted service.
3. Attach restricted S3 read policy.
4. Create instance profile through the appropriate IAM role workflow.
5. Associate it with a disposable EC2 instance.
6. Connect to the instance.
7. Run:

bash

```
aws sts get-caller-identity
```

8. Test approved S3 access.

Expected result: EC2 uses temporary role credentials.

---

## LAB 5 — Cross-Account AssumeRole

**Difficulty:** Intermediate

### Setup

Account A:

text

```
111122223333
```

Account B:

text

```
444455556666
```

Create a source role in A.

Create a target role in B.

Configure:

- Source identity permission.
- Target trust policy.
- Target role permissions.

Run:

bash

```
aws sts assume-role \
  --role-arn arn:aws:iam::444455556666:role/DeploymentRole \
  --role-session-name TrainingSession
```

Verify the assumed identity.

Expected result: The source principal obtains temporary credentials for the target role.

---

## LAB 6 — S3, KMS and Secrets Manager

**Difficulty:** Advanced

### Objective

Understand multiple authorization layers.

Create:

- S3 bucket.
- Customer-managed KMS key.
- Test secret.
- Test application role.

Test:

1. S3 read with no KMS authorization.
2. S3 read with correct KMS authorization.
3. Secrets Manager access.
4. Missing secret permission.
5. Incorrect KMS permissions.

Expected learning:

A successful S3 or Secrets Manager permission does not automatically imply successful decryption.

---

## LAB 7 — GitHub Actions OIDC

**Difficulty:** Advanced

### Objective

Deploy without static AWS credentials.

Steps:

1. Configure OIDC provider.
2. Create deployment role.
3. Configure trust policy.
4. Restrict repository and branch.
5. Add `id-token: write`.
6. Configure AWS credentials action.
7. Run `aws sts get-caller-identity`.

Negative test:

Attempt role assumption from an unauthorized repository or branch.

Expected result: Only the intended trust relationship succeeds.

---

## LAB 8 — Multi-Account ECR and ECS

**Difficulty:** Advanced

### Objective

Understand shared registries and deployment roles.

Architecture:

mermaid

```
flowchart TD
    A[Build Account]
    A --> B[Central ECR]
    B --> C[Development]
    B --> D[Testing]
    B --> E[Production]
    C --> F[ECS]
    D --> G[ECS]
    E --> H[ECS]
```

Configure:

- Central repository.
- Cross-account repository access.
- Deployment roles.
- ECS task execution roles.
- ECS task roles.

Test image pull and application runtime access separately.

---

## LAB 9 — Terraform IAM Validation Pipeline

**Difficulty:** Advanced

### Objective

Manage IAM policies as code.

Steps:

1. Create policy JSON.
2. Store in Git.
3. Validate Terraform.
4. Validate policy grammar.
5. Review security findings.
6. Generate Terraform plan.
7. Approve.
8. Apply in sandbox.
9. Test access.

Expected result:

A repeatable IAM deployment workflow with policy validation.

---

## LAB 10 — Enterprise IAM Capstone

**Difficulty:** Professional

Build:

mermaid

```
flowchart TD
    A[Corporate Identity]
    A --> B[IAM Identity Center]
    B --> C[Groups]
    C --> D[Permission Sets]
    D --> E[AWS Organizations]
    E --> F[Development]
    E --> G[Testing]
    E --> H[Staging]
    E --> I[Production]
    E --> J[Security]
    E --> K[Shared Services]
    J --> L[CloudTrail]
    K --> M[Central ECR]
    K --> N[Networking]
```

Implement:

- Workforce identity.
- Account assignments.
- Permission sets.
- Cross-account roles.
- SCP guardrails.
- Shared resources.
- CI/CD OIDC.
- Workload roles.
- CloudTrail.
- Access Analyzer.

Deliver:

- Architecture diagram.
- Access matrix.
- IAM policies.
- Trust policies.
- Terraform configuration.
- Test results.
- Negative test results.
- Troubleshooting notes.

---

# 67. ENTERPRISE CAPSTONE PROJECT — CLOUDNOVA

## Business Requirements

CloudNova has:

|Team|Employees|
|---|---|
|Developers|40|
|DevOps|10|
|QA|8|
|Security|5|
|DBA|4|
|SRE|5|
|Finance|3|
|Management|5|

AWS accounts:

text

```
Management
Security
Log Archive
Networking
Shared Services
Development
Testing
Staging
Production
```

## Your Assignment

Design an end-to-end IAM architecture.

### Requirement 1 — Workforce

Use centralized identity.

Explain:

- Identity source.
- Groups.
- Permission sets.
- Account assignments.
- User lifecycle.

### Requirement 2 — Flexible Engineering Access

A QA engineer should be able to deploy testing builds.

A developer should be able to restart a development service.

An SRE should be able to inspect production logs.

A DBA should be able to administer approved database resources.

### Requirement 3 — Production Security

Separate:

- Human access.
- Pipeline access.
- Application runtime access.
- Emergency access.

### Requirement 4 — Shared Services

Centralize where appropriate:

- ECR.
- Networking.
- Monitoring.
- Logging.
- DNS.
- CI/CD.

### Requirement 5 — Cross-Account Access

Implement approved target roles and resource policies.

### Requirement 6 — Security Governance

Implement:

- SCPs.
- RCPs where appropriate.
- Permissions boundaries.
- Access Analyzer.
- CloudTrail.
- Access reviews.

### Requirement 7 — Automation

Use Terraform and CI/CD.

### Expected Deliverables

|Deliverable|Expected output|
|---|---|
|Architecture|Multi-account IAM diagram|
|Access matrix|Team/project/environment access|
|Policies|Identity and resource policies|
|Trust|Role trust relationships|
|Governance|SCP and boundary design|
|CI/CD|OIDC and deployment roles|
|Workloads|ECS/EKS/EC2 identities|
|Testing|Positive and negative tests|
|Security|Audit and monitoring|
|Documentation|Troubleshooting procedures|

---

# 68. TROUBLESHOOTING DECISION TREES

## 68.1 General AccessDenied

mermaid

```
flowchart TD
    A[AccessDenied]
    A --> B[Check AWS Identity]
    B --> C[Check Action]
    C --> D[Check Resource ARN]
    D --> E[Check Identity Policy]
    E --> F[Check Resource Policy]
    F --> G[Check Explicit Deny]
    G --> H[Check Boundary]
    H --> I[Check SCP and RCP]
    I --> J[Check Session Policy]
    J --> K[Check Endpoint Policy]
    K --> L[Check Service-Specific Authorization]
```

## 68.2 Cross-Account Access Failure

mermaid

```
flowchart TD
    A[AssumeRole Failure]
    A --> B[Correct Source Principal?]
    B --> C[Source Allows AssumeRole?]
    C --> D[Target Trusts Source?]
    D --> E[Correct Target Role ARN?]
    E --> F[Organization Restrictions?]
    F --> G[Conditions Satisfied?]
    G --> H[Check CloudTrail]
```

## 68.3 ECS Troubleshooting

mermaid

```
flowchart TD
    A[ECS Application Failure]
    A --> B[Can Container Start?]
    B --> C[Check Execution Role]
    C --> D[Can Application Access AWS?]
    D --> E[Check Task Role]
    E --> F[Check Resource Policy]
    F --> G[Check KMS]
    G --> H[Check Network]
```

## 68.4 Useful Commands

Check identity:

bash

```
aws sts get-caller-identity
```

Inspect role:

bash

```
aws iam get-role \
  --role-name DeploymentRole
```

List attached policies:

bash

```
aws iam list-attached-role-policies \
  --role-name DeploymentRole
```

List inline policies:

bash

```
aws iam list-role-policies \
  --role-name DeploymentRole
```

Simulate permissions:

bash

```
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/DeploymentRole \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::company-data/test.txt
```

Inspect CloudTrail events:

bash

```
aws cloudtrail lookup-events \
  --lookup-attributes \
  AttributeKey=EventName,AttributeValue=AssumeRole
```

Remember:

The IAM Policy Simulator does not reproduce every live authorization path, resource policy interaction, SCP/RCP behavior or service-specific restriction.

Use it as one diagnostic tool, not as definitive proof of production authorization.

---

# 69. SEVEN-DAY REVISION GUIDE

|Day|Study|Practical task|
|---|---|---|
|1|IAM fundamentals and JSON|Create users, groups and policies|
|2|Policy evaluation|Test Allow, Deny and boundaries|
|3|Trust, STS and PassRole|Create and assume roles|
|4|Identity Center and organizations|Design multi-account access|
|5|CI/CD and workloads|Configure OIDC and workload roles|
|6|KMS, networking and troubleshooting|Diagnose AccessDenied|
|7|Enterprise architecture|Complete mock interview and capstone|

## Day 1 — Fundamentals

Explain:

- User.
- Group.
- Role.
- Policy.
- ARN.
- Action.
- Resource.

## Day 2 — Policy Evaluation

Explain:

- Implicit Deny.
- Explicit Deny.
- Resource policy.
- Boundary.
- SCP.
- RCP.
- Session policy.

## Day 3 — Roles

Explain:

- Trust.
- AssumeRole.
- STS.
- PassRole.
- Cross-account access.

## Day 4 — Enterprise Architecture

Draw:

- Identity Center.
- Organizations.
- OUs.
- Account assignments.
- Shared services.

## Day 5 — DevOps

Explain:

- GitHub OIDC.
- Jenkins identity.
- Terraform execution role.
- ECS task role.
- EKS workload identity.

## Day 6 — Troubleshooting

Investigate:

- S3.
- KMS.
- Secrets Manager.
- VPC endpoint.
- Cross-account failure.

## Day 7 — Interview

Design a company IAM architecture from scratch.

Explain why every identity has its permissions.

---

# 70. ONE-PAGE AWS IAM CHEAT SHEET

## IAM COMPONENTS

|Component|Purpose|
|---|---|
|User|IAM identity|
|Group|Collection of IAM users|
|Role|Assumable identity|
|Policy|Permission document|
|Trust Policy|Who can assume role|
|STS|Temporary credentials|
|Boundary|Maximum identity-based permissions|
|SCP|Principal guardrail|
|RCP|Resource guardrail|
|Identity Center|Centralized workforce access|
|RAM|Supported resource sharing|

## POLICY STRUCTURE

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::bucket/*"
    }
  ]
}
```

## POLICY EVALUATION

text

```
Default = Implicit Deny

Applicable Allow = Potential Access

Applicable Explicit Deny = Deny

Permissions Boundary = Identity Permission Limit

SCP = Organization Principal Guardrail

RCP = Organization Resource Guardrail

Session Policy = Session Permission Restriction

VPC Endpoint Policy = Additional Endpoint Restriction
```

Remember resource-policy exceptions involving direct grants to principal sessions.

## IMPORTANT IAM ACTIONS

text

```
sts:AssumeRole
sts:AssumeRoleWithWebIdentity
iam:PassRole
iam:CreateRole
iam:AttachRolePolicy
iam:PutRolePolicy
iam:UpdateAssumeRolePolicy
s3:GetObject
s3:PutObject
ec2:DescribeInstances
ecs:UpdateService
lambda:InvokeFunction
secretsmanager:GetSecretValue
kms:Decrypt
```

## DEVOPS WORKLOAD IDENTITY

|Workload|Identity|
|---|---|
|EC2|Instance profile and role|
|Lambda|Execution role|
|ECS|Task role|
|ECS infrastructure|Task execution role|
|EKS|Pod Identity or IRSA|
|GitHub Actions|OIDC and IAM role|
|Jenkins|Workload or federated role|

## ASSUMEROLE VS PASSROLE

text

```
AssumeRole = Obtain temporary credentials

PassRole = Authorize passing role to AWS service
```

## CROSS-ACCOUNT ACCESS

text

```
Source Identity
     |
AssumeRole Permission
     |
Target Trust Policy
     |
STS Temporary Credentials
     |
Target Role Permissions
     |
Target Resource
```

## ENTERPRISE ARCHITECTURE

mermaid

```
flowchart TD
    A[Corporate IdP]
    A --> B[IAM Identity Center]
    B --> C[Groups]
    C --> D[Permission Sets]
    D --> E[AWS Organizations]
    E --> F[DEV]
    E --> G[TEST]
    E --> H[STAGING]
    E --> I[PROD]
    E --> J[SHARED SERVICES]
```

## TROUBLESHOOTING COMMANDS

bash

```
aws sts get-caller-identity

aws iam get-role \
  --role-name DeploymentRole

aws iam list-attached-role-policies \
  --role-name DeploymentRole

aws iam simulate-principal-policy \
  --policy-source-arn ROLE_ARN \
  --action-names s3:GetObject \
  --resource-arns RESOURCE_ARN
```

## TROUBLESHOOTING CHECKLIST

text

```
[ ] Correct AWS account?
[ ] Correct principal?
[ ] Correct role session?
[ ] Correct action?
[ ] Correct resource ARN?
[ ] Applicable Allow?
[ ] Explicit Deny?
[ ] Resource policy?
[ ] Permissions boundary?
[ ] SCP?
[ ] RCP?
[ ] Session policy?
[ ] VPC endpoint policy?
[ ] KMS permissions?
[ ] Trust policy?
[ ] PassRole?
[ ] Service-specific restriction?
[ ] Network connectivity?
```

## TOP INTERVIEW TOPICS

1. Policy evaluation.
2. Trust policies.
3. AssumeRole.
4. PassRole.
5. Cross-account access.
6. Permissions boundaries.
7. SCP and RCP.
8. IAM Identity Center.
9. GitHub OIDC.
10. ECS task and execution roles.
11. EKS Pod Identity.
12. KMS authorization.
13. Resource-based policies.
14. ABAC.
15. AccessDenied troubleshooting.

## GOLDEN INTERVIEW ANSWER

> I would centralize workforce authentication using a corporate identity provider and IAM Identity Center. I would organize employees into groups and assign reusable permission sets across multiple AWS accounts. For engineering teams, I would combine RBAC and ABAC so that access reflects both responsibilities and project or environment attributes.
> 
> For workloads, I would use dedicated IAM roles and temporary credentials. CI/CD pipelines would authenticate using OIDC instead of permanent access keys. I would separate build, deployment and runtime permissions.
> 
> For multi-account environments, I would use AWS Organizations, appropriate SCP guardrails, cross-account roles and AWS RAM for supported shared resources. I would use permissions boundaries for controlled IAM delegation and evaluate RCPs and data perimeter controls where appropriate.
> 
> Finally, I would manage IAM through Terraform and policy-as-code, validate permissions using IAM Access Analyzer, monitor activity through CloudTrail and conduct periodic access reviews.

---

# OFFICIAL AWS RESEARCH AND DOCUMENTATION

These are the primary references for continuing your learning.

## 1. IAM Fundamentals and Policy Evaluation

|Topic|Resource|
|---|---|
|IAM Introduction|AWS IAM Introduction|
|IAM Policy Types|[AWS IAM Policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)|
|JSON Policy Grammar|Policy Grammar|
|Identity vs Resource Policies|Policy Comparison|
|Policy Evaluation|[Evaluation Logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)|
|Explicit Deny and Allow|Detailed Evaluation|
|Permissions Boundaries|Boundary Documentation|

## 2. Workforce Identity and Enterprise Access

|Topic|Resource|
|---|---|
|IAM Identity Center|Identity Center Documentation|
|Permission Sets|Permission Set Documentation|
|ABAC|Identity Center ABAC|
|External Identity Providers|Identity Source Documentation|
|SCIM|Automatic Provisioning|

## 3. Multi-Account Architecture

|Topic|Resource|
|---|---|
|AWS Organizations|Organizations Documentation|
|SCP|Service Control Policies|
|RCP|Resource Control Policies|
|Control Tower|Control Tower Documentation|
|AWS RAM|Resource Access Manager|
|Transit Gateway|Transit Gateway Documentation|

## 4. Advanced IAM and Security

|Topic|Resource|
|---|---|
|STS|AWS STS Documentation|
|OIDC|IAM OIDC Federation|
|IAM PassRole|Passing a Role|
|Data Perimeters|AWS Data Perimeter Guidance|
|Access Analyzer|[IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)|
|Policy Validation|Policy Validation|
|IAM Security|IAM Best Practices|

## 5. DevOps Integrations

|Topic|Resource|
|---|---|
|GitHub OIDC|GitHub OIDC with AWS|
|ECS IAM|ECS IAM Roles|
|Lambda|Lambda Execution Roles|
|EKS Pod Identity|EKS Pod Identity|
|IRSA|IAM Roles for Service Accounts|
|KMS|AWS KMS Documentation|
|Secrets Manager|Secrets Manager Documentation|
|CloudTrail|CloudTrail Documentation|

---

# FINAL LEARNING OBJECTIVE

By the end of this handbook, you should be capable of the following:

|Skill|Expected Capability|
|---|---|
|IAM Fundamentals|Explain users, groups, roles and policies|
|Policy Writing|Write and validate JSON policies|
|Workforce Access|Design flexible access for multiple teams|
|ABAC/RBAC|Implement hybrid authorization|
|Identity Center|Design centralized workforce access|
|Policy Evaluation|Explain complex Allow/Deny behavior|
|STS|Implement temporary credentials|
|PassRole|Secure workload role delegation|
|Multi-Account|Design enterprise AWS Organizations|
|Cross-Account|Implement trusted access|
|Resource Sharing|Use RAM and resource policies|
|CI/CD|Configure OIDC-based authentication|
|Workloads|Secure EC2, Lambda, ECS and EKS|
|KMS|Understand encryption authorization|
|Terraform|Implement IAM as code|
|Troubleshooting|Diagnose AccessDenied|
|Security|Prevent privilege escalation|
|Governance|Implement continuous access reviews|
|Interviews|Explain and defend production architectures|

---

# 🏆 THE MOST IMPORTANT MINDSET

IAM is not about assigning a DeveloperPolicy to developers and a DevOpsPolicy to DevOps engineers.

Real organizations are more complicated.

An engineer may work on several projects, deploy to testing, troubleshoot development, inspect production logs and temporarily participate in incident response.

A good IAM architecture supports these responsibilities without creating unnecessary access to unrelated resources.

The objective is to design access around:

- Identity.
- Responsibility.
- Project.
- Environment.
- Capability.
- Resource.
- Duration.
- Business approval.
- Security boundaries.

**The difference between knowing AWS IAM and engineering AWS IAM is understanding how all these dimensions work together.**

That is the level expected of a DevOps Engineer, Senior DevOps Engineer or Platform Engineer working with modern AWS environments.

---

<p align="center"> <b>☁️ AWS IAM MASTER HANDBOOK</b> <br> <i>Understand it. Design it. Implement it. Test it. Troubleshoot it. Master it. 
---- @sidmulajkar

</i> <br><br> <b>DEVOPS | PLATFORM ENGINEERING | CLOUD SECURITY</b> </p>
