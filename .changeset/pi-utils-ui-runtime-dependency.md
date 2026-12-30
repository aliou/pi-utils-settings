---
"@aliou/pi-utils-settings": patch
---

Declare `@aliou/pi-utils-ui` as a runtime dependency: the settings components import it, and installs where it is not hoisted to a resolvable location fail to load the extension with "Cannot find module '@aliou/pi-utils-ui'".
