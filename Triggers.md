![](http://showmgr.com/wp-content/uploads/2018/06/zapier-showmgrToSlack.png)

# What is a Trigger?
A Trigger is an **outbound** event from ShowMgr.  e.g. If a new booking is created in ShowMgr, the OrderBooking_CREATE trigger is fired to Zapier.  You can then integrate with this trigger to create a new message in your Slack channel.

# List Of Triggers

> Pro Tip: The frequency of the below events is high. Be aware of your Zapier account's usage cost and be sure to test your filters in your Zapier sandbox before pushing live to production

## New Order
Fires when a new Order is created

### Sample Result

`{
    "project_name": "Webhook Sample Project",
    "num": 111111,
    "name": "Webhook Sample Order",
    "project_num": 358356,
    "status_id": 1,
    "start_time": "2016-12-25T02:00:00",
    "last_modified_date": "2016-12-25T02:00:00",
    "order_class_id": 2055,
    "order_class_name": "SampleClass",
    "customer_external_id": "25",
    "code": "15X033",
    "status_name": "Requested",
    "end_time": "2016-12-25T05:00:00",
    "sys_division_name": "Testing",
    "sys_division_id": 62,
    "attributes": [
        {
            "name": "Priority",
            "last_modified_date": "2016-12-25T02:00:00",
            "value": "High",
            "attribute_id": 6,
            "order_num": 358848,
            "type": "Select"
        }
    ],
    "desc": "This order is a sample of the order data received on GETs.",
    "customer_id": 564,
    "customer_name": "The Santa Clause 5"
}`

***

## Created Order Booking
Fires when a new Element Booking (i.e. Resource, Facility, Asset, Service, Package) is created

## Deleted Order Booking
Fires when a Booking is deleted

## Updated Order Attribute
Fires when any existing attribute is updated on an Order

## Updated Order Contact
Fires when any existing contact is updated on an Order

## Updated Order Status
Fires when an existing Order's status is updated

## Updated Order Booking Status
Fires when an existing Booking's status is updated