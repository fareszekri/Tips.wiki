1. Navigate to Azure Resource Graph Explorer

![](https://dev.azure.com/farez/192de6e9-27ec-4984-9081-aae7653e831f/_apis/git/repositories/cfc12300-b3dd-43c8-b133-20a0f9d61c7c/Items?path=%2F.attachments%2Fimage-ce8d4f42-dca2-487f-b665-fa4723128f4c.png&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)

2. In subscriptions drop box select All subscriptions :

![](https://dev.azure.com/farez/192de6e9-27ec-4984-9081-aae7653e831f/_apis/git/repositories/cfc12300-b3dd-43c8-b133-20a0f9d61c7c/Items?path=%2F.attachments%2Fimage-ecb08e27-fbc1-4ba9-8c36-2340c43d7b3b.png&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)

3. In the query paste the below : 
```
resources
| where properties['storageProfile']['imageReference']['publisher'] == "Canonical"
| summarize count() by tostring(properties.storageProfile.imageReference.sku) 
| order by count_
``` 
4. Run the query then in the results pane select the chart type desired

![](https://dev.azure.com/farez/192de6e9-27ec-4984-9081-aae7653e831f/_apis/git/repositories/cfc12300-b3dd-43c8-b133-20a0f9d61c7c/Items?path=%2F.attachments%2Fimage-4dadafbd-8310-43b8-9d3f-4c1e5321213b.png&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)

![](https://dev.azure.com/farez/192de6e9-27ec-4984-9081-aae7653e831f/_apis/git/repositories/cfc12300-b3dd-43c8-b133-20a0f9d61c7c/Items?path=%2F.attachments%2Fimage-b589d34c-123d-41e1-bae2-23f2c88cbada.png&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)



// Find the subscriptions containing Ubuntu Server 16.04 (non-Pro) 
// virtual machines by subscription
// Click the "Run query" command above to execute the query and see results, together with how many 16.04 machines are in each subscription.
resources
| where tolower(properties['storageProfile']['imageReference']['publisher']) == "canonical" and (properties['storageProfile']['imageReference']['sku'] == "16.04-LTS" or properties['storageProfile']['imageReference']['sku'] == "16_04-lts-gen2")
| summarize count() by subscriptionId
| order by count_

That's all folks !
