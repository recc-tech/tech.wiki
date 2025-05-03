## Introduction

This article is meant to structure the creation of new events on Church Online Platform. If you would like to create events on BoxCast, see the articles for [[creating live events on BoxCast|Creating Live Events on BoxCast]] or [[creating rebroadcasts on BoxCast|Creating Rebroadcasts on BoxCast]].

## Table of Contents

- [Checking existing events](#checking-existing-events)
- [Scheduling new events](#scheduling-new-events)

## Checking Existing Events

1. Navigate to the "Services" page on Church Online Platform (https://riversedgemtl.online.church/admin/services).
![COP Services](https://github.com/recc-tech/tech/assets/104727978/713b9749-79fd-4e50-9f65-f264bb514623)

2. Next to the event you want to check, click "View Content".

3. The main service should be set up as follows.
![COP Main Service](https://github.com/recc-tech/tech/assets/104727978/16dd62ba-00c7-47f4-b994-f1ff3f05719d)

4. The rebroadcasts should be set up as follows.
![COP Rebroadcast Service](https://github.com/recc-tech/tech/assets/104727978/ae172a90-8ce1-44b0-903f-e871b2228134)

## Scheduling New Events

> :bulb: Note :bulb:
>
> Unlike with BoxCast, it is not necessary to create discrete events for different kinds of content. 

1. Go to the "Services" tab in admin mode (https://riversedgemtl.online.church/admin/services).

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

The easiest way to find the embed code is to look at a previous service on Church Online Platform.
Alternatively, the code can be found on BoxCast:

1. Log in to BoxCast using the owner account (lorenzo@riversedge.life).
2. Go to the "Embed" section.
3. Select the media type "Broadcasts," the filter "All," the integration method "JavaScript," and the layout "Player."
4. Copy the embed code.

> :warning: __Important!__  \
> Also, ensure that the video starts at least 5 minutes before the service begins. This is so that the five minute countdown is streamed to end users, and so that those who attend the online event early have something to watch. Even if no content is being actively received and transcoded by boxcast, the embed code is dynamic and will inform users that the stream has not yet started, but will momentarily. 

For our purposes, the event has been sufficiently configured. At the scheduled time, the event will "open" and will pass through the embedded live stream to viewers. Only those viewers who have made an account on the platform will be able to participate in the event's public chat. 

If you would like to learn more about the other configuration options available on the platform, please click [here](https://support.online.church/l/en) and reference their support documentation. 
