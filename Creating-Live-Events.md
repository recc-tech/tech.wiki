This guide is meant to structure the creation of new events on BoxCast and Church Online Platform. If you would like to create new events for __rebroadcast-type events__, see the guide for [[creating rebroadcasts|Creating Rebroadcasts]].

# BoxCast
1. Navigate to "Schedule a Broadcast." This is found in the sidebar, underneath "Dashboard."

![BOX Interface 1](https://user-images.githubusercontent.com/43655839/181509921-b42a0303-b137-4529-89a0-600abbff2332.png)

This is the event creation page on the BoxCast platform. It will default to the "Quick Entry" interface, which will be covered in this article. There is also the "Wizard" interface, and the "Bulk" interface. It is not recommended to use these other two interface options. 

## Create events for the Kid's Program / events primarily featuring copyrighted material

1. Name the event `Kid's Connection LIVE: [date]`. When the event is created, the `[date]` will automatically be replaced by the scheduled date of the event. Ignore the Description and Preview Image elements.
2. Set the Source to **Primary RECC Stream**.
3. Set the Video Resolution to **1080p**.
4. Set the Frame Rate to **30fps Max**.
5. Set the Start Date of the event. Typically, this will be a Sunday. Click on the calendar icon to open a date picker. 
6. Set the Start Time to **10:00 AM**.
7. Set the End Time to **10:25 AM**.
8. Toggle the "Make This a Recurring Broadcast" button. Once toggled, recurrence parameters will appear. Events should reoccur **Weekly**, ending after **10** occurrences at most. 

![BOX Interface 2](https://user-images.githubusercontent.com/43655839/181518640-a1691be0-c6e4-4b93-b285-5141c5693d7e.png)

9. Set Broadcast Type to **Public**.
10. Ignore Destinations and Overlays. The Kid's programming is provided by a third-party who only permits streaming their content to our website. 
11. Toggle **Show Advanced Settings**.
12. Toggle **Enable Live-Only**. This will disable a cloud recording of the event on the BoxCast platform. 

![BOX Interface 3](https://user-images.githubusercontent.com/43655839/181520843-938aca65-4b2e-4990-9b42-38039194c7d3.png)

13. Select **Schedule Broadcast** to create the event. Once created, you will be brought to the Broadcast Details page of the first event you created.

14. Validate the event properties on the Broadcast Details page. If something is incorrect, you made a mistake and will have to delete all 10 reoccurring events from Dashboard > Upcoming Broadcasts and follow this section again to recreate the events properly. 

## Create events for the Main Program / events primarily featuring original content


	1. Name the event `Sunday Gathering LIVE: [date]`. The `[date]` will automatically be replaced by the date of the event.
	2. Make the event recurring on a weekly basis
	3. Set the start time to 10:25 AM and the end time to 12:00 PM.
	4. Set the video quality to 1080p @30fps.
	5. Set the source to "Primary RECC Stream."
4. The events should now be visible in the BoxCast dashboard.

> :warning: __Important!__  \
> Facebook, YouTube, and any other destinations should only be added for the event that will contain the Sunday Gathering content. Do ___not___ add them for any event thay contains Children's Ministry content. This is due to a licensing conflict. The copyright holders only allow us to stream such content to our own website. 

> :warning: __Important!__  \
> Do ___not___ check the "Enable Live-Only" box when creating this kind of event. If you enable that option, BoxCast will not record the event as the broadcast progresses. The upshot will be that you will have to upload a local recording, BoxCast will have to transcode this recording, and it will take much longer to set up the rebroadcasts. For example, it will take approximately 20 minutes to upload a local recording, and as transcoding is a 1:1 process it will take at least as long as the local recording's file length for it to be ready for rebroadcast. This may result in you missing the first rebroadcast time slot. The same will go for the Vimeo upload. 

# Church Online Platform
1. Go to the "Services" tab in admin mode. 

![COP Interface 1](https://user-images.githubusercontent.com/43655839/169702280-85f3473f-221a-4934-8009-336523a97dd1.png)

2. Click on "add service time" to create an event

![COP Interface 2](https://user-images.githubusercontent.com/43655839/169703130-37db37ff-af65-4b74-a223-7fab03b37859.png)

3. Create a new event starting at 10:05. Define the date and how the event should repeat. 
4. Once the event is created, click on "edit content."
5. First, give the event a title. Then, define an appropriate duration, ensure public chat is active, and that the chat is active 5 minutes before and after the event. 

![COP Interface 3](https://user-images.githubusercontent.com/43655839/169707820-96886f13-1a9b-4f94-8bae-fb1123e2b963.png)

> :warning: __Important!__  \
> When you define before and after event times for when public chat is active, those values shift the start and end time of the event by the value defined. For example, a 10:05 start time becomes 10:00. 

6. Define the event's video source. Ensure the "embed code" radio button is active. 

![COP Interface 4](https://user-images.githubusercontent.com/43655839/169722573-7c5ad75b-f8d5-4e32-9050-fbe466458326.jpg)

Currently, the global embed code for all events received and transcoded by BoxCast is the following:

```html
<div id="boxcast-widget-dihucxlq2coankbx2iko"></div><script type="text/javascript" charset="utf-8">(function(d, s, c, o) {var js = d.createElement(s), fjs = d.getElementsByTagName(s)[0];var h = (('https:' == document.location.protocol) ? 'https:' : 'http:');js.src = h + '//js.boxcast.com/v3.min.js';js.onload = function() { boxcast.noConflict()('#boxcast-widget-'+c).loadChannel(c, o); };js.charset = 'utf-8';fjs.parentNode.insertBefore(js, fjs);}(document, 'script', 'dihucxlq2coankbx2iko', {"showTitle":0,"showDescription":0,"showHighlights":0,"showRelated":false,"defaultVideo":"next","market":"unknown","showDocuments":false,"showIndex":false,"showDonations":false}));</script>
``` 

This global embed code can be found on the BoxCast platform:

1. Go to the "Embed Media" section on BoxCast.
2. Select "JavaScript" and "Player."
3. Copy the embed code.

> :warning: __Important!__  \
> Also, ensure that the video starts at least 5 minutes before the service begins. This is so that the five minute countdown is streamed to end users, and so that those who attend the online event early have something to watch. Even if no content is being actively received and transcoded by boxcast, the embed code is dynamic and will inform users that the stream has not yet started, but will momentarily. 

For our purposes, the event has been sufficiently configured. At the scheduled time, the event will "open" and will pass through the embedded live stream to viewers. Only those viewers who have made an account on the platform will be able to participate in the event's public chat. 

If you would like to learn more about the other configuration options available on the platform, please click [here](https://support.online.church/l/en) and reference their support documentation. 

