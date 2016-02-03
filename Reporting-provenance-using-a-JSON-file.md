A user can deploy JSON reporter shipped along with **SPADE** to report already collected provenance information. In order to use JSON reporter, a user has to specify a valid JSON file whereas provenance information in a JSON file shall follow following format:

JSON content shall contain exactly one list of dictionaries. Each dictionary represents either a vertex or edge. Keys and expected values of these dictionaries are following.

| key        | for vertex  | for edge  | expecting value           |
| :------------- |:------------- | :----- | :----- |
| ```"element"```      | required | required | ```"vertex"``` or ```"edge"``` representing a vertex and edge respectively. Dictionary ignored if key is missing or value is neither ```"vertex"``` and ```"edge"``` |
| ```"type"```      | required | required | Value must be defined as a type in [_W3C PROV-N_](http://www.w3.org/TR/prov-n) or [_W3C PROV-O_](http://www.w3.org/TR/prov-o). Dictionary is ignored otherwise |
| ```"annotations"``` | not required | not required | dictionary of annotations to put on vertex or edge. Repeated keys in dictionary are ignored. Each value must be either string or numeric - otherwise that annotation is ignored |
| ```"reference_id"``` | required | ignored | unique id that is later used to identify the vertex when reporting an edge. A vertex with repeated ```"reference_id"``` is ignored |
| ```"from_vertex_reference_id"``` | ignored | required | ```"reference_id"``` of vertex from where edge is originating |
| ```"to_vertex_reference_id"``` | ignored | required | ```"reference_id"``` of vertex from where edge is terminating |

All other keys will be ignored.

Following is an example of valid JSON file for JSON reporter:

```
[
    {
        "annotations": {
            "day": 21, 
            "month": 1, 
            "site": "another annotation", 
            "title": "My Title", 
            "year": 2015
        }, 
        "element": "vertex", 
        "reference_id": 1, 
        "type": "Agent"
    }, 
    {
        "annotations": {
            "email": "wow@email.com"
        }, 
        "element": "vertex", 
        "reference_id": 2, 
        "type": "Agent"
    }, 
    {
        "annotations": {}, 
        "element": "edge", 
        "from_vertex_reference_id": 1, 
        "to_vertex_reference_id": 2, 
        "type": "ActedOnBehalfOf"
    }
]
```

---

The JSON reporter is compiled along with **SPADE**. This reporter takes a single argument, which is the location in the filesystem where the JSON file is to be saved. Note that this must be done in the SPADE controller (after the **SPADE** server has been started):

```
-> add reporter JSON /tmp/provenance.json
Adding reporter JSON... done
```
 


---

Similarly, after JSON data has been processed, a user can remove JSON reporter:

```
-> remove reporter JSON
Shutting down reporter JSON... done
```