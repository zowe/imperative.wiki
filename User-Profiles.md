# Overview 
Imperative provides a mechanism to define user profiles. Profiles are simple configuration documents (stored in YAML format) intended to persist user configuration properties. A common use case for user profiles is storing multiple sets of "connection details" (host, port, credentials, etc.) to a remote host (e.g. sessions in Putty).

- [Defining Profiles](#defining-profiles)
    - [Secure Credential Storage](#secure-credential-storage)
        - [Keychain Manager - keytar](#keychain-manager---keytar)
            - [Considerations for Linux Users](#considerations-for-linux-users)
        - [Default Implementation](#default-implementation)
        - [Implement a Custom Secure Credential Manager](#implement-a-custom-secure-credential-manager)
- [Configure Commands to Use Profiles](#configure-commands-to-use-profiles)
- [Configure Command Groups to Use Profiles](#configure-command-groups-to-use-profiles)
- [Configure Global Profiles](#configure-global-profiles)
- [Profile Validation](#profile-validation)

# Defining Profiles
To define profiles to your Imperative-based CLI, populate the `profiles` property on your Imperative configuration document. You can define as many profile "types" as required. 

**Example Configuration:**
 ```
{
    "profiles": [
        {
            type: "banana",
            schema: {
                type: "object",
                title: "The Banana command profile schema",
                description: "The Banana command profile schema",
                properties: {
                    age: {
                        type: "number",
                    },
                    color: {
                        type: "string",
                    },
                },
                required: ["age", "color"],
            },
        }
    ]
}
```

**Example "banana" profile contents:**
```
age: 15
color: yellow
```

## Type Property 
The profile `type` property is a string identifier for the profile and its structure (schema). The `type` is used to organize profiles on disk (placed in their respective `type` directories), build profile commands/options, and indicate the "types" of profiles that should be loaded for a command. 

## Schema Property 
The schema document describes the structure of the respective profile `type`. The profile schema follows the JSON Schema standard. The schema is used when saving, loading, and validating profiles to ensure the contents of a profile conforms to its `type` requirements. 

* For an in-depth look at schema, see [JSON Schema](http://json-schema.org/),

# Configure Commands to Load Profiles
After you define the profile `types` on your configuration document, you can specify a profile `type` (or types) to be loaded for a command on the `profiles` property of the command definition document. 

By default, Imperative will auto-generate options on the command definition document to allow the user to specify a profile by name (unless the command definition requests that the option be suppressed). Options are in the form `--<type>-profile`.

**Example Command:**
```
{
    "definitionTree": {
        "name": "fruit",
        "description": "Work with fruits", 
        "type": "group",
        "children": [
            {
                "name"   : "eat",
                "type"   : "command",
                "handler": "/handlers/eat",
                "profile": {
                  "required": ["banana"],
                  "optional": ["strawberry"],
                  "suppressOptions": []
                }
            }
        ]
    }
}
```
## Required Property 
An array of required profile `types`. Required implies that a command will fail (before invoking the handler) if no profile of the required `type` (or types) are available.

## Optional Property 
An array of optional profile `types`. Optional implies that a command can proceed (the handler will be in invoked) if a profile of the optional `type` (or types) is not available. 

## Suppress Options Property 
An array of profile `types` for which Imperative will NOT auto-generate command options. 

# Accessing Loaded Profiles
Once Imperative has loaded the required/optional profiles for a command, they are passed to the command handler on the handler parameters object. You can get the loaded profiles by `type` using `params.profiles.get()`.

Assume the command issued is: `fruit eat --banana-profile tasty`

**Example Handler:**
```
export default class Handler implements ICommandHandler {
    public async process(params: IHandlerParameters): Promise<void> {
        const banana = params.profiles.get("banana");
        params.response.console.log(banana.name);
    }
}
```

The handler prints `tasty` to the console/terminal. 

# Programmatic Usage
Outside of a CLI (from a client app or IDE/Editor extension), you may want to access the users profiles. You can access the users profiles using the "Basic Profile Manager".

**Example Profile Load:**
```
const tastyProfile = new BasicProfileManager({
    profileRootDirectory: require("os").homedir() + "/.fruit-cli/profiles/",
    type: "banana"
}).load({name: "tasty"});
```

The above snippet shows the instantiation of the basic profile manager. You must supply the directory of the CLI's profiles and a `type`.

Note: The example assumes that the users "Fruit-CLI" profiles are stored in their home directory (Imperative automatically generates the hidden CLI directory and the `/profiles/` directory). 

# Profile Dependencies
You can configure a profile `type` to be dependent on another profile `type` (or types). 

**Example:** Profile `type` configuration with the `dependencies` property:

```
{
    type: "bunch",
    schema: {
        type: "object",
        title: "The fruit bunch",
        description: "The fruit bunch schema",
        properties: {
        },
        required: [],
    },
    dependencies: [{
        type: "banana",
        required: true
    }, {
        type: "strawberry",
        required: false
    }]
}
```

The above example indicates that a profile of `type` "bunch" requires that a dependency be listed for a "banana" profile and can optionally specify a dependency of `type` "strawberry". 

**Example Contents:**
```
dependencies:
    -
        type: banana
        name: tasty
    -
        type: strawberry
        name: ripe
```

Dependencies are loaded automatically when the profile that contains the `dependencies` property is loaded. 

# Profile Validation
The Imperative CLI Framework contains a profile validation infrastructure that lets you (command line developers and users) test the profiles that you create. You can use the infrastructure (for example) after you use the auto-generated `profiles` commands or your own custom-generated commands to create new configuration profiles.    

To use the profile validation infrastructure, build an object that corresponds to the structure of the `IProfileValidationPlan` interface. The *plan* contains a list of tasks to perform against the user’s profile to test its validity. Each task, when finished, provides a result (`Success`, `Warning`, or `Failure`), a description of the result, and a list of any associated REST endpoints for the task. Having these specific tasks can make it easier for you to safely test credentials, URLS, file paths, and other data that is stored in the profile before the user starts using your CLI.

**Example:**    
The following example illustrates how to provide a file name that contains a profile validation plan on your profile configuration:
```
“profiles”: [
     {    
                “type”: “banana”, 
                “validationPlanModule”:   “lib/profiles/banana/ValidationPlan”
```
When you (command line developers) specify a `validationPlanModule` on the profile configuration, and you also let `profiles` commands generate automatically, a `profiles validate banana-profile` command is generated when `imperative.init` initializes. CLI users can issue the validate profile command to generate a report that contain the results of the tasks listed in the validation plan. Users can also issue the command with the `--print-plan-only` option to generate a table that details which tasks are contained in the plan without actually executing them. Users can use the report to correct any problems with their profile and run the validation again to confirm the changes.
