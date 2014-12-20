Creating a Storage Account in Portal:

Storage -> Create A Storage Account ->
URL: whatever
Location: West US
Replication: Locally Redundant is the [cheapest](http://azure.microsoft.com/en-us/pricing/details/storage/)

Move on to other things while Azure spends several minutes creating the storage account

Switching Accounts:
azure account clear
rm -rf ~/.azure
azure account download
azure account import path/to/file