# Terraform Docker Tutorial

This project uses Terraform to deploy an Nginx web server in a Docker container. It showcases fundamental Terraform concepts including providers, resources, variables, and outputs.

## What This Project Does

- Pulls the latest Nginx Docker image
- Creates a Docker container named based on the `container_name` variable
- Maps port 8001 on the host to port 80 in the container
- Outputs the container and image IDs for reference

## Prerequisites

Before using this project, ensure you have:

1. [Docker](https://docs.docker.com/engine/install/) installed and running on your system
2. [Terraform](Terraform) installed (version 0.12 or later)
3. Appropriate permissions to run Docker commands

## Key Terraform Concepts

1. **Providers** - Providers are plugins that Terraform uses to manage resources for a specific service. This project uses the Docker provider to interact with Docker.

1. **Resources** - Resources are the infrastructure components you want to create (e.g., Docker containers, virtual machines, networks). Each resource has a type and name.

1. **Variables** - Variables allow you to parameterize your configurations, making them reusable and dynamic.

1. **Outputs** - Outputs return values from your configuration, useful for accessing information like IP addresses, container IDs, etc.

1. **State** - Terraform maintains a state file that maps your configuration to real-world resources, enabling it to track changes.

### Customization

You can customize the container name by creating a `terraform.tfvars` file:

```hcl
container_name = "my-nginx-server"
```

Or by using the `-var` flag:

```bash
terraform apply -var="container_name=custom-nginx"
```

## Common Terraform Commands

| Command | Description |
|---------|-------------|
| `terraform init` | Initialize a Terraform working directory |
| `terraform plan` | Show changes to be applied |
| `terraform apply` | Apply the configuration changes |
| `terraform destroy` | Destroy all managed resources |
| `terraform output` | Show output values |
| `terraform validate` | Validate configuration files |
| `terraform fmt` | Format configuration files |

## Best Practices

1. **Version Control**: Use `.gitignore` to exclude `.terraform/` and `.tfstate*` files
1. **Remote State**: For team projects, use remote state storage (S3, Terraform Cloud, etc.)
1. **Modules**: Organize reusable code into modules for larger projects
1. **Variables**: Use variables to make configurations flexible and environment-specific
1. **State Management**: Never manually edit the `.tfstate` file

## Reference

* [Terraform Tutorial - Get Started with Docker](https://developer.hashicorp.com/terraform/tutorials/docker-get-started)