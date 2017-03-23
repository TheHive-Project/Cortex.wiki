
If you are using [TheHive](https://github.com/CERT-BDF/TheHive) as a SIRP (Security Incident Response Platform), you don't need to master the Cortex REST API. If you have a different SIRP or would like to interface other tools with Cortex, please read on.

## TL;DR
The current Cortex version doesn't require authentication and all API call results are provided in JSON format.

## Available API Calls

- [List analyzers](API-List-analyzers)
- [Get an analyzer's definition](API-Get-analyzer)
- [List analyzers for a given datatype](API-Get-analyzer-by-type)
- [Run an analyzer](API-Run-analyzer)
- [List jobs](API-List-jobs)
- [Get a job definition](API-Get-job)
- [Delete a job](API-Delete-job)
- [Get a job report](API-Get-job-report)
- [Wait and get a job report](API-Wait-get-job-report)
