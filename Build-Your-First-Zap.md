_After completing the [[Prerequisites]], you are now ready to Build Your First Zap.  We will build a Slack channel together that streams Director bookings. This will be a great place for your Pre-Production team to discuss who they need on which productions, accessible in real-time on their web and mobile devices._

***

![](http://showmgr.com/wp-content/uploads/2018/06/zapier-slack-bookings-channel.png)

# The Zapier Process
Every Zapier integration follows this logical workflow:

1. Trigger
2. Filter
3. Actions

An event of some sort (i.e. new booking in ShowMgr) occurs which fires off a **Trigger**.  Zapier receives this data and runs it through **Filters**.  If it is deemed that the Zap should continue, a string of **Actions** are set in motion (i.e. send a message to Slack).

For our Director Bookings channel, let's configure a ShowMgr Trigger.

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

For our Director Bookings Channel, we only want to send a Slack message if the booking is for a director. In our instance's configuration, Booking Element Name also denotes the resource (i.e. `(DIRECTOR - FTE) Caldwell, Chelsea`).

> Alternatively, the Order Booking Created trigger includes Booking Element Generic.  i.e. `DIRECTOR - FTE`

With this filter set, any new booking whose Booking Element Name does not contain `DIRECTOR` is filtered out and the Zap exits with no action.

Otherwise, the Zap continues on.  Let's set up the Actions for our Director Bookings channel.

## Actions

### Convert date to friendly format

### Send message to Slack Channel