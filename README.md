# Active Directory Access Control and Group Policy

A lab from my sys admin class (COMP 2150), March 2026. It's a Windows Server 2022 domain with a Windows 10 client. I set up departments, locked down a file share with groups and used Group Policy to control the client.

## Departments

I made 3 OUs (Developers, Sales and Admins), each with a user and a group.

![Developers OU](01_Developers_OU.png)

![Sales OU](02_Sales_OU.png)

![Admins OU](03_Admins_OU.png)

## Sales file share

The goal was for Sales to have full control of `SalesRecords`, Developers to only read it, and nobody else to get in.

I used AGDLP. Users go in a global group, the global group goes in a domain local group, and only the domain local group gets permission on the share. Giving someone access is then just adding them to a group.

| Group | Goes into | Access |
|---|---|---|
| sales | SalesRecords-FC-DL | Full control |
| developers | SalesRecords-RO-DL | Read only |
| everyone else, even admins | nothing | Denied |

![Full control group](05_AGDLP_Full_Control.png)

![Read only group](06_AGDLP_Read_Only.png)

Someone who isn't in either group gets denied:

![Access denied](07_Access_Denied_Test.png)

## Roaming profiles

Profiles are saved on the server at `\\server\profiles\%username%`, so a user gets the same desktop on any machine in the domain.

![Roaming profile](04_Roaming_Profile_Config.png)

## Group Policy

In the Default Domain Policy I set it to:

- not show the last person who signed in
- require Ctrl+Alt+Del
- take the shutdown button off the sign in screen
- only let admins shut a machine down

![Who can shut down](09_GPO_Shutdown_Rights.png)

A normal user's power menu:

![Normal user power menu](10_Standard_User_No_Power.png)

## Logon script for admins

I made a separate GPO linked only to the Admins OU. It runs `admin_logon.bat` from SYSVOL, which opens PowerShell when an admin signs in. I also set the 5 minute logon script delay to 0 so it runs right away.

![Admin logon script](11_Admin_Logon_Script.png)
