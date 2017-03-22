# Delete a job
This API alows deleting an existing job, identified by its ID

**URL** 
```
DELETE /api/job/<JOB_ID>
```

`JOB_ID` should be a valid job `id`.

**Output**

This API doesn't have any output

**Response codes**

| Status Code  | Description |
| ------------ | ------------- |
| 200  | The deletion has been made successfully |
| 404  | **TBD**: The job is unknown |
| 500  | An expected error occured |

**How to use it**

```
curl -XDELETE http://<CORTEX_SERVER>:<CORTEX_PORT>/api/job/<JOB_ID>
```