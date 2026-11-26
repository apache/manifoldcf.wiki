# Included Connectors

> Compatibility matrix of connectors included with Apache ManifoldCF. For step-by-step configuration guides, browse [Repository Connectors](Repository-Connectors), [Output Connectors](Output-Connectors), [Transformation Connectors](Transformation-Connectors), [Authority Connectors](Authority-Connectors), [User Mapping Connectors](User-Mapping-Connectors), and [Notification Connectors](Notification-Connectors).

ManifoldCF supports the following connectors:

*Repository Connector interoperability table*

| System | Connector Platform | Server Platform | Client Version | Server Version |
| --- | --- | --- | --- | --- |
| Alfresco | Pure Java | Various | Tested using the Alfresco Web Services Client 4.0.b | Tested with Alfresco 2.x, 3.x and 4.x |
| Alfresco WebScripts | Pure Java | Various | Tested using the Alfresco Indexer WebScripts 0.8.1 | Tested with Alfresco 5.0.d, 5.0.2 Enterprise |
| Amazon S3 | Pure Java | Various | N/A | N/A |
| Confluence | Pure Java | Various | N/A | N/A |
| CMIS | Pure Java | Various | CMIS 1.1 | CMIS 1.1 |
| DropBox | Pure Java | Various | 1.5.3 | N/A |
| Documentum (EMC) | Win, RedHat | Win, RedHat | Tested with DFC 5.3 SP5, 6.7.1, 7.2 | Tested against 5.3, 6.0, and 6.5 servers |
| Email | Pure Java | Various | Javamail 1.4 | N/A |
| FileNet (IBM) | Pure Java | Win, RedHat | Tested with P8 V4.1, V4.5 | Tested with P8 V4.1, V4.5 |
| File System | Pure Java | Win/*NIX | N/A | N/A |
| Google Drive | Pure Java | Various | v2-rev64-1.14.1-beta | N/A |
| GridFS | Pure Java | Various | N/A | N/A |
| HDFS | Pure Java | Various | 2.2.0 | 1.1.2 |
| JDBC | Pure Java | Various | Supports JDBC V2, V3, V4; tested with Oracle 10, JTDS 1.2, PostgreSQL 9.1, MySQL 5.5 drivers | Various |
| Jira | Pure Java | Various | N/A | 5.0-6.1 |
| Kafka | Pure Java | Various | N/A | N/A |
| LiveLink (OpenText) | Pure Java | Win | LAPI 9.7.1, 10.2.0 | Tested with 9.2.0 - 10.2.0 |
| Meridio (Autonomy) | Pure Java | Win | N/A | Tested with Meridio 4.1, 5.0 |
| RSS | Pure Java | N/A | N/A | Atom, RSS 2.0, others |
| SharePoint (MSFT) | Pure Java | Win | N/A | Tested with SharePoint 2003 (2.0), 2007 (3.0), 2010 (4.0), 2013 (5.0) |
| Web | Pure Java | N/A | N/A | HTML Version 1.0, 1.1, 2.0, Atom, RSS 2.0, others |
| Windows Shares | Pure Java | Win, Samba, NetApp, other NAS systems | N/A | N/A |
| Wiki | Pure Java | N/A | N/A | Wiki version 1.8 and above |

*Output Connector interoperability table*

| System | Connector Platform | Server Platform | Client Version | Server Version |
| --- | --- | --- | --- | --- |
| Amazon CloudSearch | Pure Java | N/A | N/A | N/A |
| CMIS | Pure Java | CMIS 1.1 | CMIS 1.1 | Tested with OpenCMIS In-Memory Server 1.1.0 and Alfresco 5.2 |
| ElasticSearch | Pure Java | N/A | N/A | Tested with ElasticSearch 1.0, 1.1, 1.2, 1.3 |
| MongoDB | Pure Java | N/A | Mongo Java Driver 2.11.3 | Tested with MongoDB 2.6.9 |
| OpenSearchServer | Pure Java | N/A | N/A | Tested with OpenSearchServer 1.2.1, 1.2.2, 1.2.3, 1.3, 1.4, 1.5.x |
| SearchBlox | Pure Java | Various | Various | Various |
| Solr | Pure Java | N/A | N/A | Tested with Solr 1.4, 3.6.2, 4.0.0, 4.1.0, 4.2.0, 4.3.0, 4.5.1 |

*Authority Connector interoperability table*

| System | Connector Platform | Server Platform | Client Version | Server Version |
| --- | --- | --- | --- | --- |
| Active Directory | Pure Java | Various | Various | Various |
| Alfresco WebScripts | Pure Java | Various | Tested using the Alfresco Indexer WebScripts 0.8.1 | Tested with Alfresco 5.0.d, 5.0.2 Enterprise |
| Amazon S3 | Pure Java | Various | N/A | N/A |
| Confluence | Pure Java | Various | N/A | N/A |
| LDAP | Pure Java | Various | Various | Various |

*Transformation Connector interoperability table*

| System | Connector Platform | Server Platform | Client Version | Server Version |
| --- | --- | --- | --- | --- |
| OpenNLP Extractor | Pure Java | Various | Various | Various |
| Tika Content Extractor | Pure Java | Various | Various | Various |

*Notification Connector interoperability table*

| System | Connector Platform | Server Platform | Client Version | Server Version |
| --- | --- | --- | --- | --- |
| Email | Pure Java | Various | Javamail 1.4 | N/A |
| Rocket.Chat | Pure Java | N/A | N/A | Tested with Rocket.Chat 0.58.1 |
| Slack | Pure Java | N/A | N/A | Tested with Slack API November 2016 |
