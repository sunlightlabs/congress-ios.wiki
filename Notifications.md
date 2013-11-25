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

#### A bill I follow...

* Is acted upon (significant actions only) (bill/action)
* Is voted on (significant votes only) (bill/vote)
* Is scheduled for floor action
    Type: bill/upcoming

#### A committee I follow...

* Has a bill referred to it (committee/bill/referred)

#### A legislator I follow...

* Introduces a bill (legislator/sponsor/introduction)
* Votes (significant votes only) (legislator/vote)
* Sponsors a bill that is scheduled for floor action (legislator/sponsor/upcoming)