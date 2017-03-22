# Wait and Get job report
This API is almost the same as [Get Job Report API](Get-job-report-API) but introduces an async behavior. It means that this API can wait an amount of time until the job completes. It also support a timeout parameter.

Instead of returning the details of an in progress job, it will wait until it finishes and the returns the report.

**URL** 
```
GET /api/job/<JOB_ID>/waitreport
```

`JOB_ID` should be a valid job `id`.

**Output**

Same output as [Get Job Report API](Get-job-report-API)

**How to use it**

```
curl http://<CORTEX_SERVER>:<CORTEX_PORT>/api/job/<JOB_ID>/waitreport
```