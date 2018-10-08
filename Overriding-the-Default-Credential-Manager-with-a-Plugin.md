In addition to adding commands and profiles to an existing CLI application, a plug-in can also provide a class that overrides a well-defined component within the Imperative CLI Framework.

Currently, the only component that can be overridden is the CredentialManager. A CredentialManager does the storage and retrieval of credentials, for example, user ID and password. When credentials are used in a profile, it is the CredentialManager that accesses the credentials.

Imperative's default CredentialManager stores credentials in plain text. This makes for a simplified installation of Imperative and of its host CLI application. It also makes it easier to test a proof-of-concept application using easily confirmable credential values. However, storing credentials in plain text is inadequate for a production caliber application. A plug-in can provide a CredentialManager that stores encrypted credentials and can replace Imperative's default CredentialManager.

To override the default CredentialManager with a plug-in, perform the following steps.

1. A plug-in provides a TypeScript module that adheres to the following guidelines:

    * It provides a class that extends Imperative's [AbstractCredentialManager](https://github.com/zowe/imperative/tree/master/packages/security/src/abstract/AbstractCredentialManager.ts).

    * Details can be found in the link above, but as an overview, your class will implement the following methods.

        * **Initialize:** An optional method to perform initialization after the class is constructed.
        * **Save:** Save credentials for an account managed by the credential manager.
        * **Load:** Load credentials for an account managed by the credential manager.
        * **Delete:** Delete credentials for an account managed by the credential manager.

    Within these methods, the plug-in implements a means to securely encrypt, and decrypt credentials. The plug-in also devises a scheme for identifying which credentials are being accessed and where the credentials are stored. None of these decisions are dictated by Imperative. The plug-in can implement any scheme that meets the requirements of your organization.

2. Within the `overrides.CredentialManager` property of your plug-in's Imperative configuration, specify the location of the module that implements your CredentialManager override class.

    * Snippet of a plug-in's imperative configuration
    ```javascript
        {
           ...,
            "overrides": {
                "CredentialManager": "./overrides/CredentialManager.override"
            },
           ...
        }
    ```

    * The string value of the `overrides.CredentialManager` property can be  either a relative path or an absolute path, which enables the use of `__dirname`.

        If you specify a relative path, it must be relative to your plug-in's 'require' entry point. For the example above,
        - Assume that `/YourProject` is the root of your project
        - `/YourProject/lib/index.js` is the compiled entry point of your project.
        - `/YourProject/lib/overrides/CredentialManager.override.js` is the compiled location of the CredentialManager implemented by the plug-in.

3. Specify the name of the plug-in that Imperative should use as its CredentialManager.

   The existence of a plug-in that contains an override is insufficient for Imperative to know whether the plug-in should become the CredentialManager override for your system. For example, you might want to use Imperative's default CredentialManager. Alternatively, you might have installed multiple plug-ins that can override Imperative's default CredentialManager.

   You define the plug-in that should become the CredentialManager by specifying the name of the plug-in in a settings file that is named `$<envVariablePrefix>_CLI_HOME/settings/imperative.json`.

   The settings file currently contains only an `overrides` property, which currently contains only a `CredentialManager` property. The value of the `CredentialManager` property is the name of the plug-in that you want to use as the CredentialManager on your system.

```javascript
    {
        "overrides": {
            "CredentialManager": "@brightside/zowe-cli-sample-plugin"
        },
    }
```

When the value of the `overrides.CredentialManager` property in `$<envVariablePrefix>_CLI_HOME/settings/imperative.json` is `false`, Imperative's default Credential Manager is used.

Despite their similar names, the `overrides.CredentialManager` property in `$<envVariablePrefix>_CLI_HOME/settings/imperative.json` is different from the property in the plug-in's Imperative configuration.


| Configuration Object                          | Property                        | Meaning                                                             |
| --------------------------------------------- | ------------------------------- | ------------------------------------------------------------------- |
| Plug-in's Imperative <br>configuration object | overrides.<br>CredentialManager | Path to a program that implements a CredentialManager               |
| $\<envVariablePrefix\>_CLI_HOME/settings/ <br>imperative.json  | same property                   | Name of the plug-in whose CredentialManager should be used on this system |

When Imperative encounters an error while trying to override the default CredentialManager with one from a plug-in, Imperative instead uses a special `InvalidCredentialManager`. The `InvalidCredentialManager` purposely fails and displays an error on the console each time the application attempts to access secured credentials, until you reconfigure `$<envVariablePrefix>_CLI_HOME/settings/imperative.json`.