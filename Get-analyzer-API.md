# Get analyzer details
This API returns the details of a given analyzer, identified by its ID

**URL** 
```
GET /api/analyzer/<ANALYZER_ID>
```

`ANALYZER_ID` should be a valid anayzer `id`.

**Output**

Returns a JSON object representing an analyzer, with the following attributes

| Attribute  | Type | Description |
| ------------ | ------------- | ------------- |
| id  | String  | The analyzer's identifier  |
| name  | String| The analyzer's name  |
| version  | String  | The analyzer's version  |
| dataTypeList  | String[]  | An array of the observable datatypes that the analyzer can analyze  |

*Example*

```json
{
  "name": "File_Info",
  "version": "1.0",
  "description": "Parse files in several formats such as OLE and OpenXML to detect VBA macros, extract their source code, generate useful information on PE, PDF files and much more.",
  "dataTypeList": [
    "file"
  ],
  "id": "File_Info_1_0"
}
```

**How to use it**

```
curl http://<CORTEX_SERVER>:<CORTEX_PORT>/api/analyzer/<ANALYZER_ID>
```