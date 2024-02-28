# OpenBridgeApp

[Home](./)

The OpenBridge web components can be found [here >>](https://github.com/tibnor/openbridge-webcomponents). The Application Programming Interface (API) from that site is identical to the API used in OpenBridgeApp.

A class diagram describing the content of the [OpenBridgeApp](https://github.com/omi-iost/openremote-iost/tree/main/OpenBridge/OpenBridgeApp/OpenBridgeApp) API is shown below:

![OpenBridgeAppClass](./Images/OpenBridgeAppClass.png)

The core module is the Palettes module:

![PalettesClassDiagram](./Images/PalettesClassDiagram.png)

|Class name|Description|
|----------|-----------|
|ObFontClass|Contains font attributes and returns a Font to use in the OpenBridgeApp|
|ObPaletteClass|Returns a brush to use in the OpenBridgeApp based on color definitions|
|ObTheme|Contains all the palettes and fonts defined in OpenBridge|

User interface components are organized in sub-folders:

![ComponentsFolders](./Images/ComponentsFolders.png)

A core component is the button:

![ComponentsButtons](./Images/ComponentsButtons.png)

|Class name|Description|
|----------|-----------|
|[ObButton](https://openbridge-storybook.web.app/?path=/docs/button-button--docs)|Standard button with an icon|
|[ObAppButton](https://openbridge-storybook.web.app/?path=/docs/button-app-button--docs)|Button used in the applications menu|
|[ObIconButton](https://openbridge-storybook.web.app/?path=/docs/button-icon--docs)|Squared shaped button with an icon|
|[ObNotificationButton](https://openbridge-storybook.web.app/?path=/docs/button-notification-button--docs)|Simple button used to acknowledge alarms and notifications|
|[ObToggleButtonOption](https://openbridge-storybook.web.app/?path=/docs/button-toggle-button--docs)|A menu button in a ObToggleButtonGroup|

![ComponentsControls](./Images/ComponentsControls.png)

|Class name|Description|
|----------|-----------|
|[ObToggleSwitch](https://openbridge-storybook.web.app/?path=/docs/control-toggle-switch--docs)|Toggles between checked and un-checked|








