Log Analytics Reference:
https://github.com/uglide/azure-content/blob/master/articles/log-analytics/log-analytics-azure-storage.md

## Overview:
Monitoring your Dynamics 365 organization can provide administrators and developers deep insights into the current state of the application, positive/negative trends and the ability to stay proactive on particular high value events.
Microsoft Azure offers many solutions to monitor, each with varying abilities and considerations including scale, cost, retention, etc.

## Application Insights:
Application Insights allows developers to write messages to a workspace designed to provide the ability to store, query and perform actions on messages. It has a REST API that allows developers to surface events from client side web resources, server side plugins and workflows (in sandbox mode) as well as connected resources such as Azure Functions. It can also work with existing .NET or custom applications you may have that connect or communicate with Dynamics 365.

## Log Analytics:
Log Analytics is the successor to OMS workspace and allows data readers to go to a centralized area for data querying. It has the ability to read from blob storage and event hub making it suitable for pretty much any workload. It has the ability, using the app function, to read data directly from Application Insights as well.
Reference: [Using the App Expression](https://docs.microsoft.com/en-us/azure/azure-monitor/log-query/app-expression)

## Dynamics 365:
I would suggest implementing Application Insights as my preferred choice for event tracking. Application Insights provides out of the box excellent exception formatting, user information and device information. While some of this maybe available for Log Analytics I find that Application Insights seems to be the clear choice for client and server side events as well as monitoring application (.NET, Java, etc.) that may utilize the SDK or WebAPI.

## Connected Resources
This is where the decision gets a bit harder but from my experience Log Analytics is my preferred choice for system type event and logs. So connected resources such as Azure SQL Database (Data Export Service), Azure Data Factory, Azure Service Bus, Azure Event Hub, Azure Kubernetes, etc. are logical choices to use Log Analytics. The one specific area where you may choose to evaluate continued usage of Application Insights is Azure Functions or listeners/subscribers for Azure Service Bus messages and topics. 

