# Continuous Monitoring: Flow and Logic Apps

## Contents

1. Summary
2. Overview of Power Automate
   1. Power Automate and the Power Platform
3. Monitoring Power Automate Runs
   1. Portal
   2. PowerShell
   3. Dynamics 365 Web API
4. Adding Application Performance Monitoring to Power Automate
   1. Adding a custom Correlation Id
   2. Utilizing a system provided Correlation Id
   3. Sending an event to Application Insights
5. Overview of Logic Apps
6. Monitoring Logic Apps
7. Conclusion

## Summary

The goal of this article is to describe how to implement a monitoring strategy for both Power Automate and the Logic App services. We will explore how to monitor maker modifications such as creating and updating Power Automate flows and connectors. We will then look into how to add Application Insights into Power Automate. From there we move into Azure Logic Applications and how to monitor with Azure Monitor, previously known as Log Analytics.

## Overview of Power Automate

Power Automate, previously known as Microsoft Flow, is a citizen developer platform allowing for connecting and integration dispersed systems. Featuring a graphical user interface and features such as Power Automate Checker (nee Flow Checker), the Power Automate platform is designed from the ground up as a all up solution for citizen developers.

### Power Automate and the Power Platform

Power Automate is part of and integral to the Power Platform suite. It can be used to connect and perform actions across PowerApps and Power Virtual Agents. For PowerApps Model Driven Apps, Power Automate flows are native to the platform and provide citizen developers and administrators to not only reference Power Automate from the platform UI but to migrate and deploy customizations via solutions.

Creating what is called solution aware Power Automate flows is key to not only continuous delivery but also continuous monitoring. Solution aware Power Automate flows leverage the Common Data Service (CDS) and with that can provide valuable insights. The PowerApps Portal can be leveraged to show analytics while the PowerShell cmdlets can show runs across an environment and not scoped to an individual user.

## Monitoring Power Automate Runs

As detailed in the document "PowerApps Admin White Paper": https://aka.ms/powerappsadminwhitepaper there are two ways currently to monitor Power Automate usage, the PowerApps Portal and programmatically with PowerShell. Evaluating need you may leverage one or both to review usage at a high level down to individual runs.

### The PowerApps Portal

The PowerApps Admin Portal offers administrators the ability to review Analytics for Power Apps, Power Automate and the Common Data Service. For Power Automate analytics include Runs, Usage, Created Flows, Flows with Errors, Shared Flows and Connectors that happened within a user defined interval. This data is refreshed periodically throughout the day and the refresh date can be found within the analytics pane.

Connectors analytics include how many connectors were used by a flow run, how many calls were made to a connector, connector usage across flows and flows that use connectors.

Errors show error types and errors across flows. 

![](C:\Users\alyousse\Desktop\PowerAutomate\PowerPlatform Admin Portal - Usage Tab.JPG)

### The Power Automate PowerShell Cmdlets

**<u>Get-FlowEnvironment</u>** - This allows an administrator to get an environment or list of environments based on specified criteria such as the default environment, environment name or a filter. This will return the environment name, the display name and other properties.

**<u>Get-AdminFlow</u>** - Using the environment an administrator can search for existing flows. This will prove helpful to get the flow name and definition of the flow and other properties.

![](C:\Users\alyousse\AppData\Roaming\Typora\typora-user-images\image-20191216161314775.png)

**<u>Get-FlowRun</u>** - This can show the individual run of a specific flow including the status, the start and end times, a correlationId and trigger information.

![](C:\Users\alyousse\Desktop\PowerAutomate\PowerAutomate-PowerShell-Get-Flow.JPG)

### The Power Automate Web API

https://docs.microsoft.com/en-us/power-automate/web-api#list-flows

This allows an administrator to list flows, update flows, see what flows are shared with others and import and export flows with solutions. Use this as you would the Dynamics 365 API meaning utilize the security model for authentication and authorization and standard operations for CRUD and Import/Export actions.

## Adding Application Performance Monitoring to Power Automate

### Adding a custom Correlation Id

<img src="C:\Users\alyousse\Desktop\PowerAutomate\PowerAutomate-Triggers-HTTP.JPG" alt="PowerAutomate-Triggers-HTTP" style="zoom:50%;" />

Custom Tracking Id

### Utilizing a system provided Correlation Id

### Sending an event to Application Insights

