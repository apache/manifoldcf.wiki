# Programmatic Operation (REST API v1 & Authority Service)

> Complete reference for the classic Apache ManifoldCF REST API v1 (`/mcf-api-service/json/*`), Authority Service (`/mcf-authority-service/UserACLs`), and command-line utilities.
>
> **Looking for the modern OpenAPI 3 / Swagger UI & GitOps REST API?** See [REST API v2 & GitOps](REST-API-v2-and-GitOps).

A certain subset of ManifoldCF users want to think of ManifoldCF as an engine that they can poke from whatever other system they are developing. While ManifoldCF is not precisely a document indexing engine per se, it can certainly be controlled programmatically. Right now, there are three principle ways of achieving this control.

## Control by Servlet API

ManifoldCF provides a servlet-based JSON API that gives you the complete ability to define connections and jobs, and control job execution. You can read about JSON [here](http://www.json.org). The API is designed to be RESTful in character. Thus, it makes full use of the HTTP verbs GET, PUT, POST, and DELETE, and represents objects as URLs.

### URL format

The basic format of the JSON servlet resource URLs is as follows:

http[s]://*<server_and_port>*/mcf-api-service/json/*<resource>*

The servlet ignores request data, except when the PUT or POST verb is used. In that case, the request data is presumed to be a JSON object. The servlet responds either with an error response code (either 400 or 500) with an appropriate explanatory message, or with a 200 (OK), 201 (CREATED), 401 (UNAUTHORIZED), or 404 (NOT FOUND) response code along with a response JSON object.

### JSON equivalents for ManifoldCF

ManifoldCF treats certain JSON forms as equivalent, for the purposes of readability. For example, the array form **"foo": [ { ... } ]** is treated equivalently to **"foo": { }**, whenever there is only one array element. This gives a coder some flexibility as to how s/he encodes JSON in requests. Please also be aware that similar compressions will occur in the JSON responses from the API servlet, and your code must be able to deal with this possibility. The following table describes some of the equivalences:

| Form | Equivalent |
| --- | --- |
| [ { ... } ] | { ... } |
| "foo": { "_value_": "bar" } | "foo": "bar" |
| "_children_": [ "foo":{ ... }, "foo":{ ... } ] | "foo": [ { ... }, { ... } ] |

### Resources and commands

The actual available resources and commands are as follows:

| Resource | Verb | What it does | Input format/query args | Output format |
| --- | --- | --- | --- | --- |
| LOGIN | POST | Log in the specified user | {"userID": *<user_name>*, "password": *<password>* } | {} |
| authorizationdomains | GET | List all registered authorization domains | N/A | {"authorizationdomain":[ *<list_of_authorization_domain_objects>* ]} **OR** {"error": *<error_text>* } |
| outputconnectors | GET | List all registered output connectors | N/A | {"outputconnector":[ *<list_of_output_connector_objects>* ]} **OR** {"error": *<error_text>* } |
| transformationconnectors | GET | List all registered transformation connectors | N/A | {"transformationconnector":[ *<list_of_transformation_connector_objects>* ]} **OR** {"error": *<error_text>* } |
| mappingconnectors | GET | List all registered mapping connectors | N/A | {"mappingconnector":[ *<list_of_mapping_connector_objects>* ]} **OR** {"error": *<error_text>* } |
| authorityconnectors | GET | List all registered authority connectors | N/A | {"authorityconnector":[ *<list_of_authority_connector_objects>* ]} **OR** {"error": *<error_text>* } |
| repositoryconnectors | GET | List all registered repository connectors | N/A | {"repositoryconnector":[ *<list_of_repository_connector_objects>* ]} **OR** {"error": *<error_text>* } |
| notificationconnectors | GET | List all registered notification connectors | N/A | {"notificationconnector":[ *<list_of_notification_connector_objects>* ]} **OR** {"error": *<error_text>* } |
| authoritygroups | GET | List all authority groups | N/A | {"authoritygroup":[ *<list_of_authority_group_objects>* ]} **OR** {"error": *<error_text>* } |
| authoritygroups/ *<encoded_group_name>* | GET | Get a specific authority group | N/A | {"authoritygroup": *<authority_group_object>* } **OR** { } **OR** {"error": *<error_text>* } |
| authoritygroups/ *<encoded_group_name>* | PUT | Save or create an authority group | {"authoritygroup": *<authority_group_object>* } | { } **OR** {"error": *<error_text>* } |
| authoritygroups/ *<encoded_group_name>* | DELETE | Delete an authority group | N/A | { } **OR** {"error": *<error_text>* } |
| outputconnections | GET | List all output connections | N/A | {"outputconnection":[ *<list_of_output_connection_objects>* ]} **OR** {"error": *<error_text>* } |
| outputconnections/ *<encoded_connection_name>* | GET | Get a specific output connection | N/A | {"outputconnection": *<output_connection_object>* } **OR** { } **OR** {"error": *<error_text>* } |
| outputconnections/ *<encoded_connection_name>* | PUT | Save or create an output connection | {"outputconnection": *<output_connection_object>* } | { } **OR** {"error": *<error_text>* } |
| outputconnections/ *<encoded_connection_name>* | DELETE | Delete an output connection | N/A | { } **OR** {"error": *<error_text>* } |
| status/outputconnections/ *<encoded_connection_name>* | GET | Check the status of an output connection | N/A | {"check_result": *<message>* } **OR** {"error": *<error_text>* } |
| info/outputconnections/ *<encoded_connection_name>* / *<connector_specific_resource>* | GET | Retrieve arbitrary connector-specific resource | N/A | *<response_data>* **OR** {"error": *<error_text>* } **OR** {"service_interruption": *<error_text>* } |
| transformationconnections | GET | List all transformation connections | N/A | {"transformationconnection":[ *<list_of_transformation_connection_objects>* ]} **OR** {"error": *<error_text>* } |
| transformationconnections/ *<encoded_connection_name>* | GET | Get a specific transformation connection | N/A | {"transformationconnection": *<transformation_connection_object>* } **OR** { } **OR** {"error": *<error_text>* } |
| transformationconnections/ *<encoded_connection_name>* | PUT | Save or create a transformation connection | {"outputconnection": *<transformation_connection_object>* } | { } **OR** {"error": *<error_text>* } |
| transformationconnections/ *<encoded_connection_name>* | DELETE | Delete a transformation connection | N/A | { } **OR** {"error": *<error_text>* } |
| status/transformationconnections/ *<encoded_connection_name>* | GET | Check the status of a transformation connection | N/A | {"check_result": *<message>* } **OR** {"error": *<error_text>* } |
| info/transformationconnections/ *<encoded_connection_name>* / *<connector_specific_resource>* | GET | Retrieve arbitrary connector-specific resource | N/A | *<response_data>* **OR** {"error": *<error_text>* } **OR** {"service_interruption": *<error_text>* } |
| clearversions/ *<encoded_output_connection_name>* | PUT | Forget previous indexed document versions | N/A | { } **OR** {"error": *<error_text>* } |
| clearrecords/ *<encoded_output_connection_name>* | PUT | Remove all previous indexing records | N/A | { } **OR** {"error": *<error_text>* } |
| mappingconnections | GET | List all mapping connections | N/A | {"mappingconnection":[ *<list_of_mapping_connection_objects>* ]} **OR** {"error": *<error_text>* } |
| mappingconnections/ *<encoded_connection_name>* | GET | Get a specific mapping connection | N/A | {"mappingconnection": *<mapping_connection_object>* } **OR** { } **OR** {"error": *<error_text>* } |
| mappingconnections/ *<encoded_connection_name>* | PUT | Save or create a mapping connection | {"mappingconnection": *<mapping_connection_object>* } | { } **OR** {"error": *<error_text>* } |
| mappingconnections/ *<encoded_connection_name>* | DELETE | Delete a mapping connection | N/A | { } **OR** {"error": *<error_text>* } |
| status/mappingconnections/ *<encoded_connection_name>* | GET | Check the status of a mapping connection | N/A | {"check_result": *<message>* } **OR** {"error": *<error_text>* } |
| authorityconnections | GET | List all authority connections | N/A | {"authorityconnection":[ *<list_of_authority_connection_objects>* ]} **OR** {"error": *<error_text>* } |
| authorityconnections/ *<encoded_connection_name>* | GET | Get a specific authority connection | N/A | {"authorityconnection": *<authority_connection_object>* } **OR** { } **OR** {"error": *<error_text>* } |
| authorityconnections/ *<encoded_connection_name>* | PUT | Save or create an authority connection | {"authorityconnection": *<authority_connection_object>* } | { } **OR** {"error": *<error_text>* } |
| authorityconnections/ *<encoded_connection_name>* | DELETE | Delete an authority connection | N/A | { } **OR** {"error": *<error_text>* } |
| status/authorityconnections/ *<encoded_connection_name>* | GET | Check the status of an authority connection | N/A | {"check_result": *<message>* } **OR** {"error": *<error_text>* } |
| repositoryconnections | GET | List all repository connections | N/A | {"repositoryconnection":[ *<list_of_repository_connection_objects>* ]} **OR** {"error": *<error_text>* } |
| repositoryconnections/ *<encoded_connection_name>* | GET | Get a specific repository connection | N/A | {"repositoryconnection": *<repository_connection_object>* } **OR** { } **OR** {"error": *<error_text>* } |
| repositoryconnections/ *<encoded_connection_name>* | PUT | Save or create a repository connection | {"repositoryconnection": *<repository_connection_object>* } | { } **OR** {"error": *<error_text>* } |
| repositoryconnections/ *<encoded_connection_name>* | DELETE | Delete a repository connection | N/A | { } **OR** {"error": *<error_text>* } |
| status/repositoryconnections/ *<encoded_connection_name>* | GET | Check the status of a repository connection | N/A | {"check_result": *<message>* } **OR** {"error": *<error_text>* } |
| info/repositoryconnections/ *<encoded_connection_name>* / *<connector_specific_resource>* | GET | Retrieve arbitrary connector-specific resource | N/A | *<response_data>* **OR** {"error": *<error_text>* } **OR** {"service_interruption": *<error_text>* } |
| notificationconnections | GET | List all notification connections | N/A | {"notificationconnection":[ *<list_of_notification_connection_objects>* ]} **OR** {"error": *<error_text>* } |
| notificationconnections/ *<encoded_connection_name>* | GET | Get a specific notification connection | N/A | {"notificationconnection": *<notification_connection_object>* } **OR** { } **OR** {"error": *<error_text>* } |
| notificationconnections/ *<encoded_connection_name>* | PUT | Save or create a notification connection | {"notificationconnection": *<notification_connection_object>* } | { } **OR** {"error": *<error_text>* } |
| notificationconnections/ *<encoded_connection_name>* | DELETE | Delete a notification connection | N/A | { } **OR** {"error": *<error_text>* } |
| status/notificationconnections/ *<encoded_connection_name>* | GET | Check the status of a notification connection | N/A | {"check_result": *<message>* } **OR** {"error": *<error_text>* } |
| info/notificationconnections/ *<encoded_connection_name>* / *<connector_specific_resource>* | GET | Retrieve arbitrary connector-specific resource | N/A | *<response_data>* **OR** {"error": *<error_text>* } **OR** {"service_interruption": *<error_text>* } |
| clearhistory/ *<encoded_repository_connection_name>* | PUT | Clear history linked with repository connection | N/A | *<response_data>* **OR** {"error": *<error_text>* } **OR** {"service_interruption": *<error_text>* } |
| jobs | GET | List all job definitions | N/A | {"job":[ *<list_of_job_objects>* ]} **OR** {"error": *<error_text>* } |
| jobs | POST | Create a job | {"job": *<job_object>* } | {"job_id": *<job_identifier>* } **OR** {"error": *<error_text>* } |
| jobs/ *<job_id>* | GET | Get a specific job definition | N/A | {"job": *<job_object_>* } **OR** { } **OR** {"error": *<error_text>* } |
| jobs/ *<job_id>* | PUT | Save a job definition | {"job": *<job_object>* } | { } **OR** {"error": *<error_text>* } |
| jobs/ *<job_id>* | DELETE | Delete a job definition | N/A | { } **OR** {"error": *<error_text>* } |
| jobstatuses | GET | List all jobs and their status | maxcount=<maximum_documents_to_count> | {"jobstatus":[ *<list_of_job_status_objects>* ]} **OR** {"error": *<error_text>* } |
| jobstatuses/ *<job_id>* | GET | Get a specific job's status | maxcount=<maximum_documents_to_count> | {"jobstatus": *<job_status_object>* } **OR** { } **OR** {"error": *<error_text>* } |
| jobstatusesnocounts *<job_id>* | GET | List all jobs and their status, returning '0' for all counts | N/A | {"jobstatus":[ *<list_of_job_status_objects>* ]} **OR** { } **OR** {"error": *<error_text>* } |
| jobstatusesnocounts/ *<job_id>* | GET | Get a specific job's status, returning '0' for all counts | N/A | {"jobstatus": *<job_status_object>* } **OR** { } **OR** {"error": *<error_text>* } |
| start/ *<job_id>* | PUT | Start a specified job manually | N/A | { } **OR** {"error": *<error_text>* } |
| startminimal/ *<job_id>* | PUT | Start a specified job manually, minimal run requested | N/A | { } **OR** {"error": *<error_text>* } |
| abort/ *<job_id>* | PUT | Abort a specified job | N/A | { } **OR** {"error": *<error_text>* } |
| restart/ *<job_id>* | PUT | Stop and start a specified job | N/A | { } **OR** {"error": *<error_text>* } |
| restartminimal/ *<job_id>* | PUT | Stop and start a specified job, minimal run requested | N/A | { } **OR** {"error": *<error_text>* } |
| pause/ *<job_id>* | PUT | Pause a specified job | N/A | { } **OR** {"error": *<error_text>* } |
| resume/ *<job_id>* | PUT | Resume a specified job | N/A | { } **OR** {"error": *<error_text>* } |
| reseed/ *<job_id>* | PUT | Reset incremental seeding for a specified job | N/A | { } **OR** {"error": *<error_text>* } |
| repositoryconnectionhistory/ *<encoded_connection_name>* | GET | Get a history report | *<history_query_parameters>* | {"row":[{"column":[{"name": *<col_name>* ,"value": *<col_value>* }, ...]}, ...]} **OR** {"error": *<error_text>* } |
| repositoryconnectionquery/ *<encoded_connection_name>* | GET | Get a queue report | *<queue_query_parameters>* | {"row":[{"column":[{"name": *<col_name>* ,"value": *<col_value>* }, ...]}, ...]} **OR** {"error": *<error_text>* } |
| repositoryconnectionactivities/ *<encoded_connection_name>* | GET | Get a list of legal activities for a connection | N/A | {"activity":[ *<activity_name>*, ...]} **OR** {"error": *<error_text>* } |
| repositoryconnectionjobs/ *<encoded_connection_name>* | GET | Get a list of jobs for a connection | N/A | {"job":[ *<list_of_job_objects>* ]} **OR** {"error": *<error_text>* } |

### History query parameters

The history query parameters and their meanings are as follows:

| Parameter | Report type | Multivalued? | Meaning |
| --- | --- | --- | --- |
| report | All | No | The kind of history report desired; legal values are "simple", "maxactivity", "maxbandwidth", and "result"; defaults to "simple" |
| starttime | All | No | Starting time in ms since epoch; defaults to "0" |
| endtime | All | No | Ending time in ms since epoch; defaults to now |
| activity | All | Yes | Which activities you want to see |
| entitymatch | All | No | Regular expression matching entity identifier; defaults to "" |
| entitymatch_insensitive | All | No | Case insensitive version of entitymatch |
| resultcodematch | All | No | Regular expression match result code; defaults to "" |
| resultcodematch_insensitive | All | No | Case insensitive version of resultcodematch |
| sortcolumn | All | Yes | Result column to sort the result by |
| sortcolumn_direction | All | Yes | Direction to sort the corresponding column ("ascending" or "descending") |
| startrow | All | No | Starting row in resultset to return; defaults to 0 |
| rowcount | All | No | Maximum number of rows to return; defaults to 20 |
| idbucket | maxactivity, maxbandwidth, result | No | Regular expression selecting which part of the entity identifier to use as an aggregation key; defaults to "()" |
| idbucket_insensitive | maxactivity, maxbandwidth, result | No | Case insensitive version of idbucket |
| resultcodebucket | result | No | Regular expression selecting which part of the result code to use as an aggregation key; defaults to "(.*)" |
| resultcodebucket_insensitive | result | No | Case insensitive version of resultcodebucket |
| interval | maxactivity, maxbandwidth | No | Size of window in milliseconds for assessing rate; defaults to 300000 |

Each report type has different return columns, as listed below:

| Report type | Return columns |
| --- | --- |
| simple | starttime, resultcode, resultdesc, identifier, activity, bytes, elapsedtime |
| maxactivity | starttime, endtime, activitycount, idbucket |
| maxbandwidth | starttime, endtime, bytecount, idbucket |
| result | idbucket, resultcodebucket, eventcount |

### Queue query parameters

The queue query parameters and their meanings are as follows:

| Parameter | Report type | Multivalued? | Meaning |
| --- | --- | --- | --- |
| report | All | No | The kind of queue report desired; legal values are "document" or "status"; defaults to "document" |
| now | All | No | The time in milliseconds since epoch to perform the queue assessment relative to; defaults to current time |
| idmatch | All | No | Regular expression matching document identifier; defaults to "" |
| idmatch_insensitive | All | No | Case insensitive version of idmatch |
| statematch | All | Yes | State to match; valid values are "neverprocessed", "previouslyprocessed", "outofscope" |
| statusmatch | All | Yes | Status to match; valid values are "inactive", "processing", "expiring", "deleting", "readyforprocessing", "readyforexpiration", "waitingforprocessing", "waitingforexpiration", "waitingforever", and "hopcountexceeded" |
| sortcolumn | All | Yes | Result column to sort the result by |
| sortcolumn_direction | All | Yes | Direction to sort the corresponding column ("ascending" or "descending") |
| startrow | All | No | Starting row in resultset to return; defaults to 0 |
| rowcount | All | No | Maximum number of rows to return; defaults to 20 |
| idbucket | status | No | Regular expression selecting which part of the document identifier to use as an aggregation key; defaults to "()" |
| idbucket_insensitive | status | No | Case insensitive version of idbucket |

Each report type has different return columns, as listed below:

| Report type | Return columns |
| --- | --- |
| document | identifier, job, state, status, scheduled, action, retrycount, retrylimit |
| status | idbucket, inactive, processing, expiring, deleting, processready, expireready, processwaiting, expirewaiting, waitingforever, hopcountexceeded |

### Authorization domain objects

The JSON fields an authorization domain object has are as follows:

| Field | Meaning |
| --- | --- |
| "description" | The optional description of the authorization domain |
| "domain_name" | The internal name of the authorization domain, i.e. what is sent to the Authority Service |

### Output connector objects

The JSON fields an output connector object has are as follows:

| Field | Meaning |
| --- | --- |
| "description" | The optional description of the connector |
| "class_name" | The class name of the class implementing the connector |

### Transformation connector objects

The JSON fields a transformation connector object has are as follows:

| Field | Meaning |
| --- | --- |
| "description" | The optional description of the connector |
| "class_name" | The class name of the class implementing the connector |

### Mapping connector objects

The JSON fields a mapping connector object has are as follows:

| Field | Meaning |
| --- | --- |
| "description" | The optional description of the connector |
| "class_name" | The class name of the class implementing the connector |

### Authority connector objects

The JSON fields an authority connector object has are as follows:

| Field | Meaning |
| --- | --- |
| "description" | The optional description of the connector |
| "class_name" | The class name of the class implementing the connector |

### Repository connector objects

The JSON fields a repository connector object has are as follows:

| Field | Meaning |
| --- | --- |
| "description" | The optional description of the connector |
| "class_name" | The class name of the class implementing the connector |

### Notification connector objects

The JSON fields a repository connector object has are as follows:

| Field | Meaning |
| --- | --- |
| "description" | The optional description of the connector |
| "class_name" | The class name of the class implementing the connector |

### Authority group objects

Authority group names, when they are part of a URL, should be encoded as follows:

1. All instances of '.' should be replaced by '..'.
2. All instances of '/' should be replaced by '.+'.
3. The URL should be encoded using standard URL utf-8-based %-encoding.

The JSON fields an authority group object has are as follows:

| Field | Meaning |
| --- | --- |
| "name" | The unique name of the group |
| "description" | The description of the group |

### Output connection objects

Output connection names, when they are part of a URL, should be encoded as follows:

1. All instances of '.' should be replaced by '..'.
2. All instances of '/' should be replaced by '.+'.
3. The URL should be encoded using standard URL utf-8-based %-encoding.

The JSON fields an output connection object has are as follows:

| Field | Meaning |
| --- | --- |
| "name" | The unique name of the connection |
| "description" | The description of the connection |
| "class_name" | The java class name of the class implementing the connection |
| "max_connections" | The total number of outstanding connections allowed to exist at a time |
| "configuration" | The configuration object for the connection, which is specific to the connection class |

### Transformation connection objects

Transformation connection names, when they are part of a URL, should be encoded as follows:

1. All instances of '.' should be replaced by '..'.
2. All instances of '/' should be replaced by '.+'.
3. The URL should be encoded using standard URL utf-8-based %-encoding.

The JSON fields an output connection object has are as follows:

| Field | Meaning |
| --- | --- |
| "name" | The unique name of the connection |
| "description" | The description of the connection |
| "class_name" | The java class name of the class implementing the connection |
| "max_connections" | The total number of outstanding connections allowed to exist at a time |
| "configuration" | The configuration object for the connection, which is specific to the connection class |

### Mapping connection objects

Mapping connection names, when they are part of a URL, should be encoded as follows:

1. All instances of '.' should be replaced by '..'.
2. All instances of '/' should be replaced by '.+'.
3. The URL should be encoded using standard URL utf-8-based %-encoding.

The JSON fields for a mapping connection object are as follows:

| Field | Meaning |
| --- | --- |
| "name" | The unique name of the connection |
| "description" | The description of the connection |
| "class_name" | The java class name of the class implementing the connection |
| "max_connections" | The total number of outstanding connections allowed to exist at a time |
| "configuration" | The configuration object for the connection, which is specific to the connection class |
| "prerequisite" | The mapping connection prerequisite, if any |

### Authority connection objects

Authority connection names, when they are part of a URL, should be encoded as follows:

1. All instances of '.' should be replaced by '..'.
2. All instances of '/' should be replaced by '.+'.
3. The URL should be encoded using standard URL utf-8-based %-encoding.

The JSON fields for an authority connection object are as follows:

| Field | Meaning |
| --- | --- |
| "name" | The unique name of the connection |
| "description" | The description of the connection |
| "class_name" | The java class name of the class implementing the connection |
| "max_connections" | The total number of outstanding connections allowed to exist at a time |
| "configuration" | The configuration object for the connection, which is specific to the connection class |
| "prerequisite" | The mapping connection prerequisite, if any |
| "authdomain" | The authorization domain for the authority connection, if any |
| "authgroup" | The required authority group for the authority connection |

### Repository connection objects

Repository connection names, when they are part of a URL, should be encoded as follows:

1. All instances of '.' should be replaced by '..'.
2. All instances of '/' should be replaced by '.+'.
3. The URL should be encoded using standard URL utf-8-based %-encoding.

The JSON fields for a repository connection object are as follows:

| Field | Meaning |
| --- | --- |
| "name" | The unique name of the connection |
| "description" | The description of the connection |
| "class_name" | The java class name of the class implementing the connection |
| "max_connections" | The total number of outstanding connections allowed to exist at a time |
| "configuration" | The configuration object for the connection, which is specific to the connection class |
| "acl_authority" | The (optional) name of the authority group that will enforce security for this connection |
| "throttle" | An array of throttle objects, which control how quickly documents can be requested from this connection |

Each throttle object has the following fields:

| Field | Meaning |
| --- | --- |
| "match" | The regular expression which is used to match a document's bins to determine if the throttle should be applied |
| "match_description" | Optional text describing the meaning of the throttle |
| "rate" | The maximum fetch rate to use if the throttle applies, in fetches per minute |

### Notification connection objects

Notification connection names, when they are part of a URL, should be encoded as follows:

1. All instances of '.' should be replaced by '..'.
2. All instances of '/' should be replaced by '.+'.
3. The URL should be encoded using standard URL utf-8-based %-encoding.

The JSON fields for a notification connection object are as follows:

| Field | Meaning |
| --- | --- |
| "name" | The unique name of the connection |
| "description" | The description of the connection |
| "class_name" | The java class name of the class implementing the connection |
| "max_connections" | The total number of outstanding connections allowed to exist at a time |
| "configuration" | The configuration object for the connection, which is specific to the connection class |

### Job objects

The JSON fields for a job are is as follows:

| Field | Meaning |
| --- | --- |
| "id" | The job's identifier, if present. If not present, ManifoldCF will create one (and will also create the job when saved). |
| "description" | Text describing the job |
| "repository_connection" | The name of the repository connection to use with the job |
| "document_specification" | The document specification object for the job, whose format is repository-connection specific |
| "start_mode" | The start mode for the job, which can be one of "schedule window start", "schedule window anytime", or "manual" |
| "run_mode" | The run mode for the job, which can be either "continuous" or "scan once" |
| "hopcount_mode" | The hopcount mode for the job, which can be either "accurate", "no delete", "never delete" |
| "priority" | The job's priority, typically "5" |
| "recrawl_interval" | The default time between recrawl of documents (if the job is "continuous"), in milliseconds, or "infinite" for infinity |
| "max_recrawl_interval" | The maximum time between recrawl of documents (if the job is "continuous"), in milliseconds, or "infinite" for infinity |
| "expiration_interval" | The time until a document expires (if the job is "continuous"), in milliseconds, or "infinite" for infinity |
| "reseed_interval" | The time between reseeding operations (if the job is "continuous"), in milliseconds, or "infinite" for infinity |
| "hopcount" | An array of hopcount objects, describing the link types and associated maximum hops permitted for the job |
| "schedule" | An array of schedule objects, describing when the job should be started and run |
| "pipelinestage" | An array of pipelinestage objects, describing what the transformation pipeline is |
| "notificationstage" | An array of notificationstage objects, describing what the notifications are |

Each pipelinestage object has the following fields:

| Field | Meaning |
| --- | --- |
| "stage_id" | The unique identifier for the pipeline stage |
| "stage_prerequisite" | The unique identifier for the preceding pipeline stage; may be missing if none |
| "stage_isoutput" | "true" if the stage is an output connection |
| "stage_connectionname" | The connection name for the pipeline stage |
| "stage_description" | A description of the pipeline stage |
| "stage_specification" | The specification string for the pipeline stage |

Each notificationstage object has the following fields:

| Field | Meaning |
| --- | --- |
| "stage_id" | The unique identifier for the notification stage |
| "stage_connectionname" | The connection name for the notification stage |
| "stage_description" | A description of the notification stage |
| "stage_specification" | The specification string for the notification stage |

Each hopcount object has the following fields:

| Field | Meaning |
| --- | --- |
| "link_type" | The connection-type-dependent type of a link for which a hop count restriction is specified |
| "count" | The maximum number of hops allowed for the associated link type, starting at a seed |

Each schedule object has the following fields:

| Field | Meaning |
| --- | --- |
| "timezone" | The optional time zone for the schedule object; if not present the default server time zone is used |
| "duration" | The optional length of the described time window, in milliseconds; if not present, duration is considered infinite |
| "dayofweek" | The optional day-of-the-week enumeration object |
| "monthofyear" | The optional month-of-the-year enumeration object |
| "dayofmonth" | The optional day-of-the-month enumeration object |
| "year" | The optional year enumeration object |
| "hourofday" | The optional hour-of-the-day enumeration object |
| "minutesofhour" | The optional minutes-of-the-hour enumeration object |
| "requestminimum" | Optional flag indicating whether the job run will be minimal or not ("true" means minimal) |

Each enumeration object describes an array of integers using the form:

{"value":[*<integer_list>*]}

Each integer is a zero-based index describing which entity is being specified. For example, for "dayofweek", 0 corresponds to Sunday, etc., and thus "dayofweek":{"value":[0,6]} would describe Saturdays and Sundays.

### Job status objects

The JSON fields of a job status object are as follows:

| Field | Meaning |
| --- | --- |
| "job_id" | The job identifier |
| "status" | The job status, having the possible values: "not yet run", "running", "paused", "done", "waiting", "stopping", "resuming", "starting up", "cleaning up", "error", "aborting", "restarting", "running no connector", and "terminating" |
| "error_text" | The error text, if the status is "error" |
| "start_time" | The job start time, in milliseconds since Jan 1, 1970 |
| "end_time" | The job end time, in milliseconds since Jan 1, 1970 |
| "documents_in_queue" | The total number of documents in the queue for the job |
| "documents_outstanding" | The number of documents for the job that are currently considered 'active' |
| "documents_processed" | The number of documents that in the queue for the job that have been processed at least once |

### Connection-type-specific objects

As you may note when trying to use the above JSON API methods, you cannot get very far in defining connections or jobs without knowing the JSON format of a connection's configuration information, or a job's connection-specific document specification and output specification information. The form of these objects is controlled by the Java implementation of the underlying connector, and is translated directly into JSON, so if you write your own connector you should be able to figure out what it will be in the API. For connectors already part of ManifoldCF, it remains an ongoing task to document these connector-specific objects. This task is not yet underway.

Luckily, it is pretty easy to learn a lot about the objects in question by simply creating connections and jobs in the ManifoldCF crawler UI, and then inspecting the resulting JSON objects through the API. In this way, it should be possible to do a decent job of coding most API-based integrations. The one place where difficulties will certainly occur will be if you try to completely replace the ManifoldCF crawler UI with one of your own. This is because most connectors have methods that communicate with their respective back-ends in order to allow the user to select appropriate values. For example, the path drill-down that is presented by the LiveLink connector requires that the connector interrogate the appropriate LiveLink repository in order to populate its path selection pull-downs. There is, at this time, only one sanctioned way to accomplish the same job using the API, which is to use the appropriate "*connection_type*/execute/*type-specific_command*" command to perform the necessary functions. Some set of useful functions has been coded for every appropriate connector, but the exact commands for every connector, and their JSON syntax, remains undocumented for now.

### File system connector

The file system connector has no configuration information, and no connector-specific commands. However, it does have document specification information. The information looks something like this:

{"startpoint":[{"_attribute_path":"c:\path_to_files","include":[{"_attribute_type":"file","_attribute_match":"*.txt"},{"_attribute_type":"file","_attribute_match":"*.doc"\,"_attribute_type":"directory","_attribute_match":"*"],"exclude":["*.mov"]]}

As you can see, multiple starting paths are possible, and the inclusion and exclusion rules also can be one or multiple.

## Control via Commands

For script writers, there currently exist a number of ManifoldCF execution commands. These commands are primarily rich in the area of definition of connections and jobs, controlling jobs, and running reports. The following table lists the current suite.

| Command | What it does |
| --- | --- |
| org.apache.manifoldcf.agents.DefineOutputConnection | Create a new output connection |
| org.apache.manifoldcf.agents.DeleteOutputConnection | Delete an existing output connection |
| org.apache.manifoldcf.agents.DefineTransformationConnection | Create a new transformation connection |
| org.apache.manifoldcf.agents.DeleteTransformationConnection | Delete an existing transformation connection |
| org.apache.manifoldcf.authorities.ChangeAuthSpec | Modify an authority's configuration information |
| org.apache.manifoldcf.authorities.CheckAll | Check all authorities to be sure they are functioning |
| org.apache.manifoldcf.authorities.DefineAuthorityConnection | Create a new authority connection |
| org.apache.manifoldcf.authorities.DeleteAuthorityConnection | Delete an existing authority connection |
| org.apache.manifoldcf.authorities.DefineMappingConnection | Create a new mapping connection |
| org.apache.manifoldcf.authorities.DeleteMappingConnection | Delete an existing mapping connection |
| org.apache.manifoldcf.crawler.AbortJob | Abort a running job |
| org.apache.manifoldcf.crawler.AddScheduledTime | Add a schedule record to a job |
| org.apache.manifoldcf.crawler.ChangeJobDocSpec | Modify a job's specification information |
| org.apache.manifoldcf.crawler.DefineJob | Create a new job |
| org.apache.manifoldcf.crawler.DefineRepositoryConnection | Create a new repository connection |
| org.apache.manifoldcf.crawler.DeleteJob | Delete an existing job |
| org.apache.manifoldcf.crawler.DeleteRepositoryConnection | Delete an existing repository connection |
| org.apache.manifoldcf.crawler.ExportConfiguration | Write the complete list of all connection definitions and job specifications to a file |
| org.apache.manifoldcf.crawler.FindJob | Locate a job identifier given a job's name |
| org.apache.manifoldcf.crawler.GetJobSchedule | Find a job's schedule given a job's identifier |
| org.apache.manifoldcf.crawler.ImportConfiguration | Import configuration as written by a previous ExportConfiguration command |
| org.apache.manifoldcf.crawler.ListJobStatuses | List the status of all jobs |
| org.apache.manifoldcf.crawler.ListJobs | List the identifiers for all jobs |
| org.apache.manifoldcf.crawler.PauseJob | Given a job identifier, pause the specified job |
| org.apache.manifoldcf.crawler.RestartJob | Given a job identifier, restart the specified job |
| org.apache.manifoldcf.crawler.RunDocumentStatus | Run a document status report |
| org.apache.manifoldcf.crawler.RunMaxActivityHistory | Run a maximum activity report |
| org.apache.manifoldcf.crawler.RunMaxBandwidthHistory | Run a maximum bandwidth report |
| org.apache.manifoldcf.crawler.RunQueueStatus | Run a queue status report |
| org.apache.manifoldcf.crawler.RunResultHistory | Run a result history report |
| org.apache.manifoldcf.crawler.RunSimpleHistory | Run a simply history report |
| org.apache.manifoldcf.crawler.StartJob | Start a job |
| org.apache.manifoldcf.crawler.WaitForJobDeleted | After a job has been deleted, wait until the delete has completed |
| org.apache.manifoldcf.crawler.WaitForJobInactive | After a job has been started or aborted, wait until the job ceases all activity |
| org.apache.manifoldcf.crawler.WaitJobPaused | After a job has been paused, wait for the pause to take effect |

## Control by direct code

Control by direct java code is quite a reasonable thing to do. The sources of the above commands should give a pretty clear idea how to proceed, if that's what you want to do.

## Caveats

The above commands know nothing about the differences between connection types. Instead, they deal with configuration and specification information in the form of XML documents. Normally, these XML documents are hidden from a system integrator, unless they happen to look into the database with a tool such as psql. But the API commands above often will require such XML documents to be included as part of the command execution.

This has one major consequence. Any application that would manipulate connections and jobs directly cannot be connection-type independent - these applications must know the proper form of XML to submit to the command. So, it is not possible to use these command APIs to write one's own UI wrapper, without sacrificing some of the repository independence that ManifoldCF by itself maintains.
