## Goal
Keeping extension modules in a repository with the whole Magento project creates additional challenges to support and maintain the codebase. It has to be continuously synchronized with the Magento core and all of the commits must be monitored, to make sure that none of the core components are affected at any time. 

To combat this kind of issues the new approach has been developed and documented in the Architecture repository [[link]](https://github.com/magento/architecture/blob/master/design-documents/mde-project-structure.md). Described technique allows to keep extension code separately, in a form of Composer metapackage containing a set of modules. This allows for simple installation and development in a local environment both for Git-based and Composer-based Magento deployments.

⚠️ Document describes set-up only for development purposes.

## Composer based installation flow
1. Magento `2.3-beta` (at the time of writing) project is created with composer. [[Guide]](https://devdocs.magento.com/guides/v2.3/release-notes/2.3.0-install.html)

## Git based installation flow
1. [Magento git repository](https://github.com/magento/magento2) is cloned and `2.3-develop` branch is checked out. 

## Installing axp-connector on top
2. [`axp-connector`](git@github.com:magento/axp-connector.git) repository is git cloned into the root of the installation.
3. Composer setting for the project are updated to allow a better development workflow:
    * `minimum-stability` for packages is updated to `dev` value. This allows to install unfinished modules: 
    
            composer config minimum-stability dev
    * Local package sources are configured, to let Composer know where to find the modules. Following two commands will configure the code, cloned with git in step 2, to be treated as a package and symlinked to the `vendor` directory:
    
            composer config repositories.meta path ./axp-connector
            composer config repositories.modules path ./axp-connector/*/*
    * `axp-connector` package is installed as a set of Magento modules:

            composer require adobe/axp-connector

✅ At this point, all of the `axp-connector` modules are symlinked to `vendor` directory, which allows both: running Magento installation with additional modules and development using the git workflow.

