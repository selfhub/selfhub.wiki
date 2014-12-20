### Creating a Storage Account in Portal:

Storage -> Create A Storage Account ->
* URL: whatever
* Location: West US
* Replication: Locally Redundant is the [cheapest](http://azure.microsoft.com/en-us/pricing/details/storage/)

Move on to other things while Azure spends several minutes creating the storage account

### Switching Accounts:
```
azure account clear
rm -rf ~/.azure
azure account download
azure account import path/to/file.publishsettings
```

### Create site:
```
azure site create $SITE_NAME
```
Choose "West US" for the location (5)

### Set up continuous deployment
1. Click on the website name in Azure Portal
1. Click "Set up deployment from source control"
1. Choose "GitHub", click arrow
1. Choose repo (selfhub/selfhub) and branch (develop)

### Stream site log
```
azure site log tail $SITE_NAME
```

### Find storage keys
* Choose "Storage" from sidebar
* Click to select storage account
* Click "Manage Access Keys"

### Set Environment Variables
```
azure site config add $VAR="value" $SITE_NAME
```