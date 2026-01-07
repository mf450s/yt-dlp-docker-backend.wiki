# API Endpoints
## Download
Downloads content from a URL using a specified configuration.

### Request
POST: `/api/ytdlp/download?confname=confname`
> confname must be a valid config file name

Body: `"url"`

Content-Type: `application/json`

### Responses
#### `202 Accepted`

Download started async in background.

Returns `message`: "Download started"

Returns `url`: input url

Returns `config`: input confName

Returns `correlationId`

#### `400 Bad Request`

Config with name `confname` was not found. 

Returns `error`: "Configuration '{confName}' not found."

Returns `correlationId`

## Configs, cookies
### Get name of all configs, cookies

GET `/api/{config, cookies}/`

#### Response

`200 Ok`: Returns all file names, e.g:

```
[
  "standard",
  "not standard",
  "also-not-standard"
]
```

### CRUD Operations on specific configs, cookies
POST, GET, PATCH, DELETE `/api/{config, cookie}/{fileName}`

#### Responses

##### POST
New content must be in the body.

201 Created: New file `fileName` created.

Returns: {name = `filename`, message, correlationId}

409 Conflict: Configlefile `fileName` could not be created.

Returns: {error, correlationId}

Probably file with name `fileName` already exists. 

##### GET

200 Ok: Returns filecontent as string.

404 NotFound: File with name `fileName` not found.

Returns: {error, correlationId}

##### PATCH

New content must be in body. 

200 Ok: Content was updated, returns updated content

404 NotFound: Content couldnt be updated, file probably doesnt exist.

Returns: {error, correlationId}

##### DELETE
204 NoContent: File `fileName` was deleted successfully.

404 NotFound: File with name `fileName` not found.

Returns: {error, correlationId}