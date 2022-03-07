# Sockets Functions
  - [**nxaccept**](#nxaccept)
  - [**nxbind**](#nxbind)
  - [**nxclose**](#nxclose)
  - [**nxconnect**](#nxconnect)
  - [**nxFD\_CLR**](#nxFD_CLR)
  - [**nxFD\_\_SET**](#nxFD__SET)
  - [**nxFD\_ZERO**](#nxFD_ZERO)
  - [**nixnet\_addr**](#nixnet_addr)
  - [**nixnet\_aton**](#nixnet_aton)
  - [**nixnet\_ntoa**](#nixnet_ntoa)
  - [**nixnet\_ntop**](#nixnet_ntop)
  - [**nixnet\_pton**](#nixnet_pton)
  - [**nxlisten**](#nxlisten)
  - [**nxfreeaddrinfo**](#nxfreeaddrinfo)
  - [**nxgetaddrinfo**](#nxgetaddrinfo)
  - [**nxgetlasterrornum**](#nxgetlasterrornum)
  - [**nxgetlasterrorstr**](#nxgetlasterrorstr)
  - [**nxgetnameinfo**](#nxgetnameinfo)
  - [**nxgetpeername**](#nxgetpeername)
  - [**nxgetsockname**](#nxgetsockname)
  - [**nxgetsockopt**](#nxgetsockopt)
  - [**nxrecv**](#nxrecv)
  - [**nxrecvfrom**](#nxrecvfrom)
  - [**nxselect**](#nxselect)
  - [**nxsend**](#nxsend)
  - [**nxsendto**](#nxsendto)
  - [**nxsetsockopt**](#nxsetsockopt)
  - [**nxshutdown**](#nxshutdown)
  - [**nxsocket**](#nxsocket)
  - [**nxstrerr\_r**](#nxstrerr_r)
  - [**nxIpStackClear**](#nxIpStackClear)
  - [**nxIpStackCreate**](#nxIpStackCreate)
  - [**nxIpStackFreeInfo**](#nxIpStackFreeInfo)
  - [**nxIpStackGetInfo**](#nxIpStackGetInfo)
  - [**nxIpStackOpen**](#nxIpStackOpen)
  - [**nxIpStackGetAllStacksInfoStr**](#nxIpStackGetAllStacksInfoStr)
  - [**nxIpStackFreeAllStacksInfoStr**](#nxIpStackFreeAllStacksInfoStr)
  - [**nxIpStackWaitForInterface**](#nxIpStackWaitForInterface)
# **nxaccept**
## **Purpose**
Accepts a connection on a socket.
## **Format**
nxSOCKET NI\_CDECL nxaccept(
nxSOCKET socket,
struct nxsockaddr \*addr,
nxsocklen\_t \*addrlen);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**struct nxsockaddr \*addr**: Specifies the address to the socket. Typically, an nxsockaddr\_storage structure or protocol-specific structure (nxsockaddr\_in for IPv4 addresses) is passed for this parameter and cast into an nxsockaddr pointer.

**nxsocklen\_t \*addrlen**: Specifies the size, in bytes, of the address structure pointed to by nxsockaddr.
## **Outputs**
### **Return Value**
On success, a file descriptor for the new socket is returned. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxbind**
## **Purpose**
Binds a name to a socket.
## **Format**
int32\_t NI\_CDECL nxbind(
nxSOCKET socket,
const struct nxsockaddr \*name,
nxsocklen\_t namelen);
## **Inputs**
**nxSOCKET socket**: 
Specifies the file descriptor for the socket.

**const struct nxsockaddr \*name**: Specifies the address to the socket. Typically, an nxsockaddr\_storage structure or protocol-specific structure (nxsockaddr\_in for IPv4 addresses) is passed for this parameter and typecast to an nxsockaddr pointer.

**nxsocklen\_t namelen**: Specifies the size, in bytes, of the address structure pointed to by nxsockaddr.
## **Outputs**
### **Return Value**
On success, a file descriptor for the new socket is returned. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxclose**
## **Purpose**
Closes a socket.
## **Format**
int32\_t NI\_CDECL nxclose(
nxSOCKET socket);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.
## **Outputs**
### **Return Value**
On success, zero is returned. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxconnect**
## **Purpose**
Initiates a connection on a socket.
## **Format**
int32\_t NI\_CDECL nxconnect(
nxSOCKET socket,
const struct nxsockaddr \*name,
nxsocklen\_t namelen);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**const struct nxsockaddr \*name**: Specifies the address to the socket. Typically, an nxsockaddr\_storage structure or protocol-specific structure (nxsockaddr\_in for IPv4 addresses) is passed for this parameter and typecast to an nxsockaddr pointer.

**nxsocklen\_t namelen**: Specifies the size, in bytes, of the address structure pointed to by nxsockaddr.
## **Outputs**
### **Return Value**
On success, zero is returned. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxFD\_CLR**
## **Purpose**
Removes the file descriptor *fd* from the set.
## **Format**
int32\_t NI\_CDECL nxfd\_isset(
nxSOCKET socket,
nxfd\_set \*set);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**nxfd\_set \*set**: Adds a file descriptor to set to specify an array of nxSOCKETs.
## **Outputs**
### **Return Value**
If the specified nxfd\_set contains the socket *socket*, then 1 is returned. Otherwise, 0 is returned.
# **nxFD\_ZERO**
## **Purpose**
Removes all sockets from the set. Use this macro as a first step to initialize a file descriptor set.
## **Format**
void nxFD\_ZERO(
nxfd\_set \*set
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**nxfd\_set \*set**: Adds a file descriptor to set to specify an array of nxSOCKETs.
## **Outputs**
### **Return Value**
If the specified nxfd\_set contains the socket *socket*, then 1 is returned. Otherwise, 0 is returned.
# **nxlisten**
## **Purpose**
Listens for connections on a socket.
## **Format**
int32\_t NI\_CDECL nxlisten(
nxSOCKET socket,
int32\_t backlog);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**int32\_t backlog**: Defines the maximum length to which the queue of pending connections for the socket can grow. If a connection request arrives when the queue is full, the client might receive an error with an indication of nxECONNREFUSED or, if the underlying protocol supports retransmission, the request might be ignored so that a later reattempt at connection succeeds.
## **Outputs**
### **Return Value**
On success, zero is returned. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxfreeaddrinfo**
## **Purpose**
Frees the memory that was allocated for the dynamically allocated linked list *res* by nxgetaddrinfo.
## **Format**
void NI\_CDECL nxfreeaddrinfo(
struct nxaddrinfo \*res
);
## **Inputs**
**struct nxaddrinfo \*res**: Specifies the pointer to the head of the linked list *res* allocated by nxgetaddrinfo. This memory will be freed and the pointer becomes invalid after calling this function.
# **nxgetaddrinfo**
## **Purpose**
Returns one or more addrinfo structures, each of which contains an Internet address that can be specified in a call to nxbind or nxconnect.
## **Format**
int32\_t NI\_CDECL nxgetaddrinfo(
nxIpStackRef\_t stackRef,
const char \*node,
const char \*service,
const struct nxaddrinfo \*hints,
struct nxaddrinfo \*\*res
);
## **Inputs**
**nxIpStackRef\_t stack\_ref**: The stackRef parameter references the IP Stack to use for the creation of this socket. This reference is returned from nxIpStackCreate or nxIpStackOpen.

**const char \*node**: Identifies the string notation of the remote address. Currently DNS lookups are not supported, so node must be a valid IP address string.

**const char \*service**: Identifies the remote port number

**const struct nxaddrinfo \*hints**: The hints argument points to an nxaddrinfo structure that specifies criteria for selecting the socket address structures returned in the list pointed to by res. 

The nxaddrinfo structure contains the following fields:

|**Field**|**Description**|
| :-: | :-: |
|int32\_t ai\_flags;|Options for nxgetaddrinfo.|
|int32\_t ai\_family;|Address family|
|int32\_t ai\_socktype;|Socket type|
|int32\_t ai\_protocol;|Protocol type|
|socklen\_t ai\_addrien;|Length of ai\_addr in bytes.|
|struct nxsockaddr ai\_addr|Host address|
|char ai\_canonname;|Cannonical name of the host|
|struct nxaddrinfo ai\_next;|Pointer to next item in the linked list (or null).|

**struct nxaddrinfo \*\*res**:
Creates a pointer to a new nxaddrinfo structure with the information requested after successful completion of the function.
## **Outputs**
### **Return Value**
On success, one or more nxaddrinfo structures are returned, each of which contains an IP address that can be specified in a call to nxbind or nxconnect. On error, nxgetaddrinfo returns the error number, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxgetlasterrornum**
## **Purpose**
Retrieves the value of the calling thread's last-error code.
## **Format**
int32\_t NI\_CDECL nxgetlasterrornum(void);
## **Inputs**
N/A
## **Outputs**
### **Return Value**
Calling thread's last-error code value.
## **Description**
The nxgetlasterrornum function retrieves the calling thread's last-error code value. The last-error code is maintained on a per-thread basis. Multiple threads do not overwrite each other's last-error code.
# **nxgetlasterrorstr**
## **Purpose**
Retrieves the last error produced by the calling thread.
## **Format**
char\* NI\_CDECL nxgetlasterrorstr(
char\* buf,
size\_t buflen);
## **Inputs**
**char\* buf**: Creates a buffer to display the error code string.

**size\_t buflen**: Specifies in bytes the length of the buffer.
## **Outputs**
### **Return Value**
The most recent error produced by the calling thread is returned.
## **Description**
Returns the most recent error as a string. If buf is nullptr, or if buflen ≤1, then buf is not modified. If the error string is longer than buflen, then the error string is returned truncated (buflen - 1).
# **nxgetnameinfo**
## **Purpose**
Converts a socket address to a corresponding host in a protocol-independent manner.
## **Format**
int32\_t NI\_CDECL nxgetnameinfo(
nxIpStackRef\_t stackRef,
const struct nxsockaddr \*addr,
nxsocklen\_t addrlen,
char \*host,
nxsocklen\_t hostlen,
char \*serv,
nxsocklen\_t servlen,
int32\_t flags
);
## **Inputs**
**nxIpStackRef\_t stack\_ref**: The stackRef parameter references the IP Stack to use for the creation of this socket. This reference is returned from nxIpStackCreate or nxIpStackOpen.

**const struct nxsockaddr \*addr**: Specifies the remote IP address.

**nxsocklen\_t addrlen**: Specifies the size, in bytes, of the address structure pointed to by nxsockaddr.

**char \*host**: Pointer to the buffer in which the hostname will be stored. You can specify that no hostname is required by providing a NULL host argument. However, at least one hostname or service name must be requested. DNS lookup is not supported; therefore, the hostname will be the address.

**nxsocklen\_t hostlen**: The size, in bytes, of the buffer in which the hostname will be stored. You can specify that no hostname is required by providing a 0 hostlen argument. However, at least one hostname or service name must be requested.

**char \*serv**: Pointer to the buffer in which the service name will be stored. You can specify that no service name is required by providing a NULL serv argument. However, at least one hostname or service name must be requested.

**nxsocklen\_t servlen**: The size, in bytes, of the buffer in which the service name will be stored. You can specify that no service name is required by providing a 0 servlen argument. However, at least one hostname or service name must be requested.

**int32\_t flags**: Specifies the type of message reception. The flags argument can be zero or multiple flags (bitwise OR). Valid flags are dependent upon the socket protocol (TCP or UDP).
## **Outputs**
### **Return Value**
On success, 0 is returned, and node and service names, if requested, are filled with null-terminated strings, possibly truncated to fit the specified buffer lengths. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxgetpeername**
## **Purpose**
Returns the name of the connected peer socket.
## **Format**
int32\_t NI\_CDECL nxgetpeername(
nxSOCKET socket,
struct nxsockaddr \*addr,
nxsocklen\_t \*addrlen);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**struct nxsockaddr \*addr**: Specifies the socket address of the connected socket.

**nxsocklen\_t \*addrlen**: Specifies the size, in bytes, of the address structure pointed to by nxsockaddr.
## **Outputs**
### **Return Value**
On success, zero is returned. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxgetsockname**
## **Purpose**
Returns the current address to which the socket is bound.
## **Format**
int32\_t NI\_CDECL nxgetsockname(
nxSOCKET socket,
struct nxsockaddr \*addr,
nxsocklen\_t \*addrlen);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**struct nxsockaddr \*addr**: Specifies the socket address.

**nxsocklen\_t \*addrlen**: Specifies the size, in bytes, of the address structure pointed to by nxsockaddr.
## **Outputs**
### **Return Value**
On success, zero is returned. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxgetsockopt**
## **Purpose**
Use to get options for the socket referenced by the file descriptor nxsocket.
## **Format**
int32\_t NI\_CDECL nxgetsockopt(
nxSOCKET socket,
int32\_t level,
int32\_t optname,
void \*optval,
nxsocklen\_t \*optlen
);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**int32\_t level**: Specifies the level at which the option you are calling resides. To use an option at the socket API level, the value is nxSOL\_SOCKET. To use options at any other level, you must supply the protocol number for the protocol that controls the option. For example, to indicate that an option is to be interpreted by the TCP protocol, set level to be the protocol number of TCP.

**int32\_t optname**: Specifies the name of the option to be used to be used with the socket.

**void \*optval**: Identifies the buffer in which the value for the requested option(s) is to be returned.

**nxsocklen\_t \*optlen**: Indicates the size of the buffer identified by optval.
## **Outputs**
### **Return Value**
On success, zero is returned for the standard options. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
## **Options**
IP protocol supports some protocol-specific socket options that can be set with nxsetsockopt and read with nxgetsockopt.


# **nxrecv**
## **Purpose**
Used to receive a message from a socket.
## **Format**
int32\_t NI\_CDECL nxrecv(
nxSOCKET socket,
void \*mem,
int32\_t len,
int32\_t flags);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**void \*mem**: Pointer to a buffer to place received data.

**int32\_t len**: Returns the length in bytes of the message.

**int32\_t flags**: Specifies the type of message reception. The flags argument can be zero or multiple flags (bitwise OR). Valid flags are dependent upon the socket protocol (TCP or UDP).
## **Outputs**
### **Return Value**
On success, these calls return the number of bytes received. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxrecvfrom**
## **Purpose**
Used to receive a message from a socket.
## **Format**
int32\_t NI\_CDECL nxrecvfrom(
nxSOCKET socket,
void \*mem,
int32\_t len,
int32\_t flags,
struct nxsockaddr \*from,
nxsocklen\_t \*fromlen);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**void \*mem**: Pointer to a buffer to place received data.

**int32\_t len**: Returns the length in bytes of the message.

**int32\_t flags**: Specifies the type of message reception. The flags argument can be zero or multiple flags (bitwise OR). Valid flags are dependent upon the socket protocol (TCP or UDP).

**struct nxsockaddr \*from**: Returns the IP address of the source.

**nxsocklen\_t \*fromlen**: Specifies the length of the address.
## **Outputs**
### **Return Value**
On success, these calls return the number of bytes received. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxselect**
## **Purpose**
Enables a program to monitor multiple sockets.
## **Format**
int32\_t NI\_CDECL nxselect(
int32\_t nfds,
nxfd\_set \*readfds,
nxfd\_set \*writefds,
nxfd\_set \*exceptfds,
nxtimeval \*timeout);
## **Inputs**
**int32\_t nfds**: Ignored. This parameter is included for compatibility with BSD-style sockets.

**nxfd\_set \*readfds**: Collects a set of sockets to monitor until they become ready for reading. A socket is ready for reading if a read operation will not block; in particular, a socket is also ready on end-of-file.

After nxselect has returned, readfds will be cleared of all sockets except for those that are ready for reading.

**nxfd\_set \*writefds**: Collects a set of sockets to monitor until they become ready for writing. A file descriptor is ready for writing if a write operation will not block. However, even if a file descriptor indicates as writable, a large write could still block.

After nxselect has returned, writefds will be cleared of all sockets except for those that are ready for writing.

**nxfd\_set \*exceptfds**: Collects a set of sockets to monitor for exceptional conditions (e.g., out-of-band data on a TCP socket).

After nxselect() has returned, exceptfds will be cleared of all sockets except for those for which an exceptional condition has occurred.

**nxtimeval \*timeout**: Specifies the interval that nxselect should block waiting for a socket. 

The call will block until one of the following conditions are met:

- A socket becomes ready.
- The socket or owning IP stack is destroyed.
- The timeout expires.

The timeout interval is rounded up to the system clock granularity; kernel scheduling delays mean that the blocking interval may overrun by a small amount.

If both fields of the nxtimeval structure are zero, then nxselect returns immediately. (This is useful for polling.)

If timeout is specified as NULL, nxselect blocks indefinitely waiting for a file descriptor to become ready.
## **Outputs**
### **Return Value**
On success, nxselect returns the number of sockets contained in the returned descriptor sets *readfds*, *writefds*, and *exceptfds*. The return value may be zero if the timeout expired before any sockets became ready. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
## **Description**
The following macros are provided for modifying sets of sockets:

**nxFD\_ZERO**  initialilzes a file descriptor set *nxfd\_set* after removing all sockets from the set.

**nxFD\_SET**  adds a file descriptor *fd* to a descriptor set.

**nxFD\_CLR**  removes a particular file descriptor *fd* from a descriptor set.

**nxFD\_ISSET**  returns nonzero if the file descriptor *fd* is present in the set, otherwise a zero is returned.
# **nxsend**
## **Purpose**
Transmits a message to another socket.
## **Format**
int32\_t NI\_CDECL nxsend(
nxSOCKET socket,
const void \*dataptr,
int32\_t size,
int32\_t flags);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**const void \*dataptr**: Pointer to the TCP data in the buffer.

**int32\_t size**: Specifies the size of the message in bytes.

**int32\_t flags**: Specifies flags for data transmission. The flags argument can be zero or multiple flags (bitwise OR). Valid flags are dependent upon the socket protocol (TCP or UDP).
## **Outputs**
### **Return Value**
On success, the number of bytes sent is returned.On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxsendto**
## **Purpose**
Transmits a message to another socket.
## **Format**
int32\_t NI\_CDECL nxsendto(
nxSOCKET socket,
const void \*dataptr,
int32\_t size,
int32\_t flags,
const struct nxsockaddr \*to,
nxsocklen\_t tolen);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**const void \*dataptr**: Pointer to the data to send.

**int32\_t size**: Specifies the size of the data to send.

**int32\_t flags**: Specifies flags for data transmission. The flags argument can be zero or multiple flags (bitwise OR). Valid flags are dependent upon the socket protocol (TCP or UDP).

**const struct nxsockaddr \*to**: Specifies the destination address.

**nxsocklen\_t tolen**: Specifies the length of the address.
## **Outputs**
### **Return Value**
On success, the number of bytes sent is returned. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxsetsockopt**
## **Purpose**
Use nxsetsockopt to set options for the socket referenced by the file descriptor nxsocket.
## **Format**
int32\_t NI\_CDECL nxsetsockopt(
nxSOCKET socket,
int32\_t level,
int32\_t optname,
const void \*optval,
nxsocklen\_t optlen
);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**int32\_t level**: Specifies the level at which the option you are calling resides. To use an option at the socket API level, the value is nxSOL\_SOCKET. To use options at any other level, you must supply the protocol number for the protocol that controls the option. For example, to indicate that an option is to be interpreted by the TCP protocol, set level to be the protocol number of TCP.

**int32\_t optname**: Specifies the name of the option to be used to be used with the socket.

**const void \*optval**: Identifies the buffer in which the value for the requested option(s) is to be returned.

**nxsocklen\_t optlen**: Indicates the size of the buffer identified by optval.
## **Outputs**
### **Return Value**
On success, zero is returned for the standard options. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
## **Options**
IP protocol supports some protocol-specific socket options that can be set with nxsetsockopt and read with nxgetsockopt.

Refer to Socket Options for a list of available options.
# **nxshutdown**
## **Purpose**
Shuts down part of a full-duplex connection.
## **Format**
int32\_t NI\_CDECL nxshutdown(
nxSOCKET socket,
int32\_t how);
## **Inputs**
**nxSOCKET socket**: Specifies the file descriptor for the socket.

**int32\_t how**: Specifies the activity to be shut down on the connection; how is enumerated list of values, as represented in the following table:

|**Enumeration**|**Value**|**Description**|
| :-: | :-: | :-: |
|nxSHUT\_RD|0|Further receptions will be disallowed.|
|nxSHUT\_WR|1|Further transmissions will be disallowed.|
|nxSHUT\_RDWR|2|Further receptions and transmissions will be disallowed.|
## **Outputs**
### **Return Value**
On success, zero is returned. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxsocket**
## **Purpose**
Creates an endpoint for communication.
## **Format**
nxSOCKET NI\_CDECL nxsocket(
nxIpStackRef\_t stack\_ref,
int32\_t domain,
int32\_t type,
int32\_t protocol);
## **Inputs**
**nxIpStackRef\_t stack\_ref**: The stackRef parameter references the IP Stack to use for the creation of this socket. This reference is returned from nxIpStackCreate or nxIpStackOpen.

**int32\_t domain**: Specifies a communication domain; this selects the protocol family that will be used for communication. These families are defined in nxsocket.h. NI-XNET currently supports nxAF\_INET.

**int32\_t type**: Specifies the communication semantics. NI-XNET currently supports the following socket types:

|**Type**|**Description**|
| :-: | :-: |
|nxSOCK\_STREAM|Provides sequenced, reliable, two-way, connection-based byte streams. (TCP)|
|nxSOCK\_DGRAM|Provides connectionless, unreliable messages of fixed maximum length. (UDP)|
int32\_t protocol

Specifies a particular protocol to be used with the socket. Typically, only a single protocol supports a particular socket type within a given protocol family, in which case protocol can be specified as 0. However, it is possible that many protocols support the socket type, in which case a particular protocol must be specified in this manner. The protocol number to use is specific to the "communication domain" in which communication is to take place. Valid values are:

|**Protocol**|**Protocol Number**|
| :-: | :-: |
|nxIPPROTO\_IP|0|
|nxIPPROTO\_TCP|6|
|nxIPPROTO\_UDP|8|
|nxIPPROTO\_IPV6|12|
## **Outputs**
### **Return Value**
On success, a file descriptor for the new socket is returned. On error, -1 is returned, and nxgetlasterrornum or nxgetlasterrorstr can retrieve the error code.
# **nxstrerr\_r**
## **Purpose**
Returns a string that describes the error code.
## **Format**
char\* NI\_CDECL nxstrerr\_r(
int errnum,
char\* buf,
size\_t buflen);
## **Inputs**
**int errnum**: Specifies the error code or number.

**char\* buf**: Allocates a buffer that is filled by the function.

**size\_t buflen**: Specifies in bytes the length of the buffer.
## **Outputs**
### **Return Value**
The nxstrerr\_r function returns the appropriate error description string, or an "Unknown error" message if the error number is unknown. If the error string is longer than buflen, then the error string is returned truncated (buflen - 1).

# **nxIpStackClear**
## **Purpose**
Clears (closes) the IP Stack.
## **Format**
nxStatus\_t nxIpStackClear (
nxIpStackRef\_t stackRef);
## **Inputs**
**nxIpStackRef\_t stackRef**: The reference to the IP Stack to clear. This session reference is returned from nxIpStackCreate.
## **Outputs**
### **Return Value**
**nxStatus\_t**

The error code the function returns in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.
# **nxIpStackCreate**
## **Purpose**
Creates an IP stack to use for TCP and/or UDP communication.
## **Format**
nxStatus\_t nxIpStackCreate (
const char \* stackName,
const char \* config,
nxIpStackRef\_t \* stackRef);
## **Inputs**
**const char \* stackName**: The name that uniquely identifies the stack. The syntax for this name allows some special characters, such as space ( ). Invalid characters include forward slash (/), backslash (\), period (.), and tab (\t). The name is not case sensitive. If you do not enter a value for StackName, NI-XNET generates a name to ensure that each stack is unique.

**const char \* config**: The configuration of the IP Stack as a JSON string. For a list of features supported in the configuration, refer to Supported Features.
## **Outputs**
**nxIpStackRef\_t stackRef**: 
The reference to the created IP Stack. This session reference is used with subsequent functions for the IP Stack (for example, to obtain runtime info), TCP Socket, and UDP Socket.
### **Return Value**
**nxStatus\_t**

The error code the function returns in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error. If an error is returned, nxgetlasterrorstr can be used to obtain detailed information about potential problems with the IP Stack configuration.
## **Description**
The IP Stack enables you to create an implementation of the TCP/IP protocol suite for TCP and UDP communication, independent from the limitations of the IP stack native to the operating system.

National Instruments installs documentation for the XNET IP Stack configuration string. The configuration string uses JSON format, and the formal documentation is provided as a JSON schema file. The JSON schema file is supported by a variety of online tools, and in addition to formally describing each field, it can be used to validate your customized JSON configuration string for correctness. To find the XNET IP Stack JSON schema, select **Start»National Instruments»NI-XNET Documentation**.
# **nxIpStackFreeInfo**
## **Purpose**
Frees the memory returned from nxIpStackGetInfo. Always call this function when you are finished with the stack information to avoid memory leaks.
## **Format**
nxStatus\_t nxIpStackFreeInfo (
nxVirtualInterface\_t\* firstVirtualInterface);
## **Inputs**
**nxVirtualInterface\_t\* firstVirtualInterface**: The pointer to the virtual interface returned from nxIpStackGetInfo.
## **Outputs**
### **Return Values**
**nxStatus\_t**

The error code the function returns in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.
# **nxIpStackGetInfo**
## **Purpose**
Gets runtime information for an XNET IP Stack.
## **Format**
nxStatus\_t nxIpStackGetInfo (
nxIpStackRef\_t StackRef,
u32 infoID
nxVirtualInterface\_t\*\* firstVirtualInterface);
## **Inputs**
**nxStackRef\_t StackRef**: The reference to the XNET IP Stack.

**infoID**: Always pass nxIPSTACK\_INFO\_ID to this parameter. This identifies the struct typedefs to return.
## **Outputs**
### **Return Values**
**nxVirtualInterface\_t\*\* firstVirtualInterface**: 
A struct with a pointer to the virtual interface. Use next pointers to go from one virtual interface to the next.

**nxStatus\_t**

The error code the function returns in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.
## **Description**
The organization of this information is similar to the configuration passed into nxIpStackCreate, but this function provides runtime information that does not exist in that configuration. For example, if the configuration specifies using the link-local addressing protocol to acquire an IP address, this function's runtime information returns the actual IP address that was acquired using link-local addressing.
# **nxIpStackOpen**
## **Purpose**
Opens a reference to an IP Stack that has already been created. This may include stacks opened in a different process.
## **Format**
nxStatus\_t nxIpStackOpen (
const char \* stackName,
nxIpStackRef\_t \* stackRef);
## **Inputs**
**const char \* stackName**: The same stackName used with nxIpStackCreate.
## **Outputs**
**nxIpStackRef\_t \* stackRef**: Returns the reference to the opened IP Stack. Pass this value to other functions that use an IP Stack reference.
### **Return Value**
**nxStatus\_t**

The error code the function returns in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.
## **Description**
After an IP Stack is created using nxIpStackCreate, the IP Stack is available for use by multiple processes. The IP Stack maintains a count of the number of times it is created and/or opened, so that it only closes after you call nxIpStackClear that number of times or all owning processes exit. 
# **nxIpStackGetAllStacksInfoStr**
## **Purpose**
Gets runtime information for all XNET IP stacks active on the system. The information is returned in JSON or plain text format.
## **Format**
nxStatus\_t nxIpStackGetAllStacksInfoStr (
uint32\_t formatType, char\*\* info);
## **Inputs**
**nxIPSTACK\_INFO\_STR\_FORMAT\_JSON or nxIPSTACK\_INFO\_STR\_FORMAT\_TEXT**: XNET IP Stack information in JSON plain text format.

**Note**  To parse the JSON string, use the schema in the following directory as an example for reference: C:\Users\Public\Documents\National Instruments\NI-XNET\Documentation\xnetStackInfoExampleSimple.json
## **Outputs**
**info**: A pointer to the string containing the XNET IP Stacks information.
### **Return Values**
nxStatus\_t

The error code the function returns in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.
# **nxIpStackFreeAllStacksInfoStr**
## **Purpose**
Frees the memory returned from nxIpStackGetAllStacksInfoStr. Always call this function when you are finished with the stacks information to avoid memory leaks.
## **Format**
void nxIpStackFreeAllStacksInfoStr(
char\* info);
## **Inputs**
**Info**: The pointer to the string returned from nxIpStackGetAllStacksInfoStr.
# **nxIpStackWaitForInterface**
## **Purpose**
Waits for interface(s) in the IP Stack to be ready for communication.
## **Format**
nxStatus\_t nxIpStackWaitForInterface (
nxIpStackRef\_t stackRef,
const char \* localInterface,
i32 timeoutMs);
## **Inputs**
**nxIpStackRef\_t stackRef**: The reference to the IP Stack.

**const char \* localInterface**: The specific virtual interface in the IP Stack on which to wait for configuration. If localInterface is empty (default), this function waits for all virtual interfaces in the IP Stack to successfully configure. If localInterface is not empty, this function waits for a specific virtual interface. The virtual interface is identified using one of the following (as returned from nxIpStackGetInfo): 

- virtual interface name (recommended)
- string that represents the decimal value of ifIndex
- unicast IP address from the IP address list

**i32 timeoutMs**: 
The time, in milliseconds, that the function waits to complete before returning a timeout error. The default is 60,000 ms. Pass a value of -1 to wait indefinitely.
## **Outputs**
### **Return Value**
**nxStatus\_t**

The error code the function returns in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.
## **Description**
If an interface in the IP Stack acquires its unicast IP address dynamically (for example, using link-local addressing), it can take time for this acquisition to complete after creation of the IP Stack. This function enables the application to wait for an interface to be completely configured before creating sockets.
