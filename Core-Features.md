The Imperative CLI Framework contains the following capabilities:
* [Standardized command definition and processing infrastructure](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Command-Definition-&-Processing). Imperative CLI Framework features a standardized command definition structure and a standardized approach to defining and implementing handlers. Imperative CLI Framework uses standardized command responses, such as standard messages and [JSON response formats](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/JSON-Responses). The framework also:
  * Contains an advanced mechanism for validating syntax.
  * Lets you [generate help content automatically](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Auto-Generated-Help).
  * Supports the capability to programmatically process compound command handler statements.
  * Contains helper utilities. For example, read from STDIN before invoking handlers.
* Imperative CLI Framework lets you create [user profiles](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/User-Profiles) during the configuration process. This capability includes a profile validation infrastructure.
* The framework features a secure credential store, which helps you manage user profiles.
* The framework contains a flexible extension framework that lets users [add custom plugins](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Plugins) to a CLI.
* The framework lets you generate CLI reference markdown automatically.
* And the framework features the following utilities:
  * [Progress bars](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Progress-Bars)
  * [Logging](https://github-isl-01.ca.com/brightside/imperative-cli/wiki/Logging) and error handling capabilities
  * Ability to generate tables, Pretty json files, and to flag commands and command groups as experimental (not tested).