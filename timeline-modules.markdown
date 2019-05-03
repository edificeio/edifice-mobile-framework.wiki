# Timeline modules

The Timeline application module is a way to print some events of the Entcore Timeline.
The Mobile Fromework Timeline is a Facebook-inspired view where each notification can be interactive.
Unlike the Entcore Timeline, here preview of concerned content is added to each notification, and the user can read the entire corresponding content just by touching it.

*Note : Mobile Framework Timeline only print the latest notification about a resource. From the user's eye, these news can move to top when the resource is updated, unlike Entcore Timeline, who print a news notiication on each update without hide the old one.*

Timeline modules are **plugin-ins** that are added to the Timeline application module, to extend what type of timeline notifications can be handled. A timeline module can also describes how to route to it from a push-notification, as an application module does.

A timeline module work at two levels : it tells how data is presented in the timeline, and how it's presented on the details view.

Implement a new Timeline module is currently made within the timeline application module and is made by declare a new data type that will generate a url or a html content to show to the user.

*Note : The application backend code must be send a `preview` property in the notification data of your timeline notification.* Otherwise, all notifications generated without this property won't be sent to Mobile Framework.

## Create a new Timeline module

> Caution : Timeline modules aren't currently designed in a scalable way. This will be rewritten in the future. for now, you need to dig down in Timeline application module to implement your Timeline module.

### 1. Make your notification be received by Mobile Framework

First, you have to include the application name in the request sent to the server, in `app/timeline/actions/storedFilters.ts`, line 3, in the `timelineApps` array. Adds the name that corresponds to the `type` property of your (web) timeline events. This array will be converted to query params.

Then, you must check the excluded notification types in `app/timeline/actions/dataTypes.ts`, line 223.
The `excludeTypes` array contains all types that will be automatically removed from the response of the web Timeline API. Add the ones you need.

### 2. Write a dataType function to handle your notification data

In `app/timeline/actions/dataTypes.ts`, you have to add a new clause in the switch statement declared line 89 to handle your notification data. Use the uppercase name of the application (as it is received in the `type` property of your notification) as the case name.

Your data type case must return an object which contains : 

- `date`: the timestamp of the notification (received as `<notification data>.date.$date`)
- `eventType`: received as `<notification data>["event-type"]`
- `id`: received as `<notification data>._id`
- `images`: a image set to used displayed. 

    ```javascript
        images: signImagesUrls(
          <notification data>.preview.images.map(url => ({
            alt: "",
            src: (url as string).startsWith("/")
              // imported Conf from "/app/Conf.ts"
              ? Conf.currentPlatform.url + url
              : url
          }))
        )
    ```

- `message`: The text preview of this notification. received as `<notification data>.preview.text`
- `senderId`: userId of the sender. Received as `<notification data>.sender`
- `senderName`: display name of the sender. Received as `<notification data>.params.username`
- `url`: The distant url of the resource. This will be used as an identifier to remove doubles.

You may also add an `htmlContent` to set the details view, instead of rely on the `url` to fetch it after.

You are free to add any other properties you could use to display your notification and the resource content.

### 3. Change the display of your notification

Set I18n keys for your event type : `timeline-eventType-<application eventType>` and `timeline-postType-<application type>`.

By default, the Timeline will show the `message` and the `images` you set in the dataType function. On the details page, it will show the `htmlContent`, or if not present, try to load it from the `url`.

You can alter things in `/app/timeline/containers/NewsContent.tsx` to provide more features  to your detailed view (some work has already be done for Schoolbook messages).