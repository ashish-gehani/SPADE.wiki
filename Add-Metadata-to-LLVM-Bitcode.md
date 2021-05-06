The steps below describe how to use an LLVM optimizer pass, named **AddMetadata**, to add metadata at function call-sites to specified parameters of the called function.

---

### Requirements

* [LLVM](https://releases.llvm.org/) - Recommended release `11.0.0`
* [Clang](https://releases.llvm.org/download.html) - Recommended release `11.0.0`
* [CMake](https://cmake.org/download/) - Recommended release `3.13.4` or higher

On Ubuntu 20.04, the requirements can be installed with:

```
sudo apt-get install -y llvm-11 clang-11 cmake
```

---

### Build the AddMetadata Pass From Source

* Clone [**SPADE**](https://github.com/ashish-gehani/SPADE) repository
* Execute the command: `./bin/build-add-metadata.sh /usr/lib/llvm-11`. Make sure to update the argument `/usr/lib/llvm-11` to your LLVM installation
* Upon successful build, the shared library for the pass would be created in `lib/libAddMetadata.so`

---

### Using AddMetadata Pass

The pass takes three arguments:

* `-config`: (Mandatory) The path to input configuration file (format described below)
* `-output`: (Optional)  File location to write the output of the pass to. If the value is `stdout` then output is written to standard out
* `-debug` : (Optional)  Print debug information, specifically, after each metadata addition, parse and print the metadata

Following is an example command:

```
$ opt -load lib/libAddMetadata.so -legacy-add-metadata -config input.config -output stdout bitcode.bc -o bitcode_with_metadata.bc
```

The command above reads input configuration file from `input.config`, and writes the output to standard out.

---

### File Formats

Following is a sample input configuration file specified using `-config`:

```
# Each line contains 3 comma-separated values
# 1. The first value is the function name. The metadata will be added for all call-sites of this function
# 2. The seconds value is the parameter index of the function to which the metadata would be added. Indices start from '0'
# 3. The third value is a descriptor of the metadata to identify the semantics of the metadata

# Comments start with '#' and must be at the beginning of the line

# Following tells the pass to add metadata with descriptor 'source' to all call-sites of the function 'read' for it's second parameter
read, 1, source
```

Following is a sample output of the pass:

```
10, read, 1, source
```

The output, above, indicates that the descriptor `source` was added to the second parameter of the function `read` at it's call-site which is identified by the value `10`.

---

### Extracting Metadata from LLVM Bitcode

The function `parseCallSiteMetadata` in [`AddMetadata.cpp`](https://github.com/ashish-gehani/SPADE/blob/master/src/spade/reporter/llvm/AddMetadata/AddMetadata.cpp) can be used extract the added metadata using LLVM API.

---