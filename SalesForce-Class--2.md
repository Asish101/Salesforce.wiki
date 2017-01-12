# **Welcome to the Salesforce Class -2 !**
*********************************

Profile Permissions/Creations
-----------------------------
1. Application Permission
2. Tab Permissions
3. Administrative Permissions(Organization Level e.g VP,VC)
4. Standard Object Permission
5. Custom Object Permission
6. Password Policies

> ## Relationships

* Role --> User(1:many)
* Profile --->User(1:many)
* User ---> Role(1:1)
* User ---> profile(1:1)

### Objects

    Standard Object                        Custom Object
Created By Salesforce by default        Created by users for business purpose
Object name = Account                   Object Name = Employee
API Name =  Account                     API Name = Employee__c 
Same in both                             differentiated by 2 underscores

example :                                example :  User cReated Objects(Employee etc.)
* Account
* Contact
* Opportunity 
* Case

Navigation : (Build ---> Customize   Standard Objects)
             (Build ---> Create ---> Objects)


Standard Fields:
 Fields created automatically during object Creation.
 List of Standard Fields:
     1. ID (Unique Identification  15    to    18 character )
                                   UI         Back-end
                             Case-sensitive   Case-insensitive

     2. Created by
     3. Created Date
     4. Last Modified by
     5. Last Modified Date
     6. Name
     7. Owner  
     8. Is Deleted (Boolean Flag)]
                   Deletion Operation  
          -------------------------------------- 
          |                                    |
      Soft Delete                        Hard Delete
(Data will move to Recycle-bin)     (Data will erase from Recycle-bin)


Fields:
   1. Standard Field
   2.Custom Fields
Field Level Security:
     Visible  --> Read/Write
     Read ---> only View 


Interview Qs on Data Types:

Text = 255 characters,single line.
Text Area(Long) = 130000 character, multiple lines
Text Area(Rich) = 130000 character, multiple lines 


# Work Navigation
-----------------------------------------------

Object --> Fields ----> Page Layout ------> Tab

-----------------------------------------------

# Tab Permissions:
1. Default On
2. Default Off
3. Tab Hidden





   
   