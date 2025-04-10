# File Permissions

Symbolic Representation: 
Permissions are divided into three categories:

* User (u): The owner of the file.
* Group (g): Users who are part of the file's group.
* Others (o): All other users.

chmod u+rwx,g+rx,o+r filename


Numeric Representation: 
Permissions can also be represented using octal numbers:

Read (r): 4
Write (w): 2
Execute (x): 1
Example:

rwxr-xr-- translates to 750:
Owner (rwx): 4 + 2 + 1 = 7
Group (r-x): 4 + 1 = 5
Others (r--): 4 = 4