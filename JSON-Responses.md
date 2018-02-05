<<<<<<< HEAD
JSON Responses

=======
>>>>>>> 8b16f783aea5927aa471d50a6910452b1d02cc5d
Imperative CLI Framework lets command line developers build CLIs that generate command responses in JSON format. With this capability, developers can build CLIs that generate command execution results that can be consumed programmatically from other languages, such as Python, Java, and any language that can parse JSON.

By default, all Imperative CLI commands contain a `--response-format-json` option. When you use this option, the command prints the command execution results in JSON format, rather than writing directly to `stdout` and `stderr`.

<<<<<<< HEAD
**Example:** The sample-cli contains the following example:
=======
**Example:**
The sample-cli contains the following example:
>>>>>>> 8b16f783aea5927aa471d50a6910452b1d02cc5d
```
sample-cli goodbye bud --name yodo --response-format-json: 
{
  "success": true,
  "message": "",
  "stdout": "Goodbye yodo\n",
  "stderr": "",
  "responseObject": [],
  "errors": []
} 
```