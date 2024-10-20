# Info
- [CMake pull request: `compdb: mergedCompileCommands for CMake subprojects`](https://github.com/microsoft/vscode-cmake-tools/pull/2029)
- [cpptools issue: `Support multiple compile commands files per project`](https://github.com/microsoft/vscode-cpptools/issues/7029)

# Settings Implementation Suggestion:
- define the following entries in `.vscode/settings.json`:  
```jsonc
    "C_Cpp.default.compileCommands": "${workspaceFolder}/build/merged_compile_commands.json", // already implemented
    "C_cpp.mergeCompileCommands": { // new
        "source": [
            "${workspaceFolder}/build/proj1/compile_commands.json",
            "${workspaceFolder}/build/proj2/compile_commands.json",
        ],
        "destination": "${workspaceFolder}/build/merged_compile_commands.json"
    },
```
- `"C_Cpp.default.compileCommands"` can also be ignored and overridden to `C_cpp.mergeCompileCommands.destination` (not mandatory) 

# Why not use paths already defined in `.vscode/c_cpp_properties.json` configuratations?
- fill me with data

# Why glob patterns are not supported?
- fill me with data