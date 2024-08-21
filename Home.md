# What Is Terraform?
>Terraform is an open-source Infrastructure as Code (IaC) tool created by HashiCorp that allows you to define, provision, and manage cloud infrastructure using a declarative configuration language. It helps automate the setup and maintenance of infrastructure across various cloud providers and services, ensuring consistency and enabling version control.

# Installation
### Window
>Download: Go to the Terraform Official Website [Terraform.io](https://www.terraform.io/) and download the .zip file for Windows.

>Extract: Unzip the file to a directory (e.g., C:\terraform).

>Add to PATH:

>Open System Properties (Right-click on This PC > Properties > Advanced system settings).

>Click on "Environment Variables".

>Edit the "Path" variable in "System variables".

>Add the path to the Terraform directory (e.g., C:\terraform).

>Verify:

>Open Command Prompt.

>Run terraform --version to check if it’s installed correctly.

### macOS
>Install with Homebrew
>Open Terminal and run
>brew tap hashicorp/tap
>brew install hashicorp/tap/terraform
>Verify Installation:

>Run the command:
terraform --version

# Basic Concepts
### Providers

>Definition: Providers are plugins that Terraform uses to interact with various APIs (e.g., AWS, Azure, Google Cloud).

>Usage: Define the provider in your configuration file to interact with the respective service.

### Resources
>Definition: Resources represent a single piece of infrastructure (e.g., an EC2 instance, a virtual network).

>Configuration: Each resource block in a Terraform configuration describes a single instance of a resource.

### Modules:
>Modules are containers for multiple resources that are used together. They help organize and reuse code.

>You can use modules to encapsulate and manage complex infrastructure setups.

###State:
>Terraform maintains a state file that maps your configuration to the real-world infrastructure. This file is crucial for tracking resource changes and >ensuring that your infrastructure is up-to-date.
>The state file can be local or stored remotely (e.g., in AWS S3, Azure Blob Storage).

###Variables:
>Variables allow you to parameterize your Terraform configurations. You can use variables to make your configurations more flexible and reusable.
###Output Values:
>Output values are used to extract information from Terraform resources. You can use outputs to pass information between modules or display values to >users.

###Provisioners:
>Provisioners are used to execute scripts or commands on your resources after they have been created. They are typically used for configuration >management tasks.







