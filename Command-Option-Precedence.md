# Overview 
Imperative provides a flexible "precedence" mechanism for supplying values to command line options. When a command is issued, Imperative will "search" for option values in the following order:
1. Values specified on the command (e.g. "--my-opt")
2. Values specified via environment variables (e.g. "CLI_OPT_MY_OPT")
3. Values specified in profiles (e.g. "myOpt:" or "my-opt:") 
4. Default value for the option (e.g. "defaultValue:")

