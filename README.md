## Phase 1: AWS Organizations

Created an AWS Organization using All Features mode.

Purpose:
Provide centralized account management and governance.

Benefits:
- Centralized administration
- Multi-account management
- Policy enforcement
- Security isolation

## Phase 2: Organizational Units

Created Organizational Units (OUs) to organize AWS accounts.

Organizational Units:

* Security
* Infrastructure
* Development
* Production

Purpose:

Provide logical separation of AWS accounts and establish a governance structure for enterprise cloud environments.

Benefits:

* Account isolation
* Security boundaries
* Simplified governance
* Improved operational management

## Phase 3: Service Control Policies

Created a Service Control Policy (SCP) to restrict EC2 instance termination.

Policy Name:

* Deny-EC2-Termination

Purpose:

Prevent accidental deletion of infrastructure and enforce governance controls across AWS accounts.

Benefits:

* Centralized governance
* Risk reduction
* Security enforcement
* Account-level guardrails

## Phase 4: IAM Identity Center

Enabled AWS IAM Identity Center and configured centralized access management.

Created:

* Identity Center User
* Permission Set
* AWS Account Assignment

Purpose:

Provide centralized authentication and authorization across AWS accounts.

Benefits:

* Single Sign-On (SSO)
* Centralized access management
* Reduced IAM user sprawl
* Enterprise identity management


## Phase 5: AWS Landing Zone Architecture

Implemented a multi-account AWS governance architecture using AWS Organizations, Organizational Units, Service Control Policies, and IAM Identity Center.

Architecture:

AWS Organization
│
├── Security OU
│
├── Infrastructure OU
│
├── Development OU
│
└── Production OU

Governance Layer:

* Service Control Policies (SCPs)
* Organizational Units (OUs)

Identity Layer:

* IAM Identity Center
* Permission Sets
* AWS Account Assignments

Purpose:

Provide centralized governance, identity management, and account organization for enterprise AWS environments.

Benefits:

* Security Isolation
* Centralized Governance
* Multi-Account Management
* Single Sign-On (SSO)
* Policy-Based Access Control
