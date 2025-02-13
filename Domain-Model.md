## Domain Model
![image](https://github.com/user-attachments/assets/aac09d6a-4dde-4032-b5ba-7e76e370182b)
![image](https://github.com/user-attachments/assets/01f742e0-8e8a-40ab-bec6-ed45923d2c46)


## Entities
1. User.
2. Trainer.
3. Training Plan.
4. Exercise.
5. Payment.
6. Subscription Plan.
7. Community.
8. Notifications.
9. Profile.
10. Progress Tracking.

## Relations
* **User-Progress Tracking:** An user only have one progress tracking.
* **User-Profile:** An user only have one profile.
* **User-Notifications:** An user could have multiple notifications.
* **User-Community:** An user could be part of multiple communities.
* **User-Subscription Plan:** An user only have one subscription plan.
* **User-Payments:** An user could have multiple payments.
* **User-Training Plan:** Multiple users could hace multiple training plans.
* **Payment-Subscription Plan:** A payment only carry one subscription plan.
* **Trainer-User:** A trainer could have multiple users.
* **Training Plan-Exercise:** A training plan could have multiple exercises.

## Business Rules
* A user can only be subscribed to one subscription plan at a time.
* A trainer can only create training plans within his or her area of expertise.
* A user can only track his own progress and not that of other users.
* A user cannot post in the community if they do not have an active subscription.
* A user can only receive notifications related to their training plans and activities in the community.
* A trainer must have at least one registered certification to be able to offer training plans.
* A successful payment must generate an immediate update of the user's subscription status.