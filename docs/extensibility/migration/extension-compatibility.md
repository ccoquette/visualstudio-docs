---
title: Extension compatibility model for Visual Studio
description: Learn how API-version-based compatibility keeps VSIX extensions working across Visual Studio 2022 and Visual Studio 2026.
ms.date: 11/30/2026
ms.topic: concept-article
ai-usage: ai-assisted
ms.subservice: extensibility-integration
author: tinaschrepfer
ms.author: tinali
---

# Extension compatibility model for Visual Studio

Visual Studio 2026 introduces an API-version-based compatibility model
that reduces the need for extension updates across major releases.
VSIX extensions built for Visual Studio 2022 continue to work in Visual
Studio 2026 without changes when they target supported APIs.

## Overview

Older extensions declared compatibility by specifying Visual Studio
**product version ranges** in the VSIX manifest, usually requiring an
upper-bound change for every new major release. Starting in Visual
Studio 2026, compatibility is driven by **API version support** instead
of product versions, so most Visual Studio 2022 extensions can load in
Visual Studio 2026 without republishing.

## Key principles

- **Extensions declare API versions, not product versions.** At load
  time, Visual Studio evaluates the API versions an extension targets
  and loads only compatible extensions.

- **Stable APIs avoid breaking changes.** Except for major platform
  shifts (such as the move to 64-bit in Visual Studio 2022), the
  platform aims to preserve backward compatibility for stable APIs.

- **New APIs are additive and preview first.** Preview APIs may change
  or be removed and are not supported for production extensions or
  publishing to the Visual Studio Marketplace.

Visual Studio 2026 version 18.12 introduces 18.x SDK versions, including
new APIs for common controls and support for the unified settings
experience. A payload that uses these APIs requires a compatible Visual
Studio version. See the [extension compatibility announcement](https://devblogs.microsoft.com/visualstudio/a-new-compatibility-model-for-visual-studio-extensions/).

## Impact on existing extensions

When users upgrade from Visual Studio 2022, the Visual Studio Installer
can automatically carry forward installed VSIX extensions built against
supported APIs. Test your extension in Visual Studio 2026, because
unsupported API usage or behavioral changes can still cause problems.

For compatible extensions, Visual Studio 2026:

- Supports API version **17.x**.
- Evaluates compatibility using **only the lower bound** of the
  installation target version range.
- Ignores the upper bound of the range.

#### Example

An extension with this installation target runs in both Visual Studio
2022 and Visual Studio 2026:

```xml
<InstallationTarget
  Id="Microsoft.VisualStudio.Community"
  Version="[17.0,18.0)" />
```

### New extensions created in Visual Studio 2026

When you create an extension in Visual Studio 2026, the VSIX manifest is
configured with a lower bound of 17.0 and no upper bound:

```xml
<InstallationTarget
  Id="Microsoft.VisualStudio.Community"
  Version="[17.0,)" />
```

This configuration allows the extension to run on both Visual Studio
2022 and Visual Studio 2026 without modification when it uses supported
APIs available in both versions.

## Multiple SDK-targeted payloads per Marketplace entry

Starting in Visual Studio 2026 version 18.12, you can publish multiple
VSIX payloads under one Marketplace entry for Visual Studio 2022 and later.
Each payload declares compatibility metadata, including its minimum API
version and architecture. Visual Studio selects a compatible payload
during installation and updates. API-version-based selection favors the
highest compatible minimum API version. Earlier clients can use a
different selection order, so test every supported configuration.

For an extension that uses newer 18.x APIs while supporting earlier
versions, use the `Microsoft.VisualStudio.Sdk.Build` project SDK and
declare multiple Visual Studio targets in the project file's
`TargetFrameworks`. The build produces a payload for each target. See
[Create an extension with the Modern VSIX Project template](../visualstudio-extensibility/ship/create-vsix-with-project-sdk.md)
and [Publish multiple VSIX payloads](../visualstudio-extensibility/ship/publish-multiple-payloads.md)
for build and publishing guidance.

## Testing and troubleshooting

Even if no changes are expected, test your extension on Visual Studio
2026 to catch:

- Behavioral changes.
- Platform issues.
- Unsupported API usage.

If you hit a platform issue, report it with [Report a Problem](../../ide/how-to-report-a-problem-with-visual-studio.md) in
Visual Studio.

## MSI-based extensions

The compatibility model applies only to VSIX extensions. For
MSI-distributed extensions:

- Visual Studio does not manage installation or compatibility.
- You are responsible for adapting the installer for Visual Studio 2026.
- Automatic migration from older Visual Studio versions does not apply.

> [!TIP]
> Adopt VSIX for distribution whenever possible. MSI-based installation should be used for custom distribution needs only.

## Related Content

- [Update a Visual Studio extension](./update-visual-studio-extension.md)
- [Visual Studio extensibility documentation](../index.yml)
- [Visual Studio Toolbox video series](/shows/visual-studio-toolbox)
- [Extension samples on GitHub](https://github.com/microsoft/VSSDK-Extensibility-Samples)