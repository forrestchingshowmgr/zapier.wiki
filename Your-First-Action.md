## What is an Action?
An Action is an **incoming** event to ShowMgr.  e.g. If I send a direct Slack Message to the user "RequestBot" with a specifically formated message, a new ShowMgr Order could be opened.

## Your First Action
Let's try out this use case. When I send a direct Slack Message to the user "RequestBot" with the message `"/t Kevin's Excellent Adventure /d I need to shoot short-form content re: a day in the life of Kevin"`,

I want to then create a new Order with these attributes:

 `{
"hello" : "world",
"aloha" : "braddah"
}`

Details tbd..

## Adding A Filter
This works great! But let's say I am a Post Scheduler and I only want Editor bookings to be displayed in my new Slack channel called "#editor-bookings-only". You can accomplish this with a Filter.

Details tbd..