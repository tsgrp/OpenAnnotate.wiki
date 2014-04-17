When installing and setting up OpenAnnotate, it's important to understand how configuration settings work.

### Spring Properties Files
Spring loads properties files into the system in a specific order to allow overriding.  Properties are loaded in the following order (last wins):

1. *-defaults.properties
2. project-placeholders.properties
3. override-placeholders.properties

Therefore, if you you want to override a property in one of the defaults, you should place the overridden value in one of the two higher level properties files.  Technically, it doesn't matter which, as long as the final value is correct for your system.  However, TSG uses the following strategy:

- use project-placeholders.properties for values that do not change between environments (ex: DEV, QA, PROD).
- use override-placeholders.properties for values that will change between environments.
