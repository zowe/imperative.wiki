You can flag command groups, commands, actions, and options as *experimental* when you develop an application or plug-in with Imperative CLI Framework. You may want to specify commands as experimental when a feature is not tested fully or when users could recieve unexpected results when they issue the command.

We recommend that you define the term *experimental* for your organization and describe your definition in the [experimental command help text](#Define-the-Help-Text-for-Experimental-Commands). 

**More information:**
* [Command Definition and Processing](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Command-Definition-&-Processing)

# Flag a Feature as Experimental
You can flag a command group, command, action, or option as experimental when you define the command tree structure. A feature that is specified as experimental displays in the CLI with the prefix **(experimental)**.

To flag a command in an application as experimental, specify `true` on the `experimental` parameter in the definition.ts file for the command. For example:

```TypeScript
import {ICommandDefinition} from "imperative-cli";

/**
 * An experimental command named fruit in the cook command group.
 */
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

To flag a command in a plug-in as experimental, specify `true` on the `experimental` parameter in the package.json file for the command. For example:

```
Perhaps we don't need another example. Why is it that for a plugin you define in package.json but in a CLI you define in definitions.ts files? This might just be my confusion over the changes from the InitSecurity story.
```

# Define the Help Text for Experimental Commands
 You can define the help text that displays when a user issues `--help` on an experimental feature. For example:

[[https://github.com/username/repository/blob/master/img/ExperimentalCommands.png|alt=Experimental command help text example]]

Define the help text for experimental features in the parmParm of the fileFile.ts file:

```TypeScript
where does one actually code this?
```