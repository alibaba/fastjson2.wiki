<h3>Test Platform</h3>
OS:Linux
JVM:Oracle Corporation 1.8.0_333
CPU:null os-arch:null
Cores (incl HT):4

<h3>Disclaimer</h3>

This test focusses on en/decoding of a cyclefree data structure, but the featureset of the libraries compared differs a lot:
<ul><li>some serializers support cycle detection/object sharing others just write non-cyclic tree structures</li>
<li>some include full metadata in serialized output, some don't</li>
<li>some are cross platform, some are language specific</li>
<li>some are text based, some are binary,</li>
<li>some support versioning forward/backward, both, some don't</li></ul>

(See "ToolBehavior":wiki/ToolBehavior)
Other test data will yield different results (e.g. adding a non ascii char to every string :-) ). However the results give a raw estimation of library performance.


<h3>Serializers (no shared refs)</h3>
Benchmarks serializers
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>no manual optimizations.</li>
<li>schema is known in advance (pre registration or even class generation). (Not all might make use of that)</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:364,495,603,821,613,732,603,708,822,1279,1403,1150,1173,1296,1806,3744,4985,23863|421,730,637,443,731,785,973,987,1128,701,691,1432,1728,1919,2013,2909,20010,70802&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,94665&chxr=1,0,94665&chxt=y,x&chxl=0:|json%2Fjson-lib%2Fdatabind|java-built-in|json%2Fgson%2Fdatabind|json%2Ffastjson%2Fdatabind|json-array%2Ffastjson%2Fdatabind|json%2Fjackson%2Fdatabind|json%2Fjackson%2Bafterburner%2Fdatabind|thrift|thrift-compact|msgpack%2Fdatabind|json%2Ffastjson2%2Fdatabind|json%2Fdsl-json%2Fdatabind|kryo-auto-flat|json-array%2Ffastjson2%2Fdatabind|protobuf|jsonb%2Ffastjson2%2Fdatabind|protostuff|jsonb-array%2Ffastjson2%2Fdatabind'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x374&chd=t:145,150,153,152,152,184,168,171,201,235,247,271,271,271,273,271,268,520|82,86,89,90,91,89,111,113,151,131,207,217,217,217,215,218,221,372&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,892&chxr=1,0,892&chxt=y,x&chxl=0:|java-built-in|json%2Fgson%2Fdatabind|json%2Ffastjson%2Fdatabind|json%2Fjson-lib%2Fdatabind|json%2Fjackson%2Fdatabind|json%2Fjackson%2Bafterburner%2Fdatabind|json%2Fdsl-json%2Fdatabind|json%2Ffastjson2%2Fdatabind|jsonb%2Ffastjson2%2Fdatabind|thrift|json-array%2Ffastjson%2Fdatabind|json-array%2Ffastjson2%2Fdatabind|kryo-auto-flat|thrift-compact|protobuf|protostuff|msgpack%2Fdatabind|jsonb-array%2Ffastjson2%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
jsonb-array/fastjson2/databind         58     364     421     785    227   145
protostuff                             73     495     730    1225    242   153
jsonb/fastjson2/databind               57     603     636    1240    366   235
protobuf                              265     821     443    1264    242   152
json-array/fastjson2/databind          57     613     731    1344    279   168
kryo-auto-flat                         56     732     785    1517    273   184
json/dsl-json/databind                 57     603     973    1576    488   271
json/fastjson2/databind                57     708     986    1695    454   247
msgpack/databind                       54     822    1128    1950    236   150
thrift-compact                         78    1279     701    1980    243   152
thrift                                 78    1403     691    2094    352   201
json/jackson+afterburner/databind      57    1150    1432    2582    488   271
json/jackson/databind                  57    1173    1728    2901    488   271
json-array/fastjson/databind           59    1296    1920    3215    284   171
json/fastjson/databind                 59    1806    2014    3819    489   271
json/gson/databind                     58    3744    2909    6653    489   268
java-built-in                          58    4985   20011   24995    892   520
json/json-lib/databind                 58   23863   70802   94665    488   273
</pre>



<h3>Full Object Graph Serializers</h3>
Contains serializer(-configurations)
<ul><li>supporting full object graph write/read. Object graph may contain cycles. If an Object is referenced twice, it will be so after deserialization.</li>
<li>nothing is known in advance, no class generation, no preregistering of classes. Everything is captured at runtime using e.g. reflection.</li>
<li>note this usually cannot be used cross language, however JSON/XML formats may enable cross language deserialization.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x34&chd=t:1208|1165&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,2373&chxr=1,0,2373&chxt=y,x&chxl=0:|kryo-auto'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x34&chd=t:198|93&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,291&chxr=1,0,291&chxt=y,x&chxl=0:|kryo-auto'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
kryo-auto                              58    1208    1165    2373    291   198
</pre>



<h3>Cross Lang Binary Serializers</h3>
Contains serializer(-configurations)
<ul><li>Only cycle free tree structures. An object referenced twice will be serialized twice.</li>
<li>schema is known in advance (pre registration, intermediate message description languages, class generation).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x134&chd=t:364,603,821,822,1279,1403|421,637,443,1128,701,691&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,2094&chxr=1,0,2094&chxt=y,x&chxl=0:|thrift|thrift-compact|msgpack%2Fdatabind|protobuf|jsonb%2Ffastjson2%2Fdatabind|jsonb-array%2Ffastjson2%2Fdatabind'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x134&chd=t:145,150,152,152,201,235|82,86,90,91,151,131&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,366&chxr=1,0,366&chxt=y,x&chxl=0:|jsonb%2Ffastjson2%2Fdatabind|thrift|thrift-compact|protobuf|msgpack%2Fdatabind|jsonb-array%2Ffastjson2%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
jsonb-array/fastjson2/databind         58     364     421     785    227   145
jsonb/fastjson2/databind               57     603     636    1240    366   235
protobuf                              265     821     443    1264    242   152
msgpack/databind                       54     822    1128    1950    236   150
thrift-compact                         78    1279     701    1980    243   152
thrift                                 78    1403     691    2094    352   201
</pre>



<h3>XML/JSon Serializers</h3>
<ul><li>text format based. Usually can be read by anybody. Frequently inline schema inside data.</li>
<li>Mixed regarding required preparation, object graph awareness (references).</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x174&chd=t:613,603,708,1173,1296,1806,3744,23863|731,973,987,1728,1919,2013,2909,70802&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,94665&chxr=1,0,94665&chxt=y,x&chxl=0:|json%2Fjson-lib%2Fdatabind|json%2Fgson%2Fdatabind|json%2Ffastjson%2Fdatabind|json-array%2Ffastjson%2Fdatabind|json%2Fjackson%2Fdatabind|json%2Ffastjson2%2Fdatabind|json%2Fdsl-json%2Fdatabind|json-array%2Ffastjson2%2Fdatabind'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x174&chd=t:168,171,247,271,271,273,271,268|111,113,207,217,217,215,218,221&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,489&chxr=1,0,489&chxt=y,x&chxl=0:|json%2Fgson%2Fdatabind|json%2Ffastjson%2Fdatabind|json%2Fjson-lib%2Fdatabind|json%2Fjackson%2Fdatabind|json%2Fdsl-json%2Fdatabind|json%2Ffastjson2%2Fdatabind|json-array%2Ffastjson%2Fdatabind|json-array%2Ffastjson2%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
json-array/fastjson2/databind          57     613     731    1344    279   168
json/dsl-json/databind                 57     603     973    1576    488   271
json/fastjson2/databind                57     708     986    1695    454   247
json/jackson/databind                  57    1173    1728    2901    488   271
json-array/fastjson/databind           59    1296    1920    3215    284   171
json/fastjson/databind                 59    1806    2014    3819    489   271
json/gson/databind                     58    3744    2909    6653    489   268
json/json-lib/databind                 58   23863   70802   94665    488   273
</pre>



<h3>Manually optimized Serializers</h3>
all flavours of manually optimized serializers. Handcoded and hardwired to exactly the benchmark's message structures.
<ul><li>illustrates what's possible, at what level generic approaches can be optimized in case
</li></ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x14&chd=t:&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,-2147483648&chxr=1,0,-2147483648&chxt=y,x&chxl=0:|'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x14&chd=t:&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,-2147483648&chxr=1,0,-2147483648&chxt=y,x&chxl=0:|'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
</pre>



<h3>Cost of features</h3>
shows performance vs convenience of manually-selected libs.
<ul><li>cycle free, schema known at compile time, manual optimization: kryo-manual, msgpack/manual</li>
<li>cycle free, schema known at compile time: protostuff, fst-flat-pre, kryo-flat-pre. (note: protostuff uses class generation while the other two just require a list of classes to be written)</li>
<li>cycle free, schema UNKNOWN at compile time: fst-flat, kryo-flat, protostuff-runtime, msgpack/databind</li>
<li>full object graph awareness, schema UNKNOWN at compile time: fst, kryo.</li>
</ul>
<b>Ser Time+Deser Time (ns)</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x54&chd=t:495,822|730,1128&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,1950&chxr=1,0,1950&chxt=y,x&chxl=0:|msgpack%2Fdatabind|protostuff'/>
<br clear='all' /><b>Size, Compressed size [light] in bytes</b><br><img src='https://chart.googleapis.com/chart?cht=bhs&chs=600x54&chd=t:150,153|86,89&chco=5d99f9,4d89f9&chdlp=t&chbh=15&chds=0,242&chxr=1,0,242&chxt=y,x&chxl=0:|protostuff|msgpack%2Fdatabind'/>
<br clear='all' />
<pre>                                   create     ser   deser   total   size  +dfl
protostuff                             73     495     730    1225    242   153
msgpack/databind                       54     822    1128    1950    236   150
</pre>

<h3>Full data</h3>


<pre>                                   create     ser   deser   total   size  +dfl
jsonb-array/fastjson2/databind         58     364     421     785    227   145
protostuff                             73     495     730    1225    242   153
jsonb/fastjson2/databind               57     603     636    1240    366   235
protobuf                              265     821     443    1264    242   152
json-array/fastjson2/databind          57     613     731    1344    279   168
kryo-auto-flat                         56     732     785    1517    273   184
json/dsl-json/databind                 57     603     973    1576    488   271
json/fastjson2/databind                57     708     986    1695    454   247
msgpack/databind                       54     822    1128    1950    236   150
thrift-compact                         78    1279     701    1980    243   152
thrift                                 78    1403     691    2094    352   201
kryo-auto                              58    1208    1165    2373    291   198
json/jackson+afterburner/databind      57    1150    1432    2582    488   271
json/jackson/databind                  57    1173    1728    2901    488   271
json-array/fastjson/databind           59    1296    1920    3215    284   171
json/fastjson/databind                 59    1806    2014    3819    489   271
json/gson/databind                     58    3744    2909    6653    489   268
java-built-in                          58    4985   20011   24995    892   520
json/json-lib/databind                 58   23863   70802   94665    488   273
</pre>



<pre>                                   Effort          Format         Structure  Misc
jsonb-array/fastjson2/databind     ZERO_KNOWLEDGE  BIN_CROSSLANG  FLAT_TREE  []                                                          
protostuff                         CLASSES_KNOWN   BINARY         FLAT_TREE  [] generated code                                           
jsonb/fastjson2/databind           ZERO_KNOWLEDGE  BIN_CROSSLANG  FLAT_TREE  []                                                          
protobuf                           CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
json-array/fastjson2/databind      ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
kryo-auto-flat                     ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] no class registration, no references                     
json/dsl-json/databind             CLASSES_KNOWN   JSON           FLAT_TREE  [] Serializes all properties with exact names.              
json/fastjson2/databind            ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
msgpack/databind                   CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  [] uses positional (column) layout (instead of Maps std impl uses) to eliminate use of names
thrift-compact                     CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
thrift                             CLASSES_KNOWN   BIN_CROSSLANG  FLAT_TREE  []                                                          
kryo-auto                          ZERO_KNOWLEDGE  BINARY         FULL_GRAPH [] no class registration, references                        
json/jackson+afterburner/databind  ZERO_KNOWLEDGE  BINARY         FLAT_TREE  [] uses bytecode generation to reduce overhead              
json/jackson/databind              ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json-array/fastjson/databind       ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json/fastjson/databind             ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
json/gson/databind                 ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
java-built-in                      ZERO_KNOWLEDGE  BINARY         FLAT_TREE  []                                                          
json/json-lib/databind             ZERO_KNOWLEDGE  JSON           FLAT_TREE  []                                                          
</pre>