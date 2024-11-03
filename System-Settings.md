System settings can be found in the bottom right corner of the options page.

<img width="401" alt="image" src="https://github.com/user-attachments/assets/f691ece0-6d5b-4cbf-b53a-8b4df9d2b6f3">

## Prevent browser shutdown on last tab close

When checked:
* It will prevent the browser from shutting down if the last tab is closed.
* It does this by creating a new new tab pointing to `about:blank` and then closing the blacklisted tab.
* This ensures that the browser remains open even when all other tabs are closed.

If unchecked and you have a single tab open and that tab gets auto closed: the extension will close that tab and consequently the entire web browser.

## Extension logs

This option will open a dialog showing log messages for the extension. By default it will display Warning and Error level messages but one can switch to also include Debug level messages in the logs.

## Show import/export drawer

This will open a textbox in the bottom of the options page that lets users export and import settings for the extension.

## Factory reset

This option will delete all user settings allowing for a fresh start using the extension. 