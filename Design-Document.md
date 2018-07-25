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
  - `prepTime: Double`
  - `isSleeping: Bool`
​
## Views
- MainView
- BedtimeReminderOptionsTableViewCell
​
## Controllers
- MainViewController
- SettingsTableViewController
- BedtimeReminderOptionsViewController
​
## Other
- CoreDataHelper
- Date+convertToString
​
# Weekly Milestone
## Week 4 - Usable Build
- Wednesday
  - 9:30 - 10:00
    - create object on settings storyboard
  - 10:00 - 11:00
    - create Core Data model for bedtime
  - 11:00 - 12:00
    - save picked bedtime to model
  - 1:00 - 2:00
    - create bedtime reminder options on storyboard
  - 2:00 - 3:00
    - save picked reminder option to model
- Thursday
  - 9:30 - 10:00
    - create sleep/reset button on storyboard
  - 10:00 - 11:00
    - pseudocode sleep/reset toggle logic
  - 11:00 - 12:00
    - implement sleep/reset toggle logic
  - 1:00 - 3:00
    - research notifications feature
- Friday
  - 9:30 - 10:00
    - review research
  - 10:00 - 11:00
    - implement notifications for bedtime
  - 11:00 - 12:00
    - implement notifications for bedtime reminder
  - Afternoon
    - debug and user testing
​
## Week 5 - Finish Features
- Monday
  - 9:30 - 12:00
    - debug usable build
    - implement user testing notes
  - 1:00 - 2:00
    - pseudocode regular notifications after bedtime
  - 2:00 - 3:00
    - implement regular notifications after bedtime
- Tuesday
  - Morning
    - catch up on work
  - 1:00 - 2:00
    - find suitable color scheme
  - 2:00 - 3:00
    - implement color scheme for home screen toggle background
​
## Week 6 - Polish
- color scheme
- sans-serif font family
- images
- arrange design/layout