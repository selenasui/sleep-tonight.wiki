# Sleep Tonight
The app encourages users to sleep at a consistent bedtime with persistent notifications if the user is up past their bedtime.
​
## Audience
Anyone of all ages who procrastinate sleeping daily and regret their decisions in the morning can use this app.
​
## Experience
A user opens the app and sets up their bedtime and other options. Before going to sleep, the user opens the app to stop the app notifications.
​
# Technical
## Models
- `Bedtime` Core Data model
  - `time: Date`
  - `prepTime: Date`
  - `isSleeping: Bool`
​
## Views
- MainView
- BedtimeReminderTableViewCell
​
## Controllers
- MainViewController
- SettingsViewController
​
## Other
- CoreDataHelper
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- set bedtime option
- bedtime reminder option
- sleep/reset button
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- implement notifications
- option for regular notifications after bedtime
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- color scheme
- sans-serif font family
- images
- arrange design/layout