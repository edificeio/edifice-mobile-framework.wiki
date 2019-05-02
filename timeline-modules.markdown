# Timeline modules

The Timeline application module is a way to print some events of the Entcore Timeline.
The Mobile Fromework Timeline is a Facebook-inspired view where each notification can be interactive.
Unlike the Entcore Timeline, here preview of concerned content is added to each notification, and the user can read the entire corresponding content just by touching it.

*Note : Mobile Framework Timeline only print the latest notification about a resource. From the user's eye, these news can move to top when the resource is updated, unlike Entcore Timeline, who print a news notiication on each update without hide the old one.*

Timeline modules are **plugin-ins** that are added to the Timeline application module, to extend what type of timeline notifications can be handled.

A timeline module work at two levels : it tells how data is presented in the timeline, and how it's presented on the details view.

Implement a new Timeline module is currently made within the timeline application module and is made by declare a new data type that will generate a url or a html content to show to the user.

*Note : The application backend code must be send a `preview` property in the notification data of your timeline notification.*