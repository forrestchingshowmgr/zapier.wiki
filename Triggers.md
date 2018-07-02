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

### Related External API Method
Order POST

***

## Created Order Booking
Fires when a new Element Booking (i.e. Resource, Facility, Asset, Service, Package) is created

### Sample Result
`{
    "order_description": "This is a sample order for integration events!",
    "link_to_order_worksheet": "https://dev.showmgr.com/Home/Main/#Orders/368804/3",
    "event_type": "order_booking_created",
    "booking_id": 59131,
    "order_id": 368804,
    "order_name": "Integration Sample Order",
    "booking_alert_message": "This assignment has been added to the order.",
    "element_generic": "CAST - HIST",
    "order_created_by": "Washington, George",
    "order_end_time": "2017-05-31T23:51:00",
    "booking_has_alert": false,
    "booking_start_time": "2017-04-26T05:00:00",
    "booking_end_time": "2017-05-31T23:51:00",
    "order_num": 358951,
    "order_status": "Active",
    "element_category": "Resource",
    "booking_status": null,
    "id": 59131,
    "element_name": "Washington, George",
    "order_start_time": "2017-04-26T05:00:00"
}`

### Related External API Method
Booking/{id} PUT

***

## Deleted Order Booking
Fires when a Booking is deleted

### Sample Result
`{
    "order_description": "This is a sample order for integration events!",
    "link_to_order_worksheet": "https://dev.showmgr.com/Home/Main/#Orders/368804/3",
    "event_type": "order_booking_removed",
    "booking_id": 59131,
    "order_id": 368804,
    "order_start_time": "2017-04-26T05:00:00",
    "order_name": "Integration Sample Order",
    "element_generic": "CAST - HIST",
    "order_created_by": "Washington, George",
    "order_end_time": "2017-05-31T23:51:00",
    "booking_has_alert": false,
    "booking_start_time": "2017-04-26T05:00:00",
    "booking_end_time": "2017-05-31T23:51:00",
    "order_num": 358951,
    "order_status": "Active",
    "element_category": "Resource",
    "booking_status": null,
    "id": 59131,
    "element_name": "Washington, George",
    "booking_alert_message": "Active"
}`

### Related External API Method
_The External API does not support Booking/{id} DELETE_

***

## Updated Order Attribute
Fires when any existing attribute is updated on an Order

### Sample Result
`{
    "order_description": "This is a sample order for integration events!",
    "link_to_order_details": "https://dev.showmgr.com/Home/Main/#Orders/368804/0",
    "attribute_name": "Address",
    "order_id": 368804,
    "eventType": "updated_order_status",
    "attribute_modified_by": "George Washington",
    "order_name": "Integration Sample Order",
    "original_attribute_value": "1000 Colonial Pkwy, Yorktown, VA 23690",
    "updated_attribute_value": "3200 Mount Vernon Hwy, Mt Vernon, VA 22121",
    "order_created_by": "Washington, George",
    "order_end_time": "2017-05-31T23:51:00",
    "attribute_modified_date": "2017-07-07T20:21:12.647",
    "order_num": 358951,
    "order_status": "Approved",
    "id": 368804,
    "order_start_time": "2017-04-26T05:00:00"
}`

### Related External API Method
Order/{id}/act/UpdateAttribute PUT

***

## Updated Order Contact
Fires when any existing contact is updated on an Order

### Sample Result
`{
    "business_phone": "800-123-1776",
    "first_name": "George",
    "last_name": "Washington",
    "event_type": "order_contact_updated",
    "order_id": 368804,
    "link_to_order_details": "https://dev.showmgr.com/Home/Main/#Orders/368804/0",
    "order_description": "This is a sample order for integration events!",
    "comments": "Worry is the interest paid by those who borrow trouble.",
    "email": "george.washington@globalmediagroup.showmgr.com",
    "event_message": "Contact Added or Updated!",
    "order_created_by": "Washington, George",
    "order_end_time": "2017-05-31T23:51:00",
    "order_name": "Integration Sample Order",
    "order_num": 358951,
    "order_status": "Active",
    "mobile_phone": "800-123-1789",
    "contact_type_name": "General",
    "id": 23271,
    "order_start_time": "2017-04-26T05:00:00"
}`

### Related External API Method
_The External API does not support Order/{id}/act/UpdateContact PUT_

***

## Updated Order Status
Fires when an existing Order's status is updated

`{
    "order_description": "This is a sample order for integration events!",
    "attribute_modified_by": "George Washington",
    "attribute_name": "Order Status",
    "updated_attribute_value": "Approved",
    "order_id": 368804,
    "eventType": "updated_order_status",
    "link_to_order_details": "https://dev.showmgr.com/Home/Main/#Orders/368804/0",
    "original_attribute_value": "Active",
    "order_name": "Integration Sample Order",
    "order_created_by": "Washington, George",
    "order_end_time": "2017-05-31T23:51:00",
    "attribute_modified_date": "2017-07-07T20:18:00.223",
    "order_num": 358951,
    "order_status": "Approved",
    "id": 368804,
    "order_start_time": "2017-04-26T05:00:00"
}`

### Related External API Method
_The External API does not support Order/{id}/act/UpdateStatus PUT_

***

## Updated Order Booking Status
Fires when an existing Booking's status is updated

### Sample Result

`{
    "order_description": "This is a sample order for integration events!",
    "link_to_order_worksheet": "https://dev.showmgr.com/Home/Main/#Orders/368804/3",
    "event_type": "order_booking_removed",
    "booking_id": 59130,
    "order_id": 368804,
    "order_start_time": "2017-04-26T05:00:00",
    "order_name": "Integration Sample Order",
    "element_generic": "CAST - HIST",
    "order_created_by": "Washington, George",
    "order_end_time": "2017-05-31T23:51:00",
    "booking_has_alert": false,
    "booking_start_time": "2017-04-26T05:00:00",
    "booking_end_time": "2017-05-31T23:51:00",
    "order_num": 358951,
    "order_status": "Active",
    "element_category": "Resource",
    "booking_status": "Assigned",
    "id": 59130,
    "element_name": "Washington, George",
    "booking_alert_message": "Active"
}`

### Related External API Method
_The External API does not support Booking/{id}/act/UpdateStatus PUT_

***