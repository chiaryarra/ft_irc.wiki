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

if (proto == nullptr) {
    std::cerr << "Protocol not found." << std::endl;
    return 1;
}

std::cout << "Official name: " << proto->p_name << std::endl;
std::cout << "Protocol number: " << proto->p_proto << std::endl;

std::cout << "Aliases:" << std::endl;
for (int i = 0; proto->p_aliases[i] != nullptr; ++i) {
    std::cout << "  " << proto->p_aliases[i] << std::endl;
}
```

* ## gethostbyname  
_returns a structure of type hostent for the given host name or null point on error._  
```
## Usage example
struct hostent* server = gethostbyname("example.com");
if (server == nullptr)
{
	std::cerr << "No such host\n";
	close(sockfd);
	return 1;
}
```
* ## getaddrinfo & freeaddrinfo
_returns one or more addrinfo structures, each of which contains an Internet address that can be specified in a call to <u>bind</u> or <u> connect</u>._  
```
## struct implementation
struct addrinfo {
       int              ai_flags;
       int              ai_family;
       int              ai_socktype;
       int              ai_protocol;
       socklen_t        ai_addrlen;
       struct sockaddr *ai_addr;
       char            *ai_canonname;
       struct addrinfo *ai_next;
};
```
```
## Usage example
const char* hostname = "example.com";
const char* port = "80"; // HTTP

struct addrinfo hints;
struct addrinfo* res;
struct addrinfo* p;

// Clear hints structure
std::memset(&hints, 0, sizeof(hints));
hints.ai_family = AF_UNSPEC;      // IPv4 or IPv6
hints.ai_socktype = SOCK_STREAM;  // TCP
hints.ai_flags = 0;
hints.ai_protocol = 0;

int status = getaddrinfo(hostname, port, &hints, &res);
if (status != 0)
{
    std::cerr << "getaddrinfo error: " 
              << gai_strerror(status) << std::endl;
    return 1;
}

int sockfd;

// Loop through results and try to connect
for (p = res; p != NULL; p = p->ai_next)
{
    sockfd = socket(p->ai_family, p->ai_socktype, p->ai_protocol);
    if (sockfd == -1)
        continue;
    if (connect(sockfd, p->ai_addr, p->ai_addrlen) == 0)
    {
        std::cout << "Connected successfully!" << std::endl;
        break;
    }

    close(sockfd);
}

if (p == NULL)
{
    std::cerr << "Failed to connect" << std::endl;
    freeaddrinfo(res);
    return 1;
}

// Always free after use
freeaddrinfo(res);
```

* ## bind
_shall assign a local socket address <u>address</u> to a socket identified by descriptor socket that has no local socket address assigned. Sockets created with the <u>socket()</u> function are initially unnamed; they are identified only by their address family._  
```
## Usage example
if (bind(server_fd,
         (struct sockaddr*)&server_addr,
         sizeof(server_addr)) < 0)
{
    std::cerr << "Bind failed\n";
    close(server_fd);
    return 1;
}

std::cout << "Bind successful on port 8080\n";

// Listen for connections
if (listen(server_fd, 5) < 0)
{
    std::cerr << "Listen failed\n";
    close(server_fd);
    return 1;
}

std::cout << "Server listening...\n";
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


* ## listen
_shall mark a connection-mode socket, specified by the socket argument, as accepting connections. The  backlog argument provides a hint to the implementation which the implementation shall use to limit the number of outstanding connections in the socket's listen queue._  

**It returns:**  
* _>= 0 → file descriptor (success)_  
* _-1 → error_

```
## Usage example
## After binding socket to address
if (listen(server_fd, 5) < 0)
{
    perror("listen failed");
    return 1;
}
std::cout << "Server listening on port 8080..." << std::endl;
```

* ## accept
_shall extract the first connection on the queue of pending connections, create a new socket with the same socket type protocol and address family as the specified socket, and allocate a new file descriptor for that socket._

```
## usage example
## after start listening then run the command 'nc localhost 8080' on terminal
int client_fd = accept(server_fd,
                      (sockaddr*)&client_addr,
                      &client_len);

if (client_fd < 0)
{
    perror("accept");
    return 1;
}

// Convert client IP to readable string
char client_ip[INET_ADDRSTRLEN];
inet_ntop(AF_INET, &client_addr.sin_addr,
          client_ip, INET_ADDRSTRLEN);

std::cout << "Client connected from "
          << client_ip
          << ":" << ntohs(client_addr.sin_port)
          << std::endl;
```

* ## htons, htonl, ntohs, ntohl
_converts the data from host byte order to network byte order. Network protocols (like TCP/IP) use big-endian byte order (called network byte order). Most modern machines (x86, x86_64) use little-endian. These functions ensure correct byte ordering when sending/receiving data over a network._  

```
uint16_t host_short = 0x1234;
uint32_t host_long  = 0x12345678;

// Convert from host byte order to network byte order
uint16_t net_short = htons(host_short);
uint32_t net_long  = htonl(host_long);

std::cout << "Original short (host): 0x" << std::hex << host_short << std::endl;
std::cout << "After htons (network): 0x" << net_short << std::endl;

std::cout << "Original long (host): 0x" << host_long << std::endl;
std::cout << "After htonl (network): 0x" << net_long << std::endl;

// Convert back from network to host byte order
uint16_t converted_short = ntohs(net_short);
uint32_t converted_long  = ntohl(net_long);

std::cout << "After ntohs (back to host): 0x" << converted_short << std::endl;
std::cout << "After ntohl (back to host): 0x" << converted_long << std::endl;
```
```
## Real world example
sockaddr_in addr{};
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);              // convert port to network order
addr.sin_addr.s_addr = htonl(INADDR_ANY); // convert IP to network order
```

* ## inet_addr
_converts the Internet host address <b>cp</b> from the IPv4 numbers-and-dots notation into binary form (in network byte order) and stores it in the structure that <b>inp</b> points to._
```
## Usage example

#include <iostream>
#include <arpa/inet.h>
#include <netinet/in.h>

int main(int argc, char **argv)
{
	in_addr_t addr;

	if (argc == 2)
	{
		addr = inet_addr(argv[1]);
		if (addr == INADDR_NONE)
		{
			std::cerr << "Invalid IP address!" << std::endl;
			return 1;
		}
		std::cout << "IP address: " << argv[1] << std::endl;
		std::cout << "Binary (network byte order): " << addr << std::endl;
	}
	return 0;
}
```


* ## inet_ntoa & inet_addr
_inet_ntoa converts an Internet host address, given in network byte order, to a string in IPv4 dotted-decimal notation.  The string is returned in a statically allocated buffer, which subsequent calls will overwrite._  
_inet_addr converts an Internet host address from IPv4 numbers-and-dots notation into binary data in network byte order. If the input is invalid, INADDR_NONE (usually -1) is returned. Use of this function is problematic because -1 is a valid address (255.255.255.255)._
```
## example
#include <iostream>
#include <arpa/inet.h>
#include <netinet/in.h>

int main()
{
    in_addr addr;

    // Convert string to binary first
    addr.s_addr = inet_addr("192.168.1.10");
    std::cout << "IP address: " << addr.s_addr << std::endl;

    // Convert back to string
    char* ip_str = inet_ntoa(addr);
    std::cout << "IP address: " << ip_str << std::endl;

    return 0;
}
```


* ## inet_ntop
_This  function converts the network address structure src in the af address family into a character string. The resulting string is copied to the buffer pointed to by dst, which must be a non-null pointer.  The caller specifies the number of bytes available in this buffer in the argument size. inet_ntop() extends the inet_ntoa function to support multiple address families, inet_ntoa is now considered to be deprecated in favor of inet_ntop._
```
#include <iostream>
#include <arpa/inet.h>
#include <netinet/in.h>

int main()
{
    in_addr     addr;
    char        buffer[INET_ADDRSTRLEN];

    addr.s_addr = inet_addr("192.168.1.10");

    inet_pton(AF_INET, "192.168.1.50", &addr);
    std::cout << addr.s_addr << std::endl;

    if (inet_ntop(AF_INET, &addr, buffer, INET_ADDRSTRLEN) == NULL) {
        std::cerr << "inet_ntop failed\n";
        return 1;
    }

    std::cout << "Converted back to string: " << buffer << std::endl;
    return 0;
}
```

* ## send
_shall initiate transmission of a message from the specified socket to its peer. It shall send a message only when the socket is connected. If the socket is a connectionless-mode socket, the message shall be sent to the pre-specified peer address._
```
## 1. create socket
## 2. setup server address
## 3. connect to server
## 4. send message
const char* msg = "Hello from server!\n";
send(client_fd, msg, std::strlen(msg), 0);
## 5. close socket
```

* ## recv
_shall receive a message from a connection-mode or connectionless-mode socket. It is normally used with connected sockets because it does not permit the application to retrieve the source address of received data._
```
## 1. create socket
## 2. setup server address
## 3. connect to server
## 4. receive message
char buffer[1024];
ssize_t bytes_received = recv(sockfd, buffer, sizeof(buffer) - 1, 0);

if (bytes_received < 0)
{
    perror("recv");
} 
else if (bytes_received == 0)
{
    std::cout << "Server closed connection\n";
} 
else
{
    buffer[bytes_received] = '\0';  // null-terminate
    std::cout << "Received: " << buffer << std::endl;
}
## 5. close socket
```

* ## signal
_it chooses one of three ways in which receipt of the signal number sig is to be subsequently handled. If the value of func is SIG_DFL, default handling for that signal shall occur. If the value of func is SIG_IGN, the signal shall be ignored. Otherwise, the application shall ensure that func points to a function to be called when that signal occurs. An invocation of such a function because of a signal, or (recursively) of any further functions called by that invocation (other than functions in the standard library), is called a ‘‘signal handler''._
```
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

// Signal handler function
void handle_sigint(int sig)
{
    printf("\nCaught signal %d (SIGINT). Exiting gracefully...\n", sig);
    _exit(0);
}

int main(void)
{
    // Register the handler for SIGINT
    if (signal(SIGINT, handle_sigint) == SIG_ERR)
    {
        perror("signal");
        return 1;
    }

    printf("Program is running. Press Ctrl + C to trigger SIGINT.\n");

    while (1)
    {
        printf("Working...\n");
        sleep(1);
    }

    return 0;
}
```


* ## sigaction & sigemptyset
_sigaction allows the calling process to examine and/or specify the action to be associated with a specific signal._  
_sigemptyset initializes the signal set given by set to empty, with all signals excluded from the set._

```
#include <stdio.h>
#include <signal.h>
#include <unistd.h>
#include <string.h>

void handle_sigint(int sig)
{
    const char *msg = "\nSIGINT received. Exiting safely...\n";
    write(STDOUT_FILENO, msg, strlen(msg)); // async-signal-safe
    _exit(0);
}

int main(void)
{
    struct sigaction sa;

    sa.sa_handler = handle_sigint;  // function to call
    sigemptyset(&sa.sa_mask);       // no additional signals blocked
    sa.sa_flags = 0;                // no special flags

    if (sigaction(SIGINT, &sa, NULL) == -1)
    {
        perror("sigaction");
        return 1;
    }

    printf("Running... Press Ctrl+C\n");

    while (1)
    {
        printf("Working...\n");
        sleep(1);
    }

    return 0;
}
```

* ## sigfillset
_initializes set to full, including all signals. It initializes sigset_t with all signals, unlike <u>sigemptyset</u>._
```
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

void handler(int signo)
{
    printf("Handling signal %d\n", signo);
    sleep(3);  // simulate long work
    printf("Handler finished\n");
}

int main(void)
{
    struct sigaction sa;

    sa.sa_handler = handler;

    // Block ALL signals while handler runs
    sigfillset(&sa.sa_mask);

    sa.sa_flags = 0;

    if (sigaction(SIGINT, &sa, NULL) == -1)
    {
        perror("sigaction");
        return 1;
    }

    printf("Press Ctrl+C or send other signals...\n");

    while (1)
        pause();
}
```

* ## sigaddset & sigdelset
_add and delete respectively signal signum from set (sigset_t)._
```
#include <stdio.h>
#include <signal.h>
#include <unistd.h>

void handler(int signo)
{
    printf("Handler started for signal %d\n", signo);
    sleep(5);  // simulate long work
    printf("Handler finished\n");
}

int main(void)
{
    struct sigaction sa;

    sa.sa_handler = handler;
    sa.sa_flags = 0;

    /*
     * Start by blocking ALL signals during handler
     */
    sigfillset(&sa.sa_mask);

    /*
     * Now allow some specific signals while handler runs
     */
    sigdelset(&sa.sa_mask, SIGUSR1);  // Allow SIGUSR1
    sigdelset(&sa.sa_mask, SIGINT);   // Remove SIGINT (optional clarity)

    /*
     * And explicitly ensure SIGTERM is blocked
     */
    sigaddset(&sa.sa_mask, SIGTERM);  // (already blocked, but shown for clarity)

    if (sigaction(SIGINT, &sa, NULL) == -1)
    {
        perror("sigaction");
        return 1;
    }

    printf("PID: %d\n", getpid());
    printf("Send signals while handler runs:\n");
    printf("  Ctrl+C → SIGINT\n");
    printf("  kill -15 <pid> → SIGTERM\n");
    printf("  kill -10 <pid> → SIGUSR1\n");

    while (1)
        pause();

    return 0;
}
```


* ## sigismember
_tests whether signum is a member of set(sigset_t)._
**It returns:**  
* _>= 0 → file descriptor (success)_  
* _-1 → error_

```
sigset_t set;

sigemptyset(&set);
sigaddset(&set, SIGINT);

if (sigismember(&set, SIGINT))
    printf("SIGINT is in the set\n");
else
    printf("SIGINT is NOT in the set\n");

if (sigismember(&set, SIGTERM))
    printf("SIGTERM is in the set\n");
else
    printf("SIGTERM is NOT in the set\n");
```


* ## lseek
_it is used to move (reposition) the read/write offset of an open file descriptor._  

* fd → file descriptor
* offset → number of bytes to move
* whence → reference point:

* SEEK_SET → beginning of file
* SEEK_CUR → current position
* SEEK_END → end of file
```
#include <unistd.h>
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int fd = open("example.txt", O_RDONLY);
    if (fd == -1)
    {
        perror("open");
        return 1;
    }

    char buffer[6];
    buffer[5] = '\0';

    // Read first 5 bytes
    read(fd, buffer, 5);
    printf("First read: %s\n", buffer);

    // Move file offset back to beginning
    if (lseek(fd, 0, SEEK_SET) == -1)
    {
        perror("lseek");
        close(fd);
        return 1;
    }

    // Read again
    read(fd, buffer, 5);
    printf("Second read: %s\n", buffer);

    close(fd);
    return 0;
}
```


* ## fstat
_allows you to retrieve information about a file using a file descriptor_

```
#include <stdio.h>
#include <stdlib.h>
#include <fcntl.h>
#include <unistd.h>
#include <sys/stat.h>

int main(void)
{
    int fd = open("example.txt", O_RDONLY);
    if (fd == -1)
    {
        perror("open");
        return 1;
    }

    struct stat sb;

    if (fstat(fd, &sb) == -1)
    {
        perror("fstat");
        close(fd);
        return 1;
    }

    printf("File size: %ld bytes\n", (long)sb.st_size);

    if (S_ISREG(sb.st_mode))
        printf("It is a regular file\n");
    else if (S_ISDIR(sb.st_mode))
        printf("It is a directory\n");
    else
        printf("It is another type of file\n");

    close(fd);
    return 0;
}
```

* ## fcntl
_shall perform the operations described below on open files._  
* F_DUPFD
* F_DUPFD_CLOEXEC
* F_GETFD
* F_SETFD
* F_SETFD
* F_GETFL
* F_SETFL
* F_GETOWN
* F_SETOWN
* F_GETLK
* F_SETLK
* F_SETLKW

```
#include <stdio.h>
#include <stdlib.h>
#include <fcntl.h>
#include <unistd.h>

int main(void)
{
    int fd = open("example.txt", O_RDONLY);
    if (fd == -1)
    {
        perror("open");
        return 1;
    }

    // Get current flags
    int flags = fcntl(fd, F_GETFL);
    if (flags == -1)
    {
        perror("fcntl F_GETFL");
        close(fd);
        return 1;
    }

    // Add O_NONBLOCK flag
    if (fcntl(fd, F_SETFL, flags | O_NONBLOCK) == -1)
    {
        perror("fcntl F_SETFL");
        close(fd);
        return 1;
    }

    printf("File descriptor is now non-blocking.\n");

    close(fd);
    return 0;
}
```


* ## poll
_provides applications with a mechanism for multiplexing input/output over a set of file descriptors. For each member of the array pointed to
by <u>fds</u>, it shall examine the given file descriptor for the event(s) specified in events. The number of pollfd structures in the fds array is specified by <u>nfds</u>. The poll() function shall identify those file descriptors on which an application can read or write data, or on which certain events have occurred._

```
#include <stdio.h>
#include <poll.h>
#include <unistd.h>

int main(void)
{
    struct pollfd pfd;

    pfd.fd = STDIN_FILENO;
    pfd.events = POLLIN;

    printf("Waiting for input (5 seconds)...\n");

    int ret = poll(&pfd, 1, 5000); // 5 seconds

    if (ret == -1)
    {
        perror("poll");
        return 1;
    }
    else if (ret == 0)
    {
        printf("Timeout!\n");
    }
    else
    {
        if (pfd.revents & POLLIN)
            printf("Data is available to read!\n");
    }

    return 0;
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