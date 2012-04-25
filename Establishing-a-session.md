
h1. 1. Introduction

When you have derived your session and router classes, you are ready to setup and create a session. There are two approaches you may use. The first uses session wrapper classes to simplify and expedite the task. This is the recommended method. The second is a more manual method and is available for applications that need finer grained control of the session setup.

You will need to read your xml configuration and create a number of objects that must be passed to the session constructor.

Once a session has been created, you will then need to create a connection object and either initiate a connection or wait for a client to connect.

See the client/server example @myfix.cpp@ for the full source.

h1. 2. Using the session wrappers

h2. a. Setting up a client session

The following code establishes a client session with a remote server.

<pre><code>01      ClientSession<myfix_session_client>::Client_ptr 
            mc(new ClientSession<myfix_session_client>(TEX::ctx, "myfix_client.xml", "DLD1"));
02      mc->start(true);
</code></pre>

h3. Line 01

The @ClientSession@ template takes your derived session class as a parameter. It defines a @scoped_ptr@ @typedef@ which you can use to instantiate a client session. The wrapper does all the heavy lifting - all you need to do is provide a reference to the generated metadata, the xml config file and the name of the session you wish to use. If the session cannot be created, an exception will be thrown. 

h3. Line 02

Once the session has been created, call @start@ to make the connection, login and start heartbeating.

h2. b. Setting up a reliable client session

The following code establishes a reliable client session with a remote server. A reliable session will always attempt to reconnect if a connection is dropped or retry if connection fails.

<pre><code>01      ReliableClientSession<myfix_session_client>::ReliableClient_ptr 
            mc(new ReliableClientSession<myfix_session_client>(TEX::ctx, "myfix_client.xml", "DLD1"));
02      mc->start(true);
</code></pre>

h3. Line 01

The @ReliableClientSession@ template takes your derived session class as a parameter. It defines a @scoped_ptr@ @typedef@ which you can use to instantiate a client session. The wrapper does all the heavy lifting - all you need to do is provide a reference to the generated metadata, the xml config file and the name of the session you wish to use. If the session cannot be created, an exception will be thrown. 

h3. Line 02

Once the session has been created, call @start@ to make the connection, login and start heartbeating.

h2. c. Setting up a listening server

The steps to setup a server are very similar to the client. The following code establishes a server:

<pre><code>01      ServerSession<myfix_session_server>::Server_ptr
02         ms(new ServerSession<myfix_session_server>(TEX::ctx, "myfix_server.xml", "TEX1"));
03
04      while (!term_received)
05      {
06         if (!ms->poll())
07            continue;
08         SessionInstance<myfix_session_server>::Instance_ptr
09            inst(new SessionInstance<myfix_session_server>(*ms));
10         inst->start(true);
11         inst->stop();
12      }
</code></pre>

h3. Line 01

The @ServerSession@ template takes your derived session class as a parameter. It defines a @scoped_ptr@ @typedef@ which you can use to instantiate a listening server session. The wrapper does all the heavy lifting - all you need to do is provide a reference to the generated metadata, the xml config file and the name of the session you wish to use. If the session cannot be created, an exception will be thrown. 

h3. Lines 04-07

Loop and call @poll@. When an inbound connection has been detected, you can proceed to establish the server instance.

h3. Line 08

The @ServerInstance@ template takes your derived session class as a parameter. It defines a @scoped_ptr@ @typedef@ which you can use to instantiate a server session instance. The connection will be accepted and a socket created. The instance class then creates an instance of your derived server session class.

h3. Lines 10-11

Once the session has been created, call @start@ to process the connection, and wait for a logon. When the session finishes 
the @stop()@ method should be called before exiting to ensure proper session shutdown.

h1. 3. Using the manual session method

h2. a. Setting up a client session

The following code establishes a client session with a remote server.

<pre><code>01    Logger::LogFlags logflags, plogflags;
02    logflags << Logger::timestamp << Logger::sequence << Logger::thread;
03    plogflags << Logger::append;
04    string logname, prot_logname;
05    Poco::Net::SocketAddress addr;
06    const string client_conf_file("myfix_client.xml");
07    Configuration conf(client_conf_file, true);
08    const XmlEntity *ses(conf.get_session(0));
09    if (conf.get_role(ses) != Connection::cn_initiator)
10       throw f8Exception("Invalid role");
11    GlobalLogger::instance()->send("test fix client starting up...");
12
13    sender_comp_id sci;
14    target_comp_id tci;
15    const SessionID id(TEX::ctx._beginStr, conf.get_sender_comp_id(ses, sci), conf.get_target_comp_id(ses, tci));
16    FileLogger log(conf.get_logname(ses, logname), logflags, 2);
17    FileLogger plog(conf.get_protocol_logname(ses, prot_logname), plogflags, 2);
18    scoped_ptr<Persister> bdp(conf.create_persister(ses));
19    myfix_session_client ms(TEX::ctx, id, bdp.get(), &log, &plog);
20    conf.get_address(ses, addr);
21    Poco::Net::StreamSocket sock;
22    GlobalLogger::instance()->send("established connection with server...");
23    ClientConnection cc(&sock, addr, ms);
24    ms.start(&cc, true);
25    ms.stop();
</code></pre>

h3. Lines 01-03

Create and setup @Logger::LogFlags@ objects. For our session log, we have specified that we want to log a timestamp, the sequence number and the thread id of the source message; for our FIX protocol log we have specified that we want to append the existing log if present. Since the protocol log is just a raw record of the FIX session. 

h3. Line 07

Create the configuration object and load config file. Instruct the object to process the file.

h3. Line 08

Find the first session XmlEntity. We'll assume this is the one we want.

h3. Lines 09-10

Verify that this is a client (initiator).

h3. Lines 13-15

Create quickfix style SessionID. Every session requires a valid SessionID.

h3. Lines 16-17

Create the session and protocol logger objects. Specify a maximum of 2 rotations to retain.

h3. Line 18

Create the persister object.

h3. Line 19

Create the session object. Note the reference to the metadata context passed as the first argument. This object has been generated by the compiler.

h3. Lines 20-23

Get the remote server address and initialise the connection object.

h3. Lines 24-25

Start the session. A connection attempt will made and if successful, a FIX session will be started (including logon, sequence number semantics and heartbeating). The @stop()@ method should be called before exiting to ensure proper session shutdown.

h2. b. Setting up a listening server

The steps to setup a server are very similar to the client. The following code establishes a server:

<pre><code>01    Logger::LogFlags logflags, plogflags;
02    logflags << Logger::timestamp << Logger::sequence << Logger::thread;
03    plogflags << Logger::append;
04    string logname, prot_logname;
05    Poco::Net::SocketAddress addr;
06    const string server_conf_file("myfix_server.xml");
07    Configuration conf(server_conf_file, true);
08    const XmlEntity *ses(conf.get_session(0));
09    if (conf.get_role(ses) != Connection::cn_acceptor)
10       throw f8Exception("Invalid role");
11    GlobalLogger::instance()->send("test fix server starting up...");
12
13    FileLogger log(conf.get_logname(ses, logname), logflags, 2);
14    FileLogger plog(conf.get_protocol_logname(ses, prot_logname), plogflags, 2);
15    scoped_ptr<Persister> bdp(conf.create_persister(ses));
16    myfix_session_server ms(TEX::ctx, bdp.get(), &log, &plog);
17    conf.get_address(ses, addr);
18    Poco::Net::ServerSocket ss(addr);
19    Poco::Net::SocketAddress claddr;
20    Poco::Net::StreamSocket sock(ss.acceptConnection(claddr));
21    GlobalLogger::instance()->send("client connection established...");
22    ServerConnection sc(&sock, ms, conf.get_heartbeat_interval(ses));
23    ms.start(&sc, true);
24    ms.stop();
</code></pre>

h3. Line 16

Create the session object. Note the reference to the metadata context passed as the first argument. This object has been generated by the compiler.

h3. Lines 17-21

Get the local listening server address, initialise the socket and wait for an incoming connection. 

h3. Line 22

When an inbound connection has been made, initialise the server connection object. Note this is where we specify the heartbeat interval.

h3. Lines 23-24

Start the session. A FIX session will be started (including logon, sequence number semantics and heartbeating). The @stop()@ method should be called before exiting to ensure proper session shutdown.