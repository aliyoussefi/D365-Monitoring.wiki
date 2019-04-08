Log Analytics Reference:
https://github.com/uglide/azure-content/blob/master/articles/log-analytics/log-analytics-azure-storage.md

## Overview:
Monitoring your Dynamics 365 organization can provide administrators and developers deep insights into the current state of the application, positive/negative trends and the ability to stay proactive on particular high value events.
Microsoft Azure offers many solutions to monitor, each with varying abilities and considerations including scale, cost, retention, etc.

## Application Insights:
Application Insights allows developers to write messages to a workspace designed to provide the ability to store, query and perform actions on messages. It has a REST API that allows developers to surface events from client side web resources, server side plugins and workflows (in sandbox mode) as well as connected resources such as Azure Functions. It can also work with existing .NET or custom applications you may have that connect or communicate with Dynamics 365.

## Log Analytics:
Log Analytics is the successor to OMS workspace and allows data readers to go to a centralized area for data querying. It has the ability to read from blob storage and event hub making it suitable for pretty much any workload. It has the ability, using the app function, to read data directly from Application Insights as well.



