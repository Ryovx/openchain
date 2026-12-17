# Program scope

The program covers any open-source material Ryovx releases. It applies to a project Ryovx publishes as open source and to third-party open source that Ryovx redistributes, modifies, bundles, or delivers through its own installation or distribution process. The scope includes public releases and recipient-specific deliveries. It is not limited to paid software or software supplied to a customer.

## What is reviewed

| Delivery or use | Boundary |
| --- | --- |
| Ryovx open-source project | Review the released source, release assets, installed files and bundled or fetched dependencies for each supported delivery channel. |
| Open source in otherwise proprietary software | Review the open-source components, their integration and the obligations triggered by the actual delivery. This does not make proprietary code open source or reduce any right a recipient already has. |
| Forks, copied files, patches and examples | Include material Ryovx distributes, even when it is a small part of a larger work. Preserve the applicable license and provenance. |
| Build tools and external services | Record what the build or installer depends on. Include those tools or generated material in obligations review if shipped, incorporated or otherwise relevant to the terms. An unshipped tool is not a redistributed component solely because it ran during a build. |
| Research, media and other content | Review associated open-source software and bundled material under this program. Review the terms for standalone media or research separately. Source availability alone is not a license. |
| Contributions upstream | Follow the [contribution policy](CONTRIBUTING.md). A contribution does not put an unrelated upstream release under Ryovx's distribution program. |

Examples include a tagged ORIGIN Framework source archive and what its installer puts on disk, a Termux runtime ZIP and the installer that fetches it, and any open-source components included in a Ryovx OS image that Ryovx distributes. Classify each artifact from the actual delivery, not the repository name or visibility.

## Scope decisions

The program owner records the project, exact release or revision, included delivery channels, exclusions and reasons. Review every Ryovx repository for release channels and revisit the decision when a component, packaging format, installer, integration or recipient path changes. Keep unreleased private builds separate from evidence of distribution.

Use the agreed boundary in the [component inventory](procedures/components.md), [distribution checks](procedures/distribution.md) and [program review](records/README.md). Resolve uncertain boundaries before the affected release is approved.
