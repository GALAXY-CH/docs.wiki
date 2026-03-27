# Welcome to the Galaxy-CH Staging wiki!
To access the galaxy-ch staging instance, you should use the designated staging URL https://stage-usegalaxy.ch <br>
The purpose of this page is to provide instructions on how to add tools from the Galaxy Tool Shed https://toolshed.g2.bx.psu.edu/ to the Galaxy-CH Staging instance.

## Administrative Access
If you need to access the staging instance for development or administrative purposes—specifically to add tools from the Galaxy Main Tool Shed—please note that administrator privileges are required.

The following members currently have administrator rights:

- @alpae
- @gautschr
- @sduvaud
- @nromashchenko
- @fbastian
- @akahles
- @vipints

If you do not have admin rights and require access, please contact @vipints.

## Install Tools via the Admin Interface
This is the standard "one-click" method for most tools. 
### Login
Navigate to the staging URL and use your ​Switch edu-ID credentials. Please note that this staging instance is primarily used for testing new tools and features before they are deployed to the Galaxy Swiss server (usegalaxy.ch).

<img width="1113" height="436" alt="Screenshot 2026-03-27 at 12 17 02 PM" src="https://github.com/user-attachments/assets/d456ed89-0e53-48a3-9f16-3aa48cbeb344" />

### Admin Panel
Click the Admin link in the bottom left.

<img width="1211" height="1271" alt="Screenshot 2026-03-26 at 2 34 28 PM" src="https://github.com/user-attachments/assets/67816413-2ad5-46df-95cd-9b4dbab1d136" />

### Tool Management 
In the left sidebar, select Install and Uninstall. By default, the Galaxy Main Tool Shed connects from the staging instance. 

<img width="1211" height="1271" alt="Screenshot 2026-03-26 at 2 37 36 PM" src="https://github.com/user-attachments/assets/73b40670-171c-4e0f-a762-98979889c5d7" />

### Find Tool
Search for the tool you need (e.g., "falco").

<img width="1211" height="1271" alt="Screenshot 2026-03-26 at 2 38 10 PM" src="https://github.com/user-attachments/assets/52eaebc6-4833-4f4c-8635-5d6d2e021210" />

### Preview and Install
To install the tool to the staging instance, please click on the repository name to preview it. Then, select the "Install" menu for the corresponding version to begin the installation process.

<img width="1211" height="1271" alt="Screenshot 2026-03-26 at 2 38 57 PM" src="https://github.com/user-attachments/assets/6f8c6123-c07c-4f6f-978a-fddc389937d8" />

### Configure Panel
Choose which section of your tool panel the tool should appear in, then click OK. 

<img width="1296" height="1271" alt="Screenshot 2026-03-26 at 2 41 17 PM" src="https://github.com/user-attachments/assets/ac1a67c2-a7d4-4d87-aad3-4f14067db8fa" />

Once the tool installation begins, you will be able to monitor the progress. The status will update to "Installed" once the process is complete.

<img width="1209" height="1271" alt="Screenshot 2026-03-26 at 2 42 16 PM" src="https://github.com/user-attachments/assets/32f0bc2f-ecf7-4e36-8076-62ea94daed1b" />

## Verify Tool Execution 
To manually verify that the tool installed in the previous step works as intended within the Galaxy UI: 

### Upload Data​set
Use the Upload tool to bring in the small datasets​. 

<img width="1654" height="632" alt="Screenshot 2026-03-27 at 12 54 52 PM" src="https://github.com/user-attachments/assets/a83dc699-474c-469f-b9d2-8bfecb7ea29d" />

### Run Tool 
Select the tool Falco, point it to your uploaded dataset, and click Run Tool.

<img width="1655" height="810" alt="Screenshot 2026-03-27 at 12 59 24 PM" src="https://github.com/user-attachments/assets/38c22259-c9db-4ee9-9c4a-40c91bd2ded5" />

### Status 
A ​g​rey history item indicates ​the tool is waiting to run.​

<img width="1817" height="984" alt="Screenshot 2026-03-26 at 4 21 47 PM" src="https://github.com/user-attachments/assets/b05875d9-f9c1-4388-bc31-8115279f5f71" />

### Summary
A green history item indicates a successful run​ of the tool. 

<img width="1655" height="1029" alt="Screenshot 2026-03-27 at 1 19 07 PM" src="https://github.com/user-attachments/assets/790a433b-8280-4b6f-b708-b3cc8b537cc4" />

## Data Persistence
Please be aware that data on the staging instance is not permanent and may be cleared during system updates or testing cycles.
