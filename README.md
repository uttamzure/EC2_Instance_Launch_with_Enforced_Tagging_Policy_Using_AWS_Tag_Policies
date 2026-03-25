# EC2_Instance_Launch_with_Enforced_Tagging_Policy_Using_AWS_Tag_Policies


## Project Overview

This project focuses on implementing mandatory tagging for EC2 instances in AWS to ensure proper resource management, cost tracking, and accountability.

In this setup, policies such as AWS Tag Policies and IAM policies are used to enforce the requirement that every EC2 instance must include specific tags at the time of launch. These tags help in identifying resources, associating them with users, and organizing infrastructure efficiently.

The implementation uses:

* AWS Organizations
* Service Control Policies (SCP)
* IAM Policies
* Amazon EC2

---
##  Architecture Diagram

![Architecture](./IMG/Architecture%20Diagram.png)


# Problem Statement

In large cloud environments, many EC2 instances were launched **without proper tagging**.

This caused several problems:

* Resource owners could not be identified
* Cost allocation reports were inaccurate
* Compliance audits failed due to missing metadata

To solve this problem, the cloud governance team implemented a policy:

> **No EC2 instance should be launched without mandatory tags.**

---

# Required Tags

The following tags must be provided during EC2 instance creation.

| Tag Key | Description         |
| ------- | ------------------- |
| Name    | Resource owner name |
| emailID | Official email ID   |
| phoneNo | Contact number      |
| Place   | Resource location   |

### Example

```
Name = Uttam
emailID = uttamzure849@gmail.com
phoneNo = 8275615496
Place = Sangli
```

---

# Governance Strategy

The tagging governance is implemented using the following AWS services.

### AWS Organizations

Used to centrally manage multiple AWS accounts and apply governance policies across the organization.

### Service Control Policies (SCP)

SCPs enforce rules that **deny EC2 instance creation if required tags are missing**.

### IAM Policies

IAM policies allow users to interact with AWS resources and launch EC2 instances.

### Amazon EC2

EC2 is used to test the **tag enforcement mechanism**.

---
### Tag Policy Implementation
### 🔹 Using AWS Tag Policies

- Go to AWS Organizations
- Open Tag Policies
- Create a new policy
- Add required tags:
```
{
  "tags": {
    "Name": {
      "tag_key": {
        "@@assign": "Name"
      }
    },
    "emailID": {
      "tag_key": {
        "@@assign": "emailID"
      }
    },
    "phoneNo": {
      "tag_key": {
        "@@assign": "phoneNo"
      }
    },
    "Place": {
      "tag_key": {
        "@@assign": "Place"
      }
    }
  }
}
```
### Tag policies configuration
![](./IMG/Tag%20policies.png)

### 🔹 Using IAM Policy
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "*",
      "Condition": {
        "Null": {
          "aws:RequestTag/Name": "true",
          "aws:RequestTag/emailID": "true",
          "aws:RequestTag/phoneNo": "true",
          "aws:RequestTag/Place": "true"
        }
      }
    }
  ]
}
```
---
### IAM policy configuration
![](./IMG/IAM%20policy%20configuration.png)

# Validation

Two test scenarios were performed to validate the tagging enforcement.

---

## Test 1 – Launch EC2 Without Tags

### Steps

1. Navigate to **EC2 Console**
2. Click **Launch Instance**
3. Do not add any tags

### Result

The instance launch fails with the following error:

```
You are not authorized to perform this operation.
Explicit deny in Service Control Policy.
```

---

## Test 2 – Launch EC2 With Required Tags

### Steps

1. Navigate to **EC2 Console**
2. Click **Launch Instance**
3. Add required tags:

* Name
* emailID
* phoneNo
* Place

### Result

The EC2 instance launches successfully.

This confirms that the policy allows instance creation **only when mandatory tags are provided**.

---

# Cost Management Benefits

Mandatory tagging provides multiple benefits for organizations.

### Cost Allocation

Costs can be tracked by teams, projects, or departments using tags.

### Resource Ownership

Tags help identify the owner responsible for each resource.

### Budget Monitoring

Finance teams can analyze billing reports using tag filters.

### Governance and Compliance

Ensures that cloud resources follow organizational standards.
---

# Screenshots

## AWS Organization

![](./IMG/AWS%20Organization.png)

---

## SCP Policy Creation

![](./IMG/SCP%20Policy%20Creation(1).png)

![](./IMG/SCP%20Policy%20Creation(2).png)

---

## Tag Policy

![](./IMG/Tag%20Policy.png)

---

## EC2 Launch Without Tags (Failure)

![](./IMG/EC2%20Launch%20Without%20Tags(Failure).png)

---

## Adding Required Tags

![](./IMG/Adding%20Required%20Tags.png)

---

## EC2 Launch With Required Tags

![](./IMG/EC2%20Launch%20With%20Required%20Tags.png)

---

## EC2 Instance Running With Tags

![](./IMG/EC2%20Instance%20Running%20With%20Tags.png)

---

# Key Learning Outcomes

* Implemented **AWS governance using Service Control Policies**
* Enforced **mandatory tagging standards**
* Improved **cloud cost visibility**
* Strengthened **enterprise compliance practices**

---

# Conclusion

This project demonstrates how organizations can enforce **enterprise tagging standards** using AWS governance tools.

By enforcing mandatory tags during resource creation, organizations can improve:

* Cost tracking
* Compliance
* Resource ownership
* Operational governance

---

### Author

Name: Uttam Zure

Email: uttamzure849@gmail.com