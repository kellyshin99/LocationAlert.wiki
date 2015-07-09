# Objective 
Location Alert is an app that automatically sends an text to certain (group of) people once you reach a set location. 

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
## Screens
1. First screen: there will be a text field for you to set the location you are going to. There will be a map under the text field to show your destination. An 'ok' button will take you to the next screen. 
2. There is a 'back' and 'ok' button at the top of the screen. Underneath, there is a space that lists the contacts you choose. Underneath that, there is a list of your contacts with a plus symbol next to each one. You can either press the plus button or type in a phone number directly. Selected contacts will appear in a text field above contacts.  
3. The top of the screen will display destination and contacts you are sending your text to. There is also a cancel button above that which will show a popup checking to make sure you want to cancel. Underneath, there will be a map showing your current location (if you have wifi). When you reach your destination, a popup will alert you that you have reached your destination and whether or not the text was successfully sent.

## View/View Controllers/Classes  
-Set Destination VC  
-Select Contacts VC  
-Display View(show destination and contacts)  
-popup?  
-classes: Location, Contacts
## Data Models  
-Location: address  
-Contacts: name, phone number

# MVP Milestones
## Week 3
-design app in Sketch (design UI)  
-talk to instructor about idea/building  
## Week 4
-build in Xcode (write code)  
-add external services (maps and contacts)  
## Week 5
-continue building in Xcode  
-finish mvp by the end of this week  
## Week 6
-test app with users  
-iterate based on their feedback  
## Week 7
-finish iterating based on feedback  
-polish for app store  
## Week 8
-release