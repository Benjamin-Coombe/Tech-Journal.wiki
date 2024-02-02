* In this lab we configured SNMP services on fw01, web01 and ad01.  We configured a network monitoring system called nmon01, where we queried our systems for SNMP properties.

* Useful commands (in order of done)

install snmp client: `sudo yum install net-snmp-utils`

test snmp: `snmpwalk -Os -c SYS265 -v2c fw01-benjamin system`

same command to install: `sudo yum install net-snmp-utils net-snmp`

backup snmp configuration file: `cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak`

edit the config file: `nano /etc/snmp/snmpd.conf`

enable the service: `systemctl enable --now snmpd`

allow through the firewall: `firewall-cmd --add-port=161 --permanent`

`Invoke-Command -ComputerName ad01-adam -ScriptBlock { Set-NetFirewallRule -DisplayGroup "Remote Event Log Management" -Enabled True } -Credential benjamin.coombe-adm`

`tcpdump -A -c 10 -i ens192 port 161`

* Reamld did not work and required a complete repository update and reinstall AD for whatever reason was removed from server manager and needed to be readded. Nmon was not on the correct search domain so could not resolve hostnames using `nmtui` to enter the search domain solved the issue.
