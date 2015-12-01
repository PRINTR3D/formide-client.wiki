### `GET` /db/files
**Description:** Get a list of file uploaded by user or used apps.

**Parameters:**
[pagination](https://github.com/PRINTR3D/formide-api/wiki/Api-Pagination),
[selection](https://github.com/PRINTR3D/formide-api/wiki/Api-Selection)

**Response:** Includes information about the client (app) that uploaded the file and an array of image hashes.

```js
[
  {
    "createdBy": {
      "email": "admin@local",
      "isAdmin": true,
      "isOwner": false,
      "createdAt": "2015-11-06T13:25:54.256Z",
      "updatedAt": "2015-11-06T13:25:54.256Z",
      "id": 1
    },
    "prettyname": "bunny.stl",
    "filename": "bunny.stl",
    "filesize": "148084",
    "filetype": "text/stl",
    "hash": "3e01be25-50ea-433b-bff2-b3f28fe20395",
    "folder": "/",
    "createdAt": "2015-11-29T13:20:02.495Z",
    "updatedAt": "2015-11-29T13:20:02.495Z",
    "id": 1,
    "printJobs": [
      { PRINTJOB }
    ]
  }
]
```

### `GET` /db/files/:id
**Description:** Get info about a single file.

**Response:** Includes information about the client (app) that uploaded the file and an array of image hashes.

```js
{
  "createdBy": {
    "email": "admin@local",
    "isAdmin": true,
    "isOwner": false,
    "createdAt": "2015-11-06T13:25:54.256Z",
    "updatedAt": "2015-11-06T13:25:54.256Z",
    "id": 1
  },
  "prettyname": "bunny.stl",
  "filename": "bunny.stl",
  "filesize": "148084",
  "filetype": "text/stl",
  "hash": "3e01be25-50ea-433b-bff2-b3f28fe20395",
  "folder": "/",
  "createdAt": "2015-11-29T13:20:02.495Z",
  "updatedAt": "2015-11-29T13:20:02.495Z",
  "id": 1,
  "printjobs": [
    { PRINTJOB }
  ]
}
```

### `PUT` /db/files/:id
**Description:** Edit file info.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| prettyname | String | Filename that appears on the file page. |
| folder | String | Which folder to put the file in (used by files page to create folder structure). |

**Response:**

```js
{
	"message": "File updated",
	"file": { FILE }
}
```

### `DELETE` /db/files/:id
**Description:** Delete user modelfile. Also deletes public entry of modelfile if relevant.

**Response:**

```js
{
	"message": "File deleted",
}
```