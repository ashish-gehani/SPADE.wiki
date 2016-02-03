A user can deploy JSON reporter shipped along with **SPADE** to report already collected provenance information. In order to use JSON reporter, a user has to format provenance information in a JSON file with following format:

JSON content shall contains exactly one list of dictionaries. Each dictionary represents either a node or edge. Each dictionary must have a key "element" and "type". For node, value for "element" is "node" whereas, for edge value of "element" must be "edge". A dictionary representing node must also contain key "reference_id" whose value is a unique id (integer or string) that is later used to identify this node when reporting an edge.

| key        | for node  | for edge  | expecting value           |
| :------------- |:------------- | :----- | :----- |
| element      | required | required | For node: "node". For edge: "edge". Dictionary is ignored if key is missing or value is neither "node" and "edge" |
| type      | required | required | Dictionary is ignored if key is missing or value is not defined in PROV or OPM |
| annotations | not required | not required | dictionary of annotations to put on node or edge. Repeated keys are ignored. |
| reference_id | required | ignored | unique id (integer or string) that is later used to identify the node when reporting an edge. Nodes with repeated reference_id are ignored |
| from_node_reference_id | ignored | required | reference_id of node from where edge is originating |
| to_node_reference_id | ignored | required | reference_id of node from where edge is terminating |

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
        "element": "node", 
        "reference_id": 1, 
        "type": "Agent"
    }, 
    {
        "annotations": {
            "email": "wow@email.com"
        }, 
        "element": "node", 
        "reference_id": 2, 
        "type": "Agent"
    }, 
    {
        "annotations": {}, 
        "element": "edge", 
        "from_node_reference_id": 1, 
        "to_node_reference_id": 2, 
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
 
JSON reporter is a best effort reporter. If it fails to parse, it will log 

---

Reporters can be added and removed while the **SPADE** server is running. For example, the provenance metadata being written to the named pipe created by the DSL reporter will no longer be sent to the **SPADE** kernel after this:

```
-> remove reporter DSL
Shutting down reporter DSL... done
```