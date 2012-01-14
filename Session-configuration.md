h2. a. The xml configuration file

A simple xml configuration file is used to supply all the necessary settings for a FIX8 session.

<pre><code>&lt;?xml version=&#39;1.0&#39; encoding=&#39;ISO&#45;8859&#45;1&#39;?>
&lt;fix8>
&nbsp;&nbsp;&nbsp;&lt;session name=&quot;DLD1&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;role=&quot;initiator&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fix_version=&quot;4400&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;active=&quot;true&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ip=&quot;127.0.0.1&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;port=&quot;11001&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sender_comp_id=&quot;DLD_TEX&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;target_comp_id=&quot;TEX_DLD&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;logname=&quot;./run/myfix_client.log&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;protocol_logname=&quot;./run/myfix_client_protocol.log&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;persist=&quot;bdb0&quot; />

&nbsp;&nbsp;&nbsp;&lt;persist name=&quot;bdb0&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;type=&quot;bdb&quot; dir=&quot;./run&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;db=&quot;myfix_client.db&quot; />

&nbsp;&nbsp;&nbsp;&lt;persist name=&quot;mem0&quot;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;type=&quot;mem&quot; />
&lt;/fix8>
</code></pre>


"Thanks to Orbeon Forms Apps Markup to Basecamp":http://www.orbeon.com/orbeon/xforms-sandbox/run?url=http://wiki.orbeon.com/forms/community/contributions/escaping-markup-for-basecamp-textile/markup-to-basecamp.xml