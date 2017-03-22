# List jobs
This API returns a list of analysis jobs.

**URL** 
```
GET /api/job
```

**Input**

This API supports a list of filters and pagination params to be provided as query parameters

| Query Parameter  | Default value | Description |
| ------------ | ------------- | ------------- |
| dataTypeFilter  | Empty  | A datatype value: ip, domain, hash etc...  |
| dataFilter  | Empty | A string representing a part of an observable value. Could be an IP or part of an IP, or a demain, url etc... |
| analyzerFilter  | Empty | An analyzer ID  |
| start  | 0  | A number representing the index of the page start |
| limit  | 10  | A number representing a page size |

*Example*
```
GET /api/job?analyzerFilter=Abuse_Finder_1_0&dataTypeFilter=domain&dataFilter=.com&start=0&limit=50
```

should return the list of Abuse_Finder jobs run on domains including

**Output**

Returns a JSON array representing a list of analyzers. Each analyzer includes the following attributes

| Attribute  | Type | Description |
| ------------ | ------------- | ------------- |
| id  | String  | The job id |
| analyzerId  | String| The analyzer's id |
| status  | String  | The job's status. one of `Success`, `InProgress`, `Failure` |
| date  | Number  | A timestamp, the job's start date |
| artifact  | Object  | The observable details |

*Example*

```json
[
  {
    "id": "OsmbnQJGmeCgvDxP",
    "analyzerId": "OTXQuery_1_0",
    "status": "Failure",
    "date": 1490194495264,
    "artifact": {
      "data": "8.8.8.8",
      "attributes": {
        "dataType": "ip",
        "tlp": 2
      }
    }
  },
  {
    "id": "c9uZDbHBf32DdIVJ",
    "analyzerId": "MaxMind_GeoIP_2_0",
    "status": "Success",
    "date": 1490194495262,
    "artifact": {
      "data": "8.8.8.8",
      "attributes": {
        "dataType": "ip",
        "tlp": 2
      }
    }
  },
  {
    "id": "OcFlZbLNNUsIiJZq",
    "analyzerId": "HippoMore_1_0",
    "status": "InProgress",
    "date": 1490194495259,
    "artifact": {
      "data": "8.8.8.8",
      "attributes": {
        "dataType": "ip",
        "tlp": 2
      }
    }
  }
]
```

**How to use it**

```
curl http://<CORTEX_SERVER>:<CORTEX_PORT>/api/job
```

or

```
curl 'http://<CORTEX_SERVER>:<CORTEX_PORT>/api/job?start=0&limit=100'
```