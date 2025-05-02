# EntraIDAdmin - PasswordExpiryNotifier

## Advanced Technical Documentation


1. [Overview](#overview)
2. [System Architecture](#system-architecture)
3. [Detailed Component Design](#detailed-component-design)
4. [Implementation Details](#implementation-details)
5. [Configuration Requirements](#configuration-requirements)
6. [Security Considerations](#security-considerations)
7. [Error Handling and Logging](#error-handling-and-logging)
8. [Performance Considerations](#performance-considerations)
9. [Deployment Instructions](#deployment-instructions)
10. [Maintenance and Monitoring](#maintenance-and-monitoring)


The Password Expiry Notification System is a PowerShell-based solution designed to proactively alert users about their upcoming password expirations in Microsoft Entra ID (formerly Azure AD). By automating this process, organizations can reduce helpdesk tickets, enhance security, and improve user experience.

This system leverages Microsoft Graph API to retrieve password expiration details and delivers customized email notifications using Graph API or SMTP. It supports multiple authentication methods, including client secrets and certificate-based authentication, ensuring secure and flexible deployment.

The Password Expiry Notification System is a PowerShell-based solution designed to:

- Monitor user password expiration dates in Microsoft Entra ID (formerly Azure AD)
- Send proactive email notifications to users whose passwords are nearing expiration
- Support multiple authentication methods for Microsoft Graph API access
- Provide flexible email delivery options (Graph API or SMTP)
- Maintain comprehensive logging and error handling

Key features include:

- Multi-method authentication fallback system
- Dynamic batch processing for efficient user processing
- Configurable notification thresholds and content
- Log rotation and retention management
- Support for both certificate-based and secret-based authentication



1. **Authentication Module**
   - Handles connection to Microsoft Graph using multiple authentication methods
   - Implements fallback mechanism for authentication failures

2. **User Processing Engine**
   - Retrieves user data from Microsoft Entra ID
   - Filters users based on password policies and expiration criteria
   - Calculates remaining days until password expiration

3. **Notification System**
   - Generates personalized email content from templates
   - Supports multiple delivery methods (Graph API and SMTP)
   - Implements retry logic for failed deliveries

4. **Logging Framework**
   - Provides configurable log rotation
   - Supports multiple log levels (INFO, WARNING, ERROR)
   - Includes detailed error context for troubleshooting


1. System loads configuration from JSON file
2. Establishes connection to Microsoft Graph using preferred authentication method
3. Retrieves all users and their password policies
4. Filters users based on expiration criteria
5. For each qualifying user:
   - Generates personalized email content
   - Delivers notification via configured method
   - Logs results
6. Performs cleanup and disconnection




- **Purpose**: Establishes connection to Microsoft Graph with multiple authentication options
- **Supported Methods**:
  - Client Secret
  - Certificate Thumbprint
  - Certificate Subject Name
  - PFX Certificate File
- **Fallback Mechanism**: Automatically attempts alternative methods if primary fails
- **Security**: Ensures proper credential handling and secure string conversion


- **Purpose**: Obtains access token for Graph API operations
- **JWT Implementation**: Generates signed JWT tokens for certificate authentication
- **Token Management**: Handles token expiration and renewal



- Retrieves all users with essential properties:

  ```powershell
  Get-MgUser -All -Property DisplayName, PasswordPolicies, UserPrincipalName, LastPasswordChangeDateTime
  ```

- Filters users based on:
  - Domain-specific password policies
  - Password expiration status
  - Non-expired passwords


- Computes remaining days until expiration:

  ```powershell
  $daysUntilExpiration = $policyHashTable[$userDomain] - ($today - $_.LastPasswordChangeDateTime).Days
  ```

- Calculates exact expiration date for notifications



- Uses HTML templates with placeholder replacement
- Extracts subject from template content
- Supports dynamic content insertion (username, days remaining)


1. **Microsoft Graph API**
   - Uses `SendMail` API endpoint
   - Implements proper message construction with headers
   - Includes fallback to PowerShell cmdlet if REST fails

2. **SMTP Configuration**
   - Supports both authenticated and relay scenarios
   - Configurable ports and security options



- **Features**:
  - Automatic log rotation based on size
  - Configurable retention policy
  - Detailed error context (including line numbers)
  - Multi-level logging (INFO, WARNING, ERROR)
- **Implementation**:
  - Uses timestamped entries
  - Maintains consistent formatting
  - Handles large volumes efficiently




```powershell
function Get-UserPasswordPolicyConfig {
    param (
        [Parameter(Mandatory)] 
        $UserInfo
    )
    return $UserInfo.PasswordPolicies -match "None"
}
```

- **Purpose**: Checks if user has no password policy
- **Input**: User object from Graph API
- **Output**: Boolean indicating policy status


```powershell
function Get-LastPasswordChangeDateTime {
    param (
        $UserInfo
    )
    if ($UserInfo.LastPasswordChangeDateTime) {
        return $UserInfo.LastPasswordChangeDateTime
    }
    else {
        Write-Host "No time stamp for the $($UserInfo.UserPrincipalName)"
    }
}
```

- **Purpose**: Safely retrieves password change timestamp
- **Error Handling**: Gracefully handles missing data


```powershell
function Get-EmailContent {
    param (
        [string]$EmailBodyPath,
        [string]$UserDisplayName,
        [int]$RemainingDays
    )
    # Implementation...
}
```

- **Template Processing**: Replaces placeholders with user-specific data
- **Validation**: Verifies template file existence
- **Output**: Structured object with subject and body


1. **Configuration Validation**
   - Checks required files exist
   - Validates authentication method selection
   - Verifies SMTP configuration

2. **Authentication Setup**
   - Attempts multiple auth methods in sequence
   - Falls back to alternative methods on failure
   - Retrieves necessary tokens

3. **User Processing**
   - Retrieves all users with necessary properties
   - Filters based on domain policies and expiration
   - Calculates expiration metrics

4. **Notification Delivery**
   - Processes users in optimized batches
   - Generates personalized content
   - Delivers via selected method
   - Logs all operations

5. **Cleanup**
   - Disconnects Graph sessions
   - Finalizes logs



Required settings:

```powershell
$Config = @{
    # Graph API Authentication
    TenantID = "your-tenant-id"
    ClientID = "your-client-id"
    GraphAuthMethod = "ClientAppSecret" # or "CertThumbprint", "CertSubject", "PfxCertFile"
    
    # Method-specific settings
    ClientSecret = "for-client-secret-method"
    CertThumbprint = "for-cert-thumbprint"
    CertSubject = "for-cert-subject"
    PfxCertFilePath = "path\to\cert.pfx"
    PfxCertPassword = "cert-password"
    
    # Email Settings
    SMTPServiceType = "MSgraphAPI" # or "LegacySMTPAuth", "SMTPRelay"
    MailSender = "sender@domain.com"
    
    # SMTP-specific settings
    SMTPServer = "smtp.server.com"
    SMTPPort = 587
    SMTPUsername = "optional"
    SMTPPassword = "optional"
}
```


Requirements:

- HTML format
- Should contain placeholders:
  - `[User's Name]`
  - `[RemainingDaysUntilExpiration]`
- Should include subject in `<h2>` tags


1. **Credential Handling**
   - Client secrets are converted to secure strings
   - Certificate private keys are protected
   - No credentials are logged

2. **Authentication**
   - Supports most secure methods (certificates preferred)
   - Implements proper token management

3. **Data Protection**
   - Minimizes data retention
   - Secures log files

4. **Transport Security**
   - Enforces TLS for SMTP
   - Uses HTTPS for Graph API



- Try/catch blocks for all major operations
- Fallback mechanisms for critical functions
- Graceful degradation where possible


- Automatic log rotation (3MB default)
- Backup log retention (2 files default)
- Detailed error context including:
  - Timestamps
  - Error levels
  - Line numbers for errors
  - Full error messages


- Failed email attempts are logged
- System continues processing other users
- No retry logic (to prevent spamming)



- Dynamic batch sizing based on user count
- Small batches (5) for few users
- Larger batches (up to 50) for many users
- Balances memory usage and performance


- Uses selective property retrieval from Graph:

  ```powershell
  Get-MgUser -All -Property DisplayName, PasswordPolicies, UserPrincipalName, LastPasswordChangeDateTime
  ```

- Minimizes data transfer


- Processes users in batches
- Clears intermediate variables
- Disposes of objects properly



- PowerShell 5.1 or later
- Microsoft Graph PowerShell module
- Required permissions:
  - User.Read.All (for user enumeration)
  - Mail.Send (for Graph API email)
  - 


1. Create deployment directory
2. Copy script files:
   - Main PowerShell script
   - Config.ps1
   - PasswordExpiryEmailTemplate.html
3. Modify configuration file with your settings
4. Test with small user subset


- Recommended to run weekly
- Can be scheduled via Task Scheduler
- Consider timezone differences for notifications



- Monitor log files for errors
- Verify successful runs
- Check authentication token expiration


- Review Microsoft Graph API changes
- Update PowerShell modules regularly
- Test after any configuration changes


| Issue | Possible Cause | Solution |
|-------|---------------|----------|
| Authentication failures | Expired credentials | Update configuration |
| Missing users | Insufficient permissions | Grant User.Read.All |
| Email delivery failures | SMTP configuration | Verify server settings |
| Template errors | Missing placeholders | Check HTML template |



- Determines if user has password policy set to "None"


- Retrieves password change timestamp with null checking


- Comprehensive logging with rotation and retention


- Multi-method Graph authentication connector


- Handles token acquisition with JWT support


- Generates personalized email from template


- Delivers email via Graph API with fallback


- SMTP delivery with multiple configuration options

## Configuration for Email Service & MS Graph Authentication


This configuration file is used to set up the email service for sending emails via Microsoft Graph API or SMTP. It allows for multiple authentication methods to access the Microsoft Graph API and configure SMTP settings.

---


Configuration for email service to authenticate and authorize with Microsoft Graph API.


- **Description**: Azure AD Tenant ID required for Microsoft Graph authentication.
- **Usage**: This is the unique identifier for your Azure Active Directory instance. It is essential for all authentication methods.
- **Example**: `"TenantID": "your-tenant-id"`


- **Description**: Client ID (App ID) for the registered Azure AD app.
- **Usage**: The Client ID identifies the application registered in Azure Active Directory that will interact with Microsoft Graph API.
- **Example**: `"ClientId": "your-client-id"`


- **Description**: Client secret key generated for your Azure AD app (required if using `ClientAppSecret` authentication).
- **Usage**: This is a confidential value used along with the `ClientId` to authenticate the application with Microsoft Graph. It should be kept secure.
- **Example**: `"ClientSecret": "your-client-secret"`


- **Description**: Certificate thumbprint for authentication via certificate (required for `CertThumbprint` method).
- **Usage**: A thumbprint is a unique identifier for a certificate, used for certificate-based authentication. This is typically used in environments where certificates are more secure than secrets.
- **Example**: `"CertThumbprint": "ABC1234567890"`


- **Description**: Subject name of the certificate for authentication (required for `CertSubject` method).
- **Usage**: This is the subject of the certificate you wish to use for authentication. It helps locate the correct certificate in the certificate store.
- **Example**: `"CertSubject": "CN=your-cert-name"`


- **Description**: Path to the PFX certificate file for authentication (required for `PfxCertFile` method).
- **Usage**: Specifies the location of the PFX certificate file used for authentication. This file contains both the public and private keys required for authentication.
- **Example**: `"PfxCertFilePath": "C:\\path\\to\\your\\certificate.pfx"`


- **Description**: Password to unlock the PFX certificate file (required for `PfxCertFile` method).
- **Usage**: The password is needed to decrypt the PFX file. It must match the password set when the PFX file was created.
- **Example**: `"PfxCertPassword": "your-pfx-password"`

---


Configuration for the email sender and authentication method.


- **Description**: Email address used to send emails (must be valid within your tenant).
- **Usage**: The email address you will use to send messages. This should be a verified email within your Microsoft tenant (either via Microsoft Graph API or SMTP).
- **Example**: `"MailSender": "your-email@domain.com"`


- **Description**: Preferred authentication method for Microsoft Graph API. Choose from `ClientAppSecret`, `CertThumbprint`, `CertSubject`, or `PfxCertFile`.
- **Usage**: Select one of the available authentication methods for Graph API. Each method has its own set of required parameters (e.g., `ClientSecret` for `ClientAppSecret`, `CertThumbprint` for `CertThumbprint`).
- **Options**:
  - `ClientAppSecret`: Uses the `ClientId` and `ClientSecret` for authentication.
  - `CertThumbprint`: Uses a certificate thumbprint to authenticate.
  - `CertSubject`: Uses a certificate subject to authenticate.
  - `PfxCertFile`: Uses a PFX certificate file and its password for authentication.
- **Example**: `"GraphAuthMethod": "ClientAppSecret"`

---


Parameters for SMTP-based email service configuration.


- **Description**: SMTP server address. For example, `smtp.office365.com` for Office 365 email services.
- **Usage**: This defines the server used to send email messages. It should be an address of a valid SMTP server.
- **Example**: `"SMTPServer": "smtp.office365.com"`


- **Description**: Port used for SMTP communication. `587` is recommended for TLS encryption.
- **Usage**: SMTP communication generally happens over ports `25`, `465`, or `587`. Port `587` is recommended for secure TLS communication.
- **Example**: `"SMTPPort": 587`


- **Description**: SMTP username (email address) for authentication, required for `LegacySMTPAuth`.
- **Usage**: This is the email address used for authenticating against the SMTP server.
- **Example**: `"SMTPUsername": "your-email@domain.com"`


- **Description**: SMTP password for authentication, required for `LegacySMTPAuth`.
- **Usage**: The password associated with the `SMTPUsername`. It is used to authenticate the user against the SMTP server.
- **Example**: `"SMTPPassword": "your-email-password"`

---


Defines the type of service to use for sending emails.


- **Description**: Choose the email service type. Options are `LegacySMTPAuth`, `MSgraphAPI`, or `SMTPRelay`.
- **Usage**: This determines the email sending method.
  - `LegacySMTPAuth`: Use traditional SMTP authentication.
  - `MSgraphAPI`: Use Microsoft Graph API for sending emails.
  - `SMTPRelay`: Use an SMTP relay without authentication.
- **Example**: `"SMTPServiceType": "LegacySMTPAuth"`

---


- **Security**: Always keep sensitive values such as `ClientSecret`, `PfxCertPassword`, `SMTPPassword`, etc., in a secure location (e.g., environment variables or a secrets manager).
- **Validation**: Ensure that the `MailSender` email address and the SMTP credentials are valid within your tenant to avoid authentication issues.
- **Authentication Method**: Choose the authentication method based on your environment. For example, certificate-based methods are more secure and should be preferred for production environments.
- **Testing**: Test the configuration in a development environment before deploying to production to ensure that all settings are correct and functional.

## Self-Signed Certificate Generation


This PowerShell script generates a self-signed certificate for use with Microsoft Entra ID (Azure AD) authentication. The script creates both a `.pfx` file (containing the private key) and a `.cer` file (public key only).


The generated certificate can be used for:

- OAuth client credentials flow
- Service principal authentication
- Certificate-based authentication in Microsoft Entra ID


- PowerShell 5.1 or later
- Administrator privileges (if needed for certificate installation)



- The script checks if the specified output directory exists; if not, it creates the directory.
- A self-signed certificate is generated using RSA 2048-bit encryption and SHA-256 hashing.
- The certificate is stored in the `Cert:\CurrentUser\My` store.


- A `.pfx` file (private key) is exported, optionally password-protected.
- A `.cer` file (public key only) is exported for use in Microsoft Entra ID.



```powershell
.\CreateSelfSignedCertificate.ps1
```


```powershell
.\CreateSelfSignedCertificate.ps1 -CertificateName "MyAppCert" -OutputPath "C:\Certs" -ValidForYears 3
```


```powershell
.\CreateSelfSignedCertificate.ps1 -Password "SecurePass123!"
```


1. Upload the `.cer` file to your Microsoft Entra app registration.
2. Use the `.pfx` file and thumbprint in your application configuration.
3. Ensure the certificate is renewed before expiration to avoid service disruptions.


The script outputs key details such as:

- Certificate paths (`.pfx` and `.cer`)
- Certificate thumbprint
- Expiration date



**Type:** String  
**Default Value:** `MGSelfSignedCert`  
**Description:** The name of the certificate to be generated. This name is used for output file naming.


**Type:** String  
**Default Value:** `.` (current directory)  
**Description:** The directory where the certificate files will be saved.


**Type:** Integer  
**Default Value:** `2`  
**Description:** The validity duration of the certificate in years.


**Type:** String  
**Default Value:** `""` (empty)  
**Description:** Optional password for the `.pfx` file. If not specified, the private key will not be password-protected.


**Type:** String  
**Default Value:** `CN=MGSelfSignedCert`  
**Description:** The subject name of the certificate.


- If the script fails to create a certificate, an error message is displayed.
- If an invalid output path is specified, the script attempts to create the directory.
- If the certificate creation process encounters issues, the script exits with an error message.

## Password Expiry Notification System  


The **Password Expiry Notification System** is a PowerShell-based solution designed to help organizations proactively notify users about their upcoming password expirations in **Azure AD/Office 365** environments. By sending timely email reminders using **Microsoft Graph API** or **SMTP**, it helps prevent login disruptions and reduces helpdesk requests related to password resets.  

---



Your formatting is already excellent! Here’s a slightly refined version with minor tweaks for better readability while keeping your bolding preference intact:  

---



The script supports various authentication methods for secure communication with Microsoft Graph API:  

- **Client Secret** (`ClientAppSecret`)  
- **Certificate Authentication:**  
  - Thumbprint-based Authentication (`CertThumbprint`)  
  - Subject Name Authentication (`CertSubject`)  
  - PFX Certificate File (`PfxCertFile`)  


The script offers multiple email-sending methods to suit different environments:  

- **Microsoft Graph API** (`MSgraphAPI`) – Recommended for modern, secure authentication  
- **SMTP Relay** (`SMTPRelay`) – Works with or without authentication  
- **Legacy SMTP Authentication** (`LegacySMTPAuth`) – For environments requiring traditional SMTP authentication  


1. Generates email content using a customizable HTML template  
2. Delivers notifications using the configured method:  
   - **Microsoft Graph API** (`MSgraphAPI`)  
   - **SMTP Authentication** (`LegacySMTPAuth`)  
   - **SMTP Relay** (`SMTPRelay`)  


- Automatically detects password expiration policies for different domains  
- Filters users intelligently based on expiration rules to avoid unnecessary notifications  


- Supports a fully customizable HTML template for personalized notifications  
- Allows placeholders for dynamic user-specific details (e.g., `{UserName}`, `{ExpiryDate}`)  


- Detailed execution logs for tracking sent emails, authentication attempts, and errors  
- Automatic log rotation to prevent excessive file growth  


- Batch processing prevents overwhelming email servers with bulk notifications  
- Dynamic batch size adjustment ensures efficient email delivery  

---



📌 **Windows OS:** Needs windows OS (not tested on MAC OS)
📌 **PowerShell Version:** 5.1 or later  
📌 **Required Module:** Microsoft.Graph (install if not already available)  
📌 **Permissions:** Entra ID (Azure AD) app registration with email-sending capabilities



- **User.Read.All**: allows you to retrieve users
- **Mail.Send**: sending of email if using Graph API for email
- **Domain.Read.All**: Get password expiry configuration, to read password policies


Install only required Microsoft Graph API packages 

```powershell
Install-Module Microsoft.Graph.Authentication, Microsoft.Graph.Users, Microsoft.Graph.Users.Actions, Microsoft.Graph.Identity.DirectoryManagement -Scope CurrentUser -Repository PSGallery -Force
```

Install the full Microsoft Graph PowerShell module

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser -Force
```



Download and extract the script files to your preferred location.  


Modify `Config.ps1` to define authentication details, email settings, and other preferences.  

```powershell
$Config = @{
    # Microsoft Graph Authentication Configuration
    TenantID = "your-tenant-id"
    ClientID = "your-client-id"
    GraphAuthMethod = "ClientAppSecret" # Options: ClientAppSecret, CertThumbprint, CertSubject, PfxCertFile
    
    # Authentication Details
    ClientSecret = "your-client-secret"  # If using ClientAppSecret
    CertThumbprint = "certificate-thumbprint"  # If using CertThumbprint
    CertSubject = "certificate-subject-name"  # If using CertSubject
    PfxCertFilePath = "path\to\certificate.pfx"  # If using PFX file
    PfxCertPassword = "pfx-password"

    # Email Configuration
    SMTPServiceType = "MSgraphAPI" # Options: MSgraphAPI, LegacySMTPAuth, SMTPRelay
    MailSender = "noreply@yourdomain.com"

    # SMTP Settings (If not using Microsoft Graph)
    SMTPServer = "smtp.yourdomain.com"
    SMTPPort = 587
    SMTPUsername = "your-smtp-username"
    SMTPPassword = "your-smtp-password"
    EnableSSL = $true

    # Options: 7 days, 14 days, you can add more options as needed but these are the most common.
    PasswordExpirationThreshold = @(7, 14)
}
```


Modify `PasswordExpiryEmailTemplate.html` to match your organization's branding.  

⚠ **Do NOT change placeholder values**, as they are dynamically replaced in the script.  

- `[User's Name]` → Auto-filled with the user's name  
- `[RemainingDaysUntilExpiration]` → Auto-filled with the remaining days  

Example Email Content:  
```html
<h2>Password Expiration Notice</h2>
<p>Dear [User's Name],</p>
<p>Your password will expire in <b>[RemainingDaysUntilExpiration]</b> days.</p>
<p>Please change it to avoid login issues.</p>
```

---


```bash
📂 PasswordExpiryNotifier/
├── 📜 PasswordExpiryNotifier.ps1          # Main script for sending password expiry notifications
├── ⚙️ Config.ps1                          # Configuration file for authentication and email settings
├── ✉️ PasswordExpiryEmailTemplate.html    # Customizable HTML email template for notifications
├── 📄 PasswordExpiryLog.log               # Auto-generated log file for tracking execution details
├── 🔑 RegisterAppOnly.ps1                 # Script to register an Azure AD app for authentication
├── 🔒 CreateSelfSignedCertificate.ps1     # Script to generate a self-signed certificate for secure authentication
├── 📖 README.md                           # Previous version of the README (archived)
├── 📖 AutoMations_AppInfo.txt             # is is automatically generated by when new is generate or credentials update
└── 📂 Docs/                               # Documentation folder
    ├── ⚙️ Config.md                       # Explanation of configuration settings
    ├── 🔒 CreateSelfSignedCertificate.md  # Guide to generating a self-signed certificate
    ├── 🔑 RegisterAppOnly.md              # Instructions for registering an Azure AD app
    ├── 📖 README.md                       # Main project documentation
    ├── ExtensiveTechnicalReadMe.md         # Extensive read me technical documents
```



Manually run the script in PowerShell:  
```powershell
.\PasswordExpirationNotifier.ps1
```

OR, schedule it **daily** using **Windows Task Scheduler**:  

1. Open **Task Scheduler** → **Create a New Task**  
2. Set the trigger to run **every day at 9 AM**  
3. Set the action to run:  
   ```powershell
   powershell.exe -ExecutionPolicy Bypass -File "C:\Path\To\PasswordExpirationNotifier.ps1"
   ```

---


✔ **Loads configuration settings** (`Config.ps1`)  
✔ **Authenticates with Microsoft Graph API** or **SMTP**  
✔ **Retrieves users** whose passwords are about to expire  
✔ **Generates personalized email notifications**  
✔ **Sends emails via Microsoft Graph API or SMTP**  
✔ **Logs all actions, errors, and sent emails**  

---


📌 **Log File Location:** `PasswordExpiryLog.log`  

🔍 **Common Issues & Fixes**  

| **Issue** | **Possible Cause** | **Solution** |
|-----------|--------------------|--------------|
| Users not receiving emails | Incorrect email sender or recipient email | check the logs for more info, verify the sender email `Config.ps1` settings, you also check message trace |
| Authentication failure | Expired secret/certificate | Update credentials in `Config.ps1` |
| Script not running in Task Scheduler | Execution policy restrictions | Run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` |
| No users being processed | Incorrect domain policies or no user password is about to expired | Check Entra ID password expiration settings using `Get-MgDomain` or check and make users are not assign `DisablePasswordExpiration` on password policies |

To check logs, open `PasswordExpiryLog.log` and look for:  
```
2025-04-01 09:30:00 [INFO] ----- Email successfully sent to user@domain.com
2025-04-01 09:35:00 [ERROR] ----- Authentication failed using ClientAppSecret
```

---


🔐 **Protect Credentials & Secrets**  

- Do NOT store passwords in plain text. **Use Azure Key Vault** if possible.  
- Restrict access to **Config.ps1** using NTFS permissions.  

🔐 **Limit Azure AD Permissions**  

- Use the **least privileged permissions** necessary for Microsoft Graph API.  
- Regularly audit **application permissions**.  

🔐 **Enable Secure Email Sending**  

- Prefer **Microsoft Graph API** over SMTP for improved security.  
- If using SMTP, **enable SSL/TLS** and strong authentication.  

---


⚡ **Batch Processing**  

- Dynamically adjusts batch size to **prevent email server overload**.  

⚡ **Automatic Log Rotation**  

- **Log file size is limited to 3MB**.  
- **Older logs are archived automatically**.  

---


📧 **IT Support:** techjollof@gmail.com  
📖 **Documentation:** check the help folder for each script documentation

---


📅 **Version 1.0** (Initial Release)  

- Multiple authentication methods  
- Email notifications via Graph API & SMTP  
- Logging & batch processing  

📅 **Version 1.1** (Upcoming)  

- On-prem **Active Directory query support**  

---


📜 MIT License / Your Preferred License  

---

🚀 The **Password Expiry Notification System** ensures users are always aware of their password expiration dates, reducing disruptions and improving security.

## Register AppOnly


This PowerShell script facilitates the creation and management of Azure App Registrations. It supports:

- Creating a new app registration with optional certificate-based authentication or a client secret.
- Updating an existing app registration by adding a new client secret or certificate.
- Exporting authentication details to a log file.





The script connects to Microsoft Graph using the `Connect-MgGraph` cmdlet with `Application.ReadWrite.All` permissions. If a `TenantId` is provided, it explicitly connects to that tenant.


- Registers a new application in Azure AD.
- Creates a corresponding service principal.
- Assigns required Microsoft Graph API permissions.
- Generates and associates authentication credentials (client secret or certificate, if specified).


- Retrieves the current authentication methods associated with the app.
- Updates the application with a new certificate (if provided via `CertPath`).
- Removes expired client secrets and generates a new secret if `CreateAppSecret` is specified.


If an app registration is created or updated, its details (App ID, Tenant ID, authentication details) are exported to a log file in the script directory.


By default, the script disconnects from Microsoft Graph after execution unless `-StayConnected` is specified.



```powershell
.\AppRegistration.ps1 -AppName "MyNewApp" 
```


```powershell
.\AppRegistration.ps1 -AppName "MyNewApp" -CreateAppSecret -TenantId "12345678-1234-1234-1234-123456789012"
```


```powershell
.\AppRegistration.ps1 -AppName "MyNewApp" -CreateAppSecret -CertPath "C:\Certs\mycert.cer" -TenantId "12345678-1234-1234-1234-123456789012"
```


```powershell
.\AppRegistration.ps1 -AppObjectId "abcdefab-1234-5678-9012-abcdefabcdef" -CreateAppSecret
```


```powershell
.\AppRegistration.ps1 -AppObjectId "abcdefab-1234-5678-9012-abcdefabcdef" -CertPath "C:\Certs\mycert.cer"
```


```powershell
.\AppRegistration.ps1 -AppObjectId "abcdefab-1234-5678-9012-abcdefabcdef" -CertPath "C:\Certs\mycert.cer"  -CreateAppSecret
```


- If the script fails to connect to Microsoft Graph, it will return an error message.
- If an app name provided in `-AppName` already exists, the script will prompt the user to use `-AppObjectId` instead.
- If an invalid certificate is provided, the script will return an error.


App registration details are saved in a file named `<AppName>_AppInfo.txt` in the script directory.



**Type:** String\
**Mandatory:** Yes (CreateApp mode)\
**Description:** The friendly name of the app registration.


**Type:** GUID\
**Mandatory:** Yes (UpdateApp mode)\
**Description:** The unique identifier (object ID) of the existing app registration that should be updated.


**Type:** String\
**Mandatory:** No\
**Description:** The file path to the public key certificate (.cer) to be associated with the app.


**Type:** Switch\
**Mandatory:** No (CreateApp mode), Yes (UpdateApp mode)\
**Description:** Specifies whether a new client secret should be created.


**Type:** Integer\
**Mandatory:** No\
**Default Value:** 6 (months)\
**Description:** The duration of the newly created client secret in months.


**Type:** String\
**Mandatory:** No\
**Description:** The Azure Active Directory tenant ID. If omitted, the script attempts to determine the tenant context automatically.


**Type:** Switch\
**Mandatory:** No\
**Description:** Keeps the connection to Microsoft Graph active after script execution.



