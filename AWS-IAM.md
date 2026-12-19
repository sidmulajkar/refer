
# ☁️ AWS IAM MASTER HANDBOOK

### From Zero to Professional | DevOps & Platform Engineering Interview Preparation

<p align="center"> <img src="https://img.shields.io/badge/AWS-IAM-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"> <img src="https://img.shields.io/badge/DevOps-Platform%20Engineering-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/Level-Beginner%20to%20Advanced-success?style=for-the-badge"> <img src="https://img.shields.io/badge/Focus-Enterprise%20IAM-blueviolet?style=for-the-badge"> </p>

<p align="center"> <b>A practical, hands-on AWS IAM learning guide covering enterprise access management, IAM policies, CI/CD security, production troubleshooting and interview preparation.</b> </p>

---

## 📌 About This Handbook

This handbook is designed to take you from understanding basic AWS IAM concepts to designing enterprise-grade IAM architectures.

It focuses on how IAM is actually used in DevOps and Platform Engineering environments, where hundreds of employees, multiple teams, AWS accounts, applications and deployment pipelines need different levels of access.

### 🎯 What You Will Learn

- IAM users, groups, roles and policies.
- Writing and understanding IAM JSON policies.
- Managing multiple users across multiple groups.
- Designing permissions for different departments.
- IAM policy evaluation and explicit Deny.
- Trust policies, AssumeRole and PassRole.
- Permissions boundaries, SCP and RCP.
- IAM Identity Center and enterprise SSO.
- RBAC and ABAC.
- Cross-account access.
- GitHub Actions OIDC and Jenkins authentication.
- IAM for EC2, Lambda, ECS and EKS.
- Terraform-based IAM management.
- Production IAM troubleshooting.
- Enterprise architecture design.
- Interview questions and real-world scenarios.

### 📊 Learning Roadmap

|Level|Topics|Outcome|
|---|---|---|
|🟢 Beginner|IAM fundamentals, users, groups, policies|Understand IAM|
|🟡 Intermediate|Policy evaluation, conditions, roles|Write IAM policies|
|🟠 Advanced|Boundaries, SCP, RCP, cross-account|Design secure access|
|🔴 Professional|CI/CD, enterprise IAM, troubleshooting|Handle production IAM|
|🏆 Interview Ready|Scenarios, labs, capstone, questions|Explain enterprise architecture|

---

# 📚 TABLE OF CONTENTS

|#|Topic|
|---|---|
|01|Understanding AWS IAM|
|02|IAM Fundamentals|
|03|Understanding IAM Policy JSON|
|04|ARNs and AWS Actions|
|05|Multiple Users and Groups|
|06|Identity-Based vs Resource-Based Policies|
|07|Managed Policies vs Inline Policies|
|08|IAM Policy Evaluation|
|09|Conditions and Policy Variables|
|10|IAM Roles and Trust Policies|
|11|STS and AssumeRole|
|12|iam:PassRole|
|13|Permissions Boundaries|
|14|SCP and RCP|
|15|IAM Identity Center|
|16|RBAC and ABAC|
|17|Cross-Account Access|
|18|CI/CD IAM|
|19|EC2, Lambda, ECS and EKS|
|20|Terraform and CloudFormation|
|21|IAM Security Best Practices|
|22|AccessDenied Troubleshooting|
|23|Top 10 Interview Questions|
|24|Five Enterprise Production Scenarios|
|25|Five Hands-On Labs|
|26|Enterprise Capstone Project|
|27|Seven-Day Revision Guide|
|28|One-Page Cheat Sheet|
|29|Official AWS Documentation|

---

# 1. UNDERSTANDING AWS IAM

!AWS IAM

## 1.1 What is IAM?

IAM stands for **Identity and Access Management**.

It is an AWS service that controls who can access AWS resources and what actions they can perform.

Imagine an organization with:

- 30 developers.
- 10 DevOps engineers.
- 5 security engineers.
- 4 database administrators.
- 5 QA engineers.

All these employees work with different AWS services.

|Employee|Requirement|
|---|---|
|Developer|Access development S3 buckets|
|DevOps|Deploy applications|
|DBA|Manage RDS databases|
|Security|Audit AWS resources|
|QA|Access testing infrastructure|
|Finance|View billing information|

Should everyone receive administrator access?

**Absolutely not.**

IAM allows us to define different permissions for different identities.

## 1.2 The Four Important IAM Questions

Every IAM design should answer:

1. WHO is accessing AWS?
2. WHAT AWS resource are they accessing?
3. WHICH actions can they perform?
4. UNDER WHAT CONDITIONS is access permitted?

Example:

A developer can upload files to a development S3 bucket but cannot delete production database resources.

That is IAM authorization in practice.

## 1.3 Authentication vs Authorization

|Authentication|Authorization|
|---|---|
|Who are you?|What can you access?|
|Verifies identity|Determines permissions|
|Login, SSO, MFA|IAM policies and resource permissions|

Example:

An employee signs into AWS using corporate SSO.

Authentication confirms their identity.

IAM authorization determines whether they can access EC2, S3, RDS or other services.

> [!TIP] **Interview question:** What is the difference between authentication and authorization?
> 
> Authentication verifies identity. Authorization determines what that verified identity can access and what operations it can perform.

---

# 2. IAM FUNDAMENTALS

## 2.1 Main IAM Components

|Component|Purpose|
|---|---|
|IAM User|IAM identity|
|IAM Group|Collection of IAM users|
|IAM Role|Assumable identity with temporary credentials|
|IAM Policy|Defines permissions|
|Trust Policy|Defines who can assume a role|
|STS|Issues temporary credentials|
|Permissions Boundary|Limits maximum identity-based permissions|
|SCP|Organization-level principal permissions guardrail|
|RCP|Organization-level resource permissions guardrail|
|IAM Identity Center|Centralized workforce access management|

## 2.2 IAM User

An IAM user is an identity in an AWS account.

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
- Directly attached policies.
- Group memberships.

> [!IMPORTANT] Modern AWS workforce access should generally use federation and IAM Identity Center rather than creating permanent IAM users for every employee.

IAM users remain relevant in legacy environments and certain specific use cases.

## 2.3 IAM Group

An IAM group is a collection of IAM users.

text

```
DEVELOPERS
    |
    +---- John
    +---- David
    +---- Sarah
```

Attach a `DeveloperPolicy` to the group.

All members receive the permissions granted through that group.

### Can one user belong to multiple IAM groups?

**Yes.**

text

```
             JOHN
               |
       +-------+-------+
       |       |       |
  Developers  Project  CloudReadOnly
              Alpha
```

John receives applicable permissions through all three groups.

The permissions granted through identity-based policies are generally additive, subject to applicable restrictions and explicit Deny statements.

### Can IAM groups contain other groups?

**No.**

IAM groups cannot be nested.

Also, IAM Identity Center groups do not support nested groups.

Do not confuse these with directory services that may support nested groups.

## 2.4 IAM Role

A role is an identity that trusted principals can assume.

It provides temporary credentials.

mermaid

```
flowchart TD
    A[Developer] --> B[AssumeRole]
    B --> C[DeploymentRole]
    C --> D[Deploy Application]
```

Roles are especially important for:

- EC2.
- Lambda.
- ECS.
- EKS.
- Jenkins.
- GitHub Actions.
- Cross-account deployments.

## 2.5 Important Distinction

|User|Group|Role|
|---|---|---|
|Individual IAM identity|Collection of IAM users|Assumable identity|
|Can have credentials|Cannot sign in independently|Provides temporary credentials|
|Can receive policies|Receives policies for members|Has permissions and trust policy|

---

# 3. UNDERSTANDING IAM POLICY JSON

!Policy JSON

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

## 3.2 Understand Each Element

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

> [!NOTE] `Principal` is generally used in resource-based policies, not ordinary identity-based permission policies.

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

**Meaning:** Allow reading objects inside `company-data`.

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

**Meaning:** Deny deletion of objects in the specified bucket.

## 3.5 Multiple Statements

You can define multiple statements in a single policy.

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

This is useful when permissions have different requirements.

---

# 4. UNDERSTANDING ARNs AND AWS ACTIONS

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

## 4.2 Common IAM Actions

|Service|Action|Meaning|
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

## 4.3 Important S3 Distinction

Bucket-level actions and object-level actions use different ARNs.

**Bucket:**

text

```
arn:aws:s3:::company-data
```

**Objects:**

text

```
arn:aws:s3:::company-data/*
```

For example:

- `s3:ListBucket` generally uses the bucket ARN.
- `s3:GetObject` uses the object ARN.

> [!WARNING] A common beginner mistake is using the bucket ARN for every S3 action.

---

# 5. DESIGNING IAM FOR MULTIPLE TEAMS

!Enterprise IAM

## 5.1 Example Company

Imagine CloudNova, a company with 60 employees.

|Department|Employees|
|---|---|
|Developers|25|
|DevOps|10|
|Security|5|
|QA|8|
|DBA|4|
|Finance|3|
|Management|5|

AWS accounts:

mermaid

```
flowchart TD
    A[CloudNova Organization]
    A --> B[Management Account]
    A --> C[Security Account]
    A --> D[Development Account]
    A --> E[Testing Account]
    A --> F[Staging Account]
    A --> G[Production Account]
```

## 5.2 Access Matrix

|Team|Development|Testing|Staging|Production|
|---|---|---|---|---|
|Developers|Read/Write|Limited|Read-only|No routine access|
|DevOps|Deploy|Deploy|Deploy|Controlled deployment|
|Security|Audit|Audit|Audit|Audit|
|QA|Test access|Test access|Test access|No routine access|
|DBA|DB administration|DB administration|Restricted DB administration|Controlled DB administration|
|Finance|Billing|Billing|Billing|Billing|
|Management|Read-only|Read-only|Read-only|Read-only|

## 5.3 Traditional IAM Group Architecture

mermaid

```
flowchart TD
    A[AWS ACCOUNT]
    A --> B[Developers]
    A --> C[DevOps]
    A --> D[Security]
    A --> E[QA]
    A --> F[Finance]
    B --> B1[DeveloperPolicy]
    C --> C1[DevOpsPolicy]
    D --> D1[SecurityAuditPolicy]
    E --> E1[QAPolicy]
    F --> F1[BillingReadPolicy]
```

## 5.4 Example Developer Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DeveloperS3Access",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::company-dev-data",
        "arn:aws:s3:::company-dev-data/*"
      ]
    }
  ]
}
```

## 5.5 Example Security Read-Only Policy

json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "s3:ListAllMyBuckets",
        "cloudtrail:DescribeTrails",
        "cloudtrail:GetTrailStatus"
      ],
      "Resource": "*"
    }
  ]
}
```

This is illustrative, not a complete security-audit policy.

## 5.6 How to Manage Hundreds of Employees

Do not manually create hundreds of individual permission policies.

Use:

- Corporate identity provider.
- IAM Identity Center.
- Groups.
- Permission sets.
- Reusable policies.
- AWS Organizations.
- Workload roles.

This is the more scalable workforce model.

---

# 6. IDENTITY-BASED VS RESOURCE-BASED POLICIES

## 6.1 Identity-Based Policy

Attached to:

- IAM user.
- IAM group.
- IAM role.

Example:

A DevOps role can upload artifacts to an S3 bucket.

## 6.2 Resource-Based Policy

Attached to a resource.

Examples:

- S3 bucket policy.
- SQS queue policy.
- SNS topic policy.
- KMS key policy.
- Lambda resource policy.

Example:

An S3 bucket allows a specific external AWS account to read objects.

## 6.3 Comparison

|Identity-Based|Resource-Based|
|---|---|
|Attached to identity|Attached to resource|
|Defines what identity can access|Defines who can access resource|
|Principal generally implicit|Principal explicitly specified|
|Examples: user/role policies|Examples: bucket/key policies|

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

Account A needs access.

The design may involve:

1. An identity policy authorizing the Account A role to access the bucket.
2. A bucket policy in Account B trusting that role.
3. Any applicable organization and service-specific controls.

Cross-account access must be authorized appropriately on both sides of the account boundary.

---

# 7. MANAGED POLICIES VS INLINE POLICIES

|Policy Type|Explanation|
|---|---|
|AWS managed|Maintained by AWS|
|Customer managed|Created and maintained by your company|
|Inline|Embedded directly in an identity|

## AWS Managed Policies

Example:

`ReadOnlyAccess`

Useful for predefined access, but review their scope before attaching them.

## Customer Managed Policies

Example:

text

```
CompanyDeveloperPolicy
CompanySecurityAuditPolicy
CompanyDeploymentPolicy
```

Advantages:

- Reusable.
- Versioned.
- Centrally maintained.
- Easier to review.

## Inline Policies

Useful for permissions tightly coupled to one identity.

However, reusable customer-managed policies are generally easier to govern at enterprise scale.

---

# 8. IAM POLICY EVALUATION LOGIC

!Policy Evaluation

This is one of the highest-priority interview topics.

## 8.1 Basic Rules

1. Requests are generally implicitly denied by default.
2. An applicable Allow is required.
3. An applicable explicit Deny overrides an Allow.
4. Permissions boundaries can restrict identity-based permissions.
5. SCPs and RCPs establish organization-level permission limits.
6. Resource-based policies introduce additional authorization paths.
7. Session policies can restrict temporary credentials.

## 8.2 Example

**Policy A:**

json

```
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

**Policy B:**

json

```
{
  "Effect": "Deny",
  "Action": "s3:DeleteObject",
  "Resource": "*"
}
```

**Question:** Can the principal delete S3 objects?

**Answer:** No, where the explicit Deny applies.

## 8.3 Union and Intersection

Useful shorthand:

|Policy Combination|General Behavior|
|---|---|
|Identity policy + same-account resource policy|Union of applicable grants|
|Identity policy + permissions boundary|Intersection|
|Identity policy + session policy|Intersection for session permissions|
|Identity policy + SCP|Organization-level restriction|
|Resource + applicable RCP|Resource-side organization restriction|

An explicit Deny overrides an Allow.

## 8.4 Important Advanced Exception

Do not memorize the oversimplified statement that every resource-based permission is always restricted by the permissions boundary.

AWS evaluates resource-based policies differently depending on the specified principal.

For example:

- A resource policy granting to a role ARN is subject to different evaluation behavior than a policy granting directly to a role-session ARN.
- A same-account resource policy granting directly to a role session can grant permissions that are not limited by an implicit Deny in the identity policy, boundary or session policy.
- Explicit Deny still matters.

> [!IMPORTANT] This is an advanced interview topic. Understand the principal type in the resource policy before explaining the authorization result.

## 8.5 AccessDenied Investigation

Suppose a user has AdministratorAccess but cannot terminate an EC2 instance.

Investigate:

1. Actual AWS principal.
2. Explicit Deny.
3. SCP.
4. Permissions boundary.
5. Session policy.
6. Resource-specific authorization.
7. Service-specific restrictions.

Do not immediately attach another administrator policy.

---

# 9. CONDITIONS AND POLICY VARIABLES

## 9.1 What Is a Condition?

A condition restricts when a policy statement applies.

Example:

Allow access only from a specific source IP.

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

Use example documentation addresses for testing rather than assuming this IP belongs to your organization.

## 9.2 Common Condition Keys

|Condition Key|Purpose|
|---|---|
|`aws:PrincipalArn`|Identify principal ARN|
|`aws:PrincipalTag`|Principal attributes|
|`aws:ResourceTag`|Resource attributes|
|`aws:RequestedRegion`|Requested AWS Region|
|`aws:SourceIp`|Source IP|
|`aws:SourceVpce`|VPC endpoint|
|`aws:PrincipalOrgID`|Organization ID|
|`aws:MultiFactorAuthPresent`|MFA context|
|`iam:PassedToService`|Service receiving a passed role|

Always check whether the relevant condition key is supported for the specific action.

## 9.3 Policy Variables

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

The policy uses the principal's Project tag to determine the resource path.

This is useful for ABAC.

> [!WARNING] Authorization-related tags must be protected against unauthorized modification.

---

# 10. IAM ROLES AND TRUST POLICIES

## 10.1 Trust Policy vs Permission Policy

|Trust Policy|Permission Policy|
|---|---|
|WHO can assume the role?|WHAT can the role do?|
|Defines trusted principal|Defines allowed actions|
|Attached to role as trust relationship|Attached as role permissions|

## 10.2 EC2 Trust Policy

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

## 10.3 Lambda Trust Policy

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

## 10.4 ECS Task Trust Policy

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

## 10.5 Why Trust Policies Matter

A role may have very powerful permissions.

If an unauthorized principal can assume it, the role becomes a security risk.

Always review:

- Principal.
- Action.
- Condition.
- External account access.
- OIDC subject.
- Audience.
- MFA requirements where appropriate.

---

# 11. STS AND ASSUMEROLE

STS stands for **Security Token Service**.

It provides temporary security credentials.

## 11.1 Architecture

mermaid

```
flowchart TD
    A[Principal] --> B[Trust Policy]
    B --> C[AssumeRole]
    C --> D[AWS STS]
    D --> E[Temporary Credentials]
    E --> F[Role Permissions]
```

## 11.2 AWS CLI Example

bash

```
aws sts assume-role \
  --role-arn arn:aws:iam::111122223333:role/DeploymentRole \
  --role-session-name DevOpsSession
```

## 11.3 Check Caller Identity

bash

```
aws sts get-caller-identity
```

This is one of the first commands to run when troubleshooting a deployment pipeline.

## 11.4 Why Temporary Credentials?

- Shorter credential lifetime.
- Reduced exposure from static secrets.
- Easier role-based access management.
- Better federation.
- Better auditability.

---

# 12. IAM:PASSROLE

!PassRole

This is particularly important for DevOps interviews.

Suppose a deployment pipeline creates a Lambda function.

The Lambda function needs an execution role.

The deployment principal needs authorization to pass the approved role to Lambda.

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

Remember:

|Action|Meaning|
|---|---|
|`sts:AssumeRole`|Obtain temporary credentials|
|`iam:PassRole`|Pass role to AWS service|
|`iam:CreateRole`|Create a role|

`iam:PassRole` is not an API that directly assumes a role.

A deployment may require additional permissions to create or update the relevant service resource.

---

# 13. PERMISSIONS BOUNDARIES

A permissions boundary defines the maximum permissions that applicable identity-based policies can grant to an IAM user or role.

## Example Architecture

mermaid

```
flowchart TD
    A[Developer] --> B[Create Development Role]
    B --> C[Attach Identity Policy]
    C --> D[Permissions Boundary]
    D --> E[Maximum Identity Permissions]
```

## Example Boundary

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

This is illustrative only.

A production boundary must cover the intended services and authorization paths, and must be protected from unauthorized modification.

## Why Companies Use Boundaries

- Delegated IAM administration.
- Developer-created workload roles.
- Preventing excessive permissions.
- Enforcing approved role templates.
- Limiting privilege escalation opportunities.

> [!IMPORTANT] A boundary does not grant permissions by itself.

---

# 14. AWS ORGANIZATIONS – SCP AND RCP

## 14.1 SCP

Service Control Policy.

Establishes maximum permissions available to principals in governed AWS Organization accounts.

mermaid

```
flowchart TD
    A[AWS Organization]
    A --> B[Development OU]
    A --> C[Production OU]
    A --> D[Security OU]
    B --> E[Dev Account]
    C --> F[Prod Account]
    D --> G[Audit Account]
```

Possible use cases:

- Restricting Regions.
- Preventing disabling security controls.
- Restricting unauthorized services.
- Preventing certain account-level operations.
- Establishing organization-wide guardrails.

SCPs do not grant permissions.

They also do not restrict the management account in the same way as member accounts.

## 14.2 RCP

Resource Control Policy.

Establishes organization-level maximum permissions for supported resources.

|SCP|RCP|
|---|---|
|Principal-focused|Resource-focused|
|Restricts what principals can do|Restricts access to protected resources|
|Applied through Organizations|Applied through Organizations|

RCPs affect resources in member accounts subject to their scope and supported-service behavior.

They do not apply to every AWS resource or every authorization path. Consult current AWS service coverage.

## 14.3 Interview Scenario

A user has an IAM policy allowing an action but still gets AccessDenied.

Could SCP be responsible?

**Yes.**

Could RCP be responsible?

**Yes, depending on the resource and applicable policy support.**

Could a permissions boundary be responsible?

**Yes.**

Investigate the actual request context.

---

# 15. IAM IDENTITY CENTER AND ENTERPRISE SSO

!Enterprise SSO

This is the preferred area to understand when discussing modern enterprise workforce access.

## 15.1 Why Companies Use It

Imagine 500 employees and 30 AWS accounts.

Manually creating users in every account is difficult to maintain.

IAM Identity Center centralizes workforce access management.

## 15.2 Architecture

mermaid

```
flowchart TD
    A[Corporate Identity Provider]
    A --> B[IAM Identity Center]
    B --> C[User Groups]
    C --> D[Permission Sets]
    D --> E[Development Account]
    D --> F[Staging Account]
    D --> G[Production Account]
    E --> H[Developer Role]
    F --> I[DevOps Role]
    G --> J[ReadOnly Role]
```

## 15.3 Example Groups

text

```
Developers
DevOps
Security
QA
DBA
Finance
Management
```

## 15.4 Example Permission Sets

text

```
Developer
DevOpsDeployment
SecurityAudit
DatabaseAdministrator
ReadOnly
BillingReadOnly
ProductionSupport
```

## 15.5 How Permission Sets Work

A permission set is a template defining AWS account access.

When assigned to a user or group in an account, IAM Identity Center provisions corresponding IAM roles in that account.

AWS manages those roles.

## 15.6 Example Assignments

|Group|Permission Set|Account|
|---|---|---|
|Developers|Developer|Development|
|Developers|ReadOnly|Testing|
|DevOps|Deployment|Development|
|DevOps|Deployment|Staging|
|DevOps|ProductionDeployment|Production|
|Security|SecurityAudit|All appropriate accounts|
|Finance|BillingReadOnly|Management|

## 15.7 Important Distinction

IAM Identity Center groups and IAM groups are different.

**IAM groups:**

- Contain IAM users.
- Are account-level IAM constructs.

**Identity Center groups:**

- Represent workforce users.
- Can be connected to an external identity source.
- Are used for centralized account and application assignments.
- Do not support nested groups.

---

# 16. RBAC AND ABAC

## 16.1 RBAC

Role-Based Access Control.

Permissions are based on job responsibilities.

text

```
Developer -> Developer permissions
DevOps     -> Deployment permissions
DBA        -> Database permissions
Security   -> Audit permissions
```

## 16.2 ABAC

Attribute-Based Access Control.

Permissions depend on attributes such as:

- Department.
- Project.
- Environment.
- CostCenter.
- Application.

Example:

text

```
John:
Department=Engineering
Project=Alpha
Environment=Dev

David:
Department=Engineering
Project=Beta
Environment=Dev
```

Policy:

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

## 16.3 RBAC vs ABAC

|RBAC|ABAC|
|---|---|
|Based on roles|Based on attributes|
|Simple to understand|Flexible|
|Good for job-based access|Good for dynamic project access|
|May create many roles|Can reduce policy duplication|

Enterprise environments often combine both.

---

# 17. CROSS-ACCOUNT ACCESS

Example:

mermaid

```
flowchart LR
    subgraph A[ACCOUNT A - Development]
        B[Developer]
        C[CentralPipelineRole]
    end
    subgraph D[ACCOUNT B - Production]
        E[DeploymentRole]
        F[Production Resources]
    end
    B --> C
    C -->|AssumeRole| E
    E --> F
```

Implementation:

1. Create a target role in Account B.
2. Configure its trust policy.
3. Allow the appropriate Account A principal to assume it.
4. Grant `sts:AssumeRole` authorization in Account A.
5. Attach deployment permissions to the target role.
6. Validate SCPs and other applicable restrictions.
7. Test the role assumption.

## Example Target Role Trust Policy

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

The source role also needs permission to call `sts:AssumeRole` on the target role.

Trust and permissions are separate.

---

# 18. IAM FOR CI/CD PIPELINES

!CI/CD

## 18.1 Why Pipelines Need IAM

A pipeline may need to:

- Pull source code.
- Build Docker images.
- Push to ECR.
- Deploy ECS services.
- Deploy Lambda functions.
- Create CloudFormation stacks.
- Access approved deployment secrets.

The pipeline needs its own identity.

Avoid using an employee's permanent AWS access keys.

## 18.2 Recommended Architecture

mermaid

```
flowchart TD
    A[GitHub Repository]
    A --> B[GitHub Actions]
    B --> C[OIDC Token]
    C --> D[AWS STS]
    D --> E[Deployment Role]
    E --> F[ECR - Push Image]
    E --> G[ECS - Update Service]
```

## 18.3 GitHub OIDC Trust Policy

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

The OIDC provider must already exist.

Restrict the subject to the intended repository and branch or environment.

## 18.4 GitHub Actions Workflow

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

      - name: Verify AWS identity
        run: aws sts get-caller-identity
```

Production recommendation:

Pin third-party actions to reviewed commit SHAs and use protected deployment environments.

## 18.5 Why OIDC?

|Static Access Keys|OIDC|
|---|---|
|Long-lived|Temporary|
|Require rotation|Issued dynamically|
|Risk of exposure|No static AWS secret needed|
|Harder to govern|Federated trust|
|Legacy approach|Preferred modern approach|

## 18.6 Jenkins

Jenkins can use:

- An EC2 instance profile if running on EC2.
- A dedicated workload role.
- OIDC federation where supported.
- Cross-account AssumeRole.

Do not distribute permanent AWS keys to every Jenkins agent.

---

# 19. IAM FOR EC2, LAMBDA, ECS AND EKS

## 19.1 EC2

Use an instance profile associated with an IAM role.

mermaid

```
flowchart TD
    A[EC2 Instance]
    A --> B[Instance Profile]
    B --> C[IAM Role]
    C --> D[S3 Permissions]
    D --> E[S3]
```

Verify:

bash

```
aws sts get-caller-identity
```

Avoid storing permanent AWS access keys on instances.

## 19.2 Lambda

Lambda uses an execution role.

Typical permissions:

- CloudWatch Logs.
- S3.
- DynamoDB.
- SQS.
- Secrets Manager.

The Lambda service must be trusted by the execution role.

## 19.3 ECS

Understand three role types.

|Role|Responsibility|
|---|---|
|Task execution role|ECS agent operations, including image pulls and log delivery|
|Task role|Permissions used by application code|
|Container instance role|Permissions for EC2 container instances|

Example:

A container starts successfully but cannot access S3.

Usually investigate the application task role first.

Do not automatically modify the task execution role.

## 19.4 EKS

Understand:

- IAM Roles for Service Accounts (IRSA).
- EKS Pod Identity.
- Kubernetes service accounts.
- OIDC trust.
- Workload permissions.

AWS currently recommends considering EKS Pod Identity whenever appropriate.

Do not give every Kubernetes workload the full node role.

Give each workload only the permissions it needs.

---

# 20. TERRAFORM AND CLOUDFORMATION IAM

## 20.1 Terraform Policy Example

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

Attach the policy to an approved role.

## 20.2 Production Practices

- Store IAM code in Git.
- Review policy changes through pull requests.
- Run policy validation.
- Use Terraform plans.
- Separate environments.
- Protect state files.
- Avoid hardcoded credentials.
- Restrict the Terraform execution role.

## 20.3 CloudFormation

Understand:

- Execution roles.
- Service roles.
- `iam:PassRole`.
- Stack permissions.
- Role creation permissions.
- Organization restrictions.

**Interview question:** Why does CloudFormation fail while creating a role?

Possible reasons:

- Missing `iam:CreateRole`.
- Missing `iam:PassRole`.
- Boundary requirements.
- SCP restrictions.
- Invalid trust policy.
- Policy attachment restrictions.

---

# 21. IAM SECURITY BEST PRACTICES

!Security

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
12. Enable MFA for appropriate human access.
13. Monitor CloudTrail.
14. Review external access.
15. Review unused permissions.
16. Validate policies before deployment.
17. Protect authorization-related tags.
18. Separate duties.
19. Review IAM changes through code review.
20. Conduct periodic access reviews.

---

# 22. IAM TROUBLESHOOTING AND ACCESSDENIED

!Troubleshooting

This is one of the most valuable practical skills for a DevOps engineer.

## 22.1 Troubleshooting Sequence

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

Does the boundary permit the operation?

### Step 8: Check SCP and RCP

Could an organization-level restriction be responsible?

### Step 9: Check Session Policy

Was the assumed role session restricted?

### Step 10: Check Service-Specific Requirements

Examples:

- KMS permissions.
- S3 encryption.
- VPC endpoint policy.
- Object ownership.
- Trust relationship.
- Network connectivity.

### Step 11: Validate

Use:

- IAM Policy Simulator.
- IAM Access Analyzer.
- CloudTrail.
- Service-specific logs.

## 22.2 Useful AWS CLI Commands

**Check identity:**

bash

```
aws sts get-caller-identity
```

**List IAM users:**

bash

```
aws iam list-users
```

**List groups:**

bash

```
aws iam list-groups
```

**Get group membership:**

bash

```
aws iam get-group \
  --group-name Developers
```

**List user policies:**

bash

```
aws iam list-attached-user-policies \
  --user-name john
```

**List role policies:**

bash

```
aws iam list-attached-role-policies \
  --role-name DeploymentRole
```

**Inspect role trust policy:**

bash

```
aws iam get-role \
  --role-name DeploymentRole
```

**Simulate policy:**

bash

```
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/DeploymentRole \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::company-data/test.txt
```

Remember:

The simulator does not reproduce every live authorization path. Validate important scenarios with real requests in a sandbox.

---

# 23. TOP 10 DEVOPS IAM INTERVIEW QUESTIONS

!Interview Preparation

## Q1. What is the difference between an IAM user, group and role?

**Answer:**

- User: IAM identity.
- Group: Collection of IAM users.
- Role: Assumable identity that provides temporary credentials.

Enterprise example:

Use centralized workforce identity and groups for employees, and roles for workloads and deployments.

**Follow-up:** Can a role belong to a group?

No.

## Q2. What happens when one policy allows an action and another denies it?

An applicable explicit Deny overrides an Allow.

Example:

json

```
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
```

Another policy:

json

```
{
  "Effect": "Deny",
  "Action": "s3:DeleteObject",
  "Resource": "*"
}
```

The applicable delete request is denied.

## Q3. What is the difference between identity-based and resource-based policies?

Identity policies attach to IAM identities.

Resource policies attach to AWS resources.

Examples:

- Role policy.
- S3 bucket policy.
- SQS queue policy.
- KMS key policy.

## Q4. What is the difference between AssumeRole and PassRole?

AssumeRole obtains temporary credentials.

PassRole authorizes passing a role to an AWS service.

They solve different authorization problems.

## Q5. What is a permissions boundary?

It limits the maximum permissions that identity-based policies can grant to an IAM user or role.

It does not grant permissions by itself.

## Q6. What is an SCP?

An SCP establishes maximum permissions for principals in governed AWS Organization accounts.

It does not grant permissions.

## Q7. How do you provide AWS access to GitHub Actions or Jenkins?

Use a dedicated role and federated authentication.

For GitHub Actions:

1. Configure OIDC provider.
2. Create deployment role.
3. Restrict trust policy.
4. Grant minimum permissions.
5. Assume role through STS.
6. Verify identity.

## Q8. What is the difference between an EC2 instance role and instance profile?

The role contains the trust and permission policies.

The instance profile is the mechanism through which the role is associated with an EC2 instance.

## Q9. How do you troubleshoot AccessDenied?

Identify principal, action and resource.

Inspect identity policies, resource policies, explicit Deny, boundary, SCP, RCP, session policies, KMS and service-specific restrictions.

## Q10. How would you design IAM for a company with multiple teams and accounts?

Use:

- Corporate identity provider.
- IAM Identity Center.
- Groups.
- Permission sets.
- Separate AWS accounts.
- Workload roles.
- OIDC for CI/CD.
- SCP guardrails.
- Permissions boundaries where appropriate.
- CloudTrail and Access Analyzer.

---

# 24. FIVE ENTERPRISE PRODUCTION SCENARIOS

!Production Scenarios

## 🔴 SCENARIO 1: Developers Must Not Directly Access Production

### Business Problem

A company has:

- 30 developers.
- 8 DevOps engineers.
- 4 AWS accounts.

Developers need development access but should not directly administer production.

### Architecture

mermaid

```
flowchart TD
    A[Corporate Identity]
    A --> B[IAM Identity Center]
    B --> C[Developers]
    B --> D[DevOps]
    C --> E[Development Access]
    D --> F[Deployment Role]
    F --> G[Production]
```

### Solution

- Developer permission set for development.
- Limited read-only access to staging.
- No routine production administration access.
- Separate production deployment role.
- Protected CI/CD workflow.
- CloudTrail monitoring.

### Interview Question

How do you allow developers to contribute to production deployments without giving them production administrator access?

**Answer:**

Separate human access from workload access. Developers submit code changes, and an approved CI/CD pipeline assumes a restricted deployment role.

---

## 🔴 SCENARIO 2: GitHub Actions Can Push to ECR but Cannot Update ECS

### Business Problem

mermaid

```
flowchart TD
    A[GitHub Actions]
    A --> B[Docker Build]
    B --> C[ECR Push]
    C --> D[ECS Deployment]
```

Image publishing succeeds, but ECS deployment fails.

### Investigation

|Operation|IAM Action|
|---|---|
|ECR authentication|`ecr:GetAuthorizationToken`|
|Push image|`ecr:PutImage`|
|Upload layers|`ecr:UploadLayerPart`|
|Describe service|`ecs:DescribeServices`|
|Update service|`ecs:UpdateService`|
|Register task definition|`ecs:RegisterTaskDefinition`|
|Pass approved role|`iam:PassRole`|

### Solution

1. Verify the assumed role.
2. Inspect ECR permissions.
3. Inspect ECS permissions.
4. Inspect `iam:PassRole`.
5. Check task role trust.
6. Check SCP restrictions.

**Interview Answer:**

Separate image-publishing permissions and deployment permissions where practical. Scope the deployment role to approved repositories, clusters, services and task roles.

---

## 🔴 SCENARIO 3: ECS Application Cannot Access Secrets Manager

### Business Problem

The application starts but cannot retrieve its database credentials.

**Error:**

text

```
AccessDeniedException:
Not authorized to perform:
secretsmanager:GetSecretValue
```

### Architecture

mermaid

```
flowchart TD
    A[ECS]
    A --> B[Task Definition]
    B --> C[Application]
    C --> D[Task Role]
    D --> E[Secrets Manager]
    E --> F[Database Secret]
```

### Investigation

- Correct task role?
- Correct secret ARN?
- `secretsmanager:GetSecretValue`?
- Customer-managed KMS permissions?
- Resource policy?
- Explicit Deny?
- Network connectivity?

### Example Policy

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

### Interview Answer

The application should use its ECS task role. I would verify its secret permissions, resource ARN, KMS authorization and applicable resource policies.

I would not automatically attach permissions to the ECS execution role.

---

## 🔴 SCENARIO 4: Developers Can Create Excessively Privileged IAM Roles

### Business Problem

Developers are allowed to create workload roles.

One creates a role with broad permissions.

### Solution

- Restrict IAM role creation.
- Enforce approved permissions boundaries.
- Restrict policy attachment.
- Restrict inline policy creation.
- Restrict `iam:PassRole`.
- Protect trust policies.
- Monitor IAM modifications.
- Review escalation paths.

### Interview Answer

Use permissions boundaries as delegated administration guardrails, together with narrowly scoped IAM administration policies and organization controls.

A boundary alone is not a complete privilege-escalation prevention mechanism.

---

## 🔴 SCENARIO 5: One CI/CD Pipeline Deploys to Multiple AWS Accounts

### Business Problem

A company has:

- Development.
- Testing.
- Staging.
- Production.

One centrally managed pipeline must deploy to all accounts.

### Architecture

mermaid

```
flowchart TD
    A[CI/CD Pipeline]
    A --> B[OIDC]
    B --> C[AWS STS]
    C --> D[Central Role]
    D --> E[Development]
    D --> F[Testing]
    D --> G[Staging]
    D --> H[Production]
    H --> I[Approval Gate]
```

### Implementation

1. Configure OIDC.
2. Create the central role.
3. Create deployment roles in target accounts.
4. Configure cross-account trust.
5. Grant AssumeRole permissions.
6. Restrict permissions per environment.
7. Protect production deployment with approvals.
8. Monitor role assumptions and deployments.

### Interview Answer

Use federated authentication and short-lived credentials. Separate target-account deployment roles and apply environment-specific permissions. Use pipeline approvals and CloudTrail monitoring for production.

---

# 25. FIVE HANDS-ON LABS

!Hands On

> [!WARNING] Use a dedicated sandbox AWS account. Do not experiment with production IAM identities or permissions.

## 🟢 LAB 1: Users, Groups and Policies

**Difficulty:** Beginner

**Objective:** Understand group-based permissions.

### Step 1: Create Groups

text

```
Developers
DevOps
Security
```

### Step 2: Create Users

text

```
john
david
mike
sarah
```

### Step 3: Assign

text

```
Developers:
  john
  david

DevOps:
  mike

Security:
  sarah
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

### Step 5: Test Permissions

**Expected Result:**

John and David receive developer permissions.

Mike does not receive them automatically.

### Challenge

Add John to ProjectAlpha and give it access to a second bucket.

Explain why John receives permissions from both groups.

---

## 🟡 LAB 2: Explicit Deny and Policy Evaluation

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

Attach both policies to the test role.

### Step 4: Test Permissions

List the bucket:

bash

```
aws s3 ls s3://iam-training-bucket
```

Attempt deletion only on a disposable test object:

bash

```
aws s3api delete-object \
  --bucket iam-training-bucket \
  --key test-file.txt
```

**Expected Result:**

The applicable explicit Deny prevents deletion.

### Challenge

Remove the Deny policy and repeat.

Explain the difference.

---

## 🟡 LAB 3: EC2 IAM Role

**Difficulty:** Intermediate

**Objective:** Understand instance profiles and temporary credentials.

### Steps

1. Create an IAM role.
2. Select EC2 as the trusted service.
3. Attach a restricted S3 read policy.
4. Associate the role with a disposable EC2 instance.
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

**Expected Result:**

The instance accesses S3 using temporary role credentials.

No permanent access keys are stored on the instance.

---

## 🟠 LAB 4: GitHub Actions OIDC

**Difficulty:** Advanced

**Objective:** Authenticate a pipeline without permanent AWS access keys.

### Steps

1. Configure the GitHub OIDC provider.
2. Create a deployment role.
3. Configure trust policy.
4. Restrict repository and branch.
5. Grant minimum deployment permissions.
6. Add `id-token: write`.
7. Configure AWS credentials action.
8. Run:

bash

```
aws sts get-caller-identity
```

**Expected Result:**

The workflow assumes the deployment role.

### Challenge

Change the trust policy to reject another repository.

Verify that only the authorized repository can assume the role.

---

## 🔴 LAB 5: Diagnose AccessDenied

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

### Step 3: Inspect Attached Policies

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

### Step 5: Inspect CloudTrail and Access Analyzer

**Expected Result:**

Identify the actual principal, failed action and authorization restriction.

### Challenge

Create three separate failure cases:

1. Missing identity permission.
2. Applicable explicit Deny.
3. Missing KMS permission.

Explain how you distinguish them.

---

# 26. ENTERPRISE CAPSTONE PROJECT

!Capstone

## Company: CloudNova

Employees:

- 40 Developers.
- 10 DevOps Engineers.
- 8 QA Engineers.
- 5 Security Engineers.
- 4 DBAs.
- 3 Finance Employees.

AWS Accounts:

mermaid

```
flowchart TD
    A[CloudNova Organization]
    A --> B[Management]
    A --> C[Security]
    A --> D[Development]
    A --> E[Testing]
    A --> F[Staging]
    A --> G[Production]
```

## Your Assignment

Design the complete IAM architecture.

You must:

1. Design the workforce identity architecture.
2. Create appropriate groups.
3. Design permission sets.
4. Design customer-managed policies.
5. Separate production and development.
6. Configure workload roles.
7. Configure CI/CD deployment roles.
8. Configure cross-account deployment.
9. Implement permissions boundaries where appropriate.
10. Implement SCP guardrails.
11. Evaluate RCP use cases.
12. Create an IAM troubleshooting workflow.
13. Document the authorization architecture.
14. Prepare an interview explanation.

## Expected Deliverables

|Deliverable|Description|
|---|---|
|Architecture diagram|Complete identity and account architecture|
|Access matrix|Team-to-account permissions|
|Policy JSON|Example permission policies|
|Trust policies|Role assumption design|
|CI/CD design|Pipeline identity and permissions|
|SCP design|Organization guardrails|
|Boundary design|Delegated IAM controls|
|Testing evidence|Simulator and sandbox results|
|Security review|Least-privilege review|

## Success Criteria

You must be able to explain:

- Who can access AWS?
- How does authentication happen?
- Which groups receive which permissions?
- How are production permissions separated?
- How do pipelines authenticate?
- How does cross-account access work?
- How are excessive permissions prevented?
- How do you troubleshoot authorization failures?

---

# 27. SEVEN-DAY REVISION GUIDE

!Revision

## 🟢 Day 1: IAM Fundamentals

**Study:**

- Users.
- Groups.
- Roles.
- Policies.
- ARNs.
- JSON structure.

**Practice:**

Create three groups and four test users.

**Goal:**

Explain how group membership affects permissions.

## 🟡 Day 2: Policy Evaluation

**Study:**

- Allow.
- Explicit Deny.
- Implicit Deny.
- Identity policies.
- Resource policies.
- Boundaries.
- SCP and RCP.
- Session policies.

**Practice:**

Predict policy outcomes before running the simulator.

**Goal:**

Explain why AdministratorAccess may not result in unrestricted access.

## 🟠 Day 3: Roles and Cross-Account Access

**Study:**

- Trust policies.
- STS.
- AssumeRole.
- PassRole.
- Cross-account trust.

**Practice:**

Assume a test role using AWS CLI.

**Goal:**

Explain the difference between trust and permission.

## 🔵 Day 4: DevOps Workloads

**Study:**

- EC2.
- Lambda.
- ECS.
- EKS.
- GitHub OIDC.
- Jenkins.

**Practice:**

Configure a workload role and pipeline identity.

**Goal:**

Explain how applications and pipelines obtain temporary credentials.

## 🟣 Day 5: Enterprise IAM

**Study:**

- IAM Identity Center.
- Permission sets.
- Organizations.
- Multi-account architecture.
- RBAC.
- ABAC.

**Practice:**

Design access for five teams and four AWS accounts.

**Goal:**

Draw an enterprise IAM architecture.

## 🟤 Day 6: Troubleshooting

**Study:**

- AccessDenied.
- CloudTrail.
- IAM Policy Simulator.
- Access Analyzer.
- KMS permissions.
- VPC endpoint policies.

**Practice:**

Diagnose three failing authorization requests.

**Goal:**

Troubleshoot without blindly granting AdministratorAccess.

## 🏆 Day 7: Mock Interview

Practice these questions:

1. Explain IAM policy evaluation.
2. AssumeRole versus PassRole?
3. What is a permissions boundary?
4. What is an SCP?
5. How does IAM Identity Center work?
6. How do you secure GitHub Actions?
7. How do you manage 500 developers?
8. How do you secure ECS application permissions?
9. How do you implement cross-account deployment?
10. How do you troubleshoot AccessDenied?

**Goal:** Design, explain and defend an enterprise IAM architecture.

---

# 28. ONE-PAGE AWS IAM CHEAT SHEET

!Cheat Sheet

## 1. IAM COMPONENTS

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

## 2. POLICY STRUCTURE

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

## 3. POLICY EVALUATION

text

```
Default = Implicit Deny

Applicable Allow = Potential Access

Applicable Explicit Deny = Deny

Permissions Boundary = Identity Permission Limit

SCP = Principal Guardrail

RCP = Resource Guardrail

Session Policy = Session Permission Limit
```

Remember resource-policy exceptions involving direct grants to principal sessions.

## 4. IMPORTANT IAM ACTIONS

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

## 5. DEVOPS WORKLOAD IDENTITY

|Workload|Identity|
|---|---|
|EC2|Instance profile and role|
|Lambda|Execution role|
|ECS application|Task role|
|ECS agent operations|Task execution role|
|EKS|Pod Identity or IRSA|
|GitHub Actions|OIDC and IAM role|
|Jenkins|Workload or federated role|

## 6. ASSUMEROLE VS PASSROLE

text

```
AssumeRole = Obtain temporary credentials

PassRole = Authorize passing role to AWS service
```

## 7. ENTERPRISE ARCHITECTURE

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
```

## 8. TROUBLESHOOTING COMMANDS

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

## 9. TROUBLESHOOTING CHECKLIST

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

## 10. TOP INTERVIEW TOPICS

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

### ⭐ GOLDEN INTERVIEW ANSWER

> "I would centralize workforce authentication using an identity provider and IAM Identity Center. I would organize employees into groups and assign reusable permission sets across separate AWS accounts. For workloads, I would use dedicated IAM roles and temporary credentials. CI/CD pipelines would authenticate using OIDC instead of static access keys. I would enforce least privilege through customer-managed policies, permissions boundaries where appropriate, SCPs and resource-level controls. Finally, I would validate permissions using IAM Access Analyzer, monitor activity through CloudTrail, and establish periodic access reviews."

---

# 29. OFFICIAL AWS DOCUMENTATION AND LEARNING RESOURCES

!Documentation

Use these as your long-term reference library.

## 📘 IAM Fundamentals and Policies

|#|Resource|Documentation|
|---|---|---|
|1|IAM Introduction|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)|
|2|IAM Policy Types|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html)|
|3|Policy JSON Grammar|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_grammar.html)|
|4|Identity vs Resource Policies|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_identity-vs-resource.html)|
|5|Policy Evaluation Logic|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)|
|6|Detailed Policy Evaluation|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html)|

## 🔐 IAM Security and Boundaries

|#|Resource|Documentation|
|---|---|---|
|7|IAM Security Best Practices|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)|
|8|Permissions Boundaries|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)|
|9|IAM Access Analyzer|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)|
|10|IAM Policy Validation|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html)|
|11|Testing IAM Policies|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)|
|12|IAM Security Audit Guide|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/security-audit-guide.html)|

## 🏢 Enterprise IAM

|#|Resource|Documentation|
|---|---|---|
|13|IAM Identity Center|[Read Documentation](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)|
|14|Permission Sets|[Read Documentation](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsets.html)|
|15|Assigning Groups and Users|[Read Documentation](https://docs.aws.amazon.com/singlesignon/latest/userguide/assignusers.html)|
|16|AWS Organizations|[Read Documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)|
|17|Service Control Policies|[Read Documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)|
|18|Resource Control Policies|[Read Documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html)|

## ⚙️ DevOps and Workload Identity

|#|Resource|Documentation|
|---|---|---|
|19|AWS OIDC Federation|[Read Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_oidc.html)|
|20|GitHub Actions OIDC with AWS|[Read Documentation](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)|
|21|ECS IAM Roles|[Read Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-iam-role-overview.html)|
|22|ECS IAM Best Practices|[Read Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html)|
|23|Lambda Execution Roles|[Read Documentation](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)|
|24|EKS Pod Identity and Workload Access|[Read Documentation](https://docs.aws.amazon.com/eks/latest/userguide/service-accounts.html)|
|25|EKS IRSA|[Read Documentation](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)|
|26|AWS Well-Architected Framework|[Read Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)|

---

# 🎓 FINAL LEARNING OBJECTIVE

By the end of this handbook, you should be able to perform the following tasks independently.

|Skill|Expected Capability|
|---|---|
|IAM Fundamentals|Explain users, groups, roles and policies|
|Policy Writing|Create JSON policies|
|Group Management|Design permissions for multiple teams|
|Policy Evaluation|Explain Allow, Deny, boundaries and organization restrictions|
|Role Management|Create roles and trust policies|
|STS|Assume roles and troubleshoot temporary credentials|
|PassRole|Secure workload role delegation|
|Enterprise IAM|Design multi-account access|
|Identity Center|Implement centralized workforce access|
|CI/CD|Configure OIDC-based authentication|
|Workloads|Secure EC2, Lambda, ECS and EKS|
|Infrastructure as Code|Manage IAM using Terraform|
|Troubleshooting|Diagnose AccessDenied|
|Security|Implement least privilege|
|Interview|Explain and defend enterprise IAM architecture|

---

## 🏆 THE MOST IMPORTANT MINDSET

IAM is not about giving people access to AWS.

It is about designing a system where every human, application, pipeline and workload receives exactly the permissions required to perform its responsibility—and no more.

**That is the difference between knowing IAM commands and being able to engineer enterprise IAM as a DevOps or Platform Engineer.**

---

<p align="center"> <b>☁️ AWS IAM | DEVOPS | PLATFORM ENGINEERING</b> <br> <i>Learn it. Build it. Break it safely. Troubleshoot it. Master it.</i> </p>
