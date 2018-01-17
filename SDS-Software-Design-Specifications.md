# SDS-Software Design Specifications

## Table of contents:
1. [Introduction Document Goals](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#introduction-document-goals) <br>
2. [Main goals](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#main-goals) <br>
3. [Main ProductRelated Documentation Features & Capabilities](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#main-product-features--capabilities) <br>
4. [Related Documentation](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#related-documentation)
5. [UML Modeling](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#uml-modeling)
    * [Deployment Diagrams](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#deployment-diagrams)
    * [CRC Cards](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#crc-cards)
    * [Class Diagrams](https://github.com/malkals/Yedidim/wiki/Inception#class-diagram)
    * [Sequence Diagrams](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#behavior--sequence-diagrams)
6. [Persistence](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#persistence)
7. [Non-functional Requirements](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#non-functional-requirements)
8. [Security](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#security)
9. [Initial Test Plan ](https://github.com/malkals/Yedidim/wiki/SDS-Software-Design-Specifications#initial-test-plan-optional)


## Introduction Document Goals
The main purpose of the design document is to simplize the software architecture and spliting it into technical methods in order to start the developing iterations. this process is done by connecting between the different layers - database, logic, users, GUI interface.<br>
This document will describe in detail the software architecture and design of the project native application.The document we will describe the structure of the various classes.This document will provide several views of the system design to facilitate communication and understanding of the system. He intends to capture and pass on the significant architectural and design decisions made for this project.<br>

## main Goals
1.Preparing us to move from the "documenting" part to the real developing part(coding and styling the screens). -Turning point of the project.<br><br>
2.Used as a reference for spliting the work between team members.<br><br>
3.Planning the system correctly and efficiently.<br><br>
4.Preparation of neat code divided into organized structures.<br><br>
5.Checking the correctness of the software design.<br><br>
6.Preparing an orderly structure so that we can write a neat code divided into organized structures.<br><br>
7.To set an anchor for the readiness of our functional application.<br><br>
8.Check the correctness of the structure.




## Main Product Features & Capabilities
Priority from 1 (very low) to 10 (very high).

Risk High-Medium-Low.

|  | Main Capability|Capability Description |Priority|Risks Level|
|---|--------------------|----------------------|----------|-----------|
|1|Log In |*  Volunteers  can login to the system with permissions.<br>* the needy can login to the system |8|High|
|2|Register to the system|* Volunteers members need to be able to register to the system and get their permissions<br>*needy  need to be able to register to the system|10|High|
|3|send a category of assistance in Real Time |Every needy person chooses a category of assistance to which he is in need and this is sent in real time to the relevant volunteers.|9|High|
|4|send in Real Time Location|Each need updates a real-time address from the event.The system is updated in real time on the location of the volunteers, and accordingly the application should inform the relevant volunteers about the location of the event up to 30-60 seconds.|10|High|
|5|Request for volunteer and Add new volunteer|The system administrator accepts the volunteers' request to volunteer. You can add new volunteers with certain certificate|5|Medium|
|6|Status update |Every volunteer can update in the personal area of his application which areas he can volunteer and what categories of assistance he can submit|4|Medium|
|7|Real-time availability update|Each volunteer updates when a call arrives in real time if it is available to go out to an event or not|10|Medium|



## Related Documentation
* [Risk Management](https://github.com/malkals/Yedidim/wiki/Inception#risk-management)
* [Prototype](https://github.com/malkals/Yedidim/wiki/User-Interface-Prototype)
* [user manual](https://github.com/malkals/Yedidim/wiki/User-Manual)
* [SDS Review Summary](https://github.com/malkals/Yedidim/issues/24)

## UML modeling


### Deployment Diagrams
![](https://github.com/malkals/Yedidim/blob/master/pictures/%D7%AA%D7%9E%D7%95%D7%A0%D7%941.png)
### CRC Cards 
![crc cards](https://github.com/malkals/Yedidim/blob/master/pictures/Crc%20cards-page-0.jpg)
![crc cards](https://github.com/malkals/Yedidim/blob/master/pictures/Crc%20cards-page-1.jpg)
### [Class Diagram](https://github.com/malkals/Yedidim/wiki/Inception#class-diagram)

### Behavior : Sequence Diagrams
Needy asks for help:
![sequence Diagram](https://github.com/malkals/Yedidim/blob/master/pictures/sequence%20diagram.png)
Volunteer adds a profession to his skills list
![sequence Diagram](https://github.com/malkals/Yedidim/blob/master/pictures/uml2.png)
### Persistence
The data will be stored in firebase's  Cloud Firestore DB which will allow us the  realtime fact we need,
the Data model In Cloud Firestore is collections and documents, the unit of storage is the document. A document is a lightweight record that contains fields, which map to values. Each document is identified by a name.Documents live in collections, which are simply containers for documents.<br>

our collections(~) and documents(-) will be as followed:<br>

 ~volunteers<br>
   -v_1<br>
   user_name:Malky<br>
   user_password:1234<br>
   defult_city:lakewood<br>
   current_location:922 Madison Ave Lakewood NJ<br>
    professions:<br>
    0:plumer<br>
    1:flat-tire<br>
   -v_2<br>
   user_name:Bat-7<br>
   user_password:12<br>
   defult_city:lakewood<br>
   current_location:44 Chicanos Dr Lakewood NJ<br>
    professions:<br>
    0:flat-tire<br>

~neddys<br>
  -n_1<br>
   user_name:Riki<br>
   user_password:333<br>
   defult_city:lakewood<br>
   current_location:44 Madison Ave Lakewood NJ<br>
   -n_2<br>
   user_name:Shira<br>
   user_password:1256<br>
   defult_city:lakewood<br>
   current_location:1 Chicanos Dr Lakewood NJ<br>

~calls<br>
  -c_1<br>
   call_id:123<br>
   date:5/6/2017 12:43<br>
   profession:flat-tire<br>
   accepted_status:true<br>
   volunteer:v_1<br>
   neddy:n_2<br>









### Non-functional Requirements
* Admin create Users.
* Simple intuitive design.
* Web platform.
* Response time.
* Documentation.
* Extensibility (adding features, and carry-forward of customizations at next major version upgrade).

### Security
Security: Login required by the volunteer and based on authentication from a service-based mail server from Google.


### Initial Test Plan (optional)
* Accessing from different Mobile Phones .
* Opening dummy accounts and check the behavior the application.
* After insert a new volunteers to the BD there is a need to verify that all data was fully and correctly uploaded.
* Check the availability of push notifications by sending event.
* Build prototype sketch and present it to the client
* Testing the application with the client framework
* Test the database by trying to save a lot of information and see how we maintain it effectively.
