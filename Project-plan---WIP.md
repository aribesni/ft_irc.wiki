# Project goal

Create a IRC (Internet Relay Chat) server, to which several clients can connect.
We will use **[irssi](https://irssi.org/)** as our client reference.

# Project structure
## 1. Create and configure the server socket
### Definition
_A socket can be thought of as an endpoint in a two-way communication channel. Socket routines create the communication channel, and the channel is used to send data between application programs either locally or over networks. Each socket within the network has a unique name associated with it called a socket descriptor—a fullword integer that designates a socket and allows application programs to refer to it when needed._
[Source and more details](https://www.ibm.com/docs/en/zos/2.1.0?topic=services-what-is-socket)

### Code (without error management)
    // Define max number of clients
    int     max_clients = 5;

    // Create a server object with an array of pollfd (fd watchers) for each possible client connection ;
    Server  server(argv[0], max_clients);

    // Create server socket
    server.createSocket();

    // Specify server socket address characteristics
    sockaddr_in hint;
    hint.sin_family = AF_INET;
    hint.sin_port = htons(port);
    hint.sin_addr.s_addr = INADDR_ANY; /* listens to all the local interfaces (all local IP addresses)*/

    // Bind server socket to an address specified by hint
    server._bind(hint);

    // Make the server socket listen
    server._listen();

    // Fill server pollfd (_pollfds[0]) with server socket infos
    server._pollfds[0].fd = this->_socket;
    server._pollfds[0].events = POLLIN;

    // Start infinite loop
    ft_loop(server);

## 2. Create infinite loop to accept a new client or handle client requests
### 2.1 Accept a new client
When an IRC client tries to connect to our server with host and port info, it will perform the **user registration** process:
1. Send a PASS command (optional)
2. Send a NICK command
3. Send a USER command
to the server socket.
Hence, we need to watch for the event POLLIN (new data-to-read is available in a socket) on the server socket to see if a client wants to connect.
Then, to respect the IRC protocole, the server needs to reply with a very specific answer 
![image](https://user-images.githubusercontent.com/80273242/224383254-e254c4d6-6930-44f3-b176-d1f8db155c91.png)

* :bar.example.com: The prefix. Used to indicate the origin of a message (hostname)
* 001: The numeric code for RPL_WELCOME.
* amy: The first parameter which, in reply messages, must always be the nick of the user this reply is intended for.
* :Welcome to the Internet Relay Network borja!borja@polaris.cs.uchicago.edu: The second parameter. The content of this parameter is specified in [[RFC2812 §5]](https://datatracker.ietf.org/doc/html/rfc2812#section-5):
[Source and more infos]( http://chi.cs.uchicago.edu/chirc/irc_examples.html#:~:text=When%20an%20IRC%20client%20connects,additional%20information%20about%20the%20user.)

### 2.2 Handle client requests