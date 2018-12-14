UI components are located in `src/components`. Application layout and routes are in `src/components/App` and page components are ended with `Page`(like `MapPage`). Some child components are in their own directory and shared components are at the same level.

## Header

There are two headers. The desktop header and the mobile header. They uses a `Breadcrumb` component with their own custom styles.

![the desktop header](https://github.com/SenseTW/sensetw/blob/master/sensemap/wiki/desktop-header.png?raw=true)

The desktop header has a white submenu(`src/components/Header/DesktopHeader/Submenu`) to hold the breadcrumb and a dropdown list(`src/components/Header/DesktopHeader/AccountMenuItem`) to handle login and logout.

<img src="https://github.com/SenseTW/sensetw/blob/master/sensemap/wiki/mobile-header.png?raw=true" alt="the mobile header" width="414" />

The mobile header removes the main menu and replace it with the breadcrumb. And it also has its own dropdown list(`src/components/Header/MobileHeader/AccountMenuItem`).

## Page Components

### Dashboard Page

![the dashboard](https://github.com/SenseTW/sensetw/blob/master/sensemap/wiki/dashboard-page.png?raw=true)

The dashboard page displays maps as cards(`src/components/DashboardPage/MapCard`). Currently it's the entry page.

### Map Page

![the map page](https://github.com/SenseTW/sensetw/blob/master/sensemap/wiki/map-page.png?raw=true)

The map page is composed by:

* `Inbox` is in the left sidebar. You can find handmade cards and annotation cards here.
* `Inspector` is in the right sidebar. It shows more information about the selected object.
* `Toolbar` is the floating black menu. It shows what you can do to selected objects.
* `Map` is the map itself. See [[Frontend Konva Components]] page for more information.

### Settings Page

![the settings](https://github.com/SenseTW/sensetw/blob/master/sensemap/wiki/settings-page.png?raw=true)

You can reset your password in the settings page.

### Import Page (deprecated)

The import page let you import annotations from a hypothes.is service. With the new backend, we don't need it anymore.

### Sources

![map sources](https://github.com/SenseTW/sensetw/blob/master/sensemap/wiki/sources.png?raw=true)

It shows card(annotation) sources. You can access it from a button in the inbox sidebar.

### Login Page (deprecated)

An old login page.

### Signup Page (deprecated)

An old signup page.

### Term Of Service Page

It's just a term of service page.

## Map and Map Layout(`src/components/Layout`)

See [[Frontend Konva Components]] page.

## Container Components

Container components are located at `src/containers`. It used to keep UI component pages pure. But we also `connect` a lot of small components to the (application) store. If we create containers for each of them, we will end up sharing a lot of props types and make refactoring a hard work.

## Other Components

There are some other components which are hard to categorize:

* `GoogleTagManager` mounts the [Google Tag Manager][GTM] script.
* `ResizeDetector` connects the [resize handler][react-resize-detector] with our store.
* `SVGIcon` holds many custom SVG icons for the map toolbar.
* `Viewport` passes the current viewport to a map. There are used to be two maps and we can choose the right one in [the function children][function-as-children] of the `Viewport`.

[function-as-children]: https://reactpatterns.com/#function-as-children
[GTM]: https://tagmanager.google.com
[react-resize-detector]: https://github.com/maslianok/react-resize-detector