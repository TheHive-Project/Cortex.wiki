This is a placeholder for the upcoming documentation that will show you how to create an analyzer. In the meantime, please do not hesitate to look at the [existing analyzers](https://github.com/CERT-BDF/Cortex-analyzers) to learn how they work and ask questions on our [user forum](https://groups.google.com/a/thehive-project.org/forum/#!topic/users).

# Overview
The main goal of Cortex is to run analysis on a given observable, defined by its data type, and a value. This observable could be of any type: IP, domain, URL, email, File... 

The programs that Cortex invokes to analyze the given observables are called **Analyzers**. An **Analyzer** could be written in any programming language, but needs to be made available and executable.

# Create a basic analyzer
From a technical point of view, a minimal **analyzer** would be defined by:
- A JSON descriptor file
- An executable script (actually all the analyzers defined by Cortex are written in *Python*)

Within this document we will describe the anatomy of **analyzers** using [Hippocampe_More](https://github.com/CERT-BDF/Cortex-Analyzers/tree/master/analyzers/Hippocampe) as an example.

Our **analyzer** will be defined inside a folder called `Hippocampe`, note the convention we voted for: the analyzer's folder is named as the product to be used. (Example: MISP, MaxMind, PassiveTotal, DomainTools...)

## Analyzer's descriptor file
A JSON file defining the **analyzer**'s metadata. By convention we name it `<PRODUCT_NAME>_<SERVICE_NAME>.json`, for example: `Hippocampe_more.json` and `Hippocampe_hipposcore.json`

The structure of this file is described by the table bellow:

| Attribute  | Type | Description |
| ------------ | ------------- | ------------- |
| name | String, `REQUIRED` | The analyzer's name |
| version | String `REQUIRED` | The analyzer's version |
| description | String `REQUIRED`| The analyzer's description |
| dataTypeList | String[] `REQUIRED` | An array of string, listing the observable data types that could be analyzed |
| command | String `REQUIRED` | The command to invoke the analyzer's script. It should be relative to the root directory that contain all the analyzers folders |
| baseConfig* | String `OPTIONAL` | The name of the configuration attribute defined in Cortex configuration file |
| config* | Object `OPTIONAL` | A config object that will be passed to the analyzer's command |

**Note**: Fields marked with (*) will be described in depth later in this document. 

**Example**
```json
{
    "name": "HippoMore",
    "version": "1.0",
    "description": "Hippocampe detailed report: provides the last detailed report for an IP, domain or a URL",
    "dataTypeList": ["ip", "domain", "fqdn", "url"],
    "baseConfig": "Hippocampe",
    "config": {
        "check_tlp": false,
        "max_tlp":3,
        "service": "more"
    },
    "command": "Hippocampe/hippo.py"
}
```


## Analyzer's script file
Must be an executable script that Cortex runs using the `command` provided withtin the descriptor JSON file. The script could be written in any programming language, as long as it could be executed using a shell command.

When running the analyzer's script file, Cortex provides some input data through the standard input, and expects an output through the standard output.

### Analyzer's input
In Cortex, we distinguish two types of observables: 
- File observables 
- Valued observables. 

The content that Cortex sends to analyzers, as input, depends on the observable type.

*Note*: When using Cortex with TheHive, we introduce some output conventions that allow us to normalize the way, TheHive displays the analysis reports. 

#### Input for valued observable
The input has the following structure:

```json
{ 
    "dataType": "ip", 
    "data": "8.8.8.8", 
    "config": {}
}
```

The following table explains the input's JSON schema

| Attribute  | Type | Description |
| ------------ | ------------- | ------------- |
| dataType | String, `REQUIRED` | The observables's type |
| data | String `REQUIRED` | The observable's value |
| config* | Object `OPTIONAL` | A config object, representing analyzer's options and parameters |


#### Input for files observables
The input has the following structure:
```json
{ 
    "dataType": "file", 
    "attachment": {
        "name": "<file.extension>"
    },
    "file": "/path/to/file/observable",
    "config": {}
}
```

The following table explains the input's JSON schema

| Attribute  | Type | Description |
| ------------ | ------------- | ------------- |
| dataType | String, `REQUIRED` | The observables's type |
| file | String `REQUIRED` | The observable's file path |
| attachment.name | String `OPTIONAL` | The observable's file name |
| config* | Object `OPTIONAL` | A config object, representing analyzer's options and parameters |

#### Analyzer's `config` object
An **analyzer** can define a default configuration object in the the descriptor file. Cortex can override or add some/more config properties using the Cortex's configuration file.

Based on that, the `config` object passed to the analyzer's script, results from the merge of three objects:
- the `config` object defined in the analyzer's descriptor file (defines the default values of the analyzer's config) 
- the `baseConfig` object defined in the Cortex's configuration file using the `analyzer.config.<baseConfig>` property (used to hold sensitive properties like API keys, or credentials)
- the *global* analyzers' configuration defined in the Cortex's configuration file using `analyzer.config.global` (generally contains proxies config)


### Analyzer's output
The output from Cortex could technically be... any JSON object. That said, Cortex's UI might rely on a specific attribute to decide if the job failed or succeded. The property is named `success` and must be a Boolean value.

In the existing analyzers we tried to stick to some conventions where we defined the following formats.

#### Successfull analysis case
```json
{
    "success": true,
    "summary": {},
    "artifacts": [],
    "full": {}
}
```

The following table explains the output's JSON conventions

| Attribute  | Type | Description |
| ------------ | ------------- | ------------- |
| success | Boolean `REQUIRED` | The analysis success flag |
| summary | Object `OPTIONAL` | The analysis summary, a small report |
| full | Object `REQUIRED` | The analysis complete report |
| artifacts | Array[`<Artifact>`] `OPTIONAL` | An array of artifacts discovered by the analyzer |

The `<Artifact>` object has the following structure:

| Attribute  | Type | Description |
| ------------ | ------------- | ------------- |
| type | String `REQUIRED` | The artifact data type |
| value | String `REQUIRED` | The artifact value |

**Note**: the `artifacts` array will be used, in the future, by TheHive to display/import the extracted artifacts from an analysis report.

#### Failure analysis case
```json
{
    "success": false,
    "errorMessage": ""
}
```

# Cortexutils Library
`cortexutils` is a Python library, available on `pip`. It provides a Python class that facilitate the creation of analyzer script files.
It includes an abstract `Analyzer` class that a developer might inherit and override. It also provide some methods to quickly format the output to be compliant with the JSON schema expected by TheHive.

To create an analyzer classe, developers have to:

- Create a subclass of `cortexutils.analyzer.Analyzer`
- Override the constructor, call the super constructor and if needed, read the specific analyzer's options (read specific config properties from the config object)
- Override the `run` method. It must either return a report, using the `report` method or un error using the `error`method. If `run`is not overriden, the analyzer returns an empty report.
- Optionnally override the `summary` method. It should return a JSON object representing a sumary of the analyzer report. If not overriden, the analyzer returns an empty summary
- Optionnally override the `artifacts` method. It should return a JSON array represneting a list of `artifact` objects (as described above). If not overriden, the analyzer returns the result of an ioc-parser, ran onver the full JSON report.

Bellow is an example of a basic analyzer that can handle IPs and Domains:

```python
#!/usr/bin/env python
# encoding: utf-8

from cortexutils.analyzer import Analyzer

# Define analyzer's class
class BasicExampleAnalyzer(Analyzer):
    # Analyzer's constructor
    def __init__(self):
        # Call the constructor of the super class
        Analyzer.__init__(self)

        # Read specific config options
        self.optional_prop = self.getParam('config.optional_prop', '')
        self.required_prop = self.getParam('config.required_prop', None, 'Error: Missing required_prop')

    # Override the report method. This is the analyzer's entry point
    def run(self):
        # Put your analyzer's logic here
        result = {}

        # This is just an example
        if self.data_type == 'ip':
            result['findings'] = ['1.1.1.1', '2.2.2.2', '3.3.3.3']
        elif self.data_type == 'domain':
            result['findings'] = ['domain1.com', 'domain2.com', 'domain3.com']
        else:
            return self.error('Unsupported observable data type')

        # Return the report
        return self.report(result)

    # Override the summary method
    def summary(self, raw_report):
        return {
            'count': len(raw_report['findings'])
        }

    # Override the artifacts method
    def artifacts(self, raw_report):
        result = []
        if 'findings' in raw_report:            
            for item in raw_report['findings']:
                result.append({'type': self.data_type, 'value': item})            

        return result
    
# Invoke the analyzer
if __name__ == '__main__':
    BasicExampleAnalyzer().run()

```

To call this analyzer, we can run the collowing command

```
python sample-analyzer.py <<< '{
    "dataType":"ip", 
    "data": "8.8.8.8", 
    "config":{
        "required_prop": "anyvalue"
    }
}'
```

This will result to the following output:

```json
{
   "success" : true,
   "artifacts" : [
      {
         "value" : "1.1.1.1",
         "type" : "ip"
      },
      {
         "value" : "2.2.2.2",
         "type" : "ip"
      },
      {
         "value" : "3.3.3.3",
         "type" : "ip"
      }
   ],
   "summary" : {
      "count" : 3
   },
   "full" : {
      "findings" : [
         "1.1.1.1",
         "2.2.2.2",
         "3.3.3.3"
      ]
   }
}
```

And in Cortex ![](images/cortex-report.png)

# TheHive and Cortex analyzers
Using Cortex from a TheHive instance helps the users improve the analysis report visualization. In fact, TheHive uses the outputs generated from Cortex analyzers, in two ways:

- Store the `summary` content as part of the observable's data. This is available for the successfull analysis jobs.
- Display the `full`report using the report templates defined within TheHive.

## Report templates
TheHive is based on Angular 1, and report templates have to be Angular templates in which we try to fill using job's report data. 

We distingush 2 types of report templates:

### Short reports
Generates what we call **mini reports**, to be displayed in the observable's details page and observables list. Short report templates receive the following data:

| Attribute  | Type | Description |
| ------------ | ------------- | ------------- |
| name | String | Analyzer's ID |
| content | Object | The job report's `summary` object |
| artifact | Object | The observable details, as stored in TheHive |


For example, if we want to create a short report template for the `BasicExampleAnalyzer`, we could write the following HTML short report file:

```html
<span class="label label-info">Basic: {{content.count || 0}} record(s)</span>
```

`content` being the following:

```json
{
    "count" : 3
}
```

The result in TheHive will be ![](images/short-report.png)

### Long reports
Like short reports, the long reports are used to render the content of `full` attribute of a job JSON report.

Long report templates receive the following data:

| Attribute  | Type | Description |
| ------------ | ------------- | ------------- |
| name | String | Analyzer's ID |
| status | String | The job's status: `Success`, `Failure`, `InProgress` |
| success | Boolean | The job's success status |
| content | Object | The job report's `full` object |
| artifact | Object | The observable details, as stored in TheHive |


For example, if we want to create a long report template for the `BasicExampleAnalyzer`, we could write the following HTML long report file:

```html
<!-- Success case -->
<div class="panel panel-info" ng-if="success">
    <div class="panel-heading">
        <strong>{{name}}</strong>
    </div>
    <div class="panel-body">
      <div>{{content.findings.length}} {{artifact.dataType | uppercase}}(s) found form {{artifact.data | fang}}</div>
      <ul>
          <li ng-repeat="finding in content.findings">{{finding}}</li>
      </ul>
    </div>
</div>

<!-- Failure case -->
<div class="panel panel-danger" ng-if="!success">
    <div class="panel-heading">
        <strong>{{artifact.data | fang}}</strong>
    </div>
    <div class="panel-body">
        {{content.errorMessage}}
    </div>
</div>
```

`content` being the following:

```json
{
    "findings" : [
        "1.1.1.1",
        "2.2.2.2",
        "3.3.3.3"
    ]
}
```

The result in TheHive will be ![](images/long-report.png)