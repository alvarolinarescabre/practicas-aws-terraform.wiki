# Prácticas de Terraform en AWS

Colección de 30 ejercicios prácticos de Terraform sobre AWS, organizados por nivel. Intenta resolver cada ejercicio antes de desplegar la solución.

> **Requisitos:** Terraform 1.11 o superior y AWS provider 6.x. Todas las soluciones asumen la región `us-east-1` y el bloque `terraform`/`provider` del ejercicio 1.

## Índice

- [[Nivel Básico](https://claude.ai/chat/d38ad988-b437-43ab-9147-bc76afda0d86?artifact=60f90de8-d463-4a05-ae4e-72050a2fc516#nivel-b%C3%A1sico)](#nivel-básico) (1–8)
- [[Nivel Intermedio](https://claude.ai/chat/d38ad988-b437-43ab-9147-bc76afda0d86?artifact=60f90de8-d463-4a05-ae4e-72050a2fc516#nivel-intermedio)](#nivel-intermedio) (9–16)
- [[Nivel Avanzado](https://claude.ai/chat/d38ad988-b437-43ab-9147-bc76afda0d86?artifact=60f90de8-d463-4a05-ae4e-72050a2fc516#nivel-avanzado)](#nivel-avanzado) (17–23)
- [[Nivel Profesional](https://claude.ai/chat/d38ad988-b437-43ab-9147-bc76afda0d86?artifact=60f90de8-d463-4a05-ae4e-72050a2fc516#nivel-profesional)](#nivel-profesional) (24–30)

---

## Nivel Básico

### 1. Crear un Bucket S3

Crea un bucket de S3 con un nombre único y habilitando el versionado. Declara también las versiones de Terraform y de los providers.

<details>
<summary>Ver solución</summary>

```hcl
terraform {
  required_version = ">= 1.11"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.7"
    }
    archive = {
      source  = "hashicorp/archive"
      version = "~> 2.7"
    }
  }
}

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

> Los providers `random` y `archive` se usan en los ejercicios 15 y 27.

</details>

### 2. Desplegar una Instancia EC2

Lanza una instancia EC2 `t3.micro` usando la AMI más reciente de Amazon Linux 2023, obtenida con un data source.

<details>
<summary>Ver solución</summary>

```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_instance" "servidor" {
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.micro"

  tags = {
    Name = "MiServidorBasico"
  }
}
```

> No escribas IDs de AMI a mano: cambian por región y con cada actualización.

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

> Si eliminas un nombre del medio de la lista, Terraform recrea los usuarios posteriores porque cambian sus índices. Con `for_each = toset(var.nombres_usuarios)` no ocurre.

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

> Abrir SSH a `0.0.0.0/0` es solo para laboratorio. En un entorno real, restringe el CIDR a tu IP o usa SSM Session Manager.

</details>

### 6. Asignar una Elastic IP

Reserva una Elastic IP y asígnala a una instancia EC2.

<details>
<summary>Ver solución</summary>

```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_instance" "servidor" {
  ami           = data.aws_ami.al2023.id
  instance_type = "t3.micro"
}

resource "aws_eip" "mi_ip" {
  domain   = "vpc"
  instance = aws_instance.servidor.id
}

output "ip_publica" {
  value = aws_eip.mi_ip.public_ip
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

Crea una VPC con una subred pública con salida a Internet, una subred privada y un Internet Gateway.

<details>
<summary>Ver solución</summary>

```hcl
data "aws_availability_zones" "disponibles" {
  state = "available"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = data.aws_availability_zones.disponibles.names[0]
  map_public_ip_on_launch = true
}

resource "aws_subnet" "private" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = data.aws_availability_zones.disponibles.names[0]
}

resource "aws_internet_gateway" "gw" {
  vpc_id = aws_vpc.main.id
}

# Lo que convierte la subred en pública: una ruta por defecto hacia el IGW
resource "aws_route_table" "publica" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.gw.id
  }
}

resource "aws_route_table_association" "publica" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.publica.id
}
```

> La subred privada usa la route table principal de la VPC, que solo tiene la ruta local. Para darle salida a Internet haría falta un NAT Gateway.

</details>

### 10. Auto Scaling Group Básico

Crea una plantilla de lanzamiento (Launch Template) y un grupo de Auto Scaling (ASG).

<details>
<summary>Ver solución</summary>

```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_launch_template" "app" {
  name          = "app-template"
  image_id      = data.aws_ami.al2023.id
  instance_type = "t3.micro"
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

> Con `availability_zones` el ASG usa la VPC por defecto. En una VPC propia se usa `vpc_zone_identifier` con los IDs de las subredes.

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

Despliega una base de datos MySQL de capa gratuita sin escribir la contraseña en el código.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_db_instance" "bd_app" {
  allocated_storage   = 20
  engine              = "mysql"
  engine_version      = "8.4"
  instance_class      = "db.t3.micro"
  db_name             = "mi_base_datos"
  username            = "admin"
  skip_final_snapshot = true

  # RDS genera la contraseña y la guarda en Secrets Manager.
  # No aparece ni en el código ni en el state.
  manage_master_user_password = true
}

output "secreto_contrasena" {
  value = aws_db_instance.bd_app.master_user_secret[0].secret_arn
}
```

> MySQL 8.0 ya está en soporte extendido de pago. Usa 8.4.

</details>

### 13. S3 Bucket como Sitio Web Estático

Configura un bucket S3 para alojar una página web estática accesible públicamente.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_s3_bucket" "web" {
  bucket = "mi-web-estatica-12345"
}

# Block Public Access viene activado por defecto: hay que desactivarlo
resource "aws_s3_bucket_public_access_block" "web" {
  bucket                  = aws_s3_bucket.web.id
  block_public_acls       = false
  block_public_policy     = false
  ignore_public_acls      = false
  restrict_public_buckets = false
}

resource "aws_s3_bucket_policy" "lectura_publica" {
  bucket = aws_s3_bucket.web.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid       = "LecturaPublica"
      Effect    = "Allow"
      Principal = "*"
      Action    = "s3:GetObject"
      Resource  = "${aws_s3_bucket.web.arn}/*"
    }]
  })

  depends_on = [aws_s3_bucket_public_access_block.web]
}

resource "aws_s3_bucket_website_configuration" "web_config" {
  bucket = aws_s3_bucket.web.id

  index_document {
    suffix = "index.html"
  }
}

resource "aws_s3_object" "index" {
  bucket       = aws_s3_bucket.web.id
  key          = "index.html"
  content      = "<h1>Hola desde Terraform</h1>"
  content_type = "text/html"
}

output "url_web" {
  value = "http://${aws_s3_bucket_website_configuration.web_config.website_endpoint}"
}
```

> Si la cuenta tiene Block Public Access activado a nivel de cuenta, la política se rechazará igualmente. En producción se usa CloudFront con OAC en lugar de un bucket público.

</details>

### 14. Rol IAM para EC2

Crea un rol IAM que permita a una instancia EC2 leer de S3 y asígnalo a una instancia.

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

# Una EC2 no usa el rol directamente, sino a través de un instance profile
resource "aws_iam_instance_profile" "ec2_s3_profile" {
  name = "ec2_s3_profile"
  role = aws_iam_role.ec2_s3_role.name
}

data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_instance" "lector_s3" {
  ami                  = data.aws_ami.al2023.id
  instance_type        = "t3.micro"
  iam_instance_profile = aws_iam_instance_profile.ec2_s3_profile.name
}
```

</details>

### 15. Función Lambda

Despliega una función Lambda empaquetando el código con Terraform.

<details>
<summary>Ver solución</summary>

Archivo `index.js`:

```javascript
exports.handler = async (event) => {
  return {
    statusCode: 200,
    body: JSON.stringify({ mensaje: "Hola desde Lambda" }),
  };
};
```

`main.tf`:

```hcl
data "archive_file" "lambda" {
  type        = "zip"
  source_file = "${path.module}/index.js"
  output_path = "${path.module}/lambda.zip"
}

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

# Permite a la función escribir logs en CloudWatch
resource "aws_iam_role_policy_attachment" "lambda_logs" {
  role       = aws_iam_role.lambda_exec.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}

resource "aws_lambda_function" "mi_funcion" {
  filename         = data.archive_file.lambda.output_path
  source_code_hash = data.archive_file.lambda.output_base64sha256
  function_name    = "ProcesadorDatos"
  role             = aws_iam_role.lambda_exec.arn
  handler          = "index.handler"
  runtime          = "nodejs22.x"
}
```

> Sin `source_code_hash`, Terraform no detecta los cambios en el código y no actualiza la función.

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

### 17. Remote State en S3 con bloqueo nativo

Configura el backend de Terraform para guardar el estado en S3 con bloqueo.

<details>
<summary>Ver solución</summary>

```hcl
terraform {
  backend "s3" {
    bucket       = "mi-bucket-estado-terraform"
    key          = "global/s3/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

> Desde Terraform 1.10, S3 bloquea el estado de forma nativa con `use_lockfile` y ya no hace falta DynamoDB (`dynamodb_table` está deprecado). El bucket debe existir antes de `terraform init`, preferiblemente con versionado activado.

</details>

### 18. Módulos de Terraform

Crea y consume un módulo local para instanciar servidores EC2.

<details>
<summary>Ver solución</summary>

Módulo — `./modules/ec2/main.tf`:

```hcl
variable "name" {
  type        = string
  description = "Nombre de la instancia"
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_instance" "server" {
  ami           = data.aws_ami.al2023.id
  instance_type = var.instance_type
  tags          = { Name = var.name }
}

output "instance_id" {
  value = aws_instance.server.id
}
```

Raíz — `main.tf`:

```hcl
module "servidor_web" {
  source = "./modules/ec2"
  name   = "Web-Server-01"
}

output "id_servidor_web" {
  value = module.servidor_web.instance_id
}
```

</details>

### 19. Funciones: `merge()`, `lookup()` y `try()`

Combina etiquetas obligatorias con opcionales (`merge`), busca un tipo de instancia según el entorno (`lookup`) y asigna un valor seguro cuando una expresión falla (`try`).

<details>
<summary>Ver solución</summary>

```hcl
variable "entorno" {
  type    = string
  default = "dev"
}

variable "tags_extra" {
  type    = map(string)
  default = {}
}

variable "subnet_ids" {
  type    = list(string)
  default = []
}

locals {
  tags_base = { Proyecto = "Terraform-Training", Entorno = var.entorno }

  # map de instancias
  tipos = {
    dev  = "t3.micro"
    prod = "t3.large"
  }
}

data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_instance" "ejemplo" {
  ami = data.aws_ami.al2023.id

  # lookup: busca el entorno; si no existe, usa t3.nano
  instance_type = lookup(local.tipos, var.entorno, "t3.nano")

  # try: si la lista está vacía, var.subnet_ids[0] falla y se usa null
  # (la instancia va a la VPC por defecto)
  subnet_id = try(var.subnet_ids[0], null)

  # merge: junta el mapa base con las tags extra
  tags = merge(local.tags_base, var.tags_extra)
}
```

> `try()` captura errores al evaluar una expresión (un índice fuera de rango, un atributo inexistente), pero no puede rellenar una variable obligatoria. Por eso `tags_extra` lleva `default = {}`.

</details>

### 20. Application Load Balancer (ALB)

Crea un ALB público con un listener HTTP que reenvíe el tráfico a un target group.

<details>
<summary>Ver solución</summary>

```hcl
data "aws_availability_zones" "disponibles" {
  state = "available"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_internet_gateway" "gw" {
  vpc_id = aws_vpc.main.id
}

# Un ALB necesita al menos dos subredes en zonas distintas
resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(aws_vpc.main.cidr_block, 8, count.index + 1)
  availability_zone       = data.aws_availability_zones.disponibles.names[count.index]
  map_public_ip_on_launch = true
}

resource "aws_route_table" "publica" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.gw.id
  }
}

resource "aws_route_table_association" "publica" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.publica.id
}

resource "aws_security_group" "alb" {
  name   = "alb-sg"
  vpc_id = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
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

resource "aws_lb" "mi_alb" {
  name               = "mi-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id
}

resource "aws_lb_target_group" "mi_tg" {
  name     = "mi-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    path    = "/"
    matcher = "200"
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.mi_alb.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.mi_tg.arn
  }
}

output "dns_alb" {
  value = aws_lb.mi_alb.dns_name
}
```

> Para registrar instancias en el target group, usa `aws_lb_target_group_attachment` o añade `target_group_arns = [aws_lb_target_group.mi_tg.arn]` a un Auto Scaling Group (ejercicio 10).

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
  capacity_providers = ["FARGATE", "FARGATE_SPOT"]

  default_capacity_provider_strategy {
    capacity_provider = "FARGATE"
    weight            = 1
  }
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
  name    = "www"
  type    = "A"
  ttl     = 300
  records = ["203.0.113.10"]
}

output "servidores_dns" {
  value = aws_route53_zone.principal.name_servers
}
```

> `203.0.113.10` pertenece a un rango reservado para documentación. Para que el dominio resuelva, hay que configurar en el registrador los servidores NS que devuelve el output.

</details>

---

## Nivel Profesional

### 24. Clúster EKS Completo

Despliega un clúster de Kubernetes en AWS (EKS) con su VPC, usando los módulos oficiales.

<details>
<summary>Ver solución</summary>

```hcl
data "aws_availability_zones" "disponibles" {
  state = "available"
}

locals {
  azs = slice(data.aws_availability_zones.disponibles.names, 0, 3)
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name = "vpc-eks"
  cidr = "10.0.0.0/16"
  azs  = local.azs

  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
  intra_subnets   = ["10.0.51.0/24", "10.0.52.0/24", "10.0.53.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true

  public_subnet_tags  = { "kubernetes.io/role/elb" = 1 }
  private_subnet_tags = { "kubernetes.io/role/internal-elb" = 1 }
}

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 21.0"

  name               = "mi-cluster-eks"
  kubernetes_version = "1.34"

  endpoint_public_access = true

  # Da acceso de administrador a la identidad que ejecuta Terraform
  enable_cluster_creator_admin_permissions = true

  addons = {
    coredns                = {}
    eks-pod-identity-agent = { before_compute = true }
    kube-proxy             = {}
    vpc-cni                = { before_compute = true }
  }

  vpc_id                   = module.vpc.vpc_id
  subnet_ids               = module.vpc.private_subnets
  control_plane_subnet_ids = module.vpc.intra_subnets

  eks_managed_node_groups = {
    default = {
      ami_type       = "AL2023_x86_64_STANDARD"
      instance_types = ["t3.medium"]
      min_size       = 1
      max_size       = 3
      desired_size   = 2
    }
  }
}
```

Para conectarte al clúster:

```bash
aws eks update-kubeconfig --region us-east-1 --name mi-cluster-eks
kubectl get nodes
```

> En la v21 del módulo, `cluster_name` pasa a ser `name` y `cluster_version` pasa a ser `kubernetes_version`. Comprueba qué versiones de Kubernetes están en soporte estándar con `aws eks describe-cluster-versions`. EKS y el NAT Gateway tienen coste por hora: destruye el clúster al terminar.

</details>

### 25. Terraform Workspaces

Estructura el código para usar Workspaces (p. ej. `dev` y `prod`) para separar entornos.

<details>
<summary>Ver solución</summary>

Crea los workspaces desde la consola:

```bash
terraform workspace new dev
terraform workspace new prod
terraform workspace select dev
```

```hcl
variable "instance_type" {
  type = map(string)
  default = {
    "dev"  = "t3.micro"
    "prod" = "t3.large"
  }
}

data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

resource "aws_instance" "app" {
  ami           = data.aws_ami.al2023.id
  instance_type = lookup(var.instance_type, terraform.workspace, "t3.micro")

  tags = {
    Name = "Server-${terraform.workspace}"
  }
}
```

> Los workspaces comparten backend y credenciales. Para entornos que deben estar realmente aislados (cuentas distintas), es más habitual usar directorios separados por entorno.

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

> Con AWS provider 6.x también puedes usar un único provider y el argumento `region` en cada recurso: `region = "eu-west-1"`.

</details>

### 27. Integración con Secrets Manager

Genera una contraseña, guárdala en Secrets Manager y úsala en una base de datos RDS sin que quede en el state.

<details>
<summary>Ver solución</summary>

```hcl
# Recurso efímero: su valor nunca se guarda en el state
ephemeral "random_password" "db_password" {
  length           = 16
  special          = true
  override_special = "!#$%&*()-_=+[]{}<>:?" # RDS no admite / @ " ni espacios
}

resource "aws_secretsmanager_secret" "db_secret" {
  name = "produccion/db-password"
}

# Argumento write-only: se envía a AWS pero no se guarda en el state
resource "aws_secretsmanager_secret_version" "db_secret_val" {
  secret_id                = aws_secretsmanager_secret.db_secret.id
  secret_string_wo         = ephemeral.random_password.db_password.result
  secret_string_wo_version = 1
}

resource "aws_db_instance" "db" {
  allocated_storage   = 20
  engine              = "mysql"
  engine_version      = "8.4"
  instance_class      = "db.t3.micro"
  db_name             = "produccion"
  username            = "admin"
  skip_final_snapshot = true

  password_wo         = ephemeral.random_password.db_password.result
  password_wo_version = 1
}
```

> Requiere Terraform 1.11 o superior. Para rotar la contraseña, incrementa los dos `*_wo_version`: Terraform solo vuelve a enviar un valor write-only cuando cambia su versión. Si no necesitas gestionar el secreto tú mismo, `manage_master_user_password = true` (ejercicio 12) es más sencillo.

</details>

### 28. API Gateway Integrado con Lambda

Expón la función Lambda del ejercicio 15 a través de API Gateway.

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

# Sin este permiso, API Gateway no puede invocar la función (error 500)
resource "aws_lambda_permission" "apigw" {
  statement_id  = "AllowAPIGatewayInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.mi_funcion.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_api_gateway_rest_api.api.execution_arn}/*/*"
}

# Sin deployment y stage, la API no está publicada
resource "aws_api_gateway_deployment" "despliegue" {
  rest_api_id = aws_api_gateway_rest_api.api.id

  triggers = {
    redeploy = sha1(jsonencode([
      aws_api_gateway_resource.recurso.id,
      aws_api_gateway_method.metodo.id,
      aws_api_gateway_integration.integracion.id,
    ]))
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_api_gateway_stage" "dev" {
  rest_api_id   = aws_api_gateway_rest_api.api.id
  deployment_id = aws_api_gateway_deployment.despliegue.id
  stage_name    = "dev"
}

output "url_api" {
  value = "${aws_api_gateway_stage.dev.invoke_url}/datos"
}
```

</details>

### 29. Transit Gateway

Conecta dos VPCs usando un Transit Gateway.

<details>
<summary>Ver solución</summary>

```hcl
data "aws_availability_zones" "disponibles" {
  state = "available"
}

# Los CIDR de las dos VPCs no pueden solaparse
resource "aws_vpc" "vpc1" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_vpc" "vpc2" {
  cidr_block = "10.1.0.0/16"
}

resource "aws_subnet" "vpc1_sub" {
  vpc_id            = aws_vpc.vpc1.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = data.aws_availability_zones.disponibles.names[0]
}

resource "aws_subnet" "vpc2_sub" {
  vpc_id            = aws_vpc.vpc2.id
  cidr_block        = "10.1.1.0/24"
  availability_zone = data.aws_availability_zones.disponibles.names[0]
}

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

# Sin estas rutas, el tráfico no llega al TGW
resource "aws_route" "vpc1_a_vpc2" {
  route_table_id         = aws_vpc.vpc1.main_route_table_id
  destination_cidr_block = aws_vpc.vpc2.cidr_block
  transit_gateway_id     = aws_ec2_transit_gateway.tgw.id
  depends_on             = [aws_ec2_transit_gateway_vpc_attachment.vpc1]
}

resource "aws_route" "vpc2_a_vpc1" {
  route_table_id         = aws_vpc.vpc2.main_route_table_id
  destination_cidr_block = aws_vpc.vpc1.cidr_block
  transit_gateway_id     = aws_ec2_transit_gateway.tgw.id
  depends_on             = [aws_ec2_transit_gateway_vpc_attachment.vpc2]
}
```

> Por defecto, el TGW asocia y propaga los attachments en su route table, así que no hacen falta rutas en el lado del TGW. Para probar la conectividad, recuerda abrir ICMP en los security groups de las instancias.

</details>

### 30. Gestión Avanzada de IAM con OIDC para GitHub Actions

Permite que GitHub Actions asuma un rol en AWS sin usar Access Keys de larga duración.

<details>
<summary>Ver solución</summary>

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
  # thumbprint_list ya no es necesario: AWS valida el certificado de GitHub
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
        StringEquals = {
          "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com"
        }
        StringLike = {
          "token.actions.githubusercontent.com:sub" = "repo:mi-usuario/mi-repo:*"
        }
      }
    }]
  })
}

# Permisos que tendrá el pipeline. Ajústalos al mínimo necesario.
resource "aws_iam_role_policy_attachment" "github_permisos" {
  role       = aws_iam_role.github_actions.name
  policy_arn = "arn:aws:iam::aws:policy/ReadOnlyAccess"
}

output "role_arn" {
  value = aws_iam_role.github_actions.arn
}
```

Workflow de ejemplo — `.github/workflows/aws.yml`:

```yaml
name: AWS OIDC
on: push

permissions:
  id-token: write
  contents: read

jobs:
  aws:
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-role
          aws-region: us-east-1
      - run: aws sts get-caller-identity
```

> Restringe `sub` todo lo posible, por ejemplo a una rama (`repo:mi-usuario/mi-repo:ref:refs/heads/main`) o a un environment.

</details>