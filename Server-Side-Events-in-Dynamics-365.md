## Overview:
Dynamics 365 provides the ability to inject business logic into most actions performed by users of the platform. Customizers can configure this logic to fire before or after committing to the database and/or during validation of attribute requirement and depending on this configuration this logic can be executed in various approaches using core platform resources or extending out to the cloud.

## Typical questions that are asked from this perspective may include: 
* How long did my plugin take to run? 
* If I'm making a call to an external API how I can determine if there is an issue with my integration? 
* Has the integration impacted expected performance? 
* How can log server side events without impacting my organization's database size?

## The case for Application Insights
Application Insights provides a data store for events and metrics we can collect from server side events. One of the challenges we are presented is the restriction to run this code in isolation mode. Unfortunately assemblies that require full trust are not allowed in this mode.

## Custom Actions
Custom actions run in step 30 of the plugin execution pipeline and as such can have plugin steps registered in the PreValidation, PreOperation and PostOperation events. Using the plugin code in the repo you can capture context information and send to Application Insights as you would any other plugin step.