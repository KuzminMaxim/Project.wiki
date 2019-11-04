### EventDB

ObjectType Event
--------------------
Field | Type of data 
------|---------
Event_id | long NN auto_increment PK
Event_Name | Text NN FK(Chat_name)
Event_Time | Time NN
Date_of_creation | Date NN FK(Chat.Date_of_creation)
lat | Float(10,6) NN
lng | Float(10,6) NN

 
