Privacy Policy — Strict Workflow LT-2.3.0 (SWf3)
Last updated: April 10, 2026

Strict Workflow LT (SWf3) is a browser extension that helps users stay focused and productive by permanently blocking access to specific distracting websites. This extension operates entirely locally and does not collect, transmit, or share any user data with third parties.

What Data We Collect
We do not collect any personal data. All user preferences (blocked sites list, blocking mode, notification settings) are stored exclusively in your browser's local storage using the storage permission.

Permissions & How They Are Used
Permission	Purpose
notifications	Show desktop notifications when blocked sites are accessed, informing users that the site is blocked and motivating them to stay focused.
tabs	Monitor all tabs to detect when users navigate to blocked websites, allowing the extension to inject blocking scripts when needed.
storage	Store user preferences (blocked sites list, blocking mode, notification settings) locally in browser storage. No data is transmitted externally.
scripting	Inject blocking/unblocking content scripts into web pages to display overlay messages on blocked sites.
alarms	Schedule periodic checks to ensure blocking state is enforced. In this permanent blocking variant, the lock is 24/7.
Host access (all sites)	Required to access all websites for blocking functionality. The extension injects blocking scripts only when users navigate to the specific blocked sites listed in configuration.
Data Handling
No data is transmitted to any external server or third party.
No cookies are used.
No analytics or tracking of any kind.
No user identification is performed.
All configuration is stored locally in your browser and remains under your full control.
Remote Code
This extension does not use remote code. All JavaScript and logic is contained within the extension package. No external scripts, eval(), or remote module loading is used.

Third-Party Services
This extension does not integrate with or send data to any third-party services.

Data Retention & Deletion
Since no data is collected or transmitted, there is nothing to retain or delete. You can remove all extension data at any time by uninstalling the extension from your browser.

Changes to This Policy
We may update this privacy policy from time to time. Any changes will be reflected in this document. The latest version is always available at the repository listed below.

Contact
For questions or concerns about this privacy policy, please open an issue on the extension's repository:

Extension source: ccchan234/Strict-Workflow-SWf3
Privacy policy repo: ccchan234/Strict-Workflow-SWf3-privacy
File name 填 PRIVACY.md，content 就係上面呢段。Commit 完之後話我，我幫你用 CDP 填隱私權政策網址入 dev console。
