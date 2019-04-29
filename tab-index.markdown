Tab index
=========

A Pocket Tab is mainly a combination of components, a state and routes.
In addition to this, Pocket tabs declare some action Types and actions (thunks) to be dispatched to the reducer.

Create a Pocket tab is made by using the `infra/moduleTool.ts` library. This modules works out of the box and you don't have to call it yourself. You just have to declare and export the right items at the right place.

Steps to create a new empty Pocket tab :
1. Create a `config.ts` that store string constants of your Tab: (location is up to you but it's a good practice)

```javascript
import FunctionalModuleConfig from "../infra/moduleTool";

export default new FunctionalModuleConfig({
  name: "user", // your tab's slug. A good practice is to use the folder name
  displayName: "Profile", // your tab's displayed name (i18n key)
  iconName: "profile" // name of the icon family used (in this case, you need two icons : "profile-on" and "profile-off")
});
```
Every other information (reducer name, action types prefix, etc.) will be deduced from the name used. You can also give a specific value (see into moduleTool).

TODO : Make the moduleTool REALLY out-of-the-box and being called automatically.

2. Create a reducer in `reducer/index.ts`: (location is up to you but it's a good practice)

In main cases, your reducer will need action types declared in the `actionTypes` folder, but you can easily create an empty reducer :
```javascript
export const reducer = (state, action) => state;
```
How to build your reducer and his sub-reducers is up to you. The existing one are made with a switch statement, as described in the official Redux documentation (at this time).

3. Create the main React component in `components/<TAB_NAME>Page.tsx`: (location is up to you but it's a good practice)
You can made a simple Hello World comp :
```typescript
export class DummyPage extends React.PureComponent<any, any> {
  public render() {
    return <Text>Hello world !</Text>
  }
}
```
By using typescript is it always a good choice to define types for the props and the state of your component :
```typescript
export interface IDummyPageReduxProps = {/* ... */}; // Props obtained by React-Redux connect() mapStateToProps
export interface IDummyPageEventProps = {/* ... */}; // Props obtained by React-Redux connect() mapDispatchToProps
export interface IDummyPageOtherProps = {/* ... */}; // Other custom props to give manually
export type IDummyPageProps = IDummyPageReduxProps & IDummyPageEventProps & IDummyPageOtherProps;
interface IDummyPageState = {/* ... */}; // No export, it's private
```

**Why use component state and not Redux ?**
=> Don't store anything in Redux store ! Some data that don't have a meaning without it's component or no incidence on other components (typically presentational state) have no reason to be in the Redux store.

Generally, the main component of a tab is a React-Navigation router, but it can be anything you want.
If your component is a navigator, consider write it in `navigator.tsx` file at the root of your tab folder.

4. Declare your module in a new `index.ts` at the root of your tab folder :
```typescript
import userConfig from "./config";
import mainComp from "./navigator"; // or import mainComp from "./components/MainPage.tsx";
import mainReducer from "./reducer";

// Main component
export const root = mainComp;
// Reducer
export const reducer = mainReducer;
// Route
export const route = userConfig.createRoute(root);

export default {
  reducer,
  root,
  route
};
```

5. Declare your modules in `AppModules.ts` :
Add these lines into the Array in `AppModules.ts` :
```typescript
{
  config: require("./<YOUR_TAB_FOLDER>/config").default,
  module: require("./<YOUR_TAB_FOLDER>").default
}
```
Info : Spliting config and module definition is to avoid circular dependencies.

Order has importance, tabs will be displayed in the same order as declared.