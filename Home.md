# Executive Summary
# An Android Real-Time Group Location App for Hen Parties
## 1.1	Background
In recent years the hen/bachelorette party has grown from a night out with the girls to a full blown weekend away and in some cases a mini holiday abroad. When we consider that (CentralStatisticsOffice, 2016) 44% of women are worried about becoming a victim of crime coupled with the uncertainty of being in unfamiliar surroundings we, can see how it is massively important for the group to be able to stick together .This is something that women have instinctively been doing for years, although with the consumption of alcohol is added to the mix it can become difficult to keep track of everyone, especially in large groups .
## 1.2	Aims
This application is an attempt to give peace of mind through safety in numbers by enabling to locate one another when needed. The value of this type of system can be seen when we consider comments made by David Lisak, Ph.D. an associate professor of psychology at the University of Massachusetts & Karen J. Terry, Ph.D. an associate professor at John Jay College of Criminal Justice.
(Cosmopolitan.com, 2009)
> “A predator is looking for the most vulnerable prey," explains David Lisak, PhD, an associate professor of psychology at the University of Massachusetts at Boston and the most vulnerable prey, whether wild animals or chicks out for a good time on Saturday night, is the creature who has wandered away from the pack.”

> “Being out there alone compounds the dangers that already exist on the party circuit.” The person at greatest risk to become a victim is someone who is alone late at night and is also under the influence of drugs or alcohol,” says Karen J. Terry, PhD, an associate professor at John Jay College of Criminal Justice and the author of Sexual Offenses and Offenders”.

The proposal is for the development of an android application that will allow users to get real time location of each person in the group. The application will have three functionalities locate friends, send SOS message to the group, and to get directions to the place they are staying. 
 
 
## 1.3	Technologies
This application will be developed using Android Studio IDE. The application will take advantage of Google Maps extensive API’s to achieve the applications main location functionality with the phones built in GPS. To facilitate inter app communication and live stream update of the map and locations this app will use PubNub a real time live stream network.
### 1.3.1	Android Studio IDE
Android studio is the official IDE for android development. Android studio was released by google as the premier IDE for android taking over from Eclipse. Since its release google has discontinued the Android development tool plugin for Eclipse so for this reason and to avoid any other issues relating to google lack of support for other IDE’s this project will be developed with Android studio. Other reasons the IDE was chosen according to (Duckett, 2014) Android Studio will offer developers a Gradle build environment and an improved user interface designer, as well as a better memory monitor and improved string translation editor.

### 1.3.2	Google Maps API
The google maps API will be utilised in conjunction with the phones built in GPS in order to enable the application’s main location functions. Although Google Maps is the most well-known mapping API It was necessary to investigate and compare two other major players in this domain Map Box API and Open Street Map. The criteria needed for this apps mapping are:

1.	Initial investment free 
2.	Well Documented  
3.	Good Usability
4.	Location Tracking

 
 
Open Street Map was completely free due to the open licence according to (Deep, 2015) the API has limited ability for location tracking and further investigation revealed that the documentation was not on par with the other two options. Although MapBox meets all the criteria above Google maps was chosen for the app for two reasons. 

1.	Pricing according to their website (Mapbox, 2016) free mobile apps can avail of 50,000 map views / mo., or 50,000 mobile users / mo. when compared to google maps (GoogleMaps, 2016) offer unlimited free. Due to the fact that this app will take advantage of the google web services API this reduces to 2500 free requests per day, which works out at 70,000 for a 28 day month.

2.	Documentation, google provides extensive documentation on their API’s which will prove useful during development also the assumption was made hat as android is a google operating system this would further reduce any compatibility issues that may arise from using third party API’s.

### 1.3.3	PubNub API
PubNub is a cloud based real time data stream network based on a (IaaS) model with rich API documentation. The purpose of this type of network is to allow the  application to be deployed without the need to manage infrastructure, this being a huge task when considering server management, database management and web socket protocol, which would be the choice of protocol due to (Engineyard, 2016) its increased Client and Server Communication Efficiency. PubNub will allow each instance of the app to communicate in real-time this will enable users to find each other on the google map while also enabling the SOS feature of the app a messaging feature. PubNub will allow this project to focus more on the development of the app as opposed to Infrastructure and provide a viable platform for scalability if necessary according to: 
 
(PubNub, 2013). 
As complex as it is, getting realtime functionality developed is only 25% of the challenge.  When you start dealing with high traffic, operational and scaling challenges kick in.  Deploying and scaling a reliable realtime system involves a complex set of operations and orchestration hurdles.  Over time, over 75% of your time and budget will end up focused on scaling and maintaining a self-hosted realtime system.
As mentioned in the previous section initial investment needs to be free. Pub nub is ideal for purpose as a free account allows up to 100 active users per month with up to 1 million messages. If the app needs to be scaled there are other packages of most interest is the pro transaction based model that would allow the app to be scaled as needs arise. 
 


