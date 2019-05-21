## Summary:
Application Insights telemetry can be pushed via a small snippet of code which can help provide log and diagnostics information to help troubleshoot. Utilizing Application Insights customizations can be digested and ultimately consumes to determined where tuning can be applied.

## What's in a Web Resource?
Web resources consist of client side customizations typically in the form of HTML or JavaScript.
Relating to Application Insights we can add functionality to these files to send data to the Application Insights data store.

## Adding functionality to HTML and JavaScript web resources
To add functionality refer to [Sample Code from Docs](https://docs.microsoft.com/en-us/azure/azure-monitor/app/sample-mscrm) for how to install.

## Additional Considerations
When using the sample code be mindful that the page view numbers you send to Application Insights do not represent the Dynamics form load. Dynamics does not render the same way as a typically web page so accuracy from the Application Insights page view call from the sample code.

References:
[Sample Code from Docs](https://docs.microsoft.com/en-us/azure/azure-monitor/app/sample-mscrm)