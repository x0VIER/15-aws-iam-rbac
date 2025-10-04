# Lab 15: AWS IAM: Role-Based Access Control (RBAC) Implementation

## Overview

This lab focuses on implementing robust Role-Based Access Control (RBAC) within AWS using AWS Identity and Access Management (IAM). Participants will learn to design and configure IAM roles, policies, and user groups to enforce the principle of least privilege, ensuring secure and granular access to AWS resources. This is a critical skill for any cloud security or operations professional.

## Technologies Used

*   AWS IAM (Users, Groups, Roles, Policies)
*   AWS EC2 (for testing role permissions)
*   AWS S3 (for testing policy permissions)
*   Git & GitHub

## Learning Objectives

Upon completion of this lab, you will be able to:

*   Understand the core components of AWS IAM: users, groups, roles, and policies.
*   Design and implement IAM policies that grant specific permissions to AWS resources.
*   Create and manage IAM roles for EC2 instances and cross-account access.
*   Apply the principle of least privilege to secure AWS environments.
*   Test and verify IAM permissions effectively.

## Lab Structure

```
.gitignore
README.md
iam_policies/
├── ec2_read_only_policy.json
├── s3_read_write_policy.json
└── custom_role_policy.json
```

## Setup Instructions

1.  **AWS Account:** Ensure you have an active AWS account with administrative permissions to create IAM users, groups, roles, and policies, as well as EC2 instances and S3 buckets.
2.  **AWS CLI (Optional):** Install and configure the AWS Command Line Interface for programmatic interaction, though the AWS Management Console can be used for all steps.
3.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/15-aws-iam-rbac.git
    cd 15-aws-iam-rbac
    ```

## Lab Tasks

### Task 1: Create IAM Users and Groups

*   Create two IAM users: `DeveloperA` and `AuditorB`.
*   Create two IAM groups: `Developers` and `Auditors`.
*   Add `DeveloperA` to the `Developers` group and `AuditorB` to the `Auditors` group.

### Task 2: Implement Least Privilege Policies for Groups

*   **Developers Group Policy:** Create an IAM policy (e.g., `iam_policies/developers_policy.json`) that grants `Developers` full access to EC2 instances (e.g., `ec2:*`) but only read-only access to S3 buckets (e.g., `s3:GetObject`, `s3:ListBucket`). Attach this policy to the `Developers` group.
*   **Auditors Group Policy:** Create an IAM policy (e.g., `iam_policies/auditors_policy.json`) that grants `Auditors` read-only access to all AWS services (e.g., `*:Describe*`, `*:List*`, `*:Get*`). Attach this policy to the `Auditors` group.

### Task 3: Create and Test an EC2 Instance Role

*   Create an IAM role named `EC2S3ReadOnlyRole`.
*   Attach a policy to this role that grants read-only access to a specific S3 bucket (e.g., `arn:aws:s3:::my-lab-bucket/*`).
*   Launch an EC2 instance and assign the `EC2S3ReadOnlyRole` to it.
*   SSH into the EC2 instance and attempt to:
    *   List the contents of `my-lab-bucket` using `aws s3 ls s3://my-lab-bucket` (should succeed).
    *   Attempt to upload a file to `my-lab-bucket` (should fail).
    *   Attempt to list all S3 buckets (should fail, as the policy is specific).

### Task 4: Cross-Account Access Role (Optional/Advanced)

*   (Requires a second AWS account or a conceptual understanding) Create an IAM role in Account A that trusts Account B.
*   Configure a policy for this role that grants specific permissions (e.g., read-only access to a resource in Account A).
*   In Account B, create an IAM user and grant them permission to assume the role in Account A.
*   Demonstrate how the user in Account B can assume the role and access resources in Account A.

## Expected Outcome

By the end of this lab, you will have a well-structured IAM setup demonstrating RBAC principles. Your `README.md` should detail the IAM users, groups, roles, and policies created, along with the results of your permission tests (success/failure) for each scenario. Include screenshots or CLI output to verify your configurations.

## Contribution

Feel free to fork this repository, implement your solutions, and submit pull requests. Constructive feedback and improvements are always welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

