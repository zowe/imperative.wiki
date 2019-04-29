# Overview
Imperative provides a mechanism to define user configuration profiles. Profiles are simple configuration documents (stored in YAML format) that are intended to persist user configuration properties. A common use case for user profiles is storing multiple sets of *connection details* (for example, host, port, and credentials) to a remote host (for example, sessions in Putty).

* [Defining profiles](#defining-profiles)
* [Configure commands to load profiles](#configure-commands-to-load-profiles)
* [Accessing loaded profiles](#accessing-loaded-profiles)
* [Programmatic usage](#programmatic-usage)
* [Profile dependencies](#profile-dependencies)
* [Auto-generated profile commands](#auto-generated-profile-commands)
* [Validate profiles](#validate-profiles)

**More information:**   
For information about how to protect user information in your applications, see [Secure credential storage](./storing-user-credentials-securely). In the [Secure credential storage](./storing-user-credentials-securely) article, we describe how you can use [keytar](./storing-user-credentials-securely#keychain-manager---keytar) (Keychain Manager) to implement security, how the [default security implementation](./storing-user-credentials-securely#default-implementation) works, and how you can use a [custom credential manager](./storing-user-credentials-securely#implement-a-custom-credential-manager) to secure the user profiles for your applications. 

## Defining profiles
To define profiles, populate the `profiles` property on your [Imperative configuration document](https://github.com/zowe/imperative/wiki/Imperative-Configuration). You can define as many profile *types* as you need. 

**Example Configuration:**
 ```typescript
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

**Example `banana` profile contents:**
```
age: 15
color: yellow
```

### Type property 
The profile `type` property is a string identifier for the profile and its structure (schema). You use the `type` property to organize profiles on disk (placed in their respective `type` directories), build profile commands/options, and indicate the *types* of profiles that should be loaded for a command. 

### Schema property 
The schema document describes the structure of the respective profile `type`. The profile schema follows the JSON Schema standard. Imperative uses the schema when saving, loading, and validating profiles to help ensure that the contents of a profile conforms to its `type` requirements. 

**More information:**
* For an in-depth look at schema, see [JSON Schema](http://json-schema.org/).

### Additional configuration for a schema property
You can specify the following properties of a schema to further refine the functionality of a profile:
- [optionDefinition](#expose-profile-options-with-the-optiondefinition-property)
- [secure](#store-data-securely-with-the-secure-property)

Refer to the code comments in the [IProfileProperty](https://github.com/zowe/imperative/blob/master/packages/profiles/src/doc/definition/IProfileProperty.ts) interface for more information.

### Expose profile options with the optionDefinition property
To expose a profile property to CLI users, you must specify an `optionDefinition` for the property. Define an optionDefiniton if users will need to provide input on that property. 

For information about how you apply optionDefinition in a profile schema, see [Auto-generated Create Profile Command](#auto-generated-create-profile-command).

### Store data securely with the secure property
If your application manages sensitive information, such as user passwords or other important data, Imperative CLI Framework provides a mechanism (secure credential manager) to store the data securely. 

You can specify `secure` as a profile schema property to indicate that you want the data in that field to be stored securely. For example:

**Note:** If you do not specify a value for `secure`, or if you specify `false` for secure, the data is stored in plain text. 

```typescript
myParent: {
  type: "object",
  properties: {
    securedProperty: {
      type: "object",
      properties: {
        myUnsecuredChild: {
          optionDefinition: {
            description: "The unsecured-secured property",
            type: "string",
            name: "sec1",
            required: true
          },
          secure: false,
          type: "string"
        },
        mySecuredJson: {
          optionDefinition: {
            description: "The secured JSON",
            type: "json",
            name: "secJson",
            required: true
          },
          secure: true,
          type: "json"
        },
        mySecuredString: {
          optionDefinition: {
            description: "The secured string",
            type: "string",
            name: "secString",
            required: true
          },
          secure: true,
          type: "string"
        },
``` 


For more information about how the secure profile manager works, and how to override the manager with your own secure storage mechanism, see [Storing user credentials securely](storing-user-credentials-securely). Profile fields marked as `secure: true` will still be stored in plain text unless you meet one of the conditions under the "Default Secure Behavior" heading on the "Storing User Credentials Securely" document.

## Configure commands to load profiles
After you define the profile `types` on your configuration document, you specify the profile `type` (or types) that you want the command to load in the `profiles` property in the command definition document.

By default, when you specify a profile that your command uses, the framework automatically adds options that let you specify which profile of that type you want to use (unless the command definition requests that the option be suppressed). The options are in the form `--<type>-profile`.

**Example Command:**
```typescript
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
### Required property 
An array of required profile `types`. Required implies that a command will fail (before invoking the handler) if no profile of the required `type` (or types) are available.

### Optional property 
An array of optional profile `types`. Optional implies that a command can proceed (the handler will be in invoked) if a profile of the optional `type` (or types) is not available. 

### Suppress options property 
An array of profile `types` for which Imperative will NOT auto-generate command options. 

## Accessing loaded profiles
Once Imperative has loaded the required/optional profiles for a command, they are passed to the command handler on the handler parameters object. You can get the loaded profiles by `type` using `params.profiles.get()`.

Assume the command issued is: `fruit eat --banana-profile tasty`

**Example Handler:**
```typescript
export default class Handler implements ICommandHandler {
    public async process(params: IHandlerParameters): Promise<void> {
        const banana = params.profiles.get("banana");
        params.response.console.log(banana.name);
    }
}
```

The handler prints `tasty` to the console/terminal. 

## Programmatic usage
Outside of a CLI (from a client app or IDE/Editor extension), you may want to access the users profiles. You can access the users profiles using the [Basic Profile Manager](https://github.com/zowe/imperative/tree/master/packages/profiles/src/BasicProfileManager.ts).

**Example Profile Load:**

The following example illustrates the instantiation of the Basic Profile Manager [(BasicProfileManager.ts)](https://github.com/zowe/imperative/tree/master/packages/profiles/src/BasicProfileManager.ts). You must supply the directory of the CLI's profiles and a `type`.

**Note:** The example assumes that the users "Fruit-CLI" profiles are stored in their home directory (Imperative automatically generates the hidden CLI directory and the `/profiles/` directory). 
```
const tastyProfile = await new BasicProfileManager({
    profileRootDirectory: require("os").homedir() + "/.fruit-cli/profiles/",
    type: "banana"
}).load({name: "tasty"});
```
## Profile dependencies
You can configure a profile `type` to be dependent on another profile `type` (or types). 

**Example:**  
The following example illustrates a profile `type` configuration with the `dependencies` property. In this example, a profile of `type` "bunch" requires that a dependency be listed for a "banana" profile and can optionally specify a dependency of `type` "strawberry".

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

## Auto-generated profile commands
Unless explicitly disabled, Imperative CLI Framework generates a set of profile management commands automatically.  You disable auto-generated profile commands by specifying `autoGenerateProfileCommands: false` in your Imperative configuration.

For each type of profile defined in your Imperative configuration, one of each of the below types of commands will be generated. For instance, if you have `strawberry` and  `banana` profile types defined, a `profiles create strawberry-profile` command and a `profiles create banana-profile` command will be generated for you. 

##### `sample-cli profiles --help`

![Profiles Help](images/profiles_help.png?raw=true "Profiles Help")

#### Auto-generated Create Profile command

The user of your CLI uses these commands to create new profiles. In the `schema` property of your profile configuration, you can specify an `optionDefinition` field for properties that you would like to be exposed. For most simple profiles,  options specified by the user can be automatically mapped to fields in the resulting profile fields.

**Example Schema:**
```
    {
        type: "strawberry",
        schema: {
            type: "object",
            title: "The strawberry command profile schema",
            description: "The strawberry command profile schema",
            properties: {
                age: {
                    optionDefinition: {
                        description: "Amount of strawberries",
                        type: "number",
                        name: "amount", aliases: ["a"],
                        required: true
                    },
                    type: "number",
                },
                ripe: {
                    optionDefinition: {
                        description: "The strawberries are ripe",
                        type: "boolean",
                        name: "ripe", aliases: ["c"],
                        required: true,
                    },
                    type: "boolean",
                },
            },
            required: ["age", "ripe"],
        }
    }
```

If you specify `optionDefinitions` instead of `optionDefinition` to map multiple option definitions to a single profile field, or if you need to transform the options provided by the user, you will need to specify a `createProfileFromArgumentsHandler` in your profile configuration. The handler is the same type as any other command handler for your CLI, but it should output the completed profile object by calling `commandParameters.response.data.setObj(yourNewProfile)`. If you do implement a `createProfileFromArgumentsHandler`, the resulting profile will still be automatically written to the user's disk.

* `sample-cli profiles create --help`
* `sample-cli profiles create banana-profile old-banana --age 100000`

![Profiles Create](images/profiles_create.png?raw=true "Profiles Create")

Example createProfileFromArgumentsHandler specification: 
``` javascript
  profiles: [ 
    { 
     type: "banana",
     createProfileFromArgumentsHandler: "lib/profiles/CreateBananaProfileHandler"
     // ... 
    }]
```

#### Auto-generated List Profiles command
 The `profiles list` commands list profiles that the user created. They can also display the contents of each profile if the –show-contents option is specified. 
* `sample-cli profiles list --help`
* `sample-cli profiles list banana-profiles`

![Profiles List](images/profiles_list.png?raw=true "Profiles List")

#### Auto-generated Delete Profiles command
The following commands let users delete existing profiles. 
* `sample-cli profiles delete --help`
* `sample-cli profiles delete banana-profile old-banana`

![Profiles Delete](images/profiles_delete.png?raw=true "Profiles Delete")


#### Auto-generated Update Profile command
The following commands let users update particular fields of their existing profiles.

Similar to the [`profiles create`](#auto-generated-create-profile-command) command, you can specify a custom `updateProfileFromArgumentsHandler` on your profile configuration if you need special logic for updating the profile. Otherwise, the contents of the new and old profiles will automatically be merged together, with the new profile fields taking precedence over the old ones in case of conflict.
* `sample-cli profiles update --help`
* `sample-cli profiles update banana-profile old-banana --color blue`

![Profiles Update](images/profiles_update.png?raw=true "Profiles Update")

Example updateProfileFromArgumentsHandler specification: 
``` javascript
  profiles: [ 
    { 
     type: "banana",
     updateProfileFromArgumentsHandler: "lib/profiles/UpdateBananaProfileHandler"
     // ... 
    }]
```

#### Auto-generated Validate Profile command
The following commands let users check the validity of their existing profiles. For more information, see [Validate Profiles](#validate-profiles). 
* `sample-cli profiles validate --help`
* `sample-cli profiles validate banana-profile old-banana`
 
## Validate profiles
Imperative CLI Framework contains profile validation infrastructure that lets you (command line developers and users) test the profiles that you create. You can use the infrastructure (for example) after you use the auto-generated `profiles` commands or your own custom-generated commands to create new configuration profiles.    

To use the profile validation infrastructure, build an object that corresponds to the structure of the `IProfileValidationPlan` interface. The *plan* contains a list of tasks to perform against the user’s profile to test its validity. Each task, when finished, provides a result (`Success`, `Warning`, or `Failure`), a description of the result, and a list of any associated REST endpoints for the task. Having these specific tasks can make it easier for you to safely test credentials, URLS, file paths, and other data that is stored in the profile before the user starts using your CLI.

**Example:**    
The following example illustrates how to provide a file name that contains a profile validation plan on your profile configuration:
```
"profiles": [
     {    
                "type": "banana", 
                "validationPlanModule":   "lib/profiles/banana/ValidationPlan"
```
When you specify a `validationPlanModule` on the profile configuration, and you also let `profiles` commands generate automatically, a `profiles validate banana-profile` command is generated when you call `Imperative.init()`. CLI users can issue the validate profile command to generate a report that contain the results of the tasks listed in the validation plan.  Users can use the report to correct any problems with their profile and run the validation again to confirm the changes.

![Profile Validation](images/profile_validation.png?raw=true "Profile Validation")

Users can also issue the command with the `--print-plan-only` option to generate a table that details which tasks are contained in the plan without actually executing them.
