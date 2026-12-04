---
title: Azure Connectors SDK for .NET
description: Use the Azure Connectors SDK for .NET to call managed connector actions through Connector Namespace from Azure Functions and other .NET apps.
keywords: Azure, dotnet, SDK, API, Azure.Connectors.Sdk, connector-namespace
ms.date: 12/02/2026
ms.topic: reference
ms.devlang: dotnet
ms.service: connector-namespace
---
# Azure Connectors SDK for .NET

The Azure Connectors SDK provides strongly typed .NET clients for [Azure managed connectors](/connectors/connector-reference/), such as Office 365 Outlook, SharePoint Online, Microsoft Teams, and many more. Use it to call connector actions through [Connector Namespace](/azure/connector-namespace/connector-namespace-overview) directly from Azure Functions and other .NET apps, without running a workflow.

Key links:

- [Source code](https://github.com/Azure/Connectors-NET-SDK)
- [Package (NuGet)](https://www.nuget.org/packages/Azure.Connectors.Sdk)
- [API reference documentation](/dotnet/api/azure.connectors.sdk)
- [Azure Functions .NET samples](https://github.com/Azure-Samples/functions-connectors-net)

## Getting started

### Prerequisites

- [.NET 8](https://dotnet.microsoft.com/download) or later
- An Azure subscription and a connector namespace with a connection. For more information, see [Create reusable connections for connector namespaces](/azure/connector-namespace/create-connector-namespace-connection).

### Install the package

Install the Azure Connectors SDK and the Azure Identity library with [NuGet](https://www.nuget.org/packages/Azure.Connectors.Sdk):

```dotnetcli
dotnet add package Azure.Connectors.Sdk
dotnet add package Azure.Identity
```

## Key concepts

- **Connector clients**, such as `Office365Client`, expose typed async methods for each connector action. Each connector has its own namespace, such as `Azure.Connectors.Sdk.Office365`, with request and response models in a `.Models` namespace.
- **Connection runtime URL**: Each client is created with the runtime URL of a connector connection.
- **Authentication**: Clients accept any Azure.Core `TokenCredential`, such as `ManagedIdentityCredential` or `AzureCliCredential` from the [Azure Identity library](/dotnet/api/overview/azure/identity-readme). If you don't pass a credential, the client uses a system-assigned managed identity.
- **Options**: Use `ConnectorClientOptions` to configure retries and timeouts.
- **Errors**: Failed connector operations throw `ConnectorException`, which includes the connector name, operation, status code, and response body.

## Example

Send an email with the Office 365 Outlook connector:

```csharp
using System;
using Azure.Connectors.Sdk.Office365;
using Azure.Connectors.Sdk.Office365.Models;
using Azure.Identity;

using var client = new Office365Client(
    new Uri("<connection-runtime-url>"),
    new ManagedIdentityCredential(ManagedIdentityId.SystemAssigned));

await client.SendEmailAsync(new SendEmailInput
{
    To = "recipient@example.com",
    Subject = "Hello from Azure Connectors",
    Body = "<p>Sent with the Azure Connectors SDK.</p>",
});
```

## Next steps

- [What is Connector Namespace?](/azure/connector-namespace/connector-namespace-overview)
- [Use managed connectors in Azure Functions](/azure/azure-functions/functions-connectors-overview)
- [Package README](https://github.com/Azure/Connectors-NET-SDK#readme) for code generation, authentication options, retry configuration, triggers, and the list of validated connectors
