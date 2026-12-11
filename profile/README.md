# Imazeo

**Unified media processing APIs and developer tools.**

Process images, work with PDFs, render Office documents, capture websites,
and generate QR codes and barcodes through one platform.

[Website](https://imazeo.com/) ·
[Documentation](https://imazeo.com/docs/) ·
[Get Started](https://app.imazeo.com/register/) ·
[Pricing](https://imazeo.com/pricing/) ·
[Blog](https://blog.imazeo.com/)

---

## About Imazeo

Imazeo is an API-first media processing platform designed for developers,
businesses, SaaS applications and automated workflows.

Integrate common media processing operations into your applications
without maintaining separate processing libraries and infrastructure
for every task.

Use our REST APIs, official SDKs, automation integrations or
browser-based workspace.

## Platform capabilities

| Service | Capabilities |
| --- | --- |
| Image Processing | Resize, crop, optimize, rotate, transform and convert images |
| PDF Processing | Inspect PDFs, render pages, merge documents and extract pages |
| Office Documents | Render DOCX, XLSX and PPTX files into image previews |
| Website Capture | Capture public websites and generate screenshot images |
| QR Codes | Generate customizable static and dynamic QR codes |
| Scan Analytics | Track supported dynamic QR code scan information |
| Barcodes | Generate barcodes for products, inventory and applications |
| Media Management | Manage project outputs, saved artifacts and processing usage |

Available operations and resource limits depend on your project's
subscription plan.

## Official SDKs

Integrate Imazeo into your preferred programming language.

| Language | Repository | Package |
| --- | --- | --- |
| JavaScript / TypeScript | [imazeo-typescript](https://github.com/Imazeohq/imazeo-typescript) | [npm](https://www.npmjs.com/package/@imazeo/sdk) |
| Python | [imazeo-python](https://github.com/Imazeohq/imazeo-python) | [PyPI](https://pypi.org/project/imazeo/) |
| PHP | [imazeo-php](https://github.com/Imazeohq/imazeo-php) | [Packagist](https://packagist.org/packages/imazeo/sdk) |
| Go | [imazeo-go](https://github.com/Imazeohq/imazeo-go) | [Go Packages](https://pkg.go.dev/github.com/Imazeohq/imazeo-go) |
| Java | [imazeo-java](https://github.com/Imazeohq/imazeo-java) | [Maven Central](https://central.sonatype.com/artifact/com.imazeo/imazeo) |
| C# / .NET | [imazeo-dotnet](https://github.com/Imazeohq/imazeo-dotnet) | [NuGet](https://www.nuget.org/packages/Imazeo) |

The TypeScript SDK is also available on
[JSR](https://jsr.io/@imazeo/sdk).

## Integrations

| Integration | Description |
| --- | --- |
| [MCP Server](https://github.com/Imazeohq/imazeo-mcp) | Connect compatible AI assistants and developer tools to Imazeo through the Model Context Protocol |
| [n8n Community Node](https://github.com/Imazeohq/imazeo-n8n-nodes) | Automate media processing in n8n workflows |
| [WordPress Plugin](https://github.com/Imazeohq/imazeo-wordpress) | Access media processing capabilities within WordPress |
| [Postman & OpenAPI](https://github.com/Imazeohq/imazeo-postman) | Explore, test and integrate Imazeo REST APIs |

### Installation

**JavaScript / TypeScript**

```bash
npm install @imazeo/sdk
```

**Python**

```bash
pip install imazeo
```

**PHP**

```bash
composer require imazeo/sdk
```

**Go**

```bash
go get github.com/Imazeohq/imazeo-go
```

**C# / .NET**

```bash
dotnet add package Imazeo
```

For Maven and Gradle installation instructions, see the
[Java SDK](https://github.com/Imazeohq/imazeo-java).

### MCP

Install and configure the official local MCP server using the
instructions in the
[MCP repository](https://github.com/Imazeohq/imazeo-mcp).

Package:
[@imazeo/mcp](https://www.npmjs.com/package/@imazeo/mcp)

### n8n

In a supported self-hosted n8n instance, open Community Nodes
and install:

```text
@imazeo/n8n-nodes-imazeo
```

See the [n8n integration guide](https://github.com/Imazeohq/imazeo-n8n-nodes)
for credentials, operations and workflow examples.

### WordPress

Install the Imazeo plugin from the official
[WordPress Plugin Directory](https://wordpress.org/plugins/imazeo/).

Connect an Imazeo project API key to access supported media
processing operations within WordPress.

### Postman

Download and import the official collections and OpenAPI specification
from the [Postman repository](https://github.com/Imazeohq/imazeo-postman).

## Getting started

1. Create an [Imazeo account](https://app.imazeo.com/register/).
2. Create a project in the customer workspace.
3. Generate a project-scoped API key.
4. Install your preferred SDK or integration.
5. Explore the [API documentation](https://imazeo.com/docs/).
6. Start building your media processing workflow.

Keep API keys in server-side configuration or a secure credential
manager. Never commit credentials to a repository or expose them
in client-side applications.

## Common use cases

- Optimize product images for e-commerce websites.
- Generate responsive images and modern image formats.
- Create PDF thumbnails and document previews.
- Render Office documents into application-ready images.
- Generate website screenshots and visual previews.
- Create QR codes for marketing and business workflows.
- Generate barcodes for inventory and product management.
- Automate media processing through n8n.
- Connect media processing tools to MCP-compatible assistants.

## Plans and pricing

Imazeo offers a Free plan and paid subscriptions with processing
credits, storage, bandwidth and plan-specific capabilities.

The SDKs and integrations are available under their respective
repository licenses. Imazeo API usage is subject to the connected
project's plan and usage limits.

[View current plans and pricing](https://imazeo.com/pricing/).

## Documentation and resources

| Resource | Link |
| --- | --- |
| Official Website | [imazeo.com](https://imazeo.com/) |
| Developer Documentation | [API Docs](https://imazeo.com/docs/) |
| Customer Workspace | [app.imazeo.com](https://app.imazeo.com/) |
| Technical Articles | [Imazeo Blog](https://blog.imazeo.com/) |
| API Collections | [Postman & OpenAPI](https://github.com/Imazeohq/imazeo-postman) |
| DEV Community | [dev.to/imazeo](https://dev.to/imazeo) |
| LinkedIn | [Imazeo](https://www.linkedin.com/company/imazeohq/) |
| X | [@imazeohq](https://x.com/imazeohq) |
| YouTube | [@Imazeo](https://www.youtube.com/@Imazeo) |

## Support and contributions

For SDK bugs, integration issues or feature suggestions, open an issue
in the relevant repository.

Include the package version, runtime version, expected behavior and
a minimal reproduction when reporting a bug.

For account, subscription or API service questions, use the support
options available in the
[Imazeo customer workspace](https://app.imazeo.com/).

Contributions are welcome in accordance with each repository's
contribution guidelines.

## Licensing

The official Imazeo SDKs, MCP server and n8n community node
are distributed under the MIT license.

The WordPress plugin is distributed under the GPL-2.0 license,
as specified in its repository.

Refer to each repository for its applicable licensing terms.
The hosted Imazeo platform is a separate service.

---

**Build better media workflows with Imazeo.**

[Get Started for Free](https://app.imazeo.com/register/) ·
[Explore the API](https://imazeo.com/docs/)
