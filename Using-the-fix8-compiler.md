The fix8 compiler (f8c) takes a [quickfix](http://www.quickfixengine.org) xml schema and generates a number of c++ header and source files. You include these files in your FIX application to build your FIX interface.
### a. Usage
    ./f8c -h
    f8c -- compile FIX xml schema

    Usage: f8c [-Vdhiknopv] <input xml schema>
       -V,--verbose            be more verbose when processing
       -d,--dump               dump parsed source xml file, exit
       -h,--help               help, this screen
       -i,--ignore             ignore errors, attempt to generate code anyhow
       -k,--keep               retain generated temporaries even if there are errors (.*.tmp)
       -n,--namespace <ns>     namespace to place generated code in (default FIXMmvv e.g. FIX4400)
       -o,--odir <file>        output target directory
       -p,--prefix <prefix>    output filename prefix (default Myfix)
       -v,--version            print version, exit
    e.g.
       f8c -p Texfix -n TEX myfix.xml

### b. Choose your namespace
You should choose a namespace into which f8c will place all the generated types. This namespace will itself be within the @FIX8@ namespace. If you do not provide a namespace, f8c will generate a namespace based on the FIX version taken from the xml schema.

The following command compiles the supplied schema under the namespace TEX:

    f8c -n TEX FIX44.xml

### c. Choose your file prefix
Generated files will by default have the prefix Myfix_. You should choose a prefix that reflects the project name. The following command compiles the supplied schema under the namespace TEX with the prefix texgw:

    f8c -p texgw -n TEX FIX44.xml

### d. The generated code
The follow code is an example of some of the generated code. Notice the namespaces and the use of the prefix. 
<pre>
<code>
//-------------------------------------------------------------------------------------------------
\#ifndef \_texgw\_classes\_
\#define \_texgw\_classes\_
namespace FIX8 {
namespace TEX {
//-------------------------------------------------------------------------------------------------
typedef GeneratedTable<const f8String, BaseMsgEntry> texgw_BaseMsgEntry;
extern F8MetaCntx ctx;
class texgw\_Router;
//-------------------------------------------------------------------------------------------------
class Heartbeat : public Message
{
   static const FieldTrait::TraitBase \_traits[];
   static const MsgType \_msgtype;
public:
   static const unsigned short \_fcnt = 1;
   Heartbeat() : Message(ctx, \_msgtype(), \_traits, \_traits + \_fcnt) {}
   virtual ~Heartbeat() {}
   virtual bool process(Router& rt) const { return (static_cast\<texgw\_Router&\>(rt))(this); }
   virtual bool is\_admin() const { return true; }
   static const MsgType& get\_msgtype() { return \_msgtype; }
};
</code>
<pre>

### e. Automating the build
In a typical project you'll probably want to put the build commands into a makefile. That way, any time you make changes to the schema the code will be regenerated and built. If you are using automake, you can use something like the following:

<pre>
<code>
</code>
<pre>