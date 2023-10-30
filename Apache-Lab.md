## Linux domain join
To join a windows domain from Linux, the first thing you have to to is install realmd. The command to do so is `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

The second step is to actually join your domain using realmd. I use specific arguments for my environment, so change them with your own. `sudo realm join --user=benjamin.coombe-adm@benjamin.local Benjamin.local`

On the linux side you can verify you are in the domain by using the `realm list` command

To verify domain connection on the windows side go to the domain controller and open Active Directory Users and Computers. The new computer should be under Computers.

***
## Apache installation & firewall
The first step to installing apache is to run the command to actually install it `sudo yum install -y httpd`
After that you need to open the firewall to http and https traffic `firewall-cmd --add-service=http --permanent` and `firewall-cmd --add-service=https --permanent` are the commands to open the traffic for these services. For these to be in effect a reload of the firewall will be required, the command to do this is  `firewall-cmd --reload`

To start if you navigate to your website you will get the default apache webpage to configure this to your liking use the command `sudo rm /etc/httpd/conf.d/welcome.conf`. To add your own message use the command `sudo nano /var/www/html/index.html` then write a message and save, this will be what people see when they visit your page.

PHP allows scripts to be used on a web page to install it use the command `sudo yum install -y php`
You may need to restart httpd to do that run the command `sudo systemctl restart httpd`