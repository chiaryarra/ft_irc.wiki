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
_socket must be close after using._
```
close(sockfd);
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


