* ## socket  
_opens a network socket and returns a channel identifier that may be used in future invocations of commands._  

**It returns:**  
* _>= 0 → file descriptor (success)_  
* _-1 → error_

```
## Usage example
int sockfd = socket(AF_INET, SOCK_STREAM, 0);
if (sockfd < 0)
{
	std::cerr << "Error creating socket\n";
	return 1;
}
```
_socket must be closed after using._
```
close(sockfd);
```
* ## setsockopt  
_shall set the option specified by the option_name argument, at the protocol level specified by the level argument, to the value pointed to by the option_value argument for the socket associated with the file descriptor specified by the socket argument._  

_The **level** argument specifies the protocol level at which the option resides. To set options at the socket level, specify the level argument as SOL_SOCKET. To set options at other levels, supply the  appropriate level identifier for the protocol controlling the option. For example, to indicate that an option is interpreted by the TCP (Transport Control Protocol), set level to IP‐PROTO_TCP._  

_The **option_name** argument specifies a single option to set. It can be one of the socket-level options defined in <sys_socket.h>. If  option_name is equal to SO_RCVTIMEO or SO_SNDTIMEO and the implementation supports setting the option, it is unspecified whether the struct timeval pointed to by option_value is stored as provided by this function or is rounded up to align with the resolution of the clock being used. If setsockopt() is called with option_name equal to SO_ACCEPTCONN, SO_ERROR, or SO_TYPE, the behavior is unspecified._  

**It returns:**  
* _>= 0 → file descriptor (success)_  
* _-1 → error_
```
## Usage example
int opt = 1;
if (setsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt)) < 0) {
    perror("setsockopt");
}
```
* ## getsockname  
_The  getsockname()  function shall retrieve the locally-bound name of the specified socket, store this address in the sockaddr structure pointed to by the address argument, and store the length of this address in the object pointed to by the address_len argument._  

**It returns:**  
* _>= 0 → file descriptor (success)_  
* _-1 → error_
```
struct sockaddr_in localAddr;
    socklen_t addrLen = sizeof(localAddr);

    if (getsockname(sockfd, (struct sockaddr*)&localAddr, &addrLen) < 0)
    {
        perror("getsockname");
        close(sockfd);
        return 1;
    }

    std::cout << "Assigned port: "
              << ntohs(localAddr.sin_port)
              << std::endl;
```
* ## getprotobyname  
_returns a protoent structure for the entry from the database that matches the protocol name name.  A connection is opened to the database if necessary. A null pointer if an error occurs or the end of the file is reached._

```
## protoent struct
struct protoent {
       char  *p_name;       /* official protocol name */
       char **p_aliases;    /* alias list */
       int    p_proto;      /* protocol number */
}
```
```
## Usage example
const char* protocol_name = "tcp";

struct protoent* proto = getprotobyname(protocol_name);

if (proto == NULL) {
    std::cerr << "Protocol not found." << std::endl;
    return 1;
}

std::cout << "Official name: " << proto->p_name << std::endl;
std::cout << "Protocol number: " << proto->p_proto << std::endl;

std::cout << "Aliases:" << std::endl;
for (int i = 0; proto->p_aliases[i] != NULL; ++i) {
    std::cout << "  " << proto->p_aliases[i] << std::endl;
}
```

* ## gethostbyname  
_returns a structure of type hostent for the given host name or null point on error._  
```
## Usage example
struct hostent* server = gethostbyname("example.com");
if (server == NULL)
{
	std::cerr << "No such host\n";
	close(sockfd);
	return 1;
}
```
* ## sockaddr_in  
_Describes an IPv4 Internet domain socket address. It's used by connect function._  

```
## Implementation of struct sockaddr_in
struct sockaddr_in {
	sa_family_t     sin_family;     /* AF_INET */
	in_port_t       sin_port;       /* Port number */
	struct in_addr  sin_addr;       /* IPv4 address */
};

struct in_addr {
	in_addr_t s_addr;
};

typedef uint32_t in_addr_t;
typedef uint16_t in_port_t;
```
```
## Usage example
struct sockaddr_in serv_addr;
std::memset(&serv_addr, 0, sizeof(serv_addr));

serv_addr.sin_family = AF_INET;
std::memcpy(&serv_addr.sin_addr.s_addr,
                server->h_addr,
                server->h_length);
serv_addr.sin_port = htons(80);
```
* ## connect  
_shall attempt to make a connection on a connection-mode socket or to set or reset the peer address of a connectionless-mode socket. The function takes the following arguments:_  
* **socket ->** Specifies the file descriptor associated with the socket.  
* **address ->** Points to a sockaddr structure containing the peer address. The length and format of the address depend on the address family of the socket.  
* **address_len ->** Specifies the length of the sockaddr structure pointed to by the address argument.  
```
#Usage example

if (connect(sockfd, (struct sockaddr*)&serv_addr, sizeof(serv_addr)) < 0)
{
	std::cerr << "Connection failed\n";
	close(sockfd);
	return 1;
}
```