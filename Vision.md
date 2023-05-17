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


## Alt 2: Daily plugin (vy)