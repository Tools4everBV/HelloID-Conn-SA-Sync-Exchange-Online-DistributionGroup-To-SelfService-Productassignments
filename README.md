> [!IMPORTANT]
> **Best Practice - Run once. If scheduled, maximum once per month**
>
> **Why?**
> This sync processes large volumes (e.g., 1,000 groups with 100 members each = 100,000 assignments) and causes significant system load. It is designed as a **one-time migration** to bring existing permissions into HelloID Service Automation as product assignments.
>
> Ideally you run it once. If permissions are also still assigned manually or via Provisioning, a scheduled run is acceptable, but no more than **once per month**.
>
> If a higher frequency is required for your organization, please contact **Tools4ever Support**. This helps us understand your use case and provide proper guidance.

| :information_source: Information                                                                                                                                                                                                                                                                                                                                                       |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| This repository contains the connector and configuration code only. The implementer is responsible to acquire the connection details such as username, password, certificate, etc. You might even need to sign a contract or agreement with the supplier before implementing this connector. Please contact the client's application manager to coordinate the connector requirements. |
<br />

<p align="center">
  <img src="https://github.com/Tools4everBV/HelloID-Conn-SA-Sync-Exchange-Online-DistributionGroup-To-SelfService-Productassignments/blob/main/Logo.png?raw=true">
</p>

<!-- TABLE OF CONTENTS -->
## Table of Contents
- [Table of Contents](#table-of-contents)
- [Introduction](#introduction)
- [Getting started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Connection settings](#connection-settings)
- [Remarks](#remarks)
- [Getting help](#getting-help)
- [HelloID Docs](#helloid-docs)

## Introduction
By using this connector, you will have the ability to create and remove HelloID SelfService Productassignments based on groupmemberships in your Exchange Online Distribution Groups.

The products will be assigned to a user when they are already a member of the group that the product would make them member of. This way the product can be returned to revoke the groupmembership without having to first request all the products "you already have".

And vice versa for the removing of the productassignments. The products will be returned from a user when they are already no longer a member of the group that the product would make them member of. This way the product can be requested again without having to first return all the products "you already no longer have".

This is intended for scenarios where the groupmemberships are managed by other sources (e.g. manual actions or Provisioning) than the HelloID products to keep this in sync. This groupmembership sync is designed to work in combination with the [Exchange Online Distribution Groups to Products Sync](https://github.com/Tools4everBV/HelloID-Conn-SA-Sync-Exchange-Online-DistributionGroup-To-SelfService-Products).

## Getting started

### Prerequisites
- [ ] Installed and available [Microsoft Exchange Online PowerShell V3 module](https://www.powershellgallery.com/packages/ExchangeOnlineManagement)
- [ ] To manage users, mailboxes and groups, the service account has to have the role "**Exchange Recipient Administrator**" assigned.
- [ ] Required to run **On-Premises** since it is not allowed to import a module with the Cloud Agent.
- [ ] Define the Global variables for your Exchange Environment

### Connection settings

The connection settings are defined in the automation variables [user defined variables](https://docs.helloid.com/hc/en-us/articles/360014169933-How-to-Create-and-Manage-User-Defined-Variables). And the Product configuration can be configured in the script


| Variable name                   | Description                                                                                                                  | Notes                                                                                                                                                                                                                                                               |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $portalBaseUrl                  | HelloID Base Url                                                                                                             | (Default Global Variable)                                                                                                                                                                                                                                           |
| $portalApiKey                   | HelloID Api Key                                                                                                              | (Default Global Variable)                                                                                                                                                                                                                                           |
| $portalApiSecret                | HelloID Api Secret                                                                                                           | (Default Global Variable)                                                                                                                                                                                                                                           |
| $EntraIdOrganization            | The Entra ID Organization yourCompany.onmicrosoft.com                                                                        | Recommended to set as Global Variable                                                                                                                                                                                                                               |
| $EntraIdAppId                   | String value of Entra ID App ID                                                                                              | Recommended to set as Global Variable                                                                                                                                                                                                                               |
| $EntraIdCertificateBase64String | Base64 string of Entra ID App Certificate                                                                                    | Recommended to set as Global Variable                                                                                                                                                                                                                               |
| $EntraIdCertificatePassword     | Password of Entra ID App Certificate                                                                                         | Recommended to set as Global Variable                                                                                                                                                                                                                               |
| $dryRun                         | Boolean. If $true, shows what would happen without making changes                                                            | Default $true. Set to $false to actually grant and revoke productassignments |
| $verboseLogging                 | Boolean. If $true, logs every action                                                                                         | May generate lots of log data |
| $testRun                        | Boolean. If $true, the scope is limited to the products below and every planned change is logged                             | Default $false |
| $testRunProducts                | Array of product SKUs or product names to include in a test run                                                              | When empty, the first $testRunMaxProducts products are used |
| $testRunMaxProducts             | Maximum number of products in a test run when $testRunProducts is empty                                                      | Minimum 1 |
| $grantThreshold                 | Number of productassignments to grant at which the run is blocked                                                            | Default 1000. $null = no limit, 0 = always blocked. With $dryRun = $true a warning is logged instead |
| $revokeThreshold                | Number of productassignments to revoke at which the run is blocked                                                           | Default 500. $null = no limit, 0 = always blocked. With $dryRun = $true a warning is logged instead |
| $onlyEnabledProducts            | Boolean. If $true, only enabled products are in scope                                                                        | Default $true. Productassignments of disabled products are neither granted nor revoked |
| $checkProductActions            | Boolean. If $true, the actions of every product are queried and only products with the action $powerShellActionName are in scope | Default $true. Set to $false to skip the extra API call per product |
| $exchangeGroupsFilter           | String value of search filter of which Exchange Online groups to include                                                     | Optional, when no filter is provided ($exchangeGroupsFilter = $null), all groups will be queried. Reference: https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-distributiongroup?view=exchange-ps#-filter                                  |
| $productSkuPrefix               | String value of prefix filter of which HelloID Self service Products to include                                              | The product SKU is [prefix + Guid of the Distribution Group]. Default "EXOGRP". When no prefix is provided ($productSkuPrefix = $null), all products are queried |
| $powerShellActionName           | String value of name of the PowerShell action that grants the Exchange Online user to the Exchange Online Distribution Group | The default value ("Grant-PermissionToDistributionGroup") is set to match the value from the [Exchange Online Distribution Groups to Products Sync](https://github.com/Tools4everBV/HelloID-Conn-SA-Sync-Exchange-Online-DistributionGroup-To-SelfService-Products) |
| $exoUserCorrelationProperty     | String value of name of the property of Exchange Online users to match to HelloID users                                      | The default value ("userPrincipalName") is set to match the value from the [Exchange Online Distribution Groups to Products Sync](https://github.com/Tools4everBV/HelloID-Conn-SA-Sync-Exchange-Online-DistributionGroup-To-SelfService-Products)                   |
| $helloIDUserCorrelationProperty | String value of name of the property of HelloID users to match to Exchange Online users                                      | The default value ("username")                                                                                                                                                                                                                                      |

## Remarks
- If multiple HelloID users have the same value for the correlation property, only the first one is used. Make sure the correlation value is unique per HelloID user.
- Deleted HelloID users are ignored. Their existing productassignments are no longer matched to a group membership and are revoked.
- Only enabled products are synchronized by default ($onlyEnabledProducts). Productassignments of disabled products are neither granted nor revoked.
- The Productassignments are granted and revoked. Make sure your configuration is correct to avoid unwanted revokes. Start with $dryRun = $true and $testRun = $true
- Products without an existing Distribution Group (based on the Guid in the product SKU), or whose members could not be queried, are skipped, so no productassignments are revoked for them
- Deleted HelloID users and productassignments that have already been returned are ignored
- Only Distribution Group members of type UserMailbox are in scope. The members of a group are queried per group (Exchange Online has no bulk query for this), but only for the groups that are linked to a product in scope
- This groupmembership sync is designed to work in combination with the [Exchange Online Distribution Groups to Products Sync](https://github.com/Tools4everBV/HelloID-Conn-SA-Sync-Exchange-Online-DistributionGroup-To-SelfService-Products). If your products are from a different source, this sync task might not work and needs changes accordingly.

## Getting help
> _For more information on how to configure a HelloID PowerShell scheduled task, please refer to our [documentation](https://docs.helloid.com/hc/en-us/articles/115003253294-Create-Custom-Scheduled-Tasks) pages_

## HelloID Docs
The official HelloID documentation can be found at: https://docs.helloid.com/