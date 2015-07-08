# Objective
Trext is an app that lets people automatically notify their contacts when they have arrived at a certain location via text.

# Audience
* audience use cases:
  * teens who have growing transportation independence but still need to check in with their parents
  * working-age adults who need to get to time-sensitive work-related meetings
  * young adult friends who are meeting up but coming from different modes of transportation
* don't have a lot of time to set up the app (otherwise they would just text people already)
* mostly teens and youngish adults, so not a lot of disposable income
* pretty open to new technologies

# Experience
1. A teenager who just got her license is driving to school alone in the morning, and her parents want to know that she has arrived safely.
	1. She gets in the car, pulls the phone out of her bag, and opens the app because her parents reminded her to. (It might be nice for the app to ping you every time it notices you've gotten into a car.)
2. An office worker at an insurance company has important meetings two mornings a week with his boss and the rest of his team. The morning shuttle schedule is a little hard to predict, so he wants to let his coworkers know when 
	1. At the start of his trip on the shuttle, he pulls the phone out of his bag and opens the app.
	2. He inputs his coworker's name from his contacts list, and based on his calendar schedule, the app has already suggested the location in the destination field and time of the meeting in the ETA field.
	3. He accepts those suggestions, presses the Go button, and puts his phone away. Now he can focus on his work and getting to his office quickly without having to walk and text or worry about having to explain himself to his boss.

Users should feel freed of burden after they use the app.

*similar apps:*
* Life 360 = all-in-one family and friends app. messaging, automatic checkins, and location tracking all included into one big bundle.
* Yo = simple one-screen layout with big text and bright colors. 
* Google Maps = suggested search results based on presets (Home, Work) and 

# Technical
## External Services
* built in messaging system (iMessage for iOS) or Twilio for SMS
* built in iOS location tracking
* smart sesarch bar for locations
* potentially access to calendar to add suggestions for location and ETA
* potentially redirect to favorite mapping app based on destination

## Screens
1. three text inputs – the person to contact, a destination location, and an optional ETA
	(could cut the optional ETA feature from the MVP, or A/B test with and without)
2. overlay checkmark that confirms that the person has been contacted
	(could just be a push notification, and app screen itself doesn't show confirmation)
3. on the recipient's side, two to three notifications:
	1. ___ has started his trip to ___
	2. (___ is going to be __ minutes late to ___) -- only if ETA field is filled out
	3. ___ has arrived at ___

## View/View Controllers/Classes
## Data Models

# MVP Milestones
## Week 3
*design and UX*
* gather stories and pain points from teens and workers 
* create clickable wireframes
* get 5 target users (ideally who have been interviewed) to use the wireframe and give feedback
* start gathering ideas on color and other UI elements
* map out views and view controller skeletons in Xcode
* identify libraries and other external services to use

## Week 4
*contact and destination*
* continue updating 5 users on progress
* auto-messaging libraries
	* test each function individually without UI: auto message something random to a particular recipient, at a particular location, and at a particular time
	* customize the message content with name of the user and destination
* location search completion
* link to UI with two simple text inputs (phone number of the other person, location search completion)

## Week 5
*contact and destination continued, start ETA*
* continue updating 5 users on progress, start talking about testing logistics
	* set up app analytics
* contact search completion by name
* customize the message content with the location ETA
* add ETA time selector on UI

## Week 6
* begin three week test with 5 users; check in with a short phone call every other day
* continue features from Week 4 and 5 that haven't been completed and bug fixing
* location presets
* polish UI to be big, readable, and simple

## Week 7
* design and develop simple landing page for the app with screenshot, link to download, and example use cases
* continue three week test with 5 users, continue integrating feedback
* add in calendar guesser to grab location and 

## Week 8
* finish three week test with 5 users, continue integrating feedback