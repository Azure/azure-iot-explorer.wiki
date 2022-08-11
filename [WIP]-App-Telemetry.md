https://msit.powerbi.com/links/qQl2HXcYh7?ctid=72f988bf-86f1-41af-91ab-2d7cd011db47&pbi_source=linkShare

## Goal
Collect telemetry data on how Azure IoT Explorer is used to make data-driven decisions about future work items.

## Implementation
**Power BI Dashboard**  
https://msit.powerbi.com/links/qQl2HXcYh7?ctid=72f988bf-86f1-41af-91ab-2d7cd011db47&pbi_source=linkShare

**iotExplorerInsights**: Azure Application Insights resource for collecting telemetry data
https://ms.portal.azure.com/#@microsoft.onmicrosoft.com/resource/subscriptions/a386d5ea-ea90-441a-8263-d816368c84a1/resourceGroups/manasi/providers/microsoft.insights/components/iotExplorerInsights/overview

**iotExplorerInsights_DEV**: Azure Application Insights resource for separating telemetry data logged in a development environment  
** use this when testing new telemetry logging  
https://ms.portal.azure.com/#@microsoft.onmicrosoft.com/resource/subscriptions/a386d5ea-ea90-441a-8263-d816368c84a1/resourceGroups/manasi/providers/microsoft.insights/components/iotExplorerInsights_DEV/overview

**iotExplorerWorkspace**: Common Azure Log Analytics workspace that the two Application Insights feed into
https://ms.portal.azure.com/#@microsoft.onmicrosoft.com/resource/subscriptions/a386d5ea-ea90-441a-8263-d816368c84a1/resourceGroups/manasi/providers/Microsoft.OperationalInsights/workspaces/iotExplorerWorkspace/Overview

### Adding Telemetry
* Add logging code using [@microsoft/applicationinsights-web](https://github.com/microsoft/ApplicationInsights-JS) as reference
  *  Relevant files: [appInsightsClient.ts](https://github.com/Azure/azure-iot-explorer/blob/main/src/app/shared/appTelemetry/appInsightsClient.ts), [telemetry.ts](https://github.com/Azure/azure-iot-explorer/blob/main/src/app/constants/telemetry.ts)
* Verify your events are getting logged in [iotExplorerInsights_DEV](https://ms.portal.azure.com/#@microsoft.onmicrosoft.com/resource/subscriptions/a386d5ea-ea90-441a-8263-d816368c84a1/resourceGroups/manasi/providers/microsoft.insights/components/iotExplorerInsights_DEV/overview) in the Transaction Search tab
* Export data to the dashboard using this guide https://docs.microsoft.com/en-us/azure/azure-monitor/app/export-power-bi
* Create any visualization(s) necessary

Once your code is released:
* Modify the dashboard query to pull from iotExplorerInsights instead of iotExplorerInsights_DEV
  * In the Azure portal, change the query scope and re-export the query using https://docs.microsoft.com/en-us/azure/azure-monitor/app/export-power-bi
* Republish the dashboard

## How Current Data is Collected
- Daily users
- Views per page
- Page view duration
- User actions
- Download data
- Runtime exceptions
- Internal vs external users
- Percent not clicking the update banner
- FetchDevices() server call data
