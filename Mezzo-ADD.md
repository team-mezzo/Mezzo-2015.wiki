# Objective
**ASSUMING ONE-TIME**
To reduce food waste by providing grocery stores, bakeries, and other food vendors with an easy and quick way to donate to and discover local food banks.

To reduce food waste by matching potential food donors (mainly grocery stores and bakeries) to local food pantries.

Sample pitch 1: Did you know that about 30% of the food produced in America never gets eaten? Isn't that such a waste? There are so many families who have to settle for really unhealthy or nonexistent meals, and the food that could be feeding them just gets thrown away. It turns out a good portion of that waste comes from grocery stores and other food-related businesses with surplus food. Our app is called Mezzo, and what we do is match these grocery stores with leftover, but still-servable food to local food pantries that can pick it up.

Sample pitch 2: Have you ever had to throw out food that you think could have been given to someone in need? You're not alone: a lot of grocery store owners feel the same way about food that they haven't been able to sell and get off their shelves. Just like you, they don't want to throw the food out, but when they try to donate it, they have no idea where to begin – who to call? what non-profits there are nearby? Our app Mezzo lets grocery stores with extra food quickly find local food banks to donate to, thus leveraging the existing network of willing donors to significantly shrink the amount of food that gets wasted

# Audience
**ASSUMING ONE-TIME**
- grocery stores, bakeries, and other food vendors with donate-able surplus food on a semi-regular basis (anywhere from once or twice a week to a few times a month)
   - do not already have regular donations scheduled with any one food bank
- Mezzo specifically targets the managers of these food vendors

# Experience
**similar apps:**
- Feeding Forward - one-time donations but almost no connection btw donor and org
- Community Plates - donations coordinated through website, so no instant notifications

**UX for organizations** *(from the POV of Joe, tri-city’s op’s manager)*
1. Joe hears about Mezzo by word of mouth (or from us initially) and decides to download the app.
2. Signup: Joe will have to input Tri-city’s information, including official email, EIN, location, etc. *(Would be better if Mezzo could figure out info based on name/location - yelp, google maps)*
3. Ideally, we convince Joe to call/email their partner donors (non-recurring) and request that they download Mezzo as well. **INSERT SOME KIND OF ON-BOARDING?** After all emails are sent, Joe will leave the app alone until he receives a notification later.
---
3. At 10:32 am the next day, Joe will receive a push notification: “Jane from Safeway has a donation to offer: [photo] Swipe to see more.”
4. If Joe swipes, a screen will pop up showing a description of the donation along with a photo, the suggested pickup time, location and two buttons: Claim Jane’s donation or No, Thanks. If Joe doesn’t swipe, this screen is the first one that displays when the app is opened.
5. Regardless which button Joe selects, the next screen that appears will be the donationsTVC screen. If Joe selects the donation he just created, it’ll take him to a new messaging screen with Jane, where they can smoothly connect and work out logistics.
6. 30 minutes before the donation’s scheduled pickup time, Joe will receive a reminder in the form of a push notification. Joe will send out one of his food pickup drivers or go out himself to receive the donation. 10 minutes after the donation pickup time has passed, the donation will be marked as completed.
7. Joe and Jane can still keep in touch even after the donation has finished through the messaging feature, fostering long-lasting relationships and allowing Jane to see the impact her donation made on the organization she donated to.

**UX for stores who already donate, but not consistently** *(from the POV of Jane, a local Safeway’s manager)*
0.Jane has already donated to one or two food banks, and they have told her about an app (Mezzo) to help make her side of the process easier. 
1. She downloaded the app when they told her about it, and added her information (name of business, EIN, location)
2. Today, Jane has some surplus food in her grocery store that she would like to donate. She pulls out her phone from her pocket and opens the app, which prompts her to enter a description of her donation, add a photo, and send the request.
3. A few minutes later, she receives a notification that Tri-City Volunteers food bank has accepted her donation and will be arriving in a few minutes. Woohoo! 
4. She realizes that she needs to tell the Tri-City Volunteers driver about how to access the back door of her store, where the donation will be. She opens the app again, and now there is an option to contact Tri-City on her donation details page. She taps the prompt, which leads her to a messaging page where she lets Joe know about the back door.
5. Perfect! Joe’s driver arrives at the arranged time in the arranged place, and the donation pickup goes smoothly.
6. Next week, Jane will open the Mezzo app again to request another donation.

**UX for stores who have never donated**
[tbd]

# Technical
### External Services
- [Yelp API](https://www.yelp.com/developers/documentation/v2/overview)
- [Jiver](http://jiver.io/ios-sdk/) or [PepperTalk](http://developers.getpeppertalk.com/ios/)
- Alarm/Push notification library
- location library, built in GPS

### Screens
**ASSUMING ONE-TIME**
1. (for donors) a field to enter short description (limited character count) of available food donation, time of donation, option to insert a picture, button to send request
2. (for food banks) the current donation request's description and/or picture, location and/or name of the food vendor, and buttons to accept of decline the request
3. (for both) a messaging tab that auto-generates threads based on who the users have engaged in a donation with
  - system generated messages in those threads record the history of donations
  - donors and food banks are free to message each other within the app

SEE SCREEN DRAWINGS FOR [DONOR](https://drive.google.com/open?id=0ByOxu-41auehY2NkdWI4aC16dEE) AND [ORG](https://drive.google.com/open?id=0ByOxu-41aueheGRNM3Q1aFcxQVE) POV AT THE BOTTOM OF THE PAGE


### View/View Controllers/Classes
**DONOR POV**
**Tab Bar Controller:**
1. new donation screen (add a new donation or view the details of your current request)
2. **Navigation Controller**: 
  1. all messages screen
  2. specific message thread screen

**ORG POV**
**Tab Bar Controller:**
1. donations screen
  1. list of all future donations that have been accepted
  2. overlaid: new offer screen with details and ability to claim or decline
2. **Navigation Controller**:
  1. all messages screen
  2. specific message thread screen

### Data Models
see [LucidChart diagram](https://www.lucidchart.com/invitations/accept/0839c9a8-74f1-4731-b555-3d49c55db0d9)
- User -> Donor or Organization (subclasses of User)
  - business or organization name
  - location
  - hours of operation
  - EIN number
- Donation
  - fromDonor
  - toOrg?
  - time
  - description
  - photo (optional)
  - status of donation (pending, accepted)

# MVP Milestones
### Week 3
- contact potential donors + organizations
  - find potential donors and begin reaching out to introduce them to our product and get feedback
  - reach out to more local organizations like Tri-City
- paper prototype + test
- create more detailed wireframes
- review container view implementation
- restructure storyboard + initial VC’s
- set up prototype users (org + donor) for demos

### iOS Dev Camp
- set up container view
- work on new donation offer screens for both org + donor
- start donation handler
- simple revised pitch deck?

### Week 4
- research Jiver SDK + import necessary frameworks
- high res prototype
- send donation request to nearest food banks
- finish table view display of all donations and finish donation handler
- finalize messaging framework and begin development
- continue contacting donors and organizations
  - video call with potential donors
  - video call with Tri-City
  - video call with 2 organizations similar to Tri-City

### Week 5
- finish messaging feature development (add in system messages)
- work on sign up process
- set up analytics
- research Yelp API if time
- solidify group of testers (3 orgs + 3 donors)

### Week 6
- touch base with testers: run thru app with users
- last minute bug fixes
- **PILOT STARTS** on Wednesday (flexible)

### Week 7
- incorporate feedback from pilot
- continue researching and potentially implementing Yelp API
  - incorporate business hours to filter which food banks get contacted
  - location of business during signup can be automatically searched

### Week 8
- incorporate feedback from pilot
- work on submitting to app store, search engine optimization
- prepare pitch materials for Demo Day 
- practice pitch