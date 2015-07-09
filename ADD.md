# Objective 
Location Alert is an app that automatically sends a text to certain people once you reach a set location. 

# Audience 
The audience will range anywhere from parents who want to know when their children reach their destination safely (or children need to text mom when they reach their destination) to someone who wants to know when their friends reach their meeting place. They will use the app when going somewhere. 

# Experience
Audience will choose to open this app because they need to let someone know when they reach their destination. When it is open, they will set a destination and choose who to text when they reach that destination. This app allows them to not worry about forgetting to tell someone they got to their destination safely. They should feel like they got another thing to worry about off their back. 
Location Alert and Location Alerts are very similar. 

# Technical
## External Services
-maps  
-contacts  
-geolocation API  
-messages (SMS)  
## Screens
1. Set location. Map feature showing current location and destination. 
2. Contacts list to choose who to send text to.  
3. Displays destination and contact to send message to. Map feature shows current location and destination. 

## View/View Controllers/Classes  
-Set Destination VC  
-Select Contacts VC  
-Display View(show destination and contacts)  
-popup?  
-classes: Location, Contacts
## Data Models  
-Location: address  
-Contacts: name, phone number  
-Message: fromContact, toContact, name (of both contacts), phone number, address  

# MVP Milestones
## Week 3 
-paper prototyping  
## Week 4
-design app in Sketch (design UI)  
-build in Xcode (write code)  
## Week 5
-continue building in Xcode  
-add external services (maps and contacts)  
-finish mvp by the end of this week  
## Week 6
-test app with users  
-iterate based on their feedback  
## Week 7
-finish iterating based on feedback  
-polish for app store  
## Week 8
-release