### `GET` /files/download
**Description:** Download an uploaded file. Only user uploaded files can be downloaded again.

**Scope:** resource.read

**Parameters:**

| **name** | **type** | **details** |
|:---|:---|:---|
| id | String | ID of file you want to download |
| hash | String | Hash of file you want to download |
| encoding | String | Optional parameter to get file back with certain encoding. Accepted encodings are: `base64` |

**Response:**
The response is a direct stream download of the file contents. Can be binary data from an STL or plain text (ascii) data from an STL or Gcode file.