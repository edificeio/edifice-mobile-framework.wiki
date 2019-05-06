# The Mobile Framework

The Mobile Framwork let you create alternative way to use ODE Framework from a smartphone or a tablet.
It is built with React Native, and some other popular libraries for React Native mobile development.

## Key concepts and components

The Mobile Framework provides a mobile application boilerplate. It furnishes

- a base configured React Native application
- an asset customization tool to brand your final application
- a Typescript client library to consume more usefull ODE API (authentification, notification, user right ...)
- a React Native UI Component library
- an extension system. It allows you to plug some features as different types of modules : **application modules** and **Timeline modules**.
  - [Application modules](./functional-module) are independent set of features that often correspond to a thematic (homeworks, conversation, ...). The Timeline is a built-in application module that display enriched notifications obtained from the ODE Framewok API. 
Mobile Framework is shipped with [another build-in application module](./authentication) that handle user information and authentication process.
  - [Timeline modules](./timeline-modules) are extensions that add to the Timeline module some extra features, to handle more sources of notifications.

When you use Mobile Framework, your job is only to add modules to provide more features to the end users.

In addition to this, Mobile Framework provide a large set of tools to make easier the creation of your modules : [internationalization](./i18n), [Redux management](./redux), [push-notifcations](./push-notifications), [html parser](./html-parser), etc...

## Where to start

You can start by reading the [Getting started](./getting-started) page which tell how to install Mobile Framework and to start to develop. Then, take a look to the [Overrides](./overrides) and to the [Code architecture](./code-architecture) before to read on what consists an [Application module](./funtional-module) and a [Timeline module](./timeline-modules).

After that, you can read about other features that are provided by Mobile Framework : 

- [Redux store](./redux) and [Collection types](./collection-types)
- [Authentication](./authentication) and how to [make signed fetch requests](./signed-fetch)
- [Push-notifications](./push-notifications)
- [Parse HTML content](./html-parser)
- [Internationalization](./i18n)
- [Styling](./style) and [UI components](./ui-components)
- [... and other tools](./infra-actions)