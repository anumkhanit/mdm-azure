<h1>📧 Setting Up Company Email with MDM in Microsoft Azure (Intune + Azure AD)</h1>
<p>Learn how to configure Mobile Device Management (MDM) in Microsoft Azure and set up secure company email across devices using Microsoft Intune and Azure Active Directory. 
  
  This step-by-step demo walks you through creating an MDM environment, enrolling devices, enforcing security compliance, and deploying the official organization email profile so employees can access email securely. This guide is great for IT beginners, cybersecurity students, and anyone interested in enterprise cloud management.</p>

<h1>🧠 Overview (Demo + Explanation)</h1>

<p>In this lab, you’ll use Microsoft Intune, Azure Active Directory (Azure AD), and Microsoft 365 (Exchange Online) to configure and deploy a Managed Company Email Profile to devices — including Windows, iOS, macOS, and Android. You’ll also learn how MDM works under the hood and how Azure enforces compliance before granting access to corporate resources.</p>

<h2>What You’ll Learn:</h2>

- How MDM + Intune works in Microsoft Azure
- How to enroll devices into Azure AD & Intune
- How to configure compliance and security policies
- How to create an Email Profile configuration for Exchange
- How to auto-deploy company email to users across devices
- How Conditional Access protects corporate data
- How to troubleshoot enrollment or profile deployment

<h2>Tools + Platforms Used</h2>

- Microsoft Azure Portal
- Azure Active Directory (Entra ID)
- Microsoft Intune
- Microsoft 365 Admin Center
- Exchange Online
- User Devices: iOS, Android, Windows 10/11, macOS

-----

## ☁️ Part 1: Azure & Intune Setup

<h3>📦 Step 1: Verify Licensing Requirements.</h3>

- To use MDM + Intune, you need:

  - Microsoft Intune (included with Microsoft 365 Business Premium)
  - Azure AD Premium P1 (included with Business Premium)

***📌 If you have Microsoft 365 Business Premium, you’re good to go.***

<h3>🖥️ Step 2: Enable Intune MDM Authority</h3>
	
- Go to Azure Portal
- Search: `Intune`
- Navigate to `Tenant Administration` → `MDM Authority`
- Select: `Microsoft Intune`
- Save

***📖 Note: This sets Intune as the main mobile device management platform for your organization.***

<h3>🔐 Step 3: Configure MDM Enrollment Settings</h3>

- Open Intune Admin Center: `https://intune.microsoft.com`
- Go to `Devices` → `Enroll Devices` → `Automatic Enrollment`
- Select:
  - MDM User Scope = All
  - MAM User Scope = All
- Save

***📌 This ensures all Azure AD users can auto-enroll their devices.***

-----

## 📱 Part 2: Device Enrollment

- Intune supports:
    - iOS/iPadOS
    - Android
    - Windows 10/11
    - macOS

***Below is the general process for all devices.***

<h3>🔧 Step 4: Register Device with Azure AD</h3>

- For Windows 10/11:
   - Settings
   - `Accounts` → `Access Work or School`
   - Click `Connect`
   - Sign in with company email
   - Device becomes Azure AD Registered
   - Automatically enrolls into Intune (MDM)

- For iOS/Android:
  - Download Microsoft Intune Company Portal
  - Sign in with company email
  - Follow on-screen device steps
  - Device becomes MDM Managed

***📖 Note: Enrollment allows Azure to push security policies and email setups automatically.***

-----

## ✉️ Part 3: Configure Company Email Profile (Exchange Online)

This is where you create the email profile that automatically deploys to enrolled devices.

<h3>Step 5: Create an Email Profile in Intune</h3>
 - Go to Intune Admin Center
 - Navigate to:
     - `Devices` → `Configuration Profiles` → `Create Profile`

- Select:
  - Platform:
      - Windows 10/11
      - iOS
      - Android
      - macOS
   
  - Profile Type:
  - `Templates` → `Email` (for iOS/Android/macOS)
  - `Settings Catalog` → `Email` (for Windows 10/11)

<h3>Step 6: Configure Email Settings</h3>

- Fill out:

     - Setting -> Email Server = `outlook.office365.com`
     - Account Name -> Company Email
     - Username Attribute -> `{{userPrincipalName}}`
     - Sync Frequency -> Every 15 minutes
     - SSL -> Enabled
     - Authentication -> OAuth2 / Modern Auth
     - Email Type -> Microsoft Exchange
     - Allow User to Change Settings -> Optional

***📌 Use {{userPrincipalName}} so Intune auto-fills the user’s corporate email.***

-----

## 🔒 Part 4: Security & Compliance Policies

This ensures only secure devices can access company email.

<h3>🛡️ Step 7: Create a Compliance Policy</h3>

- Go to: `Intune Admin Center`
- `Devices` → `Compliance Policies` → `Create Policy`
- Choose platform
- Add rules:
	- Require PIN/Passcode
  - Require Encryption
  - Block Jailbroken/Rooted devices
  - Minimum OS version

***📖 Note: Non-compliant devices cannot access email via Conditional Access.***

<h3>🔑 Step 8: Create a Conditional Access Policy</h3>

This protects email access with Zero Trust.
 - Go to `Azure AD (Entra ID)`
 - `Security` → `Conditional Access` → `New Policy`
 - Assign to: `All Users`
 - Cloud Apps: `Office 365 Exchange Online`
 - Grant Access
 - Require:
     - Compliant device
     - MFA
 - Enable policy

***📌 This ensures only secure, Intune-compliant devices receive company email.***

-----

## 📩 Part 5: Deploy Email Profile

<h3>📨 Step 9: Assign the Email Profile to Users/Devices</h3>

- Go back to your `Email Configuration Profile`
- Click `Assignments`
- Choose:
	  - All Users or
    - Specific security groups
- Save

***📖 Deployment begins automatically once the device syncs.***

## 🔄 Step 10: Force Device Sync (Optional)

- Windows:
	•	Settings → Accounts → Access Work or School → Info → Sync

- Intune Portal:
	•	Devices → Select Device → Sync

-----

## 📱 Part 6: User Experience — What Happens on Their Device?

Once policies apply:

On Windows:

Email auto-configures in Outlook Desktop or Mail App.

On iOS/Android:

Intune automatically installs and configures Outlook Mobile with the user’s corporate email.

On macOS:

Profile pushes into System Settings → Profiles, configuring Mail.

No passwords needed. No manual setup. Zero hassle.

-----

<h3>🧠 Behind the Scenes: How It Works</h3>

- Azure AD authenticates the user
- Intune verifies device compliance
- Conditional Access checks risk
- Intune pushes the email profile
- Device syncs Exchange policies
- Outlook automatically loads the mailbox

***This is the foundation of modern MDM.***

-----

## 🧹 Wrap Up

<h3>✅ Today you:</h3>

- Set up Intune and MDM authority
- Enrolled devices into Azure AD/Intune
- Created compliance + security policies
- Configured a company email profile
- Deployed secure work email automatically
- Enabled Conditional Access protections

***This architecture is used in real companies to secure thousands of employee devices.***

-----

## 🛑 When You’re Finished

<h3>To avoid unnecessary licensing or billing:</h3>

- Review assigned Microsoft 365 licenses
- Remove unused test users
- Delete test device records in Intune
- Disable Conditional Access test policies if needed
