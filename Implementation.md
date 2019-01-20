# Implementation
This section is intended to detail the process of how the application prototype has been developed and will outline how the evolution of the App through each iteration. 

## Iteration 1
The first step in the process was to build a basic login screen so the user could enter a user name and create a Group Key that is, in essence, the password that is used for others to join the same group.

### Login Screen
The login screen is comprised of Text Views to display text to the screen and edit Text views that allow the user to enter data to the app the Java logic in the login activity will take the input and set it in shared preferences an Android class that allows the storing of basic data types This information as stored for use in the other functions of the app in later iterations. 
The screen also has a Join button the when clicked will invoke the methods to handle the data and launch the main home screen activity of the app.

![login](https://github.com/ABrannigan/herecomethegirls_android/blob/master/login.png)

## Iteration 2
The next step in building this app was to create the main home screen where the user could select from featured options as laid out in the design document. As the main feature of the app is location tracking the focus of this iteration was on getting this built and running.

### Home Screen
The home screen was developed using XML for the display with underlying logic written in Java. The screen itself is made up of a listView of buttons each of which has an on Click listener that when pressed will launch the corresponding activity. In essence, this means that each activity corresponds to a different screen in the android application.

![home](https://github.com/ABrannigan/herecomethegirls_android/blob/master/home.png)


### Tracking Screens Share/locate
The app has two similar screens for sharing your location and one for viewing the location of each person in the group.
The tracking screen is implemented using google maps API in conjunction with PubNub API. Each of the screens is comprised of a google map fragment with a share or locate button located at top right-hand side in the action bar.
For sharing once the share button s clicked the device subscribes to the PuBNub begins to transmit location data over the channel to google maps.
For locating once the find friends button is clicked all location data that is being broadcast on the channel is received and is tracked using google maps polyline function to update the maps and also indicated by google marker function. 
To ensure only the location of the group the user is a member of is viewable the secret group key that the user assigns at login is used for the channel name. This means that only location transmitted on this channel will be accessible.

![tracking](https://github.com/ABrannigan/herecomethegirls_android/blob/master/tracking.png)

## Iteration 3
Iteration 3 focused on adding chat functionality to the app in the form of a wall where each message on the wall will be broadcast to all members of the group.

### Chat Screen
The chat screen subscribes to the channel with the Group key and listens for incoming messages. 
The chat screen is using a listView that is populated with a custom Array adapter which takes in a list of objects and loads as list items. In this case, the object is the class ChatMessage that has the time the message and name of the sender to be displayed to the user. 
 The editTextView to allow users to input message data this data is then sent over the channel when the send button is clicked it invoke the sendMessage method this method creates a Chat message from the data inputted and calls the ArrayAdapter to add the message to the screen as outlined above. 

![chat](https://github.com/ABrannigan/herecomethegirls_android/blob/master/chat.png)
 
## Iteration 4
With the main functionality of the project completed the next step was to enable users to invite friends to join and download the application. In order to achieve this goal, the app implemented android firebase invites API this allows users to send invites via email and text message.

### Send Invite Screen
In order to implement the invite function, the Invite button was added to the main home screen of the application, therefore, the logic to handle invites was added to the main activity. This amounted to two methods.
When the button is clicked it invokes the onInviteClicked method which launches the send invite screen with the pre-written message loaded with the username and the group key and a link to download the app from the Android app store. 
When send invite button is clicked firebase handles the sending of invites.
Once the message is received by the new user they can follow the link download the app create a username and join the group by using the group key.

![invite](https://github.com/ABrannigan/herecomethegirls_android/blob/master/invite.jpg)


6.4.2	Iteration 5
The final iteration of the application based solely on the aesthetics of the application. By following Google design guidelines the app has transformed as outlined below.  

![ui](https://github.com/ABrannigan/herecomethegirls_android/blob/master/ui-it1a.JPG)

![ui](https://github.com/ABrannigan/herecomethegirls_android/blob/master/ui-it2a.JPG)


![ui](https://github.com/ABrannigan/herecomethegirls_android/blob/master/ui-it1b.JPG)

![ui](https://github.com/ABrannigan/herecomethegirls_android/blob/master/ui-it2b.JPG)








