When your applications and plug-ins invoke a handler, it passes an instance of `HandlerResponse` to the handler on the command parameters response property. For more information, see `IHandlerParameters` and `IHandlerResponseApi`.  

The handler response APIs contain all of the methods that are required to formulate a command response. 
 
**Note**: The content here is not reflected in master until the `command-responses-api` branch is merged.

## Response console APIs
Handlers should *never* issue console messages directly. Doing so breaks the JSON response capabilities of the CLI. For this reason, the `IHandlerResponseApi` contains a `console` property (see `IHandlerResponseConsoleApi` for full details). The console API contains methods that enable the handler to issue log & error messages to the terminal.

**Example:** The following syntax illustrates the syntax that lets handlers issue console commands:

``` typescript
export default class HandlerWithMessages implements ICommandHandler {
    public async process(commandParameters: IHandlerParameters): Promise<void> {
        commandParameters.response.console.log("Hello World!");
        commandParameters.response.console.error("Hello Cruel World!");
    }
}
```

## Response data APIs
When users request a JSON response (using `--response-format-json`), additional properties/data can be provided. For more information, see [`IHandlerResponseDataApi`](https://github.com/zowe/imperative/tree/master/packages/cmd/src/doc/response/api/handler/IHandlerResponseDataApi.ts). A command handler can (optionally) set an API message (a short summary of the command execution/failure) and a data object (containing structured JSON data as a response). For example, a handler may output to stdout a prettified table for the user and place the raw JSON object used to create the table on the data property of the response. The data is not output to the console unless `--response-format-json` is specified. 

**Example:** The following example illustrates the syntax that lets handlers output data.

``` typescript
export default class WithDataObjectHandler implements ICommandHandler {
    public async process(commandParameters: IHandlerParameters): Promise<void> {
        commandParameters.response.data.setMessage("Some data is provided!");
        commandParameters.response.data.setObj({moreData: "hello world!"});
    }
}
```
**Example JSON output from Command:**
``` json
{
  "success": true,
  "message": "Some data is provided!",
  "stdout": "",
  "stderr": "",
  "data": {
    "moreData": "hello world!"
  }
}
```
## Response progress APIs
Handlers can create progress bars to display status/progress information to the user. For more information, see [`IHandlerProgressApi`](https://github.com/zowe/imperative/tree/master/packages/cmd/src/doc/response/api/handler/IHandlerProgressApi.ts). 
See [Implementing Progress Bars](implementing-progress-bars) for details and examples of creating progress bars.