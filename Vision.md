# Azure devops plugin

## Alt 1: Dashboard plugin
Visa Change failure rate som historisk graf över x sprintar

Behöver veta normala releaser, hotfixar samt rollbacks per sprint

### Hur hittar vi releaser?
- Taggar på commits?
- Taggar på build runs?
  - Man väljer Environment på sin dashboard item.
  - Environment är kopplad till job. Job är kopplade till build körningar som kan ha taggar. Datum finns på jobbet.
  - Versionsschema kan vara hårdkodat från start men konfigurerbart sen.

https://learn.microsoft.com/en-us/azure/devops/extend/publish/overview?view=azure-devops&viewFallbackFrom=vsts
https://learn.microsoft.com/en-us/azure/devops/extend/develop/add-chart?toc=%2Fazure%2Fdevops%2Fmarketplace-extensibility%2Ftoc.json&view=azure-devops
https://github.com/Microsoft/azure-devops-extension-sdk
https://github.com/Microsoft/azure-devops-extension-sample
https://learn.microsoft.com/en-us/javascript/api/azure-devops-extension-sdk/#azure-devops-extension-sdk-register

## Alt 2: Daily plugin (vy)