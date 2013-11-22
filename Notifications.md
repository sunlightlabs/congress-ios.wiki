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

* Action is taken on a bill I follow (significant actions only)
* A vote is taken on a bill I follow (significant votes only)
* A bill I follow is scheduled for floor action

#### For *committees* you follow

* A bill is referred to a committee I follow

#### For *legislators* you follow

* Someone I follow sponsors a bill that is scheduled for floor action
* Someone I follow introduces a bill
* Someone I follow votes (significant votes only)
