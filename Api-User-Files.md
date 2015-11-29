### `GET` /db/files ✔︎
**Description:** Get a list of file uploaded by user or used apps.

**Scope:** resource.read

**Parameters:**
[pagination](https://github.com/PRINTR3D/formide-api/wiki/Api-Pagination),
[selection](https://github.com/PRINTR3D/formide-api/wiki/Api-Selection)

**Response:** Includes information about the client (app) that uploaded the file and an array of image hashes.

```js
[
	{
		"createdBy": 2,
		"client": {
			"name": "POSTMAN",
			"redirectURI": "https://www.getpostman.com/oauth2/callback",
			"clientId": "626d80ca-c133-4273-9d07-2845d7a67c6c",
			"createdAt": "2015-10-15T18:50:00.146Z",
			"updatedAt": "2015-10-27T11:55:03.408Z",
			"id": 1,
			"owner": 2,
			"type": "formide",
			"entryPoint": "index.html",
			"published": 2
	    },
		"hash": "46ea3307-d887-4bff-bfbb-7c00f8bd2fda",
		"prettyname": "White_House.stl",
		"filename": "White_House.stl",
		"filetype": "text/stl",
		"filesize": "0",
		"folder": "/",
		"public": false,
		"downloads": "0",
		"createdAt": "2015-10-28T10:33:52.942Z",
		"updatedAt": "2015-10-28T10:33:52.942Z",
		"id": 1,
		"images": [
		    "46ea3307-d887-4bff-bfbb-7c00f8bd2fdb",
		    "46ea3307-d887-4bff-bfbb-7c00f8bd2fdc"
		]
	}
]
```

### `GET` /db/files/:id ✔︎
**Description:** Get info about a single file.

**Scope:** resource.read

**Response:** Includes information about the client (app) that uploaded the file and an array of image hashes.

```js
{
	"createdBy": 2,
	"client": {
		"name": "POSTMAN",
		"redirectURI": "https://www.getpostman.com/oauth2/callback",
		"clientId": "626d80ca-c133-4273-9d07-2845d7a67c6c",
		"createdAt": "2015-10-15T18:50:00.146Z",
		"updatedAt": "2015-10-27T11:55:03.408Z",
		"id": 1,
		"owner": 2,
		"type": "formide",
		"entryPoint": "index.html",
		"published": 2
    },
	"hash": "46ea3307-d887-4bff-bfbb-7c00f8bd2fda",
	"prettyname": "White_House.stl",
	"filename": "White_House.stl",
	"filetype": "text/stl",
	"filesize": "0",
	"folder": "/",
	"public": false,
	"downloads": "0",
	"createdAt": "2015-10-28T10:33:52.942Z",
	"updatedAt": "2015-10-28T10:33:52.942Z",
	"id": 1,
	"images": [
	    "46ea3307-d887-4bff-bfbb-7c00f8bd2fdb",
	    "46ea3307-d887-4bff-bfbb-7c00f8bd2fdc"
	]
}
```

### `PUT` /db/files/:id ✔︎
**Description:** Edit file info.

**Scope:** resource.write

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| prettyname | String | Filename that appears on the file page. |
| folder | String | Which folder to put the file in (used by files page to create folder structure). |
| images | Array | Array of image IDs. It's advised no to send random IDs here but only change the order of them. |
| tags | Array | Tags to make searching for files easier. |
| description | Array | File description. |
| public | Array | Make the file public or not. Public files appear in the discover section of the platform. |

**Response:**

```js
{
	"message": "File updated",
	"file": { FILE_OBJECT }
}
```

### `DELETE` /db/files/:id ✔︎
**Description:** Delete user modelfile. Also deletes public entry of modelfile if relevant.

**Scope:** resource.write

**Response:**

```js
{
	"message": "File deleted",
}
```


### `POST` /db/files/:id/images/base64
**Description:** Upload a new base64 based image (from the 3D SDK). Only accepts png's for now.

**Scope:** resource.write

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| filename | String | pretty name of the uploaded image |
| file | String | the actual image contents as base64 string. Should start with with `data:image/png;base64,` |

**Response:**

```

```


### `DELETE` /db/files/:id/images/:imageId
**Description:** Delete an image from a modelfile.

**Scope:** resource.write

**Response:**

```

```
