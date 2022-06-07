# Architecture DB 
![image](https://user-images.githubusercontent.com/64044016/171850362-96e59be3-15af-4f76-8470-cfcd4db6813b.png)


# Analyses (permet une meilleure compréhension des relations) : Synthèse EA (Entité Association)


Un User ne possède aucun ou plusieurs UserChatRoom (qui correspond à leur identification unique au niveau de chaque ChatRoom) et inversement un UseChatRoom possède uniquement un User.

![image](https://user-images.githubusercontent.com/64044016/172319843-6687361b-30d5-4dbc-8d74-3fa3d3ffdcf4.png)

Un ChatRoom possède un ou plusieurs SubChatRooms (correspond à un chanel dans un ChatRoom) ainsi qu’un ou plusieurs UserChatRoom (plus que deux UserChatroom signifie que le Chatroom est un groupe et se retrouvera dans la liste des groupes au niveau application, cependant un groupe peut ne possèdé qu’un seul UserChatRoom et être considéré comme un groupe).

![image](https://user-images.githubusercontent.com/64044016/172319888-7fe203c6-9d2c-42cf-8a83-6df67a35545a.png)


Un SubChatRoom peut posséder aucun ou plusieurs Message et peut posséder aussi un ou plusieurs ChatRoomUser correspondant à un seul UserChatroom.

![image](https://user-images.githubusercontent.com/64044016/172319957-f6e96faf-f448-4f6d-bb28-fab5efac5ba9.png)

Un User peut posséder aucun ou plusieurs utilisateurs bloqués et peut posséder un ou plusieurs Friend (liste d’amis) tandis qu’une Friend (liste amis) peut posséder un seul User

![image](https://user-images.githubusercontent.com/64044016/172320010-4788f7f0-21b8-4153-a947-eb25c67e1ceb.png)


