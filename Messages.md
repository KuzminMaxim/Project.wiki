### Messages

ObjectType Messages
-----------------
Attributes | Type of data 
------|---------
Message_Id | long NN auto_increment PK
Chat_ID | long FK(Chat.chat_name)
Name_of_sender | Text NN FK(users.name)
Time_of_send | Time NN
Message | Text NN

