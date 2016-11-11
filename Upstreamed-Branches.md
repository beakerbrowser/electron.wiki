**privilegedschemeopts**

Enables Beaker to register privileged schemes without disabling CSP.
Created to close https://github.com/beakerbrowser/beaker/issues/115.
Merged into electron/electron, see https://github.com/electron/electron/pull/7665

**webview-policy-flags2**

This branch adds a webpreferences attribute to the webview tag. The string is implemented using the same parsing logic as the features string in window.open.
It was introduced to solve https://github.com/beakerbrowser/beaker/issues/94
It was merged into electron/electron. See https://github.com/electron/electron/pull/7631