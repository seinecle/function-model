# Shared function model

`Globals` and the `Workflow*Props` classes define the endpoint names, parameter names and job-relative filenames shared by the application and its analysis services. For example, `new WorkflowCowoProps(tempRoot).getGexfFilePath(jobId)` resolves the Cowo graph for that job. `KeyNodesInfo` and `Occurrence` are result types used by graph analysis and PDF processing.

Changes to a parameter or filename affect both the producer and the reader. The [model sources](src/main/java/net/clementlevallois/functions/model/) show which class owns each convention. The Maven artifact is `functions-model`. See the [POM](pom.xml) and [license notice](LICENCE.md).
