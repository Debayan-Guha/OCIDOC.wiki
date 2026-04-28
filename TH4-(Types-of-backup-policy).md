***Backups in OCI can be both automatic and manual. <br> Backup policies (Gold, Silver, Bronze) handle scheduled automatic backups, 
while manual backups are taken on demand for specific situations like before deployments or changes.***

# Policies

| Policy  | Frequency Included                         | Suitable For                         |
|--------|--------------------------------------------|--------------------------------------|
| Gold   | Daily, Weekly, Monthly, Yearly             | Critical production environments     |
| Silver | Weekly, Monthly, Yearly                    | Business applications                |
| Bronze | Monthly, Yearly                            | Test environments / compliance archives |