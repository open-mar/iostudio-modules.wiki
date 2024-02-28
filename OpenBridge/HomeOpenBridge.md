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

The following components are used for making an application framework:

![ComponentsApplication](./Images/ComponentsApplication.png)

|Class name|Description|
|----------|-----------|
|[ObTopBar](https://openbridge-storybook.web.app/?path=/docs/application-topbar--docs)|The bar containing application components in the top part of the display
|[ObAppMenu](https://openbridge-storybook.web.app/?path=/docs/application-app-menu--docs)|A menu of available applications|
|[ObAlertTopbarElement](https://openbridge-storybook.web.app/?path=/docs/application-alert-topbar-element--docs)|Used for accessing alerts from the top bar|
|[ObAlertButton](https://openbridge-storybook.web.app/?path=/docs/application-alert-button--docs)|Button for opening the alert menu|
|[ObAlertMenu](https://openbridge-storybook.web.app/?path=/docs/application-alert-menu--docs)|Flyout with a small list of active alerts|
|[ObClock](https://openbridge-storybook.web.app/?path=/docs/application-clock--docs)|Time (and date) information|
|[ObCardListButton](https://openbridge-storybook.web.app/?path=/docs/application-card-list-button--docs)|Used as menu item in the main menu of the active application|
|[ObNotificationMessage](https://openbridge-storybook.web.app/?path=/docs/application-notification-message--docs)|Notification view of 1 or 2 ObNotificationMessageItem in the top bar|
|[ObScrollbar](https://openbridge-storybook.web.app/?path=/docs/application-scrollbar--docs)|Scrolls the application view|

The components below can be used for creating a menu:

![ComponentsMenu](./Images/ComponentsMenu.png)

|Class name|Description|
|----------|-----------|
|[ObBreadcrump](https://openbridge-storybook.web.app/?path=/docs/menu-breadcrumb--docs)|Indication of which page is active|
|[ObContextMenu](https://openbridge-storybook.web.app/?path=/docs/menu-context-menu--docs)|Flyout menu attached to another component|
|[ObNavigationMenu](https://openbridge-storybook.web.app/?path=/docs/menu-navigation-menu--docs)|Checked or un-checked main menu items (ObNavigationItem) for an application|

To get a user input, the below components can be used:

![ComponentsInputs](./Images/ComponentsInputs.png)

|Class name|Description|
|----------|-----------|
|[ObInput](https://openbridge-storybook.web.app/?path=/docs/input-input--docs)|Text input or password input from the user|
|[ObSlider](https://openbridge-storybook.web.app/?path=/docs/input-slider--docs)|Number value input from min to max value|

The following components can be used to notify the user:

![ComponentsAlertsNotifications](./Images/ComponentsAlertsNotifications.png)

|Class name|Description|
|----------|-----------|
|[ObTooltip](https://openbridge-storybook.web.app/?path=/docs/alerts-notifications-tooltip--docs)|Flyout tip about a component|

Other components:

|Class name|Description|
|----------|-----------|
|ObDivider|Horizontal or vertical line separating differnt grids in the view|
|[ObTable](https://openbridge-storybook.web.app/?path=/docs/tables-table--docs)|List of table items such as alarms|

Applications can contain user interface components for navigation and instrumentation:

![NavigationInstruments](./Images/NavigationInstruments.png)

|Class name|Description|
|----------|-----------|
|[ObThruster](https://openbridge-storybook.web.app/?path=/docs/navigation-instruments-thruster--docs)|Instrument for a thruster|
|[ObWatch](https://openbridge-storybook.web.app/?path=/docs/building-blocks-watch--docs)|Circular sector with ticks|
|[ObAzimuthThruster](https://openbridge-storybook.web.app/?path=/docs/navigation-instruments-azimuth-thruster--docs)|Instrument for am azimiuth thruster|
















