Provenance instrumentation (at function call level) can be added automatically to a target application during its compilation using our LLVM-based tools. The LLVM framework [http://llvm.org](LLVM.md) allows compile-time optimization of any program written in a range of source languages, including C, C++, and Java. Using the LLVM toolchain, a program can be converted into an intermediate representation, referred to as _bitcode_. The LLVM optimizer is then used to transform the bitcode, tracking the provenance of function calls in the program. Finally, the bitcode is converted into native code and linked to create an executable for the target hardware architecture.

**NOTE:** Currently the tool is limited; values of function call arguments are only reported for primitive types.

### Overview ###
  1. Ensure that LLVM is installed. 
  1. The target application is converted to bitcode, using the 'wllvm' tool. 
  1. The LLVM Tracer module (`llvmTracer.so`) is compiled as a shared library that is loaded with the llvm 'opt' tool. 
  1. The LLVM optimizer `opt` is run with the Tracer pass to add provenance instrumentation to the application bitcode.
  1. The LLVM bitcode compiler `llc` is used to convert the instrumented bitcode to assembly.
  1. To connect the output of the Tracer to the SPADE LLVM Reporter, another shared library (`llvmBridge.so`) is compiled to assembly.
  1. The native compiler `gcc` (and implicitly the linker `ld`) is used to compile and link the instrumented application and bridge assembly code into an executable binary that sends provenance metadata to the SPADE kernel.

---

### Setup ###
  1. Install LLVM-3.6 and Clang-3.6. See http://llvm.org/releases/ for installation from sources. On Ubuntu this can also be installed using the apt-get package manager. It must be noted that the corresponding llvm -dev packages are also required. Make sure that the PATH variable is set to the bin directory of the llvm installation. In case of conflicting llvm installations make sure to set the preference in the PATH variable.
  1. Install and setup wllvm. See https://github.com/travitch/whole-program-llvm/blob/master/wllvm. The application bitcode to be instrumented can be generated using the 'wllvm' tool.
  1. The LLVM_INCLUDE_PATH must be set to the include directory of the llvm headers. The Tracer Module can be built through the SPADE make file using (This should be done after the SPADE kernel is built): 

              make build-${OS}-llvm;

 whereas OS can take on the values from the set {linux, mac, freebsd}

---

### How to provenance-enable an application ###
  1. Use the bin/llvm/llvmTrace.sh script to instrument the application bitcode and generate a modified executable with the command:
             
               ./llvmTrace.sh <inputFile>.bc  <FunctionNamesFile> <outputFile.bc>

    Parameters:

   * inputFile: Name of the input bitcode module (excluding the .bc extension)
   * FunctionNamesFile: Name of the file with the function names to monitor. A reverse reach-ability analysis is performed on the function list to extract all functions that need to be instrumented. If no specific function monitoring is required. The flag "-no-monitor" can be supplied instead; this would instrument all functions in the input bitcode module. 
  * outputFile: Name of the output bitcode module (excluding the .bc extension)

  1. Add the LLVM reporter to the SPADE kernel. (Use `add reporter LLVM` in the SPADE control client).
  1. Run the target application. Function call level provenance will silenty be reported to the SPADE kernel.