CLIs built using Imperative sometimes require sensitive information to perform their functions. For example, a CLI may require an API key to interact with a remote service. You can instruct imperative to securely store sensitive profile fields.

## Marking a Profile Field as `secure`
Profile fields can be marked with `secure:true` on the `IProfileProperty` definition in the profile schema to indicate to the active credential manager that this field should be secured.

**Example Profile Property Snippet:**

```
password: {
    type: "string",
    secure: true,
    optionDefinition: {
        name: "password",
        aliases: ["p"],
        description: "Your password",
        type: "string",
        implies: ["user"],
    },
}
```

## Default Secure Behavior
Profiles fields will be stored in plain text unless one of the following is true:
- Keytar is present in your CLIs dependencies
- You supply your own [credential manager override](https://github.com/zowe/imperative/wiki/Overriding-the-Default-Credential-Manager-with-a-Plugin)
- You have a plugin installed that provides a custom [credential manager override](https://github.com/zowe/imperative/wiki/Overriding-the-Default-Credential-Manager-with-a-Plugin)

See [Including Keytar](#including-keytar) section for details on using Keytar.

## Including Keytar
If you include the npm package [node-keytar](https://github.com/atom/node-keytar) in your CLIs package.json dependencies, and no [credential manager override](https://github.com/zowe/imperative/wiki/Overriding-the-Default-Credential-Manager-with-a-Plugin) is present, imperative will interface with Keytar to store any profile fields marked `secure: true` on the `IProfileProperty` definition.

For more information on Keytar, see [node-keytar](https://github.com/atom/node-keytar).

### Keytar Considerations
#### Windows
When installing Keytar via npm, `node-gyp` is used to build the binary on the users machine. This means that Windows users need [windows-build-tools](https://www.npmjs.com/package/windows-build-tools) (or equivalent build tools). 

#### Linux 
Linux users must provide additional configuration with the `libsecret` Node module before keytar can function with the framework. When you use Linux, issue one of the following commands to install `libsecret`:

- Debian/Ubuntu:
    
    `sudo apt-get install libsecret-1-dev`
- Red Hat-based:
    
    `sudo yum install libsecret-devel`
- Arch Linux:
    
    `sudo pacman -S libsecret`



## Implementing custom credential managers
Base CLIs and plugins can override the default credential manager. See [Overriding the Default Credential Manager with a Plugin](https://github.com/zowe/imperative/wiki/Overriding-the-Default-Credential-Manager-with-a-Plugin).
