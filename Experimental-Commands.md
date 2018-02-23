You can flag command groups, commands, actions, and options as *experimental* when you develop an application or plug-in. You may want to specify commands as experimental when a feature is not tested fully or when users could recieve unexpected results when they issue the command.

We recommend that you define the term *experimental* for your organization and describe your definition in the [experimental command help text](#Define-the-Help-Text-for-Experimental-Commands). 

# Flag a Feature as Experimental
Flag a command group, command, action, or option as experimental when you define the command tree structure. A feature that you specify as experimental displays in the help text with the prefix **(experimental)**.

**Note:** If you define a command group as experimental, all commands in that group inherit the experimental tag. 

To flag a command as experimental, specify `true` on the `experimental` parameter when you define the command:

```TypeScript
const definition: ICommandDefinition = {
  name: "cook", type: "group",
  description: "cook food",
  children: [
    {
      name: "fruit", aliases: ["frt"],
      description: "Cooks a fruit... with a chance of failure",
      type: "command",
      handler: __dirname + "/Handler",
      experimental: true,
    }
  ]
};
module.exports = definition;
```
**More Information:**
* For information about how to define commands for a new **application**, see [Command Definition and Processing]. 
* For information about how to define commands for a **plug-in**, see [Develop Plugins]. 

# Define the Help Text for Experimental Commands
 You can define the global help text that displays on experimental commands.

Define the help text on the `experimentalCommandDescription` parameter in your Imperative CLI Framework configuration:

```TypeScript
  progressBarSpinner: ".oO0Oo.",
  experimentalCommandDescription: "These commands may damage your           fruits."
```
**Note:** Configuration can be in your `configurationModule`, inline where you call the `Init()` function, or in `package.json`:

The help text displays when a user issues `--help` on an experimental command. For example:

![Experimental Feature Help Text](images/experimentalFeatures.png "Experimental Feature Help Text")

[Develop Plugins]: ./Develop-Plugins
[Command Definition and Processing]: ./Command-Definition-&-Processing
