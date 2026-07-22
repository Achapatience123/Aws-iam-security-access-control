# AWS IAM Security: Tag-Based Access Control for Amazon EC2

## Overview

I completed this project to strengthen my understanding of AWS Identity and Access Management (IAM) by implementing tag-based access control for Amazon EC2 resources.

Instead of granting broad administrative permissions, I created a custom IAM policy that restricts user actions based on EC2 resource tags. This approach follows the Principle of Least Privilege, ensuring users can only perform authorized actions on designated resources.

During the project, I created IAM users and groups, developed a custom IAM policy, attached permissions, tagged EC2 instances, and validated the policy using the AWS IAM Policy Simulator.

---

## Objectives

The objectives of this project were to:

- Create IAM users and groups
- Create a custom IAM policy
- Apply the Principle of Least Privilege
- Restrict EC2 access using resource tags
- Attach IAM policies to IAM groups
- Validate permissions using the IAM Policy Simulator
- Test both allowed and denied actions

---

## AWS Services Used

- AWS Identity and Access Management (IAM)
- Amazon EC2
- IAM Policy Simulator

---

## Security Concepts Demonstrated

- Principle of Least Privilege (PoLP)
- Role-Based Access Control (RBAC)
- Tag-Based Access Control (TBAC)
- Identity Management
- Policy Validation
- Resource-Level Permissions

---

# Implementation

## 1. Created Amazon EC2 Instances

I launched Amazon EC2 instances that represented different environments. These instances served as the resources used throughout the project to demonstrate IAM access control.

![EC2 Instances](screenshots/01-ec2-instances.jpeg)

---

## 2. Created a Custom IAM Policy

I created a custom IAM policy that restricts access based on EC2 resource tags. The policy only allows approved actions on resources that match specific environment tags.

![IAM Policy JSON](screenshots/02-iam-policy-json.jpeg)

---

## 3. Configured an AWS Account Alias

To improve account usability and simplify console sign-in, I configured an AWS account alias.

![AWS Account Alias](screenshots/03-account-alias.jpeg)

---

## 4. Created an IAM User Group

I created an IAM group to simplify permission management and assigned policies to the group instead of individual users.

![IAM User Group](screenshots/04-iam-user-group.jpeg)

---

## 5. Created an IAM User

I created an IAM user and added the user to the appropriate IAM group, allowing permissions to be inherited through group membership.

![IAM User](screenshots/05-iam-user-created.jpeg)

---

## 6. Verified Access Denial

I confirmed that users were prevented from performing unauthorized actions on Production resources. This demonstrates that the policy correctly enforces security restrictions.

![Access Denied](screenshots/06-access-denied-production.jpeg)

---

## 7. Verified Authorized Access

I verified that users could successfully perform approved actions on Development resources where the required resource tags matched the IAM policy conditions.

![Access Allowed](screenshots/07-access-allowed-development.jpeg)

---

## 8. Attached the IAM Policy

I attached the custom IAM policy to the IAM group, allowing all group members to inherit the same permissions without assigning policies individually.

![Policy Attached](screenshots/08-policy-attached.jpeg)

---

## 9. Validated Permissions Using IAM Policy Simulator

I used the IAM Policy Simulator to verify that the policy behaved as expected.

The simulator confirmed:

- DescribeInstances → Allowed
- StartInstances → Denied
- StopInstances → Denied
- RebootInstances → Denied
- TerminateInstances → Denied

This validation confirmed that the implemented policy enforced the intended security controls.

![IAM Policy Simulator](screenshots/09-iam-policy-simulator.jpeg)

---

## 10. Tagged Production EC2 Resources

I assigned the **Production** tag to the appropriate EC2 instance. This tag is evaluated by the IAM policy to determine whether users should be granted or denied access.

![Production Tags](screenshots/10-ec2-tags-production.jpeg)

---

## 11. Tagged Development EC2 Resources

I assigned the **Development** tag to the development EC2 instance. Users with the appropriate IAM permissions were able to perform authorized actions only on resources carrying this tag.

![Development Tags](screenshots/11-ec2-tags-development.jpeg)

---

# Security Validation

The implemented controls were validated by confirming that:

- IAM users inherited permissions through group membership.
- Access decisions were based on EC2 resource tags.
- Unauthorized actions were denied.
- Authorized actions were permitted only on approved resources.
- IAM Policy Simulator confirmed that the policy behaved as expected.

---

# Key Security Controls Implemented

- Custom IAM Policy
- IAM User Groups
- Least Privilege Access
- Tag-Based Access Control
- Resource-Level Permissions
- IAM Policy Validation
- Permission Testing

---

# Skills Demonstrated

- AWS Identity and Access Management (IAM)
- Amazon EC2
- IAM Policy Design
- IAM Groups and Users
- Policy-Based Authorization
- Tag-Based Access Control
- AWS Security Best Practices
- Access Validation
- Cloud Security

---

# Lessons Learned

Through this project, I gained practical experience designing IAM policies that enforce secure access based on resource tags rather than granting broad administrative permissions.

I also learned how IAM groups simplify permission management, how resource tags can strengthen access control, and how the IAM Policy Simulator can be used to validate policies before deployment.

This project reinforced the importance of implementing the Principle of Least Privilege and demonstrated how AWS IAM can be used to build secure, scalable access management solutions.

---

# Future Improvements

In future iterations, I plan to:

- Implement IAM Roles for temporary access
- Integrate AWS Organizations Service Control Policies (SCPs)
- Enable AWS CloudTrail logging for IAM activity monitoring
- Monitor IAM events using Amazon CloudWatch
- Apply IAM Access Analyzer to identify excessive permissions
- Automate IAM policy deployment using Infrastructure as Code (Terraform)

---

## Project Structure

```
aws-iam-security
│
├── architecture/
├── documentation/
├── screenshots/
│   ├── 01-ec2-instances.jpeg
│   ├── 02-iam-policy-json.jpeg
│   ├── 03-account-alias.jpeg
│   ├── 04-iam-user-group.jpeg
│   ├── 05-iam-user-created.jpeg
│   ├── 06-access-denied-production.jpeg
│   ├── 07-access-allowed-development.jpeg
│   ├── 08-policy-attached.jpeg
│   ├── 09-iam-policy-simulator.jpeg
│   ├── 10-ec2-tags-production.jpeg
│   └── 11-ec2-tags-development.jpeg
│
├── README.md
└── .gitignore
```

---

## Author

**Acha Ptience Uke**

Cloud Security | DevSecOps | Cybersecurity | AWS | Azure | Kubernetes | Terraform

This project is part of my Cloud Security Portfolio, where I build hands-on projects focused on cloud security, DevSecOps, infrastructure automation, container security, and security best practices across modern cloud environments.
