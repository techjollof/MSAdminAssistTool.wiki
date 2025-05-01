<h1>MSAdminAssistTool – Microsoft 365 Admin PowerShell Utility</h1>

<h2>Overview</h2>

<p>
<strong>MSAdminAssistTool</strong> is a PowerShell-based toolkit developed to help Microsoft 365 administrators automate and simplify routine tasks across Exchange Online, Entra ID (Azure AD), and other M365 services. 
It provides a modular approach to gathering mailbox insights, user license data, and activity logs, while also offering message-level operations using the Microsoft Graph API.
</p>

<p>
Designed with flexibility and scale in mind, the tool supports environments of all sizes—from small business tenants to enterprise-scale deployments. 
It is especially useful for IT support staff, M365 engineers, and cloud administrators looking to improve operational efficiency, streamline reporting, and enforce data lifecycle policies.
</p>

<p>
Whether you need to audit mailbox usage, generate compliance-ready reports, identify inactive accounts, or automate message clean-up tasks, 
<strong>MSAdminAssistTool</strong> provides reliable building blocks to get the job done—scripted, repeatable, and customizable.
</p>

<h2>🔧 Key Features</h2>

<ul>
  <li>Connect to Microsoft 365 (Exchange Online and Microsoft Graph)</li>
  <li>Generate mailbox reports including size, folder counts, and item statistics</li>
  <li>Export Microsoft 365 user license and sign-in activity reports</li>
  <li>Identify inactive users based on customizable thresholds</li>
  <li>Move messages across folders using Microsoft Graph API (optional module)</li>
  <li>Export reports to CSV for compliance or audits</li>
  <li>Reusable and modular functions with error handling and logging</li>
</ul>

<h2>Use Cases</h2>

<ul>
  <li>Perform mailbox health checks</li>
  <li>Export license and usage data for audits</li>
  <li>Identify and manage inactive users</li>
  <li>Automate message management tasks</li>
</ul>

<h2>Included Scripts</h2>

<table>
  <thead>
    <tr>
      <th>Script Name</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>Connect-M365.ps1</code></td>
      <td>Authenticates to Exchange Online and Microsoft Graph API</td>
    </tr>
    <tr>
      <td><code>Get-MailboxSummary.ps1</code></td>
      <td>Retrieves mailbox size, folder statistics, and item counts</td>
    </tr>
    <tr>
      <td><code>Get-LicensingReport.ps1</code></td>
      <td>Exports user license data and last sign-in activity</td>
    </tr>
    <tr>
      <td><code>Move-MessageAcross.ps1</code></td>
      <td>Moves messages between folders using Graph API</td>
    </tr>
  </tbody>
</table>

<h2>Requirements</h2>

<ul>
  <li>PowerShell 7.x (recommended)</li>
  <li>Microsoft Graph PowerShell SDK</li>
  <li>ExchangeOnlineManagement PowerShell module</li>
  <li>Admin rights in Microsoft 365 (Entra ID and Exchange Online)</li>
</ul>

<h2>Quick Start</h2>

<ol>
  <li>Clone or download the repository:</li>
  <pre><code>git clone https://your-repo-url/MSAdminAssistTool.git</code></pre>
  <li>Navigate to the tool folder:</li>
  <pre><code>cd MSAdminAssistTool</code></pre>
  <li>Connect to Microsoft 365:</li>
  <pre><code>.\Connect-M365.ps1</code></pre>
  <li>Run any module script. For example, to get a license report:</li>
  <pre><code>.\Get-LicensingReport.ps1 -InactiveDaysThreshold 90</code></pre>
</ol>

<h2>Next Steps</h2>

<ul>
  <li>Review each script’s built-in help with <code>-? </code> for usage details</li>
  <li>Configure automation or scheduling as needed</li>
  <li>Customize output paths and logging behavior as desired</li>
</ul>
