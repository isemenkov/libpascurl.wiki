TSession
========
Class peresent cURL session to assign request params.

### Constructor

```pascal
constructor Create;
```
Create a new session.

### Properties
##### Opened
Check if session opened and correctly.
```pascal
property Opened : Boolean;
```
Access|
------|
ReadOnly|

##### Url
The parameter should be a string which must be URL-encoded in the following format: scheme://host:port/path libcurl doesn't validate the syntax or use this variable until the transfer is issued.

If the given URL is missing a scheme name (such as "http://" or "ftp://" etc) then libcurl will make a guess based on the host. If the outermost sub-domain name matches DICT, FTP, IMAP, LDAP, POP3 or SMTP then that protocol will be used, otherwise HTTP will be used.

The host part of the URL contains the address of the server that you want to connect to. This can be the fully qualified domain name of the server, the local network name of the machine on your network or the IP address of the server or machine represented by either an IPv4 or IPv6 address.

[http://www.example.com/]

[http://hostname/]

[http://192.168.0.1/]

[http://[2001:1890:1112:1::20]/]

It is also possible to specify the user name, password and any supported login options as part of the host, for the following protocols, when connecting to servers that require authentication:

[http://user:password@www.example.com] 

[ftp://user:password@ftp.example.com]

[smb://domain%2fuser:password@server.example.com]

[imap://user:password;options@mail.example.com]

[pop3://user:password;options@mail.example.com]

[smtp://user:password;options@mail.example.com]
```pascal
property Url : string;
```
Access|
------|
WriteOnly|
