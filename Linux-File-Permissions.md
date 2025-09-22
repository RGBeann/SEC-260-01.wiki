# Linux File Permissions

## Creating users
- use the command useradd to create a new user directory: useradd Bob
-to set the passwords use passwd: passswd Bob then youll be prompted to enter a password
 
If you use the ls -ld command you can see the directory: ls -ld /home/Alice

<img width="391" height="42" alt="image" src="https://github.com/user-attachments/assets/405d5d87-6eda-48d6-b3f9-ee09a6dc7221" />


When you use this command therell be a group of charcters at the beggining in this case drwx 

The d means that its a directory and the other three are permissions so read write execute. 

the next word will be the name of the group that the user is in which when freshly created it will be in a new group named the same as the user.

the dashes are the permissions 

## creating groups

- to create a group use the command groupadd: groupadd accounting

- in order to add users to that group use the usermod command: usermod -aG accounting Alice

<img width="465" height="55" alt="image" src="https://github.com/user-attachments/assets/c13fb7b4-acd3-4340-bafd-a5a33cdc524d" />

## Giving permissions

-to give permissions to users in a group you need  to make a directory using mkdir: mkdir /accounting 

as the root user you can become any users using the su command 

## giving permissions via groups

- change the ownership of the group so that the owner is root and the user is group.
- to do this is chgrp: chgrp accounting /accounting this changes the users of the group to the accounting directory

- now that the usership has been set you have to update the permissions of the users to allow them to read, write and execute, stock they can only read and execute

- to do this use the chmod command: chmod g+w /accounting/

this will allow the members of the group to read and write 

now we need to remove the permissions of non group members so they cannot see the directories they dont have access to. 

- to do this we use chmod again: chmod o-rwx /accounting/ 


