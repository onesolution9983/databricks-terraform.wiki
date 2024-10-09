### Requirement
As a Cloud engineer at Imaginary Inc, you are tasked with creation of a Terraform project and a Terraform module, which is expected to perform below tasks.
* A terraform project is setup.
* The module should encapsulate the task to create Databricks job.
* When the module is invoked, it is expected that it accepts the inputs as below,
  - The module should accept the name of the job.
  - The module should accept the cluster definition.
  - The module should be able accept single task performed in a job.
  - Any secrets the job requires, should be consumed from the Databricks secrets scope.
  - The module should define required default Spark configurations. It should support any additional Spark configurations which the job requires to be 
    passed from the calling place.
  - The Spark Config and custom config should be concerned with access to two different storage accounts (default storage account and custom storage 
    account passed in), both using azure blob file system(abfss).
  - The cluster driver logs are expected to be streamed to a storage account for long term retention.
  - The job logs are expected to be available in log analytics for period of 100 days.

***
### Expectations
* The terraform module is coded as per the requirements above.
* Need to demonstrate how the module can be used with different contexts (single task) and different Spark configurations.
* The code should produce a meaningful plan as per the given configuration. The Terraform steps can be executed from local machine or using a DevOps pipeline.
* The engineer is expected to follow best practices with TF coding and DevOps practices.

***
### Note
1. We expect a working solution (At least till Terraform PLAN) implemented as code for above problem statement.
2. Any assumptions should be documented and presented.
3. If any Gen AI tools are used to come up with the solution, we expect you to explain where you used the tools and what differs to the solution you came up with yourself.





