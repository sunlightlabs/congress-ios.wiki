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

* **Is acted upon**

    Type: bill/action

    Criteria: */bills* where *last_action_at* > date of last import **and** actions where *acted_at* is greater than date time of last import **and** action *type* is one of "vetoed", "topresident", or "enacted"

* **Is voted on**

    Type: bill/vote

    Criteria: */bills* where *last_action_at* > date of last import **and** actions where *acted_at* is greater than date time of last import **and** action *type* is one of "vote" or "vote-aux"

* **Is scheduled for floor action**

    Type: bill/upcoming

    Criteria: */upcoming_bills* where *legislative_day* is greater than or equal to today.

#### A committee I follow...

* **Has a bill referred to it**

    Type: committee/bill/referred

    Criteria: */bills* where *last_action_at* > date of last import **and** actions where *acted_at* is greater than date time of last import **and** action *type* is "referral" 

#### A legislator I follow...

* Introduces a bill (legislator/sponsor/introduction)
* Votes (significant votes only) (legislator/vote)
* Sponsors a bill that is scheduled for floor action (legislator/sponsor/upcoming)