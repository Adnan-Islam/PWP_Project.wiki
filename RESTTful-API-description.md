``# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

RESTful API Description
 
API (Application Programing Interface) is an interface made with a set of functions that permit access to programmers to gather data or get access to a specific feature of an application, or services. Web API is basically a function that helps to response to clients’ request. Eventually it is an API that is developed employing HTTP protocols. To illustrate, we can simply take the example of restaurant where customer usually order their food and waiter/waitress is responsible to take the order and forward it to kitchen. Following by, kitchen is responsible to make the food ready and handover to waiter. Successively, waiter deliver the food to customer table. Considering this example, we can say waiter act as an API here. Thus, it can be mentioned that Web API is a functionality that works over web provide seamless service, mainly take the customer request and response to that request. 

For RESTful API, it refers to a RESTful web service which is created based on the REST (Representational State Transfer) technology. It is an architectural style that mostly used in communications in terms of web services development. RESTful API uses HTTP requests in different forms to get the data. For instance; GET is used to retrieve a resource, PUT is used to modify the current state of resource, POST is to create a new resource, and DELETE is applied to delete any resource.
 
In case of our Web API – Booking Management System – it provides some functionalities to users such as; adding a new entry or edit already submitted information in order to make a booking or reservation online. Besides, it will assist any event organizer, or anyone wants a booking system with some functionalities that will permit users to make request to reserve a bookable event. We believe after developing this API, we will be able to provide service to real life events or issues which is the fundamental reason to develop this type of API. In our point of view, a developer would like to integrate this API into their application due to its simplicity and performance. Because, developers can use this API to organize any events that requires functionalities of acceptance of receiving request and responding to that request at the same time. By using our API, developer would be able to create an application that will serve intended clients smoothly in their expected way. 

Our API is useful for small companies or start up business as its being generic one. It can be fitted to any reservation system or booking system. This API will bring real time benefits by providing smooth service with low cost. We can ensure that using our API developers would be able to deliver effortless service for their users.  


## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: 
<bloquote>

The API is intended to be used by users and provide some specific functionality to each user. In the environment that the API provides to the users there is a list of users and there is a list of bookables. 

A bookable is something that users can request to make a reservation for or create new ones for other users to make reservations. Each bookable contains detailed information and a reference to the owner user, also it may contain 0 or more additional resources and 0 or more slots for booking. 

Each slot is connected to its owner bookable and represents a time slot for it. It contains information about the date, the time, and the availability of a reservation. After a reservation is done for a slot, the availability becomes false for that slot and it starts keeping a reference to the user who made the reservation.

For completion of a reservation, a user needs to send a request for a specific slot to the owner user of that slot and then the owner user should accept that request. A request has an owner user, a receiver user and a reference to the slot that is wanted to be reserved. 

Users are agents in the environment who performs all the actions on bookables and requests. A user can add a new bookable, edit an existing one, organize slots for a bookable, accept or reject any request made for a slot of any bookable, or make requests for any bookables created by other users. A user can also access the information of bookables or previous requests related with him/her without applying a change on them.
</bloquote>


![](https://i.ibb.co/mGCQR8H/Untitled-Diagram-ERD-Habit-Tracker-app.png)

## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



API uses

Our developed API – Booking Management System - can be used by large number of clients such as; library booking system, appointment reservation, rent-a-car booking system, and so on.
 
Client – 1: For library booking system, our API can be useful. Mostly in library booking system books are classified based on different information such as; field of study, author name, publishing year, genre etc. So, whenever a student would like to reserve a book, s/he can see whether the book is available or not during the expected timeframe. Even if one book is reserved by someone, then others can also see the booking time along with user information. API can also be used for room reservation in library premises.

Client – 2: We also think our API would be useful for any appointment reservation such as; doctor appointment. In terms of visiting a doctor, people can see the available time slot and they can confirm their suitable timing. From the doctor point of view, s/he can set up the available time in the system and can also see how many patients need to be treated each day.

In a smaller picture, our API can be employed to the sector such as; rent-a-car booking, apartment booking. Besides, in a bigger picture, for hotel booking system, trip reservation, flight booking system our API would be very fruitful.  




## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: 
One of the APIs that we are going to inspire its architecture and design in our API is eBay sell and buy APIs. The but APIs allow developers to integrate searching, finding and buying eBay inventory into websites and apps. While eBay’s selling APIs enable retailers and third-party developers to manage all aspects of their eBay business by programmatically integrating with eBay’s selling infrastructure. 
<br>
Older versions of its APIs are using SOAP as a messaging protocol for exchanging structured information, but newer versions are using Rest as their messaging protocols.
<br>
The selling APIs offer two types of operation to developers: 1. Individual operation in real-time 2. Bulk operation. The second one is handy for those who want to upload their abundant merchants in their inventory. eBay has provided a wide list of APIs for third-party clients to take advantage of the website like Account API, Inventory API, Marketing API and etc. Each one of these APIs has provided a full set of CRUD(Create, Read, Update and Delete) operations.
Ex, Inventory API is used to create and manage inventory, and then to publish and manage this inventory on an eBay marketplace. It has POST and GET method to create and get locations of the inventories and other methods for inserting and retrieving items in them.
<br>
To give an example of clients who are using eBay APIs can be indicated all those small companies that sell their merchants on eBay_Instead of using the website itself that is quite cumbersome for managing the inventory, they use eBay APIs like offer methods which are available under the Inventory API.
<ul>
<li>createOffer <strong>POST</strong> </li>
<li>updateOffer <strong>PUT</strong> </li>
<li>deleteOffer <strong>DELETE </strong> </li>
<li>getOffer    <strong>GET</strong> </li>
</ul>
Another example can be Amazon Marketplace Web Service which enables high levels of selling automation.
In terms of the booking system, we couldn't find any suitable web API, although we can use these two APIs as our reference since they have lots of methods for managing user, buying and selling items which can be somehow assumed as a booking system.
References:
<ul>
<li>https://developer.amazon.com/ </li>
<li>https://www.developer.ebay.com/ </li>



## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Api Description and Its uses|Adnan| 4 hours | 
|Main Concepts and Relations|Kursat|3 hours| 
|Related Work|Hassan|3 hours|  
|General discussion on project and checking each others work at the end| all | 2 hours| 