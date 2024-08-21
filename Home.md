# What Is Terraform?
>Terraform is an open-source Infrastructure as Code (IaC) tool created by HashiCorp that allows you to define, provision, and manage cloud infrastructure using a declarative configuration language. It helps automate the setup and maintenance of infrastructure across various cloud providers and services, ensuring consistency and enabling version control.

# Installation
### Window
>Download: Go to the Terraform Official Website [Terraform.io](https://www.terraform.io/) and download the .zip file for Windows.<br>
Extract: Unzip the file to a directory (e.g., C:\terraform).<br>
Add to PATH:<br>
Open System Properties (Right-click on This PC > Properties > Advanced system settings).<br>
Click on "Environment Variables".<br>
Edit the "Path" variable in "System variables".<br>
Add the path to the Terraform directory (e.g., C:\terraform).<br>
Verify:<br>
Open Command Prompt.<br>
Run cammand to check if it’s installed correctly.<br>
``` 
terraform --version
 ```
### macOS
>Install with Homebrew

Open Terminal and run
```
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```
Verify Installation:
``` 
terraform --version
 ```
# Basic Concepts
>### Providers
>Definition: Providers are plugins that Terraform uses to interact with various APIs (e.g., AWS, Azure, Google Cloud).
 Usage: Define the provider in your configuration file to interact with the respective service.
```
provider "azurerm" {
  features {}
}
```
>### Resources
>Definition: Resources represent a single piece of infrastructure (e.g., an EC2 instance, a virtual network).
 Configuration: Each resource block in a Terraform configuration describes a single instance of a resource.
```
resource "azurerm_resource_group" "rg" {
  name     = local.resource_group_name
  location = var.location
}
```
>### Modules:
>Modules are containers for multiple resources that are used together. They help organize and reuse code.
 You can use modules to encapsulate and manage complex infrastructure setups.
>### State:
>Terraform maintains a state file that maps your configuration to the real-world infrastructure. This file is crucial for tracking resource changes and 
 ensuring that your infrastructure is up-to-date.
 The state file can be local or stored remotely (e.g., in AWS S3, Azure Blob Storage).
>### Variables:
>Variables allow you to parameterize your Terraform configurations. You can use variables to make your configurations more flexible and reusable.
```
variable "region" {
  description = "The azure region to create resources in"
  default     = "us-west-2"
}
```
>### Output Values:
>Output values are used to extract information from Terraform resources. You can use outputs to pass information between modules or display values to users.
```
output "resource_group_name" {
  value = azurerm_resource_group.rg.name
  description = "The name of the resource group"
}
```
>### Provisioners:
>Provisioners are used to execute scripts or commands on your resources after they have been created. They are typically used for configuration management tasks.
# Simple Example Of Creating Resource Group
```
resource "azurerm_resource_group" "rg" { 
  name     = local.resource_group_name 
  location = var.location 
}
```
# Example Workflow
>Write Configuration: <br>
Create a .tf file with your infrastructure definitions.<br>
>Initialize:<br>
Run terraform init to initialize your working directory and download required providers.<br>
>Plan:<br>
Run terraform plan to create an execution plan and review proposed changes.<br>
>Apply:<br>
Run terraform apply to apply changes and manage your infrastructure.<br>
>Destroy:<br>
Run terraform destroy to remove all resources defined in your configuration.<br>

# Terraform Commands
>To log in to your Azure account using the Azure CLI <br>
```
az login
```
> Initialize Terraform Working Directory:
```
terraform init
```
> Show Planned Changes:
```
terraform plan
```
> Apply Configuration:
```
terraform apply
```
>Destroy Resources:
```
terraform destroy
```
# Resources
>Terraform Official Documentation (https://developer.hashicorp.com/terraform/docs) <br>
 Terraform Git Repository (https://github.com/hashicorp/terraform)








