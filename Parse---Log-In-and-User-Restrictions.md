To have possibility to log in we take for granted that the user already have account and password set into Parse data-base. And for the role functionality that already 

First think to do is to set the class Client Permissions.
From main data browse panel click Core, then select class witch you want to restrict.
From class control panel click Security and then choose which operations your user or role can perform on the class.
By clicking on the grey inputs under the names appears "Create" Permissions for [class name]" where have to be typed the user-name or role-name of the users which can perform the operation.

The code in application witch works is for example: 
http://pastebin.com/mfiyQcpS

Important point is to save data.sessionToken from callback in variable to use it later for verification of the session. After it, if for example operation-Create is not restricted for that user or it's role, he can perform for example creation of instance of this class with:
http://pastebin.com/cPG8wxss

After sending request in success case the response body is a JSON object containing the objectId and the createdAt timestamp of the newly-created object.