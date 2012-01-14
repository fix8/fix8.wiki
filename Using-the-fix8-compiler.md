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


### e. Automating the build
In a typical project you'll probably want to put the build commands into a makefile. That way, any time you make changes to the schema the code will be regenerated and built. If you are using automake, you can use something like the following:

<pre>
<code>
bin_PROGRAMS = texgw
INCLUDES = -I$(top_srcdir)/include
BUILT_SOURCES = texgw_types.hpp texgw_types.cpp texgw_traits.cpp \
                texgw_router.hpp texgw_classes.hpp texgw_classes.cpp
texgw_SOURCES = texgw.cpp $(BUILT_SOURCES)
XML_SCHEMA = $(top_srcdir)/schema/FIX44.xml
CLEANFILES = $(BUILT_SOURCES)

$(BUILT_SOURCES): $(XML_SCHEMA)
   $(top_srcdir)/compiler/f8c -n TEX -n texgw $(XML_SCHEMA)

.NOTPARALLEL: $(XML_SCHEMA)
POCO_LIBS = -lPocoFoundation -lPocoNet -lPocoUtil
GEN_LIBS = -ldl -lrt -lfix8
TBB_LIBS = -ltbb
BDB_LIBS = -ldb_cxx
ALL_LIBS = $(GEN_LIBS) $(POCO_LIBS) $(TBB_LIBS) -L$(top_srcdir)/runtime $(BDB_LIBS)

texgw_LDFLAGS = -rdynamic $(ALL_LIBS)

if USECOMPRESSION
texgw_LDFLAGS += -lz
endif

</code>
</pre>