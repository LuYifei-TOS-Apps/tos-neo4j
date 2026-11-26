# Neo4j Community Edition on TOS privacy policy

This policy covers the self-hosted TOS package for Neo4j Community Edition. The NAS administrator operates the installation and controls its data and backups.

## Data and purpose

Neo4j stores graph records, transactions, user authentication data and the initial setup credential in the TOS data directory mounted at `/data`. Queries and results pass between the database and connected clients.

## Sharing and external services

The package disables Neo4j server usage reporting. Clients, including Neo4j Browser, send queries and credentials to the configured database endpoint. External data imports and client integrations contact the locations selected by the operator.

Installation and updates can contact TOS distribution services and container registries to obtain packages and images. Requests to external services are handled according to the services and locations selected by the operator.

## Retention, access, correction and deletion

Records and account settings persist until changed or deleted. Authorized users can use Cypher to query, correct or delete records and manage account credentials. Transaction logs and backups have their own retention settings.

To remove an entire instance, stop it and identify the app-owned storage in Docker Manager before deleting it. The NAS administrator should handle retained backups separately and verify the effects of the TOS uninstall options. Contact the NAS administrator to request access, correction or deletion of data held by the instance.

## Security and support

Use authenticated connections, restrict Browser and Bolt ports, and protect backups as well as the initial setup credential. Configure encrypted transport before use across an untrusted network.

For questions about the TOS package, use the repository's issue tracker. Omit private data, credentials and unredacted logs from public reports.
