```
.
```

Here, in the back-end root directory, we find:
* Configuration files
  * `package.json`, which configures the Node.js project
  * `.eslintrc.js`, which configures linting with `ESLint`
  * `.prettierrc.js`, which configures code formatting with `Prettier`
* Documentation (`ReadMe.md` and `api.guide.md`)
* Docker file (`api.Dockerfile`) and Docker Compose files (`docker-compose-backend.yml`and `docker-compose-db.yml`)

├── database

│   ├── conf

│   └── ontology

```
└── src
```

Within the `src` directory and its sub-directories, we find the code that sets up **routing**, **query generation**, **database interfacing**, **authorization**, **CSV parsing** and **goal distance calculation**, as well as **type definitions** and **unit tests**. In other words, the entire back-end except the database itself.

The main item of interest in the `src` directory is the `index.ts`, which serves as the **entry point** for this portion of the back-end. This file 
* **Initializes `Express`**
  * Configures it to **use CORS** and **bodyParser** 
    * ⚠️ bodyParser is now **deprecated** and included by default in Express. Remove ASAP ⚠️
  * Sets up the **API endpoint** root, `/api`
* Starts up the server and makes it **listen** to the chosen PORT. The default value for **PORT is 3001**.

It also contains the `config.ts` file, which configures `dotenv`, sets the `PORT` constant and sets constants related to `GraphDB` usage.

```
    ├── auth
```

/* IGNORING THIS ONE (for now at least) */


```
    ├── common
```

`database.ts` contains a collection of **database utility functions** which are used by the functions in both `database/queries` and `database`. These functions are:

- `getCorrelationIndexFromRecord(record): number` returns a number between 0 and 3 based on the set correlation attribute. It checks for High first, and returns 3 if this attribute is present. Then it proceeds to check for Moderate, returning 2, and Low, returning 1. If none of these are present, 0 is returned.
  - ⚠️ Note that the scale (1-3) is different than the -3 to 3 scale used in `Edge` ⚠️
- `parseNameFromClassId(string): Prefix|null` takes a class ID and attempts to extract a name from it using a regex constant. A `Prefix` is returned if the match succeeds, `null` otherwise.
- `parsePrefixFromClassId(string): Prefix|null` takes a class ID and attempts to extract a prefix and IRI from it using two regex constants. A `Prefix` is returned if both of these can be extracted, `null` otherwise.
- `mapIdToOntologyEntity(string): OntologyEntity|null` uses `parseNameFromClassId` and `parsePrefixFromClassId` to return an `OntologyEntity` consisting of `prefix`, `name` and the class ID. `null` is returned if the underlying calls do not succeed.
- `mapIdToNode(id: string, correlation?: number, type?: string): Node | null` is an extension of `mapIdToOntologyEntity`, which returns a `Node` with `type` (default: `'undefined'`) and `correlation` (default: `0`), in addition to the `OntologyEntity` fields. 
- `mapIdToEdge = (id: string): Edge | null` returns an `Edge` based on a supplied class ID, and `null` if the underlying matching calls do not succeed. The function calls `mapIdOntoOntologyEntity` and sets `correlation` based on the included "correlation marker" in `name`, defaulting to `0`. The scale goes from -3 (=`HøyT`) to 3 (=`HøyK`).
- `mapRecordToOntology = (record: Record): Ontology` returns an `Ontology` given a `Record`. It sets `Subject` using `mapIdToNode(record.Subject)`, if possible, and `Object` using `mapIdToNode(Record.Object)`, if possible. Both values default to `null`. Finally, `Predicate` is set using `MapIdToEdge(Record.Predicate)`.
  - ⚠️ **Understanding** this function seems to be **essential** to understand how the core of the program operates ⚠️
- `mapRecordToObject = (record: Record): Node | null` returns a `Node` given a `Record`. In order to do this, `correlationIndex` is extracted from the `Record`, and then the `Object` is constructed using `Record.Object` and `correlationIndex`. It defaults to `null`.
- `mapRecordToSubject = (record: Record): Node | null` extracts the `Subject` from a `Record`, defaulting to `null`.
- `parseOntologyEntityToQuery = (entity: OntologyEntity): string` creates a string representation of an `OntologyEntity`.
- `parsePrefixesToQuery = (...prefixes: Prefix[]): string` creates a string representation of list of `Prefix`-es. 
- `addEntityToNullFields = (ontology: Ontology, entity: Node): Ontology` returns a new `Ontology` where the `Subject` and `Object` are replaced by `entity` if they are null, while the `Predicate` field remains untouched. 
- `filterDuplicatePredicates = (ontology: Ontology, _: number, others: Array<Ontology>,): boolean` checks if any of the `Ontology` in `others` contain equal `Subject` and `Object`, but a different `Predicate`, returning `true` if this is the case, **or** if the Predicate has a valid `correlation` value, also returning `true` in this case. 
- `isNotLoopOntology = (ontology: Ontology): boolean` returns `true` if the `Subject` and `Object` fields are **not** equal.
- `isNotNull = <T>(obj: T): boolean` checks if the object is not `null` (duh) **and** if it's not `undefined`.


`router.ts` contains a single function, `verifyRequestQueryParams = (...args: Array<string | number | undefined>)`, which throws an `ApiError` if any of the arguments are `undefined` or `NaN`.

```
    ├── database
```

`index.ts` sets up prefixes and `EnapsoGraphDBClient` constructors initialized with the correct prefixes.

`login.ts` attempts to connect to the database using the `enapso-graphdb-client` using login credentials from the config file. A variable, `isLoggedIn`, is set to `True` if the login attempt succeeds.

Query executors ("getters and setters") that retrieve the correct and finalized query from `/queries` and executes them, returning the result. The majority of the files, whose file names start with either "bulk", "get" or "set" follow this general structure:

```
export default async (in_parameters...) : Promise<> => {
const query = getRelevantQuery(in_paramters);
return DB.query(query, {transform: 'toJSON'}).then((resp) => resp.records);
```

KPI mappings for the U4SSC goals as both a TypeScript array (`u4sscKpiMap.ts`) and a JSON file (`u4ssc_kpi_map.json`).

```
    │   └── queries
```

The files in this folder generate **SPARQL queries**, which are strings. This is done by parsing Each query and file name corresponds to a file in the root database directory (see above), which calls the query file with the corresponding name and executes said query. These files follow this general structure: 

```
export default (query_params ...) : string => {

const prefixString = parsePrefixesToQuery(PREFIXES.SDG, PREFIXES.SCHEMA, PREFIXES.RDFS); // From index

/* Setting additional variables needed for the query, such as dummy data, URIs, fullNodeName, insertStatements, dataseriesVariant. This is highly variable and it depends on the query. */

return '
    $(prefixString)
    hardcoded query string with needed $(variables) inserted';
}
```

    ├── gdc

```
    ├── routes
```

The core of the API, the mappings between function calls and the API endpoints, is contained in this folder. In general, each file, with the exception of `index.ts`, defines several functions within a certain "domain", and assigns these to an Express Router object with the correct HTTP request type, a unique endpoint, and certain callbacks (from the `middleware` folder). These Router objects are then exported so that they can be used by the Express server. For example: `router.post('/get', verifyDatabaseAccess, getGoalDistance);`.

In `index.ts`, **endpoints are assigned** to each corresponding file in the directory with calls on the following form: `router.use('/endpoint', filename);`.

`authorization.ts` takes care of functions related to **login, registration and security**. It sets up three routes:
* `/login` (POST), for user login
* `/add-user` (POST), for user registration
* `/check-token` (POST), for verifying the validity of the JWT token

`data.ts` takes care of **data insertion, retrieval, uploading and deletion**. It sets up the following routes:
* `/insert` (POST), to insert a single piece of data
* `/insert-bulk` (POST), to insert multiple pieces of data
* `/get` (POST), to retrieve a single piece of data (
* `/get-all-dataseries` (POST), to retrieve all data for a single municipality
  * ⚠️ Note that both of the "GET" requests are actually POST requests. This should be examined ⚠️
* `/upload` (POST), to add CSV to the database by uploading it. The library `multer` is used to handle the `multipart/form-data` related to the file uploading.
* `available-years/:municipality` (GET), to retrieve the available years for the specified municipality

`gdc.ts` sets up routes related to **goal distance calculation**. The following routes are set up:
* `/get` (POST), to get the goal distance to a single goal
* `/set-goal` (POST), to insert a single goal. ⚠️ This is currently handled in a *less than ideal way* ⚠️
* `/set-bulk-goals` (POST), to insert multiple goals
* `/upload` (POST), to insert multiple goals by uploading them as a CSV
* `/goals/:municipality` (GET), to get the goals applicable to the selected municipality
* `/correlated-kpis/:indicator` (GET), to get the KPIs which correlate with the selected indicator (**Revise, as I'm on thin ice with this one**)

`municipality.ts` is responsible for the API endpoints used for **getting information about municipalities**, finding **similarily sized municipalities**, and **adding municipalities** to the database. The following routes are set up:
* `/similar/:code`(GET), retrieves municipalities which are similar to the one referenced in the API call
* `/info/:code` (GET), returns information about the selected municipality
* `/all` (GET), returns a list of the codes of all the municipalities in the database
* `/add` (POST), adds a municipality to the database if it doesn't already exist. ⚠️ This is one of several examples of functions which are very inefficiently implemented. However, since this is a prototype, I would argue that we shouldn't focus on optimizing the unless strictly necessary ⚠️

`ontologies.ts` is where API endpoints related to **ontology display and exploration** are contained. Examples include discovering the **relations, contributions and annotations pertaining to a certain class** and **database search** using a regular expression. The following routes are set up:
* `/relations/:classId` (GET), returns all the **relations** belonging to the specified class
* `/subclasses/:classId` (GET), returns all the *subclasses* of the specified class
* `/annotations/:classId` (GET), returns all the **annotations** on the specified class
* `/sustainabilityGoals` (GET), returns all the **sustainability goals** from the ontology
* `/search` (GET), returns the **classes** which match the supplied **regex string**
* `/contributions/:classId` (GET), returns the **contributions** of the supplied class
* `/tradeoff/:classId` (GET), returns the **trade-offs** of the supplied class
* `/developmentarea/:classId` (GET), returns the **development areas** related to the supplied class
* `/subgoals/:classId` (GET), returns the **sub-goals** of the supplied class
* `/checkMunicipalityByCode` (GET), returns the **municipality triple** for the supplied municipality, if it exists. Otherwise ?. ⚠️ How is the municipality code supplied? There is no pattern matching in the URL ⚠️



```
    │   └── middleware
```

`onError.ts` contains functions for handling different types of **errors** related to GraphDB connection, as well as default error handling behavior. The default `onError()` function is called when an error is caught in the routing functions. If the error in question is a GraphDB error, determined using the `isGraphDBError()` function, then `resolveGraphDBErrorMessage()` is called.

`verifyAdminTokens.ts` contains a single, default function which is used to check if the admin token exists, has the right format and is valid. It uses the `verifyAdminToken()` function from `auth` to check the latter. It is called from the routing function when the user attempts to perform an operation which requires admin privileges.

`verifyDatabaseAccess.ts` contains a single, default function which is used to check if the server is currently connected to the database. It's essentially a thin wrapper over the `getLoginStatus()` function from `database`. It is called whenever a user attempts to interact with the database, which is almost every function.

`verifyToken.ts` is similar to `verifyAdminToken`, with the exception that it does not check for admin privileges. See `verifyAdminToken` for more information. 


    ├── tests

    │   └── gdcData

```
    ├── types
```
**_TODO: More about usage and value constraints_**

`errorTypes.ts` contains a single type definition, `ApiError`, which extends the default `Error` type with a single field: `statusCode`, a number corresponding to the relevant HTTP status code. 

`ontologyTypes.ts` contains type interfaces and type definitions for object representations of different ontology concepts and entities, such as `Node`, `SubGoal` and `Record`. The following **interfaces** are defined:

- `Edge` (extends `OntologyEntity`)
  - `correlation`: number (from -3 to 3)

- `Node` (extends `OntologyEntity`)
  - `type`: string
  - `correlation`: number (from -3 to 3)

- `OntologyEntity`
  - `prefix`: Prefix (from `enapso-graphdb-client`)
  - `id`: string
  - `name`: string

- `SubGoal` (extends `Node`)
  - `description`: string


and the following types:

- `Annotation`
  - `label`: string
  - `description`: string
  - `moreInformation`: string (optional)

- `DataPoint`
  - `indicatorId`: string
  - `indicatorName`: string
  - `year`: number
  - `municipality`: string
  - `data`: string or number
  - `isDummy`: boolean
  - `dataSeries?: string

- `Ontology` (all fields are **optional**)
  - `Subject`: Node 
  - `Object`: Node 
  - `Predicate`: Edge 

- `Record` (all fields are **optional**)
  - `Subject`: Node
  - `SubjectLabel`: string
  - `Object`: string
  - `ObjectLabel`: string 
  - `TypeLabel`: string
  - `Predicate`: string
  - `High`: string
  - `Moderate`: string
  - `Low`: string

`routerTypes.ts` contains custom types for extending `Express.Request` and `Express.Response`. In order to create useful extensions, it uses the following custom types:@
- `ClassIdParams`
  - `classId`: string
- `DataSeriesParams`
  - `kpiNumber`: string
- `RegexQueryParams`
  - `search?`: string (optional)
  - `limit?`: number (optional)



These parameter types are then used to create the following custom `Request` types:
- `AnyRequest`, a very permissive request type that is used for middleware to handle any kind of request
- `ClassIdRequest`, a request which only contains `ClassIdParams`
- `DataPointRequest`, a request which only contains a `DataPoint` (from ontologyTypes)
- `DataSeriesRequest`, a request which only contains `DataSeriesParams` (a KPI number)
- `EmptyRequest`, which is just a standard `Request`
- `RegexRequest`, a request which has `RegexQueryParams` as its last array element


and the following custom `Response` types:
- `AnnotationResponse`, a response which contains a single Annotation (from ontologyTypes)
- `AnyResponse`, a very permissive response type that is used for middleware to handle any kind of response
- `EmptyResponse`, which is just a standard `Response`
- `NodeArrayResponse`, a response which contains an Array of Nodes (from ontologyTypes). It represents a list of nodes from the database.
- `OntologyArrayResponse`, a response which contains an Array of Ontologies (from ontologyTypes). It represents a list of ontologies from the database.
- `SetResponse`, a response which contains a single string
- `SingleOntologyResponse`, a response which contains a single Ontology


**_TODO: `gdcTypes.ts`_**


`userTypes.ts` contains two simple type definitions: `hashEntry`, which only contains a `hash` (string), and `Role`, which only contains a `role` (string). 

```
    │   └── innotrade__enapso-graphdb-client
```

`index.d.ts` contains definitions of types and interfaces related to interacting with the `enapso-graphdb-client`. The following **interfaces** are defined:

- `EnapsoGraphDBClientType`:
  - `Endpoint`: (aOptions: EndpointOptions) => void
  - `transformBindingsToResultSet`: (aBindings: any, aOptions: TransformBindingsOptions) => ResultSet
  - `parsePrefixes`: (sparql: string) => Prefix[]
  - `FORMAT_JSON`: Format
  - `FORMAT_JSON_LD`: Format
  - `FORMAT_RDF_XML`: Format
  - `FORMAT_N3`: Format
  - `FORMAT_N_TRIPLES`: Format
  - `FORMAT_N_QUADS`: Format
  - `FORMAT_TURTLE`: Format
  - `FORMAT_TRIX`: Format
  - `FORMAT_TRIG`: Format
  - `FORMAT_BINARY_PDF`: Format
  - `PREFIX_OWL`: Prefix
  - `PREFIX_RDF`: Prefix
  - `PREFIX_RDFS`: Prefix
  - `PREFIX_SESAME`: Prefix
  - `PREFIX_XSD`: Prefix
  - `PREFIX_FN`: Prefix
  - `PREFIX_SFN`: Prefix
  - `PREFIX_PROTONS`: Prefix
  - `PREFIX_ENTEST`: Prefix
  - `PREFIX_ONTOFN`: Prefix
  - `PREFIX_SPIF`: Prefix
  - `PREFIX_APROPF`: Prefix
  - `PREFIX_ALIST`: Prefix

- `Format`
  - `name`: string
  - `type`: string
  - `extension`: string

- `Prefix`
  - `prefix`: string
  - `iri`: string

- `ResultSet`
  - `total`: number
  - `success`: boolean
  - `records`: any[]

and the following **types**:

- `EndpointOptions`
  - `baseURL`: string
  - `repository`: string
  - `prefixes`: Prefix[]
  - `queryPath`: string (optional)
  - `updatePath`: string (optional)
  - `queryURL`: string (optional)
  - `updateURL`: string (optional)
  - `defaultContext`: string (optional)
  - `transform`: string (optional)

- `GraphDBError`
  - `statusCode`: number
  - `message`: string
  - `success`: boolean

.- `LoginResponse`
  - `statusCode`: number
  - `message`: string
  - `success`: boolean

⚠️ `GraphDBError` and `LoginResponse` are identical. Consider "merging" them ⚠️

- `TransformBindingOptions`
  - `dropPrefixes`: boolean



    └── utils
