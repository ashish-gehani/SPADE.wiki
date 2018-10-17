The Graphviz project at AT&T Research created the DOT language for graph visualization. **SPADE**'s _Graphviz_ reporter ingests provenance that is emitted by **SPADE**'s _Graphviz_ storage, and is described by the fragment of DOT below.

---

### Supported fragment of DOT

| | |
|---|---|
| _graph_ | **digraph** [ _ID_ ] '**{**' _statement_list_ '**}**' |
| _statement_list_ | [ _statement_ [ '**;**' ] [ _statement_list_ ] ] |
| _statement_ | _node_statement_ \| _edge_statement_ \| _attribute_statement_ |
| _attribute_statement_ | ( **graph** \| **node** \| **edge** ) _attribute_list_ |
| _attribute_list_ | '**[**' [ _a_list_ ] '**]**' [ _attribute_list_ ] |
| _a_list_ | _ID_ '**=**' _ID_ [ ( '**;**' \| '**,**' ) ] [ _a_list_ ] |
| _edge_statement_ | _node_id_ '**->**' _node_id_ [ _attribute_list_ ] |
| _node_statement_ | _node_id_ [ _attribute_list_ ] |
| _node_id_ | _ID_ |

[["Terminals are shown in bold font and nonterminals in italics. Literal characters are given in single quotes. Parentheses ( and ) indicate grouping. Square brackets [ and ] enclose optional items. Vertical bars separate alternatives."|http://www.graphviz.org/content/dot-language]] An _ID_ can be an alphanumeric string or a numeral.

---

### Configuring Graphviz reporting

The _Graphviz_ reporter takes a single argument, which is the location in the filesystem where the Graphviz file is located. Note that this must be done in the **SPADE** controller (after the **SPADE** server has been started):

```
-> add reporter Graphviz outputFilePath=/tmp/provenance.dot
Adding reporter Graphviz... done
```

---

The reporter can be deactivated using the following command in the **SPADE** controller:

```
-> remove reporter Graphviz
Shutting down reporter Graphviz... done
```