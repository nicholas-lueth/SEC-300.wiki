1. Add a firewall rule for port 80 incoming using ufw.
```
sudo -i
apt-get install ufw -y
ufw allow http
ufw allow 80
```

2. Deny the IP address 192.168.6.70 from accessing your host using ufw.
```
ufw deny from 192.168.6.70
```

3. Install the program logwatch.
```
apt-get install logwatch -y
```

a. What function does logwatch provide a system/security administrator?
Logwatch allows the system/security administrator to easily parse through logs. It also creates a cumulative report of what is happening on the system based on the logs.

b. When Postfix installs, select the option for a "Satellite" system.  When it asks for the relay host, use:  dime.champlain.edu
DONE!

4. Create three new users, joe, tracy, and linda.
```
useradd -m -d /home/joe joe
useradd -m -d /home/tracy tracy
useradd -m -d /home/linda linda
```

5. Update sudo to create a Cmnd_Alias and a User_Alias
```
vi /etc/sudoers
```

Create a User_Alias named MAILADMIN, WEBADMIN, POWERUSER
```
# User alias specification
User_Alias MAILADMIN = joe, linda
User_Alias WEBADMIN = joe
User_Alias POWERUSER = tracy
```

Create a Cmnd_Alias named MANAGEMAIL, MANAGEWEB, WEBSOCKETS
```
# Cmnd alias specification
Cmnd_Alias MANAGEMAIL = /etc/init.d/postfix restart
Cmnd_Alias MANAGEWEB = /etc/init.d/httpd start, /etc/init.d/httpd stop, /etc/init.d/httpd restart
Cmnd_Alias WEBSOCKETS
```

Let joe and linda restart the mail server.
```
MAILADMIN ALL= MANAGEMAIL
```

Let linda restart, stop, and start the mail server (You'll need to create new User and Cmnd Aliases).
```
User_Alias MAILCONTROLLER = linda
Cmnd_Alias CONTROLMAIL = /etc/init.d/postfix start, /etc/init.d/postfix stop
MAILCONTROLLER ALL= CONTROLMAIL
```

Let joe be able to stop, start, and restart the web server.
```
WEBADMIN ALL= MANAGEWEB
```

Let tracy be able to change passwords but not for root.
```
Cmnd_Alias MANAGEUSERS = /usr/bin/passwd !root
POWERUSER ALL= MANAGEUSERS
```

Let tracy be able to create new user accounts and modify their password policies with chage.
```
Cmnd_Alias MANAGEUSERS = /usr/sbin/useradd, /usr/bin/chage, /usr/bin/passwd !root
```

6. Be sure you test all ACLs and also test for what the user cannot do.

7. Run a logwatch report after all the steps above.

8. Update your Tech Journal with this lesson, including the full sudo configuration file, and you can add me as a collaborator and share the link with me.
DONE!

9. Using only the options available in logwatch, send me an email of your logwatch report at dunston@champlain.edu.
```
logwatch --detail High --mailto dunston@champlain.edu --service http --range today
```