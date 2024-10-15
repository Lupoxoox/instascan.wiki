# Welcome to the instascan wiki!
**At the beginning of the script you can choose between two menus
default or custom.**

1) predefined menu
2) custom

Menu choice: 

## Menu choice: 1


*Enter the target (e.g., 192.168.1.0/24): test*

**the target must be in the format ip address.**

**otherwise an error message will be generated and the program will loop until the correct address is entered**

*Error: please enter a valid IP address or range (e.g., 192.168.1.0/24).*

*Enter the target (e.g., 192.168.1.0/24):*
### correct input

**Enter the target (e.g., 192.168.1.0/24): 192.168.1.0/24**

Select a predefined scan:
1) Fast Scan             
  [ -F ]
2) Version & OS Scan       
[-sV -O ]
3) Stealth Scan           
 [ -A ]
5) SMB Scan               
 [ --script smb-enum-shares,smb-enum-users ]
6) FTP Scan                
[  --script ftp-anon,ftp-bounce ]
7) Vulnerability Scan      
[ --script vuln ]

Enter the number of the desired scan: 

/////////////////////////////////////////////////////

in the predefined scans section you can perform (for the moment)
only one scan at a time.

the function to save files is active.

if saving, a folder with the same name as the files will be created.

the name with which to save the files will be entered by the user

/////////////////////////////////////////////////////
//////////SAVE FUNCTION///////////

Do you want to save to a file? (y/n): y

///////SAVING OPTION////////

1) -oA Stores the results in all available formats starting with the name of filename filename.
2) -oN Stores the results in normal format with the name filename.
3) -oG Stores the results in grepable format with the name of filename.
4) -oX Stores the results in XML format with the name of filename.

///////CHOOSE FILE NAME////////

**filename can't be empty**

Choose the filename (this will also be the folder name): filename       
Directory 'filename' created successfully.

////////SELECT FILE EXT OR ALL EXT/////////

Select the file type (e.g., 1 2 for multiple options): 1

//////GENERATED COMMAND///////

**before running the command you can check it** 

Generated command: nmap 192.168.1.0/24 -sS    -oA filename/filename
Do you want to run the command? (y/n): 
