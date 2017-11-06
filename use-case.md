# Table of players and stakeholders goals:
| actor\stakeholder name|goal |
|---------|-----------------------------|
|**needy.**|get help as quick as possible|
||get a professional help|
|**volunteer**|to provide help quickly|
||to provide help professionally|
|**organization**|to be updated if there is a volunteer who went out to a call|
||volunteers should help needs quickly|
||volunteers should help needs professionally|

# Main Use-case Diagram
![usecase](https://github.com/malkals/Yedidim/blob/master/uml.png)

* typo-(except- accept)

# Formal main usage scenarios:
1.
|scenario name|needy asks for help|
|-----------|-----------------------------|                                                                                                                                                                                                            
|**Main actor.**|needy|
|**Goal**|wants to get help fast|
|**Extent and level**| needy,volunteer, organization  |
|**Stakeholders and interests**|needy-to get help, organisation-serves to client |
|**Description**|the needy needs help from yedidim's volunteer,he choose one of the categories option of the helps and update his address|
|**trigger**|needy is in the system and chooses the option of get help |
|**Prerequisite.**|needy passed the login state|
|**Successful termination conditions**|professional volunteer arrived quick|
|**Finish failure conditions.**|a not professional volunteer arrived or needy waited a long time for a volunteer arrival  |
|**Main success scenario**|**1**.system shows the needy a screen with an option of get help <br>**2**.needy chooses from the screen type of the profession he needs help at<br> **3**.system shows needy his address and asks him to confirm it<br>**4**.system sends to close volunteer with same profession as profession of help needed notification pop up to go help at the address of the current needy<br>**5**.volunteer updates he is going out for this call<br>**6**.the name of the volunteer who confirmed he is coming appears in the need's screen |
|**Error extensions**|there is no volunteer available to help the needy|
|**Alternative scenarios**|/|


2.
|scenario name|add profession(volunteer)|
|-----------|-----------------------------|                                                                                                                                                                                                            
|**Main actor.**|volunteer|
|**Goal**|wants to update his personal skills|
|**Extent and level**| volunteer, organization  |
|**Stakeholders and interests**|volunteer-to get notifications that are related to him, organization-not all volunteers gets all requests |
|**Description**|the volunteer has an option to update on his profile a list of his skills,to get only relevant nofifications|
|**trigger**|volunteer is in the system and chooses the option of add skills |
|**Prerequisite.**|volunteer passed the login state|
|**Successful termination conditions**|the list of skills is updated|
|**Finish failure conditions.**|the volunteer didnt add any skill  |
|**Main success scenario**|**1**.system shows volunteer a screen with skills categories <br>**2**.volunteer chooses from the screen type of the profession he wants to add <br> **3**.system shows volunteer his new list of skills categories <br>**4**.the system now sends only relevant notifications to the volunteer |
|**Error extensions**|The system sends irelevant notifications to the volunteer|
|**Alternative scenarios**|/|





