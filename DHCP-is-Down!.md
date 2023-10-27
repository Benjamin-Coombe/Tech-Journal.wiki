* In this assignment, we will bring DHCP back up on Windows Server Core.

* In windows server core, type `dism.exe /Online /enable-feature /featurename:DHCPServer`

Enter powershell by typing powershell into the command prompt. Then configure the scope and its name: `Add-DhcpServerv4Scope -Name "Internal" -StartRange 10.0.5.150 -EndRange 10.0.5.200 -SubnetMask 255.255.255.0 -Description "Internal Network"`

Then, add more information by typing `Set-DhcpServerv4OptionValue -DNSServer 10.0.5.6 -DNSDomain Benjamin.local -Router 10.0.5.2`

* Problems that I had in this lab were the my DHCP server would not point to the default gateway or the the DNS server. I fixed this my researching the command to input both parameters online and then inputting them in powershell

