# AWS Serverless Workshop - System Setup Guide

Welcome! This guide outlines the system requirements and prerequisite software installations needed on your computer before attending the **AWS Serverless Registration App** workshop.

Please make sure you have completed all the steps below so that your system is ready for hands-on development on the day of the workshop.

---

## Prerequisites

Before starting, ensure you have:

- **AWS Account**: An active AWS account with administrative access (free tier is sufficient).
  - **[!IMPORTANT] CRITICAL ACTION REQUIRED**:
  > You must create and activate your AWS account **at least 48 hours prior to the workshop**. AWS accounts can take up to 24–48 hours to be fully verified and activated. Without a verified account, you will NOT be able to deploy resources or participate in the hands-on lab. Please refer to the **AWS Account Creation & Verification Guide** at the end of this document for detailed instructions and verification troubleshooting.
  > 
  > **Official AWS Documentation on Creating an Account**: AWS Account Creation Guide (https://aws.amazon.com/resources/create-account/)
- **Bash-Compliant Terminal/Command Line**:
  - **Windows**: Git Bash (installed automatically with Git).
  - **macOS/Linux**: Default Terminal (Zsh/Bash).
- **Git**: Installed on your machine (which includes Git Bash for Windows).

---

## Required Installations

### Step 1: Install Node.js and npm

**Check if Node.js is already installed**:
Open your terminal and run:

```bash
node -v
npm -v
```

**If Node.js is not installed or you have an older version**:

1. **Download Node.js v24.15.0**:
   
   - Visit the Node.js v24.15.0 Downloads page (https://nodejs.org/download/release/v24.15.0/)
   - Download the installer for your operating system:
     - **Windows**: `node-v24.15.0-x64.msi`
     - **macOS**: `node-v24.15.0.pkg`
     - **Linux**: `node-v24.15.0-linux-x64.tar.xz`
2. **Install Node.js**:
   
   - Run the downloaded installer.
   - Follow the installation wizard prompts.
   - Restart your terminal.
3. **Verify Installation**:
   
   ```bash
   node -v  # Should output: v24.15.0
   npm -v   # Should output: 10.x.x or higher
   ```

---

### Step 2: Install AWS CLI

The AWS Command Line Interface (CLI) is required to interact with AWS services from your local machine.

**Check if AWS CLI is installed**:

```bash
aws --version
```

**If not installed**:

- **For Windows**:
  
  ```bash
  # Download and run the MSI installer
  # Visit: https://aws.amazon.com/cli/
  msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
  ```
- **For macOS**:
  
  ```bash
  curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
  sudo installer -pkg AWSCLIV2.pkg -target /
  ```
- **For Linux**:
  
  ```bash
  curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
  unzip awscliv2.zip
  sudo ./aws/install
  ```

**Verify Installation**:

```bash
aws --version  # Should output: aws-cli/2.x.x
```

---

### Step 3: Install Serverless Framework v3

We will use Serverless Framework version 3 to define and deploy our infrastructure as code.

**Important**: We need Serverless Framework version `3.40.0` specifically. Version 4 has breaking changes that are not compatible with this workshop setup.

```bash
# Install Serverless Framework v3.40.0 globally
npm install -g serverless@3.40.0

# Verify installation
sls -v
# Should output: Framework Core: 3.40.0
```

---

### Step 4: Install TypeScript Globally

TypeScript must be installed globally on your machine because our build scripts compile the services using the global `tsc` command.

```bash
# Install TypeScript globally
npm install -g typescript

# Verify installation
tsc -v
# Should output: Version 5.x.x or higher
```

---

## AWS Account Creation & Verification Guide

### Max Safe Preparation Time: 48 Hours

For a stress-free workshop, **create your AWS account at least 48 hours before the workshop starts.**

While AWS officially states activation takes "up to 24 hours," widely reported delays due to payment verification or fraud checks can extend this window. A **48-hour lead time** allows you to resolve payment failures or contact support if your account gets stuck, ensuring you are ready when the workshop begins.

---

### Why the Delay Happens (The "Verification Pending" Warning)

If you see the message saying *"Your account is not verified..."* or *"verification is pending"*, it means AWS is still validating your details. This happens for three main reasons:

1. **Payment Verification**: AWS places a small temporary hold (e.g., $1 USD or ₹2 INR) to verify the card. If your bank blocks this (which is common with student/domestic debit cards), activation pauses indefinitely.
2. **Identity Checks**: AWS runs automated anti-fraud checks. New accounts created in batches or from similar network ranges (like a university IP range) might trigger stricter manual reviews.
3. **Incomplete Signup**: Sometimes students close the browser after entering credit card info but before selecting a Support Plan (the final step). The account exists but remains in a "pending" state.

---

### Student Checklist: How to Create the Account Correctly

Follow these steps to ensure your account passes verification quickly:

#### 1. Use a Valid Payment Card

* **Requirement**: Use a Credit Card or Debit Card (Visa, Mastercard, American Express) that supports **international online transactions**.
* **Common Issue & Fix**: Many student debit cards have international usage disabled by default. You **must enable international transactions** in your banking app or net banking portal before signing up.
* **Note**: Prepaid cards and domestic-only cards (like Rupay in India without international enablement) will fail AWS verification.
* **Don't worry about charges**: You will **not** be charged for creating an account or using AWS services within the Free Tier limits. To verify your card, AWS will place a tiny temporary verification charge of $1 USD (or ₹2 INR for users in India) which is debited and then automatically credited back to your account.
* **Safe to proceed**: This validation is a mandatory security measure by AWS to prevent bot signups. You can safely add your card details and complete the sign up.

#### 2. Complete All 5 Steps

You must finish all screens until you see the "Congratulations" page:

* **Root User Email**: Use a valid email address (personal email is recommended to avoid university firewall filters blocking AWS verification emails).
* **Contact Information**: Enter your accurate address and phone number.
* **Billing Information**: Enter your card details correctly.
* **Identity Verification**: Enter the OTP (One-Time Password) sent to your mobile phone.
* **Support Plan (Crucial Step)**: Select the **Basic Support - Free** plan and click **Complete Sign Up**. If you skip this, the account will remain stuck in pending.

#### 3. Perform the "Test" Check (Mandatory 24 Hours Prior)

Do not assume your account is active just because you finished the signup process. Log in and perform these checks 24 hours before the workshop:

* **Log in**: Go to the AWS Management Console (https://console.aws.amazon.com/) and log in as the **Root User** using the email and password you used to register.
* **Test EC2 Access**:
  1. Once logged in, locate the **search bar** at the very top of the console screen.
  2. Type **EC2** in the search bar and click on the first service option named **EC2** (Virtual Servers in the Cloud).
  3. You will be redirected to the EC2 Dashboard.
  4. Verify that you do not see any red or orange warning banners saying *"Your account is currently being verified..."* or *"Account verification pending"*. You should see an active orange **"Launch instance"** button (you do not need to actually launch anything; just verify the button is active and the dashboard displays normally).
* **Test S3 Access**:
  1. Go back to the top search bar, type **S3**, and click on the **S3** service (Scalable Storage in the Cloud).
  2. The page should load your S3 buckets dashboard. Verify that it loads successfully without any account status warning banners.

---

### Troubleshooting for "Stuck" Accounts

If your account is still pending after 24 hours:

* **Check your Email**: Look for any email from AWS Support asking for additional verification (such as an ID or utility bill to resolve fraud checks).
* **Check your Bank SMS / Transactions**: Verify if your bank declined the $1/₹2 test transaction. If declined, go to the AWS Billing Console and update your card details or try a different card.
* **Contact AWS Support**: You can open a support case even if your account is not fully verified yet. Navigate to the AWS Support Center, select **"Account and Billing Support"**, and submit a ticket for quick activation.
  * **AWS Support Link**: AWS Support Console (https://aws.amazon.com/premiumsupport/aws-support-contact-us/)
