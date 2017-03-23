This API call is almost the same as [Get Job Report API](Get-job-report-API) but introduces an asynchronous behavior. It means that this API can wait for a given amount of time until the job completes. It also supports a timeout parameter.

Instead of returning the details of an in-progress job, it will wait until it finishes then returns the report, provided it doesn't timeout.

**URL** 
```
GET /api/job/<JOB_ID>/waitreport
```

`JOB_ID` must be a valid job `id`.

**Output**

Same output as [Get Job Report API](Get-job-report-API).

**How to use it**

```
curl http://<CORTEX_SERVER>:<CORTEX_PORT>/api/job/<JOB_ID>/waitreport
```