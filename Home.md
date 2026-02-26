* # socket
## opens a network socket and returns a channel identifier that may be used in future invocations of commands.
_domain → Address family (AF_INET for IPv4)_
_type → Communication type (SOCK_STREAM for TCP)_
_protocol → Usually 0 (let system choose)_

_It returns:_
_>= 0 → file descriptor (success)_
_-1 → error_

`int sockfd = socket(AF_INET, SOCK_STREAM, 0);`
`if (sockfd < 0)`
`{`
	`std::cerr << "Error creating socket\n";`
	`return 1;`
`}`


