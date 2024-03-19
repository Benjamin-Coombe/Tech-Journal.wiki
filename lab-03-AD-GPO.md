## OU related things
### Creating an OU via PowerShell
Creating an OU using the GUI is very easy, only using the command line is a bit harder. The command to create a new OU is as follows `New-ADOrganizationalUnit -Name "[NAME OF OU TO CREATE]" -Path "DC=[FIRST NAME],DC=local"`. Once the command runs you may want to check right away if its there but don't forget to refresh the domain forest using the button at the top of the window.

### Deleting an OU via PowerShell
Removing an OU is similar to creating one the command is as such `Remove-ADOrganizationalUnit -Identity "OU=[NAME OF OU TO DELETE],DC=[FIRST NAME],DC=local"` again don't forget to refresh the window. You will be prompted to see if you are sure you want to delete the OU in our case we want to type y and then enter

### Moving Items to a new OU via PowerShell
`Get-ADComputer -Identity "[COMPUTER NAME]" | Move-ADObject -TargetPath "OU=[OU TO MOVE TO],DC=[FIRST NAME],DC=local"`

`Get-ADUser -Identity "[USER NAME]" | Move-ADObject -TargetPath "OU=[OU TO MOVE TO],DC=[FIRST NAME],DC=local`"

### Searching the Event Log using PowerShell
This one gave me some issue the proper command is something along this line `Get-EventLog -LogName [NAME OF LOG LIST] -Source "[SOURCE]" -Message "*[SEARCH TERM]*" | Format-List *` The command I used is `Get-EventLog -LogName System -Source "Application Management Group Policy" -InstanceId 302` If I had to guess the Issue I was having was related to searching for the word PuTTY.

## File share related things
File Shares are fairly self explanatory in our case, since we are making it on the system we are working on there is no need to ssh into anything, or set up any wacky things.
1. First install the **Feature** _File Server Resource Manager Tools_ Then install the **feature** _File Server Resource Manager_
2. Next to set up a share go to the _File and Storage Services_ Tab, go to the shares tab and right click on the server you want the share to be stored on. For settings in our case they were all the defaults so there was no need to change anything.
### Command Flags and other useful bits
* A `*` symbol acts as a modifier for filtering and other cases
* CN when relating to active directory is both _folders and specific objects_
* OU stands for _Organizational Unit_
* DC is where you put your domain name split into 2 parts the part before and after the .