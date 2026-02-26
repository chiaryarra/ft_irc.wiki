* ## socket  
_opens a network socket and returns a channel identifier that may be used in future invocations of commands._  

**It returns:**  
_>= 0 → file descriptor (success)_  
_-1 → error_

```
int sockfd = socket(AF_INET, SOCK_STREAM, 0);
if (sockfd < 0)
{
	std::cerr << "Error creating socket\n";
	return 1;
}
```
* ## gethostbyname
_returns a structure of type hostent for the given host name or null point on error._  
```
struct hostent* server = gethostbyname("example.com");
if (server == NULL)
{
	std::cerr << "No such host\n";
	close(sockfd);
	return 1;
}
