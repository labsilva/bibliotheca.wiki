# Tools

| Tool | Purpose | Requirements |
| --- | --- | --- |
| [Setup](Setup) | Configure a new integrated Docker deployment | Node.js and OpenSSL, or the published image |
| [Install extractor](Install-Extractor) | Install or update one extractor | Node.js 22+ or Docker |
| [Create OIDC certificates](Create-OIDC-Certificates) | Generate signing and encryption certificates | Node.js and OpenSSL, or Docker |
| [Check extractors](Check-Extractors) | Diagnose individual extractor operations | Backend runtime and configured extractors |
| [Manage users](Manage-Users) | Create accounts and reset passwords | Backend runtime and initialized database |
| [Restore database](https://github.com/labsilva/bibliotheca/blob/development/tools/restore-database/README.md) | Restore a completed SQLite snapshot | Bash and Docker Compose |
| [Build images](https://github.com/labsilva/bibliotheca/blob/development/docs/deployment.md#build-and-lifecycle) | Build and publish multi-platform Docker images | PowerShell and Docker Buildx |

The [tool authoring guide](https://github.com/labsilva/bibliotheca/blob/development/tools/README.md#authoring-tools) is available on development.

## Keeping these guides current

When a tool update changes installation, usage or behaviour, update its
repository guide and this wiki's corresponding page. Publish wiki changes when
the documented version is available and verify examples and download links.
Update this index when the list of tools or a tool's purpose or requirements change.
