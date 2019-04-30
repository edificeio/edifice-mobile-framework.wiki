Application modules
===================

Application modules are independent **add-ons** that can be shipped with the ODE Mobile framework.

> For the moment, application modules are located inside Pocket source code, but we're planning to make then external.

The aim of these modules is to provide a independent specific set of features (ex: conversation or homeworks). Application modules can also be an entry-point to some push-notifications.

Implement an application module needs each of this:
- One (or more) React component(s)
- A navigation configuration

An application module can also use the *Redux store* by defining:
- A reducer
- Some action types
- Some actions ("thunks")

It can use the push-notification feature by:
- Registering the push-notifications preferences
- Having a push-notification routing function

It can use the Timeline feature by providing a *Timeline plugin* aside of it.

And finally, an application module needs a *main configuration and declaration*, and to be *globally registered* in the framework.

This page explain how all to create a application module and how to implement all these features for your custom module.