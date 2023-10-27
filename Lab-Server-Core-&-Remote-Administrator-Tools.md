*Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform usual local tasks

* sconfig to configure many things from the command line

* I ran into a problem when the DHCP server went down and I could no longer access the domain this was temporarily remedied by manually assigning an IP address, for a more permanent solution I recreated the DHCP server before doing this one

* I couldn't really figure out how to use group policy to Map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group

I tried to use this website https://blog.netwrix.com/2019/06/20/map-network-drives-or-shared-folders-using-group-policy-in-8-easy-steps/