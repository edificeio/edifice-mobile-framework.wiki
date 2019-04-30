Application modules
===================

Application modules are independent **add-ons** that can be shipped with the ODE Mobile framework.

> For the moment, application modules are located inside Pocket source code, but we're planning to make then external.

The aim of these modules is to provide a independent specific set of features (ex: conversation or homeworks). Application modules can also be an entry-point to some push-notifications.

Implement an application module needs each of this:
- A *main configuration and declaration*
- To be *globally registered* in the Mobile Framework
- One (or more) *React component*(s)
- A *navigation configuration*

An application module can also use the *Redux store* by defining:
- A *reducer*
- Some *action types*
- Some *actions* ("thunks")

It can use the *push-notification* feature by:
- Registering the *push-notifications preferences*
- Having a *push-notification routing function*

Finally, it can use the *Timeline* feature by providing a *Timeline plugin* aside of it.

This page explain how all to create a application module and how to implement all these features for your custom module.

Create a new application module
===============================

Typically, a application modules lives entirely in its own subfolder in `/app` folder. (ex: `/app/homeworks`).
*From now on, all filepaths are relative to the application module folder.* How you organize files inside your application module is up to you, but it's convenient to use the same structure for everyone.

Create an application module is made by using the *moduleTool* provided by the Mobile Framework.
This *moduleTool* also provides a useful API to easily manage your files and your constants.

### 1. Create application module configuration
Create a `config.ts` at the root of your application component hierarchy : 

```typescript
import FunctionalModuleConfig from "../infra/moduleTool";

export default new FunctionalModuleConfig({
  name: "dummy" // slug of your application module. Consider use the same as the application module's folder name.
});
```
You may also provide other optional properties to the `FunctionalModuleConfig` : 
- `apiName`: name of the module to be used the check access rights from EntCore API. Defaults to `name` property.
- `actionPrefix`: prefix applied to this application module action types. Defaults to uppercase `name` property (with a trailing "_", see "Action types" section of this documentation).
- `reducerName`: name of the reducer. Defaults to `name` property.
- `displayName`: I18n key of your application module title. Defaults to `name` property.
- `iconName`: icon set of your application module, to be used in combination with the <IconOnOff> ui component. See "Icons" section of this documentation. Defaults to `name` property.

### 2. Create the React components of your module
Any React component can be used as the main component .
Consider put all your components in a `components` folder at the root of your application module hierarchy.
If you're using *Redux state*, place only *Dumb React components* in this `components` folder, and create a `containers` folder to place your *React-Redux container components*.

In most cases, a application module will need a *React Navigation navigator* as the main component.
In this case, create your navigator in a `navigator.tsx` at the root of your application module folder : 

```typescript
import * as React from "react";
import { createStackNavigator } from "react-navigation";
import { navScreenOptions } from "../navigation/helpers/navHelper";

// import React components or containers
import DummyPage, { DummyPageHeader } from "./containers/DummyPage";

export default createStackNavigator({
  Dummy: { // Here is your navigation route's name. Should be unique across all application modules.
    navigationOptions: ({ navigation }) =>
      navScreenOptions(
        {
          header: <DummyPageHeader navigation={navigation} /> // Include the header of your page
        },
        navigation
      ),
    screen: DummyPage // Include your main component
  }
  // Do this again for every page of your application module
});
```

When you write your components, it's a good practice to expose props types (in the Typescript way):

```typescript
export interface IDummyPageDataProps = {/* ... */}; // Props
export interface IDummyPageEventProps = {/* ... */}; // Function passed as props. Start with "on" prefix ("onClick", "onExit", ...)
export type IDummyPageProps = IDummyPageDataProps & IDummyPageEventProps;
interface IDummyPageState = {/* ... */}; // No export, intrinsic React state is private

export class DummyPage extends React.PureComponent<IDummyPageProps, IDummyPageState> {
  public render() {
    return <Text>Hello world !</Text>;
  }
}
```

> Even if it's advised to make dumb components *Redux-agnostic*, declare different types for the three kind of props makes it clearer for your brain in most cases, because you'll know where do came from you props when you'll be implementing you component.  
> You can also only define two types, for dataProps and eventProps, or be free to declare types the way you want.

---

> If you're using Redux state, consider using React component state in cases where Redux is not useful.
> Some data have no meaning without it's component or have no incidence on other components (typically display state), and have no reason to be in the Redux's store.

### 3. Create your application module declaration

Create a `index.ts` file at the root of your application module folder : 
```typescript
import config from "./config";
import mainComp from "./navigator"; // or use your custom main component

// Main component
export const root = mainComp;

// Route
export const route = userConfig.createRoute(root);

export default {
  root,
  route
};
```

### 4. Register your application module in Mobile Framework
In `/app/AppModules.ts`, add an array entry for your brand new application module : 
```typescript
export default [
  // [...]
  {
    // Assuming our application module folder name is "dummy"
    config: require("./dummy/config").default, // points to your `config.ts`
    module: require("./dummy").default // points to your `index.ts`
  }
];
```

