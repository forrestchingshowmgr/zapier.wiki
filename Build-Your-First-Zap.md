_After completing the [[Prerequisites]] and [[Connect Your Accounts]] sections, you are now ready to Build Your First Zap._

_This requires that you have also connected to a Slack account in Zapier_

_In this 10 minute tutorial, we will build a Slack channel together that streams Director bookings._

_This will be a great place for your Pre-Production team to discuss who they need on which productions, accessible in real-time on their web and mobile devices._

***

![](http://showmgr.com/wp-content/uploads/2018/06/zapier-slack-bookings-channel.png)

# The Zapier Process

Every Zapier integration follows this logical workflow:

1. Trigger
2. Filters
3. Actions

An event of some sort (i.e. new booking in ShowMgr) occurs which fires off a **Trigger**.  Zapier receives this data and runs it through **Filters**.  If it is deemed that the Zap should continue, a string of **Actions** are set in motion (i.e. send a message to Slack).

To get started, click the bright Make A Zap! button in your Zapier account's upper navigation

![](http://showmgr.com/wp-content/uploads/2018/06/zapier-makeAZap.png)

For our Director Bookings channel, let's start by setting up the ShowMgr Trigger.

## Trigger

### Fire a trigger on a ShowMgr new booking
![](http://showmgr.com/wp-content/uploads/2018/06/zapier-slack-bookings-channel-showmgrTrigger.png)

When you Make A Zap!, you will first set up a Trigger. Notice that after selecting the ShowMgr.com app, you are presented with some choices: Updated Order Attribute, Created Order Booking, et. al.

> As the Product Team continues to develop this app, we will add more triggers +1

For our Director Bookings Channel, we don't want to clutter our stream with every single booking made. Let's build a filter to only show Director bookings.

## Filters

### Only continue if booking is for a Director

![](http://showmgr.com/wp-content/uploads/2018/06/zapier-slack-bookings-channel-directorFilter.png)

ShowMgr Triggers send a handful of useful data to Zapier such as titles, names, dates, and URL's. These are made available to you in the Zapier UI as you build your logic.

For our Director Bookings Channel, we only want to send a Slack message if the booking is for a director. In our instance's configuration, Booking Element Name also denotes the resource (e.g. `(DIRECTOR - FTE) Caldwell, Chelsea`).

> Alternatively, the Order Booking Created trigger includes Booking Element Generic.  i.e. `DIRECTOR - FTE` which pulls from your Resources configuration

With this filter set, any new booking whose Booking Element Name does not contain `DIRECTOR` is filtered out and the Zap exits with no action.

For our Director Bookings Channel, if we validate that the booking is for a Director, we should continue.

## Actions


### Convert date to friendly format
If you've followed along in your own Zapier account, you'll notice that ShowMgr Triggers offer tons of data for use in your Zaps. However, they may not be formatted in the most eye-pleasing way.

Rather than requesting/waiting for API developer work, the Zapier UI enables any person with a little savvy to do so themselves immediately.

ShowMgr Triggers send dates in as a standard UTC timestamp (`2017-05-31T23:51:00`). For our Director Bookings Channel, we want a friendlier format such as `May 31 23:51 (EST)`.

![](http://showmgr.com/wp-content/uploads/2018/06/zapier-slack-bookings-channel-dateFormatter2.png)

Notice that we've implemented the time format pattern `MMM DD HH:mm` to achieve May 23:51. Not pictured here is that we've also added timezone and set it to always be in EST.

> We love Zapier because they have tooltips placed strategically in their workflows.  i.e. "Learn more here" in the above screenshot. Figuring out time format patterns and other data manipulation tasks is a breeze.

For our Director Bookings Channel, we've added 2 actions to our zap to convert Booking Start Time and Booking End Times into the format described here.

Now that our data is formatted well, let's finally send that message.

### Send message to Slack Channel

![](http://showmgr.com/wp-content/uploads/2018/06/zapier-slack-bookings-channel-slackAction.png)

As we did with the time format, let's Edit Template and assemble the message we want to send. We've picked and chosen different data from our Trigger and 2 Actions (the reformatted dates) so that our message comes together like so:

`(DIRECTOR - FTE) Caldwell, Chelsea was booked from  Apr 15 11:30 to Apr 15 23:00 (EST) on  Championship Golf Tournament 2018 Day 5: https://globalmediagroup.showmgr.com/Home/Main/#Orders/753547/3`

This message quickly tells us Who the director is, When he/she is booked, What production, and Where to click to edit in ShowMgr (the URL).


## Turn It On

We are finished!  Turn on your Zap and the Director Bookings Channel is now live!

![](http://showmgr.com/wp-content/uploads/2018/06/zapier-slack-bookings-channel.png)

***

# What's Next?

This Director Bookings Channel tutorial serves as just a small peek into the ShowMgr Zapier app. This exact tutorial can be applied to any element.  Some other quick ideas:

* Asset Check In/Out Channel - stream all status changes to Asset bookings
* Facility Bookings Channel - stream all status changes to Facility bookings

> The ShowMgr Product Team is actively finding new and creative ways to leverage our Zapier app.  Have an idea? Please reach out to us at moreinfo@showmgr.com !