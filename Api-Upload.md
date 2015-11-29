### `POST` /files/upload ✔︎
**Description:** Upload a new file. Accepts STL and Gcode up till 500MB.

**Scope:** resource.write

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| file | Multipart file | Multipart/formdata item of type `file` |

**Response:**

```js
{
  "message": "File uploaded",
  "uploadedFile": {
    "user": 2,
    "client": 1,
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
    "id": 1
  }
}
```

### `POST` /files/upload/url
**Description:** Upload a file from a remote URL.

### `POST` /files/upload/geometry
**Description:** Upload three.js geometry data to create a binary STL file from.
