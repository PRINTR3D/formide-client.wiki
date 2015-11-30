### `GET` /db/files
**Description:** Get a list of file uploaded by user or used apps.

**Parameters:**
[pagination](https://github.com/PRINTR3D/formide-api/wiki/Api-Pagination),
[selection](https://github.com/PRINTR3D/formide-api/wiki/Api-Selection)

**Response:** Includes information about the client (app) that uploaded the file and an array of image hashes.

```js
[
	{
		"createdBy": 2,
		"hash": "46ea3307-d887-4bff-bfbb-7c00f8bd2fda",
		"prettyname": "White_House.stl",
		"filename": "White_House.stl",
		"filetype": "text/stl",
		"filesize": "0",
		"folder": "/",
		"createdAt": "2015-10-28T10:33:52.942Z",
		"updatedAt": "2015-10-28T10:33:52.942Z",
		"id": 1
	}
]
```

### `GET` /db/files/:id
**Description:** Get info about a single file.

**Response:** Includes information about the client (app) that uploaded the file and an array of image hashes.

```js
{
	"createdBy": 2,
	"hash": "46ea3307-d887-4bff-bfbb-7c00f8bd2fda",
	"prettyname": "White_House.stl",
	"filename": "White_House.stl",
	"filetype": "text/stl",
	"filesize": "0",
	"folder": "/",
	"createdAt": "2015-10-28T10:33:52.942Z",
	"updatedAt": "2015-10-28T10:33:52.942Z",
	"id": 1
}
```

### `PUT` /db/files/:id
**Description:** Edit file info.

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| prettyname | String | Filename that appears on the file page. |
| folder | String | Which folder to put the file in (used by files page to create folder structure). |
| tags | Array | Tags to make searching for files easier. |
| description | Array | File description. |

**Response:**

```js
{
	"message": "File updated",
	"file": { FILE_OBJECT }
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