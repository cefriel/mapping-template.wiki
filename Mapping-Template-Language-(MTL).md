This page provides a description of how the Mapping Template Language (MTL) extends the [Velocity Template Language](https://velocity.apache.org/engine/1.7/vtl-reference.html) (VTL) to support mappings between different data representations.

## Data Frame Extraction
The initial step for defining a mapping from a file *A* in a specific
format to a file *B* in a different format involves reading the
contents of *A*.

In the Mapping Template Language (MTL), reading data from a file is
done via a
*Reader*. [Readers](https://github.com/cefriel/mapping-template#reader)
are available for the *rdf*, *csv*, *xml* and *json* formats. Using a
*query language* that is specific for each format, Readers produce
*DataFrames*.

*DataFrames* are a flat, non-hierarchical data structures that store
data extracted from queries as *key-value* associations.

For example, let *A* be the following xml file:
```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <transport>
      <bus id="25">
        <route>
          <stop id="645">International Airport</stop>
          <stop id="651">Conference center</stop>
        </route>
      </bus>
    </transport>
```
Then reading data from *A* to a DataFrame would be written as:
```xquery
    #set( $query = '
        for $stop in /transport/bus/route//stop
        return map {
            "stopId": $stop/@id,
            "stopName": $stop/text(),
            "busId": $stop/ancestor::bus/@id
        }')
    
    #set( $data = $reader.getDataframe($query))
```
Where `#set` is an Apache VTL directive to store a value in a
variable. Variables are denoted with the prefix `$`.  In this case a
XQuery query is stored in the `$query` variable.

This query is then used to obtain a DataFrame. The content of the
DataFrame stored in `$data` will be:

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="org-left" />
<col  class="org-left" />
<col  class="org-left" />
</colgroup>
<thead>
<tr>
<th scope="col" class="org-left">stopId</th>
<th scope="col" class="org-left">stopName</th>
<th scope="col" class="org-left">busId</th>
</tr>
</thead>

<tbody>
<tr>
<td class="org-left">"645"</td>
<td class="org-left">"International Airport"</td>
<td class="org-left">"25"</td>
</tr>


<tr>
<td class="org-left">"651"</td>
<td class="org-left">"Conference center"</td>
<td class="org-left">"25"</td>
</tr>
</tbody>
</table>

The data extracted from file *A* via an XQuery is represented by
multiple key-value maps. The keys and values are those specified in
the multiple maps returned by the XQuery.

Now to represent this data in rdf. The mapping specify the rdf URIs
that will be used. Then, it must specify how to relate the DataFrame
to the desired rdf representation.

So the previously shown snippet of a mapping is expanded to:

    @prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>.
    @prefix transit: <http://vocab.org/transit/terms/>.
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#>.
    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.
    @prefix ex: <http://trans.example.com/>.
    
    #set( $query = '
        for $stop in /transport/bus/route//stop
        return map {
            "stopId": $stop/@id,
            "stopName": $stop/text(),
            "busId": $stop/ancestor::bus/@id
        }')
    #set( $data = $reader.getDataframe($query))
    
    #foreach($stop in $data)
    ex:$stop.busId rdf:type transit:stop ;
      transit:stop "$stop.stopId"^^xsd:int ;
      rdfs:label "$stop.stopName" .
    #end

At the beginning of the mapping, the rdf prefixes and corresponding
URIs are declared. When this mapping will be executed everything that
is not a VTL directive will be printed/represented/mantained (???) as
is.

At the end of the mapping, each map, meaning each row in the DataFrame
is used to populate the structure of the desired rdf representation.
The VTL '#foreach' construct is used to loop over all the rows in the
DataFrame. Values are retrieved using the 'map.key' property acess
syntax.

The specified mapping results to the following turtle.

    @prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>.
    @prefix transit: <http://vocab.org/transit/terms/>.
    @prefix xsd: <http://www.w3.org/2001/XMLSchema#>.
    @prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.
    @prefix ex: <http://trans.example.com/>.
    
    
    ex:25 rdf:type transit:stop ;
      transit:stop "645"^^xsd:int ;
      rdfs:label "International Airport" .
    ex:25 rdf:type transit:stop ;
      transit:stop "651"^^xsd:int ;
      rdfs:label "Conference center" .
