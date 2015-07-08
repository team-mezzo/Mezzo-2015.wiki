Welcome to the Mezzo-2015 wiki!
# Objective
Sass Me is an app that tracks your average amount of time-wastage and shames you when your productivity drops below a certain point.

# Audience
High School/College students or employed young adults. Any gender. Higher end of the socio-economic scale (have iPhones, laptops and time to waste). Uses Google Chrome/has a gmail.

# Experience (from Bob's POV)
1. High school junior, Bob, downloads the app, because he wants to reduce the amount of time he wastes and a friend told him about Sass Me.
2. **Onboarding**:

     Bob signs up using his gmail, then connects the app to his browser-tracker.

     Progress Screen - progress bar shows 50/50 productive vs procrastinating in gray; highlighted area of screen underneath progress bar with text: "On your laptop in Chrome, try looking something up on Wikipedia." Bob looks something up on Wikipedia and the progress bar shows 100/0 productive vs proc. Highlighted text says, "Look how productive you are! Awesome. Now, check your Facebook in the same browser." Bob checks Facebook, and the progress bar adjusts back to 50/50. Bob stays on FB for too long and the progress bar will move to 45/55 to 40/60...
3. **There are 2 occasions when Bob will open Sass Me**:

     1 - When he's spent more than 45 min's straight wasting time OR when his productive-procrastinating ratio drops below 15-85, Sass Me will send him a sassy push notification. Either "You just wasted X hours. In that time, you could've done Y" (eg. made a good dent into that paper, gone to the local shelter and adopted some abandoned puppies) OR "Your productivity is in the bottom 5% of all users'. Typical."

     2 - When he's pulling an all-nighter to write that entire essay and needs some motivation, he can open Sass Me to view his progress. Sass Me will track the number of words he's written (somehow), and Bob's productivity in the progress bar will receive boosts based on his words/min.

# Technical
### External Services
[Time Tracker](https://chrome.google.com/webstore/detail/time-tracker/mokmnbikneoaenmckfmgjgjimphfojkd?hl=en) (Chrome Extension)
[Web Timer](https://chrome.google.com/webstore/detail/web-timer/ggnjbdfgigejghknieofeahaknkjafim?hl=en) (Chrome Extension)
Word count tracker
Connecting a mobile device to a browser

### Screens
- Signup/Login
- Setup: Connecting laptop tracker to mobile device, one-time process
- Progress/Shaming:

     Top of screen - "progress bar" shows amount of time wasted vs productive

     Bottom of screen - comments on your performance
- Push Notifications: After extended period of time wasted

### Views/View Controllers
- 

### Classes
- TrackerHelper

### Data Models

# MVP Milestones
### Week 3
- research libraries for connecting browser to phone
- continue research
- wireframe, draw up rough data model, get feedback

### Week 4
- set up Parse backend, create project, Cocoapods
- connect Parse backend to project, basic outline of classes
- add prototype user + browser to app delegate
- create progress VC + outline views, autolayout

### Week 5
- create progress bar view, implement drawing + potential update functions

### Week 6
- connect progress bar view to vc w/ outlines of update func's
- revisit outline of TrackerHelper class (parameters + func's)
- start to implement TrackerHelper

### Week 7
- finish TrackerHelper
- connect to TrackerHelper to vc + populate outlined functions
- start login/signup/setup screens

### Week 8
- finish setup screens
- implement sass text box if still have time