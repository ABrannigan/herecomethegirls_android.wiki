# **An Android Real-Time Group Location App for Hen Parties**


# Requirements Specification Document

Author Name:        Adam Brannigan

## Table of contents

1 Introduction

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1  Purpose

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2 Scope

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.3 Interview Questions

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.4 Findings

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.5 Overview of the system

2 User Requirements

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1 User Characteristics

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2 Constraints

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.3 Assumptions and Dependencies

3 Specific Requirements

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1 External Actor Descriptions

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.3 Class Diagram

## 1. Introduction

This section of the document provides an overview of what is included in the following sections. Also the purpose and scope are outlined along with an overview of the system. The detailed system proposal was given to 12 potential users of the system who were subsequently interviewed with the questions outlined in (Section1.4). The answers to these were analysed and necessary changes were made to use case and class diagrams.

### 1.1 Purpose

The purpose of this requirements document is to provide a description of the user requirements for &quot;here come the girls&quot; android location application and describe the purpose of the system. It will define system constraints, interface interactions, user characteristics and dependencies. This document is intended primarily for the developer as a reference in the design of the system.

### 1.2 Scope

&quot;Here Come The Girls&quot; is an android based real time location app for bachelorette parties. The app will allow users to locate one another through the use of the mobile devices built in GPS, Google maps and PubNub real-time technology.

Users can send and receive messages to all members of the group using PubNub API. The user may also get direction to the place they are staying by using the GPS navigation.

The application will be available for free on android store for download.

### 1.3 Interview Questions

- Can you see yourself using this App?
- Can you think of any other use for this App other than the intended use?
- What might keep you from using this App?
- Would you be willing to pay for this App?
- Do you think you can trust this App?
- Have you used any other App similar to this if yes what?
- What types of colour scheme do you imagine an App like this should have?
- Would you feel confident using an app that uses Google Maps?
- Was there anything missing that you would expect from an App like this?
- What feature would you think would improve this App?

### 1.4 Findings

Analysis of the interview response found that a majority of participants agreed that Chat functionality would be something that they would expect from an app like this. It was determined that a chat feature would make potential users more likely to download the app therefore this feature will be added with the displacement of the SOS message function as the chat will negate the need for it. These findings are reflected in the use case diagram iterations in (Section3.2) and the class diagrams in (Section 3.3).



### 1.5 Overview of the system

The mobile application will need to communicate with both PubNub which in turn communicates with Google Maps and the Local GPS device in order to provide location information. Each device can send and receive location information allowing users to find one another on the map and get direction as needed. This information will be displayed to the user in a map view.

The device will communicate with PubNub in order to post and read messages that will be available to all devices within the group. This functionality will be displayed in a message board view on the device.

Since this application is not data-centric there is no need to store much data so the need for a data base is circumvented as and data that needs to be stored can be done so using PubNub and locally.

## 2 User Requirements

### 2.1 User Characteristics

The target users for this application will be women with an average age of 33 years with professional occupations as according to [CITATION Cen17 \l 6153] the average age of brides in Ireland as of 2015 is 33.3 and the highest number of marriages are of people of a professional background although not all users will fall within these parameters this target audience will give the largest group to base the application design.

### 2.2 Constraints

The application is constrained by the device internet connection as without sufficient connection the app will not be able to send or receive messages furthermore without an internet connection the app will be unable to view location data.

Another Constraint of the app is the reliance on the built-in GPS signal low signal can have a significant effect on location accuracy.

The app runs on a mobile device which provides its own set of constraints to be considered such as smaller screen size, one screen appears at a time, shorter battery life, slower processor and less memory.

### 2.3 Assumptions and Dependencies

The main assumption of this application is that the app will be running on a device with sufficient hardware resources to run the app. Also it is assumed the device is running a minimum android SDK version 21. If the assumption made are not the case the app may run slow or may not run at all.

## 3 Specific Requirements

### 3.1 External Actor Descriptions

#### 3.1.1 Human Actors

|   | User |
| --- | --- |
| Description | Human user that searches location, sends and receives messages |
| Notes |   |

#### 3.1.2 Hardware Actors

|   | GPS |
| --- | --- |
| Description | Interfaces with Google maps API to provide location information |
| Notes | Must be turned on for app to work &amp; may need device permissions |

#### 3.1.3 Software System Actors

|   | Google Maps API |
| --- | --- |
| Description | Interfaces with application code and PubNub API to send and receive data |
| Notes | Provides the app with map and location functionality |

|   | PubNub |
| --- | --- |
| Description | Interfaces with Google maps API and application code to send messages between devices. Provides the app with IAAS |
| Notes | Allows real-time updates |



### 3.2 Use Case Diagram


 **Iteration 1**

Figure 1

![Figure1]( https://github.com/ABrannigan/herecomethegirls_android/blob/master/fig1.png )


 **Iteration 2**

Figure 2

![Figure2]( https://github.com/ABrannigan/herecomethegirls_android/blob/master/fig2.png      )

#### 3.2.1  Use Case 1

***

**Use Case Description**

**Use Case :** Sign-Up 

**Actor (s) :** User 

**Goal :** Create a user account

**Overview:** | Allow the user to register an account with their details to enable login and store relevant Information |
**Successful Scenario:**
1. User enters the required information
2. System validates information is correct
3. System stores the information in PUBNUB
4. System notifies user account has been created

**Alternative Scenario (s)**
1. System validation returns information entered is incorrect
2. System prompts user to re-enter info or cancel

***
 

#### 3.2.2 Use Case 2

***

**Use Case Description**

**Use Case :** Locate Friends

**Actor (s) :** User / PubNub  / Google maps

**Goal :** Find Location-Friends-Hotel

**Overview :** The user can check the group location in relation to their own location also can get directions back to where they are staying an address that would be created in sign up

**Successful Scenario :**
1. User clicks map button
2. System checks location
3. System returns location to user using pubnub &amp; google maps
4. System returns groups location \&lt;extension point: user wants to return to hotel\&gt;
5. User clicks find hotel button
6. System provides directions to hotel
 
**Alternative Scenario (s)** 
1. User clicks map button
2. No signal System cannot check location
3. System informs user of issue

1. User clicks map button
2. Gps turned off System cannot check location
3. System informs user of issue prompts to turn on gps then continues step 2
 
***


#### 3.2.3 Use Case 3

***


**Use Case Description**

**Use Case :** Chat 

**Actor (s) :** User / PubNub
**Goal :** Send SOS message to the group

**Overview :** User in need of help clicks SOS button the system will send a group wide message where they can locate the SOS sender through the app

**Successful Scenario:**
1. User clicks chat button
2. User brought to Chat message board
3. User Enters message and presses send
4. System sends message through pub nub channel to the group
5. Group receives message
 
**Alternative Scenario (s)**
1. No signal message not sent
2. System keeps trying to send message until successful (last known location)

***


#### 3.2.4 Use Case 4

***

**Use Case Description** 

**Use Case :** Create Group

**Actor (s) :** User / PubNub

**Goal:** To create a group and add friends

**Overview:** User can search for and invite friends to join the group

**Successful Scenario:**
1. user clicks the create group button in the
2. System displays window to create group
3. User  enters in group details and clicks create button
4. System creates group
5. System makes  admin of group
6. User clicks add button
7. The system opens a list of users
8. User clicks checkbox for the users they want to add
9. user  clicks the add/remove button
10. user is added

**Alternative Scenario (s)**

***

### 3.3 Class Diagram

 **Iteration 1**

Figure 3
![Figure3]( https://github.com/ABrannigan/herecomethegirls_android/blob/master/fig3.png       )

**Iteration 2**

Figure 4
![Figure4]( https://github.com/ABrannigan/herecomethegirls_android/blob/master/fig4.png )