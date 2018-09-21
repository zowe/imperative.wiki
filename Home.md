## Welcome to Imperative CLI Framework!

Imperative CLI Framework is a command processing system that enables application developers and systems programmers to quickly build customized command line tools. The framework lets them focus on adding features rather than creating infrastructure. 

Within the imperative repository, we provide you with all the tools that you need to get started with building your own applications and plug-ins.

## Getting started
We provide developer tutorials and a sample plug-in that you can use to get started developing your own CLI plug-ins. See [Develop for Zowe CLI](https://zowe.github.io/docs-site/extender-guides/devTutorials.md) for more information. 

## Core Features
Review the [Core Features](Core-Features) to understand the functionality provided by the framework.

## Contribution Guidelines 
If you want to contribute code to Imperative CLI Framework, see our contribution guidelines posted [here](https://github.com/zowe/zowe-cli/CONTRIBUTING.md).

## npm package requirements
Plug-ins that you build using Imperative CLI Framework must include @types/yargs as a devDependency in the package.json file. The suggested version to use is 8.0.2.

```
package.json content:
{
  "devDependencies": {
    "@types/yargs": "8.0.2"
  }
}
```
