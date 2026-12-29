# Before you start: the ready check

Before an integration's first **Start**, the **Integrations** page checks what the integration needs from this server: a free port, a folder it can write to, a database that accepts its connection. Each need is one line in a list titled **Before you start** with the integration's name. The server fills in each line itself, and a line that needs attention has a button that opens the designer on the step to change.

## When the list shows

The list appears in the selected integration's detail on the **Integrations** page, under its header, when all of these hold:

- The integration is stopped and has taken no messages: its message count and its failed message count are both zero. An integration that ran and took nothing shows the list. One that has taken a message does not.
- You may start the integration and see its definition.
- You are an administrator, or you are looking at the server the console is served from. On an attached server, someone who is not an administrator sees no list.

The server is asked when you select such an integration, when its saved definition changes, when you come back to the **Integrations** page from another page, and when you press **Check again**. The page's regular refresh does not run the check.

After you import an integration with **Import this integration?** or with **Open its file** on an empty **Integrations** page, the page opens with that integration selected, so the list is the first thing you see. See [Get my integration](get-my-workflow.md).

## Reading a line

Each line has one of three marks:

| Mark | Meaning |
| --- | --- |
| ✓ (Fine) | The server checked this need and it is met. |
| ✗ (To set) | Something must be set or changed before the integration can run. |
| – (Not checked) | The server could not check this need, or it is checked when the integration runs. A dash does not hold **Start** back. |

A line can have a softer second line under it: the account the Integration Soup service runs as (under a folder it may not use), the database driver's own words for a failure, or why a connection was not tried.

When an integration has two steps of one kind, a line names the step, for example "“Write CSV” has no folder yet". A step that is turned off in the integration is not checked. A line shows a path or an address only as the integration stores it. Where a global variable's value is part of it, the line says "the file writer's folder" or "an address" in its place, so a variable's value is never shown.

## What each line checks

### Ports

For a receiver that listens on a port (a TCP/MLLP receiver, a DICOM receiver, or an HTTP receiver on a port of its own):

| Line | Meaning |
| --- | --- |
| ✓ Port 22222 is free | Nothing listens on the port. |
| ✗ The receiver has no valid port | The port is not between 1 and 65535. |
| ✗ Port 22222 is in use by the integration “Lab results in” | A running integration on this server listens on that port. |
| ✗ Port 22222 is in use by another program on this server | Another program listens on that port. |
| ✗ Port 104 needs root rights on Linux. Use a port from 1024 up. | On Linux, the service has no right to a port under 1024. |
| ✗ The receiver listens on 10.1.2.3, which is not an address of this server | The TCP receiver's own address is an IP address this server does not have. |
| – Port 22222 could not be checked | The system's table of listening ports could not be read. |

A TCP receiver's address is compared the way the receiver binds it: listening on every address meets any listener on the port, and a named address meets the same address and "every address". A host name in that field is not looked up and is treated as every address.

An HTTP receiver can share a port with another running HTTP receiver that has a different service name:

- ✓ Port 8080 is shared with the integration “Orders in”
- ✗ Port 8080 with the service name “orders” is in use by the integration “Orders in”
- – Another program already uses port 8080. A web receiver can share a port only with other Windows web services. (Windows only.)

An HTTP receiver with no service name gets ✗ The receiver has no service name yet. On Integration Soup's own address, an HTTP receiver is found by its service name alone: ✓ The service name “orders” is free, or ✗ The service name “orders” is in use by the integration “Orders in”. Service names are compared without regard to letter case.

A legacy **Web Service Receiver** gets ✗ The legacy Web Service Receiver does not run in this version. See [Web Service Receiver](../integration-workflows/receiver-activities/web-service-receiver.md). A receiver that is turned off gets ✗ The receiver is disabled.

### Folders and the service account's rights

The folder lines are about the account the Integration Soup service runs as, not your own sign-in. A crossed line names that account, for example "Integration Soup runs as NT AUTHORITY\SYSTEM." A drive letter mapped for a person's own Windows account is not there for a service.

For a **file writer**:

| Line | Meaning |
| --- | --- |
| ✓ Integration Soup can write to C:\Output | The folder exists and the service may add files to it. |
| ✓ Integration Soup can create C:\Output\HL7 | The folder does not exist yet, and the service may create it. The file writer creates its folder when it writes. |
| ✗ The file writer has no folder yet | There is no path, or only a file name with no folder. |
| ✗ The file writer's folder is not a full path: out\hl7 | The folder is a relative path. |
| ✗ C:\Output is a Windows path, and this server runs Linux | The path cannot exist on this server. |
| ✗ Integration Soup cannot write to C:\Output | The service may not add files to the folder, or a file of that name is in the way. |
| ✗ Integration Soup cannot create C:\Output\HL7 | The folder does not exist, and the service may not create it. |
| ✗ D:\Output is on a drive or share this server cannot reach | No folder on the path exists, up to the drive or share. |
| – The file writer's folder is set by each message, so it is checked when the integration runs | The folder begins with a variable that only a message fills in. |
| – C:\Output could not be checked | The system gave no usable answer within 3 seconds. |

Global variables in a path are filled in first. Where a path has a message variable further along, the part before it is checked. When the file writer moves finished files, the folder for finished files gets the same lines.

For a **directory scanner**, which reads its folder and does not create it:

- ✓ Integration Soup can read C:\In
- ✗ The directory scanner has no folder yet
- ✗ The folder C:\In does not exist
- ✗ Z:\In is on a drive or share this server cannot reach
- ✗ Integration Soup cannot read C:\In
- ✗ Integration Soup can read C:\In but cannot change it, and the scanner removes each file it has read (when the scanner deletes or moves the files it reads, or the ones that fail)

The scanner's folders for files it has read and for files that fail are checked as a file writer's folder is, when they are used.

### Databases

For a database receiver or a database sender:

| Line | Meaning |
| --- | --- |
| ✓ The database answers | The connection opened. |
| ✗ The database step has no connection yet | No connection is set. |
| ✗ The connection named “Lab” is not in this server's configuration | The step names a connection the server does not hold. |
| ✗ The database did not answer within 5 seconds | Nothing answered in time. |
| ✗ Integration Soup could not connect to the database server | Nothing answers at the address, what answers is not a database server, or the connection failed before sign-in (for example, an untrusted certificate). |
| ✗ The database did not accept the connection | The database server answered and refused the connection, for example a wrong user name or password. |
| ✗ The database connection is not written correctly | The driver cannot read the connection string. |
| ✗ OLE DB connections work only on Windows, and this server runs Linux | OLE DB on a Linux server. |
| – This kind of connection (ODBC) is tested when the integration runs | ODBC, SQLite and OLE DB (on Windows) are not opened by the check. Opening a file-based connection can create a lock file or the database file itself. |
| – The database connection has not been tested yet | The connection was not tried this time. The second line says why. |

A global variable in the connection is filled in, and a named connection is looked up in the server's configuration, before the connection is tried. The connection string itself never appears in a line. When you may see message data, the second line shows the database driver's own words for a failure, cut to one line. Everyone else sees the plain line.

#### SQL Server and certificates

The newer SQL Server provider encrypts the connection by default and checks the server's certificate. Against a SQL Server that uses its own self-signed certificate, the line reads ✗ Integration Soup could not connect to the database server, with the certificate error under it. To fix it, have the Integration Soup server trust that certificate, or give SQL Server a certificate the server trusts. For a test server only, you can add `TrustServerCertificate=True` to the connection string.

### Senders

A sender is never connected to and nothing is sent. Two things are read from its settings:

- ✗ The TCP sender sends to this integration's own port (22222), so each message would come straight back. The sender's address is this computer (`localhost`, a `127.x.x.x` address, the computer's name, or one of its own addresses) and its port is the integration's own receiver port.
- ✗ The TCP sender has no address yet. HTTP, web service and DICOM senders get the same line when they have no address.

A wrong address or a closed port at the far end is found by the first message.

### An integration that needs nothing

An integration that needs nothing from the server, such as a timer and code, shows "Nothing on this server needs setting first." and **Start**.

## Fixing a crossed line

A crossed line has one button for someone who may edit the integration: **Choose a folder**, **Change the port**, **Set the connection**, **Set where it sends** or **Open the step**. The button opens the integration's designer with that step selected and its **Details** open, where its port, folder, connection or address is set. Change it, save, and come back to the **Integrations** page: the list is checked again.

The designer's address can name the step: `integration-workflows/edit/{workflow id}?step={step id}`.

## The footer: Check again and Start

The footer says how many things are left: "1 thing to set", "3 things to set", "Ready to start" when every line is ticked, or "Nothing found to set" when nothing is crossed and at least one line is a dash.

- **Check again** asks the server to check every line again. While it runs, the footer says "Checking again…" and the old lines stay until the new answer comes.
- **Start** starts the integration, as the **Start** in the integration's header does. It stays off while any line is crossed, while the check is running, and until the first answer has come. The header's **Start**, **Edit** and **More** are unaffected by the list.

The whole answer comes within about 10 seconds. A line with no answer by then gets a dash, such as "could not be checked in time" or "The database did not answer in time". If no answer can be had, the list says "The check could not be made." and offers **Check again**. The header's **Start** works as usual.

The list goes away once the integration is running or has taken a message.

### Database sign-ins are not repeated

A wrong password tried again and again can lock an account that running integrations also use, and the check runs whenever someone selects an integration. So the server keeps each database answer in memory:

- A connection that opened is not tried again for 5 minutes.
- A server that did not answer or could not be reached is not tried again for 1 minute.
- A refused connection, and one the driver cannot read, is not tried again by itself until the connection is changed or someone presses **Check again**.
- After any refused connection, no other connection on that server is tried by itself for 10 minutes, except for an integration saved since. Those lines get a dash with "Another connection was refused a moment ago, so this one was not tried. Check again tests it."
- **Check again** stops at its first refused connection, and tries one connection at most once every 10 seconds.

One connection is tried at a time on a server, so each check makes at most one failed sign-in. The PostgreSQL driver itself retries a refused sign-in once inside a single open, as it does when the integration runs, so the database's log can show two refused sign-ins for one check.

## The check leaves no trace

The check reads; it does not change anything or send anything.

- **Ports:** the server reads its own list of running integrations and the operating system's table of listening ports. It never opens, binds or connects a socket.
- **Folders:** the server asks the operating system whether the folder exists and whether the service account may list it, add a file to it or create a folder in it. It never creates, writes, renames or deletes a file or folder, and it reads no file's content. Where folder access auditing is turned on in Windows, the Security log can show the question, as it shows any program that opens the folder.
- **Databases:** the server opens the connection the way the step would, with connection pooling off, and closes it. It runs no statement of its own. Whatever the driver does by itself while opening (its sign-in, and with PostgreSQL a read of the server's version and types) happens, as it does when the integration runs.
- **Senders:** nothing is connected to and no message is sent.
- **Records:** the check writes no audit entry, and no log line holds a path, a connection or a variable's value.

## What the check does not cover

- A sender's far end: its address and port are tested by the first message.
- Firewalls and container port mappings, which can keep other computers from a free port.
- Certificates, Azure Service Bus, Extension Libraries the integration needs, the license's limit on integrations, and schedules.
- Steps inside a branch that is turned off.
- Editing a setting in the list. The designer is where an integration is changed.
