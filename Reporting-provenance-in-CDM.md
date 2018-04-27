This reporter allows provenance to be read described as CDM. The information must be stored in a file that contains valid JSON format or binary AVRO format and conforms to the data model described below.

---

### Data model

The model is defined in the file `cfg/spade.storage.CDM.avsc`.

---

### Configuring CDM reporting

The _CDM_ reporter reads data which conforms to Common Data Model (CDM) from a file. The data file can be either `json` extension (JSON format) or `bin` extension (AVRO binary format) ONLY. 

The _CDM_ reporter takes the following arguments:
1) `inputFile`. Must always be specified with a valid path to a `json` file or a `bin` file.
2) `waitForLog`. Optional. Default value is `true`. If `true` then the reporter ignores the command to remove the reporter and exits once all the data has been processed. If 'false' then the reporter stops reading the input file as soon as the remove command is executed.
3) `rotate`. Optional. Default value is `false`. If `true` then all files in the same directory as input file matching the pattern `<inputFile argument value>.<Number>` are also read in ascending order (sorted on <Number>). The specified input file is always read first.

---

The reporter can be activated using the following command in the **SPADE** controller:
```
-> add reporter CDM inputFile=/tmp/cdm.bin rotate=true waitForLog=false
Adding reporter CDM... done
```
The command above, reads all the files in `/tmp` directory whose prefix is `cdm.bin` and suffix is a number. For eg. `/tmp/cdm.bin.1`, `/tmp/cdm.bin.5`, and etc.

---

The reporter can be deactivated using the following command in the **SPADE** controller:

```
-> remove reporter CDM
Shutting down reporter CDM... done
```