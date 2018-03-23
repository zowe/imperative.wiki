# Chained Handlers

In addition to commands with single handlers, you can create a command from multiple, "chained" handlers. Chained handlers are useful, for example, when you have several existing command definitions and want to create a new command that combines the functionality of the commands. When you chain the handlers, you can re-use your handler code, while still providing value to the user. 

Command definitions with chained handlers can still define `options` and `positionals`, and are otherwise identical to a typical single-handler command for the Imperative CLI Framework.  The difference is that instead of specifying `handler`, you specify `chainedHandlers`, which is an array of objects matching the `IChainedHandlerEntry` interface.   

Each object in the array can specify a `handler`, an argument `mapping`, and whether or not the handler in the chain should be `silent`. 

## Fields Contained in the `IChainedHandlerEntry` Interface
### `handler`

The path to a command handler. This is one handler in the chain. The handlers are invoked in the order in which they are specified in the array of the `IChainedHandlerEntry` objects. 

### `mapping` 
An array of objects matching the interface `IChainedHandlerArgumentMapping`. Since it is likely that one or more of the handlers in your chain require command line arguments, you need a way to specify these arguments. You can use the `mapping` field to map either the arguments from the overall command (for example, `--customer-name` from the snippet at the bottom of this page) or fields from the `data` field of the [command response](https://github.com/gizafoundation/imperative-cli/wiki/Command-Handler-Responses). By default, mappings are assumed to refer to the command response. You can apply the mappings to the current handler in the chain, and any number of future handlers. When you want to map fields of the response object to arguments, the handler must call `commandParameters.response.data.setObj(<an object here>)`. However, you cannot map fields from the command response to arguments of the current handler in the chain, because the command response is not available until after the handler was invoked. 

**Example:**
The following syntax illustrates the mapping of a command response field: 

**MyHandler.ts:** 
``` typescript
	...
	commandParameters.response.data.setObj(
         {
         	my: {
                     field: “hello”
         	}
         });
...
```

**Your command definition:** 
```
     chainedHandlers: [
	...
		{
                    from: "my.field",
                    to: "myArgument"
                    // maps this argument to the next handler by default. see applyToHandlers in 
                    // the IChainedHandlerArgumentMapping interface for more info on 
                    // how to direct the mapping to future handlers 
		}

	...
]
```

### `silent`
When you specify a value of `true`, no output prints for the current handler. This is useful when you want to use the functionality of a command handler, but hide its output for a less cluttered user experience.

### Example: Chained Handler Configuration for a Command
The following example illustrates how to configure chained handlers for a command:

```      
    name: “fruit”,
     options: [
          {
            name: "fruit-type",
            description: "the type of fruit to sell to you",
            type: "string",
            required: true
          },
          {
            name: "customer-name",
            description: "the name of the customer to sell to",
            type: "string", 
            required: true
          }
        ],
chainedHandlers: [
          {
            handler: __dirname + "/handlers/TakeOrderHandler",
            silent: true, // don't print the take order confirmation messages
            mapping: [
              {
                from: "fruit-type",
                to: "fruitType",
                mapFromArguments: true,
                applyToHandlers: [0] // current handler
              },
              {
                from: "fruitType",
                to: "fruitType",
                applyToHandlers: [TWO_AHEAD]
              }]
          },
          {
            handler: __dirname + "/handlers/OrderFruitHandler",
            mapping: [
              {
                from: "my.response.field",
                to: "fruitPrice"
                // default to mapping to the next handler, don't need 'applyToHandlers' in that case
              },
              {
                from: "my.other.field",
                to: "fruitSupplier"
              }
            ]
          },
          {
            handler: __dirname + "/handlers/SellFruitHandler",
            mapping: [{
              value: "Mr. Fruiteater",
              to: "customer",
              applyToHandlers: [0] // map to the current handler (sell fruit)
            }, {
              from: "customer-name",
              mapFromArguments: true,
              to: "customerName",
              applyToHandlers: [0]
            }
            ]
          }
        ]
      }] 
  
```

For more information, see the `IChainedHandlerEntry` and `IChainedHandlerArgumentMapping` interfaces in the source code. 

**Note:** Only the handler (*not* the full command definition) is provided when using chained handlers. As a result, syntax validation is not performed for handlers in the chain. When one of the handlers in your chain contains a required option, Imperative CLI Framework does not alert you if you did not provide mapping for the option. However, the syntax for the options that you specified for the entire chained command is validated.

