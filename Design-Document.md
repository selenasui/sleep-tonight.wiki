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
  - `hasNotifs: Bool`
- `Notification`
- `ColorTheme`
​
## Views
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
- UIColor+ST
- UIButton+pulse
- UIView+setGradient

# Designs
![Prototype](https://scontent-sjc3-1.xx.fbcdn.net/v/t1.15752-9/s2048x2048/37982898_2078329659086263_4917092900803706880_n.jpg?_nc_cat=0&oh=7f314f2721c69ca0fd8adfa308391877&oe=5BC708C2)
![Settings Icon Design](https://scontent-sjc3-1.xx.fbcdn.net/v/t1.15752-9/s2048x2048/38731254_236131177037380_166163965330587648_n.jpg?_nc_cat=0&oh=c093cd86e1c6ec0252f5b47449ac98d2&oe=5C0722A2)
​
# Weekly Milestone
## Week 4 - Usable Build
- Wednesday
  - 9:30 - 10:00
    - create object on settings storyboard
    - create Core Data model for bedtime
  - 10:00 - 11:00
    - save picked bedtime to model
  - 11:00 - 12:00
    - create bedtime reminder options on storyboard
  - 1:00 - 2:00
    - save picked reminder option to model
  - 2:00 - 3:00
    - create sleep/reset button on storyboard
- Thursday
  - 9:30 - 10:00
    - toggle sleep/reset button
  - 10:00 - 12:00
    - research notifications feature
  - 1:00 - 2:00
    - implement notifications for bedtime
  - 2:00 - 3:00
    - implement notifications for bedtime reminder
- Friday
  - 9:30 - 10:00
    - debug notifications
  - 10:00 - 11:00
    - implement persistent notifications after bedtime
  - 11:00 - 12:00
    - debug UI
  - Afternoon
    - debug and user testing
​
## Week 5 - Finish Features
- Monday
  - Morning
    - debug usable build
  - Afternoon
    - implement user testing notes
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