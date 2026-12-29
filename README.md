# RevEng.AI Java SDK

This is the Java SDK for the RevEng.AI API.

To use the SDK you will first need to obtain an API key from [https://reveng.ai](https://reveng.ai/register).

## Installation

Once you have the API key you can install the SDK using Maven or Gradle:

### Maven

Add this dependency to your project's POM:

```xml
<dependency>
    <groupId>ai.reveng</groupId>
    <artifactId>sdk</artifactId>
    <version>5.1.0</version>
    <scope>compile</scope>
</dependency>
```

### Gradle

Add this dependency to your project's build file:

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation "ai.reveng:sdk:5.1.0"
}
```

## Usage

The following is an example of how to use the SDK to get the logs of an analysis:

```java
import ai.reveng.invoker.*;
import ai.reveng.invoker.auth.*;
import ai.reveng.model.*;
import ai.reveng.api.AnalysesCoreApi;

public class App {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();

        // Configure API key authorization: APIKey
        ApiKeyAuth APIKey = (ApiKeyAuth) defaultClient.getAuthentication("APIKey");
        APIKey.setApiKey(System.getenv("API_KEY"));

        AnalysesCoreApi apiInstance = new AnalysesCoreApi(defaultClient);
        Integer analysisId = 715320; // Integer

        try {
            BaseResponseLogs result = apiInstance.getAnalysisLogs(analysisId);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling AnalysesCommentsApi#createAnalysisComment");
            System.err.println("Status code: " + e.getCode());
            System.err.println("Reason: " + e.getResponseBody());
            System.err.println("Response headers: " + e.getResponseHeaders());
            e.printStackTrace();
        }
    }
}
```

## Documentation for API Endpoints

All URIs are relative to *https://api.reveng.ai*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AgentApi* | [**checkCapabilitiesTaskStatusV2AnalysesAnalysisIdAgentCapabilitiesStatusGet**](docs/AgentApi.md#checkCapabilitiesTaskStatusV2AnalysesAnalysisIdAgentCapabilitiesStatusGet) | **GET** /v2/analyses/{analysis_id}/agent/capabilities/status | Check the status of a capabilities analysis workflow
*AgentApi* | [**checkProtocolsTaskStatusV2AnalysesAnalysisIdAgentProtocolsStatusGet**](docs/AgentApi.md#checkProtocolsTaskStatusV2AnalysesAnalysisIdAgentProtocolsStatusGet) | **GET** /v2/analyses/{analysis_id}/agent/protocols/status | Check the status of a protocols discovery workflow
*AgentApi* | [**checkRemediationTaskStatusV2AnalysesAnalysisIdAgentRemediationStatusGet**](docs/AgentApi.md#checkRemediationTaskStatusV2AnalysesAnalysisIdAgentRemediationStatusGet) | **GET** /v2/analyses/{analysis_id}/agent/remediation/status | Check the status of a remediation analysis workflow
*AgentApi* | [**checkReportAnalysisTaskStatusV2AnalysesAnalysisIdAgentReportAnalysisStatusGet**](docs/AgentApi.md#checkReportAnalysisTaskStatusV2AnalysesAnalysisIdAgentReportAnalysisStatusGet) | **GET** /v2/analyses/{analysis_id}/agent/report-analysis/status | Check the status of a report analysis workflow
*AgentApi* | [**checkSecretsTaskStatusV2AnalysesAnalysisIdAgentSecretsStatusGet**](docs/AgentApi.md#checkSecretsTaskStatusV2AnalysesAnalysisIdAgentSecretsStatusGet) | **GET** /v2/analyses/{analysis_id}/agent/secrets/status | Check the status of a secrets discovery workflow
*AgentApi* | [**checkTriageTaskStatusV2AnalysesAnalysisIdAgentTriageStatusGet**](docs/AgentApi.md#checkTriageTaskStatusV2AnalysesAnalysisIdAgentTriageStatusGet) | **GET** /v2/analyses/{analysis_id}/agent/triage/status | Check the status of a triage analysis workflow
*AgentApi* | [**createCapabilitiesTaskV2AnalysesAnalysisIdAgentCapabilitiesPost**](docs/AgentApi.md#createCapabilitiesTaskV2AnalysesAnalysisIdAgentCapabilitiesPost) | **POST** /v2/analyses/{analysis_id}/agent/capabilities | Queues a capabilities analysis workflow process
*AgentApi* | [**createProtocolsTaskV2AnalysesAnalysisIdAgentProtocolsPost**](docs/AgentApi.md#createProtocolsTaskV2AnalysesAnalysisIdAgentProtocolsPost) | **POST** /v2/analyses/{analysis_id}/agent/protocols | Queues a protocols discovery workflow process
*AgentApi* | [**createRemediationTaskV2AnalysesAnalysisIdAgentRemediationPost**](docs/AgentApi.md#createRemediationTaskV2AnalysesAnalysisIdAgentRemediationPost) | **POST** /v2/analyses/{analysis_id}/agent/remediation | Queues a remediation analysis workflow process
*AgentApi* | [**createReportAnalysisTaskV2AnalysesAnalysisIdAgentReportAnalysisPost**](docs/AgentApi.md#createReportAnalysisTaskV2AnalysesAnalysisIdAgentReportAnalysisPost) | **POST** /v2/analyses/{analysis_id}/agent/report-analysis | Queues a combined report analysis workflow process
*AgentApi* | [**createSecretsTaskV2AnalysesAnalysisIdAgentSecretsPost**](docs/AgentApi.md#createSecretsTaskV2AnalysesAnalysisIdAgentSecretsPost) | **POST** /v2/analyses/{analysis_id}/agent/secrets | Queues a secrets discovery workflow process
*AgentApi* | [**createTriageTaskV2AnalysesAnalysisIdAgentTriagePost**](docs/AgentApi.md#createTriageTaskV2AnalysesAnalysisIdAgentTriagePost) | **POST** /v2/analyses/{analysis_id}/agent/triage | Queues a triage analysis workflow process
*AgentApi* | [**getCapabilitiesResultV2AnalysesAnalysisIdAgentCapabilitiesGet**](docs/AgentApi.md#getCapabilitiesResultV2AnalysesAnalysisIdAgentCapabilitiesGet) | **GET** /v2/analyses/{analysis_id}/agent/capabilities | Get Capabilities Result
*AgentApi* | [**getProtocolsResultV2AnalysesAnalysisIdAgentProtocolsGet**](docs/AgentApi.md#getProtocolsResultV2AnalysesAnalysisIdAgentProtocolsGet) | **GET** /v2/analyses/{analysis_id}/agent/protocols | Get Protocols Result
*AgentApi* | [**getRemediationResultV2AnalysesAnalysisIdAgentRemediationGet**](docs/AgentApi.md#getRemediationResultV2AnalysesAnalysisIdAgentRemediationGet) | **GET** /v2/analyses/{analysis_id}/agent/remediation | Get Remediation Result
*AgentApi* | [**getReportAnalysisResultV2AnalysesAnalysisIdAgentReportAnalysisGet**](docs/AgentApi.md#getReportAnalysisResultV2AnalysesAnalysisIdAgentReportAnalysisGet) | **GET** /v2/analyses/{analysis_id}/agent/report-analysis | Get Report Analysis Result
*AgentApi* | [**getSecretsResultV2AnalysesAnalysisIdAgentSecretsGet**](docs/AgentApi.md#getSecretsResultV2AnalysesAnalysisIdAgentSecretsGet) | **GET** /v2/analyses/{analysis_id}/agent/secrets | Get Secrets Result
*AgentApi* | [**getTriageResultV2AnalysesAnalysisIdAgentTriageGet**](docs/AgentApi.md#getTriageResultV2AnalysesAnalysisIdAgentTriageGet) | **GET** /v2/analyses/{analysis_id}/agent/triage | Get Triage Result
*AgentApi* | [**v3AddAnalysisIoc**](docs/AgentApi.md#v3AddAnalysisIoc) | **POST** /v3/analyses/{analysis_id}/iocs | Add an indicator of compromise to an analysis.
*AgentApi* | [**v3CancelRenameUnnamedFunctions**](docs/AgentApi.md#v3CancelRenameUnnamedFunctions) | **POST** /v3/analyses/{analysis_id}/agents/rename-unnamed-functions/cancel | Cancel the rename-unnamed-functions agent.
*AgentApi* | [**v3CancelSecurityScanOperation**](docs/AgentApi.md#v3CancelSecurityScanOperation) | **POST** /v3/operations/security-scan/{analysis_id}:cancel | Cancel a security-scan operation.
*AgentApi* | [**v3DeleteAnalysisIoc**](docs/AgentApi.md#v3DeleteAnalysisIoc) | **DELETE** /v3/analyses/{analysis_id}/iocs/{ioc_id} | Delete a user-added indicator of compromise.
*AgentApi* | [**v3GetBinaryAgentFeedback**](docs/AgentApi.md#v3GetBinaryAgentFeedback) | **GET** /v3/analyses/{analysis_id}/agents/{agent}/feedback | Get the caller&#39;s feedback on an agent&#39;s output.
*AgentApi* | [**v3GetCapabilitiesOperation**](docs/AgentApi.md#v3GetCapabilitiesOperation) | **GET** /v3/operations/capabilities/{analysis_id} | Get a capabilities operation.
*AgentApi* | [**v3GetCryptoExplainOperation**](docs/AgentApi.md#v3GetCryptoExplainOperation) | **GET** /v3/operations/crypto-explain/{function_id} | Get a crypto-explain operation.
*AgentApi* | [**v3GetCryptoScanOperation**](docs/AgentApi.md#v3GetCryptoScanOperation) | **GET** /v3/operations/crypto-scan/{analysis_id} | Get a crypto-scan operation.
*AgentApi* | [**v3GetCryptographyOperation**](docs/AgentApi.md#v3GetCryptographyOperation) | **GET** /v3/operations/cryptography/{analysis_id} | Get a cryptography operation.
*AgentApi* | [**v3GetExecutionExplainOperation**](docs/AgentApi.md#v3GetExecutionExplainOperation) | **GET** /v3/operations/execution-explain/{function_id} | Get an execution-explain operation.
*AgentApi* | [**v3GetExecutionScanOperation**](docs/AgentApi.md#v3GetExecutionScanOperation) | **GET** /v3/operations/execution-scan/{analysis_id} | Get an execution-scan operation.
*AgentApi* | [**v3GetFileioOperation**](docs/AgentApi.md#v3GetFileioOperation) | **GET** /v3/operations/fileio/{analysis_id} | Get a fileio operation.
*AgentApi* | [**v3GetFilesystemAnalyseOperation**](docs/AgentApi.md#v3GetFilesystemAnalyseOperation) | **GET** /v3/operations/filesystem-analyse/{function_id} | Get a filesystem-analyse operation.
*AgentApi* | [**v3GetFilesystemScanOperation**](docs/AgentApi.md#v3GetFilesystemScanOperation) | **GET** /v3/operations/filesystem-scan/{analysis_id} | Get a filesystem-scan operation.
*AgentApi* | [**v3GetNetworkingExplainOperation**](docs/AgentApi.md#v3GetNetworkingExplainOperation) | **GET** /v3/operations/networking-explain/{function_id} | Get a networking-explain operation.
*AgentApi* | [**v3GetNetworkingScanOperation**](docs/AgentApi.md#v3GetNetworkingScanOperation) | **GET** /v3/operations/networking-scan/{analysis_id} | Get a networking-scan operation.
*AgentApi* | [**v3GetProtocolsOperation**](docs/AgentApi.md#v3GetProtocolsOperation) | **GET** /v3/operations/protocols/{analysis_id} | Get a protocols operation.
*AgentApi* | [**v3GetRemediationOperation**](docs/AgentApi.md#v3GetRemediationOperation) | **GET** /v3/operations/remediation/{analysis_id} | Get a remediation operation.
*AgentApi* | [**v3GetRenameUnnamedFunctionsOperation**](docs/AgentApi.md#v3GetRenameUnnamedFunctionsOperation) | **GET** /v3/operations/rename-unnamed-functions/{analysis_id} | Get a rename-unnamed-functions operation.
*AgentApi* | [**v3GetRenameUnnamedFunctionsResult**](docs/AgentApi.md#v3GetRenameUnnamedFunctionsResult) | **GET** /v3/analyses/{analysis_id}/agents/rename-unnamed-functions | Get rename-unnamed-functions agent result.
*AgentApi* | [**v3GetRenameUnnamedFunctionsStatus**](docs/AgentApi.md#v3GetRenameUnnamedFunctionsStatus) | **GET** /v3/analyses/{analysis_id}/agents/rename-unnamed-functions/status | Get rename-unnamed-functions agent status.
*AgentApi* | [**v3GetReportAnalysisOperation**](docs/AgentApi.md#v3GetReportAnalysisOperation) | **GET** /v3/operations/report-analysis/{analysis_id} | Get a report-analysis operation.
*AgentApi* | [**v3GetSecretsOperation**](docs/AgentApi.md#v3GetSecretsOperation) | **GET** /v3/operations/secrets/{analysis_id} | Get a secrets operation.
*AgentApi* | [**v3GetSecurityScanOperation**](docs/AgentApi.md#v3GetSecurityScanOperation) | **GET** /v3/operations/security-scan/{analysis_id} | Get a security-scan operation.
*AgentApi* | [**v3GetTriageOperation**](docs/AgentApi.md#v3GetTriageOperation) | **GET** /v3/operations/triage/{analysis_id} | Get a triage operation.
*AgentApi* | [**v3ListAnalysisIocs**](docs/AgentApi.md#v3ListAnalysisIocs) | **GET** /v3/analyses/{analysis_id}/iocs | List an analysis&#39;s indicators of compromise.
*AgentApi* | [**v3ListOperationPrerequisites**](docs/AgentApi.md#v3ListOperationPrerequisites) | **GET** /v3/operation-prerequisites | List operation prerequisites.
*AgentApi* | [**v3RunCapabilities**](docs/AgentApi.md#v3RunCapabilities) | **POST** /v3/analyses/{analysis_id}/capabilities:run | Run the capabilities agent.
*AgentApi* | [**v3RunCryptoExplain**](docs/AgentApi.md#v3RunCryptoExplain) | **POST** /v3/functions/{function_id}/crypto-explain:run | Run the crypto-explain agent.
*AgentApi* | [**v3RunCryptoScan**](docs/AgentApi.md#v3RunCryptoScan) | **POST** /v3/analyses/{analysis_id}/crypto-scan:run | Run the crypto-scan agent.
*AgentApi* | [**v3RunCryptography**](docs/AgentApi.md#v3RunCryptography) | **POST** /v3/analyses/{analysis_id}/cryptography:run | Run the cryptography agent.
*AgentApi* | [**v3RunExecutionExplain**](docs/AgentApi.md#v3RunExecutionExplain) | **POST** /v3/functions/{function_id}/execution-explain:run | Run the execution-explain agent.
*AgentApi* | [**v3RunExecutionScan**](docs/AgentApi.md#v3RunExecutionScan) | **POST** /v3/analyses/{analysis_id}/execution-scan:run | Run the execution-scan agent.
*AgentApi* | [**v3RunFileio**](docs/AgentApi.md#v3RunFileio) | **POST** /v3/analyses/{analysis_id}/fileio:run | Run the fileio agent.
*AgentApi* | [**v3RunFilesystemAnalyse**](docs/AgentApi.md#v3RunFilesystemAnalyse) | **POST** /v3/functions/{function_id}/filesystem-analyse:run | Run the filesystem-analyse agent.
*AgentApi* | [**v3RunFilesystemScan**](docs/AgentApi.md#v3RunFilesystemScan) | **POST** /v3/analyses/{analysis_id}/filesystem-scan:run | Run the filesystem-scan agent.
*AgentApi* | [**v3RunNetworkingExplain**](docs/AgentApi.md#v3RunNetworkingExplain) | **POST** /v3/functions/{function_id}/networking-explain:run | Run the networking-explain agent.
*AgentApi* | [**v3RunNetworkingScan**](docs/AgentApi.md#v3RunNetworkingScan) | **POST** /v3/analyses/{analysis_id}/networking-scan:run | Run the networking-scan agent.
*AgentApi* | [**v3RunProtocols**](docs/AgentApi.md#v3RunProtocols) | **POST** /v3/analyses/{analysis_id}/protocols:run | Run the protocols agent.
*AgentApi* | [**v3RunRemediation**](docs/AgentApi.md#v3RunRemediation) | **POST** /v3/analyses/{analysis_id}/remediation:run | Run the remediation agent.
*AgentApi* | [**v3RunReportAnalysis**](docs/AgentApi.md#v3RunReportAnalysis) | **POST** /v3/analyses/{analysis_id}/report-analysis:run | Run the report-analysis agent.
*AgentApi* | [**v3RunSecrets**](docs/AgentApi.md#v3RunSecrets) | **POST** /v3/analyses/{analysis_id}/secrets:run | Run the secrets agent.
*AgentApi* | [**v3RunSecurityScan**](docs/AgentApi.md#v3RunSecurityScan) | **POST** /v3/analyses/{analysis_id}/security-scan:run | Run the security-scan agent.
*AgentApi* | [**v3RunTriage**](docs/AgentApi.md#v3RunTriage) | **POST** /v3/analyses/{analysis_id}/triage:run | Run the triage agent.
*AgentApi* | [**v3TriggerRenameUnnamedFunctions**](docs/AgentApi.md#v3TriggerRenameUnnamedFunctions) | **POST** /v3/analyses/{analysis_id}/agents/rename-unnamed-functions | Run the rename-unnamed-functions agent.
*AgentApi* | [**v3UpdateAnalysisIoc**](docs/AgentApi.md#v3UpdateAnalysisIoc) | **PATCH** /v3/analyses/{analysis_id}/iocs/{ioc_id} | Edit a user-added indicator of compromise.
*AgentApi* | [**v3UpsertBinaryAgentFeedback**](docs/AgentApi.md#v3UpsertBinaryAgentFeedback) | **PUT** /v3/analyses/{analysis_id}/agents/{agent}/feedback | Record feedback on an agent&#39;s output.
*AnalysesBulkActionsApi* | [**bulkAddAnalysisTags**](docs/AnalysesBulkActionsApi.md#bulkAddAnalysisTags) | **PATCH** /v2/analyses/tags/add | Bulk Add Analysis Tags
*AnalysesBulkActionsApi* | [**bulkDeleteAnalyses**](docs/AnalysesBulkActionsApi.md#bulkDeleteAnalyses) | **PATCH** /v2/analyses/delete | Bulk Delete Analyses
*AnalysesBulkActionsApi* | [**v3BatchAddAnalysisTags**](docs/AnalysesBulkActionsApi.md#v3BatchAddAnalysisTags) | **POST** /v3/analyses:batchAddTags | Add tags to multiple analyses.
*AnalysesBulkActionsApi* | [**v3BatchDeleteAnalyses**](docs/AnalysesBulkActionsApi.md#v3BatchDeleteAnalyses) | **POST** /v3/analyses:batchDelete | Delete multiple analyses.
*AnalysesCommentsApi* | [**createAnalysisComment**](docs/AnalysesCommentsApi.md#createAnalysisComment) | **POST** /v2/analyses/{analysis_id}/comments | Create a comment for this analysis
*AnalysesCommentsApi* | [**deleteAnalysisComment**](docs/AnalysesCommentsApi.md#deleteAnalysisComment) | **DELETE** /v2/analyses/{analysis_id}/comments/{comment_id} | Delete a comment
*AnalysesCommentsApi* | [**getAnalysisComments**](docs/AnalysesCommentsApi.md#getAnalysisComments) | **GET** /v2/analyses/{analysis_id}/comments | Get comments for this analysis
*AnalysesCommentsApi* | [**updateAnalysisComment**](docs/AnalysesCommentsApi.md#updateAnalysisComment) | **PATCH** /v2/analyses/{analysis_id}/comments/{comment_id} | Update a comment
*AnalysesCoreApi* | [**addUserStringToAnalysis**](docs/AnalysesCoreApi.md#addUserStringToAnalysis) | **POST** /v3/analyses/{analysis_id}/user-provided-strings | Add a user-provided string to an analysis.
*AnalysesCoreApi* | [**createAnalysis**](docs/AnalysesCoreApi.md#createAnalysis) | **POST** /v2/analyses | Create Analysis
*AnalysesCoreApi* | [**deleteAnalysis**](docs/AnalysesCoreApi.md#deleteAnalysis) | **DELETE** /v2/analyses/{analysis_id} | Delete Analysis
*AnalysesCoreApi* | [**getAnalysisBasicInfo**](docs/AnalysesCoreApi.md#getAnalysisBasicInfo) | **GET** /v2/analyses/{analysis_id}/basic | Gets basic analysis information
*AnalysesCoreApi* | [**getAnalysisBasicInfo_0**](docs/AnalysesCoreApi.md#getAnalysisBasicInfo_0) | **GET** /v3/analyses/{analysis_id}/basic | Get basic analysis information
*AnalysesCoreApi* | [**getAnalysisBytes**](docs/AnalysesCoreApi.md#getAnalysisBytes) | **GET** /v3/analyses/{analysis_id}/bytes | Get the bytes of a binary
*AnalysesCoreApi* | [**getAnalysisFunctionMap**](docs/AnalysesCoreApi.md#getAnalysisFunctionMap) | **GET** /v2/analyses/{analysis_id}/func_maps | Get Analysis Function Map
*AnalysesCoreApi* | [**getAnalysisFunctionMatches**](docs/AnalysesCoreApi.md#getAnalysisFunctionMatches) | **GET** /v3/analyses/{analysis_id}/functions/matches | Get function-matching results for an analysis
*AnalysesCoreApi* | [**getAnalysisFunctionMatchingStatus**](docs/AnalysesCoreApi.md#getAnalysisFunctionMatchingStatus) | **GET** /v3/analyses/{analysis_id}/functions/matches/status | Get function-matching status for an analysis
*AnalysesCoreApi* | [**getAnalysisLogs**](docs/AnalysesCoreApi.md#getAnalysisLogs) | **GET** /v2/analyses/{analysis_id}/logs | Gets the logs of an analysis
*AnalysesCoreApi* | [**getAnalysisParams**](docs/AnalysesCoreApi.md#getAnalysisParams) | **GET** /v2/analyses/{analysis_id}/params | Gets analysis param information
*AnalysesCoreApi* | [**getAnalysisStatus**](docs/AnalysesCoreApi.md#getAnalysisStatus) | **GET** /v2/analyses/{analysis_id}/status | Gets the status of an analysis
*AnalysesCoreApi* | [**insertAnalysisLog**](docs/AnalysesCoreApi.md#insertAnalysisLog) | **POST** /v2/analyses/{analysis_id}/logs | Insert a log entry for an analysis
*AnalysesCoreApi* | [**listAnalyses**](docs/AnalysesCoreApi.md#listAnalyses) | **GET** /v2/analyses/list | Gets the most recent analyses
*AnalysesCoreApi* | [**lookupBinaryId**](docs/AnalysesCoreApi.md#lookupBinaryId) | **GET** /v2/analyses/lookup/{binary_id} | Gets the analysis ID from binary ID
*AnalysesCoreApi* | [**startAnalysisFunctionMatching**](docs/AnalysesCoreApi.md#startAnalysisFunctionMatching) | **POST** /v3/analyses/{analysis_id}/functions/matches | Start function matching for an analysis
*AnalysesCoreApi* | [**updateAnalysis**](docs/AnalysesCoreApi.md#updateAnalysis) | **PATCH** /v2/analyses/{analysis_id} | Update Analysis
*AnalysesCoreApi* | [**updateAnalysisTags**](docs/AnalysesCoreApi.md#updateAnalysisTags) | **PATCH** /v2/analyses/{analysis_id}/tags | Update Analysis Tags
*AnalysesCoreApi* | [**uploadFile**](docs/AnalysesCoreApi.md#uploadFile) | **POST** /v2/upload | Upload File
*AnalysesCoreApi* | [**v3CreateAnalysis**](docs/AnalysesCoreApi.md#v3CreateAnalysis) | **POST** /v3/analyses | Create an analysis
*AnalysesCoreApi* | [**v3CreateDynamicExecutionRun**](docs/AnalysesCoreApi.md#v3CreateDynamicExecutionRun) | **POST** /v3/analyses/{analysis_id}/dynamic-execution/runs | Start a dynamic execution run.
*AnalysesCoreApi* | [**v3DeleteAnalysis**](docs/AnalysesCoreApi.md#v3DeleteAnalysis) | **DELETE** /v3/analyses/{analysis_id} | Delete an analysis.
*AnalysesCoreApi* | [**v3DownloadBinaryExport**](docs/AnalysesCoreApi.md#v3DownloadBinaryExport) | **GET** /v3/analyses/{analysis_id}/binary-export | Download a binary export
*AnalysesCoreApi* | [**v3GetAnalysis**](docs/AnalysesCoreApi.md#v3GetAnalysis) | **GET** /v3/analyses/{analysis_id} | Get an analysis.
*AnalysesCoreApi* | [**v3GetAnalysisAutoUnstripStatus**](docs/AnalysesCoreApi.md#v3GetAnalysisAutoUnstripStatus) | **GET** /v3/analyses/{analysis_id}/auto-unstrip/status | Get the auto-unstrip status for an analysis.
*AnalysesCoreApi* | [**v3GetAnalysisFunctionsProgress**](docs/AnalysesCoreApi.md#v3GetAnalysisFunctionsProgress) | **GET** /v3/analyses/{analysis_id}/progress/functions | Get function embedding progress for an analysis.
*AnalysesCoreApi* | [**v3GetAnalysisGlobal**](docs/AnalysesCoreApi.md#v3GetAnalysisGlobal) | **GET** /v3/analyses/{analysis_id}/globals/{vaddr} | Get one global variable.
*AnalysesCoreApi* | [**v3GetAnalysisGlobalHistory**](docs/AnalysesCoreApi.md#v3GetAnalysisGlobalHistory) | **GET** /v3/analyses/{analysis_id}/globals/{vaddr}/history | List a global variable&#39;s versions.
*AnalysesCoreApi* | [**v3GetAnalysisLogs**](docs/AnalysesCoreApi.md#v3GetAnalysisLogs) | **GET** /v3/analyses/{analysis_id}/logs | Get the Analysis log
*AnalysesCoreApi* | [**v3GetAnalysisOperation**](docs/AnalysesCoreApi.md#v3GetAnalysisOperation) | **GET** /v3/operations/analyses/{analysis_id} | Get an Analysis-creation operation
*AnalysesCoreApi* | [**v3GetAnalysisStrings**](docs/AnalysesCoreApi.md#v3GetAnalysisStrings) | **GET** /v3/analyses/{analysis_id}/functions/strings | List strings for an analysis.
*AnalysesCoreApi* | [**v3GetAnalysisStringsStatus**](docs/AnalysesCoreApi.md#v3GetAnalysisStringsStatus) | **GET** /v3/analyses/{analysis_id}/functions/strings/status | Get the string-extraction status for an analysis.
*AnalysesCoreApi* | [**v3GetBinaryExportOperation**](docs/AnalysesCoreApi.md#v3GetBinaryExportOperation) | **GET** /v3/operations/binary-export/{task_id} | Get a binary export operation
*AnalysesCoreApi* | [**v3GetDynamicExecutionOperation**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionOperation) | **GET** /v3/operations/dynamic-execution/{run_id} | Get a dynamic execution operation.
*AnalysesCoreApi* | [**v3GetDynamicExecutionRun**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionRun) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id} | Get a dynamic execution run.
*AnalysesCoreApi* | [**v3GetDynamicExecutionRunArtifact**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionRunArtifact) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/artifacts/{sha256} | Download a run&#39;s artifact.
*AnalysesCoreApi* | [**v3GetDynamicExecutionRunLogsDownload**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionRunLogsDownload) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/logs/download | Download a run&#39;s execution logs archive.
*AnalysesCoreApi* | [**v3GetDynamicExecutionRunMemdump**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionRunMemdump) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/memdumps/{sha256} | Download a run&#39;s memory dump.
*AnalysesCoreApi* | [**v3GetDynamicExecutionRunPcap**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionRunPcap) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/pcap | Download a run&#39;s network capture.
*AnalysesCoreApi* | [**v3GetDynamicExecutionRunReport**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionRunReport) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/report | Get a run&#39;s dynamic execution report.
*AnalysesCoreApi* | [**v3GetDynamicExecutionRunScreenshot**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionRunScreenshot) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/screenshots/{index} | Download a run&#39;s screenshot.
*AnalysesCoreApi* | [**v3GetDynamicExecutionRunSummary**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionRunSummary) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/summary | Get a run&#39;s dynamic execution summary.
*AnalysesCoreApi* | [**v3GetDynamicExecutionRunWiresharkKeys**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionRunWiresharkKeys) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/wireshark-keys | Download a run&#39;s Wireshark TLS session keys.
*AnalysesCoreApi* | [**v3GetDynamicExecutionSummaryOperation**](docs/AnalysesCoreApi.md#v3GetDynamicExecutionSummaryOperation) | **GET** /v3/operations/dynamic-execution-summary/{run_id} | Get a dynamic execution summary operation.
*AnalysesCoreApi* | [**v3GrantAnalysisAccess**](docs/AnalysesCoreApi.md#v3GrantAnalysisAccess) | **POST** /v3/analyses/{analysis_id}/access-rules | Share an analysis with a user or team
*AnalysesCoreApi* | [**v3ListAnalyses**](docs/AnalysesCoreApi.md#v3ListAnalyses) | **GET** /v3/analyses | List analyses
*AnalysesCoreApi* | [**v3ListAnalysisAccessRules**](docs/AnalysesCoreApi.md#v3ListAnalysisAccessRules) | **GET** /v3/analyses/{analysis_id}/access-rules | List who an analysis is shared with
*AnalysesCoreApi* | [**v3ListAnalysisGlobals**](docs/AnalysesCoreApi.md#v3ListAnalysisGlobals) | **GET** /v3/analyses/{analysis_id}/globals | List the global variables in an analysis.
*AnalysesCoreApi* | [**v3ListAnalysisOperations**](docs/AnalysesCoreApi.md#v3ListAnalysisOperations) | **GET** /v3/analyses/{analysis_id}/operations | List the operations run on an analysis.
*AnalysesCoreApi* | [**v3ListDynamicExecutionRunScreenshots**](docs/AnalysesCoreApi.md#v3ListDynamicExecutionRunScreenshots) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/screenshots | List a run&#39;s screenshots.
*AnalysesCoreApi* | [**v3ListDynamicExecutionRuns**](docs/AnalysesCoreApi.md#v3ListDynamicExecutionRuns) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs | List the dynamic execution runs.
*AnalysesCoreApi* | [**v3ListExampleAnalyses**](docs/AnalysesCoreApi.md#v3ListExampleAnalyses) | **GET** /v3/analyses/examples | List example analyses
*AnalysesCoreApi* | [**v3ListGlobalFunctions**](docs/AnalysesCoreApi.md#v3ListGlobalFunctions) | **GET** /v3/analyses/{analysis_id}/globals/{vaddr}/functions | List the functions referencing a global variable.
*AnalysesCoreApi* | [**v3LookupAnalysisByBinaryId**](docs/AnalysesCoreApi.md#v3LookupAnalysisByBinaryId) | **GET** /v3/analyses/lookup/{binary_id} | Look up the most recent analysis for a binary.
*AnalysesCoreApi* | [**v3QueueBinaryExport**](docs/AnalysesCoreApi.md#v3QueueBinaryExport) | **POST** /v3/analyses/{analysis_id}/binary-export | Queue a binary export
*AnalysesCoreApi* | [**v3RequeueAnalysis**](docs/AnalysesCoreApi.md#v3RequeueAnalysis) | **POST** /v3/analyses/{analysis_id}/requeue | Requeue an analysis
*AnalysesCoreApi* | [**v3RevokeAnalysisAccess**](docs/AnalysesCoreApi.md#v3RevokeAnalysisAccess) | **DELETE** /v3/analyses/{analysis_id}/access-rules | Stop sharing an analysis with a user or team
*AnalysesCoreApi* | [**v3RunDynamicExecutionRunSummary**](docs/AnalysesCoreApi.md#v3RunDynamicExecutionRunSummary) | **POST** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/summary:run | Regenerate a run&#39;s dynamic execution summary.
*AnalysesCoreApi* | [**v3SearchTags**](docs/AnalysesCoreApi.md#v3SearchTags) | **GET** /v3/tags | Search tags
*AnalysesCoreApi* | [**v3UpdateAnalysis**](docs/AnalysesCoreApi.md#v3UpdateAnalysis) | **PATCH** /v3/analyses/{analysis_id} | Update an analysis.
*AnalysesCoreApi* | [**v3UpdateAnalysisGlobal**](docs/AnalysesCoreApi.md#v3UpdateAnalysisGlobal) | **PATCH** /v3/analyses/{analysis_id}/globals/{vaddr} | Edit a global variable.
*AnalysesCoreApi* | [**v3UpdateAnalysisTags**](docs/AnalysesCoreApi.md#v3UpdateAnalysisTags) | **PATCH** /v3/analyses/{analysis_id}/tags | Replace an analysis&#39; tags.
*AnalysesCoreApi* | [**v3UpgradeAnalysisModel**](docs/AnalysesCoreApi.md#v3UpgradeAnalysisModel) | **POST** /v3/analyses/{analysis_id}/upgrade-model | Re-analyse on the latest model
*AnalysesResultsMetadataApi* | [**getAnalysisFunctionsPaginated**](docs/AnalysesResultsMetadataApi.md#getAnalysisFunctionsPaginated) | **GET** /v2/analyses/{analysis_id}/functions | Get functions from analysis
*AnalysesResultsMetadataApi* | [**getCapabilities**](docs/AnalysesResultsMetadataApi.md#getCapabilities) | **GET** /v2/analyses/{analysis_id}/capabilities | Gets the capabilities from the analysis
*AnalysesResultsMetadataApi* | [**getTags**](docs/AnalysesResultsMetadataApi.md#getTags) | **GET** /v2/analyses/{analysis_id}/tags | Get function tags with maliciousness score
*AnalysesResultsMetadataApi* | [**v3GetAnalysisFeedback**](docs/AnalysesResultsMetadataApi.md#v3GetAnalysisFeedback) | **GET** /v3/analyses/{analysis_id}/feedback/{type} | Get the caller&#39;s feedback on an analysis.
*AnalysesResultsMetadataApi* | [**v3GetAnalysisXref**](docs/AnalysesResultsMetadataApi.md#v3GetAnalysisXref) | **GET** /v3/analyses/{analysis_id}/xrefs/{vaddr} | Look up xrefs by virtual address.
*AnalysesResultsMetadataApi* | [**v3ListAnalysisCapabilities**](docs/AnalysesResultsMetadataApi.md#v3ListAnalysisCapabilities) | **GET** /v3/analyses/{analysis_id}/capabilities | List the capabilities found in an analysis.
*AnalysesResultsMetadataApi* | [**v3ListAnalysisTags**](docs/AnalysesResultsMetadataApi.md#v3ListAnalysisTags) | **GET** /v3/analyses/{analysis_id}/tags | List the tags on an analysis.
*AnalysesResultsMetadataApi* | [**v3UpsertAnalysisFeedback**](docs/AnalysesResultsMetadataApi.md#v3UpsertAnalysisFeedback) | **PUT** /v3/analyses/{analysis_id}/feedback/{type} | Record feedback on an analysis.
*AnalysesXRefsApi* | [**getXrefByVaddr**](docs/AnalysesXRefsApi.md#getXrefByVaddr) | **GET** /v2/analyses/{analysis_id}/xrefs/{vaddr} | [Beta] Look up xrefs by virtual address
*AuthenticationUsersApi* | [**getUser**](docs/AuthenticationUsersApi.md#getUser) | **GET** /v2/users/{user_id} | Get a user&#39;s public information
*AuthenticationUsersApi* | [**getUserActivity**](docs/AuthenticationUsersApi.md#getUserActivity) | **GET** /v2/users/activity | Get auth user activity
*AuthenticationUsersApi* | [**submitUserFeedback**](docs/AuthenticationUsersApi.md#submitUserFeedback) | **POST** /v2/users/feedback | Submit feedback about the application
*AuthenticationUsersApi* | [**v3GetUser**](docs/AuthenticationUsersApi.md#v3GetUser) | **GET** /v3/users/{user_id} | Get a user&#39;s public information
*AuthenticationUsersApi* | [**v3GetUserActivity**](docs/AuthenticationUsersApi.md#v3GetUserActivity) | **GET** /v3/users/activity | Get the caller&#39;s activity feed
*AuthenticationUsersApi* | [**v3ListPrincipals**](docs/AuthenticationUsersApi.md#v3ListPrincipals) | **GET** /v3/principals | Search users and teams
*AuthenticationUsersApi* | [**v3ListTeams**](docs/AuthenticationUsersApi.md#v3ListTeams) | **GET** /v3/teams | Search teams
*AuthenticationUsersApi* | [**v3ListUsers**](docs/AuthenticationUsersApi.md#v3ListUsers) | **GET** /v3/users | Search users
*AuthenticationUsersApi* | [**v3SubmitUserFeedback**](docs/AuthenticationUsersApi.md#v3SubmitUserFeedback) | **POST** /v3/users/feedback | Submit feedback
*BillingApi* | [**v3GetCreditEstimates**](docs/BillingApi.md#v3GetCreditEstimates) | **GET** /v3/credit-estimates | Get credit estimates.
*BillingApi* | [**v3ListUserCreditTransactions**](docs/BillingApi.md#v3ListUserCreditTransactions) | **GET** /v3/users/{user_id}/credit-transactions | List a user&#39;s credit transactions
*BinariesApi* | [**downloadZippedBinary**](docs/BinariesApi.md#downloadZippedBinary) | **GET** /v2/binaries/{binary_id}/download-zipped | Downloads a zipped binary with password protection
*BinariesApi* | [**getBinaryAdditionalDetails**](docs/BinariesApi.md#getBinaryAdditionalDetails) | **GET** /v2/binaries/{binary_id}/additional-details | Gets the additional details of a binary
*BinariesApi* | [**getBinaryAdditionalDetailsStatus**](docs/BinariesApi.md#getBinaryAdditionalDetailsStatus) | **GET** /v2/binaries/{binary_id}/additional-details/status | Gets the status of the additional details task for a binary
*BinariesApi* | [**getBinaryAdditionalDetailsStatus_0**](docs/BinariesApi.md#getBinaryAdditionalDetailsStatus_0) | **GET** /v3/binaries/{binary_id}/additional-details/status | Get the additional-details extraction status for a binary.
*BinariesApi* | [**getBinaryAdditionalDetails_0**](docs/BinariesApi.md#getBinaryAdditionalDetails_0) | **GET** /v3/binaries/{binary_id}/additional-details | Get additional details for a binary.
*BinariesApi* | [**getBinaryDetails**](docs/BinariesApi.md#getBinaryDetails) | **GET** /v2/binaries/{binary_id}/details | Gets the details of a binary
*BinariesApi* | [**getBinaryDieInfo**](docs/BinariesApi.md#getBinaryDieInfo) | **GET** /v2/binaries/{binary_id}/die-info | Gets the die info of a binary
*BinariesApi* | [**getBinaryExternals**](docs/BinariesApi.md#getBinaryExternals) | **GET** /v2/binaries/{binary_id}/externals | Gets the external details of a binary
*BinariesApi* | [**getBinaryRelatedStatus**](docs/BinariesApi.md#getBinaryRelatedStatus) | **GET** /v2/binaries/{binary_id}/related/status | Gets the status of the unpack binary task for a binary
*BinariesApi* | [**getRelatedBinaries**](docs/BinariesApi.md#getRelatedBinaries) | **GET** /v2/binaries/{binary_id}/related | Gets the related binaries of a binary.
*BinariesApi* | [**v3DownloadBinaryZipped**](docs/BinariesApi.md#v3DownloadBinaryZipped) | **GET** /v3/binaries/{binary_id}/download-zipped | Download a binary as a password-protected zip.
*BinariesApi* | [**v3GetBinaryDieInfo**](docs/BinariesApi.md#v3GetBinaryDieInfo) | **GET** /v3/binaries/{binary_id}/die-info | Get Detect It Easy matches for a binary.
*BinariesApi* | [**v3GetBinaryExternals**](docs/BinariesApi.md#v3GetBinaryExternals) | **GET** /v3/binaries/{binary_id}/externals | Get third-party threat-intel lookups for a binary.
*BinariesApi* | [**v3GetBinaryRelated**](docs/BinariesApi.md#v3GetBinaryRelated) | **GET** /v3/binaries/{binary_id}/related | Get the binaries related to this one by unpacking.
*BinariesApi* | [**v3GetBinaryRelatedStatus**](docs/BinariesApi.md#v3GetBinaryRelatedStatus) | **GET** /v3/binaries/{binary_id}/related/status | Get the archive-unpacking status for a binary.
*BinariesApi* | [**v3ListLibraries**](docs/BinariesApi.md#v3ListLibraries) | **GET** /v3/libraries | Look up the libraries of binaries in the RevEng.AI library corpus.
*BinariesApi* | [**v3ListMalwareFamilies**](docs/BinariesApi.md#v3ListMalwareFamilies) | **GET** /v3/malware-families | Look up the malware families of binaries in the RevEng.AI malware corpus.
*BinariesApi* | [**v3ListTopLibraries**](docs/BinariesApi.md#v3ListTopLibraries) | **GET** /v3/libraries/top | List the libraries most matched in the last 7 days.
*BinariesApi* | [**v3ListTopMalwareFamilies**](docs/BinariesApi.md#v3ListTopMalwareFamilies) | **GET** /v3/malware-families/top | List the malware families most matched in the last 7 days.
*BinariesApi* | [**v3SearchBinaries**](docs/BinariesApi.md#v3SearchBinaries) | **GET** /v3/binaries | Search binaries
*BinariesApi* | [**v3UploadFile**](docs/BinariesApi.md#v3UploadFile) | **POST** /v3/upload | Upload a file.
*CollectionsApi* | [**createCollection**](docs/CollectionsApi.md#createCollection) | **POST** /v2/collections | Creates new collection information
*CollectionsApi* | [**deleteCollection**](docs/CollectionsApi.md#deleteCollection) | **DELETE** /v2/collections/{collection_id} | Deletes a collection
*CollectionsApi* | [**getCollection**](docs/CollectionsApi.md#getCollection) | **GET** /v2/collections/{collection_id} | Returns a collection
*CollectionsApi* | [**listCollections**](docs/CollectionsApi.md#listCollections) | **GET** /v2/collections | Gets basic collections information
*CollectionsApi* | [**updateCollection**](docs/CollectionsApi.md#updateCollection) | **PATCH** /v2/collections/{collection_id} | Updates a collection
*CollectionsApi* | [**updateCollectionBinaries**](docs/CollectionsApi.md#updateCollectionBinaries) | **PATCH** /v2/collections/{collection_id}/binaries | Updates a collection binaries
*CollectionsApi* | [**updateCollectionTags**](docs/CollectionsApi.md#updateCollectionTags) | **PATCH** /v2/collections/{collection_id}/tags | Updates a collection tags
*CollectionsApi* | [**v3AddCollectionBinaries**](docs/CollectionsApi.md#v3AddCollectionBinaries) | **POST** /v3/collections/{collection_id}/binaries | Add binaries to a collection.
*CollectionsApi* | [**v3CreateCollection**](docs/CollectionsApi.md#v3CreateCollection) | **POST** /v3/collections | Create a collection.
*CollectionsApi* | [**v3DeleteCollection**](docs/CollectionsApi.md#v3DeleteCollection) | **DELETE** /v3/collections/{collection_id} | Delete a collection.
*CollectionsApi* | [**v3GetCollection**](docs/CollectionsApi.md#v3GetCollection) | **GET** /v3/collections/{collection_id} | Get a collection.
*CollectionsApi* | [**v3ListCollectionAnalyses**](docs/CollectionsApi.md#v3ListCollectionAnalyses) | **GET** /v3/collections/{collection_id}/analyses | List the analyses in a collection
*CollectionsApi* | [**v3ListCollections**](docs/CollectionsApi.md#v3ListCollections) | **GET** /v3/collections | List collections.
*CollectionsApi* | [**v3PatchCollection**](docs/CollectionsApi.md#v3PatchCollection) | **PATCH** /v3/collections/{collection_id} | Update a collection.
*CollectionsApi* | [**v3PatchCollectionBinaries**](docs/CollectionsApi.md#v3PatchCollectionBinaries) | **PATCH** /v3/collections/{collection_id}/binaries | Replace the binaries in a collection.
*CollectionsApi* | [**v3PatchCollectionTags**](docs/CollectionsApi.md#v3PatchCollectionTags) | **PATCH** /v3/collections/{collection_id}/tags | Replace the tags on a collection.
*CollectionsApi* | [**v3RemoveCollectionBinaries**](docs/CollectionsApi.md#v3RemoveCollectionBinaries) | **DELETE** /v3/collections/{collection_id}/binaries | Remove binaries from a collection.
*ConfigApi* | [**getConfig**](docs/ConfigApi.md#getConfig) | **GET** /v2/config | Get Config
*ConfigApi* | [**v3GetConfig**](docs/ConfigApi.md#v3GetConfig) | **GET** /v3/config | Get client configuration.
*ConfigApi* | [**v3GetModels**](docs/ConfigApi.md#v3GetModels) | **GET** /v3/models | Get the models available for analysis.
*ConversationsApi* | [**cancelRun**](docs/ConversationsApi.md#cancelRun) | **POST** /v2/conversations/{id}/cancel | Cancel an active run
*ConversationsApi* | [**confirmTool**](docs/ConversationsApi.md#confirmTool) | **POST** /v2/conversations/{id}/confirm | Approve or reject a pending tool confirmation
*ConversationsApi* | [**createConversation**](docs/ConversationsApi.md#createConversation) | **POST** /v2/conversations | Create a new conversation
*ConversationsApi* | [**getConversation**](docs/ConversationsApi.md#getConversation) | **GET** /v2/conversations/{id} | Get a conversation with its events
*ConversationsApi* | [**listConversations**](docs/ConversationsApi.md#listConversations) | **GET** /v2/conversations | List conversations for the authenticated user
*ConversationsApi* | [**sendMessage**](docs/ConversationsApi.md#sendMessage) | **POST** /v2/conversations/{id}/messages | Send a message and start an agentic run
*ConversationsApi* | [**streamEvents**](docs/ConversationsApi.md#streamEvents) | **GET** /v2/conversations/{id}/events | Stream conversation events (SSE)
*DataTypesApi* | [**v3CopyFunctionSignatures**](docs/DataTypesApi.md#v3CopyFunctionSignatures) | **POST** /v3/analyses/{analysis_id}/signatures/copy | Copy function signatures
*DataTypesApi* | [**v3CreateAnalysisDataTypes**](docs/DataTypesApi.md#v3CreateAnalysisDataTypes) | **POST** /v3/analyses/{analysis_id}/data-types | Create an analysis&#39;s data types
*DataTypesApi* | [**v3GetAnalysisDataType**](docs/DataTypesApi.md#v3GetAnalysisDataType) | **GET** /v3/analyses/{analysis_id}/data-types/{data_type_id} | Get one of an analysis&#39;s data types
*DataTypesApi* | [**v3GetAnalysisDataTypeHistory**](docs/DataTypesApi.md#v3GetAnalysisDataTypeHistory) | **GET** /v3/analyses/{analysis_id}/data-types/{data_type_id}/history | Get a data type&#39;s edit history
*DataTypesApi* | [**v3GetFunctionSignature**](docs/DataTypesApi.md#v3GetFunctionSignature) | **GET** /v3/analyses/{analysis_id}/functions/{function_id}/signature | Get a function&#39;s signature
*DataTypesApi* | [**v3GetFunctionSignatureHistory**](docs/DataTypesApi.md#v3GetFunctionSignatureHistory) | **GET** /v3/analyses/{analysis_id}/functions/{function_id}/signature/history | Get a function signature&#39;s edit history
*DataTypesApi* | [**v3ListAnalysisDataTypes**](docs/DataTypesApi.md#v3ListAnalysisDataTypes) | **GET** /v3/analyses/{analysis_id}/data-types | List an analysis&#39;s data types
*DataTypesApi* | [**v3ListDataTypeFunctions**](docs/DataTypesApi.md#v3ListDataTypeFunctions) | **GET** /v3/analyses/{analysis_id}/data-types/{data_type_id}/functions | List the functions using a data type
*DataTypesApi* | [**v3ListFunctionSignatures**](docs/DataTypesApi.md#v3ListFunctionSignatures) | **GET** /v3/functions/signatures | Get signatures for many functions
*DataTypesApi* | [**v3UpdateAnalysisDataTypes**](docs/DataTypesApi.md#v3UpdateAnalysisDataTypes) | **PUT** /v3/analyses/{analysis_id}/data-types | Update an analysis&#39;s data types
*DataTypesApi* | [**v3UpdateFunctionSignature**](docs/DataTypesApi.md#v3UpdateFunctionSignature) | **PUT** /v3/analyses/{analysis_id}/functions/{function_id}/signature | Update a function&#39;s signature
*ExternalSourcesApi* | [**v3GetVirustotalScanOperation**](docs/ExternalSourcesApi.md#v3GetVirustotalScanOperation) | **GET** /v3/operations/virustotal-scan/{binary_id} | Get a VirusTotal scan operation.
*ExternalSourcesApi* | [**v3RunVirustotalScan**](docs/ExternalSourcesApi.md#v3RunVirustotalScan) | **POST** /v3/binaries/{binary_id}/virustotal-scan:run | Trigger a VirusTotal lookup for a binary.
*FunctionGroupsApi* | [**v3AddFunctionGroupFunctions**](docs/FunctionGroupsApi.md#v3AddFunctionGroupFunctions) | **POST** /v3/function-groups/{function_group_id}/functions | Add functions to a function group.
*FunctionGroupsApi* | [**v3CreateFunctionGroup**](docs/FunctionGroupsApi.md#v3CreateFunctionGroup) | **POST** /v3/function-groups | Create a function group.
*FunctionGroupsApi* | [**v3DeleteFunctionGroup**](docs/FunctionGroupsApi.md#v3DeleteFunctionGroup) | **DELETE** /v3/function-groups/{function_group_id} | Delete a function group.
*FunctionGroupsApi* | [**v3GetFunctionGroup**](docs/FunctionGroupsApi.md#v3GetFunctionGroup) | **GET** /v3/function-groups/{function_group_id} | Get a function group.
*FunctionGroupsApi* | [**v3ListFunctionGroups**](docs/FunctionGroupsApi.md#v3ListFunctionGroups) | **GET** /v3/function-groups | List function groups.
*FunctionGroupsApi* | [**v3RemoveFunctionGroupFunctions**](docs/FunctionGroupsApi.md#v3RemoveFunctionGroupFunctions) | **DELETE** /v3/function-groups/{function_group_id}/functions | Remove functions from a function group.
*FunctionsAiDecompilationApi* | [**createAiDecompilation**](docs/FunctionsAiDecompilationApi.md#createAiDecompilation) | **POST** /v3/functions/{function_id}/ai-decompilation | Start AI decompilation
*FunctionsAiDecompilationApi* | [**deleteAiDecompilationInlineComment**](docs/FunctionsAiDecompilationApi.md#deleteAiDecompilationInlineComment) | **DELETE** /v3/functions/{function_id}/ai-decompilation/inline-comments/{line} | Delete a single inline comment
*FunctionsAiDecompilationApi* | [**getAiDecompilation**](docs/FunctionsAiDecompilationApi.md#getAiDecompilation) | **GET** /v3/functions/{function_id}/ai-decompilation | Get AI decompilation result
*FunctionsAiDecompilationApi* | [**getAiDecompilationInlineComments**](docs/FunctionsAiDecompilationApi.md#getAiDecompilationInlineComments) | **GET** /v3/functions/{function_id}/ai-decompilation/inline-comments | Get AI decompilation inline comments
*FunctionsAiDecompilationApi* | [**getAiDecompilationInlineCommentsStatus**](docs/FunctionsAiDecompilationApi.md#getAiDecompilationInlineCommentsStatus) | **GET** /v3/functions/{function_id}/ai-decompilation/inline-comments/status | Get inline comments generation workflow status
*FunctionsAiDecompilationApi* | [**getAiDecompilationRating**](docs/FunctionsAiDecompilationApi.md#getAiDecompilationRating) | **GET** /v2/functions/{function_id}/ai-decompilation/rating | Get rating for AI decompilation
*FunctionsAiDecompilationApi* | [**getAiDecompilationStatus**](docs/FunctionsAiDecompilationApi.md#getAiDecompilationStatus) | **GET** /v3/functions/{function_id}/ai-decompilation/status | Get AI decompilation workflow status
*FunctionsAiDecompilationApi* | [**getAiDecompilationSummary**](docs/FunctionsAiDecompilationApi.md#getAiDecompilationSummary) | **GET** /v3/functions/{function_id}/ai-decompilation/summary | Get AI decompilation summary
*FunctionsAiDecompilationApi* | [**getAiDecompilationSummaryStatus**](docs/FunctionsAiDecompilationApi.md#getAiDecompilationSummaryStatus) | **GET** /v3/functions/{function_id}/ai-decompilation/summary/status | Get summary generation workflow status
*FunctionsAiDecompilationApi* | [**patchAiDecompilationInlineComment**](docs/FunctionsAiDecompilationApi.md#patchAiDecompilationInlineComment) | **PATCH** /v3/functions/{function_id}/ai-decompilation/inline-comments | Update a single inline comment
*FunctionsAiDecompilationApi* | [**regenerateAiDecompilationInlineComments**](docs/FunctionsAiDecompilationApi.md#regenerateAiDecompilationInlineComments) | **POST** /v3/functions/{function_id}/ai-decompilation/inline-comments | Regenerate AI decompilation inline comments
*FunctionsAiDecompilationApi* | [**regenerateAiDecompilationSummary**](docs/FunctionsAiDecompilationApi.md#regenerateAiDecompilationSummary) | **POST** /v3/functions/{function_id}/ai-decompilation/summary | Regenerate AI decompilation summary
*FunctionsAiDecompilationApi* | [**streamAiDecompilation**](docs/FunctionsAiDecompilationApi.md#streamAiDecompilation) | **GET** /v3/functions/{function_id}/ai-decompilation/events | Stream live AI decompilation output (SSE)
*FunctionsAiDecompilationApi* | [**upsertAiDecompilationRating**](docs/FunctionsAiDecompilationApi.md#upsertAiDecompilationRating) | **PATCH** /v2/functions/{function_id}/ai-decompilation/rating | Upsert rating for AI decompilation
*FunctionsAiDecompilationApi* | [**v3AbortAiDecompilationPostprocess**](docs/FunctionsAiDecompilationApi.md#v3AbortAiDecompilationPostprocess) | **POST** /v3/functions/{function_id}/ai-decompilation/postprocess/abort | Stop AI decompilation post-processing
*FunctionsAiDecompilationApi* | [**v3AcceptAiDecompilationTypeSuggestions**](docs/FunctionsAiDecompilationApi.md#v3AcceptAiDecompilationTypeSuggestions) | **POST** /v3/functions/{function_id}/ai-decompilation/type-suggestions/accept | Accept AI decompilation type suggestions
*FunctionsAiDecompilationApi* | [**v3GetAiDecompilationLineAttributions**](docs/FunctionsAiDecompilationApi.md#v3GetAiDecompilationLineAttributions) | **GET** /v3/functions/{function_id}/ai-decompilation/line-attributions | Get AI decompilation line attributions
*FunctionsAiDecompilationApi* | [**v3GetAiDecompilationRating**](docs/FunctionsAiDecompilationApi.md#v3GetAiDecompilationRating) | **GET** /v3/functions/{function_id}/ai-decompilation/rating | Get AI decompilation rating
*FunctionsAiDecompilationApi* | [**v3GetAiDecompilationTokens**](docs/FunctionsAiDecompilationApi.md#v3GetAiDecompilationTokens) | **GET** /v3/functions/{function_id}/ai-decompilation/tokens | Get AI decompilation tokens and user overrides
*FunctionsAiDecompilationApi* | [**v3GetAiDecompilationTypeSuggestions**](docs/FunctionsAiDecompilationApi.md#v3GetAiDecompilationTypeSuggestions) | **GET** /v3/functions/{function_id}/ai-decompilation/type-suggestions | Get AI decompilation type suggestions
*FunctionsAiDecompilationApi* | [**v3GetAiDecompilationTypeSuggestionsStatus**](docs/FunctionsAiDecompilationApi.md#v3GetAiDecompilationTypeSuggestionsStatus) | **GET** /v3/functions/{function_id}/ai-decompilation/type-suggestions/status | Get type suggestion workflow status
*FunctionsAiDecompilationApi* | [**v3RegenerateAiDecompilationTypeSuggestions**](docs/FunctionsAiDecompilationApi.md#v3RegenerateAiDecompilationTypeSuggestions) | **POST** /v3/functions/{function_id}/ai-decompilation/type-suggestions | Regenerate AI decompilation type suggestions
*FunctionsAiDecompilationApi* | [**v3UpsertAiDecompilationOverrides**](docs/FunctionsAiDecompilationApi.md#v3UpsertAiDecompilationOverrides) | **PATCH** /v3/functions/{function_id}/ai-decompilation/overrides | Upsert variable/function name overrides
*FunctionsAiDecompilationApi* | [**v3UpsertAiDecompilationRating**](docs/FunctionsAiDecompilationApi.md#v3UpsertAiDecompilationRating) | **PATCH** /v3/functions/{function_id}/ai-decompilation/rating | Upsert AI decompilation rating
*FunctionsCoreApi* | [**addFunctionCallee**](docs/FunctionsCoreApi.md#addFunctionCallee) | **POST** /v3/functions/{function_id}/callees | Add a callee to a function
*FunctionsCoreApi* | [**addUserStringToFunction**](docs/FunctionsCoreApi.md#addUserStringToFunction) | **POST** /v3/functions/{function_id}/user-provided-strings | Add a user-provided string to a function.
*FunctionsCoreApi* | [**getFunctionBlocks**](docs/FunctionsCoreApi.md#getFunctionBlocks) | **GET** /v2/functions/{function_id}/blocks | Get disassembly blocks related to the function
*FunctionsCoreApi* | [**getFunctionBlocks_0**](docs/FunctionsCoreApi.md#getFunctionBlocks_0) | **GET** /v3/functions/{function_id}/blocks | Get function disassembly
*FunctionsCoreApi* | [**getFunctionCalleesCallers**](docs/FunctionsCoreApi.md#getFunctionCalleesCallers) | **GET** /v2/functions/{function_id}/callees_callers | Get list of functions that call or are called by the specified function
*FunctionsCoreApi* | [**getFunctionCalleesCallersBulk**](docs/FunctionsCoreApi.md#getFunctionCalleesCallersBulk) | **GET** /v2/functions/callees_callers | Get list of functions that call or are called for a list of functions
*FunctionsCoreApi* | [**getFunctionCalleesCallers_0**](docs/FunctionsCoreApi.md#getFunctionCalleesCallers_0) | **GET** /v3/functions/{function_id}/callees-callers | Get callees and callers for a function
*FunctionsCoreApi* | [**getFunctionCapabilities**](docs/FunctionsCoreApi.md#getFunctionCapabilities) | **GET** /v2/functions/{function_id}/capabilities | Retrieve a functions capabilities
*FunctionsCoreApi* | [**getFunctionCapabilities_0**](docs/FunctionsCoreApi.md#getFunctionCapabilities_0) | **GET** /v3/functions/{function_id}/capabilities | Get capabilities for a function
*FunctionsCoreApi* | [**getFunctionDetails**](docs/FunctionsCoreApi.md#getFunctionDetails) | **GET** /v2/functions/{function_id} | Get function details
*FunctionsCoreApi* | [**getFunctionDetails_0**](docs/FunctionsCoreApi.md#getFunctionDetails_0) | **GET** /v3/functions/{function_id} | Get function details
*FunctionsCoreApi* | [**getFunctionIndirectCallSites**](docs/FunctionsCoreApi.md#getFunctionIndirectCallSites) | **GET** /v3/functions/{function_id}/indirect-call-sites | Get indirect call sites for a function
*FunctionsCoreApi* | [**getFunctionStrings**](docs/FunctionsCoreApi.md#getFunctionStrings) | **GET** /v3/functions/{function_id}/strings | List strings for a function.
*FunctionsCoreApi* | [**getFunctionsCalleesCallers**](docs/FunctionsCoreApi.md#getFunctionsCalleesCallers) | **GET** /v3/functions/callees-callers | Get callees and callers for many functions
*FunctionsCoreApi* | [**getFunctionsMatches**](docs/FunctionsCoreApi.md#getFunctionsMatches) | **GET** /v3/functions/matches | Get function-matching results for an explicit set of functions
*FunctionsCoreApi* | [**getFunctionsMatchingStatus**](docs/FunctionsCoreApi.md#getFunctionsMatchingStatus) | **GET** /v3/functions/matches/status | Get function-matching status for an explicit set of functions
*FunctionsCoreApi* | [**getImportedFunction**](docs/FunctionsCoreApi.md#getImportedFunction) | **GET** /v3/analyses/{analysis_id}/imported-functions/{imported_function_id} | Get an imported function with its callers
*FunctionsCoreApi* | [**listAnalysisFunctions**](docs/FunctionsCoreApi.md#listAnalysisFunctions) | **GET** /v3/analyses/{analysis_id}/functions | List functions in an analysis
*FunctionsCoreApi* | [**listImportedFunctions**](docs/FunctionsCoreApi.md#listImportedFunctions) | **GET** /v3/analyses/{analysis_id}/imported-functions | List imported functions in an analysis
*FunctionsCoreApi* | [**startFunctionsMatching**](docs/FunctionsCoreApi.md#startFunctionsMatching) | **POST** /v3/functions/matches | Start function matching for an explicit set of functions
*FunctionsCoreApi* | [**v3CanonicalizeFunctionNames**](docs/FunctionsCoreApi.md#v3CanonicalizeFunctionNames) | **POST** /v3/functions/canonical-names | Canonicalize a batch of function names
*FunctionsCoreApi* | [**v3GetAnalysisFuncMaps**](docs/FunctionsCoreApi.md#v3GetAnalysisFuncMaps) | **GET** /v3/analyses/{analysis_id}/func-maps | Get function ID/address maps for an analysis
*FunctionsCoreApi* | [**v3GetFunctionFeedback**](docs/FunctionsCoreApi.md#v3GetFunctionFeedback) | **GET** /v3/functions/{function_id}/feedback/{type} | Get the caller&#39;s feedback on a function.
*FunctionsCoreApi* | [**v3ListFunctionGlobals**](docs/FunctionsCoreApi.md#v3ListFunctionGlobals) | **GET** /v3/functions/{function_id}/globals | List the global variables a function references.
*FunctionsCoreApi* | [**v3SearchFunctions**](docs/FunctionsCoreApi.md#v3SearchFunctions) | **GET** /v3/functions | Search functions
*FunctionsCoreApi* | [**v3UpsertFunctionFeedback**](docs/FunctionsCoreApi.md#v3UpsertFunctionFeedback) | **PUT** /v3/functions/{function_id}/feedback/{type} | Record feedback on a function.
*FunctionsRenamingHistoryApi* | [**batchRenameFunction**](docs/FunctionsRenamingHistoryApi.md#batchRenameFunction) | **POST** /v2/functions/rename/batch | Batch Rename Functions
*FunctionsRenamingHistoryApi* | [**batchRenameFunctions**](docs/FunctionsRenamingHistoryApi.md#batchRenameFunctions) | **POST** /v3/functions/rename | Batch rename functions
*FunctionsRenamingHistoryApi* | [**getFunctionHistory**](docs/FunctionsRenamingHistoryApi.md#getFunctionHistory) | **GET** /v3/functions/{function_id}/history | Get function name history
*FunctionsRenamingHistoryApi* | [**getFunctionNameHistory**](docs/FunctionsRenamingHistoryApi.md#getFunctionNameHistory) | **GET** /v2/functions/history/{function_id} | Get Function Name History
*FunctionsRenamingHistoryApi* | [**renameFunction**](docs/FunctionsRenamingHistoryApi.md#renameFunction) | **POST** /v3/functions/{function_id}/rename | Rename a function
*FunctionsRenamingHistoryApi* | [**renameFunctionId**](docs/FunctionsRenamingHistoryApi.md#renameFunctionId) | **POST** /v2/functions/rename/{function_id} | Rename Function
*FunctionsRenamingHistoryApi* | [**revertFunctionName**](docs/FunctionsRenamingHistoryApi.md#revertFunctionName) | **POST** /v2/functions/history/{function_id}/{history_id} | Revert the function name
*FunctionsRenamingHistoryApi* | [**revertFunctionName_0**](docs/FunctionsRenamingHistoryApi.md#revertFunctionName_0) | **POST** /v3/functions/{function_id}/history/{history_id}/revert | Revert function name
*IamUsersApi* | [**getMe**](docs/IamUsersApi.md#getMe) | **GET** /v2/iam/me | Get current user
*IamUsersApi* | [**getMyPermissions**](docs/IamUsersApi.md#getMyPermissions) | **GET** /v2/iam/me/permissions | Get current user permissions
*InvestigationsApi* | [**v3AnalyseInvestigationEvidence**](docs/InvestigationsApi.md#v3AnalyseInvestigationEvidence) | **POST** /v3/investigations/{investigation_id}/evidence/{evidence_id}/analyse | Analyse a file held as evidence of an investigation.
*InvestigationsApi* | [**v3CreateInvestigation**](docs/InvestigationsApi.md#v3CreateInvestigation) | **POST** /v3/investigations | Create an investigation.
*InvestigationsApi* | [**v3CreateInvestigationConversation**](docs/InvestigationsApi.md#v3CreateInvestigationConversation) | **POST** /v3/investigations/{investigation_id}/conversations | Get or start the conversation of an investigation.
*InvestigationsApi* | [**v3DeleteInvestigation**](docs/InvestigationsApi.md#v3DeleteInvestigation) | **DELETE** /v3/investigations/{investigation_id} | Delete an investigation.
*InvestigationsApi* | [**v3DeleteInvestigationEvidence**](docs/InvestigationsApi.md#v3DeleteInvestigationEvidence) | **DELETE** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Remove a piece of evidence from an investigation.
*InvestigationsApi* | [**v3DownloadInvestigationEvidence**](docs/InvestigationsApi.md#v3DownloadInvestigationEvidence) | **GET** /v3/investigations/{investigation_id}/evidence/{evidence_id}/download | Download a piece of evidence of an investigation.
*InvestigationsApi* | [**v3DownloadInvestigationExport**](docs/InvestigationsApi.md#v3DownloadInvestigationExport) | **GET** /v3/investigations/{investigation_id}/export/{task_id} | Download an investigation export.
*InvestigationsApi* | [**v3ExtractInvestigationEvidence**](docs/InvestigationsApi.md#v3ExtractInvestigationEvidence) | **POST** /v3/investigations/{investigation_id}/evidence/{evidence_id}/extract | Extract an archive held as evidence of an investigation.
*InvestigationsApi* | [**v3GetInvestigation**](docs/InvestigationsApi.md#v3GetInvestigation) | **GET** /v3/investigations/{investigation_id} | Get an investigation.
*InvestigationsApi* | [**v3GetInvestigationEvidence**](docs/InvestigationsApi.md#v3GetInvestigationEvidence) | **GET** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Get one piece of evidence of an investigation.
*InvestigationsApi* | [**v3GetInvestigationExportOperation**](docs/InvestigationsApi.md#v3GetInvestigationExportOperation) | **GET** /v3/operations/investigation-export/{task_id} | Get an investigation export operation.
*InvestigationsApi* | [**v3GetInvestigationFinding**](docs/InvestigationsApi.md#v3GetInvestigationFinding) | **GET** /v3/investigations/{investigation_id}/findings/{finding_id} | Get a finding of an investigation.
*InvestigationsApi* | [**v3ListInvestigationAgentRuns**](docs/InvestigationsApi.md#v3ListInvestigationAgentRuns) | **GET** /v3/investigations/agent-runs | List agent runs on investigations.
*InvestigationsApi* | [**v3ListInvestigationConversations**](docs/InvestigationsApi.md#v3ListInvestigationConversations) | **GET** /v3/investigations/{investigation_id}/conversations | List the conversations of an investigation.
*InvestigationsApi* | [**v3ListInvestigationEvents**](docs/InvestigationsApi.md#v3ListInvestigationEvents) | **GET** /v3/investigations/{investigation_id}/events | List an investigation&#39;s events.
*InvestigationsApi* | [**v3ListInvestigationEvidence**](docs/InvestigationsApi.md#v3ListInvestigationEvidence) | **GET** /v3/investigations/{investigation_id}/evidence | List the evidence of an investigation.
*InvestigationsApi* | [**v3ListInvestigationFindings**](docs/InvestigationsApi.md#v3ListInvestigationFindings) | **GET** /v3/investigations/{investigation_id}/findings | List the findings of an investigation.
*InvestigationsApi* | [**v3ListInvestigationSpend**](docs/InvestigationsApi.md#v3ListInvestigationSpend) | **GET** /v3/investigations/{investigation_id}/spend | List what an investigation spent.
*InvestigationsApi* | [**v3ListInvestigations**](docs/InvestigationsApi.md#v3ListInvestigations) | **GET** /v3/investigations | List investigations.
*InvestigationsApi* | [**v3PatchInvestigation**](docs/InvestigationsApi.md#v3PatchInvestigation) | **PATCH** /v3/investigations/{investigation_id} | Update an investigation.
*InvestigationsApi* | [**v3PatchInvestigationEvidence**](docs/InvestigationsApi.md#v3PatchInvestigationEvidence) | **PATCH** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Rename a piece of evidence of an investigation.
*InvestigationsApi* | [**v3QueueInvestigationExport**](docs/InvestigationsApi.md#v3QueueInvestigationExport) | **POST** /v3/investigations/{investigation_id}:export | Start exporting an investigation.
*InvestigationsApi* | [**v3SetInvestigationBudget**](docs/InvestigationsApi.md#v3SetInvestigationBudget) | **PUT** /v3/investigations/{investigation_id}/budget | Set the budget of an investigation.
*InvestigationsApi* | [**v3UploadInvestigationEvidence**](docs/InvestigationsApi.md#v3UploadInvestigationEvidence) | **POST** /v3/investigations/{investigation_id}/evidence | Upload a file as evidence of an investigation.
*InvestigationsApi* | [**v3Websocket**](docs/InvestigationsApi.md#v3Websocket) | **GET** /v3/ws | Open the WebSocket.
*ModelsApi* | [**getModels**](docs/ModelsApi.md#getModels) | **GET** /v2/models | Gets models
*ReportsApi* | [**createPdfReport**](docs/ReportsApi.md#createPdfReport) | **POST** /v3/analyses/{analysis_id}/pdf | Start PDF report generation
*ReportsApi* | [**downloadPdfReport**](docs/ReportsApi.md#downloadPdfReport) | **GET** /v3/analyses/{analysis_id}/pdf | Download generated PDF report
*ReportsApi* | [**getPdfReportStatus**](docs/ReportsApi.md#getPdfReportStatus) | **GET** /v3/analyses/{analysis_id}/pdf/status | Get PDF report workflow status
*SearchApi* | [**searchBinaries**](docs/SearchApi.md#searchBinaries) | **GET** /v2/search/binaries | Binaries search
*SearchApi* | [**searchCollections**](docs/SearchApi.md#searchCollections) | **GET** /v2/search/collections | Collections search
*SearchApi* | [**searchFunctions**](docs/SearchApi.md#searchFunctions) | **GET** /v2/search/functions | Functions search
*SearchApi* | [**searchTags**](docs/SearchApi.md#searchTags) | **GET** /v2/search/tags | Tags search


## Documentation for Models

 - [APICombinationEvidence](docs/APICombinationEvidence.md)
 - [APIError](docs/APIError.md)
 - [AbortPostprocessOutputBody](docs/AbortPostprocessOutputBody.md)
 - [AcceptTypeSuggestionsInputBody](docs/AcceptTypeSuggestionsInputBody.md)
 - [AcceptTypeSuggestionsOutputBody](docs/AcceptTypeSuggestionsOutputBody.md)
 - [AcceptedType](docs/AcceptedType.md)
 - [AccessRuleBody](docs/AccessRuleBody.md)
 - [ActivityBody](docs/ActivityBody.md)
 - [AddCalleeInputBody](docs/AddCalleeInputBody.md)
 - [AddCollectionBinariesInputBody](docs/AddCollectionBinariesInputBody.md)
 - [AddIOCInputBody](docs/AddIOCInputBody.md)
 - [AddIssuerDomainInputBody](docs/AddIssuerDomainInputBody.md)
 - [AddOwnerInputBody](docs/AddOwnerInputBody.md)
 - [AddTeamMemberInputBody](docs/AddTeamMemberInputBody.md)
 - [AddTrialMembersInputBody](docs/AddTrialMembersInputBody.md)
 - [AddUserStringInputBody](docs/AddUserStringInputBody.md)
 - [AddUserStringToFunctionInputBody](docs/AddUserStringToFunctionInputBody.md)
 - [AdditionalDetailsStatusResponse](docs/AdditionalDetailsStatusResponse.md)
 - [AgentBody](docs/AgentBody.md)
 - [AgentCompletedBody](docs/AgentCompletedBody.md)
 - [AgentRunBody](docs/AgentRunBody.md)
 - [AgentRunCardBody](docs/AgentRunCardBody.md)
 - [AgentRunIOCBody](docs/AgentRunIOCBody.md)
 - [AgentRunUpdateAgent](docs/AgentRunUpdateAgent.md)
 - [AgentRunUpdateCard](docs/AgentRunUpdateCard.md)
 - [AgentRunUpdateData](docs/AgentRunUpdateData.md)
 - [AgentRunUpdateIOC](docs/AgentRunUpdateIOC.md)
 - [AgentRunUpdatedData](docs/AgentRunUpdatedData.md)
 - [AgentRunUpdatedEvent](docs/AgentRunUpdatedEvent.md)
 - [AgentStatusCountsBody](docs/AgentStatusCountsBody.md)
 - [AgentWorkflowUsageOutputBody](docs/AgentWorkflowUsageOutputBody.md)
 - [AiDecompilationRating](docs/AiDecompilationRating.md)
 - [AllAnalysesRecordBody](docs/AllAnalysesRecordBody.md)
 - [AnalyseEvidenceOperation](docs/AnalyseEvidenceOperation.md)
 - [AnalyseEvidenceRequest](docs/AnalyseEvidenceRequest.md)
 - [AnalysisAccessBody](docs/AnalysisAccessBody.md)
 - [AnalysisAccessInfo](docs/AnalysisAccessInfo.md)
 - [AnalysisBasicInfoOutputBody](docs/AnalysisBasicInfoOutputBody.md)
 - [AnalysisBulkAddTagsRequest](docs/AnalysisBulkAddTagsRequest.md)
 - [AnalysisBulkAddTagsResponse](docs/AnalysisBulkAddTagsResponse.md)
 - [AnalysisBulkAddTagsResponseItem](docs/AnalysisBulkAddTagsResponseItem.md)
 - [AnalysisCapabilitiesOutputBody](docs/AnalysisCapabilitiesOutputBody.md)
 - [AnalysisCapabilityBody](docs/AnalysisCapabilityBody.md)
 - [AnalysisConfig](docs/AnalysisConfig.md)
 - [AnalysisConfigSnapshot](docs/AnalysisConfigSnapshot.md)
 - [AnalysisCreateRequest](docs/AnalysisCreateRequest.md)
 - [AnalysisCreateResponse](docs/AnalysisCreateResponse.md)
 - [AnalysisDataTypesGroup](docs/AnalysisDataTypesGroup.md)
 - [AnalysisDataTypesOutputBody](docs/AnalysisDataTypesOutputBody.md)
 - [AnalysisDetailOutputBody](docs/AnalysisDetailOutputBody.md)
 - [AnalysisDetailResponse](docs/AnalysisDetailResponse.md)
 - [AnalysisFunctionEntry](docs/AnalysisFunctionEntry.md)
 - [AnalysisFunctionMapping](docs/AnalysisFunctionMapping.md)
 - [AnalysisFunctionsList](docs/AnalysisFunctionsList.md)
 - [AnalysisIOC](docs/AnalysisIOC.md)
 - [AnalysisLogEntry](docs/AnalysisLogEntry.md)
 - [AnalysisLogMessage](docs/AnalysisLogMessage.md)
 - [AnalysisLogs](docs/AnalysisLogs.md)
 - [AnalysisOperationBody](docs/AnalysisOperationBody.md)
 - [AnalysisOperationsOutputBody](docs/AnalysisOperationsOutputBody.md)
 - [AnalysisRecord](docs/AnalysisRecord.md)
 - [AnalysisRecordBody](docs/AnalysisRecordBody.md)
 - [AnalysisReport](docs/AnalysisReport.md)
 - [AnalysisRequirement](docs/AnalysisRequirement.md)
 - [AnalysisScope](docs/AnalysisScope.md)
 - [AnalysisStringFunction](docs/AnalysisStringFunction.md)
 - [AnalysisStringItem](docs/AnalysisStringItem.md)
 - [AnalysisTagBody](docs/AnalysisTagBody.md)
 - [AnalysisTags](docs/AnalysisTags.md)
 - [AnalysisTagsOutputBody](docs/AnalysisTagsOutputBody.md)
 - [AnalysisUpdateRequest](docs/AnalysisUpdateRequest.md)
 - [AnalysisUpdateTagsRequest](docs/AnalysisUpdateTagsRequest.md)
 - [AnalysisUpdateTagsResponse](docs/AnalysisUpdateTagsResponse.md)
 - [AnalysisXrefOutputBody](docs/AnalysisXrefOutputBody.md)
 - [ApiCall](docs/ApiCall.md)
 - [ApiKeyBody](docs/ApiKeyBody.md)
 - [AppApiRestV2AgentSchemaCapability](docs/AppApiRestV2AgentSchemaCapability.md)
 - [AppApiRestV2AnalysesEnumsOrderBy](docs/AppApiRestV2AnalysesEnumsOrderBy.md)
 - [AppApiRestV2CollectionsEnumsOrderBy](docs/AppApiRestV2CollectionsEnumsOrderBy.md)
 - [AppApiRestV2InfoTypesCapability](docs/AppApiRestV2InfoTypesCapability.md)
 - [ArchiveContentEntry](docs/ArchiveContentEntry.md)
 - [ArrayDataType](docs/ArrayDataType.md)
 - [ArrayDefinition](docs/ArrayDefinition.md)
 - [Artifact](docs/Artifact.md)
 - [AttemptFailedEvent](docs/AttemptFailedEvent.md)
 - [AttemptStartedEvent](docs/AttemptStartedEvent.md)
 - [AutoRunAgents](docs/AutoRunAgents.md)
 - [AutoRunAgentsBody](docs/AutoRunAgentsBody.md)
 - [AutoUnstripStatusOutputBody](docs/AutoUnstripStatusOutputBody.md)
 - [BaseDataType](docs/BaseDataType.md)
 - [BaseResponse](docs/BaseResponse.md)
 - [BaseResponseAdditionalDetailsStatusResponse](docs/BaseResponseAdditionalDetailsStatusResponse.md)
 - [BaseResponseAnalysisBulkAddTagsResponse](docs/BaseResponseAnalysisBulkAddTagsResponse.md)
 - [BaseResponseAnalysisCreateResponse](docs/BaseResponseAnalysisCreateResponse.md)
 - [BaseResponseAnalysisDetailResponse](docs/BaseResponseAnalysisDetailResponse.md)
 - [BaseResponseAnalysisFunctionMapping](docs/BaseResponseAnalysisFunctionMapping.md)
 - [BaseResponseAnalysisFunctionsList](docs/BaseResponseAnalysisFunctionsList.md)
 - [BaseResponseAnalysisTags](docs/BaseResponseAnalysisTags.md)
 - [BaseResponseAnalysisUpdateTagsResponse](docs/BaseResponseAnalysisUpdateTagsResponse.md)
 - [BaseResponseBasic](docs/BaseResponseBasic.md)
 - [BaseResponseBinariesRelatedStatusResponse](docs/BaseResponseBinariesRelatedStatusResponse.md)
 - [BaseResponseBinaryAdditionalResponse](docs/BaseResponseBinaryAdditionalResponse.md)
 - [BaseResponseBinaryDetailsResponse](docs/BaseResponseBinaryDetailsResponse.md)
 - [BaseResponseBinaryExternalsResponse](docs/BaseResponseBinaryExternalsResponse.md)
 - [BaseResponseBinarySearchResponse](docs/BaseResponseBinarySearchResponse.md)
 - [BaseResponseBool](docs/BaseResponseBool.md)
 - [BaseResponseCalleesCallerFunctionsResponse](docs/BaseResponseCalleesCallerFunctionsResponse.md)
 - [BaseResponseCapabilities](docs/BaseResponseCapabilities.md)
 - [BaseResponseCapabilitiesAgentResponse](docs/BaseResponseCapabilitiesAgentResponse.md)
 - [BaseResponseChildBinariesResponse](docs/BaseResponseChildBinariesResponse.md)
 - [BaseResponseCollectionBinariesUpdateResponse](docs/BaseResponseCollectionBinariesUpdateResponse.md)
 - [BaseResponseCollectionResponse](docs/BaseResponseCollectionResponse.md)
 - [BaseResponseCollectionSearchResponse](docs/BaseResponseCollectionSearchResponse.md)
 - [BaseResponseCollectionTagsUpdateResponse](docs/BaseResponseCollectionTagsUpdateResponse.md)
 - [BaseResponseCommentResponse](docs/BaseResponseCommentResponse.md)
 - [BaseResponseConfigResponse](docs/BaseResponseConfigResponse.md)
 - [BaseResponseDict](docs/BaseResponseDict.md)
 - [BaseResponseFunctionBlocksResponse](docs/BaseResponseFunctionBlocksResponse.md)
 - [BaseResponseFunctionCapabilityResponse](docs/BaseResponseFunctionCapabilityResponse.md)
 - [BaseResponseFunctionSearchResponse](docs/BaseResponseFunctionSearchResponse.md)
 - [BaseResponseFunctionsDetailResponse](docs/BaseResponseFunctionsDetailResponse.md)
 - [BaseResponseGetPublicUserResponse](docs/BaseResponseGetPublicUserResponse.md)
 - [BaseResponseListCalleesCallerFunctionsResponse](docs/BaseResponseListCalleesCallerFunctionsResponse.md)
 - [BaseResponseListCollectionResults](docs/BaseResponseListCollectionResults.md)
 - [BaseResponseListCommentResponse](docs/BaseResponseListCommentResponse.md)
 - [BaseResponseListDieMatch](docs/BaseResponseListDieMatch.md)
 - [BaseResponseListFunctionNameHistory](docs/BaseResponseListFunctionNameHistory.md)
 - [BaseResponseListUserActivityResponse](docs/BaseResponseListUserActivityResponse.md)
 - [BaseResponseLogs](docs/BaseResponseLogs.md)
 - [BaseResponseModelsResponse](docs/BaseResponseModelsResponse.md)
 - [BaseResponseParams](docs/BaseResponseParams.md)
 - [BaseResponseProtocolsAgentResponse](docs/BaseResponseProtocolsAgentResponse.md)
 - [BaseResponseQueuedWorkflowTaskResponse](docs/BaseResponseQueuedWorkflowTaskResponse.md)
 - [BaseResponseRecent](docs/BaseResponseRecent.md)
 - [BaseResponseRemediationAgentResponse](docs/BaseResponseRemediationAgentResponse.md)
 - [BaseResponseReportAnalysisResponse](docs/BaseResponseReportAnalysisResponse.md)
 - [BaseResponseSecretsAgentResponse](docs/BaseResponseSecretsAgentResponse.md)
 - [BaseResponseStatus](docs/BaseResponseStatus.md)
 - [BaseResponseTagSearchResponse](docs/BaseResponseTagSearchResponse.md)
 - [BaseResponseTaskStatusResponse](docs/BaseResponseTaskStatusResponse.md)
 - [BaseResponseTriageReportResponse](docs/BaseResponseTriageReportResponse.md)
 - [BaseResponseUnionGetAiDecompilationRatingResponseNoneType](docs/BaseResponseUnionGetAiDecompilationRatingResponseNoneType.md)
 - [BaseResponseUploadResponse](docs/BaseResponseUploadResponse.md)
 - [BaseResponseXrefResponse](docs/BaseResponseXrefResponse.md)
 - [Basic](docs/Basic.md)
 - [BatchBinaryMatchResult](docs/BatchBinaryMatchResult.md)
 - [BatchFunctionSignatureEntry](docs/BatchFunctionSignatureEntry.md)
 - [BatchMatchingOutputBody](docs/BatchMatchingOutputBody.md)
 - [BatchRenameInputBody](docs/BatchRenameInputBody.md)
 - [BatchRenameItem](docs/BatchRenameItem.md)
 - [BatchRenameOutputBody](docs/BatchRenameOutputBody.md)
 - [BinariesRelatedStatusResponse](docs/BinariesRelatedStatusResponse.md)
 - [Binary](docs/Binary.md)
 - [BinaryAdditionalDetailsDataResponse](docs/BinaryAdditionalDetailsDataResponse.md)
 - [BinaryAdditionalResponse](docs/BinaryAdditionalResponse.md)
 - [BinaryConfig](docs/BinaryConfig.md)
 - [BinaryDetailsResponse](docs/BinaryDetailsResponse.md)
 - [BinaryExportMetadata](docs/BinaryExportMetadata.md)
 - [BinaryExportResult](docs/BinaryExportResult.md)
 - [BinaryExternalsBody](docs/BinaryExternalsBody.md)
 - [BinaryExternalsResponse](docs/BinaryExternalsResponse.md)
 - [BinarySearchResponse](docs/BinarySearchResponse.md)
 - [BinarySearchResult](docs/BinarySearchResult.md)
 - [BinarySearchResultBody](docs/BinarySearchResultBody.md)
 - [BinaryTaskStatus](docs/BinaryTaskStatus.md)
 - [BitfieldDataType](docs/BitfieldDataType.md)
 - [BudgetBody](docs/BudgetBody.md)
 - [BulkAddTagsInputBody](docs/BulkAddTagsInputBody.md)
 - [BulkAddTagsOutputBody](docs/BulkAddTagsOutputBody.md)
 - [BulkAddTagsResultBody](docs/BulkAddTagsResultBody.md)
 - [BulkCreateUserResult](docs/BulkCreateUserResult.md)
 - [BulkCreateUsersOutputBody](docs/BulkCreateUsersOutputBody.md)
 - [BulkDeleteAnalysesInputBody](docs/BulkDeleteAnalysesInputBody.md)
 - [BulkDeleteAnalysesRequest](docs/BulkDeleteAnalysesRequest.md)
 - [BytesConstant](docs/BytesConstant.md)
 - [CallChain](docs/CallChain.md)
 - [CallChainEvidence](docs/CallChainEvidence.md)
 - [CallEdge](docs/CallEdge.md)
 - [CallEdgesOutputBody](docs/CallEdgesOutputBody.md)
 - [CalleeFunctionInfo](docs/CalleeFunctionInfo.md)
 - [CalleesCallerFunctionsResponse](docs/CalleesCallerFunctionsResponse.md)
 - [CallerFunctionInfo](docs/CallerFunctionInfo.md)
 - [CanonicalName](docs/CanonicalName.md)
 - [CanonicalizeNamesInputBody](docs/CanonicalizeNamesInputBody.md)
 - [CanonicalizeNamesOutputBody](docs/CanonicalizeNamesOutputBody.md)
 - [Capabilities](docs/Capabilities.md)
 - [CapabilitiesAgentResponse](docs/CapabilitiesAgentResponse.md)
 - [CapabilitiesOutputBody](docs/CapabilitiesOutputBody.md)
 - [CapabilitiesResult](docs/CapabilitiesResult.md)
 - [Capability](docs/Capability.md)
 - [CapabilityEntry](docs/CapabilityEntry.md)
 - [CapabilityImplementation](docs/CapabilityImplementation.md)
 - [ChangeTrialEndsAtInputBody](docs/ChangeTrialEndsAtInputBody.md)
 - [ChatDelta](docs/ChatDelta.md)
 - [ChatMessageData](docs/ChatMessageData.md)
 - [ChatMessageEvent](docs/ChatMessageEvent.md)
 - [ChatRunData](docs/ChatRunData.md)
 - [ChatRunEvent](docs/ChatRunEvent.md)
 - [ChatToolCallData](docs/ChatToolCallData.md)
 - [ChatToolCallEvent](docs/ChatToolCallEvent.md)
 - [ChatToolConfirmationData](docs/ChatToolConfirmationData.md)
 - [ChatToolConfirmationEvent](docs/ChatToolConfirmationEvent.md)
 - [ChatToolResultData](docs/ChatToolResultData.md)
 - [ChatToolResultEvent](docs/ChatToolResultEvent.md)
 - [ChildBinariesResponse](docs/ChildBinariesResponse.md)
 - [CodeSignatureModel](docs/CodeSignatureModel.md)
 - [CollectionBinariesUpdateRequest](docs/CollectionBinariesUpdateRequest.md)
 - [CollectionBinariesUpdateResponse](docs/CollectionBinariesUpdateResponse.md)
 - [CollectionBinaryResponse](docs/CollectionBinaryResponse.md)
 - [CollectionCreateRequest](docs/CollectionCreateRequest.md)
 - [CollectionListItem](docs/CollectionListItem.md)
 - [CollectionListItemBody](docs/CollectionListItemBody.md)
 - [CollectionResponse](docs/CollectionResponse.md)
 - [CollectionResponseBinariesInner](docs/CollectionResponseBinariesInner.md)
 - [CollectionScope](docs/CollectionScope.md)
 - [CollectionSearchResponse](docs/CollectionSearchResponse.md)
 - [CollectionSearchResult](docs/CollectionSearchResult.md)
 - [CollectionTagsUpdateRequest](docs/CollectionTagsUpdateRequest.md)
 - [CollectionTagsUpdateResponse](docs/CollectionTagsUpdateResponse.md)
 - [CollectionUpdateRequest](docs/CollectionUpdateRequest.md)
 - [CommentBase](docs/CommentBase.md)
 - [CommentResponse](docs/CommentResponse.md)
 - [CommentUpdateRequest](docs/CommentUpdateRequest.md)
 - [CommentsData](docs/CommentsData.md)
 - [Config](docs/Config.md)
 - [ConfigResponse](docs/ConfigResponse.md)
 - [ConfirmToolInputBody](docs/ConfirmToolInputBody.md)
 - [Connection](docs/Connection.md)
 - [ConsoleOutputEntry](docs/ConsoleOutputEntry.md)
 - [Context](docs/Context.md)
 - [ContextCompactedData](docs/ContextCompactedData.md)
 - [Conversation](docs/Conversation.md)
 - [ConversationBody](docs/ConversationBody.md)
 - [ConversationContext](docs/ConversationContext.md)
 - [ConversationWithEvents](docs/ConversationWithEvents.md)
 - [CopyFunctionSignaturesInputBody](docs/CopyFunctionSignaturesInputBody.md)
 - [CopyFunctionSignaturesOutputBody](docs/CopyFunctionSignaturesOutputBody.md)
 - [CopySignatureItem](docs/CopySignatureItem.md)
 - [CreateAIDecompOutputBody](docs/CreateAIDecompOutputBody.md)
 - [CreateAnalysisDataTypesInputBody](docs/CreateAnalysisDataTypesInputBody.md)
 - [CreateArrayDataType](docs/CreateArrayDataType.md)
 - [CreateBaseDataType](docs/CreateBaseDataType.md)
 - [CreateBitfieldDataType](docs/CreateBitfieldDataType.md)
 - [CreateCheckoutSessionInputBody](docs/CreateCheckoutSessionInputBody.md)
 - [CreateCollectionInputBody](docs/CreateCollectionInputBody.md)
 - [CreateCollectionOutputBody](docs/CreateCollectionOutputBody.md)
 - [CreateConversationInputBody](docs/CreateConversationInputBody.md)
 - [CreateConversationRequest](docs/CreateConversationRequest.md)
 - [CreateDataTypeEntry](docs/CreateDataTypeEntry.md)
 - [CreateEnumDataType](docs/CreateEnumDataType.md)
 - [CreateFunctionDataType](docs/CreateFunctionDataType.md)
 - [CreateFunctionGroupInputBody](docs/CreateFunctionGroupInputBody.md)
 - [CreateGroupInputBody](docs/CreateGroupInputBody.md)
 - [CreateIdentityInputBody](docs/CreateIdentityInputBody.md)
 - [CreateInvestigationInputBody](docs/CreateInvestigationInputBody.md)
 - [CreateIssuerInputBody](docs/CreateIssuerInputBody.md)
 - [CreateMetadata](docs/CreateMetadata.md)
 - [CreateOrganisationInputBody](docs/CreateOrganisationInputBody.md)
 - [CreatePointerDataType](docs/CreatePointerDataType.md)
 - [CreatePortalSessionInputBody](docs/CreatePortalSessionInputBody.md)
 - [CreateRequest](docs/CreateRequest.md)
 - [CreateResult](docs/CreateResult.md)
 - [CreateSecretStoreInputBody](docs/CreateSecretStoreInputBody.md)
 - [CreateStructDataType](docs/CreateStructDataType.md)
 - [CreateTeamInputBody](docs/CreateTeamInputBody.md)
 - [CreateTypedefDataType](docs/CreateTypedefDataType.md)
 - [CreateURLRequest](docs/CreateURLRequest.md)
 - [CreateURLResponse](docs/CreateURLResponse.md)
 - [CreateUnionDataType](docs/CreateUnionDataType.md)
 - [CreateUnknownDataType](docs/CreateUnknownDataType.md)
 - [CreateUserInputBody](docs/CreateUserInputBody.md)
 - [CreditTransactionBody](docs/CreditTransactionBody.md)
 - [CryptoCall](docs/CryptoCall.md)
 - [CryptoDirectMatch](docs/CryptoDirectMatch.md)
 - [CryptoExplainMetadata](docs/CryptoExplainMetadata.md)
 - [CryptoExplainResult](docs/CryptoExplainResult.md)
 - [CryptoExplainedFunction](docs/CryptoExplainedFunction.md)
 - [CryptoFinding](docs/CryptoFinding.md)
 - [CryptoScanMetadata](docs/CryptoScanMetadata.md)
 - [CryptoScanResult](docs/CryptoScanResult.md)
 - [CryptoVerification](docs/CryptoVerification.md)
 - [CurrentUser](docs/CurrentUser.md)
 - [DailyAnalysesCountOutputBody](docs/DailyAnalysesCountOutputBody.md)
 - [DailyCountBody](docs/DailyCountBody.md)
 - [DataTypeEntry](docs/DataTypeEntry.md)
 - [DataTypeEnumValueEntry](docs/DataTypeEnumValueEntry.md)
 - [DataTypeFunctionEntry](docs/DataTypeFunctionEntry.md)
 - [DataTypeFunctionParameterEntry](docs/DataTypeFunctionParameterEntry.md)
 - [DataTypeMemberEntry](docs/DataTypeMemberEntry.md)
 - [DataTypeVersion](docs/DataTypeVersion.md)
 - [DecompFailedEvent](docs/DecompFailedEvent.md)
 - [DecompFinishedEvent](docs/DecompFinishedEvent.md)
 - [DecompilationCommentContext](docs/DecompilationCommentContext.md)
 - [DecompilationData](docs/DecompilationData.md)
 - [DecompilerSummary](docs/DecompilerSummary.md)
 - [DecompilerSummaryEvidence](docs/DecompilerSummaryEvidence.md)
 - [DeleteMeBody](docs/DeleteMeBody.md)
 - [DieMatch](docs/DieMatch.md)
 - [DisassemblyOutputBody](docs/DisassemblyOutputBody.md)
 - [DisassemblySummaryEvidence](docs/DisassemblySummaryEvidence.md)
 - [Display](docs/Display.md)
 - [DnsQuery](docs/DnsQuery.md)
 - [DrakvufFileMetadata](docs/DrakvufFileMetadata.md)
 - [DynamicExecutionMetadata](docs/DynamicExecutionMetadata.md)
 - [DynamicExecutionResult](docs/DynamicExecutionResult.md)
 - [DynamicExecutionRun](docs/DynamicExecutionRun.md)
 - [DynamicExecutionRunConfig](docs/DynamicExecutionRunConfig.md)
 - [DynamicExecutionStatus](docs/DynamicExecutionStatus.md)
 - [DynamicExecutionSummary](docs/DynamicExecutionSummary.md)
 - [DynamicExecutionSummaryMetadata](docs/DynamicExecutionSummaryMetadata.md)
 - [DynamicExecutionSummaryResult](docs/DynamicExecutionSummaryResult.md)
 - [ELFImportModel](docs/ELFImportModel.md)
 - [ELFModel](docs/ELFModel.md)
 - [ELFRelocation](docs/ELFRelocation.md)
 - [ELFSection](docs/ELFSection.md)
 - [ELFSecurity](docs/ELFSecurity.md)
 - [ELFSegment](docs/ELFSegment.md)
 - [ELFSymbol](docs/ELFSymbol.md)
 - [ElfDynamicEntry](docs/ElfDynamicEntry.md)
 - [Endianness](docs/Endianness.md)
 - [EntityRef](docs/EntityRef.md)
 - [EntityUpdate](docs/EntityUpdate.md)
 - [EntrypointModel](docs/EntrypointModel.md)
 - [EnumDataType](docs/EnumDataType.md)
 - [EnumDefinition](docs/EnumDefinition.md)
 - [ErrorBody](docs/ErrorBody.md)
 - [ErrorMessage](docs/ErrorMessage.md)
 - [ErrorModel](docs/ErrorModel.md)
 - [Event](docs/Event.md)
 - [EventAGENTRUNUPDATE](docs/EventAGENTRUNUPDATE.md)
 - [EventActorBody](docs/EventActorBody.md)
 - [EventAttemptFailed](docs/EventAttemptFailed.md)
 - [EventAttemptStarted](docs/EventAttemptStarted.md)
 - [EventCONTEXTCOMPACTED](docs/EventCONTEXTCOMPACTED.md)
 - [EventData](docs/EventData.md)
 - [EventDecompFailed](docs/EventDecompFailed.md)
 - [EventDecompFinished](docs/EventDecompFinished.md)
 - [EventMessage](docs/EventMessage.md)
 - [EventNamesFinished](docs/EventNamesFinished.md)
 - [EventProse](docs/EventProse.md)
 - [EventRUNCANCELLED](docs/EventRUNCANCELLED.md)
 - [EventRUNERROR](docs/EventRUNERROR.md)
 - [EventRUNFINISHED](docs/EventRUNFINISHED.md)
 - [EventRUNSTARTED](docs/EventRUNSTARTED.md)
 - [EventRenameApplied](docs/EventRenameApplied.md)
 - [EventSTEPFINISHED](docs/EventSTEPFINISHED.md)
 - [EventSTEPSTARTED](docs/EventSTEPSTARTED.md)
 - [EventSourceDelta](docs/EventSourceDelta.md)
 - [EventSourceReset](docs/EventSourceReset.md)
 - [EventTEXTMESSAGECONTENT](docs/EventTEXTMESSAGECONTENT.md)
 - [EventTEXTMESSAGEEND](docs/EventTEXTMESSAGEEND.md)
 - [EventTEXTMESSAGESTART](docs/EventTEXTMESSAGESTART.md)
 - [EventTITLEUPDATED](docs/EventTITLEUPDATED.md)
 - [EventTOOLCALLARGSDELTA](docs/EventTOOLCALLARGSDELTA.md)
 - [EventTOOLCALLEND](docs/EventTOOLCALLEND.md)
 - [EventTOOLCALLPROGRESS](docs/EventTOOLCALLPROGRESS.md)
 - [EventTOOLCALLRESULT](docs/EventTOOLCALLRESULT.md)
 - [EventTOOLCALLSTART](docs/EventTOOLCALLSTART.md)
 - [EventTOOLCONFIRMATIONANSWERED](docs/EventTOOLCONFIRMATIONANSWERED.md)
 - [EventTOOLCONFIRMATIONREQUIRED](docs/EventTOOLCONFIRMATIONREQUIRED.md)
 - [EventTypesApplied](docs/EventTypesApplied.md)
 - [EventTypesSuggested](docs/EventTypesSuggested.md)
 - [EventWarning](docs/EventWarning.md)
 - [EvidenceAddedEvent](docs/EvidenceAddedEvent.md)
 - [EvidenceAnalysisAttachedEvent](docs/EvidenceAnalysisAttachedEvent.md)
 - [EvidenceBody](docs/EvidenceBody.md)
 - [EvidenceEffect](docs/EvidenceEffect.md)
 - [EvidenceExtractionChangedData](docs/EvidenceExtractionChangedData.md)
 - [EvidenceExtractionChangedEvent](docs/EvidenceExtractionChangedEvent.md)
 - [EvidenceInner](docs/EvidenceInner.md)
 - [EvidenceRemovedEvent](docs/EvidenceRemovedEvent.md)
 - [EvidenceRenamedData](docs/EvidenceRenamedData.md)
 - [EvidenceRenamedEvent](docs/EvidenceRenamedEvent.md)
 - [EvidenceSandboxConfig](docs/EvidenceSandboxConfig.md)
 - [EvidenceStrength](docs/EvidenceStrength.md)
 - [Example](docs/Example.md)
 - [ExecutionCall](docs/ExecutionCall.md)
 - [ExecutionDirectMatch](docs/ExecutionDirectMatch.md)
 - [ExecutionExplainMetadata](docs/ExecutionExplainMetadata.md)
 - [ExecutionExplainResult](docs/ExecutionExplainResult.md)
 - [ExecutionExplainedFunction](docs/ExecutionExplainedFunction.md)
 - [ExecutionFinding](docs/ExecutionFinding.md)
 - [ExecutionScanMetadata](docs/ExecutionScanMetadata.md)
 - [ExecutionScanResult](docs/ExecutionScanResult.md)
 - [ExecutionVerification](docs/ExecutionVerification.md)
 - [ExportModel](docs/ExportModel.md)
 - [ExtractEvidenceInputBody](docs/ExtractEvidenceInputBody.md)
 - [ExtractedBinary](docs/ExtractedBinary.md)
 - [ExtractedURL](docs/ExtractedURL.md)
 - [ExtractionFailure](docs/ExtractionFailure.md)
 - [FeedbackOutputBody](docs/FeedbackOutputBody.md)
 - [FeedbackSubmission](docs/FeedbackSubmission.md)
 - [FileActivityEntry](docs/FileActivityEntry.md)
 - [FileFormat](docs/FileFormat.md)
 - [FileHashes](docs/FileHashes.md)
 - [FileMetadata](docs/FileMetadata.md)
 - [FilesystemAnalyseMetadata](docs/FilesystemAnalyseMetadata.md)
 - [FilesystemAnalyseResult](docs/FilesystemAnalyseResult.md)
 - [FilesystemCall](docs/FilesystemCall.md)
 - [FilesystemDirectMatch](docs/FilesystemDirectMatch.md)
 - [FilesystemExplainedFunction](docs/FilesystemExplainedFunction.md)
 - [FilesystemFinding](docs/FilesystemFinding.md)
 - [FilesystemScanMetadata](docs/FilesystemScanMetadata.md)
 - [FilesystemScanResult](docs/FilesystemScanResult.md)
 - [FilesystemVerification](docs/FilesystemVerification.md)
 - [Filters](docs/Filters.md)
 - [Finding](docs/Finding.md)
 - [FindingAddedData](docs/FindingAddedData.md)
 - [FindingAddedEvent](docs/FindingAddedEvent.md)
 - [FindingBody](docs/FindingBody.md)
 - [FindingCountsBody](docs/FindingCountsBody.md)
 - [FormFile](docs/FormFile.md)
 - [FunctionBlockDestinationResponse](docs/FunctionBlockDestinationResponse.md)
 - [FunctionBlockResponse](docs/FunctionBlockResponse.md)
 - [FunctionBlocksResponse](docs/FunctionBlocksResponse.md)
 - [FunctionBoundary](docs/FunctionBoundary.md)
 - [FunctionCallEdges](docs/FunctionCallEdges.md)
 - [FunctionCapabilityResponse](docs/FunctionCapabilityResponse.md)
 - [FunctionDataType](docs/FunctionDataType.md)
 - [FunctionDetailsOutputBody](docs/FunctionDetailsOutputBody.md)
 - [FunctionGlobalVariable](docs/FunctionGlobalVariable.md)
 - [FunctionGroupBody](docs/FunctionGroupBody.md)
 - [FunctionGroupFunctionsInputBody](docs/FunctionGroupFunctionsInputBody.md)
 - [FunctionGroupMemberBody](docs/FunctionGroupMemberBody.md)
 - [FunctionListItem](docs/FunctionListItem.md)
 - [FunctionLocalVariableResponse](docs/FunctionLocalVariableResponse.md)
 - [FunctionMapping](docs/FunctionMapping.md)
 - [FunctionMatch](docs/FunctionMatch.md)
 - [FunctionNameHistory](docs/FunctionNameHistory.md)
 - [FunctionParamResponse](docs/FunctionParamResponse.md)
 - [FunctionRename](docs/FunctionRename.md)
 - [FunctionRenameMap](docs/FunctionRenameMap.md)
 - [FunctionSearchResponse](docs/FunctionSearchResponse.md)
 - [FunctionSearchResult](docs/FunctionSearchResult.md)
 - [FunctionSearchResultBody](docs/FunctionSearchResultBody.md)
 - [FunctionSignatureBody](docs/FunctionSignatureBody.md)
 - [FunctionSignatureEntry](docs/FunctionSignatureEntry.md)
 - [FunctionSignatureVersion](docs/FunctionSignatureVersion.md)
 - [FunctionSimilarity](docs/FunctionSimilarity.md)
 - [FunctionSimilarityEvidence](docs/FunctionSimilarityEvidence.md)
 - [FunctionSourceType](docs/FunctionSourceType.md)
 - [FunctionStringItem](docs/FunctionStringItem.md)
 - [FunctionTypeDefinition](docs/FunctionTypeDefinition.md)
 - [FunctionUsage](docs/FunctionUsage.md)
 - [FunctionsDetailResponse](docs/FunctionsDetailResponse.md)
 - [FunctionsListRename](docs/FunctionsListRename.md)
 - [FunctionsProgressOutputBody](docs/FunctionsProgressOutputBody.md)
 - [GeneratePDFOutputBody](docs/GeneratePDFOutputBody.md)
 - [GetAPIKeysOutputBody](docs/GetAPIKeysOutputBody.md)
 - [GetAdditionalDetailsOutputBody](docs/GetAdditionalDetailsOutputBody.md)
 - [GetAdditionalDetailsStatusOutputBody](docs/GetAdditionalDetailsStatusOutputBody.md)
 - [GetAiDecompilationRatingResponse](docs/GetAiDecompilationRatingResponse.md)
 - [GetAnalysisLogsOutputBody](docs/GetAnalysisLogsOutputBody.md)
 - [GetAnalysisStringsStatusOutputBody](docs/GetAnalysisStringsStatusOutputBody.md)
 - [GetBinaryExternalsOutputBody](docs/GetBinaryExternalsOutputBody.md)
 - [GetCollectionOutputBody](docs/GetCollectionOutputBody.md)
 - [GetConfigOutputBody](docs/GetConfigOutputBody.md)
 - [GetCreditEstimatesOutputBody](docs/GetCreditEstimatesOutputBody.md)
 - [GetDataTypeHistoryBody](docs/GetDataTypeHistoryBody.md)
 - [GetDieInfoOutputBody](docs/GetDieInfoOutputBody.md)
 - [GetFindingOutputBody](docs/GetFindingOutputBody.md)
 - [GetFunctionGroupOutputBody](docs/GetFunctionGroupOutputBody.md)
 - [GetFunctionMapsOutputBody](docs/GetFunctionMapsOutputBody.md)
 - [GetFunctionSignatureHistoryBody](docs/GetFunctionSignatureHistoryBody.md)
 - [GetGlobalHistoryOutputBody](docs/GetGlobalHistoryOutputBody.md)
 - [GetInvestigationOutputBody](docs/GetInvestigationOutputBody.md)
 - [GetMatchesOutputBody](docs/GetMatchesOutputBody.md)
 - [GetMatchesStatusOutputBody](docs/GetMatchesStatusOutputBody.md)
 - [GetModelsOutputBody](docs/GetModelsOutputBody.md)
 - [GetProductsOutputBody](docs/GetProductsOutputBody.md)
 - [GetPublicUserOutputBody](docs/GetPublicUserOutputBody.md)
 - [GetPublicUserResponse](docs/GetPublicUserResponse.md)
 - [GetRelatedBinariesOutputBody](docs/GetRelatedBinariesOutputBody.md)
 - [GetRelatedStatusOutputBody](docs/GetRelatedStatusOutputBody.md)
 - [GetSubscriptionOutputBody](docs/GetSubscriptionOutputBody.md)
 - [GetTokensResponse](docs/GetTokensResponse.md)
 - [GetUserActivityOutputBody](docs/GetUserActivityOutputBody.md)
 - [GlobalVariable](docs/GlobalVariable.md)
 - [GlobalVariableVersion](docs/GlobalVariableVersion.md)
 - [GrantAccessInputBody](docs/GrantAccessInputBody.md)
 - [HardcodedSecretEvidence](docs/HardcodedSecretEvidence.md)
 - [HistoryActor](docs/HistoryActor.md)
 - [HistoryEntry](docs/HistoryEntry.md)
 - [HttpRequest](docs/HttpRequest.md)
 - [IOC](docs/IOC.md)
 - [ISA](docs/ISA.md)
 - [IconModel](docs/IconModel.md)
 - [ImportDynamicExecutionFileOutputBody](docs/ImportDynamicExecutionFileOutputBody.md)
 - [ImportModel](docs/ImportModel.md)
 - [ImportedAPICallEvidence](docs/ImportedAPICallEvidence.md)
 - [ImportedApi](docs/ImportedApi.md)
 - [ImportedApiCall](docs/ImportedApiCall.md)
 - [ImportedFunctionCallerEntry](docs/ImportedFunctionCallerEntry.md)
 - [ImportedFunctionDetailOutputBody](docs/ImportedFunctionDetailOutputBody.md)
 - [ImportedFunctionEntry](docs/ImportedFunctionEntry.md)
 - [IndirectCallSite](docs/IndirectCallSite.md)
 - [IndirectCallSitesOutputBody](docs/IndirectCallSitesOutputBody.md)
 - [InlineComment](docs/InlineComment.md)
 - [InputBody](docs/InputBody.md)
 - [InsertAnalysisLogRequest](docs/InsertAnalysisLogRequest.md)
 - [InvestigationBody](docs/InvestigationBody.md)
 - [InvestigationCaseTypeChangedData](docs/InvestigationCaseTypeChangedData.md)
 - [InvestigationCaseTypeChangedEvent](docs/InvestigationCaseTypeChangedEvent.md)
 - [InvestigationCreatedData](docs/InvestigationCreatedData.md)
 - [InvestigationCreatedEvent](docs/InvestigationCreatedEvent.md)
 - [InvestigationEventItem](docs/InvestigationEventItem.md)
 - [InvestigationExportMetadata](docs/InvestigationExportMetadata.md)
 - [InvestigationExportResult](docs/InvestigationExportResult.md)
 - [InvestigationListItemBody](docs/InvestigationListItemBody.md)
 - [InvestigationNameChangedData](docs/InvestigationNameChangedData.md)
 - [InvestigationNameChangedEvent](docs/InvestigationNameChangedEvent.md)
 - [InvestigationScopeChangedData](docs/InvestigationScopeChangedData.md)
 - [InvestigationScopeChangedEvent](docs/InvestigationScopeChangedEvent.md)
 - [InvestigationSeverityChangedData](docs/InvestigationSeverityChangedData.md)
 - [InvestigationSeverityChangedEvent](docs/InvestigationSeverityChangedEvent.md)
 - [InvestigationStatusChangedData](docs/InvestigationStatusChangedData.md)
 - [InvestigationStatusChangedEvent](docs/InvestigationStatusChangedEvent.md)
 - [InviteUserInputBody](docs/InviteUserInputBody.md)
 - [IssuerAllowedDomain](docs/IssuerAllowedDomain.md)
 - [KnownConstantEvidence](docs/KnownConstantEvidence.md)
 - [Library](docs/Library.md)
 - [LineAttributionsData](docs/LineAttributionsData.md)
 - [ListAccessRulesOutputBody](docs/ListAccessRulesOutputBody.md)
 - [ListAgentRunsOutputBody](docs/ListAgentRunsOutputBody.md)
 - [ListAllAnalysesOutputBody](docs/ListAllAnalysesOutputBody.md)
 - [ListAnalysesOutputBody](docs/ListAnalysesOutputBody.md)
 - [ListAnalysisDataTypesOutputBody](docs/ListAnalysisDataTypesOutputBody.md)
 - [ListAnalysisFunctionsOutputBody](docs/ListAnalysisFunctionsOutputBody.md)
 - [ListAnalysisGlobalsOutputBody](docs/ListAnalysisGlobalsOutputBody.md)
 - [ListAnalysisStringsOutputBody](docs/ListAnalysisStringsOutputBody.md)
 - [ListArchiveContentsOutputBody](docs/ListArchiveContentsOutputBody.md)
 - [ListCollectionResults](docs/ListCollectionResults.md)
 - [ListCollectionsOutputBody](docs/ListCollectionsOutputBody.md)
 - [ListConversationsOutputBody](docs/ListConversationsOutputBody.md)
 - [ListDataTypeFunctionsBody](docs/ListDataTypeFunctionsBody.md)
 - [ListDynamicExecutionRunsOutputBody](docs/ListDynamicExecutionRunsOutputBody.md)
 - [ListEventsOutputBody](docs/ListEventsOutputBody.md)
 - [ListEvidenceOutputBody](docs/ListEvidenceOutputBody.md)
 - [ListExampleAnalysesOutputBody](docs/ListExampleAnalysesOutputBody.md)
 - [ListFindingsOutputBody](docs/ListFindingsOutputBody.md)
 - [ListFunctionGlobalsOutputBody](docs/ListFunctionGlobalsOutputBody.md)
 - [ListFunctionGroupsOutputBody](docs/ListFunctionGroupsOutputBody.md)
 - [ListFunctionSignaturesOutputBody](docs/ListFunctionSignaturesOutputBody.md)
 - [ListFunctionStringsOutputBody](docs/ListFunctionStringsOutputBody.md)
 - [ListGlobalFunctionsOutputBody](docs/ListGlobalFunctionsOutputBody.md)
 - [ListIOCsOutputBody](docs/ListIOCsOutputBody.md)
 - [ListImportedFunctionsOutputBody](docs/ListImportedFunctionsOutputBody.md)
 - [ListInvestigationsOutputBody](docs/ListInvestigationsOutputBody.md)
 - [ListLibrariesOutputBody](docs/ListLibrariesOutputBody.md)
 - [ListMalwareFamiliesOutputBody](docs/ListMalwareFamiliesOutputBody.md)
 - [ListOperationPrerequisitesOutputBody](docs/ListOperationPrerequisitesOutputBody.md)
 - [ListPrincipalsOutputBody](docs/ListPrincipalsOutputBody.md)
 - [ListPublicUsersOutputBody](docs/ListPublicUsersOutputBody.md)
 - [ListSecretStoreOutputBody](docs/ListSecretStoreOutputBody.md)
 - [ListSpendOutputBody](docs/ListSpendOutputBody.md)
 - [ListTeamsOutputBody](docs/ListTeamsOutputBody.md)
 - [ListTopFamiliesOutputBody](docs/ListTopFamiliesOutputBody.md)
 - [ListTopLibrariesOutputBody](docs/ListTopLibrariesOutputBody.md)
 - [ListTrialsOutputBody](docs/ListTrialsOutputBody.md)
 - [ListUserCreditTransactionsOutputBody](docs/ListUserCreditTransactionsOutputBody.md)
 - [ListUsersOutputBody](docs/ListUsersOutputBody.md)
 - [ListedTeam](docs/ListedTeam.md)
 - [LiveMessage](docs/LiveMessage.md)
 - [LocationOutputBody](docs/LocationOutputBody.md)
 - [Logs](docs/Logs.md)
 - [LookupAnalysisByBinaryIDOutputBody](docs/LookupAnalysisByBinaryIDOutputBody.md)
 - [MITRETechnique](docs/MITRETechnique.md)
 - [MalwareFamily](docs/MalwareFamily.md)
 - [MatchFilters](docs/MatchFilters.md)
 - [MatchedFunction](docs/MatchedFunction.md)
 - [MemdumpEntry](docs/MemdumpEntry.md)
 - [MessageBody](docs/MessageBody.md)
 - [Meta](docs/Meta.md)
 - [MetaModel](docs/MetaModel.md)
 - [Metadata](docs/Metadata.md)
 - [ModelInterpretation](docs/ModelInterpretation.md)
 - [ModelInterpretationEvidence](docs/ModelInterpretationEvidence.md)
 - [ModelName](docs/ModelName.md)
 - [ModelsResponse](docs/ModelsResponse.md)
 - [ModuleLoadEntry](docs/ModuleLoadEntry.md)
 - [MutexEntry](docs/MutexEntry.md)
 - [NameConfidence](docs/NameConfidence.md)
 - [NameSourceType](docs/NameSourceType.md)
 - [NamesFinishedEvent](docs/NamesFinishedEvent.md)
 - [NetworkActivity](docs/NetworkActivity.md)
 - [NetworkingCall](docs/NetworkingCall.md)
 - [NetworkingDirectMatch](docs/NetworkingDirectMatch.md)
 - [NetworkingExplainMetadata](docs/NetworkingExplainMetadata.md)
 - [NetworkingExplainResult](docs/NetworkingExplainResult.md)
 - [NetworkingExplainedFunction](docs/NetworkingExplainedFunction.md)
 - [NetworkingFinding](docs/NetworkingFinding.md)
 - [NetworkingScanMetadata](docs/NetworkingScanMetadata.md)
 - [NetworkingScanResult](docs/NetworkingScanResult.md)
 - [NetworkingVerification](docs/NetworkingVerification.md)
 - [OIDCCallbackInputBody](docs/OIDCCallbackInputBody.md)
 - [OperandXref](docs/OperandXref.md)
 - [OperationBinaryExportMetadataBinaryExportResult](docs/OperationBinaryExportMetadataBinaryExportResult.md)
 - [OperationCostBody](docs/OperationCostBody.md)
 - [OperationCreateMetadataCreateResult](docs/OperationCreateMetadataCreateResult.md)
 - [OperationCryptoExplainMetadataCryptoExplainResult](docs/OperationCryptoExplainMetadataCryptoExplainResult.md)
 - [OperationCryptoScanMetadataCryptoScanResult](docs/OperationCryptoScanMetadataCryptoScanResult.md)
 - [OperationDynamicExecutionMetadataDynamicExecutionResult](docs/OperationDynamicExecutionMetadataDynamicExecutionResult.md)
 - [OperationDynamicExecutionSummaryMetadataDynamicExecutionSummaryResult](docs/OperationDynamicExecutionSummaryMetadataDynamicExecutionSummaryResult.md)
 - [OperationExecutionExplainMetadataExecutionExplainResult](docs/OperationExecutionExplainMetadataExecutionExplainResult.md)
 - [OperationExecutionScanMetadataExecutionScanResult](docs/OperationExecutionScanMetadataExecutionScanResult.md)
 - [OperationFilesystemAnalyseMetadataFilesystemAnalyseResult](docs/OperationFilesystemAnalyseMetadataFilesystemAnalyseResult.md)
 - [OperationFilesystemScanMetadataFilesystemScanResult](docs/OperationFilesystemScanMetadataFilesystemScanResult.md)
 - [OperationInvestigationExportMetadataInvestigationExportResult](docs/OperationInvestigationExportMetadataInvestigationExportResult.md)
 - [OperationMetadataCapabilitiesResult](docs/OperationMetadataCapabilitiesResult.md)
 - [OperationMetadataRemediationResult](docs/OperationMetadataRemediationResult.md)
 - [OperationMetadataReportResult](docs/OperationMetadataReportResult.md)
 - [OperationMetadataThreatReportResult](docs/OperationMetadataThreatReportResult.md)
 - [OperationMetadataTriageResult](docs/OperationMetadataTriageResult.md)
 - [OperationNetworkingExplainMetadataNetworkingExplainResult](docs/OperationNetworkingExplainMetadataNetworkingExplainResult.md)
 - [OperationNetworkingScanMetadataNetworkingScanResult](docs/OperationNetworkingScanMetadataNetworkingScanResult.md)
 - [OperationPrerequisitesBody](docs/OperationPrerequisitesBody.md)
 - [OperationRenameUnnamedFunctionsMetadataRenameUnnamedFunctionsResult](docs/OperationRenameUnnamedFunctionsMetadataRenameUnnamedFunctionsResult.md)
 - [OperationSecurityScanMetadataSecurityScanResult](docs/OperationSecurityScanMetadataSecurityScanResult.md)
 - [OperationVirusTotalScanMetadataVirusTotalScanResult](docs/OperationVirusTotalScanMetadataVirusTotalScanResult.md)
 - [OperationWorkflowProgressResultBody](docs/OperationWorkflowProgressResultBody.md)
 - [Order](docs/Order.md)
 - [Organisation](docs/Organisation.md)
 - [OrganisationGroup](docs/OrganisationGroup.md)
 - [OrganisationIssuer](docs/OrganisationIssuer.md)
 - [OrganisationOwner](docs/OrganisationOwner.md)
 - [PDBDebugModel](docs/PDBDebugModel.md)
 - [PEModel](docs/PEModel.md)
 - [PaginationModel](docs/PaginationModel.md)
 - [Params](docs/Params.md)
 - [PasswordResetInputBody](docs/PasswordResetInputBody.md)
 - [PatchCollectionBinariesInputBody](docs/PatchCollectionBinariesInputBody.md)
 - [PatchCollectionBinariesOutputBody](docs/PatchCollectionBinariesOutputBody.md)
 - [PatchCollectionInputBody](docs/PatchCollectionInputBody.md)
 - [PatchCollectionOutputBody](docs/PatchCollectionOutputBody.md)
 - [PatchCollectionTagsInputBody](docs/PatchCollectionTagsInputBody.md)
 - [PatchCollectionTagsOutputBody](docs/PatchCollectionTagsOutputBody.md)
 - [PatchCommentBody](docs/PatchCommentBody.md)
 - [PatchEvidenceInputBody](docs/PatchEvidenceInputBody.md)
 - [PatchInvestigationInputBody](docs/PatchInvestigationInputBody.md)
 - [PcapBodyInfo](docs/PcapBodyInfo.md)
 - [Permissions](docs/Permissions.md)
 - [Platform](docs/Platform.md)
 - [PointerDataType](docs/PointerDataType.md)
 - [PointerDefinition](docs/PointerDefinition.md)
 - [PriceOutput](docs/PriceOutput.md)
 - [PriceSummary](docs/PriceSummary.md)
 - [PrincipalBody](docs/PrincipalBody.md)
 - [ProcessActivityEntry](docs/ProcessActivityEntry.md)
 - [ProcessMemdumps](docs/ProcessMemdumps.md)
 - [ProcessNode](docs/ProcessNode.md)
 - [ProcessTree](docs/ProcessTree.md)
 - [ProductOutput](docs/ProductOutput.md)
 - [ProductSummary](docs/ProductSummary.md)
 - [ProgressMessage](docs/ProgressMessage.md)
 - [ProgressPass](docs/ProgressPass.md)
 - [ProseEvent](docs/ProseEvent.md)
 - [ProtocolsAgentResponse](docs/ProtocolsAgentResponse.md)
 - [PublicTeamBody](docs/PublicTeamBody.md)
 - [PublicUserBody](docs/PublicUserBody.md)
 - [QueuedWorkflowTaskResponse](docs/QueuedWorkflowTaskResponse.md)
 - [RatingOutputBody](docs/RatingOutputBody.md)
 - [Recent](docs/Recent.md)
 - [RecordedFeedback](docs/RecordedFeedback.md)
 - [ReferencedConstant](docs/ReferencedConstant.md)
 - [ReferencedConstantEvidence](docs/ReferencedConstantEvidence.md)
 - [RefreshBody](docs/RefreshBody.md)
 - [RegenerateOutputBody](docs/RegenerateOutputBody.md)
 - [RegisterUserInputBody](docs/RegisterUserInputBody.md)
 - [RegistrationProfile](docs/RegistrationProfile.md)
 - [RegistryOperation](docs/RegistryOperation.md)
 - [RelatedBinary](docs/RelatedBinary.md)
 - [RelativeBinaryResponse](docs/RelativeBinaryResponse.md)
 - [RemediationAgentResponse](docs/RemediationAgentResponse.md)
 - [RemediationResult](docs/RemediationResult.md)
 - [RemoveCollectionBinariesInputBody](docs/RemoveCollectionBinariesInputBody.md)
 - [RenameAppliedEvent](docs/RenameAppliedEvent.md)
 - [RenameInputBody](docs/RenameInputBody.md)
 - [RenameOutputBody](docs/RenameOutputBody.md)
 - [RenameUnnamedFunctionsMetadata](docs/RenameUnnamedFunctionsMetadata.md)
 - [RenameUnnamedFunctionsResult](docs/RenameUnnamedFunctionsResult.md)
 - [RenderedToken](docs/RenderedToken.md)
 - [ReportAPICombinationEvidence](docs/ReportAPICombinationEvidence.md)
 - [ReportAnalysisBody](docs/ReportAnalysisBody.md)
 - [ReportAnalysisResponse](docs/ReportAnalysisResponse.md)
 - [ReportBytesConstant](docs/ReportBytesConstant.md)
 - [ReportCallChain](docs/ReportCallChain.md)
 - [ReportCodeSummary](docs/ReportCodeSummary.md)
 - [ReportEvent](docs/ReportEvent.md)
 - [ReportFinding](docs/ReportFinding.md)
 - [ReportFindingEvidenceInner](docs/ReportFindingEvidenceInner.md)
 - [ReportFunctionSimilarity](docs/ReportFunctionSimilarity.md)
 - [ReportImportedAPI](docs/ReportImportedAPI.md)
 - [ReportImportedAPICall](docs/ReportImportedAPICall.md)
 - [ReportImportedAPICallEvidence](docs/ReportImportedAPICallEvidence.md)
 - [ReportInfo](docs/ReportInfo.md)
 - [ReportMeta](docs/ReportMeta.md)
 - [ReportModelInterpretation](docs/ReportModelInterpretation.md)
 - [ReportOptions](docs/ReportOptions.md)
 - [ReportReachabilityStatus](docs/ReportReachabilityStatus.md)
 - [ReportReferencedConstant](docs/ReportReferencedConstant.md)
 - [ReportResult](docs/ReportResult.md)
 - [ReportStringMatch](docs/ReportStringMatch.md)
 - [ReportSubject](docs/ReportSubject.md)
 - [RequestedConfigBody](docs/RequestedConfigBody.md)
 - [RequestedOperation](docs/RequestedOperation.md)
 - [RequeueAnalysisRequest](docs/RequeueAnalysisRequest.md)
 - [ResendVerificationEmailInputBody](docs/ResendVerificationEmailInputBody.md)
 - [ResolvedEntity](docs/ResolvedEntity.md)
 - [ResultBody](docs/ResultBody.md)
 - [RevokeBody](docs/RevokeBody.md)
 - [RollupBody](docs/RollupBody.md)
 - [RuleKind](docs/RuleKind.md)
 - [RunCancelledData](docs/RunCancelledData.md)
 - [RunDynamicExecutionInputBody](docs/RunDynamicExecutionInputBody.md)
 - [RunErrorData](docs/RunErrorData.md)
 - [RunFinishedData](docs/RunFinishedData.md)
 - [RunStartedData](docs/RunStartedData.md)
 - [SSOProvider](docs/SSOProvider.md)
 - [SSOProvidersOutputBody](docs/SSOProvidersOutputBody.md)
 - [SandboxConfig](docs/SandboxConfig.md)
 - [SandboxOptions](docs/SandboxOptions.md)
 - [SandboxRunUpdatedData](docs/SandboxRunUpdatedData.md)
 - [SandboxRunUpdatedEvent](docs/SandboxRunUpdatedEvent.md)
 - [SandboxStartMethod](docs/SandboxStartMethod.md)
 - [SandboxTimeout](docs/SandboxTimeout.md)
 - [ScheduledTaskEntry](docs/ScheduledTaskEntry.md)
 - [ScrapeThirdPartyConfig](docs/ScrapeThirdPartyConfig.md)
 - [ScreenshotEntry](docs/ScreenshotEntry.md)
 - [ScreenshotsIndex](docs/ScreenshotsIndex.md)
 - [SearchBinariesOutputBody](docs/SearchBinariesOutputBody.md)
 - [SearchFunctionsOutputBody](docs/SearchFunctionsOutputBody.md)
 - [SearchTagsOutputBody](docs/SearchTagsOutputBody.md)
 - [SecretBody](docs/SecretBody.md)
 - [SecretsAgentResponse](docs/SecretsAgentResponse.md)
 - [SectionModel](docs/SectionModel.md)
 - [SecurityFinding](docs/SecurityFinding.md)
 - [SecurityModel](docs/SecurityModel.md)
 - [SecurityScanMetadata](docs/SecurityScanMetadata.md)
 - [SecurityScanResult](docs/SecurityScanResult.md)
 - [SegmentInfo](docs/SegmentInfo.md)
 - [SendMessageRequest](docs/SendMessageRequest.md)
 - [ServerSentEventsInner](docs/ServerSentEventsInner.md)
 - [ServerSentEventsInner1](docs/ServerSentEventsInner1.md)
 - [ServiceEntry](docs/ServiceEntry.md)
 - [SessionOutputBody](docs/SessionOutputBody.md)
 - [SetBudgetInputBody](docs/SetBudgetInputBody.md)
 - [SignatureParameterEntry](docs/SignatureParameterEntry.md)
 - [SignatureParameterInput](docs/SignatureParameterInput.md)
 - [SignatureStorageEntry](docs/SignatureStorageEntry.md)
 - [SignatureStorageInput](docs/SignatureStorageInput.md)
 - [SingleCodeCertificateModel](docs/SingleCodeCertificateModel.md)
 - [SingleCodeSignatureModel](docs/SingleCodeSignatureModel.md)
 - [SinglePDBEntryModel](docs/SinglePDBEntryModel.md)
 - [SingleSectionModel](docs/SingleSectionModel.md)
 - [SizeBucketBody](docs/SizeBucketBody.md)
 - [SoftwareTypeCountsBody](docs/SoftwareTypeCountsBody.md)
 - [SourceDeltaEvent](docs/SourceDeltaEvent.md)
 - [SourceResetEvent](docs/SourceResetEvent.md)
 - [SpendBody](docs/SpendBody.md)
 - [SseEventAgentRunUpdateData](docs/SseEventAgentRunUpdateData.md)
 - [SseEventContextCompactedData](docs/SseEventContextCompactedData.md)
 - [SseEventRunCancelledData](docs/SseEventRunCancelledData.md)
 - [SseEventRunErrorData](docs/SseEventRunErrorData.md)
 - [SseEventRunFinishedData](docs/SseEventRunFinishedData.md)
 - [SseEventRunStartedData](docs/SseEventRunStartedData.md)
 - [SseEventStepFinishedData](docs/SseEventStepFinishedData.md)
 - [SseEventStepStartedData](docs/SseEventStepStartedData.md)
 - [SseEventTextMessageContentData](docs/SseEventTextMessageContentData.md)
 - [SseEventTextMessageEndData](docs/SseEventTextMessageEndData.md)
 - [SseEventTextMessageStartData](docs/SseEventTextMessageStartData.md)
 - [SseEventTitleUpdatedData](docs/SseEventTitleUpdatedData.md)
 - [SseEventToolCallArgsDeltaData](docs/SseEventToolCallArgsDeltaData.md)
 - [SseEventToolCallEndData](docs/SseEventToolCallEndData.md)
 - [SseEventToolCallProgressData](docs/SseEventToolCallProgressData.md)
 - [SseEventToolCallResultData](docs/SseEventToolCallResultData.md)
 - [SseEventToolCallStartData](docs/SseEventToolCallStartData.md)
 - [SseEventToolConfirmationAnsweredData](docs/SseEventToolConfirmationAnsweredData.md)
 - [SseEventToolConfirmationRequiredData](docs/SseEventToolConfirmationRequiredData.md)
 - [StartBatchMatchingInputBody](docs/StartBatchMatchingInputBody.md)
 - [StartMatchingForAnalysisInputBody](docs/StartMatchingForAnalysisInputBody.md)
 - [StartMatchingForFunctionsInputBody](docs/StartMatchingForFunctionsInputBody.md)
 - [StartMatchingOutputBody](docs/StartMatchingOutputBody.md)
 - [StartTrialInputBody](docs/StartTrialInputBody.md)
 - [StartupInfo](docs/StartupInfo.md)
 - [Status](docs/Status.md)
 - [StatusBody](docs/StatusBody.md)
 - [StatusInput](docs/StatusInput.md)
 - [StatusOutput](docs/StatusOutput.md)
 - [StatusResponse](docs/StatusResponse.md)
 - [StepFinishedData](docs/StepFinishedData.md)
 - [StepStartedData](docs/StepStartedData.md)
 - [StringMatch](docs/StringMatch.md)
 - [StringMatchEvidence](docs/StringMatchEvidence.md)
 - [StructDataType](docs/StructDataType.md)
 - [StructDefinition](docs/StructDefinition.md)
 - [Subject](docs/Subject.md)
 - [SubjectAnyOf](docs/SubjectAnyOf.md)
 - [SubjectAnyOf1](docs/SubjectAnyOf1.md)
 - [SubjectAnyOf2](docs/SubjectAnyOf2.md)
 - [SubjectAnyOf3](docs/SubjectAnyOf3.md)
 - [SubmitFeedbackBody](docs/SubmitFeedbackBody.md)
 - [SubmitFeedbackInputBody](docs/SubmitFeedbackInputBody.md)
 - [SubmitFeedbackOutputBody](docs/SubmitFeedbackOutputBody.md)
 - [SubmitUserFeedbackRequest](docs/SubmitUserFeedbackRequest.md)
 - [SubscribeMessage](docs/SubscribeMessage.md)
 - [SubscribedMessage](docs/SubscribedMessage.md)
 - [SuggestedHole](docs/SuggestedHole.md)
 - [SuggestedMemberView](docs/SuggestedMemberView.md)
 - [SuggestedTypeView](docs/SuggestedTypeView.md)
 - [SummaryData](docs/SummaryData.md)
 - [Symbols](docs/Symbols.md)
 - [Tag](docs/Tag.md)
 - [TagItem](docs/TagItem.md)
 - [TagResponse](docs/TagResponse.md)
 - [TagSearchResponse](docs/TagSearchResponse.md)
 - [TagSearchResult](docs/TagSearchResult.md)
 - [TagSearchResultBody](docs/TagSearchResultBody.md)
 - [TaskStatusResponse](docs/TaskStatusResponse.md)
 - [TcpCarvedFile](docs/TcpCarvedFile.md)
 - [Team](docs/Team.md)
 - [TeamMember](docs/TeamMember.md)
 - [Technique](docs/Technique.md)
 - [TextMessageContentData](docs/TextMessageContentData.md)
 - [TextMessageEndData](docs/TextMessageEndData.md)
 - [TextMessageStartData](docs/TextMessageStartData.md)
 - [ThreatReportResult](docs/ThreatReportResult.md)
 - [TimestampModel](docs/TimestampModel.md)
 - [TitleUpdatedData](docs/TitleUpdatedData.md)
 - [Token](docs/Token.md)
 - [TokenInputBody](docs/TokenInputBody.md)
 - [TokenResponse](docs/TokenResponse.md)
 - [TokenisedData](docs/TokenisedData.md)
 - [ToolCallArgsDeltaData](docs/ToolCallArgsDeltaData.md)
 - [ToolCallEndData](docs/ToolCallEndData.md)
 - [ToolCallProgressData](docs/ToolCallProgressData.md)
 - [ToolCallResultData](docs/ToolCallResultData.md)
 - [ToolCallStartData](docs/ToolCallStartData.md)
 - [ToolConfirmationAnsweredData](docs/ToolConfirmationAnsweredData.md)
 - [ToolConfirmationRequiredData](docs/ToolConfirmationRequiredData.md)
 - [TopFamily](docs/TopFamily.md)
 - [TraceTruncationResult](docs/TraceTruncationResult.md)
 - [TriageFunction](docs/TriageFunction.md)
 - [TriageFunctionResponse](docs/TriageFunctionResponse.md)
 - [TriageReportResponse](docs/TriageReportResponse.md)
 - [TriageResult](docs/TriageResult.md)
 - [Trial](docs/Trial.md)
 - [TrialMember](docs/TrialMember.md)
 - [TrialSummary](docs/TrialSummary.md)
 - [TrialWithMembers](docs/TrialWithMembers.md)
 - [TriggerCryptoScanInputBody](docs/TriggerCryptoScanInputBody.md)
 - [TriggerExecutionExplainInputBody](docs/TriggerExecutionExplainInputBody.md)
 - [TriggerExecutionScanInputBody](docs/TriggerExecutionScanInputBody.md)
 - [TriggerFilesystemAnalyseInputBody](docs/TriggerFilesystemAnalyseInputBody.md)
 - [TriggerFilesystemScanInputBody](docs/TriggerFilesystemScanInputBody.md)
 - [TriggerNetworkingExplainInputBody](docs/TriggerNetworkingExplainInputBody.md)
 - [TriggerNetworkingScanInputBody](docs/TriggerNetworkingScanInputBody.md)
 - [TriggerRenameUnnamedFunctionsInputBody](docs/TriggerRenameUnnamedFunctionsInputBody.md)
 - [TriggerSecurityScanInputBody](docs/TriggerSecurityScanInputBody.md)
 - [Ttp](docs/Ttp.md)
 - [TypeSuggestionsData](docs/TypeSuggestionsData.md)
 - [TypedefDataType](docs/TypedefDataType.md)
 - [TypedefDefinition](docs/TypedefDefinition.md)
 - [TypesAppliedEvent](docs/TypesAppliedEvent.md)
 - [TypesSuggestedEvent](docs/TypesSuggestedEvent.md)
 - [UnionDataType](docs/UnionDataType.md)
 - [UnionDefinition](docs/UnionDefinition.md)
 - [UnknownDataType](docs/UnknownDataType.md)
 - [UnsubscribeMessage](docs/UnsubscribeMessage.md)
 - [UnsubscribedMessage](docs/UnsubscribedMessage.md)
 - [UpdateAnalysisDataTypesInputBody](docs/UpdateAnalysisDataTypesInputBody.md)
 - [UpdateAnalysisGlobalInputBody](docs/UpdateAnalysisGlobalInputBody.md)
 - [UpdateAnalysisInputBody](docs/UpdateAnalysisInputBody.md)
 - [UpdateArrayDataType](docs/UpdateArrayDataType.md)
 - [UpdateBaseDataType](docs/UpdateBaseDataType.md)
 - [UpdateBitfieldDataType](docs/UpdateBitfieldDataType.md)
 - [UpdateDataTypeEntry](docs/UpdateDataTypeEntry.md)
 - [UpdateEnumDataType](docs/UpdateEnumDataType.md)
 - [UpdateFunctionDataType](docs/UpdateFunctionDataType.md)
 - [UpdateFunctionSignatureInputBody](docs/UpdateFunctionSignatureInputBody.md)
 - [UpdateIOCInputBody](docs/UpdateIOCInputBody.md)
 - [UpdateIssuerInputBody](docs/UpdateIssuerInputBody.md)
 - [UpdateOrganisationInputBody](docs/UpdateOrganisationInputBody.md)
 - [UpdatePasswordInputBody](docs/UpdatePasswordInputBody.md)
 - [UpdatePointerDataType](docs/UpdatePointerDataType.md)
 - [UpdateProfileInputBody](docs/UpdateProfileInputBody.md)
 - [UpdateSecretStoreInputBody](docs/UpdateSecretStoreInputBody.md)
 - [UpdateStructDataType](docs/UpdateStructDataType.md)
 - [UpdateTagsInputBody](docs/UpdateTagsInputBody.md)
 - [UpdateTeamInputBody](docs/UpdateTeamInputBody.md)
 - [UpdateTypedefDataType](docs/UpdateTypedefDataType.md)
 - [UpdateUnionDataType](docs/UpdateUnionDataType.md)
 - [UpdateUnknownDataType](docs/UpdateUnknownDataType.md)
 - [UpdateUserCreditsInputBody](docs/UpdateUserCreditsInputBody.md)
 - [UpdateUserInputBody](docs/UpdateUserInputBody.md)
 - [UpdateUserPasswordInputBody](docs/UpdateUserPasswordInputBody.md)
 - [UpgradeAnalysisModelOutputBody](docs/UpgradeAnalysisModelOutputBody.md)
 - [UploadFileType](docs/UploadFileType.md)
 - [UploadOutputBody](docs/UploadOutputBody.md)
 - [UploadResponse](docs/UploadResponse.md)
 - [UpsertAiDecomplationRatingRequest](docs/UpsertAiDecomplationRatingRequest.md)
 - [UpsertOverridesData](docs/UpsertOverridesData.md)
 - [UpsertOverridesInputBody](docs/UpsertOverridesInputBody.md)
 - [UpsertRatingInputBody](docs/UpsertRatingInputBody.md)
 - [User](docs/User.md)
 - [UserActivityResponse](docs/UserActivityResponse.md)
 - [UserCredits](docs/UserCredits.md)
 - [UserIdentity](docs/UserIdentity.md)
 - [UserProfile](docs/UserProfile.md)
 - [VaddrRange](docs/VaddrRange.md)
 - [VirusTotalScanMetadata](docs/VirusTotalScanMetadata.md)
 - [VirusTotalScanResult](docs/VirusTotalScanResult.md)
 - [WSClientMessage](docs/WSClientMessage.md)
 - [WSServerMessage](docs/WSServerMessage.md)
 - [WarningEvent](docs/WarningEvent.md)
 - [WorkflowDayBody](docs/WorkflowDayBody.md)
 - [WorkflowProgress](docs/WorkflowProgress.md)
 - [Workspace](docs/Workspace.md)
 - [XrefFromBody](docs/XrefFromBody.md)
 - [XrefFromResponse](docs/XrefFromResponse.md)
 - [XrefIntoBody](docs/XrefIntoBody.md)
 - [XrefResponse](docs/XrefResponse.md)
 - [XrefSegmentBody](docs/XrefSegmentBody.md)
 - [XrefToResponse](docs/XrefToResponse.md)


## Recommendation

It's recommended to create an instance of `ApiClient` per thread in a multithreaded environment to avoid any potential issues.
