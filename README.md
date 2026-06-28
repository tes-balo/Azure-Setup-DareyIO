# Azure-Setup-DareyIO

## 1. Azure Free Tier Account Creation
Account Registration

To begin this project, I created a Microsoft Azure Free Tier account using my Microsoft account.

The registration process involved:

Signing in with a Microsoft account.
Verifying my email address.
Completing phone number verification by entering a one-time verification code.
Adding a valid payment method for identity verification. Although Azure requested a payment card, no charges were incurred for resources that remained within the Free Tier limits.
Accepting the Azure subscription agreement.

After verification was complete, Azure activated my Free Tier subscription, granting access to Azure services and free monthly credits.

<img width="951" height="1199" alt="image" src="https://github.com/user-attachments/assets/2745fb65-bfa4-46e4-911b-f0bd3115bcfd" />

## 2. Azure Portal Navigation
Exploring the Azure Portal

After signing in, I familiarized myself with the Azure Portal interface.

The portal contains several important sections:

Section	Purpose
Home	Overview of Azure resources
Search Bar	Quickly locate Azure services
Resource Groups	Organize Azure resources
Virtual Machines	Manage compute resources
Storage Accounts	Manage cloud storage
Cost Management + Billing	Monitor spending
Microsoft Entra ID	Identity and access management
Cloud Shell	Browser-based CLI environment

The search bar makes navigation much easier by allowing direct access to services without browsing through menus.

Screenshot

Azure Portal Home Page
<img width="951" height="1151" alt="image" src="https://github.com/user-attachments/assets/4fdf6a8d-2db6-406f-aed7-f7e06a4abd2f" />

## 3. Dashboard Customization
Custom Azure Dashboard

To improve productivity, I created a custom Azure Dashboard containing frequently used resources.

The dashboard includes:

Virtual Machine
Resource Group
Subscription
Cost Analysis
Resource Health

Using a custom dashboard allows quick monitoring of important resources without navigating multiple pages.

Screenshot

<img width="962" height="491" alt="image" src="https://github.com/user-attachments/assets/9fab9815-8466-44a9-8516-5448dbc4782b" />
Custom Dashboard

## 4. Identity and Security
Microsoft Entra ID

Microsoft Entra ID (formerly Azure Active Directory) provides identity management for Azure resources.

Using the Microsoft Entra ID portal, I explored:

Users
Groups
Roles
Enterprise Applications

This service controls authentication and authorization across Azure resources.

Role-Based Access Control (RBAC)

Azure RBAC controls who can perform actions on Azure resources.

Common built-in roles include:

Role	Permissions
Owner	Full access including assigning roles
Contributor	Can manage resources but cannot assign permissions
Reader	View-only access

RBAC follows the Principle of Least Privilege by granting users only the permissions they require.

## 5. Multi-Factor Authentication (MFA)
Account Security

To improve account security, I reviewed Microsoft's Multi-Factor Authentication (MFA) options.

MFA requires users to provide an additional verification factor beyond their password before accessing Azure resources.

Benefits include:

Protection against stolen passwords
Improved account security
Reduced risk of unauthorized access
## 6. Azure Regions
Region Selection

<img width="886" height="1027" alt="image" src="https://github.com/user-attachments/assets/a591e903-6591-4de9-9548-d4f60870f10a" />


For this project I selected South Africa North.

Reasons include:

Closest Azure region to Nigeria.
Lower network latency compared to Europe or North America.
Supports Availability Zones.
Suitable for production workloads in West and Southern Africa.


## 7. Cost Management
Cost Analysis

Azure Cost Analysis enables monitoring of cloud spending and resource consumption.

Using Cost Analysis I reviewed:

Current spending
Daily cost trends
Resource costs
Forecasted usage

This helps prevent unexpected cloud expenses.

Budget Alert Configuration

To prevent exceeding Free Tier usage, I configured a budget.

Configuration:

Budget Scope: Subscription
Budget Amount: Based on available Azure credits
Alert Threshold: 75%
Notification: Email alert

This ensures that I receive an alert before approaching the budget limit.

Screenshot:
<img width="951" height="1162" alt="image" src="https://github.com/user-attachments/assets/f57b315b-beec-4a14-88ee-8fc4b728abe5" />
Budget Alert Configuration

## 8. Azure Free Tier Benefits
Free Tier Summary
Feature	Details
Free Credit	$200 for the first 30 days (where applicable)
Free Services	Selected Azure services free for 12 months
Always Free Services	Certain services remain free within usage limits
Cost Monitoring	Available through Cost Management

Using budgets and alerts helps ensure resources remain within the Free Tier limits.

## 9. Troubleshooting
Challenges Encountered
Payment Method Verification

Azure required a valid payment method before activating the subscription.

Solution

A supported payment card was added to complete verification.

## Region Availability

Some VM sizes were unavailable in certain regions.

Solution

I selected an available VM size supported in the South Africa North region.

Resource Deployment Validation

Azure validates configurations before deployment.

Solution

I corrected configuration issues and redeployed successfully.

## Azure Portal Dashboard
My Azure portal showing my active azure subsxription

<img width="908" height="1065" alt="image" src="https://github.com/user-attachments/assets/c66ad7e3-b44e-4705-996d-22ec7cb28be0" />

## Azure Resource Group
Screenshot showing the Azure resource group that I created

<img width="831" height="632" alt="Screenshot 2026-06-01 085944" src="https://github.com/user-attachments/assets/2a7be36a-3475-481c-a154-04f885e08c20" />

## Summary Report
 I chose the South Africa North region for the deployment of my Virtual Machine on Azure, here are the specifications of the machine that I deployed:
 * VM Type: Standard B2ats v2
 * Resource group: 3MTT_DareyIO
 * VM Image: Ubuntu 24.04
 * VM Name: Dareyio
 * VM Region: South Africa North

### The Shared Responsibility Model
The shared responsibility model is a framework that specifies how Cloud providers separate the management and security of Cloud resources between themselves and users of their platforms. 

The Virtual Machine (VM) that I created adheres to the shared responsibility model like this:


|Virtual Machine (IaaS) | Responsibility |
|---------------|------------------------|
|Data | Me |
|Applications inside VM | Me |
|Runtime | Me |
|Operating System | Me |
|Network Architecture | Shared (Me and Microsoft) |
|Physical Infrastructure | Microsoft |
   
