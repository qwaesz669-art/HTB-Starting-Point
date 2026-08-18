
# Meow

- In cybersecurity, isolated environments—like Pwnbox or the vulnerable target machines—are often VMs. What does VM stand for? Virtual Machine
- What tool do we use to interact with the operating system in order to issue commands via the command line, such as the one to start our VPN connection? It's also known as a console or shell.  terminal
- What service do we use to form our VPN connection into HTB labs?  openvpn
- What tool do we use to test our connection to the target with an ICMP echo request?  ping
- What is the name of the most common tool for finding open ports on a target?  nmap
- What service do we identify on port 23/tcp during our scans?  telnet
- What username is able to log into the target over telnet with a blank password?   root

---

# FAWN

- The username used to log in to an **FTP** server without a specific account is **anonymous**
- FTP - File Transfer Protocol
- FTP usually listens on port 21
- FTP sends data without any encryption, so its easy to read the data when intercepted, so the more secure version is **SFTP** - SSH File Transfer Protocol / FTPS - FTP over SSL/TLS
- ping - we can use to send an ICMP echo request to test our connection to the target
- The FTP response code for the message 'Login successful' is **230**

### FTP Connection

```bash
ftp <ip>
```
will ask username and password FTP
```
# to download file
get filename

# to download many files
mget dir/filenames
```
### FTP Replies
These are the three-digit status codes sent by the server to inform the client about the result of a command.

200 – Command executed successfully.
221 – Service closing control connection.
331 – Username accepted; password required.
502 – Command not implemented.
503 – Incorrect sequence of commands.
504 – Command not supported for that parameter.
530 – User not logged in (authentication failed).
551 – Requested action aborted: page type unknown.

---

# Dancing

https://medium.com/@sarthakmali0710/smb-server-message-block-protocol-complete-analysis-and-enumeration-guide-7c961c8ddbf2

- SMB - Server Message Block
- **Port 445 TCP** — Reserved specifically for SMB protocol
- **Port 139 TCP** — NetBIOS Session Service
- `-L` to list the available SMB shares
- An SMB-enabled storage on the network is called a **share**
- `get` to download the files through SMB

```
# -L to list the shares -N to suppress password
smbclient -L //10.129.226.207/ -N
```

#### Understanding Share Types

**ADMIN$ Share:**

- Administrative share created automatically by Windows NT family operating systems
- Provides system administrators with remote access to every disk volume on network-connected systems
- Hidden network share (indicated by the $ suffix)
- These shares may not be permanently deleted but can be disabled
- Requires administrative-level privileges for access

**C$ Share:**

- Administrative share specifically for the C:\ disk volume
- Contains the operating system files and system directories
- Provides complete access to the system drive
- Where the operating system is hosted
- Requires administrative privileges for access

**IPC$ Share:**

- Inter-Process Communication share
- Used specifically for inter-process communication via named pipes
- Not part of the traditional file system structure
- Not browsable like regular directories
- Does not contain files accessible at the basic user level
- Not valuable for file enumeration purposes

**WorkShares (Custom Share):**

- Custom-created share by system administrator
- Potentially misconfigured for security
- Primary target for exploitation attempts

```
# Authentication
smbclient \\\\10.129.226.207\\ADMIN$

smbclient \\\\10.129.226.207\\C$

smbclient \\\\10.129.226.207\\WorkShares
```

---

# Redeemer

- Which TCP port is open on the machine? 6379
```bash
nmap -sV -sC  10.129.114.234 -p- --min-rate 5000

# -p- for scanning all the ports
# --min-rate to set the scanning rate
``` 

- Which service is running on the port that is open on the machine?  redis
- What type of database is Redis? Choose from the following options: (i) In-memory Database, (ii) Traditional Database ?   In-memory Database
- Which command-line utility is used to interact with the Redis server? Enter the program name you would enter into the terminal without any arguments.?   redis-cli
- Which flag is used with the Redis command-line utility to specify the hostname?  -h
- Once connected to a Redis server, which command is used to obtain the information and statistics about the Redis server?  info
```
└─$ redis-cli -h 10.129.114.234 -p 6379 INFO server   
```

- What is the version of the Redis server being used on the target machine?   5.0.7
- Which command is used to select the desired database in Redis?  select
- How many keys are present inside the database with index 0?   4
```
└─$ redis-cli -h 10.129.114.234 -p 6379 -n 0 DBSIZE   
```

- Which command is used to obtain all the keys in a database?   keys *

```
└─$ redis-cli -h 10.129.114.234 -p 6379 KEYS "*"   
```

-  final flag
```
└─$ redis-cli -h 10.129.114.234 -p 6379 GET "flag"
```



- Redis is an open-source, **in-memory data structure store** used primarily as a **database, cache, and message broker**.  It is a **NoSQL key-value store** that holds all data in **RAM** rather than on disk, enabling **sub-millisecond latency** and extremely fast read/write operations.
- https://redis.io/docs/latest/develop/tools/cli/

---

# Preignition

- Directory Brute-forcing is a technique used to check a lot of paths on a web server to find hidden pages. Which is another name for this? (ii) dir busting
- What switch do we use for nmap's scan to specify that we want to perform version detection? -sV

```bash
PORT   STATE SERVICE VERSION
80/tcp open  http    nginx 1.14.2
|_http-title: Welcome to nginx!
|_http-server-header: nginx/1.14.2

```

- What does Nmap report is the service identified as running on port 80/tcp? http
- What server name and version of service is running on port 80/tcp? nginx 1.14.2
- What switch do we use to specify to Gobuster we want to perform dir busting specifically?  -x php

```bash
gobuster dir -u http://10.129.46.238:80 -w /usr/share/wordlists/dirb/common.txt

===============================================================
Gobuster v3.8.2
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Url:                     http://10.129.46.238:80
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                /usr/share/wordlists/dirb/common.txt
[+] Negative Status codes:   404
[+] User Agent:              gobuster/3.8.2
[+] Timeout:                 10s
===============================================================
Starting gobuster in directory enumeration mode
===============================================================
admin.php            (Status: 200) [Size: 999]
Progress: 4613 / 4613 (100.00%)
===============================================================
Finished
===============================================================

```

- What page is found during our dir busting activities?  admin.php
- What is the HTTP status code reported by Gobuster for the discovered page?   200
- Submit the flag located in the webpage: visited the /admin.php page, tried common username and password : admin/admin, got logged in and the page had the flag

---

# Mongod

- How many TCP ports are open on the machine?   2
- Which service is running on port 27017 of the remote host?   MongoDB 3.6.8
- What type of database is MongoDB?   NoSQL 
- What command is used to launch the interactive MongoDB shell from the terminal?  mongosh
- What is the command used for listing all the databases present on the MongoDB server? show dbs
- What is the command used for listing out the collections in a database? show collections
- What command is used to dump the content of all the documents within the collection named `flag`? db.flag.find()
- Submit the flag located in the database.

```bash
└─$ ./mongodb-linux-x86_64-3.4.7/bin/mongo 10.129.46.246:27017
MongoDB shell version v3.4.7
connecting to: 10.129.46.246:27017
MongoDB server version: 3.6.8
WARNING: shell and server versions do not match
Welcome to the MongoDB shell.
For interactive help, type "help".
For more comprehensive documentation, see
        http://docs.mongodb.org/
Questions? Try the support group
        http://groups.google.com/group/mongodb-user
Server has startup warnings: 
2026-08-13T09:48:48.680+0000 I STORAGE  [initandlisten] 
2026-08-13T09:48:48.680+0000 I STORAGE  [initandlisten] ** WARNING: Using the XFS filesystem is strongly recommended with the WiredTiger storage engine
2026-08-13T09:48:48.680+0000 I STORAGE  [initandlisten] **          See http://dochub.mongodb.org/core/prodnotes-filesystem
2026-08-13T09:48:51.544+0000 I CONTROL  [initandlisten] 
2026-08-13T09:48:51.544+0000 I CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
2026-08-13T09:48:51.544+0000 I CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
2026-08-13T09:48:51.544+0000 I CONTROL  [initandlisten] 
> help
        db.help()                    help on db methods
        db.mycoll.help()             help on collection methods
        sh.help()                    sharding helpers
        rs.help()                    replica set helpers
        help admin                   administrative help
        help connect                 connecting to a db help
        help keys                    key shortcuts
        help misc                    misc things to know
        help mr                      mapreduce

        show dbs                     show database names
        show collections             show collections in current database
        show users                   show users in current database
        show profile                 show most recent system.profile entries with time >= 1ms
        show logs                    show the accessible logger names
        show log [name]              prints out the last segment of log in memory, 'global' is default
        use <db_name>                set current database
        db.foo.find()                list objects in collection foo
        db.foo.find( { a : 1 } )     list objects in foo where a == 1
        it                           result of the last line evaluated; use to further iterate
        DBQuery.shellBatchSize = x   set default number of items to display on shell
        exit                         quit the mongo shell
> show dbs
admin                  0.000GB
config                 0.000GB
local                  0.000GB
sensitive_information  0.000GB
users                  0.000GB
> show collections
> use sensitive_information
switched to db sensitive_information
> show collections
flag
> db.flag.find()
{ "_id" : ObjectId("630e3dbcb82540ebbd1748c5"), "flag" : "1b6e6fb359e7c40241b6d431427ba6ea" }
> exit
bye

```


---

# Synced

- What is the default port for rsync? 873
- How many TCP ports are open on the remote host? 1
- What is the protocol version used by rsync on the remote machine? 31
- What is the most common command name on Linux to interact with rsync?  rsync
- What credentials do you have to pass to rsync in order to use anonymous authentication? None
- What is the option to only list shares and files on rsync? --list-only
- flag:
```bash
└─$ rsync rsync://10.129.228.37
public          Anonymous Share

└─$ rsync rsync://10.129.228.37/public/

drwxr-xr-x          4,096 2022/10/25 03:32:23 .
-rw-r--r--             33 2022/10/25 03:02:03 flag.txt

└─$ rsync -av rsync://10.129.228.37/public/ ./local_dir/

receiving incremental file list
created directory ./local_dir
./
flag.txt

sent 50 bytes  received 161 bytes  18.35 bytes/sec
total size is 33  speedup is 0.16

```

