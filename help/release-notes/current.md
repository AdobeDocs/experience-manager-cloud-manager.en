---
title: Release Notes for Cloud Manager 2026.12.0
description: Learn about the release of Cloud Manager 2026.12.0 in Adobe Managed Services.
feature: Release Information
exl-id: cc1dc94b-129d-4de7-8e57-8fc5dcba7d9f
TQID: 'https://experienceleague.adobe.com/4zfTpSYuFwrJZ-oeL1SObT14v2Rd--Z1hKn5JllHAro'
product_v2:
  - id: c68cd75e-5bca-4bc3-a60e-9e183f816441
    internal-label: Experience Manager Cloud Manager
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
---

# Release notes for Cloud Manager 2026.12.0 in Adobe Managed Services {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

Learn about the release of [!UICONTROL Cloud Manager] 2026.12.0 in Adobe Managed Services.

See also the [current release notes for Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/release-notes/home).

## Release dates {#release-date}

The release date for [!UICONTROL Cloud Manager] 2026.12.0 is Thursday, December 3, 2026. 
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

The next planned release is Thursday, January 21, 2027.

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## New features {#new-features}

There are no new features in this month's Cloud Manager release.


## Beta programs {#beta-program}

There are no beta program opportunities currently available.

<!--
To get exclusive access to upcoming features before their general release, participate in Cloud Manager's beta programs.

>[!IMPORTANT]
>
>Beta releases contain issues and are provided without warranty of any kind. Adobe has no obligation to maintain, correct, update, change, modify or otherwise support (through Adobe Support Services or otherwise) the beta releases. Customers use beta releases at their own risk. Do not rely on the correct functioning or performance of beta releases, or on any accompanying documentation or materials. Features and APIs in beta are subject to change without notice. Any use of the beta releases is entirely at the customer's own risk.

The following beta program opportunity is currently available:
-->

## Bug fixes {#bug-fixes}

* Stopping a scheduled production deployment returned an error. Cancelling a production deployment at the Schedule step failed with an HTTP 500 error because the cancel command was misinterpreted internally. Stopping a scheduled production deployment now works correctly. (CMGR-82228)
* Pipeline execution details did not open beyond the first page of results. Opening the execution details for a pipeline that was not on the current page redirected incorrectly and failed to load. The selected pipeline is now loaded and execution details open reliably regardless of how many pipelines a program has. (CMGR-82574)
* Git pushes larger than 1 MB failed through the Git proxy. A Git push whose pack exceeded roughly 1 MB failed because an HTTP header was forwarded incorrectly upstream. Large pushes now complete successfully through the Cloud Manager Git proxy. (CMGR-82704)
* Access token name errors were not shown when creating or renaming tokens. When creating or renaming a repository access token, errors such as a name already in use or a reserved name were not surfaced in the UI, leaving users without feedback. These validation messages are now displayed correctly. (CMGR-81582)


<!-- There are no significant bug fixes in the December 2027 Cloud Manager release. -->

<!-- ## Known issues {#known-issues} -->


