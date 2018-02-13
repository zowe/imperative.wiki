Imperative CLI Framework contains a user profile mechanism that lets your CLI application store and use command execution and configuration information. Profiles improve your application because users can re-use configuration details instead of specifying the information on every command.

You can implement one or more profile types in an application that you develop with Imperative CLI Framework. When you add plug-ins to your CLI, the plug-ins can also introduce additional profile types.

- [The Profile Mechanism](#the-profile-mechanism)
    - [Secure Credential Storage](#secure-credential-storage)
        - [Keychain Manager - keytar](#keychain-manager---keytar)
            - [Considerations for Linux Users](#considerations-for-linux-users)
        - [Default Implementation](#default-implementation)
        - [Implement a Custom Secure Credential Manager](#implement-a-custom-secure-credential-manager)
- [Configure Profiles](#configure-profiles)
- [Configure Commands to Use Profiles](#configure-commands-to-use-profiles)
- [Configure Command Groups to Use Profiles](#configure-command-groups-to-use-profiles)
- [Configure Global Profiles](#configure-global-profiles)
- [Profile Validation](#profile-validation)

# The Profile Mechanism
When you create profiles, Imperative CLI Framework stores them in the home directory for your CLI in a folder named `/profiles/`. The framework also provides you with default profile and profile dependency mechanisms. 

An application that is built using the Imperative CLI Framework records the first profile that the user creates as the **default** profile. However, users can specify any profile that they create as the default profile.

The framework loads user profiles into the `profiles` management object. The object is passed to handlers for usage in a command. The profiles are available only after the `init` for the implementation, which lets your CLI use a globally loaded (global) profile.

## Secure Credential Storage

Applications based on Imperative CLI Framework manage sensitive data, for example mainframe usernames and passwords. When a user creates a profile, the application must retain the information in that profile for future use. We provide a secure credential storage mechanism to ensure that user information is protected in your application. 


### Keychain Manager - keytar

Imperative CLI Framework uses the keytar Node module to implement security. Ensure that keytar meets security standards for your organization: 

https://github.com/atom/node-keytar 

**Note:** keytar is an optional dependency of Imperative CLI Framework.

#### Considerations for Linux Users 

Linux users must provide additional configuration with the libsecret Node module before keytar can function with Imperative CLI Framework. If you use Linux, issue one of the following commands to install libsecret:

* Debian/Ubuntu: `sudo apt-get install libsecret-1-dev`
* Red Hat-based: `sudo yum install libsecret-devel`
* Arch Linux: `sudo pacman -S libsecret`

**Note:** keytar is an optional dependency of Imperative CLI Framework.

### Default Implementation

Imperative CLI Framework implements keytar functionality in the following files:

* [DefaultCredentialManager.ts]() - The keytar security implementation. 

* [CredentialManagerFactory.ts]() - A wrapper class that controls access to the credential manager. All calls to the credential manager must be done through this classs. 

* [ICredentialManagerConstructor.ts]() - This interface verifies that a credential manager class adheres to required arguments. If you implement a custom credential manager, refer to the code comments and ensure that your credential manager satisfies this interface.

### Implement a Custom Secure Credential Manager

If keytar does *not* meet the security requirements for your organization, you can override the default implementation with a credential storage mechanism of your choice.

You override the default security manager in the file [IImperativeOverrides.ts]().

There are two primary ways to override the default manager:
1. Provide a new class directly. The class must adhere to the requirements listed in [ICredentialManagerConstructor.ts]().
2. Specify the absolute or relative location of a class module. [IImperativeOverrides.ts]() contains examples for the format of a module file.

# Configure Profiles
To include your profiles with your CLI implementation, configure your CLI document's `profiles` property.

**Example:**
 ```
 {
    "definitionTree": {
        "name"    : "banana",
        "type"    : "group",
        "children": [
            {
                "name"   : "buy",
                "type"   : "command",
                "handler": "/handlers/buy"
            },
            {
                "name"   : "sell",
                "type"   : "command",
                "handler": "/handlers/sell"
            }, 
            {
                // ...
            }
        ]
    },
    "profiles": [
        {
            "schema": {},
            "type": "banana"
        }
    ]
}
```
**Key:**
* `type`: The `type` lets you create the profile in a separate directory (in your home directory) named `banana`(see the above example). The `type` can be indicated on commands to direct the framework to load a profile of that type when the command executes.
* `schema`: The `schema` refers to an object that is contained within the configuration object that you pass to `imperative.init` when your CLI contains profiles. The `schema` object describes the expected structure of profile objects. 

**More information about `schema`:**
* For information about the expected format of `schema`, see the package named [IProfileSchema.ts](https://github-isl-01.ca.com/brightside/imperative-cli/blob/master/packages/profiles/src/doc/IProfileSchema.ts). 
* For an example of how to define the specifications for the `schema` object, see the [configuration.ts](https://github-isl-01.ca.com/brightside/imperative-sample/blob/master/src/imperative/configuration.ts) file in the imperative-sample project.
* For an in-depth look at schema, see [JSON Schema](http://json-schema.org/),

# Configure Commands to Use Profiles
After you define the profiles that you want to use in your CLI, you can specify the the profile that you want to load when a command or set of commands execute.

You associate a profile type to a command by configuring the `profile` property for a command definition.

**Example:**
```
{
    "definitionTree": {
        "name"    : "banana",
        "type"    : "group",
        "children": [
            {
                "name"   : "buy",
                "type"   : "command",
                "handler": "/handlers/buy",
                "profile": {
                  "required": [{"type": "banana", "description": "A banana profile"}],
                  "optional": [{"type": "peel", "description": "A peel profile"}]
                }
            },
            {
                "name"   : "sell",
                "type"   : "command",
                "handler": "/handlers/sell"
            }, 
            {
                // ...
            }
        ]
    },
    "profiles": [
        {
            "schema": {},
            "type": "banana"
        }, 
        {
            "schema": {},
            "type": "peel"
        }
    ]
}
```
**Key:**
* `required`: The `required` property indicates that this command requires a profile type named `banana`. Unless you set the value of the 
`autoGenerateProfileCommands` field of your configuration to `false`, the framework automatically generates options that let you specify a specific profile (by name) on the command.
* `optional`: The `optional` property indicates that the profile type can be specified for the command, but it is not required.

# Configure Command Groups to Use Profiles
You can configure `children` commands to inherit profile configuration from their _parent_ profiles.

**Example:**
```
{
    "definitions": [{
        "name"    : "banana",
        "type"    : "group",
        "passDown": {
            "profile": {
              "required": [{"type": "banana", "description": "A banana profile"}],
              "optional": [{"type": "peel", "description": "A peel profile"}]
            }
        },
        "children": [
            {
                "name"   : "buy",
                "type"   : "command",
                "handler": "/handlers/buy",
            },
            {
                "name"   : "sell",
                "type"   : "command",
                "handler": "/handlers/sell"
            }, 
            {
                // ...
            }
        ]
    }],
    "profiles": [
        {
            "schema": {},
            "type": "banana"
        }, 
        {
            "schema": {},
            "type": "peel"
        }
    ]
}

```
**Key:**
* `passDown`: The `passDown` property lets you configure each of the `children` profiles to inherit the profile specifications that the `group` named `banana` requires (see the above example).

# Configure Global Profiles
Using global profiles, you configure your CLI to load using a specific type of profile (your default profile) when your CLI initializes. When your CLI loads using a global profile, it executes all commands using the global profile that you specified.

**Example:**

```
{
    "definitions": [{
        "name"    : "banana",
        "type"    : "group",
        "profile":  [{"type": "banana", "description": "A banana profile"}],
        "children": [
            {
                "name"   : "buy",
                "type"   : "command",
                "handler": "/handlers/buy",
            },
            {
                "name"   : "sell",
                "type"   : "command",
                "handler": "/handlers/sell"
            }, 
            {
                // ...
            }
        ]
    }],
    "profiles": [
        {
            "schema": {},
            "type": "banana"
        }, 
        {
            "schema": {},
            "type": "peel"
        }
    ]
}

```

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
