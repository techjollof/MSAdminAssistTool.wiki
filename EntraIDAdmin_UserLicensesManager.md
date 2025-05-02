# EntraIDAdmin - UserLicensesManager

## Perform-MgUserLicenseUpgrade


The `Perform-MgUserLicenseUpgrade` script is designed to **migrate Microsoft 365 users from one license SKU to another**, supporting optional **disabling of specific service plans**, interactive GUI-based SKU selection, and advanced CSV parsing. It uses the Microsoft Graph PowerShell SDK.

---


- Migrate users from one SKU to another.
- Disable selected service plans (e.g., Exchange, Yammer).
- Process single UPNs or bulk users via CSV, or combine csv + UPNs input.
- Interactive license picker using `Out-GridView`.
- Intelligent CSV detection (structured/unstructured).
- Retains existing disabled service plans (optional).
- Full logging to timestamped and persistent log files.


- **Modules Required**:  
  `Microsoft.Graph.Users`, `Microsoft.Graph.Authentication`  
  (Install using: `Install-Module Microsoft.Graph -Scope CurrentUser`)

- **Authentication**:  
  You must be connected via `Connect-MgGraph` before running the script.

- **Permissions Needed**:
  - `User.Read.All`
  - `User.ReadWrite.All`
  - `Directory.Read.All`
  - `Directory.AccessAsUser.All`




| **Parameter**                | **Type**       | **Required** | **Description**                                                                |
| ---------------------------- | -------------- | ------------ | ------------------------------------------------------------------------------ |
| [`-UserIds`](#userids)        | `string[]`     | ✅           | UPN(s) or path(s) to CSV file(s) containing user identifiers. It also takes direct userIds like "user@contoso.dev", "user1@contoso.dev", or a mixture of CSV file and direct UPNs.              |
| [`-LicenseToRemove`](#licensetoremove) | `string`       | ✅*          | SKU part number to remove (e.g., `SPE_E3`).                                    |
| [`-LicenseToAdd`](#licensetoadd)        | `string`       | ✅*          | SKU part number to assign (e.g., `SPE_E5`).                                    |
| [`-DisabledPlans`](#disabledplans)       | `string[]`     | ❌           | Array of service plan GUIDs to disable in the new license.                     |
| [`-SelectLicense`](#SelectLicense)       | `switch`       | ❌           | Enables interactive selection of licenses using GUI.                           |
| [`-SelectDisabledPlans`](#SelectDisabledPlans)        | `switch`       | ❌           | Launch GUI to select which service plans to disable.                           |
| [`-KeepExistingPlanState`](#keepexistingplanstate) | `switch`       | ❌           | Retain user’s existing disabled plan settings, if compatible with new SKU.     |

> ⚠️ `LicenseToRemove` and `LicenseToAdd` are **not required** when `-SelectLicense` is used.



```csv
UserPrincipalName,Department
alice@contoso.dev,Sales
bob@contoso.dev,IT
```


```csv
alice@contoso.dev
bob@contoso.dev
```


UPN(s) or path(s) to CSV file(s) containing user identifiers. It also takes direct userIds like "user@contoso.dev", "user1@contoso.dev", or a mixture of CSV file and direct UPNs.

> The script auto-detects whether the file is structured or not and intelligently selects the most likely user identifier column.



```powershell
Perform-MgUserLicenseUpgrade -UserIds "alice@contoso.dev" -LicenseToRemove "SPE_E3" -LicenseToAdd "SPE_E5"
```


```powershell
Perform-MgUserLicenseUpgrade -UserIds "alice@contoso.dev","admam@contoso.dev" -LicenseToRemove "SPE_E3" -LicenseToAdd "SPE_E5"
```

```powershell
Perform-MgUserLicenseUpgrade -UserIds "alice@contoso.dev","admam@contoso.dev", "c:\temp\licenseUpgrade.csv" -LicenseToRemove "SPE_E3" -LicenseToAdd "SPE_E5"
```

```powershell
Perform-MgUserLicenseUpgrade -UserIds "alice@contoso.dev","c:\temp\licenseUpgrade.csv" -LicenseToRemove "SPE_E3" -LicenseToAdd "SPE_E5"
```


```powershell
Perform-MgUserLicenseUpgrade -UserIds ".\users.csv" -LicenseToRemove "SPE_E3" -LicenseToAdd "SPE_E5"
```


```powershell
Perform-MgUserLicenseUpgrade -UserIds ".\users.csv" -SelectLicense
```


```powershell
Perform-MgUserLicenseUpgrade -UserIds "alice@contoso.dev" -LicenseToRemove "SPE_E3" -LicenseToAdd "SPE_E5" -DisabledPlans "e95bec33-7c88-4a70-8e19-b10bd9d0c05b"
```


```powershell
Perform-MgUserLicenseUpgrade -UserIds ".\users.csv" -SelectLicense -SelectDisabledPlans -KeepExistingPlanState
```


- Log files are stored under:  
  `.\Logs\LicenseUpgrade_yyyy-MM-dd.log`  
  and  
  `.\LicenseChange.log`

- Message types:
  - `INFO`: General operations
  - `WARNING`: Partial user-specific issues
  - `ERROR`: Failures and exceptions
  - `DRYRUN`: Simulated output when `ShouldProcess` not confirmed


1. **Validate parameters and modules.**
2. **Read and process user list from UPN or CSV file.**
3. **Fetch available subscribed SKUs.**
4. **Pick or match SKUs (interactive or direct).**
5. **Determine disabled service plans.**
6. **Validate users and collect current license info.**
7. **Perform license removal, followed by assignment.**
8. **Log each step with status.**


- GUI components (`Out-GridView`) are not supported in non-interactive sessions (e.g., scheduled tasks).
- Service plan disabling relies on exact `ServicePlanId` or `ServicePlanName`.
- Users must already exist in Microsoft 365 and have valid UPNs.


| Test Case                      | Expected Result                          |
| ------------------------------ | ---------------------------------------- |
| Valid single UPN               | License updated, log entry created       |
| Invalid CSV                    | Warning logged, skips that file          |
| Empty `DisabledPlans`          | License applied with all plans enabled   |
| Duplicate users in input       | Deduplicated before processing           |
| Invalid `LicenseToAdd` SKU     | Error logged, no change made             |
| Interactive mode + plan picker | Correct plans disabled per GUI selection |



- **Type**: `string[]`
- **Description**: Accepts a single UPN (user principal name) or a path to a CSV file containing user identifiers (UPNs). Multiple UPNs can be passed as an array.
- **Valid Values**: A single UPN, a list of UPNs, or the path to a CSV file containing UPNs.
- **Example**:
  - `"alice@contoso.dev"`
  - `".\users.csv"`


- **Type**: `string`
- **Description**: Specifies the SKU part number of the license to be removed from the user(s).
- **Valid Values**: Any valid Microsoft 365 license part number, such as:
  - `SPE_E3` (Microsoft 365 Business Standard)
  - `SPE_E5` (Microsoft 365 Business Premium)
- **Example**: `"SPE_E3"`


- **Type**: `string`
- **Description**: Specifies the SKU part number of the new license to be assigned to the user(s).
- **Valid Values**: Any valid Microsoft 365 license part number, such as:
  - `SPE_E5`
  - `SPE_F3`
- **Example**: `"SPE_E5"`


- **Type**: `string[]`
- **Description**: Optional. Specifies an array of service plan GUIDs that should be disabled in the new license.
- **Valid Values**: Array of valid GUIDs representing service plans, e.g., Exchange, Yammer, etc. These GUIDs can be fetched using Microsoft Graph or other means.
- **Example**: `("e95bec33-7c88-4a70-8e19-b10bd9d0c05b")`


- **Type**: `switch`
- **Description**: Enables interactive license selection through a graphical user interface (GUI) via `Out-GridView`.
- **Valid Values**: `$true` or `$false` (default is `$false`).
- **Example**: `-SelectLicense`


- **Type**: `switch`
- **Description**: If set, it allows for the selection of specific service plans to disable during license assignment through a GUI.
- **Valid Values**: `$true` or `$false` (default is `$false`).
- **Example**: `-SelectDisabledPlans`


- **Type**: `switch`
- **Description**: When set to `$true`, the script will retain the user’s existing disabled plans when assigning the new license. This allows you to preserve the state of already disabled service plans, preventing the need to disable them again.
- **Valid Values**: `$true` or `$false` (default is `$false`).
- **Example**: `-KeepExistingPlanState`

## 📘 Microsoft 365 User Provisioning


This PowerShell script provisions Microsoft 365 user accounts using the Microsoft Graph API. It supports CSV-based batch user creation, password generation, license assignment, service plan disabling, validation, logging, and export of detailed operation results.


- **Environment**: Microsoft 365 (Entra ID/Azure AD)
- **Admins**: IT administrators automating user onboarding
- **Functionality**:
  - Bulk user creation
  - License assignment (manual or prompt)
  - Disable specific service plans
  - Password generation or static assignment
  - Retry logic for throttling
  - Detailed logging and export


| Requirement | Details |
|-||
| Modules     | `Microsoft.Graph.Users`, `Microsoft.Graph.Identity.DirectoryManagement`, `Microsoft.Graph.Licensing` |
| Permissions | `User.ReadWrite.All`, `Directory.ReadWrite.All`, `Organization.Read.All` |
| Graph API   | Endpoint used: `https://graph.microsoft.com/v1.0/users` |
| Auth Method | Use `Connect-MgGraph` before execution |
| PowerShell  | Version 5.1+ or PowerShell Core 7+ |



| Parameter                 | Description                                    |
|--||
| `-Password`              | Assign a static password to all users         |
| `-AutoGeneratePassword`  | Automatically generates a password            |
| `-AutoPasswordLength`    | Length of the auto-generated password (10–20) |
| `-SamePasswordForAll`    | Reuse the same generated password             |
| `-ForcePasswordChange`   | User must change password at first login      |


| Parameter              | Description                                          |
|||
| `-UserIdsCsv`     | Required. Path to CSV containing user information   |
| `-ResultExportFilePath`| Optional. Path to export result files               |


| Parameter                         | Description                                               |
|-|--|
| `-AssignedLicenses`           | Assign license(s) directly using SKU ID or part number   |
| `-SelectLicenses`  | GUI prompt to select license(s)                          |
| `-DisablePlans`           | Disable specific plans in assigned licenses              |
| `-SelectDisabledPlans`  | GUI prompt to select plans to disable                    |


| Parameter        | Description                               |
||-|
| `-LogFilePath`   | Optional. Custom path for log file        |


```csv
UserPrincipalName,DisplayName,MailNickname,GivenName,Surname
john.doe@contoso.com,John Doe,john.doe,John,Doe
```

- **Required Columns**: `UserPrincipalName`, `DisplayName`, `MailNickname`
- **Optional**: `GivenName`, `Surname` (used to auto-fill missing data)


```mermaid
flowchart TB
    A[Start Script] --> B[Validate Parameters]
    B --> C[Import and Validate CSV]
    C --> D[Auto-fill Missing Values]
    D --> E{Valid Users?}
    E -- No --> F[Export Validation Results & Exit]
    E -- Yes --> G{Check if License is Defined}
    G -- No License Defined --> J[Create Users via Graph API]
    G -- License Defined --> H{Check if License Exists}
    H -- License Does not Exist --> J
    H -- License Exists --> I[Handle Plan Disabling]
    J --> N
    I --> K{Plans to Disable?}
    K -- Plans to Disable Selected --> L[Disable Selected Plans]
    K -- No Plans to Disable --> J
    L --> J
    J --> M[Assign Licenses if Applicable]
    M --> N[Export Creation Results]
    N --> O[End Script]

    classDef startEnd fill:#5e4b8b,stroke:#333,stroke-width:2px,color:#fff;
    classDef process fill:#4a90e2,stroke:#333,stroke-width:2px,color:#fff;
    classDef decision fill:#f39c12,stroke:#333,stroke-width:2px,color:#fff;
    classDef action fill:#00bfae,stroke:#333,stroke-width:2px,color:#fff;
    
    class A,F,O startEnd;
    class B,C,D process;
    class E,G,H,I,K decision;
    class J,L,M,N action;

```


Missing `DisplayName` or `MailNickname` values are auto-generated using:

- `GivenName + Surname` → DisplayName
- `DisplayName` → MailNickname
- `UserPrincipalName` (prefix) → MailNickname (fallback)

Each user is marked as `Valid` or `Invalid` for tracking in the export.



```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv ".\Users.csv" -Password "SecureP@ssw0rd" `
    -AssignedLicenses "ENTERPRISEPACK" -ResultExportFilePath ".\results.csv"
```

This example uses a static password for all users and directly assigns the `ENTERPRISEPACK` license.


```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv ".\users.csv" -AutoGeneratePassword `
    -SelectLicenses -SelectDisabledPlans -SamePasswordForAll
```

This example automatically generates passwords, prompts the user for license and plan choices, and applies the same password to all users.


```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv "C:\Users.csv" -AutoGeneratePassword
```

This example auto-generates unique passwords for each user. But no license is assigned


```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv "C:\Users.csv" -AssignedLicenses "ENTERPRISEPACK" -DisablePlans "EXCHANGE_S_ENTERPRISE"
```

This example assigns the `ENTERPRISEPACK` license and disables the Exchange Online service plan.


```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv "C:\Users.csv" -SelectLicenses -SelectDisabledPlans
```

This example opens an interactive prompt for the user to select license SKUs and disable specific plans.


```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv "C:\Users.csv" -AutoGeneratePassword -SamePasswordForAll
```

This example generates a single password and applies it to all users.


- **Log File**: `UserCreationLogInf_YYYYMMDD.log`
- **Validation CSV**: `Detailed_ProcessUser-YYYY_MM_dd_HH.csv`
- **Created Users Report**: `CreatedUserAccountInfo-YYYY_MM_dd_HH.csv`

Each file includes timestamping and safe file naming to prevent overwrites.


| Scenario               | Handled By        | Action Taken            |
||-|--|
| HTTP 429 (Throttling) | `Invoke-WithRetry`| Wait and retry 3 times   |
| HTTP 509 (Bandwidth)  | `Invoke-WithRetry`| Same as above           |
| Other API Errors      | Logged, not retried unless recoverable |


```mermaid
graph TD
    Admin[Admin Workstation] -->|Runs Script| PS[PowerShell Host]
    PS -->|Connect-MgGraph| GraphAPI[Microsoft Graph API]
    GraphAPI -->|Create User| M365[Microsoft 365 Directory]
    GraphAPI -->|Assign License| Lic[License Engine]
    PS -->|Reads CSV| CSV[User CSV File]
    PS -->|Exports| Log[Log/Results CSV]
```



- **Type**: string  
- **Description**: Specifies the path to the CSV file containing the user data. The CSV must include at least UserPrincipalName, DisplayName, and MailNickname.  
- **Valid Values**: Path to CSV file  
- **Example**: `C:\path\to\userlist.csv`


- **Type**: string  
- **Description**: Specifies the directory and base filename where the result of the user creation will be exported. The file will be saved as filename-YYYYMMDD-HH.csv.  
- **Valid Values**: Path to export file  
- **Example**: `C:\path\to\results\user_creation.csv`


- **Type**: string[]  
- **Description**: Specifies the license SKU(s) to be directly assigned to the user(s). You must specify these SKUs (e.g., ENTERPRISEPACK for Office 365). This is mutually exclusive with `-SelectLicenses`.  
- **Valid Values**: License SKU values  
- **Example**: `ENTERPRISEPACK, E3, M365_BUSINESS_PREMIUM`


- **Type**: switch  
- **Description**: When enabled, the script will prompt the user to select a license SKU from a list of available SKUs. This is mutually exclusive with `-AssignedLicenses`.  
- **Valid Values**: No values; enables prompt  
- **Example**: (No value required)


- **Type**: string[]  
- **Description**: A list of service plans to be disabled for the assigned licenses. It is mutually exclusive with `-SelectDisabledPlans`.  
- **Valid Values**: Service plan names  
- **Example**: `POWERAPPS_STANDARD, EXCHANGE_SDK`


- **Type**: switch  
- **Description**: When enabled, the script will prompt the user to select service plans to disable. It is mutually exclusive with `-DisablePlans`.  
- **Valid Values**: No values; enables prompt  
- **Example**: (No value required)


- **Type**: string  
- **Description**: Specifies a manually defined password for all users. If not defined, the script will generate a password if `-AutoGeneratePassword` is used.  
- **Valid Values**: Any valid password string  
- **Example**: `MySecurePass123`


- **Type**: switch  
- **Description**: When enabled, the script will auto-generate passwords for users. Mutually exclusive with `-Password`.  
- **Valid Values**: No values; auto-generates password  
- **Example**: (No value required)


- **Type**: int  
- **Description**: Specifies the length of the generated password when `-AutoGeneratePassword` is enabled. Default is 12.  
- **Valid Values**: Integer between 10 and 20  
- **Example**: `16`


- **Type**: switch  
- **Description**: When enabled, all users will receive the same generated password. It works only when `-AutoGeneratePassword` is enabled.  
- **Valid Values**: No values; uses a common password for all users  
- **Example**: (No value required)


- **Type**: bool  
- **Description**: Specifies whether to force users to change their password upon first login. Default is true.  
- **Valid Values**: True or False  
- **Example**: `True`


- **Type**: string  
- **Description**: Specifies the path where the log file will be saved. If not provided, the default log file will be created in the script directory.  
- **Valid Values**: Path to log file  
- **Example**: `C:\path\to\log\user_creation_log.log`


- Store credentials securely using a credential vault.
- Avoid hardcoding passwords—prefer `-AutoGeneratePassword`.
- Assign only necessary licenses and disable unused plans.
- Use granular Graph API permissions with least privilege.


- Test with a few users before bulk import.
- Combine with scheduled automation for daily/weekly onboarding.
- Review logs regularly for patterns of API throttling.


- [Microsoft Graph API Reference – Users](https://learn.microsoft.com/en-us/graph/api/resources/user)
- [Graph PowerShell SDK Docs](https://learn.microsoft.com/en-us/powershell/microsoftgraph/overview)
- [License Plans and SKUs](https://learn.microsoft.com/en-us/azure/active-directory/enterprise-users/licensing-service-plan-reference)

## Provisioning and License Management Summary


- [📘 Synopsis](#-synopsis)
- [🧩 Available Scripts](#-available-scripts)
  - [📦 `About Perform-MgUserLicenseUpgrade.ps1`](#-about-perform-mguserlicenseupgradeps1)
    - [📝 Overview](#-overview)
    - [🚀 Key Features](#-key-features)
    - [📌 Parameters](#-parameters)
    - [💡 Usage Examples](#-usage-examples)
  - [👥 `Provision-MgUserAccount.ps1`](#-provision-mguseraccountps1)
    - [📄 Overview](#-overview-1)
    - [🚀 Key Features](#-key-features-1)
    - [📌 Parameters](#-parameters-1)
    - [💡 Usage Examples](#-usage-examples-1)
- [📂 CSV File Formats](#-csv-file-formats)
- [📁 Output & Logging](#-output--logging)
- [🔐 Prerequisites & Permissions](#-prerequisites--permissions)
  - [🧰 Required Modules](#-required-modules)
  - [🔑 Authentication](#-authentication)
  - [📋 Required Graph Permissions](#-required-graph-permissions)
- [🔒 Security Best Practices](#-security-best-practices)
- [📚 References](#-references)


This repository provides **PowerShell-based automation tools** for managing Microsoft 365 users using the **Microsoft Graph API**. The toolkit includes two feature-rich scripts designed to streamline **user provisioning** and **license management** for both small-scale and enterprise environments.


1. **`Perform-MgUserLicenseUpgrade.ps1`** – Automates Microsoft 365 **license migrations**, with optional service plan adjustments, interactive selection, and bulk CSV support.

2. **`Provision-MgUserAccount.ps1`** – Creates **new user accounts** with optional license assignment, automated password generation, and full lifecycle logging.



This script simplifies **license SKU transitions** (e.g., migrating users from E3 to E5), with optional service plan toggling. It supports both **interactive** and **CSV-based** user selection and offers **logging and plan preservation** capabilities for enterprise-grade compliance.


- Seamlessly migrate users between license SKUs (e.g., `SPE_E3 → SPE_E5`)
- Disable specific **service plans** (e.g., Exchange, Yammer)
- Supports **single UPNs** or **bulk CSV inputs**
- **Interactive license and plan selection** via `Out-GridView`
- Option to **retain existing disabled service plans**
- **Detailed logging** and exportable result summaries


| Parameter                   | Description |
|-|-|
| `-UserIds`                 | One or more UPNs or path(s) to CSV file(s) containing users |
| `-LicenseToRemove`         | License SKU ID to remove (e.g., `SPE_E3`) |
| `-LicenseToAdd`            | License SKU ID to assign (e.g., `SPE_E5`) |
| `-DisabledPlans`           | List of service plan GUIDs to disable |
| `-SelectLicenses`          | Launches an interactive license selector |
| `-SelectDisabledPlans`     | Launches an interactive plan selection UI |
| `-KeepExistingPlanState`   | Preserves currently disabled service plans |



Migrate a single user from E3 to E5 by specifying both licenses.

```powershell
Perform-MgUserLicenseUpgrade -UserIds "user@contoso.com" -LicenseToRemove "SPE_E3" -LicenseToAdd "SPE_E5"
```

> Ideal for testing or handling specific user upgrades manually.


 Migrates all users listed in `users.csv`, removes their E3 license, assigns E5, and disables specified service plans (using GUIDs).

```powershell
Perform-MgUserLicenseUpgrade -UserIds "users.csv" -LicenseToRemove "SPE_E3" -LicenseToAdd "SPE_E5" -DisabledPlans "e95bec33-7c88..."
```

> Perfect for migrating departments or batches of users while selectively disabling unused services like Yammer or Stream.


 Load users from a CSV and choose licenses and service plans via a GUI (`Out-GridView`).

```powershell
Perform-MgUserLicenseUpgrade -UserIds "users.csv" -SelectLicenses -SelectDisabledPlans
```

> Best when you're unsure of exact SKU IDs or plan GUIDs — reduces chances of error.


 Process a mix of direct UPNs and one or more CSV files.

```powershell
Perform-MgUserLicenseUpgrade -UserIds "user1@contoso.com", "user2@contoso.com", ".\more_users.csv" -LicenseToRemove "SPE_E3" -LicenseToAdd "SPE_E5"
```

> Lets you handle ad-hoc migrations without preprocessing data into a single CSV file.


 Use both manual UPNs and a CSV list with interactive license and plan selection.

```powershell
Perform-MgUserLicenseUpgrade -UserIds "user@contoso.com", ".\departments\sales.csv" -SelectLicenses -SelectDisabledPlans
```

> A flexible option when some users need manual review while others are listed in CSVs.


 Migrate licenses while keeping current disabled service plans untouched.

```powershell
Perform-MgUserLicenseUpgrade -UserIds ".\all_users.csv" -LicenseToRemove "SPE_E3" -LicenseToAdd "SPE_E5" -KeepExistingPlanState
```

> Maintains user-specific plan customizations (like disabled Teams or Yammer) through license changes.

📄 **More Details**: [Perform-MgUserLicenseUpgrade.md](./Perform-MgUserLicenseUpgrade.md)



Automates the creation of new Microsoft 365 user accounts, including **password setup**, **license assignment**, and **plan configuration**, with full **CSV-based or interactive support**. Designed for high-volume onboarding and consistent policy application.


- Bulk user creation via **CSV import**
- **Password generation** (static or dynamic)
- Assign licenses via **parameters or interactive UI**
- Disable specific service plans as needed
- Supports **input validation**, logging, and export
- Auto-fills missing fields (e.g., `DisplayName`, `MailNickname`) if only `UserPrincipalName` is provided


| Parameter                | Description |
|--|-|
| `-UserIdsCsv`           | Path to CSV file containing user data |
| `-Password`             | Optional static password for all users |
| `-AutoGeneratePassword` | Enables dynamic password generation |
| `-AutoPasswordLength`   | Length for auto-generated passwords (10–20 chars) |
| `-SamePasswordForAll`   | Apply one generated password to all users |
| `-ForcePasswordChange`  | Forces password change on first login |
| `-AssignedLicense`      | License SKUs to assign directly |
| `-SelectLicenses`       | Opens license picker GUI |
| `-DisablePlans`         | GUIDs of service plans to disable |
| `-SelectDisabledPlans`  | Opens interactive service plan picker |
| `-ResultExportFilePath` | Path to export success/failure report |
| `-LogFilePath`          | Path to store execution logs |



 Creates users from a CSV with automatically generated passwords.

```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv "users.csv" -AutoGeneratePassword
```

> Useful for secure onboarding without handling passwords manually.


 Assigns a license during user creation.

```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv "users.csv" -AssignedLicense "ENTERPRISEPACK"
```

> When license assignment is mandatory during user setup (e.g., E1, E3).


 Select license SKUs and plans interactively while importing from CSV.

```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv "users.csv" -SelectLicenses -SelectDisabledPlans
```

> Enables visual selection without needing to know SKU or plan IDs.


 Provision users from a CSV that only includes UPNs. Other fields like `DisplayName` and `MailNickname` will be auto-filled.

```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv ".\minimal_users.csv" -AutoGeneratePassword
```

> Reduces complexity when only usernames are available. Great for quick trials or onboarding from minimal data exports.


 Complete setup: generate passwords, select licenses, select disabled plans, and export results to a report file.

```powershell
.\Provision-MgUserAccount.ps1 -UserIdsCsv ".\full_users.csv" `
    -AutoGeneratePassword -AutoPasswordLength 14 -SamePasswordForAll `
    -SelectLicenses -SelectDisabledPlans `
    -ResultExportFilePath ".\reports\Q3_onboarding.csv"
```

> End-to-end onboarding scenario with custom report path and all options enabled.

📄 **Full details**: [Provision-MgUserAccount.md](./Provision-MgUserAccount.md)



```csv
UserPrincipalName,DisplayName,MailNickname,GivenName,Surname
user1@contoso.com,User One,user1,User,One
```


```csv
UserPrincipalName
user1@contoso.com
user2@contoso.com
```


Both scripts automatically generate:

- **Timestamped log files**  
- **Exportable result summaries** (CSV)  
- **Detailed error tracking**  

> Logs are saved to the script directory by default unless a custom path is provided.



```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
```


```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All", "Directory.ReadWrite.All"
```


- `User.ReadWrite.All`
- `Directory.ReadWrite.All`


- Use **least-privilege accounts** for execution
- Avoid storing or hardcoding passwords
- Secure CSVs and logs with appropriate access controls
- Always test in a **non-production environment** first


- [📖 Microsoft Graph API Docs](https://learn.microsoft.com/en-us/graph/)
- [📘 Microsoft Graph PowerShell SDK](https://learn.microsoft.com/en-us/powershell/microsoftgraph/)
- [📋 Microsoft 365 Licensing Guide](https://learn.microsoft.com/en-us/microsoft-365/)

