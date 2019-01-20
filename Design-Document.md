# Design Document
# An Android Real-Time Group Location App for Hen Parties
## Table of contents
* Introduction
* Purpose
* Scope
* Overview of the system
* Design Considerations

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Assumptions

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Constraints

* Design

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * System view

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Class Diagram

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Activity Model

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Low-level Design

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Sign In Diagrams

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Create Group Diagrams

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Locate Diagrams

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Chat Diagram

* UI Design

## **Introduction**

This section of the document provides an overview of what is included in the following sections. Also the purpose and scope are outlined along with an overview of the system. The next part of this document (Section 2) describes the assumptions and constraints of the system and the system environment. A high to a low-level view of the system is given in (Section 3) with the use of UML modeling. This section also includes basic UI design. The test strategy for the application is laid out In (Section 4).

## **Purpose**

The primary purpose of this Design document is to provide a description of  how  the application will be implemented in accordance with the user requirements spec for &quot;here come the girls&quot; android location application. This documents secondary purpose is to provide a guide for testing and quality assurance. This document is intended primarily for the developer as a reference in the Implementation and testing of the system.

## **Scope**

&quot;Here Come The Girls&quot; is an android based real time location app for bachelorette parties. The app will allow users to locate one another through the use of the mobile devices built in GPS, Google maps and PubNub real-time technology.

Users can send and receive messages to all members of the group using PubNub API. The user may also get direction to the place they are staying by using the GPS navigation.

The application will be available for free on android store for download.

## **Overview of the system**

The mobile application will need to communicate with both PubNub which in turn communicates with Google Maps and the Local GPS device in order to provide location information. Each device can send and receive location information allowing users to find one another on the map and get direction as needed. This information will be displayed to the user in a map view.

The device will communicate with PubNub in order to post and read messages that will be available to all devices within the group. This functionality will be displayed in a message board view on the device.

Since this application is not data-centric there is no need to store much data so the need for a data base is circumvented as and data that needs to be stored can be done so using PubNub and locally.

# **Design Considerations**

## **Assumptions****    

The main assumption of this application is that the app will be running on a device with sufficient hardware resources to run the app. Also it is assumed the device is running a minimum android SDK version 21. If the assumption made are not the case the app may run slow or may not run at all.

## **Constraints**

The application is constrained by the device internet connection as without sufficient connection the app will not be able to send or receive messages furthermore without internet connection the app will be unable to view location data.

Another Constraint of the app is the reliance on the built in GPS signal low signal can have a significant effect on location accuracy.

The app runs on a mobile device which provides its own set of constraints to be considered such as smaller screen size, one screen appears at a time, shorter battery life, slower processor and less memory.



# **Design**

This section gives an overview of the entire system through the use of the Class Diagram [(Figure 1)] and the System Activity Model (Figure 2) outlined in (Section 3.1). Although class diagrams are generally considered low level view it is appropriate in this case to show all attributes, operations and constraints of the system as a whole. The activity model (Figure 2) depicts the overall control flow of the system and its processes. A low level view of the system is given in (Section 3.2) with the use of sequence diagrams showing interactions between objects and Activity Diagrams to further illustrate control flow based on Use Cases.

## **System view**

### **Class Diagram**



**Figure**  **1**
![fig1](https://github.com/ABrannigan/herecomethegirls_android/blob/master/dfig1.png)

### **Activity Model**

**Figure**  **2**

![fig2](https://github.com/ABrannigan/herecomethegirls_android/blob/master/dfig2.png)

## **Low level Design**

### **Sign In Diagrams**

**Figure**  **3**

![fig3](https://github.com/ABrannigan/herecomethegirls_android/blob/master/dfig3.png)
	
**Figure**  **4**

![fig4](https://github.com/ABrannigan/herecomethegirls_android/blob/master/dfig4.png)
	
### **Create Group Diagrams**

**Figure**  **5**

![fig5](https://github.com/ABrannigan/herecomethegirls_android/blob/master/dfig5.png)
	
**Figure**  **6**

![fig6](https://github.com/ABrannigan/herecomethegirls_android/blob/master/dfig6.png)
	
### **Locate Diagrams**

**Figure**  **7**

![fig7](https://github.com/ABrannigan/herecomethegirls_android/blob/master/dfig7.png)
	
**Figure**  **8**

![fig8](https://github.com/ABrannigan/herecomethegirls_android/blob/master/dfig8.png)

### **Chat Diagrams**

**Figure**  **9**

![fig9](https://github.com/ABrannigan/herecomethegirls_android/blob/master/dfig9.png)
	
**Figure**  **10**
![fig10](https://github.com/ABrannigan/herecomethegirls_android/blob/master/dfig10.png)
### **UI Design****       

#### **1 st Iteration**

![](https://github.com/ABrannigan/herecomethegirls_android/blob/master/ui-it1a.JPG)

![](https://github.com/ABrannigan/herecomethegirls_android/blob/master/ui-it1b.JPG)


#### **2nd Iteration**

![](https://github.com/ABrannigan/herecomethegirls_android/blob/master/ui-it2a.JPG)

![](https://github.com/ABrannigan/herecomethegirls_android/blob/master/ui-it2b.JPG)
