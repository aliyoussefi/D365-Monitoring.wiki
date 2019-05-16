## Azure Service Bus
[Azure Service Bus metrics in Azure Monitor](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-metrics-azure-monitor)

[Service Bus diagnostic logs](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-diagnostic-logs)

**Definition of Operation Log Schema:**
Name - Description

ActivityId - Internal ID, used for tracking

EventName - Operation name

resourceId - Azure Resource Manager resource ID

SubscriptionId - Subscription ID

EventTimeString - Operation time

EventProperties - Operation properties

Status - Operation status

Caller - Caller of operation (Azure portal or management client)

category - OperationalLogs

## Azure Functions
[Monitor Azure Functions](https://docs.microsoft.com/en-us/azure/azure-functions/functions-monitoring)

## Azure Event Hubs
[Azure Event Hubs metrics in Azure Monitor](https://docs.microsoft.com/en-us/azure/event-hubs/event-hubs-metrics-azure-monitor)

[Set up diagnostic logs for an Azure event hub](https://docs.microsoft.com/en-us/azure/event-hubs/event-hubs-diagnostic-logs)

Using metrics in Azure Monitor is currently free. However, if you use additional solutions that ingest metrics data, you may be billed by these solutions. For example, you are billed by Azure Storage if you archive metrics data to an Azure Storage account. You are also billed by Azure if you stream metrics data to Azure Monitor logs for advanced analysis.

_**All metrics values are sent to Azure Monitor every minute. The time granularity defines the time interval for which metrics values are presented. The supported time interval for all Event Hubs metrics is 1 minute.**_

You can view two types of logs for Azure Event Hubs:

**Activity logs**: These logs have information about operations performed on a job. The logs are always enabled.

**Diagnostic logs**: You can configure diagnostic logs for a richer view of everything that happens with a job. Diagnostic logs cover activities from the time the job is created until the job is deleted, including updates and activities that occur while the job is running.


## Azure Plugin Listeners
[Monitoring usage and performance in Classic Windows Desktop apps](https://docs.microsoft.com/en-us/azure/azure-monitor/app/windows-desktop)


## Application Insights Pricing
[Monitor Pricing](https://azure.microsoft.com/en-us/pricing/details/monitor/)