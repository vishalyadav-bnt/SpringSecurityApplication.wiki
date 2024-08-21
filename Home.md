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

>Configuration: Each resource block in a Terraform configuration describes a single instance of a resource.`resource "aws_instance" "example" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  
  tags = {
    Name = "example-instance"
  }
}
`







