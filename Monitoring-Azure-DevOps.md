# Monitoring Data and Events with Azure DevOps REST API

## Overview

Placeholder

## Sources

Azure DevOps REST API

​	Work Items

​	Pipelines

​	Source Control

​	Artifacts

​	Testing

Pipeline Tasks

​	Azure Service Bus

Web Hooks and Notification Settings

## Azure DevOps REST API

### Choosing between the SDK and invoking the endpoint directly

To connect to the Azure DevOps REST API an administrator can use [HTTP requests](https://docs.microsoft.com/en-us/rest/api/azure/devops/?view=azure-devops-rest-5.1) directly or the [client library (SDK)](https://docs.microsoft.com/en-us/rest/api/azure/devops/?view=azure-devops-rest-5.1#client-libraries). 

To work with the SDK you can leverage SOAP or REST requests, its recommended to use [the RESTful libraries](https://docs.microsoft.com/en-us/azure/devops/integrate/concepts/dotnet-client-libraries?view=azure-devops). The SDK will help simplify your code and works across multiple frameworks include .NET, Node.js and Python. A [reference to the Azure DevOps Dot Net Sample code](https://github.com/microsoft/azure-devops-dotnet-samples) can be found on GitHub.

If you choose to not take on the dependency of the SDK the REST API can still be used and invoked. The decision here is how you plan to utilize your REST API solution and which solution fits best.

### Authenticating with a Personal Access Token or SSH

Personal Access Token are alternative passwords that allow DevOps administrators to issue temporary access to trusted applications that wish to work with the REST API. To setup a PAT, please review [this article](https://docs.microsoft.com/en-us/azure/devops/organizations/accounts/use-personal-access-tokens-to-authenticate?view=azure-devops&tabs=preview-page).

![](https://docs.microsoft.com/en-us/azure/devops/repos/git/_shared/_img/my-profile-team-services-preview.png?view=azure-devops)

For a detailed description of how to choose the right authentication mechanism, please go [here](https://docs.microsoft.com/en-us/azure/devops/integrate/get-started/authentication/authentication-guidance?view=azure-devops).

If you are working with a Linux container or environment continue using the SSH Keys.

### Components of a REST Request

#### The URL and API Versions

```
VERB https://dev.azure.com/{organization}/_apis[/{area}]/{resource}?api-version={version}
```

You should leverage API Versioning when working with REST APIs to avoid breaking changes. Azure DevOps REST API offers backwards compatibility with this approach. Below are some of the versions you can use:

- `api-version=1.0`
- `api-version=1.2-preview`
- `api-version=2.0-preview.1`

API Versioning Reference is located [here](https://docs.microsoft.com/en-us/rest/api/azure/devops/?view=azure-devops-rest-5.1#api-and-tfs-version-mapping).

#### Request Header and Body

A HTTP verb (GET, POST, PUT, etc) can be used and most of the time a bearer token will be needed as well that will be passed in with an Authorization header. Please reference the "Authenticating with a Personal Access Token or SSH" area to learn how to generate this token. MIME encoding maybe needed (i.e. application/json) and can be added with the content-type header.

#### Sample Request and Response

Below is an example using PowerShell to list projects in the D365PFECRM organization:

Request:

```
GET https://dev.azure.com/D365PFECRM/_apis/projects?api-version=5.0 HTTP/1.1
authorization: Basic ***sanitizied***
User-Agent: Mozilla/5.0 (Windows NT; Windows NT 10.0; en-US) WindowsPowerShell/5.1.18362.145
Content-Type: application/json
Host: dev.azure.com

```

Response:

```
{
  "count": 1,
  "value": [
    {
      "id": "3857b16c-957a-4221-884c-7974a1d06dae",
      "name": "PFE Sample Code",
      "url": "https://dev.azure.com/D365PFECRM/_apis/projects/3857b16c-957a-4221-884c-7974a1d06dae",
      "state": "wellFormed",
      "revision": 19,
      "visibility": "public",
      "lastUpdateTime": "2019-11-04T15:38:16.723Z"
    }
  ]
}
```



### Common Operations

Builds

Get Build Logs

[Get Build Statuses](https://docs.microsoft.com/en-us/rest/api/azure/devops/build/status/get?view=azure-devops-rest-5.1)

Get Build Changes

Get Changes Between Builds

[Get Build Report](https://docs.microsoft.com/en-us/rest/api/azure/devops/build/report/get?view=azure-devops-rest-5.1)

Get Build Definitions

[Get Build Definition Metrics](https://docs.microsoft.com/en-us/rest/api/azure/devops/build/metrics/get%20definition%20metrics?view=azure-devops-rest-5.1)

Code

[Fetch Code Search Results](https://docs.microsoft.com/en-us/rest/api/azure/devops/build/status/get?view=azure-devops-rest-5.1)

## Work Item Monitoring

## Release Pipelines
### Quality Gates
https://docs.microsoft.com/en-us/azure/devops/pipelines/release/approvals/gates?view=azure-devops&viewFallbackFrom=vsts


## Tests