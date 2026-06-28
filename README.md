# Loading Data into Amazon DynamoDB from EC2 using IAM Role

## Using Amazon EC2, DynamoDB, IAM, and AWS CLI

---

## Project Overview

This project demonstrates how to **securely load data into Amazon DynamoDB from an EC2 instance using an IAM role** — without storing any credentials directly on the machine.

A JSON file (`ProductCatalog.json`) containing 8 items is loaded into a DynamoDB table named `ProductCatalog` using the `aws dynamodb batch-write-item` command from an EC2 instance running Amazon Linux 2023.

The project follows the **principle of least privilege** — the EC2 instance is granted DynamoDB access only through a properly scoped IAM role attached at the instance level.

This project was completed as part of a **Cloud Learning Journey** to gain hands-on experience with:

- Amazon EC2 (Linux instance management)
- Amazon DynamoDB (NoSQL database)
- AWS IAM roles and instance profiles
- AWS CLI for DynamoDB operations
- Git for cloning sample data from GitHub

---

## Technologies Used

| Technology        | Purpose                                                       |
| ----------------- | ------------------------------------------------------------- |
| AWS EC2           | Linux instance used to run AWS CLI commands                   |
| Amazon DynamoDB   | NoSQL database where items are written                        |
| AWS IAM           | Role-based access control — grants EC2 permission to DynamoDB |
| AWS CLI           | Used to run `batch-write-item` command from the EC2 instance  |
| Git               | Used to clone the sample JSON data repository from GitHub     |
| Amazon Linux 2023 | OS running on the EC2 instance                                |

---

## Project Architecture

```
EC2 Instance (dynamoDB)
        |
        | (IAM Role: EC2DynamoDbFullaccess)
        |
        v
AWS DynamoDB
        |
        v
Table: ProductCatalog
  - Id (Partition Key - Number)
  - 8 items written via batch-write-item
```

---

## Result

| Item              | Detail                                                          |
| ----------------- | --------------------------------------------------------------- |
| EC2 Instance      | i-099ff3bc73ac07ccf (dynamoDB) — Running                        |
| DynamoDB Table    | ProductCatalog — Active                                         |
| Partition Key     | Id (Number)                                                     |
| Items Written     | 8 items (IDs: 101, 102, 103, 201, 202, 203, 204, 205)          |
| IAM Role          | EC2DynamoDbFullaccess                                           |
| UnprocessedItems  | {} (empty — all items written successfully)                     |

**All 8 items loaded successfully with zero unprocessed items.**

---

## Implementation Steps

---

### Step 1 — Create DynamoDB Table

Navigate to **AWS Console → DynamoDB → Tables → Create table**.

**Configuration used:**

- **Table name:** `ProductCatalog`
- **Partition key:** `Id` (Number)
- **Sort key:** None
- **Region:** US East (N. Virginia) `us-east-1`
- Deletion protection: Off

Click **Create table** and wait for the status to show **Active**.

> Screenshot: DynamoDB Tables view showing ProductCatalog — Active

![DynamoDB Tables view showing](Screenshots/DynamoDB%20Tables%20view%20showing.jpeg)

---

### Step 2 — Launch EC2 Instance

Navigate to **AWS Console → EC2 → Instances → Launch instances**.

**Configuration used:**

- **Instance name:** `dynamoDB`
- **AMI:** Amazon Linux 2023
- **Instance type:** t2.micro
- **Region:** US East (N. Virginia) `us-east-1`

After launch, note the:
- **Instance ID:** `i-099ff3bc73ac07ccf`
- **Public IPv4:** `13.218.77.216`
- **Private IPv4:** `172.31.31.107`

Connect to the instance via EC2 Instance Connect or SSH.

---

### Step 3 — Install Git and Clone Sample Data

Once connected to the EC2 instance, install Git:

```bash
sudo yum install git -y
```

> Screenshot: Installing Git on EC2

![Installing Git on EC2](Screenshots/Installing%20Git%20on%20EC2.jpeg)

After installation completes, clone the repository containing sample JSON data:

```bash
git clone https://github.com/iamtruptimane/Dynamodb-sample-file.git
cd Dynamodb-sample-file
ls
```

You will see the following files:

```
Forum.json   ProductCatalog.json   Reply.json   Thread.json   sampledata.zip
```

> Screenshot: Cloning the DynamoDB sample data repository

![Cloning the DynamoDB](Screenshots/Cloning%20the%20DynamoDB.jpeg)

---

### Step 4 — Attempt batch-write-item (Credentials Error)

Try running the `batch-write-item` command before attaching an IAM role:

```bash
sudo aws dynamodb batch-write-item --request-items file://ProductCatalog.json
```

**Expected error:**

```
Unable to locate credentials. You can configure credentials by running "aws login".
```

> Screenshot: Running batch-write-item command — credentials error

![Running batch-write-item command](Screenshots/Running%20batch-write-item%20command.jpeg)

This confirms the instance has no credentials configured — which is correct behavior. The fix is an IAM role, not hardcoded keys.

---

### Step 5 — Create IAM Role for EC2

Navigate to **AWS Console → IAM → Roles → Create role**.

**Step 5a — Select trusted entity:**

- Trusted entity type: **AWS Service**
- Use case: **EC2**
- Click Next

**Step 5b — Add permissions:**

- Search for and attach: `AmazonDynamoDBFullAccess`
- Click Next

**Step 5c — Name the role:**

- **Role name:** `EC2DynamoDbFullaccess`
- Click **Create role**

> Screenshot: IAM Roles list showing EC2DynamoDbFullaccess

![IAM Roles list showing](Screenshots/IAM%20Roles%20list%20showing.jpeg)

---

### Step 6 — Attach IAM Role to EC2 Instance

Navigate to **AWS Console → EC2 → Instances**.

Select the `dynamoDB` instance, then:

- Click **Actions → Security → Modify IAM role**

> Screenshot: EC2 instance Actions menu, selecting Modify IAM role

![EC2 instance Actions menu, selecting Modify IAM role](Screenshots/EC2%20instance%20Actions%20menu,%20selecting%20Modify%20IAM%20role.jpeg)

- In the IAM role dropdown, select `EC2DynamoDbFullaccess`
- Click **Update IAM role**

> Screenshot: Modify IAM Role page with EC2DynamoDbFullaccess selected

![Modify IAM Role page with EC2DynamoDbFullaccess](Screenshots/Modify%20IAM%20Role%20page%20with%20EC2DynamoDbFullaccess.jpeg)

No reboot is required. The role takes effect immediately.

---

### Step 7 — Run batch-write-item Successfully

Go back to the EC2 terminal and re-run the command:

```bash
sudo aws dynamodb batch-write-item --request-items file://ProductCatalog.json
```

**Successful response:**

```json
{
    "UnprocessedItems": {}
}
```

> Screenshot: Successfully running batch-write-item

![Successfully running batch-write-item](Screenshots/Successfully%20running%20batch-write-item.jpeg)

An empty `UnprocessedItems` object confirms **all 8 items were written successfully** to the `ProductCatalog` table.

---

### Step 8 — Verify Data in DynamoDB Console

Navigate to **AWS Console → DynamoDB → Tables → ProductCatalog → Explore items**.

You will see **8 items returned** with the following IDs and types:

| Id  | BicycleType | Brand      |
| --- | ----------- | ---------- |
| 205 | Hybrid      | Brand-Com… |
| 203 | Road        | Brand-Com… |
| 202 | Road        | Brand-Com… |
| 201 | Road        | Mountain A |
| 204 | Mountain    | Brand-Com… |
| 102 | —           | Authors…   |
| 103 | —           | Authors…   |
| 101 | —           | Authors…   |

> Screenshot: DynamoDB Explore Items showing 8 items

![DynamoDB Explore Items showing 8 items](Screenshots/DynamoDB%20Explore%20Items%20showing%208%20items.jpeg)

---

## Project Output

- EC2 instance `dynamoDB` (i-099ff3bc73ac07ccf) launched and running in `us-east-1`
- DynamoDB table `ProductCatalog` created with `Id` (Number) as partition key
- Git installed on EC2 and sample data repository cloned successfully
- Initial `batch-write-item` failed with credential error — confirmed no keys on instance
- IAM role `EC2DynamoDbFullaccess` created with `AmazonDynamoDBFullAccess` policy
- IAM role attached to running EC2 instance via Modify IAM Role — no reboot needed
- Re-ran `batch-write-item` — returned `"UnprocessedItems": {}` confirming full success
- All 8 items verified in DynamoDB console under Explore Items

---

## Common Error and Fix

### Unable to locate credentials

```
Unable to locate credentials. You can configure credentials by running "aws login".
```

**Cause:** No IAM role is attached to the EC2 instance. The AWS CLI cannot find credentials.

**Fix:** Create an IAM role with DynamoDB permissions and attach it to the EC2 instance via **Actions → Security → Modify IAM role**. Never use `aws configure` with hardcoded keys on an EC2 instance — always use IAM roles.

---

## Key Learning Outcomes

Through this project I learned:

- How IAM roles grant AWS service permissions to EC2 instances securely
- Why credentials should never be stored or hardcoded on a server
- How to use `aws dynamodb batch-write-item` to bulk load JSON data
- How `UnprocessedItems: {}` confirms a fully successful batch write
- How to attach an IAM role to a running EC2 instance without rebooting
- How to install Git and clone repositories on Amazon Linux 2023
- How to verify DynamoDB data using the Explore Items console view

---

## Screenshots

| Screenshot Name                                         | Description                                              |
| ------------------------------------------------------- | -------------------------------------------------------- |
| `Cloning the DynamoDB`                                  | Cloning Dynamodb-sample-file repo from GitHub on EC2     |
| `DynamoDB Explore Items showing 8 items`                | All 8 items visible in DynamoDB Explore Items console    |
| `DynamoDB Tables view showing`                          | ProductCatalog table with Active status                  |
| `EC2 instance Actions menu, selecting Modify IAM role`  | Actions > Security > Modify IAM role selected            |
| `IAM Roles list showing`                                | EC2DynamoDbFullaccess role in IAM Roles list             |
| `Installing Git on EC2`                                 | sudo yum install git -y running on EC2                   |
| `Modify IAM Role page with EC2DynamoDbFullaccess`       | EC2DynamoDbFullaccess selected and ready to update       |
| `Running batch-write-item command`                      | batch-write-item failing with credentials error          |
| `Successfully running batch-write-item`                 | UnprocessedItems: {} — all items written successfully    |

---

## Repository Structure

```
Loading-Data-into-Amazon-DynamoDB-from-EC2-using-IAM-Role/
│
├── Screenshots/
│   ├── Cloning the DynamoDB.png
│   ├── DynamoDB Explore Items showing 8 items.png
│   ├── DynamoDB Tables view showing.png
│   ├── EC2 instance Actions menu, selecting Modify IAM role.png
│   ├── IAM Roles list showing.png
│   ├── Installing Git on EC2.png
│   ├── Modify IAM Role page with EC2DynamoDbFullaccess.png
│   ├── Running batch-write-item command.png
│   └── Successfully running batch-write-item.png
│
├── ProductCatalog.json
└── README.md
```

---

## Author

**Aryanraje Dhokale**

Cloud and DevOps Learner | AWS | EC2 | DynamoDB | IAM | Linux