
# ☁️ AWS IAM MASTER HANDBOOK

### From Zero to Professional | DevOps & Platform Engineering | Startup to Enterprise

<p align="center">
  <img src="https://img.shields.io/badge/AWS-IAM-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/DevOps-Platform_Engineering-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Level-Beginner_to_Advanced-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Architecture-Multi_Account-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Enterprise_IAM-red?style=for-the-badge" />
</p>


> **The practical AWS IAM guide for engineers who need to design, implement, troubleshoot and explain real-world cloud access architectures.**

This handbook teaches AWS IAM from fundamentals through advanced enterprise architecture.

It deliberately covers different operating models:

- Micro-startups with engineers performing multiple responsibilities.
- Growing startups with overlapping DevOps, development and QA responsibilities.
- Mid-sized organizations with shared infrastructure and application teams.
- MNCs with centralized identity, platform engineering, security governance and delegated application ownership.
- Organizations operating multiple AWS accounts and sharing infrastructure, networking, logs, artifacts and data.
- Hybrid organizations where developers, testers, SREs and DevOps engineers need overlapping but controlled permissions.

**The objective is not to memorize IAM policies. It is to understand how to design access around the actual work people and workloads perform.**

---

# 📚 TABLE OF CONTENTS

|#|Chapter|Level|
|---|---|---|
|01|IAM Fundamentals|Beginner|
|02|Understanding IAM Policy JSON|Beginner|
|03|ARNs, Actions and Resources|Beginner|
|04|IAM Users, Groups, Roles and Identity Center|Beginner|
|05|Flexible Organizational Access Models|Intermediate|
|06|Designing IAM for Startups|Intermediate|
|07|Designing IAM for MNCs|Advanced|
|08|Policy Types and Policy Reuse|Intermediate|
|09|IAM Policy Evaluation Engine|Advanced|
|10|Conditions and Policy Variables|Advanced|
|11|RBAC, ABAC and Hybrid Authorization|Advanced|
|12|IAM Roles and Trust Policies|Intermediate|
|13|STS, AssumeRole and PassRole|Advanced|
|14|Multi-Account AWS Architecture|Advanced|
|15|Cross-Account Access and Resource Sharing|Advanced|
|16|Shared Services and Centralized Infrastructure|Advanced|
|17|Production Access and Just-in-Time Permissions|Advanced|
|18|Permissions Boundaries|Advanced|
|19|SCP and RCP|Advanced|
|20|IAM Identity Center and Enterprise SSO|Advanced|
|21|CI/CD IAM and OIDC|Advanced|
|22|EC2, Lambda, ECS and EKS IAM|Advanced|
|23|Terraform and IAM as Code|Advanced|
|24|Production Security and Governance|Professional|
|25|AccessDenied Troubleshooting|Professional|
|26|Top 20 DevOps Interview Questions|Interview|
|27|Ten Production Scenarios|Interview|
|28|Seven Hands-on Labs|Practical|
|29|Enterprise Capstone Project|Professional|
|30|Revision Guide|Revision|
|31|One-Page Cheat Sheet|Revision|
|32|Official Documentation and Resources|Reference|

---

# 1. UNDERSTANDING AWS IAM

## 1.1 What is AWS IAM?

IAM stands for Identity and Access Management.

It controls:

- Who can access AWS.
- What resources they can access.
- What actions they can perform.
- Under what conditions those actions are permitted.

Imagine a company with:

- 15 developers.
- 4 QA engineers.
- 3 DevOps engineers.
- 2 DBAs.
- 1 security engineer.

They share AWS infrastructure.

Should everyone receive administrator access?

No.

However, should only DevOps engineers be allowed to deploy applications?

Not necessarily.

A tester might need to deploy a testing build. A developer might need to deploy a feature branch. A DevOps engineer might need to troubleshoot infrastructure but not access application secrets.

IAM lets us implement these different requirements.

## 1.2 The Four Questions of IAM

|Question|Example|
|---|---|
|WHO?|Developer, tester, pipeline, Lambda|
|WHAT?|S3 bucket, EC2 instance, RDS database|
|WHICH ACTION?|Read, write, deploy, delete|
|UNDER WHAT CONDITIONS?|Development only, approved branch, MFA, specific account|

## 1.3 Authentication vs Authorization

|Authentication|Authorization|
|---|---|
|Verifies identity|Determines permissions|
|Who are you?|What can you do?|
|SSO, credentials, MFA|IAM policies and resource policies|

Example:

An employee logs into AWS through corporate SSO.

Authentication verifies their identity.

Authorization determines whether they can:

- Access development.
- Deploy to staging.
- Read production logs.
- Modify production infrastructure.

## 1.4 The Most Important IAM Principle

**Do not design permissions only around job titles. Design them around responsibilities, resources and risk.**

A developer may have:

- Development access.
- Feature deployment access.
- Read-only staging access.
- Temporary production troubleshooting access.

A QA engineer may have:

- Test execution access.
- Deployment access to testing.
- CloudWatch log access.
- Restricted database access.

These are different permission capabilities, not necessarily different departments.

---

# 2. IAM FUNDAMENTALS

## 2.1 Main IAM Components

|Component|Purpose|
|---|---|
|IAM User|Individual IAM identity|
|IAM Group|Collection of IAM users|
|IAM Role|Assumable identity|
|IAM Policy|Defines permissions|
|Trust Policy|Defines who can assume a role|
|STS|Issues temporary credentials|
|Permissions Boundary|Limits identity-based permissions|
|SCP|Organization-level principal guardrail|
|RCP|Organization-level resource guardrail|
|IAM Identity Center|Centralized workforce access|
|Resource Policy|Controls access to an AWS resource|

## 2.2 IAM User

An IAM user represents an identity inside an AWS account.

Historically, companies created individual IAM users for employees.

For example:

text

```
AWS ACCOUNT
    |
    +---- john
    +---- david
    +---- mike
    +---- sarah
```

An IAM user can have:

- Console password.
- Access keys.
- Attached policies.
- Group membership.

However, modern workforce access should generally use federation and IAM Identity Center instead of permanent IAM users.

IAM users remain relevant for legacy systems and certain specialized requirements.

## 2.3 IAM Groups

IAM groups are collections of IAM users.

Example:

text

```
DEVELOPERS
    |
    +---- John
    +---- David
    +---- Sarah
```

Attach a policy to the group:

text

```
Developers
    |
    +---- DeveloperS3Policy
    +---- DeveloperLogsPolicy
```

Members receive applicable group permissions.

### Can one user belong to multiple groups?

Yes.

text

```
                 JOHN
                   |
       +-----------+-----------+
       |           |           |
   Developers   ProjectAlpha  CloudReadOnly
```

John receives permissions through the applicable policies attached to all three groups.

### Can IAM groups contain other groups?

No. IAM groups cannot be nested.

Also, do not confuse IAM groups with corporate directory groups or IAM Identity Center groups.

## 2.4 IAM Roles

An IAM role is an identity that trusted principals can assume.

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
- GitHub Actions.
- Jenkins.
- Cross-account deployment.
- Temporary human access.

### User vs Group vs Role

|IAM User|IAM Group|IAM Role|
|---|---|---|
|Individual identity|Collection of users|Assumable identity|
|Can have credentials|Cannot sign in independently|Provides temporary credentials|
|Can receive policies|Policies apply to members|Has trust and permission policies|

---

# 3. UNDERSTANDING IAM POLICY JSON

This is one of the most important interview topics.

## 3.1 Standard Policy Structure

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

## 3.2 Understand Every Element

|Element|Explanation|
|---|---|
|Version|Policy language version|
|Statement|Permission statement|
|Sid|Optional statement identifier|
|Effect|Allow or Deny|
|Action|AWS API operation|
|NotAction|Excludes actions from the statement's action set|
|Resource|Resource ARN|
|NotResource|Excludes resources|
|Principal|Used in applicable resource-based policies|
|NotPrincipal|Principal exclusion in applicable resource policies|
|Condition|Additional authorization conditions|

Important: `Principal` is generally used in resource-based policies and trust policies, not ordinary identity-based permission policies.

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

Meaning:

Allow reading objects inside the company-data bucket.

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

Meaning:

Deny deletion of objects in the specified bucket.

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

Different statements can express different permission requirements.

---

# 4. ARNs AND AWS ACTIONS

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

|Service|Action|Purpose|
|---|---|---|
|S3|`s3:GetObject`|Read object|
|S3|`s3:PutObject`|Upload object|
|S3|`s3:DeleteObject`|Delete object|
|S3|`s3:ListBucket`|List bucket contents|
|EC2|`ec2:DescribeInstances`|View instances|
|EC2|`ec2:StartInstances`|Start instances|
|EC2|`ec2:StopInstances`|Stop instances|
|ECS|`ecs:UpdateService`|Update service|
|ECR|`ecr:GetAuthorizationToken`|Authenticate|
|Lambda|`lambda:InvokeFunction`|Invoke function|
|IAM|`iam:PassRole`|Pass role to a service|
|STS|`sts:AssumeRole`|Assume role|
|Secrets Manager|`secretsmanager:GetSecretValue`|Read secret|
|KMS|`kms:Decrypt`|Decrypt data|
|CloudWatch Logs|`logs:GetLogEvents`|Read log events|

## 4.3 Bucket-Level vs Object-Level ARNs

Bucket:

text

```
arn:aws:s3:::company-data
```

Objects:

text

```
arn:aws:s3:::company-data/*
```

For example:

- `s3:ListBucket` generally uses the bucket ARN.
- `s3:GetObject` uses the object ARN.
- `s3:PutObject` uses the object ARN.

A common beginner mistake is using the bucket ARN for every S3 action.

Always check the AWS Service Authorization Reference because not every action supports resource-level restrictions.

---

# 5. FLEXIBLE ORGANIZATIONAL ACCESS MODELS

**This is the most important architectural improvement over the previous handbook.**

Real companies do not always have fixed, isolated responsibilities.

A person may perform multiple activities, and several people from different teams may need the same capability.

## 5.1 Separate People, Responsibilities and Permissions

Consider a company with:

- Developers.
- QA engineers.
- DevOps engineers.
- SRE engineers.
- Product engineers.
- DBAs.

A traditional approach:

text

```
Developer Group -> Developer Policy
QA Group        -> QA Policy
DevOps Group    -> DevOps Policy
```

This becomes restrictive as soon as responsibilities overlap.

A more flexible approach:

mermaid

```
flowchart TD
    A[Employee Identity] --> B[Group Membership]
    A --> C[Project Assignment]
    A --> D[Temporary Responsibility]

    B --> E[Base Access]
    C --> F[Project Access]
    D --> G[Temporary Access]

    E --> H[Effective Permissions]
    F --> H
    G --> H

    H --> I[AWS Resources]
```

The important idea is that one person can receive permissions from multiple independently managed access assignments.

## 5.2 Design Around Capabilities

Instead of creating only job-title policies, create reusable capability policies.

|Capability|Example Permissions|
|---|---|
|ApplicationRead|Read application resources|
|ApplicationDeploy|Deploy approved application versions|
|ApplicationLogsRead|Read CloudWatch logs|
|TestExecution|Invoke test APIs and Lambda functions|
|TestDataAccess|Access approved test data|
|InfrastructureRead|Inspect infrastructure|
|InfrastructureDeploy|Deploy infrastructure changes|
|DatabaseRead|Read approved database information|
|ProductionDiagnostics|Inspect production logs and metrics|
|IncidentResponse|Perform approved incident operations|

These capabilities can be combined according to business requirements.

### Example: Developer

text

```
Developer
   |
   +---- ApplicationRead
   +---- ApplicationDeploy-Dev
   +---- ApplicationLogsRead
   +---- TestDataAccess
   +---- InfrastructureRead
```

### Example: QA Engineer

text

```
QA Engineer
   |
   +---- ApplicationRead
   +---- ApplicationDeploy-Test
   +---- TestExecution
   +---- ApplicationLogsRead
   +---- TestDataAccess
```

### Example: DevOps Engineer

text

```
DevOps Engineer
   |
   +---- InfrastructureRead
   +---- InfrastructureDeploy-NonProd
   +---- ApplicationDeploy
   +---- DeploymentLogsRead
   +---- MonitoringAccess
```

### Example: SRE Engineer

text

```
SRE Engineer
   |
   +---- ProductionDiagnostics
   +---- MonitoringAccess
   +---- IncidentResponse
   +---- InfrastructureRead
```

Notice that some capabilities overlap.

That is intentional.

## 5.3 Build an Access Matrix

A practical example:

|Capability|Developer|QA|DevOps|SRE|
|---|---|---|---|---|
|Read development logs|Yes|Yes|Yes|Yes|
|Deploy development|Yes|Limited|Yes|Yes|
|Deploy testing|Limited|Yes|Yes|Yes|
|Read staging logs|Yes|Yes|Yes|Yes|
|Deploy staging|Approved|Approved|Yes|Yes|
|Read production logs|Temporary|Temporary|Yes|Yes|
|Restart production service|No routine access|No routine access|Controlled|Controlled|
|Modify production networking|No|No|Restricted|Restricted|
|Read production secrets|No routine access|No routine access|No routine access|Approved break-glass process|
|Modify IAM policies|No|No|Restricted|Restricted|

This is illustrative.

Actual access depends on:

- Application ownership.
- Risk classification.
- Compliance requirements.
- Operational responsibilities.
- Approval procedures.
- Separation-of-duties requirements.

## 5.4 Why This Is Better

Suppose a developer moves from Project Alpha to Project Beta.

With capability-based design:

1. Remove Project Alpha assignment.
2. Add Project Beta assignment.
3. Retain general developer capabilities.
4. Revoke any temporary access that is no longer needed.

You do not need to rebuild the developer's entire permission model.

## 5.5 Important Implementation Detail

IAM does not automatically understand your company's job responsibilities.

You implement these access models using combinations of:

- IAM Identity Center groups.
- Permission sets.
- Account assignments.
- IAM roles.
- Customer-managed policies.
- ABAC.
- Session policies.
- Resource policies.
- Temporary role assumptions.

A capability is an architectural concept. It may be implemented as a separate permission set, a policy attached to a permission set, or a workload role depending on the access requirement.

Do not create hundreds of tiny roles without considering management overhead.

The objective is reusable, understandable permission boundaries.

---

# 6. DESIGNING IAM FOR STARTUPS

Startups need flexibility without building an enterprise bureaucracy.

## 6.1 Micro-Startup: 5–10 Engineers

Imagine a company with:

- 3 full-stack developers.
- 1 QA engineer.
- 1 DevOps engineer.
- 1 technical lead.

The same person may develop, deploy, test and troubleshoot.

A rigid architecture may create unnecessary friction.

### Suggested Starting Architecture

mermaid

```
flowchart TD
    A[Corporate Identity]
    A --> B[IAM Identity Center]
    B --> C[Engineering Access]
    B --> D[QA Access]
    B --> E[Platform Access]

    C --> F[Development Resources]
    C --> G[Application Logs]

    D --> H[Test Resources]
    D --> I[Test Deployments]

    E --> J[Infrastructure]
    E --> K[Deployment Pipeline]
```

### Account Strategy

A very small startup may begin with:

text

```
AWS Organization
    |
    +---- Management Account
    |
    +---- Workload Account
```

As the company grows, introduce separate development and production accounts.

Do not treat one-account architecture as the permanent target.

Separate accounts provide meaningful security and operational isolation.

## 6.2 Growing Startup: 15–50 Engineers

Now consider:

- 12 developers.
- 5 QA engineers.
- 4 DevOps engineers.
- 2 SRE engineers.
- 2 DBAs.
- 1 security engineer.

Different people need overlapping permissions.

Suggested architecture:

mermaid

```
flowchart TD
    A[Identity Center]
    A --> B[Engineering]
    A --> C[QA]
    A --> D[Platform]
    A --> E[Security]
    A --> F[Database]

    B --> G[Development]
    B --> H[Feature Deployment]

    C --> I[Testing]
    C --> J[Test Logs]

    D --> K[Infrastructure]
    D --> L[Deployment Pipeline]

    E --> M[Audit Access]
    F --> N[Database Operations]
```

### Suggested Account Structure

text

```
AWS Organization
    |
    +---- Management
    |
    +---- Shared Services
    |
    +---- Development
    |
    +---- Testing
    |
    +---- Production
```

This is an example, not a mandatory template.

Depending on cost, team size, application isolation and operational maturity, a startup might use:

- One non-production account and one production account.
- Separate accounts per environment.
- Separate accounts per application.
- A shared services account plus workload accounts.

## 6.3 Startup Access Examples

### Example A: Developer Needs Deployment Access

Requirement:

A developer needs to deploy a feature branch to development.

Recommended approach:

1. Authenticate through corporate identity.
2. Obtain a development permission set.
3. Use a dedicated development deployment role.
4. Restrict deployment to approved resources.
5. Allow required application and deployment operations.
6. Avoid unrestricted IAM administration.

### Example B: QA Needs Deployment and Logs

Requirement:

A tester must deploy a testing build and inspect logs.

Recommended access:

text

```
QA
 |
 +---- Test Deployment Role
 |
 +---- CloudWatch Read Role
 |
 +---- Test API Invocation
 |
 +---- Test Database Access
```

Do not assume QA requires only read-only access.

### Example C: Developer Needs Production Diagnostics

Requirement:

A developer is investigating a production defect.

Recommended approach:

- Keep normal production permissions restricted.
- Provide temporary production log access.
- Require approval where appropriate.
- Use an auditable role.
- Record the reason for access.
- Remove access automatically when the session expires.

### Example D: DevOps Engineer Needs Infrastructure Access

Requirement:

A DevOps engineer manages ECS and Terraform but should not read application secrets.

Separate:

text

```
InfrastructureManagementRole
ApplicationDeploymentRole
ProductionDiagnosticsRole
```

Avoid a single all-powerful role when separate roles can reduce risk.

## 6.4 When Should a Startup Introduce More AWS Accounts?

Introduce account separation when:

- Production needs stronger isolation.
- Teams own independent workloads.
- Compliance requirements increase.
- Shared infrastructure needs central ownership.
- Different environments require different guardrails.
- Billing and cost ownership need clearer boundaries.
- Multiple teams deploy independently.

The correct number of accounts depends on isolation and governance requirements, not simply employee count.

---

# 7. DESIGNING IAM FOR MNCS AND LARGE ORGANIZATIONS

A large company may have:

- Hundreds of developers.
- Multiple product teams.
- Central platform engineering.
- Security and compliance teams.
- Dedicated SRE teams.
- Multiple AWS accounts.
- Central networking and logging.
- External vendors and contractors.

The architecture needs central governance without preventing teams from operating independently.

## 7.1 Recommended High-Level Architecture

mermaid

```
flowchart TD
    A[Corporate Identity Provider]
    A --> B[IAM Identity Center]

    B --> C[Engineering Groups]
    B --> D[Platform Groups]
    B --> E[Security Groups]
    B --> F[QA Groups]
    B --> G[Operations Groups]

    C --> H[Permission Sets]
    D --> H
    E --> H
    F --> H
    G --> H

    H --> I[AWS Organizations]

    I --> J[Security OU]
    I --> K[Infrastructure OU]
    I --> L[Workloads OU]
    I --> M[Sandbox OU]

    L --> N[Production Accounts]
    L --> O[NonProduction Accounts]
```

## 7.2 Separate Central Governance from Workload Ownership

Central platform/security teams typically own:

- Account provisioning.
- Identity federation.
- Organization guardrails.
- Logging architecture.
- Security monitoring.
- Network foundations.
- Approved role patterns.
- Policy standards.

Application teams typically own:

- Application deployment.
- Workload-specific roles.
- Application resources.
- Application monitoring.
- Application-specific data access.

This avoids two extremes:

1. Every developer has unrestricted access.
2. Every small change requires a central security engineer.

## 7.3 Delegated Administration

For example:

text

```
Central Platform Team
       |
       +---- Creates approved role templates
       |
       +---- Defines permission boundaries
       |
       +---- Controls organization guardrails
       |
       +---- Maintains shared infrastructure
                   |
                   v
            Application Teams
                   |
                   +---- Manage workload roles
                   +---- Deploy applications
                   +---- Manage approved resources
```

Delegated IAM administration should be constrained by carefully designed permissions boundaries and restrictions on IAM policy modification, role trust changes and `iam:PassRole`.

## 7.4 MNC Access Architecture

|Team|Normal Access|Elevated Access|
|---|---|---|
|Developers|Development and application resources|Approved diagnostics|
|QA|Testing and test deployments|Staging validation|
|DevOps|Infrastructure and CI/CD|Controlled production deployment|
|SRE|Monitoring and operations|Incident response|
|Security|Audit and security tooling|Approved security remediation|
|DBA|Database administration|Production database operations|
|Platform|Shared infrastructure|Organization-approved administration|
|Finance|Billing and cost reports|Billing administration|

These are capability examples, not universal job-title defaults.

## 7.5 The Key MNC Principle

**Centralize identity and guardrails. Delegate workload operations.**

This provides consistency without making every engineering team dependent on a central access administrator.

---

# 8. POLICY TYPES AND POLICY REUSE

## 8.1 Identity-Based Policies

Attached to:

- IAM users.
- IAM groups.
- IAM roles.

They define what an identity can do.

## 8.2 Resource-Based Policies

Attached to resources.

Examples:

- S3 bucket policies.
- SQS queue policies.
- SNS topic policies.
- KMS key policies.
- Lambda resource policies.

They define which principals can access the resource.

## 8.3 Managed Policies vs Inline Policies

|Type|Purpose|
|---|---|
|AWS managed|Maintained by AWS|
|Customer managed|Created and maintained by your organization|
|Inline|Embedded directly in one identity|

### Customer-Managed Policies

Examples:

text

```
Company-Application-Logs-Read
Company-Dev-S3-Access
Company-Test-Deployment
Company-Production-Diagnostics
Company-Approved-PassRole
```

Advantages:

- Reusable.
- Centrally maintained.
- Versioned.
- Easier to audit.
- Easier to update consistently.

### Inline Policies

Use when a policy is tightly coupled to one identity and does not need reuse.

Do not create an unnecessarily large collection of one-off policies.

## 8.4 Policy Composition Example

A QA engineer could receive:

text

```
QA Permission Set
    |
    +---- CloudWatchLogsRead
    |
    +---- TestApplicationInvoke
    |
    +---- TestS3ReadWrite
    |
    +---- TestDeployment
```

The deployment capability may be implemented separately from the general QA permissions.

This makes access easier to review and revoke.

---

# 9. IAM POLICY EVALUATION ENGINE

One of the highest-priority interview topics.

## 9.1 Basic Rules

1. Requests are generally denied by default.
2. An applicable Allow is required.
3. An applicable explicit Deny overrides an Allow.
4. Permissions boundaries restrict applicable identity-based permissions.
5. SCPs and RCPs impose organization-level maximums.
6. Session policies can restrict temporary credentials.
7. Resource-based policies can independently grant access, subject to applicable authorization rules.

## 9.2 Example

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

Question:

Can the principal delete S3 objects?

Answer:

No, where the explicit Deny applies.

## 9.3 Union and Intersection

|Combination|General Behavior|
|---|---|
|Same-account identity and resource policy|Applicable grants generally combine|
|Identity policy and permissions boundary|Intersection|
|Identity policy and session policy|Intersection|
|Identity policy and SCP|Subject to organization maximum|
|Resource access and applicable RCP|Subject to resource-side organization maximum|

Explicit Deny overrides an Allow.

### Important Advanced Exception

Resource-based policy evaluation depends on the principal specified.

For example:

- A resource policy granting to a role ARN is evaluated differently from one granting directly to a role-session ARN.
- Same-account resource policies granting directly to a role session can grant permissions that are not limited by certain implicit Denies in identity policies, permissions boundaries or session policies.
- Explicit Deny remains effective.

This is a common advanced interview trap.

Do not say that every resource-based grant is always restricted by every identity-based boundary.

## 9.4 AccessDenied Example

A user has AdministratorAccess but cannot terminate an EC2 instance.

Investigate:

1. Actual caller identity.
2. Explicit Deny.
3. SCP.
4. Permissions boundary.
5. Session policy.
6. Resource authorization.
7. Service-specific restrictions.

Do not immediately attach another administrator policy.

---

# 10. CONDITIONS AND POLICY VARIABLES

## 10.1 Conditions

A condition restricts when a statement applies.

Example:

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::company-data/*",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "203.0.113.10/32"
        }
      }
    }
  ]
}
```

This is an illustrative example using a documentation IP range.

## 10.2 Common Condition Keys

|Key|Purpose|
|---|---|
|`aws:PrincipalArn`|Principal ARN|
|`aws:PrincipalTag`|Principal attributes|
|`aws:ResourceTag`|Resource attributes|
|`aws:RequestedRegion`|Requested Region|
|`aws:SourceIp`|Source IP|
|`aws:SourceVpce`|VPC endpoint|
|`aws:PrincipalOrgID`|AWS Organization ID|
|`aws:MultiFactorAuthPresent`|MFA context|
|`iam:PassedToService`|Service receiving a passed role|
|`aws:RequestTag`|Tags supplied in a request|

Always verify whether the key is available for the specific action and resource type.

## 10.3 Example: Restricting Deployment by Environment Tag

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Environment": "Dev"
        }
      }
    }
  ]
}
```

Important:

Check service support for resource-level permissions and tag-based authorization. Some actions require `"Resource": "*"` and do not support resource-tag conditions in the way you might expect.

## 10.4 Policy Variables

Example:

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

The policy uses the principal's Project tag.

If the principal has:

text

```
Project = Alpha
```

The intended object path becomes:

text

```
company-projects/Alpha/*
```

Authorization-related tags must be protected against unauthorized modification.

---

# 11. RBAC, ABAC AND HYBRID AUTHORIZATION

## 11.1 RBAC

Role-Based Access Control.

Permissions are based on roles.

text

```
Developer -> Developer capabilities
QA        -> QA capabilities
DevOps    -> Deployment capabilities
DBA       -> Database capabilities
```

## 11.2 ABAC

Attribute-Based Access Control.

Permissions depend on attributes.

Examples:

- Department.
- Project.
- Environment.
- CostCenter.
- Application.
- DataClassification.

Example:

text

```
John:
  Department = Engineering
  Project = Alpha
  Environment = Dev

David:
  Department = Engineering
  Project = Beta
  Environment = Dev
```

## 11.3 ABAC Policy Example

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

## 11.4 Hybrid RBAC + ABAC

This is often a useful enterprise model.

RBAC determines the general capability.

ABAC determines which resources the principal can use.

Example:

text

```
Developer Permission Set
        |
        v
Can read/write approved project data
        |
        v
Project tag determines scope
        |
        +---- Alpha resources
        +---- Beta resources
        +---- Gamma resources
```

### Comparison

|RBAC|ABAC|
|---|---|
|Role-based|Attribute-based|
|Easy to understand|More dynamic|
|Good for job responsibilities|Good for project ownership|
|Can create many role variations|Can reduce policy duplication|
|Explicit assignments|Depends on reliable attributes|

Use a hybrid model where it makes sense.

---

# 12. IAM ROLES AND TRUST POLICIES

## 12.1 Trust Policy vs Permission Policy

|Trust Policy|Permission Policy|
|---|---|
|Who can assume the role?|What can the role do?|
|Defines trusted principal|Defines allowed actions|
|Attached as role trust relationship|Attached as role permissions|

## 12.2 EC2 Trust Policy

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

## 12.3 Lambda Trust Policy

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

## 12.4 ECS Trust Policy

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

## 12.5 Why Trust Policies Matter

A role can have powerful permissions.

If an unauthorized principal can assume it, those permissions may be exposed.

Always inspect:

- Principal.
- Action.
- Conditions.
- External account access.
- OIDC subject.
- Audience.
- Source identity.
- MFA requirements where appropriate.

---

# 13. STS, ASSUMEROLE AND PASSROLE

## 13.1 STS

AWS Security Token Service provides temporary credentials.

mermaid

```
flowchart TD
    A[Principal] --> B[Trust Policy]
    B --> C[AssumeRole]
    C --> D[AWS STS]
    D --> E[Temporary Credentials]
    E --> F[Role Permissions]
```

## 13.2 AWS CLI Example

bash

```
aws sts assume-role \
  --role-arn arn:aws:iam::111122223333:role/DeploymentRole \
  --role-session-name DevOpsSession
```

Check identity:

bash

```
aws sts get-caller-identity
```

## 13.3 AssumeRole vs PassRole

|Action|Meaning|
|---|---|
|`sts:AssumeRole`|Obtain temporary credentials|
|`iam:PassRole`|Authorize passing a role to a service|
|`iam:CreateRole`|Create a role|

### PassRole Example

Suppose a pipeline creates a Lambda function.

The Lambda function needs an execution role.

The deployment principal must be authorized to pass that role to Lambda.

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

`iam:PassRole` does not directly assume a role.

The deployment principal may also need permissions to create or update the Lambda function.

---

# 14. MULTI-ACCOUNT AWS ARCHITECTURE

A major change in modern AWS architecture is the use of multiple AWS accounts for isolation, ownership and governance.

## 14.1 Why Multiple Accounts?

An AWS account provides an important security and operational boundary.

Organizations use separate accounts for:

- Production.
- Non-production.
- Security.
- Logging.
- Networking.
- Shared services.
- Individual workloads.
- Experimental environments.

AWS recommends scaling workloads through multiple accounts managed by AWS Organizations.

## 14.2 Example Architecture

mermaid

```
flowchart TD
    A[AWS Organization]
    A --> B[Management Account]
    A --> C[Security OU]
    A --> D[Infrastructure OU]
    A --> E[Workloads OU]
    A --> F[Sandbox OU]

    C --> G[Security Account]
    C --> H[Log Archive Account]

    D --> I[Network Account]
    D --> J[Shared Services Account]

    E --> K[Development Account]
    E --> L[Testing Account]
    E --> M[Staging Account]
    E --> N[Production Account]
```

Not every company needs every account.

Start with meaningful isolation boundaries and expand as requirements grow.

## 14.3 Different Account Organization Patterns

### Pattern A: Environment-Based

text

```
AWS Organization
    |
    +---- Development
    +---- Testing
    +---- Staging
    +---- Production
```

Useful when the same applications move through clearly separated environments.

### Pattern B: Application-Based

text

```
AWS Organization
    |
    +---- Application Alpha
    |       |
    |       +---- Development
    |       +---- Production
    |
    +---- Application Beta
            |
            +---- Development
            +---- Production
```

Useful when different applications have separate owners, budgets or risk requirements.

### Pattern C: Team-Based

text

```
AWS Organization
    |
    +---- Payments Team
    +---- Platform Team
    +---- Analytics Team
    +---- Customer Experience Team
```

Useful when ownership and isolation are strongly aligned with teams.

### Pattern D: Hybrid

text

```
AWS Organization
    |
    +---- Security
    +---- Infrastructure
    +---- Shared Services
    |
    +---- Workloads
            |
            +---- Payments
            |       +---- NonProd
            |       +---- Prod
            |
            +---- Customer Platform
                    +---- NonProd
                    +---- Prod
```

This is often a useful model for growing organizations.

## 14.4 How to Choose?

|Requirement|Suitable Pattern|
|---|---|
|Small startup|Development and production separation|
|Multiple independent products|Application-based|
|Strong team ownership|Team-based|
|Large enterprise|Hybrid|
|Strict production isolation|Separate production accounts|
|Centralized infrastructure|Shared services and infrastructure accounts|

The account design should follow workload ownership, security boundaries, cost allocation and operational requirements.

## 14.5 Organizations and OUs

An OU is an organizational grouping of AWS accounts.

Example:

text

```
Organization
    |
    +---- Security OU
    |
    +---- Infrastructure OU
    |
    +---- Workloads OU
    |       |
    |       +---- Production OU
    |       +---- NonProduction OU
    |
    +---- Sandbox OU
```

OUs help apply consistent organizational policies.

They do not automatically create IAM permissions for employees.

---

# 15. CROSS-ACCOUNT ACCESS AND RESOURCE SHARING

This is essential for real DevOps and Platform Engineering interviews.

## 15.1 Why Cross-Account Access?

Imagine:

text

```
Account A: Development
Account B: Production
Account C: Shared Services
Account D: Security
```

A deployment pipeline in Account C needs to deploy into Account B.

A developer in Account A needs to read shared artifacts in Account C.

A security engineer needs to inspect logs in Account D.

These are different access patterns.

## 15.2 Cross-Account Role Architecture

mermaid

```
flowchart LR
    subgraph A[Account A - Pipeline]
        B[Pipeline Role]
    end

    subgraph C[Account B - Production]
        D[Production Deployment Role]
        E[Application Resources]
    end

    B -->|AssumeRole| D
    D --> E
```

Implementation:

1. Create the target role in Account B.
2. Configure its trust policy.
3. Allow the source principal to assume it.
4. Grant `sts:AssumeRole` in Account A.
5. Attach required deployment permissions to the target role.
6. Check organization restrictions.
7. Test the assumed identity.

## 15.3 Target Role Trust Policy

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

Account A also needs permission to call `sts:AssumeRole` on the target role.

Trust and permission are separate requirements.

## 15.4 Three Important Resource-Sharing Methods

|Method|Best Use|
|---|---|
|AssumeRole|Accessing resources through another account's role|
|Resource-based policy|Directly granting access to a supported resource|
|AWS RAM|Sharing supported AWS resources across accounts|

### Example A: S3 Bucket Sharing

An S3 bucket belongs to Account B.

Account A needs access.

Possible design:

- Identity policy in Account A.
- Bucket policy in Account B.
- Appropriate KMS permissions if encrypted with a customer-managed key.
- Organization and endpoint restrictions where applicable.

### Example B: AWS RAM

Use AWS Resource Access Manager for supported shared resources such as:

- VPC subnets.
- Transit Gateway resources.
- Certain network and infrastructure resources.
- Supported resource types across accounts.

AWS RAM is not a universal replacement for IAM role assumption or resource policies.

### Example C: Cross-Account Deployment

Use AssumeRole when the target account should retain ownership of its deployment permissions.

This provides a clear security boundary.

## 15.5 Cross-Account Interview Explanation

"I would create a dedicated role in each target account, establish a trust relationship with the central deployment role, grant only the required AssumeRole permissions in the source account, and attach environment-specific deployment permissions to each target role. I would validate SCPs, resource policies, KMS permissions and CloudTrail events."

---

# 16. SHARED SERVICES AND CENTRALIZED INFRASTRUCTURE

Organizations frequently share resources between AWS accounts.

This must be treated as an important part of IAM design.

## 16.1 Common Shared Services

|Shared Resource|Why It Is Shared|
|---|---|
|Networking|Centralized connectivity|
|Transit Gateway|Inter-account network routing|
|DNS|Shared name resolution|
|Container registry|Shared application images|
|Artifact repository|Central build artifacts|
|Logging|Central audit and operational visibility|
|Monitoring|Shared observability|
|Security tooling|Central security operations|
|CI/CD|Central deployment platform|
|Data platform|Shared datasets and analytics|

## 16.2 Example Architecture

mermaid

```
flowchart TD
    A[AWS Organization]

    A --> B[Shared Services Account]
    A --> C[Development Account]
    A --> D[Testing Account]
    A --> E[Production Account]
    A --> F[Security Account]

    B --> G[Central ECR]
    B --> H[Artifact Storage]
    B --> I[Shared Networking]
    B --> J[Shared CI/CD]

    C --> K[Development Workloads]
    D --> L[Testing Workloads]
    E --> M[Production Workloads]

    F --> N[Security Monitoring]
```

## 16.3 Central ECR Example

A central account owns an ECR repository.

Production account needs to pull an image.

Required considerations:

1. ECR repository policy.
2. Appropriate identity permissions.
3. ECR authentication.
4. Cross-account repository access.
5. KMS permissions if applicable.
6. Network connectivity.
7. Deployment role permissions.

Do not assume that allowing `ecr:Pull` in the consumer account automatically authorizes every cross-account repository operation.

## 16.4 Centralized Logging

mermaid

```
flowchart TD
    A[Development]
    B[Testing]
    C[Staging]
    D[Production]

    A --> E[Central Log Archive]
    B --> E
    C --> E
    D --> E

    E --> F[Security Team]
    E --> G[Operations Team]
    E --> H[Auditing]
```

Access can be separated:

|Team|Log Permissions|
|---|---|
|Developer|Application-specific logs|
|QA|Test application logs|
|DevOps|Deployment logs|
|SRE|Operational logs|
|Security|Audit and security logs|

A centralized logging account should not mean every employee gets access to every log.

Logs can contain sensitive information.

Use resource-level access, separate log groups, account boundaries and data classification.

## 16.5 AWS RAM vs Resource Policy vs AssumeRole

|Situation|Recommended Starting Point|
|---|---|
|Share supported network resources|AWS RAM|
|Share an S3 bucket|Bucket policy and identity policy|
|Deploy into another account|AssumeRole|
|Central CI/CD access|Federated role plus cross-account roles|
|Read central logs|Resource policy or controlled cross-account role|
|Share supported infrastructure resources|AWS RAM|

Always check the specific AWS service's sharing capabilities.

---

# 17. PRODUCTION ACCESS AND JUST-IN-TIME PERMISSIONS

Production access is not always a simple Yes or No.

People sometimes need controlled access for legitimate operational reasons.

Examples:

- Developer investigating a defect.
- QA validating a release.
- DevOps deploying an approved change.
- SRE responding to an incident.
- DBA investigating a database issue.

## 17.1 Normal vs Elevated Access

|Normal Access|Elevated Access|
|---|---|
|Routine development|Production troubleshooting|
|Standard logs|Sensitive production logs|
|Test deployment|Production deployment|
|Development database|Production database|
|Read-only infrastructure|Approved operational changes|

## 17.2 Just-in-Time Access Workflow

mermaid

```
flowchart TD
    A[Engineer Requests Access]
    A --> B[Reason and Scope]
    B --> C[Approval]
    C --> D[Temporary Role Assignment]
    D --> E[Short-Lived Credentials]
    E --> F[Perform Approved Task]
    F --> G[Session Expires]
    G --> H[Audit Review]
```

## 17.3 Example: Developer Needs Production Logs

Recommended access:

text

```
Developer
    |
    +---- Normal Development Access
    |
    +---- Request Production Diagnostics
              |
              +---- Approval
              |
              +---- Temporary Role
              |
              +---- Specific Log Groups
              |
              +---- Session Expiration
```

Do not grant production administrator access just to read logs.

## 17.4 Example: QA Needs Staging Deployment

Recommended permissions:

- Read staging resources.
- Update approved ECS service.
- Register approved task definition.
- Pass approved task and execution roles.
- Read deployment logs.
- Invoke test APIs.

Restrict unrelated infrastructure operations.

## 17.5 Break-Glass Access

For exceptional emergencies:

- Maintain a separate emergency access procedure.
- Require strong authentication.
- Alert security teams.
- Log all activities.
- Restrict access duration.
- Review every use.
- Rotate or revoke affected credentials as appropriate.

Break-glass access should not become the normal deployment workflow.

---

# 18. PERMISSIONS BOUNDARIES

A permissions boundary defines the maximum permissions that applicable identity-based policies can grant to an IAM user or role.

## 18.1 Example

A developer is allowed to create a workload role.

The developer must not create a role with unrestricted administrative access.

Apply an approved permissions boundary.

mermaid

```
flowchart TD
    A[Developer]
    A --> B[Create Workload Role]
    B --> C[Attach Identity Policy]
    C --> D[Apply Permissions Boundary]
    D --> E[Effective Identity Permissions]
```

## 18.2 Example Boundary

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

Illustrative only.

A production boundary must cover the intended actions and must itself be protected.

## 18.3 Why Companies Use Boundaries

- Delegated IAM administration.
- Developer-created workload roles.
- Controlled self-service infrastructure.
- Preventing excessive identity-based permissions.
- Standardized workload role patterns.

**Important:** A permissions boundary does not grant permissions by itself.

It also does not universally constrain permissions granted through resource-based policies.

---

# 19. SCP AND RCP

## 19.1 Service Control Policy

An SCP defines maximum permissions for principals in governed AWS Organization accounts.

Example:

mermaid

```
flowchart TD
    A[AWS Organization]
    A --> B[Development OU]
    A --> C[Production OU]
    A --> D[Security OU]

    B --> E[Dev Account]
    C --> F[Prod Account]
    D --> G[Security Account]
```

Use cases:

- Region restrictions.
- Restricting dangerous account operations.
- Preventing disabling security services.
- Blocking unapproved services.
- Establishing organization-wide guardrails.

SCPs do not grant permissions.

The organization management account is not restricted by SCPs in the same way as member accounts.

## 19.2 Resource Control Policy

An RCP defines organization-level maximum permissions for supported resources.

|SCP|RCP|
|---|---|
|Principal-focused|Resource-focused|
|Restricts principal permissions|Restricts access to protected resources|
|Applied through Organizations|Applied through Organizations|

RCP coverage is service-dependent.

Do not assume every AWS resource or every authorization path is covered.

## 19.3 Example Interview Scenario

A user has an IAM policy allowing an action but receives AccessDenied.

Possible causes:

- Explicit Deny.
- SCP.
- RCP.
- Permissions boundary.
- Resource policy.
- Session policy.

The correct investigation depends on the action, resource and principal.

---

# 20. IAM IDENTITY CENTER AND ENTERPRISE SSO

IAM Identity Center is a key component of modern workforce access management.

## 20.1 Why Use It?

Imagine:

- 500 employees.
- 30 AWS accounts.
- Multiple teams.
- Multiple environments.

Creating IAM users in every account is difficult to maintain.

IAM Identity Center centralizes workforce access.

## 20.2 Architecture

mermaid

```
flowchart TD
    A[Corporate IdP]
    A --> B[IAM Identity Center]
    B --> C[Groups]
    C --> D[Permission Sets]

    D --> E[Development Account]
    D --> F[Testing Account]
    D --> G[Production Account]
    D --> H[Shared Services Account]

    E --> I[Developer Role]
    F --> J[QA Role]
    G --> K[Production Deployment Role]
```

## 20.3 Groups

text

```
Engineering
QA
DevOps
SRE
Security
Database
Finance
Platform
```

## 20.4 Permission Sets

text

```
Developer
QA-Engineer
Application-Deployment
Infrastructure-ReadOnly
Production-Diagnostics
Security-Audit
Database-Operations
Billing-ReadOnly
```

## 20.5 How Permission Sets Work

A permission set defines access to an AWS account.

When assigned to a user or group, IAM Identity Center provisions corresponding IAM roles in the target account.

A permission set can contain:

- AWS managed policies.
- Customer-managed policies.
- Inline policies.
- Permissions boundaries where supported by the configuration.

A user can receive multiple permission sets.

## 20.6 Example Assignments

|Group|Permission Set|Account|
|---|---|---|
|Engineering|Developer|Development|
|Engineering|ReadOnly|Testing|
|QA|QA-Engineer|Testing|
|QA|Production-Diagnostics|Production, controlled|
|DevOps|Deployment|Development|
|DevOps|Deployment|Staging|
|DevOps|Production-Deployment|Production|
|Security|Security-Audit|Appropriate accounts|
|Finance|Billing-ReadOnly|Appropriate billing accounts|

## 20.7 Important Distinction

IAM Identity Center groups are different from IAM groups.

|IAM Groups|Identity Center Groups|
|---|---|
|Contain IAM users|Represent workforce identities|
|Account-level construct|Centralized workforce construct|
|Attach IAM policies|Used in account and application assignments|
|Not nested|Not nested|

---

# 21. CI/CD IAM AND OIDC

CI/CD IAM is essential for DevOps interviews.

## 21.1 Why Does a Pipeline Need IAM?

A pipeline may need to:

- Pull source code.
- Build Docker images.
- Push images to ECR.
- Deploy ECS services.
- Deploy Lambda.
- Create CloudFormation stacks.
- Read approved deployment secrets.

The pipeline requires an identity.

Avoid using permanent employee credentials.

## 21.2 Recommended Architecture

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

## 21.3 GitHub OIDC Trust Policy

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
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:company/application:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

The OIDC provider must exist.

The trust relationship should be restricted to the intended repository, branch or protected deployment environment.

## 21.4 GitHub Actions Workflow

yaml

```
name: Deploy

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
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ap-south-1

      - name: Verify identity
        run: aws sts get-caller-identity
```

Production recommendations:

- Pin third-party actions to reviewed commit SHAs.
- Protect deployment environments.
- Restrict branch access.
- Use dedicated roles per environment.
- Avoid giving the build role production administration.

## 21.5 Cross-Account Pipeline

mermaid

```
flowchart TD
    A[GitHub Actions]
    A --> B[OIDC]
    B --> C[Central Deployment Role]
    C --> D[AssumeRole]
    D --> E[Development Deployment Role]
    C --> F[AssumeRole]
    F --> G[Staging Deployment Role]
    C --> H[AssumeRole]
    H --> I[Production Deployment Role]
```

Different target roles should have different permissions.

Production deployment should have appropriate approval and audit controls.

## 21.6 Jenkins

Possible authentication models:

- EC2 instance profile.
- Dedicated workload role.
- Federated authentication.
- Cross-account AssumeRole.

Do not distribute permanent AWS access keys to every Jenkins agent.

---

# 22. IAM FOR EC2, LAMBDA, ECS AND EKS

## 22.1 EC2

Use an IAM role associated through an instance profile.

mermaid

```
flowchart TD
    A[EC2 Instance]
    A --> B[Instance Profile]
    B --> C[IAM Role]
    C --> D[S3 Permissions]
```

Verify:

bash

```
aws sts get-caller-identity
```

Avoid permanent access keys on instances.

## 22.2 Lambda

Lambda uses an execution role.

Typical permissions:

- CloudWatch Logs.
- S3.
- DynamoDB.
- SQS.
- Secrets Manager.

The Lambda service must be trusted by the execution role.

## 22.3 ECS

Understand three important roles.

|Role|Responsibility|
|---|---|
|Task execution role|ECS agent operations, including image pulls and log delivery|
|Task role|Permissions used by application code|
|Container instance role|EC2 container instance operations|

Example:

A container starts successfully but cannot access S3.

Investigate the task role first.

Do not automatically modify the task execution role.

## 22.4 EKS

Understand:

- IAM Roles for Service Accounts (IRSA).
- EKS Pod Identity.
- Kubernetes service accounts.
- OIDC trust.
- Workload identity.

Do not give every workload the full node role.

Assign permissions to the individual workload identity.

---

# 23. TERRAFORM AND IAM AS CODE

IAM should be managed like other infrastructure.

## 23.1 Terraform Policy Example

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

## 23.2 Production Practices

- Store IAM code in Git.
- Review changes through pull requests.
- Run policy validation.
- Use Terraform plans.
- Separate environments.
- Protect state files.
- Avoid hardcoded credentials.
- Restrict Terraform execution permissions.
- Review role trust changes.
- Validate policy changes before deployment.

## 23.3 Policy Review Workflow

mermaid

```
flowchart TD
    A[Developer Changes IAM Code]
    A --> B[Pull Request]
    B --> C[Policy Validation]
    C --> D[Security Review]
    D --> E[Terraform Plan]
    E --> F[Approval]
    F --> G[Apply]
    G --> H[CloudTrail Monitoring]
```

---

# 24. PRODUCTION IAM SECURITY AND GOVERNANCE

## 24.1 Essential Best Practices

1. Use least privilege.
2. Prefer temporary credentials.
3. Use federation for workforce access.
4. Use OIDC for CI/CD.
5. Avoid long-lived access keys.
6. Separate production and development.
7. Use dedicated workload roles.
8. Restrict `iam:PassRole`.
9. Protect permissions boundaries.
10. Apply SCP guardrails.
11. Evaluate RCP use cases.
12. Use MFA for appropriate human access.
13. Monitor CloudTrail.
14. Review external resource access.
15. Review unused permissions.
16. Validate policies before deployment.
17. Protect authorization-related tags.
18. Separate duties.
19. Review IAM changes through code review.
20. Conduct periodic access reviews.

## 24.2 IAM Governance Lifecycle

mermaid

```
flowchart TD
    A[Access Request]
    A --> B[Business Justification]
    B --> C[Approval]
    C --> D[Provision Access]
    D --> E[Monitor Usage]
    E --> F[Review Access]
    F --> G{Still Required?}
    G -->|Yes| E
    G -->|No| H[Revoke Access]
```

## 24.3 Useful Governance Tools

|Tool|Purpose|
|---|---|
|CloudTrail|Audit API activity|
|IAM Access Analyzer|Identify access risks|
|IAM Policy Simulator|Test authorization|
|IAM Last Accessed|Review service/action usage|
|AWS Config|Resource configuration tracking|
|Security Hub|Central security findings|
|AWS Organizations|Multi-account governance|

IAM Access Analyzer can identify external access, unused access and policy validation findings.

It can also help generate policies from observed CloudTrail activity.

Generated policies still need engineering and security review.

---

# 25. ACCESSDENIED TROUBLESHOOTING

This is one of the most useful practical DevOps skills.

## 25.1 Troubleshooting Sequence

### Step 1: Identify the Actual Principal

bash

```
aws sts get-caller-identity
```

### Step 2: Identify the Failed Action

Example:

text

```
s3:PutObject
```

### Step 3: Identify the Resource ARN

text

```
arn:aws:s3:::company-artifacts/build.zip
```

### Step 4: Inspect Identity Policies

Does the role allow the action?

### Step 5: Inspect Resource Policies

Does the bucket policy permit the principal?

### Step 6: Check Explicit Deny

Review all applicable policies.

### Step 7: Check Permissions Boundary

Does the boundary allow the operation?

### Step 8: Check SCP and RCP

Could an organization restriction be responsible?

### Step 9: Check Session Policy

Was the assumed role session restricted?

### Step 10: Check Service-Specific Requirements

Examples:

- KMS permissions.
- S3 encryption.
- VPC endpoint policies.
- Object ownership.
- Trust relationship.
- Network connectivity.

### Step 11: Validate

Use:

- IAM Policy Simulator.
- IAM Access Analyzer.
- CloudTrail.
- Service-specific logs.

## 25.2 Useful CLI Commands

Check identity:

bash

```
aws sts get-caller-identity
```

List IAM users:

bash

```
aws iam list-users
```

List groups:

bash

```
aws iam list-groups
```

Get group membership:

bash

```
aws iam get-group \
  --group-name Developers
```

List user policies:

bash

```
aws iam list-attached-user-policies \
  --user-name john
```

List role policies:

bash

```
aws iam list-attached-role-policies \
  --role-name DeploymentRole
```

Inspect role trust:

bash

```
aws iam get-role \
  --role-name DeploymentRole
```

Simulate a policy:

bash

```
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/DeploymentRole \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::company-data/test.txt
```

The simulator does not reproduce every live authorization path. Validate important scenarios with real requests in a sandbox.

---

# 26. TOP 20 DEVOPS AND PLATFORM ENGINEERING INTERVIEW QUESTIONS

## Q1. What is the difference between an IAM user, group and role?

**Answer:**

- User: Individual IAM identity.
- Group: Collection of IAM users.
- Role: Assumable identity with temporary credentials.

In modern enterprises, workforce access generally uses federation and IAM Identity Center.

## Q2. Can one user belong to multiple IAM groups?

Yes.

Applicable group permissions are combined, subject to explicit Deny and other authorization restrictions.

## Q3. Can IAM groups contain other IAM groups?

No. IAM groups cannot be nested.

## Q4. What happens when one policy allows an action and another denies it?

An applicable explicit Deny overrides an Allow.

## Q5. What is the difference between identity-based and resource-based policies?

Identity-based policies attach to identities.

Resource-based policies attach to resources.

Examples include role policies and S3 bucket policies.

## Q6. What is the difference between AssumeRole and PassRole?

AssumeRole obtains temporary credentials.

PassRole authorizes passing a role to an AWS service.

## Q7. What is a permissions boundary?

It limits the maximum permissions that identity-based policies can grant to an IAM entity.

It does not grant permissions itself.

## Q8. What is an SCP?

An SCP establishes maximum permissions for principals in governed AWS Organization accounts.

It does not grant permissions.

## Q9. What is an RCP?

An RCP establishes organization-level maximum permissions for supported resources.

## Q10. How do you manage AWS access for 500 employees?

Use:

- Corporate identity provider.
- IAM Identity Center.
- Groups.
- Permission sets.
- Multiple AWS accounts.
- Workload roles.
- Organization guardrails.
- Access reviews.

## Q11. How would you allow QA to deploy applications?

Give QA a restricted deployment capability for approved testing resources.

Include required deployment actions, logs and approved role passing.

Do not give QA unrestricted infrastructure administration.

## Q12. How would you allow developers to access production logs without giving production administrator access?

Create a restricted diagnostic role or permission set.

Scope it to approved log groups and provide temporary access where appropriate.

## Q13. How do you secure GitHub Actions?

Use OIDC.

Restrict repository, branch or environment in the trust policy.

Grant minimum permissions.

Avoid permanent access keys.

## Q14. How do you deploy into multiple AWS accounts?

Use a central federated deployment identity and dedicated target-account roles.

Assume the target roles using STS.

## Q15. What is the difference between an EC2 instance role and instance profile?

The role contains trust and permission policies.

The instance profile associates the role with EC2.

## Q16. Why can an ECS application fail to access S3?

Possible causes:

- Incorrect task role.
- Missing S3 permissions.
- Incorrect bucket policy.
- KMS restrictions.
- Explicit Deny.
- SCP or endpoint restrictions.

## Q17. How do you prevent developers from creating administrator roles?

Use:

- Restricted IAM administration.
- Permissions boundaries.
- Controlled role templates.
- Restricted `iam:PassRole`.
- Organization guardrails.
- Monitoring.

## Q18. What is the difference between RBAC and ABAC?

RBAC uses roles.

ABAC uses attributes.

A hybrid model can use roles for general capability and attributes for resource scope.

## Q19. What is AWS RAM?

AWS Resource Access Manager allows supported AWS resources to be shared across accounts, OUs or organizations.

It is not a replacement for every cross-account IAM pattern.

## Q20. How would you design IAM for a hybrid startup?

Start with:

- Centralized identity where practical.
- Separate production and non-production access.
- Reusable capabilities.
- Workload-specific roles.
- OIDC-based CI/CD.
- Temporary elevated access.
- Cross-account roles as the account architecture grows.
- Lightweight governance that can scale.

---

# 27. TEN PRODUCTION SCENARIOS

## SCENARIO 1: Developer Needs Production Logs

**Problem:**

A developer is investigating a production bug.

They need CloudWatch access but should not have production administrator permissions.

**Solution:**

- Create a production diagnostic permission set or role.
- Restrict access to approved log groups.
- Require approval where appropriate.
- Use temporary access.
- Audit usage.

**Interview question:**

How do you enable production troubleshooting without giving developers production administration?

**Answer:**

Separate diagnostic permissions from infrastructure modification permissions and provide controlled, auditable access.

---

## SCENARIO 2: QA Needs Deployment Permissions

**Problem:**

QA engineers deploy test builds, invoke APIs and inspect application logs.

A traditional read-only QA policy is insufficient.

**Solution:**

Provide:

- Testing deployment role.
- Approved ECS update permissions.
- Approved `iam:PassRole`.
- CloudWatch read access.
- Test API invocation.
- Test data access.

Keep production permissions separate.

**Interview question:**

Would you give QA DevOps permissions?

**Answer:**

Not necessarily. I would identify the exact deployment operations QA needs and create a restricted deployment capability.

---

## SCENARIO 3: Developer Needs to Deploy a Feature Branch

**Problem:**

A developer wants to test a feature without waiting for the central DevOps team.

**Solution:**

- Use a dedicated development deployment role.
- Restrict deployment to development resources.
- Use approved CI/CD workflows.
- Restrict role passing.
- Avoid production trust relationships.

**Interview question:**

How do you enable developer self-service without giving developers administrator access?

**Answer:**

Provide constrained deployment capabilities and controlled workload roles, with permissions boundaries where developers can create IAM roles.

---

## SCENARIO 4: GitHub Actions Can Push to ECR but Cannot Deploy ECS

**Problem:**

Docker image publishing succeeds, but deployment fails.

**Investigation:**

|Operation|Permission|
|---|---|
|ECR authentication|`ecr:GetAuthorizationToken`|
|Push image|`ecr:PutImage`|
|Upload layers|`ecr:UploadLayerPart`|
|Describe ECS service|`ecs:DescribeServices`|
|Update service|`ecs:UpdateService`|
|Register task definition|`ecs:RegisterTaskDefinition`|
|Pass approved role|`iam:PassRole`|

**Solution:**

Check:

1. Actual assumed role.
2. ECR repository permissions.
3. ECS permissions.
4. `iam:PassRole`.
5. Task role trust.
6. SCP restrictions.

Separate image publishing and deployment permissions where practical.

---

## SCENARIO 5: ECS Cannot Access Secrets Manager

**Problem:**

Application starts but cannot retrieve database credentials.

Error:

text

```
AccessDeniedException:
Not authorized to perform:
secretsmanager:GetSecretValue
```

**Investigation:**

- Correct ECS task role?
- Correct secret ARN?
- `secretsmanager:GetSecretValue`?
- KMS authorization?
- Resource policy?
- Explicit Deny?
- Network connectivity?

Example:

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

The application generally uses its task role.

Do not automatically modify the task execution role.

---

## SCENARIO 6: Developer Creates an Overprivileged IAM Role

**Problem:**

Developers can create workload roles.

One creates a role with excessive permissions.

**Solution:**

- Restrict IAM role creation.
- Require an approved permissions boundary.
- Restrict policy attachment.
- Restrict inline policy creation.
- Restrict trust policy modification.
- Restrict `iam:PassRole`.
- Monitor IAM changes.

A permissions boundary alone is not a complete privilege-escalation prevention system.

---

## SCENARIO 7: One Pipeline Deploys to Multiple AWS Accounts

**Problem:**

A central pipeline deploys to development, staging and production.

**Solution:**

mermaid

```
flowchart TD
    A[CI/CD Pipeline]
    A --> B[OIDC]
    B --> C[Central Role]
    C --> D[Development Role]
    C --> E[Staging Role]
    C --> F[Production Role]
```

Use separate permissions in each account.

Production requires appropriate approval and audit controls.

---

## SCENARIO 8: Centralized ECR Is Shared Across Accounts

**Problem:**

A central platform team owns ECR.

Application accounts need to pull images.

**Solution:**

- Configure repository resource policy.
- Grant appropriate consumer permissions.
- Check ECR authentication.
- Validate cross-account permissions.
- Check KMS and network restrictions where applicable.

**Interview question:**

Why is an ECR identity policy alone sometimes insufficient for cross-account image access?

**Answer:**

Because the repository-owning account must authorize the external account or principal through the appropriate resource permissions.

---

## SCENARIO 9: A Developer Can Read S3 but Cannot Decrypt Objects

**Problem:**

The user can access an S3 object but receives an error when reading encrypted content.

**Likely cause:**

The object uses a customer-managed KMS key and the principal lacks the required KMS authorization.

**Investigation:**

- S3 object permissions.
- KMS key policy.
- KMS identity permissions.
- Encryption context.
- Explicit Deny.
- Cross-account key permissions if applicable.

**Lesson:**

S3 access and KMS decryption are separate authorization requirements.

---

## SCENARIO 10: Shared Logs Are Accessible Across Accounts, but Sensitive Logs Must Remain Restricted

**Problem:**

Developers need application logs, while security teams need audit logs.

**Solution:**

- Central logging account.
- Separate log groups or data stores.
- Resource-specific access.
- Separate security and application roles.
- Encryption controls.
- Audited cross-account access.

Do not give all engineering employees unrestricted access to the log archive.

---

# 28. SEVEN HANDS-ON LABS

> [!WARNING] Use a dedicated AWS sandbox. Do not experiment with production credentials, IAM roles or resources.

## LAB 1: IAM Users, Groups and Multiple Memberships

**Difficulty:** Beginner

### Objective

Understand how group permissions combine.

### Step 1: Create Groups

text

```
Developers
ProjectAlpha
CloudReadOnly
```

### Step 2: Create Users

text

```
john
david
mike
```

### Step 3: Assign Membership

text

```
Developers:
    john
    david

ProjectAlpha:
    john
    mike

CloudReadOnly:
    john
    david
    mike
```

### Step 4: Create a Developer S3 Policy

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
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::iam-training-bucket",
        "arn:aws:s3:::iam-training-bucket/*"
      ]
    }
  ]
}
```

Attach it to Developers.

### Step 5: Test

Expected:

- John receives developer access.
- David receives developer access.
- Mike does not receive developer access through Developers.
- John receives ProjectAlpha permissions separately.

### Challenge

Remove John from Developers but keep him in ProjectAlpha.

Explain which permissions disappear.

---

## LAB 2: Explicit Deny and Policy Evaluation

**Difficulty:** Beginner to Intermediate

### Step 1: Create an Allow Policy

json

```
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

### Step 2: Create a Deny Policy

json

```
{
  "Effect": "Deny",
  "Action": "s3:DeleteObject",
  "Resource": "arn:aws:s3:::iam-training-bucket/*"
}
```

### Step 3

Attach both policies to a sandbox role.

### Step 4: Test

List:

bash

```
aws s3 ls s3://iam-training-bucket
```

Attempt deletion of a disposable test object:

bash

```
aws s3api delete-object \
  --bucket iam-training-bucket \
  --key test-file.txt
```

Expected:

The applicable explicit Deny prevents deletion.

### Challenge

Explain what happens after removing the Deny statement.

---

## LAB 3: EC2 IAM Role

**Difficulty:** Intermediate

### Objective

Understand instance profiles and temporary credentials.

### Steps

1. Create a role.
2. Select EC2 as trusted service.
3. Attach a restricted S3 read policy.
4. Associate it with a disposable EC2 instance.
5. Connect to the instance.
6. Verify identity.

bash

```
aws sts get-caller-identity
```

Test:

bash

```
aws s3 ls s3://iam-training-bucket
```

Expected:

EC2 accesses S3 using temporary role credentials.

No permanent access keys are stored on the instance.

---

## LAB 4: GitHub Actions OIDC

**Difficulty:** Advanced

### Objective

Authenticate a pipeline without permanent AWS credentials.

### Steps

1. Configure the GitHub OIDC provider.
2. Create a deployment role.
3. Configure its trust policy.
4. Restrict repository and branch.
5. Grant minimum permissions.
6. Add `id-token: write`.
7. Configure AWS credentials action.
8. Run:

bash

```
aws sts get-caller-identity
```

Expected:

The workflow assumes the intended deployment role.

### Challenge

Configure the trust policy to reject another repository.

Verify that the unauthorized repository cannot assume the role.

---

## LAB 5: Cross-Account AssumeRole

**Difficulty:** Advanced

### Objective

Deploy from one AWS account into another.

### Account Setup

text

```
Account A:
    CentralPipelineRole

Account B:
    DeploymentRole
```

### Steps

1. Create DeploymentRole in Account B.
2. Add Account A role to its trust policy.
3. Attach restricted deployment permissions.
4. Allow `sts:AssumeRole` from Account A.
5. Assume the target role.
6. Verify identity.

bash

```
aws sts get-caller-identity
```

Expected:

The returned identity belongs to the assumed role in Account B.

### Challenge

Remove the trust relationship and explain why AssumeRole fails.

---

## LAB 6: Production Diagnostic Access

**Difficulty:** Advanced

### Objective

Provide controlled log access without administrator permissions.

### Steps

1. Create a sandbox CloudWatch log group.
2. Create a diagnostic role.
3. Allow required log-reading actions.
4. Restrict the resource to the approved log group.
5. Test access.
6. Verify unrelated log groups remain inaccessible.

Example policy:

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:DescribeLogStreams",
        "logs:GetLogEvents",
        "logs:FilterLogEvents"
      ],
      "Resource": "arn:aws:logs:ap-south-1:111122223333:log-group:/company/application:*"
    }
  ]
}
```

Check the service authorization reference for action-specific resource support and any additional permissions required.

### Challenge

Design a second role that can read deployment logs but not application logs.

---

## LAB 7: Diagnose AccessDenied

**Difficulty:** Advanced

### Step 1: Verify Identity

bash

```
aws sts get-caller-identity
```

### Step 2: Inspect Role

bash

```
aws iam get-role \
  --role-name DeploymentRole
```

### Step 3: Inspect Policies

bash

```
aws iam list-attached-role-policies \
  --role-name DeploymentRole
```

### Step 4: Simulate

bash

```
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/DeploymentRole \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::iam-training-bucket/test.txt
```

### Step 5: Investigate

Use:

- CloudTrail.
- IAM Access Analyzer.
- Policy Simulator.
- Service-specific logs.

### Challenge

Create three different failure cases:

1. Missing identity permission.
2. Applicable explicit Deny.
3. Missing KMS authorization.

Explain how you distinguish them.

---

# 29. ENTERPRISE CAPSTONE PROJECT

## Company: CloudNova

You are the DevOps/Platform Engineer responsible for designing its IAM architecture.

### Organization

|Team|Employees|
|---|---|
|Developers|40|
|DevOps|10|
|QA|8|
|Security|5|
|DBA|4|
|SRE|5|
|Finance|3|

### AWS Accounts

text

```
AWS Organization
    |
    +---- Management
    |
    +---- Security
    |
    +---- Shared Services
    |
    +---- Development
    |
    +---- Testing
    |
    +---- Staging
    |
    +---- Production
```

## Your Assignment

Design the complete IAM architecture.

You must:

1. Design workforce identity.
2. Create group structures.
3. Design permission sets.
4. Create reusable policies.
5. Define developer access.
6. Define QA deployment access.
7. Define DevOps infrastructure access.
8. Define SRE incident response access.
9. Separate production and development.
10. Configure workload roles.
11. Configure CI/CD authentication.
12. Configure cross-account deployment.
13. Design shared ECR access.
14. Design centralized logging access.
15. Implement permissions boundaries where appropriate.
16. Implement SCP guardrails.
17. Evaluate RCP use cases.
18. Design temporary production access.
19. Create troubleshooting workflows.
20. Document the architecture.

## Expected Deliverables

|Deliverable|Description|
|---|---|
|Architecture diagram|Identity and account architecture|
|Access matrix|Team-to-capability mapping|
|Policy JSON|Permission policies|
|Trust policies|Role assumption design|
|Permission sets|Workforce access|
|Cross-account design|Role and resource sharing|
|CI/CD design|OIDC authentication|
|Shared services|Central infrastructure permissions|
|SCP design|Organization guardrails|
|Boundary design|Delegated IAM controls|
|Testing evidence|Simulator and sandbox results|
|Security review|Least-privilege validation|

## Success Criteria

You must be able to explain:

- Who can access AWS?
- How does authentication happen?
- Which groups receive which permissions?
- Can developers deploy their own features?
- Can QA deploy and inspect logs?
- Can DevOps deploy without unrestricted production access?
- How does production troubleshooting work?
- How does cross-account access work?
- How are shared resources accessed?
- How are excessive permissions prevented?
- How do you troubleshoot AccessDenied?

---

# 30. SEVEN-DAY REVISION GUIDE

## Day 1: IAM Fundamentals

Study:

- Users.
- Groups.
- Roles.
- Policies.
- ARNs.
- JSON.

Practice:

Create three groups and four sandbox users.

Goal:

Explain how permissions combine across groups.

## Day 2: Flexible Access Design

Study:

- Capability-based access.
- RBAC.
- ABAC.
- Project access.
- Environment access.
- Temporary access.

Practice:

Design permissions for a developer, tester and SRE.

Goal:

Explain why job titles alone are insufficient.

## Day 3: Policy Evaluation

Study:

- Allow.
- Explicit Deny.
- Implicit Deny.
- Resource policies.
- Boundaries.
- SCP.
- RCP.
- Session policies.

Practice:

Predict policy outcomes before running the simulator.

Goal:

Explain why AdministratorAccess may not result in unrestricted access.

## Day 4: Roles and Cross-Account Access

Study:

- Trust policies.
- STS.
- AssumeRole.
- PassRole.
- Cross-account roles.
- AWS RAM.

Practice:

Assume a test role in another account.

Goal:

Explain the difference between trust and permission.

## Day 5: DevOps Workloads

Study:

- EC2.
- Lambda.
- ECS.
- EKS.
- GitHub OIDC.
- Jenkins.
- Terraform.

Practice:

Configure a workload role and pipeline identity.

Goal:

Explain how workloads obtain temporary credentials.

## Day 6: Enterprise Architecture

Study:

- IAM Identity Center.
- Permission sets.
- Organizations.
- Shared services.
- Multi-account architecture.
- SCP.
- RCP.
- Centralized logging.

Practice:

Design access for five teams across six AWS accounts.

Goal:

Draw and explain a multi-account architecture.

## Day 7: Troubleshooting and Mock Interview

Study:

- AccessDenied.
- CloudTrail.
- IAM Policy Simulator.
- Access Analyzer.
- KMS.
- VPC endpoint policies.

Practice:

Diagnose three authorization failures.

Goal:

Troubleshoot without blindly granting AdministratorAccess.

---

# 31. ONE-PAGE AWS IAM CHEAT SHEET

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
|Identity Center|Workforce access|

## POLICY STRUCTURE

json

```
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::bucket/*"
  }]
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

Session Policy = Session Permission Limit
```

Remember the special resource-policy cases involving direct role-session grants.

## IMPORTANT IAM ACTIONS

text

```
sts:AssumeRole
sts:AssumeRoleWithWebIdentity
iam:PassRole
iam:CreateRole
iam:AttachRolePolicy
iam:PutRolePolicy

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
|ECS application|Task role|
|ECS agent operations|Task execution role|
|EKS|Pod Identity or IRSA|
|GitHub Actions|OIDC and IAM role|
|Jenkins|Workload or federated role|

## ASSUMEROLE VS PASSROLE

text

```
AssumeRole = Obtain temporary credentials

PassRole = Authorize passing role to AWS service
```

## MULTI-ACCOUNT ARCHITECTURE

mermaid

```
flowchart TD
    A[Corporate IdP]
    A --> B[IAM Identity Center]
    B --> C[Groups]
    C --> D[Permission Sets]
    D --> E[AWS Organizations]
    E --> F[Development]
    E --> G[Testing]
    E --> H[Staging]
    E --> I[Production]
    E --> J[Shared Services]
    E --> K[Security]
```

## CROSS-ACCOUNT ACCESS

text

```
Source Identity
      |
      v
AssumeRole Permission
      |
      v
Target Role Trust
      |
      v
Temporary Credentials
      |
      v
Target Role Permissions
      |
      v
Target Resources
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
[ ] KMS permissions?
[ ] VPC endpoint policy?
[ ] Service-specific restriction?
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
10. AccessDenied troubleshooting.
11. Flexible developer access.
12. QA deployment permissions.
13. Shared services.
14. Multi-account architecture.
15. Production diagnostics.

## GOLDEN INTERVIEW ANSWER

"I would centralize workforce authentication using a corporate identity provider and IAM Identity Center. I would organize access around reusable permission sets and capabilities rather than relying exclusively on job titles. Developers, QA, DevOps and SRE engineers can have overlapping but appropriately scoped permissions.

For workloads, I would use dedicated IAM roles and temporary credentials. CI/CD pipelines would authenticate using OIDC rather than static access keys. For multi-account environments, I would use cross-account roles, resource policies and AWS RAM according to the resource-sharing requirement.

I would enforce least privilege through customer-managed policies, permissions boundaries where appropriate, SCPs and resource-level controls. Production access would be separated into routine, deployment, diagnostic and emergency access paths.

Finally, I would validate policies using IAM Access Analyzer, monitor activity through CloudTrail, review unused permissions and periodically reassess access as teams and responsibilities change."

---

# 32. OFFICIAL AWS DOCUMENTATION AND LEARNING RESOURCES

Use these official resources as your long-term reference library.

## IAM Fundamentals

|Resource|Official Documentation|
|---|---|
|IAM Introduction|[https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)|
|IAM Policy Types|[https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)|
|Policy JSON Grammar|[https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_grammar.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_grammar.html)|
|Identity vs Resource Policies|[https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_identity-vs-resource.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_identity-vs-resource.html)|
|Policy Evaluation Logic|[https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)|
|Detailed Evaluation|[https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html)|

## Security and Permissions

|Resource|Official Documentation|
|---|---|
|IAM Security Best Practices|[https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)|
|Permissions Boundaries|[https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)|
|IAM Access Analyzer|[https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)|
|Policy Validation|[https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html)|
|Policy Testing|[https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)|
|IAM Security Audit Guide|[https://docs.aws.amazon.com/IAM/latest/UserGuide/security-audit-guide.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/security-audit-guide.html)|

## Identity Center and Organizations

|Resource|Official Documentation|
|---|---|
|IAM Identity Center|[https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)|
|Permission Sets|[https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsets.html](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsets.html)|
|Assign Users and Groups|[https://docs.aws.amazon.com/singlesignon/latest/userguide/assignusers.html](https://docs.aws.amazon.com/singlesignon/latest/userguide/assignusers.html)|
|AWS Organizations|[https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)|
|SCP|[https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)|
|RCP|[https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)|

## Multi-Account and Shared Services

|Resource|Official Documentation|
|---|---|
|Organizing AWS Accounts|https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/welcome.html|
|Recommended OUs and Accounts|https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/recommended-ous-and-accounts.html|
|Foundational OUs|[https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/foundational-ous.html](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/foundational-ous.html)|
|Application OUs|[https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/application-ous.html](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/application-ous.html)|
|Cross-Account Access|[https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html)|
|AWS RAM|[https://docs.aws.amazon.com/ram/latest/userguide/what-is.html](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html)|

## DevOps and Workload Identity

|Resource|Official Documentation|
|---|---|
|OIDC Federation|[https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_oidc.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_oidc.html)|
|GitHub Actions OIDC|[https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)|
|ECS IAM Roles|[https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-iam-role-overview.html](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-iam-role-overview.html)|
|ECS IAM Security|[https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html)|
|Lambda Execution Roles|[https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)|
|EKS Workload Identity|[https://docs.aws.amazon.com/eks/latest/userguide/service-accounts.html](https://docs.aws.amazon.com/eks/latest/userguide/service-accounts.html)|
|EKS IRSA|[https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)|
|AWS Well-Architected|[https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)|

## IAM Action and Resource Reference

Use the Service Authorization Reference to verify:

- Whether an action supports resource-level permissions.
- Which ARN format is valid.
- Which condition keys are supported.
- Whether an action requires additional permissions.

[https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)

---

# FINAL LEARNING OBJECTIVE

By completing this handbook and the labs, you should be able to:

|Skill|Expected Capability|
|---|---|
|IAM Fundamentals|Explain users, groups, roles and policies|
|Policy Writing|Create and troubleshoot JSON policies|
|Flexible Access|Design overlapping team permissions|
|Startup Architecture|Build lightweight IAM models|
|Enterprise Architecture|Design centralized identity and delegated access|
|Policy Evaluation|Explain Allow, Deny, boundaries and organization restrictions|
|Role Management|Create trust and permission policies|
|STS|Use temporary credentials|
|PassRole|Secure workload role delegation|
|Multi-Account|Design account boundaries|
|Cross-Account|Configure secure role assumption|
|Shared Services|Design resource-sharing permissions|
|Identity Center|Configure centralized workforce access|
|CI/CD|Configure OIDC authentication|
|Workloads|Secure EC2, Lambda, ECS and EKS|
|Infrastructure as Code|Manage IAM using Terraform|
|Troubleshooting|Diagnose AccessDenied|
|Security|Implement least privilege|
|Interview|Explain and defend a production IAM architecture|

---

# THE MOST IMPORTANT MINDSET

AWS IAM is not about assigning one policy to one department.

It is about designing a flexible authorization system where:

- People can perform multiple responsibilities.
- Teams can share approved capabilities.
- Developers can test and deploy without unrestricted administration.
- QA engineers can perform real testing and deployment activities.
- DevOps engineers can manage infrastructure without automatically accessing every application secret.
- SREs can troubleshoot production through controlled access.
- Workloads receive their own identities.
- Pipelines use temporary credentials.
- AWS accounts remain isolated while sharing approved resources.
- Central governance does not prevent teams from operating efficiently.
- Elevated access is temporary, auditable and justified.

**Centralize identity. Standardize guardrails. Reuse capabilities. Delegate workload ownership. Isolate production. Share resources deliberately. Audit everything.**

That is the mindset required to engineer AWS IAM as a DevOps or Platform Engineer.

---

<p align="center">

**☁️ AWS IAM | DEVOPS | PLATFORM ENGINEERING**

_Learn it. Build it. Test it. Break it safely. Troubleshoot it. Master it._

</p>
