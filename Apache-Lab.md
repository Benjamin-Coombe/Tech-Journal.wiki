## Linux domain join
To join a windows domain from Linux, the first thing you have to to is install realmd. The command to do so is `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

The second step is to actually join your domain using realmd. I use specific arguments for my environment, so change them with your own. `sudo realm join --user=benjamin.coombe-adm@benjamin.local Benjamin.local`

On the linux side you can verify you are in the domain by using the `realm list` command

To verify domain connection on the windows side go to the domain controller and open Active Directory Users and Computers. The new computer should be under Computers.

***
## Apache installation & firewall

