#  TASK-03: Provision Local Docker Container using Terraform

This project demonstrates how to:
- Install Terraform on Windows
- Create a custom Docker image with NGINX
- Use Terraform to provision a Docker container
- Serve a static website using `nginx:alpine`

---
## Tool Used:
- Windows
- VS Code
- cmd
- Docker
- Terraform
- nginx
- Git
- Github

<a href="https://www.microsoft.com/en-in/" target="_blank" rel="noreferrer"> 
    <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/87/Windows_logo_-_2021.svg/1024px-Windows_logo_-_2021.svg.png" alt="windows" width="60" height="60"/> 
</a>
<a href="https://code.visualstudio.com/Docs" target="_blank" rel="noreferrer"> 
    <img src="https://www.svgrepo.com/show/354522/visual-studio-code.svg" alt="vsCode" width="60" height="60"/> 
</a>
<a href="https://learn.microsoft.com/en-us/windows/terminal/install" target="_blank" rel="noreferrer"> 
    <img src="https://www.svgrepo.com/show/432602/terminal-alt.svg" alt="terminal" width="60" height="60"/> 
</a>
<a href="https://www.docker.com/" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="docker" width="60" height="60"/> 
</a>
<a href="https://www.terraform.io">
  <img src="https://www.svgrepo.com/show/448253/terraform.svg" alt="Terraform" width="60" height="60">
</a>
<a href="https://www.nginx.com" target="_blank" rel="noreferrer">
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nginx/nginx-original.svg" alt="nginx" width="60" height="60"/> 
</a>
<a href="https://git-scm.com">
  <img src="https://www.svgrepo.com/show/452210/git.svg" alt="Git" width="60" height="60">
</a>
<a href="https://github.com">
  <img src="https://www.svgrepo.com/show/475654/github-color.svg" alt="GitHub" width="60" height="60">
</a>

---

##  Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install)
- Docker Desktop installed and running

---

##  1. Install Terraform on Windows

###  Download

- Version: **1.12.1**
- Architecture: **AMD64**
- Download from: [Terraform Windows Installer](https://developer.hashicorp.com/terraform/install)

###  Extract & Set Up

1. Extract ZIP using 7zip, WinRAR, etc.
2. Create a folder:  
   `C:\Program Files\Terraform`
3. Move the Terraform binary (`terraform.exe`) to this folder.

###  Add to Environment Variables

1. Press `Windows + S` and search for **Environment Variables**
2. Click **Edit the system environment variables**
3. Click **Environment Variables**
4. Under **System Variables**, find `Path` → Edit → New
5. Add:  
   `C:\Program Files\Terraform`
6. Click **OK** in all windows

###  Verify

Open a new **Command Prompt** and run:

```bash
terraform --version
````

---

##  2. Create a Static Website

Create an `index.html` file:

```html
<h1>Hello from Terraform Docker NGINX!</h1>
```

---

##  3. Dockerfile

Create a `Dockerfile`:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

###  Build Docker Image

```bash
docker build -t task-3-image .
```

###  Verify Image

```bash
docker images | findstr "task-3-image"
```

Expected output:

```
task-3-image    latest   61473534f053   48.2MB
```
![build-image](/snap/build-image.png)
---

##  4. Terraform Configuration

###  provider.tf

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0.1"
    }
  }
}

provider "docker" {
  host = "npipe:////.//pipe//docker_engine"
}
```

###  main.tf

```hcl
resource "docker_container" "my_container" {
  image = var.image_name
  name  = var.container_name

  ports {
    internal = var.internal_port
    external = var.external_port
  }
}
```

###  var.tf

```hcl
variable "image_name" {
  description = "Name of the local Docker image"
  type        = string
  default     = "task-3-image"
}

variable "container_name" {
  description = "Name of Docker container"
  type        = string
  default     = "custom-nginx-container"
}

variable "internal_port" {
  description = "Port inside the container"
  type        = number
  default     = 80
}

variable "external_port" {
  description = "Port on host machine"
  type        = number
  default     = 8080
}
```

###  terraform.tfvars

```hcl
image_name     = "task-3-image"
container_name = "task-3-container"
internal_port  = 80
external_port  = 8080
```

---


## 5.  Instead of terraform command, I will use this commands to store executing logs . 

Save Terraform Command Logs in `execution-logs/` Directory (Windows CMD)

###  1. Create the Logs Directory (if it doesn’t exist)

```cmd
mkdir execution-logs
```

---

###  2. Run Terraform Commands and Save Logs

You can use the `>` operator in CMD to redirect output to a file.

#### `terraform init`

```cmd
terraform init > execution-logs\init.log 2>&1
```

#### `terraform fmt`

```cmd
terraform fmt > execution-logs\fmt.log 2>&1
```

#### `terraform validate`

```cmd
terraform validate > execution-logs\validate.log 2>&1
```

#### `terraform plan`

```cmd
terraform plan > execution-logs\plan.log 2>&1
```

#### `terraform apply`

```cmd
terraform apply -auto-approve > execution-logs\apply.log 2>&1
```

#### `terraform state list`

```cmd
terraform state list > execution-logs\state.log 2>&1
```

#### `terraform destroy`

```cmd
terraform destroy -auto-approve > execution-logs\destroy.log 2>&1
```
Outputs:
- `execution-logs`: The directory where logs will be saved.

![tf-cmd](/snap/tf-cmd.png)
---



##  6. Verify & Browse

Check running containers:

```bash
docker ps
```
To check the logs of container

```bash
docker logs <container-name>
```

Open your browser:

```
http://localhost:8080 

```
![app-snap](/snap/app-snap.png)


Happy Automating! 

