A user can deploy JSON reporter shipped along with **SPADE** to report already collected provenance information. In order to use JSON reporter, a user has to format provenance information in a JSON file with following format:

JSON content shall contains exactly one list of dictionaries. Each dictionary represents either a node or edge. Keys and expected values of these dictionaries shall be following.

| key        | for node  | for edge  | expecting value           |
| :------------- |:------------- | :----- | :----- |
| element      | required | required | "node" or "edge" representing a node and edge respectively. Dictionary ignored if key is missing or value is neither "node" and "edge" |
| type      | required | required | Dictionary is ignored if key is missing or value is not defined in PROV or OPM |
| annotations | not required | not required | dictionary of annotations to put on node or edge. Repeated keys are ignored. Each value must be either string or numeric - otherwise that annotation is ignored. |
| reference_id | required | ignored | unique id (integer or string) that is later used to identify the node when reporting an edge. Nodes with repeated reference_id are ignored |
| from_node_reference_id | ignored | required | reference_id of node from where edge is originating |
| to_node_reference_id | ignored | required | reference_id of node from where edge is terminating |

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
 


---

Similarly, after JSON data has been processed, a user can remove JSON reporter:

```
-> remove reporter JSON
Shutting down reporter JSON... done
```