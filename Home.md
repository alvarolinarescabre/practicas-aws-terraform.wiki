# Prácticas de Terraform en AWS

Colección de 30 ejercicios prácticos de Terraform sobre AWS, organizados por nivel. Intenta resolver cada ejercicio antes de desplegar la solución.

## Índice

- [[Nivel Básico](https://claude.ai/chat/d38ad988-b437-43ab-9147-bc76afda0d86#nivel-b%C3%A1sico)](#nivel-básico) (1–8)
- [[Nivel Intermedio](https://claude.ai/chat/d38ad988-b437-43ab-9147-bc76afda0d86#nivel-intermedio)](#nivel-intermedio) (9–16)
- [[Nivel Avanzado](https://claude.ai/chat/d38ad988-b437-43ab-9147-bc76afda0d86#nivel-avanzado)](#nivel-avanzado) (17–23)
- [[Nivel Profesional](https://claude.ai/chat/d38ad988-b437-43ab-9147-bc76afda0d86#nivel-profesional)](#nivel-profesional) (24–30)

---

## Nivel Básico

### 1. Crear un Bucket S3

Crea un bucket de S3 con un nombre único y habilitando el versionado.

<details>
<summary>Ver solución</summary>

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "mi_bucket" {
  bucket = "mi-bucket-unico-terraform-12345"
}

resource "aws_s3_bucket_versioning" "versionado" {
  bucket = aws_s3_bucket.mi_bucket.id
  versioning_configuration {
    status = "Enabled"
  }
}
```

</details>

### 2. Desplegar una Instancia EC2

Lanza una instancia EC2 `t2.micro` usando una AMI de Amazon Linux 2.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_instance" "servidor" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "MiServidorBasico"
  }
}
```

</details>

### 3. Crear una VPC Simple

Crea una VPC con el bloque CIDR `10.0.0.0/16`.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_vpc" "mi_vpc" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "MiVPC"
  }
}
```

</details>

### 4. Uso de `count` y `length()`: Múltiples Usuarios IAM

Dada una lista de nombres de usuario, crea un usuario IAM para cada uno utilizando `count`.

<details>
<summary>Ver solución</summary>

```hcl
variable "nombres_usuarios" {
  type    = list(string)
  default = ["ana", "carlos", "beatriz"]
}

resource "aws_iam_user" "usuarios" {
  count = length(var.nombres_usuarios)
  name  = var.nombres_usuarios[count.index]
}
```

</details>

### 5. Configurar un Security Group Básico

Crea un Security Group que permita tráfico SSH (puerto 22) desde cualquier lugar.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_security_group" "permitir_ssh" {
  name        = "permitir_ssh"
  description = "Permitir trafico SSH entrante"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

</details>

### 6. Asignar una Elastic IP

Reserva una Elastic IP y asígnala a una instancia EC2 existente (simulada).

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_eip" "mi_ip" {
  domain = "vpc"
}
```

</details>

### 7. Crear un Topic SNS

Crea un tema (topic) de Simple Notification Service (SNS) para alertas.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_sns_topic" "alertas" {
  name = "tema-alertas-sistema"
}
```

</details>

### 8. Crear una Cola SQS

Crea una cola SQS estándar.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_sqs_queue" "mi_cola" {
  name = "cola-procesamiento"
}
```

</details>

---

## Nivel Intermedio

### 9. VPC con Subredes Pública y Privada

Crea una VPC con una subred pública, una privada y un Internet Gateway.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true
}

resource "aws_subnet" "private" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.2.0/24"
}

resource "aws_internet_gateway" "gw" {
  vpc_id = aws_vpc.main.id
}
```

</details>

### 10. Auto Scaling Group Básico

Crea una plantilla de lanzamiento (Launch Template) y un grupo de Auto Scaling (ASG).

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_launch_template" "app" {
  name          = "app-template"
  image_id      = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}

resource "aws_autoscaling_group" "app_asg" {
  availability_zones = ["us-east-1a"]
  desired_capacity   = 2
  max_size           = 3
  min_size           = 1

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }
}
```

</details>

### 11. Tabla DynamoDB

Crea una tabla en DynamoDB con una clave de partición.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_dynamodb_table" "usuarios" {
  name         = "Usuarios"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "UserId"

  attribute {
    name = "UserId"
    type = "S"
  }
}
```

</details>

### 12. Instancia RDS MySQL

Despliega una base de datos MySQL (capa gratuita).

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_db_instance" "bd_app" {
  allocated_storage   = 20
  engine              = "mysql"
  engine_version      = "8.0"
  instance_class      = "db.t3.micro"
  db_name             = "mi_base_datos"
  username            = "admin"
  password            = "PasswordSeguro123!"
  skip_final_snapshot = true
}
```

</details>

### 13. S3 Bucket como Sitio Web Estático

Configura un bucket S3 para alojar una página web estática.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_s3_bucket" "web" {
  bucket = "mi-web-estatica-12345"
}

resource "aws_s3_bucket_website_configuration" "web_config" {
  bucket = aws_s3_bucket.web.id

  index_document {
    suffix = "index.html"
  }
}
```

</details>

### 14. Rol IAM para EC2

Crea un rol IAM que permita a una instancia EC2 leer de S3.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_iam_role" "ec2_s3_role" {
  name = "ec2_s3_role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "s3_read" {
  role       = aws_iam_role.ec2_s3_role.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"
}
```

</details>

### 15. Función Lambda

Despliega una función Lambda desde un archivo `.zip`.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_iam_role" "lambda_exec" {
  name = "lambda_exec_role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

resource "aws_lambda_function" "mi_funcion" {
  filename      = "lambda.zip"
  function_name = "ProcesadorDatos"
  role          = aws_iam_role.lambda_exec.arn
  handler       = "index.handler"
  runtime       = "nodejs18.x"
}
```

</details>

### 16. Uso de `for_each`: Múltiples Subredes

Crea múltiples subredes iterando sobre un mapa (`map`) de nombres y bloques CIDR usando `for_each`.

<details>
<summary>Ver solución</summary>

```hcl
variable "subredes" {
  type = map(string)
  default = {
    "web"  = "10.0.1.0/24"
    "app"  = "10.0.2.0/24"
    "data" = "10.0.3.0/24"
  }
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "multi_subredes" {
  for_each   = var.subredes
  vpc_id     = aws_vpc.main.id
  cidr_block = each.value

  tags = {
    Name = "Subred-${each.key}"
  }
}
```

</details>

---

## Nivel Avanzado

### 17. Remote State con S3 y DynamoDB

Configura el backend de Terraform para usar S3 para el estado y DynamoDB para el bloqueo.

<details>
<summary>Ver solución</summary>

```hcl
terraform {
  backend "s3" {
    bucket         = "mi-bucket-estado-terraform"
    key            = "global/s3/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

</details>

### 18. Módulos de Terraform

Crea y consume un módulo local para instanciar servidores EC2.

<details>
<summary>Ver solución</summary>

Estructura del módulo — `./modules/ec2/main.tf`:

```hcl
variable "name" {}

resource "aws_instance" "server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  tags          = { Name = var.name }
}
```

En la raíz — `main.tf`:

```hcl
module "servidor_web" {
  source = "./modules/ec2"
  name   = "Web-Server-01"
}
```

</details>

### 19. Funciones: `merge()`, `lookup()` y `try()`

Combina etiquetas obligatorias con opcionales (`merge`), busca un tipo de instancia según el entorno (`lookup`) y asigna un valor seguro si una variable falla (`try`).

<details>
<summary>Ver solución</summary>

```hcl
variable "entorno" { default = "dev" }
variable "tags_extra" { type = map(string) }

locals {
  tags_base = { Proyecto = "Terraform-Training", Entorno = var.entorno }

  # map de instancias
  tipos = {
    dev  = "t2.micro"
    prod = "t3.large"
  }
}

resource "aws_instance" "ejemplo" {
  ami = "ami-0c55b159cbfafe1f0"

  # lookup: busca el entorno, si no existe usa t2.nano
  instance_type = lookup(local.tipos, var.entorno, "t2.nano")

  # merge: junta el mapa base y las tags extra (si existen)
  tags = merge(
    local.tags_base,
    try(var.tags_extra, {})
  )
}
```

</details>

### 20. Application Load Balancer (ALB)

Crea un ALB frente a un grupo de recursos.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_lb" "mi_alb" {
  name               = "mi-alb"
  internal           = false
  load_balancer_type = "application"
  subnets            = [aws_subnet.public_1.id, aws_subnet.public_2.id]
}

resource "aws_lb_target_group" "mi_tg" {
  name     = "mi-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id
}
```

</details>

### 21. Bloques `dynamic`: Security Group con múltiples puertos

Usa un bloque dinámico para crear múltiples reglas de `ingress` iterando sobre una lista de puertos.

<details>
<summary>Ver solución</summary>

```hcl
variable "puertos_abiertos" {
  type    = list(number)
  default = [22, 80, 443, 8080]
}

resource "aws_security_group" "sg_dinamico" {
  name        = "sg_dinamico"
  description = "Security Group creado con dynamic blocks"

  dynamic "ingress" {
    for_each = var.puertos_abiertos
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

</details>

### 22. ECS Fargate Cluster

Crea un clúster de ECS serverless usando Fargate.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_ecs_cluster" "cluster" {
  name = "fargate-cluster"
}

resource "aws_ecs_cluster_capacity_providers" "providers" {
  cluster_name       = aws_ecs_cluster.cluster.name
  capacity_providers = ["FARGATE"]
}
```

</details>

### 23. Route 53: Zona y Registro

Crea una zona hospedada pública y un registro tipo A.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_route53_zone" "principal" {
  name = "midominio.com"
}

resource "aws_route53_record" "www" {
  zone_id = aws_route53_zone.principal.zone_id
  name    = "www.midominio.com"
  type    = "A"
  ttl     = "300"
  records = ["192.168.1.1"]
}
```

</details>

---

## Nivel Profesional

### 24. Clúster EKS Completo

Despliega un clúster de Kubernetes en AWS (EKS) usando el módulo oficial.

<details>
<summary>Ver solución</summary>

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 19.0"

  cluster_name    = "mi-cluster-eks"
  cluster_version = "1.27"

  vpc_id                   = module.vpc.vpc_id
  subnet_ids               = module.vpc.private_subnets
  control_plane_subnet_ids = module.vpc.intra_subnets

  eks_managed_node_groups = {
    default = {
      min_size       = 1
      max_size       = 3
      desired_size   = 2
      instance_types = ["t3.medium"]
    }
  }
}
```

</details>

### 25. Terraform Workspaces

Estructura el código para usar Workspaces (p. ej. `dev` y `prod`) para separar entornos.

<details>
<summary>Ver solución</summary>

Crea los workspaces desde la consola:

```bash
terraform workspace new dev
terraform workspace new prod
```

```hcl
variable "instance_type" {
  type = map(string)
  default = {
    "dev"  = "t2.micro"
    "prod" = "t3.large"
  }
}

resource "aws_instance" "app" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = lookup(var.instance_type, terraform.workspace, "t2.micro")

  tags = {
    Name = "Server-${terraform.workspace}"
  }
}
```

</details>

### 26. Despliegue Multi-Región

Usa múltiples providers para desplegar recursos en dos regiones simultáneamente.

<details>
<summary>Ver solución</summary>

```hcl
provider "aws" {
  alias  = "us_east"
  region = "us-east-1"
}

provider "aws" {
  alias  = "eu_west"
  region = "eu-west-1"
}

resource "aws_vpc" "vpc_us" {
  provider   = aws.us_east
  cidr_block = "10.0.0.0/16"
}

resource "aws_vpc" "vpc_eu" {
  provider   = aws.eu_west
  cidr_block = "10.1.0.0/16"
}
```

</details>

### 27. Integración con Secrets Manager

Crea un secreto y úsalo de forma segura en tus recursos sin exponerlo en texto plano.

<details>
<summary>Ver solución</summary>

```hcl
resource "random_password" "db_password" {
  length  = 16
  special = true
}

resource "aws_secretsmanager_secret" "db_secret" {
  name = "produccion/db-password"
}

resource "aws_secretsmanager_secret_version" "db_secret_val" {
  secret_id     = aws_secretsmanager_secret.db_secret.id
  secret_string = random_password.db_password.result
}

# Uso en RDS
resource "aws_db_instance" "db" {
  # ... config ...
  password = aws_secretsmanager_secret_version.db_secret_val.secret_string
}
```

</details>

### 28. API Gateway Integrado con Lambda

Expón una función Lambda a través de API Gateway.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_api_gateway_rest_api" "api" {
  name = "MiAPI"
}

resource "aws_api_gateway_resource" "recurso" {
  rest_api_id = aws_api_gateway_rest_api.api.id
  parent_id   = aws_api_gateway_rest_api.api.root_resource_id
  path_part   = "datos"
}

resource "aws_api_gateway_method" "metodo" {
  rest_api_id   = aws_api_gateway_rest_api.api.id
  resource_id   = aws_api_gateway_resource.recurso.id
  http_method   = "GET"
  authorization = "NONE"
}

resource "aws_api_gateway_integration" "integracion" {
  rest_api_id             = aws_api_gateway_rest_api.api.id
  resource_id             = aws_api_gateway_resource.recurso.id
  http_method             = aws_api_gateway_method.metodo.http_method
  integration_http_method = "POST"
  type                    = "AWS_PROXY"
  uri                     = aws_lambda_function.mi_funcion.invoke_arn
}
```

</details>

### 29. Transit Gateway

Conecta dos VPCs usando un Transit Gateway.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_ec2_transit_gateway" "tgw" {
  description = "Hub TGW"
}

resource "aws_ec2_transit_gateway_vpc_attachment" "vpc1" {
  subnet_ids         = [aws_subnet.vpc1_sub.id]
  transit_gateway_id = aws_ec2_transit_gateway.tgw.id
  vpc_id             = aws_vpc.vpc1.id
}

resource "aws_ec2_transit_gateway_vpc_attachment" "vpc2" {
  subnet_ids         = [aws_subnet.vpc2_sub.id]
  transit_gateway_id = aws_ec2_transit_gateway.tgw.id
  vpc_id             = aws_vpc.vpc2.id
}
```

</details>

### 30. Gestión Avanzada de IAM con OIDC para GitHub Actions

Permite que GitHub Actions asuma un rol en AWS sin usar Access Keys de larga duración.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}

resource "aws_iam_role" "github_actions" {
  name = "github-actions-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRoleWithWebIdentity"
      Effect = "Allow"
      Principal = {
        Federated = aws_iam_openid_connect_provider.github.arn
      }
      Condition = {
        StringLike = {
          "token.actions.githubusercontent.com:sub" = "repo:mi-usuario/mi-repo:*"
        }
      }
    }]
  })
}
```

</details>