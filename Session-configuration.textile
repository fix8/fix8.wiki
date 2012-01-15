h2. a. The xml configuration file

A simple xml configuration file is used to supply the necessary settings for one or more FIX8 sessions.

<pre><code><?xml version='1.0' encoding='ISO-8859-1'?>
<fix8>
   <session name="DLD1"
            role="initiator"
            fix_version="4400"
            active="true"
            ip="127.0.0.1"
            port="11001"
            sender_comp_id="DLD_TEX"
            target_comp_id="TEX_DLD"
            logname="./run/myfix_client.log"
            protocol_logname="./run/myfix_client_protocol.log"
            persist="bdb0" />

   <persist name="bdb0"
            type="bdb" dir="./run"
            db="myfix_client.db" />

   <persist name="mem0"
            type="mem" />
</fix8>
</code></pre>

h3. The fix8 element

The entire configuration is enclosed within a single @fix8@ element. You cannot have more than one of these elements. 

h3. The session element

Within a @fix8@ element you can define a number of sessions. This element has the following attributes

h6. 1. name

The @name@ is used to uniquely identify this session.

h6. 2. role

The @role@ can be either @acceptor@ for a FIX server or @initiator@ for a FIX client.

h6. 3. fix_version

The @fix_version@ should be set to the FIX version specified in the compiled xml schema. This value is not validated but is there should an application wish to perform this validation itself.

h6. 4. active

The @active@ can be either @true@ or @false@. Only active sessions will be loaded. Use this attribute to temporarily disable a session in a set of sessions.

h6. 5. ip

For a client, the @ip@ of the remote server to connect to. For a server, the @ip@ of the listening interface.

h6. 6. port

For a client, the @port@ of the remote server to connect to. For a server, the @port@ on the listening interface.

h6. 7. sender_comp_id

The @sender_comp_id@ is required to identify firm sending a message.

h6. 8. target_comp_id

The @terget_comp_id@ is required to identify a receiving firm.

h6. 9. logname

The @logname@ is used to provide the full path of the client logfile.

h6. 10. protocol_logname

The @protocol_logname@ is used to provide the full path of the client protocol logfile (a log record of the raw inbound/outbound FIX messages.

h6. 11. persist

The @persist@ attribute is used to select the a pre-configured persist strategy for this session (see below).

h3. The persist element

You can specify one or more @persist@ elements. Sessions then make a reference to a @persist@ element. 

h6. 1. name

The @name@ is used to uniquely identify a persist instance. You can have multiple persist instances of the same or different types. The @persist@ attribute in a session refers to this @name@.

h6. 2. type

The @type@ attribute is used to define the persistence type. Currently supported types are @bdb@ and @mem@.

h6. 3. dir

The @dir@ attribute is used for @dbd@ type persistence and indicates the target directory to locate the database.

h6. 4. db

The @db@ attribute is used for @dbd@ type persistence and indicates the target filename for the database.
