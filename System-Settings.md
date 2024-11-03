System settings can be found in the bottom right corner of the options page.

<img width="401" alt="image" src="https://github.com/user-attachments/assets/f691ece0-6d5b-4cbf-b53a-8b4df9d2b6f3">

## Prevent browser shutdown on last tab close

This option determines how the extension behaves when you only have one tab open and that tab gets closed because it's blacklisted.

If checked:
* The extension will open a new tab pointing to `about:blank` before closing the blacklisted tab to prevent the browser from shutting down which happens when you close the last tab.

If unchecked:
* The extension will not open an additional tab before closing the last tab. So when the blacklisted tab gets closed the browser will shutdown since it was the only tab.

It is recommended to leave this option checked unless you have a specific use-case for the scenario above.

## Extension logs

This option will open a dialog showing log messages for the extension. By default it will display Warning and Error level messages but one can switch to also include Debug level messages in the logs.

## Show import/export drawer

This will open a textbox in the bottom of the options page that lets users export and import settings for the extension.

## Factory reset

This option will delete all user settings allowing for a fresh start using the extension. 