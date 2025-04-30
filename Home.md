<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's a <strong>first wiki page draft</strong> for your <code inline="">MSAdminAssistTool</code> PowerShell utility, written in <strong>Markdown</strong> (ideal for GitHub Wiki or SharePoint modern pages):</p>
<hr>
<h1>📘 MSAdminAssistTool – Microsoft 365 Admin PowerShell Utility</h1>
<h2>Overview</h2>
<p><strong>MSAdminAssistTool</strong> is a modular PowerShell toolset developed to simplify and automate daily administrative tasks in Microsoft 365. It helps IT admins collect detailed mailbox and licensing data, identify inactive users, and manage message-level actions like folder moves using Microsoft Graph API.</p>
<p>Whether you're auditing your environment or managing large-scale data operations, MSAdminAssistTool provides a consistent and scriptable solution.</p>
<hr>
<h2>🔧 Key Features</h2>
<ul>
<li>
<p>✅ Connect to Microsoft 365 (Exchange Online + Graph API)</p>
</li>
<li>
<p>📦 Generate mailbox reports including size, folder counts, and item statistics</p>
</li>
<li>
<p>🧾 Export Microsoft 365 user license and sign-in activity reports</p>
</li>
<li>
<p>🚫 Identify inactive users based on customizable thresholds</p>
</li>
<li>
<p>📬 Move messages across folders with Microsoft Graph API (optional module)</p>
</li>
<li>
<p>📊 Export reports to CSV for compliance or audits</p>
</li>
<li>
<p>🔄 Reusable and modular functions with error logging</p>
</li>
</ul>
<hr>
<h2>💼 Use Cases</h2>
<ul>
<li>
<p>Perform regular mailbox health checks</p>
</li>
<li>
<p>Export user license status for budget and compliance reviews</p>
</li>
<li>
<p>Detect inactive users for cleanup or deprovisioning</p>
</li>
<li>
<p>Script message clean-up or reorganization operations</p>
</li>
</ul>
<hr>
<h2>🧰 Modules (Included Scripts)</h2>

Script Name | Purpose
-- | --
Connect-M365.ps1 | Authenticates to Exchange Online & Graph API
Get-MailboxSummary.ps1 | Retrieves mailbox size and folder stats
Get-LicensingReport.ps1 | Exports license info and last sign-in data
Move-MessageAcross.ps1 | Moves messages using Microsoft Graph API


<hr>
<h2>📂 Folder Structure</h2>
<pre><code>MSAdminAssistTool/
├── Connect-M365.ps1
├── Get-MailboxSummary.ps1
├── Get-LicensingReport.ps1
├── Move-MessageAcross.ps1
├── Utils.ps1
├── Reports/
└── README.md
</code></pre>
<hr>
<h2>⚙️ Requirements</h2>
<ul>
<li>
<p>PowerShell 7.x (recommended)</p>
</li>
<li>
<p>ExchangeOnlineManagement module</p>
</li>
<li>
<p>Microsoft Graph PowerShell SDK</p>
</li>
<li>
<p>Entra ID admin rights (for sign-in/license reports)</p>
</li>
<li>
<p>Mailbox access permissions (for folder/message reports)</p>
</li>
</ul>
<hr>
<h2>🚀 Quick Start</h2>
<ol>
<li>
<p>Open PowerShell as Administrator</p>
</li>
<li>
<p>Clone or download the tool:</p>
<pre><code class="language-powershell">git clone https://your-repo-url/MSAdminAssistTool.git
cd MSAdminAssistTool
</code></pre>
</li>
<li>
<p>Run the connection script:</p>
<pre><code class="language-powershell">.\Connect-M365.ps1
</code></pre>
</li>
<li>
<p>Execute a module, for example:</p>
<pre><code class="language-powershell">.\Get-LicensingReport.ps1 -InactiveDaysThreshold 90
</code></pre>
</li>
</ol>
<hr>
<p>Would you like a downloadable <code inline="">.md</code> file or a SharePoint-ready version with HTML formatting?</p></body></html><!--EndFragment-->
</body>
</html>