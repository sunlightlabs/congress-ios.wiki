Notifications will be based on entities:

* bills
* committees
* legislators

Subscription to notifications will be based on the entities that are followed.


### Process

1. Fetch incoming data
1. Match against subscriptions
1. Generate queued notifications
1. Batch notifications
1. Send notifications

Notifications (batched and unbatched?) will be stored and able to be recalled for display in-app. Add screens for each type of notification.

### Types of notifications

#### For *bills* you follow

* activity on the bill (all activity, or only important stuff?)
* votes on the bill

#### For *committees* you follow

* when a bill is referred to the committee
* when a hearing is scheduled

#### For *legislators* you follow

* when legislator sponsors a bill
* when legislator votes

