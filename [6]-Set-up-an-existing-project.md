## Introduction

This section provides a the required steps to set up an existing project to work with this new environment.

## Prerequisites

- `dockgento` installed
- DB dump of project
- Source code of project
- app/etc/env.php file of project
- media/ folder of project (optional)

## For development

Suppose project is located inside www/ folder

Configures .dockgento_profile
Executes dockgento init developer
Update app/etc/env.php with DB credentials. It is required to update credentials because it is the minimum setting required by Magento to execute bin/magento commands used in the setup script.
Executes dockgento mage-setup