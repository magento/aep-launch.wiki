## Goal
Keeping extension modules in a repository with the whole Magento project creates additional challenges to support and maintain the codebase. It has to be continuously synchronized with the Magento core and all of the commits must be monitored, to make sure that none of the core components are affected at any time.

To combat these kind of issues, the new approach has been developed and documented in the Architecture repository [[link]](https://github.com/magento/architecture/blob/master/design-documents/mde-project-structure.md). Described technique allows to keep extension code separately, in a form of Composer metapackage containing a set of modules. This allows for simple installation and development in a local environment both for Git-based and Composer-based Magento deployments.

⚠️ Document describes set-up only for development purposes.

## Composer based installation flow
1. Magento project is created with composer. [[Guide]](https://devdocs.magento.com/guides/v2.3/release-notes/2.3.0-install.html)

## Git based installation flow
1. [Magento git repository](https://github.com/magento/magento2) is cloned and `2.3-develop` branch is checked out.

## Installing aep-launch on top
2. [`aep-launch`](git@github.com:magento/aep-launch.git) repository is git cloned into the root of the installation.
3. Composer setting for the project are updated to allow a better development workflow:
    * `minimum-stability` for packages is updated to `dev` value. This allows to install unfinished modules:

            composer config minimum-stability dev
    * Local package sources are configured, to let Composer know where to find the modules. Following two commands will configure the code, cloned with git in step 2, to be treated as a package and symlinked to the `vendor` directory:

            composer config repositories.meta path "./*"
            composer config repositories.modules path "./*/*"
    * `aep-launch` package is installed as a set of Magento modules:

            composer require adobe/aep-launch

✅ At this point, all of the `aep-launch` modules are symlinked to `vendor` directory, which allows both: running Magento installation with additional modules and development using the git workflow.

After installing, you need to create an integration and configure the Adobe Experience Platform extension. See the [Setting up the Adobe Experience Platform Magento Extension](https://github.com/magento/aep-launch/wiki/Prepare-for-integration.html) guide.
