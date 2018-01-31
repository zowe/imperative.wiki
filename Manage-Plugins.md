
# Manage Plugins

This document explains how to install, configure, and manage plug-ins for an application that is built on the Imperative CLI Framework. 

Your CLI application must have plug-ins enabled at the time of initialization if you want to install, configure, and manage plugins with the commands in this section. For more information about how a CLI developer can enable or disable plug-ins, see [Enable Plug-ins].

## Plugin Management Facility (PMF)

The Plugin Management Facility (PMF) maintains plug-ins in a command line interface (CLI) implemented under Imperative CLI Framework. The developer of your CLI application must enable the PMF.

You can use commands in the [plugin command group] to interact with the PMF, if the PMF is enabled.

## Plugins JSON File

Plugins.json is the file that Imperative CLI Framework uses to manage and load installed plug-ins. You use the commands in the [plugin command group] to manage this file through the PMF.

The following is an example of the plugins.json file format:

```TypeScript
/**
 * This type defines the format of the input JSON of
 * plugin.json
 */
interface PluginJSON {
    /**
     * Each plugin should be a key in this object. It can 
     * be assumed that no two plugins will have the same
     * name as that will break the require structure.
     */
    [key: string]: PluginInfo
}

/**
 * This interface defines the information saved within each
 * plugin.
 */
interface PluginInfo {
    /**
     * This is the resolved package name. At this point, any
     * name or path resolving has been done so we will
     * always be able to reload the plugin with this info
     * if needed.
     *
     * Relative paths have been converted to absolute paths.
     *
     * Anything that is not a path is considered to be a
     * normal npm package
     */
    packageName: string;

    /**
     * The installed plugin version. Should be in the
     * semantic versioning format.
     */
    version: string;

    /**
     * The registry where the plugin was installed from.
     */
    registry?: string;
}
```

## Plug-in Lifecycle

Imperative CLI Framework processes plug-ins in the following way:

1. You invoke the CLI through the command line by typing  `cli <command>`.     
***Note:** For the remainder of this document, assume that the you invoke the base CLI by entering `cli` at the command line.*
2. The base application is initialized with a [plugin.json file]. If your CLI does not have plug-ins enabled, the process skips to the last step.
3. The Imperative CLI Framework adds the [plugin command group] to the CLI.
4. The Imperative CLI Framework retrieves a list of installed plug-ins from the [plugin.json file] in the configuration directory of the base CLI. If no plug-ins are installed, the process skips to the last step.
5. The Imperative CLI Framework reads each plug-in found in the JSON file.
6. The CLI parses the commands and executes handlers. 


## Plugin Command Group

When your CLI has plug-ins enabled, a command group named `plugin` is added to the base CLI by the Imperative CLI Framework. The purpose of the plugin command group is to allow you to manage plug-in packages for your application. 

***NOTE:** If your CLI does NOT have plug-ins enabled, the plugin command group is not available for use. For more information about how a CLI developer can enable or disable plug-ins, see [Enable Plug-ins].*

The following is syntax is the format of a command in the plugin command group:

```commandline
cli plugin <command>
```

### Plugin Group Commands


The plugin group contains the following commands for managing the installed CLI plug-ins:
- `install` - Installs plug-ins.
- `uninstall` - Uninstalls plug-ins.
- `update`- Updates plug-ins.
- `list` - Lists installed plug-ins.

Additional Commands:
- `health` - Prints the health of plug-in(s).
- `version` - Prints the version of a specific plug-in.
- `configure` - Allows for global plug-in configuration. 
- `help` - Prints (or opens) generic plug-in help.
- `repair` - Attempts to repair a plug-in.
- `add` - Scans the node_modules for a pre-installed plug-in.
- `clean` - Removes all plug-in related items.

#### Install Command

The `install` command allows you to install new plug-ins to a base application. After a successful installation, the plugins.json file contains the new plug-in.

A plug-in is a Node Package Manager (npm) package, but it can be stored in npm, in a different registry, or in a folder on your PC.

##### Install Command Usage

The `install` command has the following syntax:
```commandline
cli plugin install [plugin...] [--registry <registry>] [--file <config>]
```
where:
- `[plugin...]` is an npm package or a pointer to a URI (either local or remote). 
    - Tip: You can specify a version of a plug-in to install, for example `cli plugin install plugin@^1.0.0`. The specified version is saved in the `plugins.json` file. If you do not specify a plug-in version, the latest version is installed and given the same prefix that is stored in npm save-prefix. For more information, see [npm save prefix]. For more information on npm semantic versioning, see [npm semver].
    - Tip: You can install multiple plugins with one command. For example, `cli plugin install plugin1 plugin2 plugin3`
- `[--registry <registry>]` is an optional flag that is similar to the `npm install --registry` flag.
- `[--file <config>]` allows you to specify which configuration file to use. For example, you could share plug-ins with your team in a custom configuration file. The configuration file should be in the format of a `plugin.json` file.
    - If you use this parameter, you should not specify any plug-ins in the command.
    - If you do not use this parameter and you do not specify any plugins on the command line,  this parameter will default to the location of the original `plugins.json` file. This is useful if you want to restore your plug-ins after a re-install of the base CLI. 

[Config Group]: #config-group
[Plugin Command Group]: #plugin-command-group
[install]: #Install-Command
[Develop Plug-ins]: ./Develop%20Plugins.md
[Enable Plug-ins]: ./Enable%20Plug-ins.md

[npm semver]: https://docs.npmjs.com/misc/semver
[npm save prefix]: https://docs.npmjs.com/misc/config#save-prefix

[plugin.json file]: #plugins-json-file 
