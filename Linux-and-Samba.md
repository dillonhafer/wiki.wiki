## Server

### Simple User Security

Mostly taken from http://www.samba.org/samba/docs/man/Samba-HOWTO-Collection/FastStart.html#id2546704.

Use user security in smb.conf

Use the special homes section to share users home folders.

Create users on linux side then add to smb. Use disabled-password and disabled-login to prevent logging into linux with account. Remove all world permissions.
```
adduser --disabled-password --disabled-login johns
smbpasswd -a johns
chmod 750 /home/user_name
```

Example homes share in smb.conf:
```
[homes]
   comment = Home Directories
   browseable = no

# By default, the home directories are exported read-only. Change the
# next parameter to 'no' if you want to be able to write to them.
   read only = no

# File creation mask is set to 0700 for security reasons. If you want to
# create files with group=rw permissions, set next parameter to 0775.
   create mask = 0700

# Directory creation mask is set to 0700 for security reasons. If you want to
# create dirs. with group=rw permissions, set next parameter to 0775.
   directory mask = 0700

# By default, \\server\username shares can be connected to by anyone
# with access to the samba server.  Un-comment the following parameter
# to make sure that only "username" can connect to \\server\username
# This might need tweaking when using external authentication schemes
   valid users = %S
```

Shared directories should have the mode set to force group of files in the directory to the group of the directory.

```
chmod 770 /path/to/directory
chmod g+s /path/to/directory
```

Example share in smb.conf:
```
[music]
 comment = Music
 path = /home/music
 writable = yes
 create mask = 0770
 directory mask = 0770
```

Add user to group
```
adduser user group
```

### Real Simple Share Protected By Linux File Permissions

```
[workgroups]
  path = /home/workgroups
  writable = yes
  inherit permissions = yes
```

Just set the owner, group, and permissions of each item in the share properly and let linux file permissions handle everything else.


### IP Restricted Share

This is totally public to any address listed in _hosts allow_ and totally blocked to everyone else.

Example:
```
[movies]
  comment = Public Folder
  path = /var/disk2/movies
  public = yes
  writable = yes
  create mask = 0777
  directory mask = 0777
  force user = nobody
  force group = nogroup
  hosts deny = all
  hosts allow = 10.250.8.0/24 127.0.0.1
```

### Public Share

Example:
```
[public]
  comment = Public Folder
  path = /home/public
  public = yes
  writable = yes
  create mask = 0777
  directory mask = 0777
  force user = nobody
  force group = nogroup
```


## Linux Client


Note that the IP address is used instead of the NetBIOS name. cifs will not resolve NetBIOS names by default. See https://help.ubuntu.com/community/MountWindowsSharesPermanently for more information. Some utilities may try NetBIOS, but even they will not since we are using OpenDNS. The problem is if a name is used it will try to resolve with DNS before WINS. This is especially important when using OpenDNS. The problem is OpenDNS will resolve to an "Oops" page instead of not resolving at all. So instead of then trying WINS to resolve the name it gives up because it can't connect with Samba to the OpenDNS server the name resolved to. So basically we should totally avoid NetBIOS names and use raw IP's or DNS.


### Test access


```
smbclient //123.123.123.123/share_name -Uuser_name%password
```


### Mounting a share


Here is a sample command to mount a Samba share on a linux machine.
```
sudo mount -t cifs //192.168.0.3/movies /home/temp-smb
```


### Other useful comands


To view other user's history
```
sudo cat /home/user/.bash_history
```

## Permanent Windows Shares

The home editions do not save passwords. That makes it necessary to use a batch file in the startup folder. Example:

```
net use z: \\10.250.2.25\share_name password /USER:user_name
```

## Logging all file activity

Configure the full_audit module in /etc/samba/smb.conf
```
vfs objects = full_audit

full_audit:prefix = %u|%I|%m|%S
full_audit:success = mkdir rename unlink rmdir pwrite
full_audit:failure = none
full_audit:facility = LOCAL7
full_audit:priority = NOTICE
```

Configure rsyslog to separate smb logs -- create file  /etc/rsyslog.d/30-samba.conf
```
if $programname == 'smbd_audit' then /var/log/samba/log.audit
if $programname == 'smbd_audit' then ~
```

Note that the name of the file is important as it determines the order these rules are run in. If this is run after the default rule then this will still be logged to the syslog.

## References

* [The Official Samba 3.2.x HOWTO and Reference Guide](http://www.samba.org/samba/docs/man/Samba-HOWTO-Collection/index.html)
* [Samba-3 by Example](http://us1.samba.org/samba/docs/man/Samba-Guide/)
* http://a32.me/2009/10/samba-audit-trail/
* http://moiristo.wordpress.com/2009/08/10/samba-logging-user-activity/
