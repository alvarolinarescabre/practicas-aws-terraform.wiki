# Prácticas de Terraform en AWS

100 ejercicios progresivos para **aprender Terraform**: el lenguaje HCL, el flujo de trabajo, el state, los módulos, las pruebas y la automatización. En los 70 primeros, AWS es solo el entorno de trabajo: usan sobre todo recursos gratuitos o de coste casi nulo (S3, SQS, SNS, IAM, SSM Parameter Store, VPC), y así el foco está en Terraform y no en la factura. Del 71 al 100, Terraform se aplica a los servicios de AWS más habituales (Lambda, API Gateway, DynamoDB, EventBridge, EC2, ECS, RDS…) y termina en proyectos completos.

Cada ejercicio incluye enlaces a la documentación oficial y una solución paso a paso, oculta por defecto. Intenta resolverlo antes de desplegarla.

## Antes de empezar

- **Terraform 1.11 o superior** (`terraform version`). Algunos ejercicios avanzados usan funciones que necesitan esa versión.
- **AWS CLI configurado** con credenciales de una cuenta de laboratorio (`aws sts get-caller-identity`).
- **Una carpeta por ejercicio** (`ej01/`, `ej02/`…). Salvo que el ejercicio diga otra cosa, cada carpeta lleva los archivos `versions.tf` y `providers.tf` del ejercicio 1.
- **Limpieza:** al terminar cada ejercicio ejecuta `terraform destroy`. Los ejercicios que requieren una limpieza especial lo indican.
- **Coste:** los ejercicios que crean recursos facturados por hora (NAT gateways, balanceadores, bases de datos, Fargate…) llevan una nota **Coste**. Despliega el presupuesto del ejercicio 82 en tu cuenta de laboratorio antes de empezarlos.
- **Módulos reutilizados:** a partir del ejercicio 74 algunos ejercicios usan módulos creados en otros anteriores, sobre todo `lambda-python` (ejercicio 74) y `vpc` (ejercicio 83). La solución indica siempre de dónde salen.

## Índice

- [Nivel Básico](#nivel-básico) (1–12): primer proyecto, flujo de trabajo, variables, outputs, locals, data sources, tipos y funciones.
- [Nivel Intermedio](#nivel-intermedio) (13–25): `count`, `for_each`, expresiones `for`, splat, condicionales, `dynamic`, `lifecycle`, plantillas, providers con alias y state.
- [Nivel Avanzado](#nivel-avanzado) (26–38): backend remoto, módulos, `terraform_remote_state`, `import`, `moved`, `removed`, valores sensibles y validaciones.
- [Nivel Profesional](#nivel-profesional) (39–50): `terraform test`, mocks, valores efímeros, entornos, lock file, multi-cuenta, tipos avanzados, módulos versionados y CI/CD.
- [Nivel Experto](#nivel-experto) (51–70): funciones avanzadas, datos externos, funciones del provider, `region` por recurso, recuperación del state, importación masiva, drift, guardarraíles sobre el plan, depuración, módulos multi-región y pruebas avanzadas.
- [Nivel Servicios AWS](#nivel-servicios-aws) (71–95): S3, CloudFront, Lambda, API Gateway, DynamoDB, SNS, EventBridge, Step Functions, CloudWatch, costes, VPC, EC2, Auto Scaling, ALB, ECS, RDS, Route 53, Cognito, CloudTrail e IAM avanzado.
- [Proyectos integradores](#proyectos-integradores) (96–100): API serverless, aplicación de tres capas en dos entornos, pipeline de eventos, despliegue multirregión y plataforma completa con CI/CD.

---

## Nivel Básico

### 1. Tu primer proyecto: `terraform`, `provider` y `resource`

Crea la carpeta `ej01/` con tres archivos:

- `versions.tf`: exige Terraform 1.11 o superior y el provider de AWS `~> 6.0`.
- `providers.tf`: configura el provider de AWS en `us-east-1`.
- `main.tf`: crea un bucket S3 cuyo nombre empiece por `tf-curso-`, dejando que Terraform genere un sufijo único.

Ejecuta `init`, `plan` y `apply`, y revisa qué archivos ha creado Terraform en la carpeta.

**Documentación oficial:** [Bloque `terraform`](https://developer.hashicorp.com/terraform/language/block/terraform) · [Requisitos de providers](https://developer.hashicorp.com/terraform/language/providers/requirements) · [Bloque `provider`](https://developer.hashicorp.com/terraform/language/block/provider) · [Bloque `resource`](https://developer.hashicorp.com/terraform/language/block/resource) · [`terraform init`](https://developer.hashicorp.com/terraform/cli/commands/init)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara las versiones en `versions.tf`.** El bloque `terraform` fija qué versión de Terraform y de cada provider acepta el proyecto.

```hcl
terraform {
  required_version = ">= 1.11"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

**Paso 2: configura el provider en `providers.tf`.**

```hcl
provider "aws" {
  region = "us-east-1"
}
```

**Paso 3: define el recurso en `main.tf`.** `bucket_prefix` hace que Terraform añada un sufijo aleatorio, así que el nombre será único en todo AWS.

```hcl
resource "aws_s3_bucket" "primer_bucket" {
  bucket_prefix = "tf-curso-"
  force_destroy = true # permite borrarlo aunque tenga objetos (solo en laboratorio)
}
```

**Paso 4: inicializa el directorio.** `init` descarga el provider en `.terraform/` y crea `.terraform.lock.hcl` con las versiones exactas elegidas.

```bash
terraform init
```

**Paso 5: revisa el plan y aplícalo.**

```bash
terraform plan    # muestra "1 to add"
terraform apply   # pide confirmación: escribe "yes"
```

**Paso 6: revisa los archivos generados.**

```bash
ls -a
```

| Archivo | Para qué sirve | ¿Se sube a Git? |
| --- | --- | --- |
| `.terraform/` | Providers y módulos descargados | No |
| `.terraform.lock.hcl` | Versiones exactas de los providers | Sí |
| `terraform.tfstate` | Estado: qué recursos reales gestiona Terraform | No (puede contener secretos) |

Crea un `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
crash.log
*.tfplan
```

**Resultado esperado:** existe un bucket `tf-curso-XXXX` en S3, y `terraform.tfstate` contiene su ID. Nunca edites el state a mano.

</details>

### 2. Flujo de trabajo: `fmt`, `validate`, `plan -out`, `show` y `destroy`

En `ej02/`, crea un topic SNS llamado `tf-curso-alertas` escribiéndolo **mal formateado** a propósito. Después:

1. Comprueba y corrige el formato con `terraform fmt`.
2. Introduce un error de sintaxis y detéctalo con `terraform validate`.
3. Guarda el plan en un archivo, inspecciónalo y aplica exactamente ese plan.
4. Destruye todo generando antes un plan de destrucción.

**Documentación oficial:** [`terraform fmt`](https://developer.hashicorp.com/terraform/cli/commands/fmt) · [`terraform validate`](https://developer.hashicorp.com/terraform/cli/commands/validate) · [`terraform plan`](https://developer.hashicorp.com/terraform/cli/commands/plan) · [`terraform show`](https://developer.hashicorp.com/terraform/cli/commands/show) · [`terraform apply`](https://developer.hashicorp.com/terraform/cli/commands/apply) · [`terraform destroy`](https://developer.hashicorp.com/terraform/cli/commands/destroy) · [Guía de estilo](https://developer.hashicorp.com/terraform/language/style)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: escribe el código mal formateado** en `main.tf`.

```hcl
resource "aws_sns_topic" "alertas" {
name="tf-curso-alertas"
      display_name =   "Alertas"
}
```

**Paso 2: comprueba y corrige el formato.** `-check` devuelve un código de error si hay archivos sin formatear, que es lo que se usa en CI.

```bash
terraform fmt -check -diff   # muestra qué cambiaría
terraform fmt                # lo corrige
```

**Paso 3: provoca un error y valídalo.** Cambia `name` por `nmae` y ejecuta:

```bash
terraform init
terraform validate
# Error: Unsupported argument ... An argument named "nmae" is not expected here.
```

Corrige el error y vuelve a validar: `Success! The configuration is valid.`

**Paso 4: guarda el plan, inspecciónalo y aplícalo.** Aplicar un archivo de plan garantiza que se ejecuta exactamente lo revisado, y no pide confirmación.

```bash
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

**Paso 5: destruye con un plan revisado.**

```bash
terraform plan -destroy -out=destroy.tfplan
terraform apply destroy.tfplan
```

**Resultado esperado:** el código queda formateado según la guía de estilo y entiendes la diferencia entre `terraform apply` (planifica y aplica) y `terraform apply tfplan` (aplica un plan ya guardado).

</details>

### 3. Variables de entrada

En `ej03/`, crea una cola SQS cuyo nombre siga el patrón `<proyecto>-<entorno>-cola`. Define tres variables:

- `proyecto` (string, valor por defecto `tfcurso`).
- `entorno` (string, **sin** valor por defecto).
- `retencion_segundos` (number, valor por defecto `345600`).

Todas deben llevar `type` y `description`. Observa qué ocurre al ejecutar `plan` sin dar valor a `entorno`.

**Documentación oficial:** [Usar variables](https://developer.hashicorp.com/terraform/language/values/variables) · [Bloque `variable`](https://developer.hashicorp.com/terraform/language/block/variable) · [Strings y plantillas](https://developer.hashicorp.com/terraform/language/expressions/strings)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara las variables en `variables.tf`.**

```hcl
variable "proyecto" {
  type        = string
  description = "Nombre corto del proyecto"
  default     = "tfcurso"
}

variable "entorno" {
  type        = string
  description = "Entorno de despliegue (dev, staging, prod)"
}

variable "retencion_segundos" {
  type        = number
  description = "Tiempo que SQS conserva los mensajes"
  default     = 345600
}
```

**Paso 2: úsalas en `main.tf`.** `${...}` interpola valores dentro de un string.

```hcl
resource "aws_sqs_queue" "cola" {
  name                      = "${var.proyecto}-${var.entorno}-cola"
  message_retention_seconds = var.retencion_segundos
}
```

**Paso 3: ejecuta el plan sin valor.** Terraform pide el valor de forma interactiva:

```bash
terraform init
terraform plan
# var.entorno
#   Entorno de despliegue (dev, staging, prod)
#   Enter a value:
```

**Paso 4: pásalo por línea de comandos.**

```bash
terraform plan -var="entorno=dev"
terraform apply -var="entorno=dev"
```

**Resultado esperado:** se crea la cola `tfcurso-dev-cola`. Una variable sin `default` es obligatoria.

</details>

### 4. Archivos `.tfvars` y precedencia de variables

Usando el código del ejercicio 3, asigna el valor de `entorno` de cinco formas distintas y descubre cuál gana cuando se combinan:

- La variable de entorno `TF_VAR_entorno`.
- El archivo `terraform.tfvars`.
- Un archivo `*.auto.tfvars`.
- Un archivo pasado con `-var-file`.
- El argumento `-var`.

**Documentación oficial:** [Asignar valores a variables](https://developer.hashicorp.com/terraform/language/values/variables) · [Variables de entorno de la CLI](https://developer.hashicorp.com/terraform/cli/config/environment-variables)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea los archivos de valores.**

`terraform.tfvars`:

```hcl
entorno = "desde-tfvars"
```

`prueba.auto.tfvars`:

```hcl
entorno = "desde-auto"
```

`prod.tfvars`:

```hcl
entorno = "desde-var-file"
```

**Paso 2: añade cada fuente y observa el nombre de la cola en el plan.**

```bash
export TF_VAR_entorno="desde-env"
terraform plan                        # nombre con "desde-auto"
terraform plan -var-file=prod.tfvars  # nombre con "desde-var-file"
terraform plan -var-file=prod.tfvars -var="entorno=desde-cli"   # nombre con "desde-cli"
rm prueba.auto.tfvars
terraform plan                        # nombre con "desde-tfvars"
unset TF_VAR_entorno
```

**Paso 3: memoriza el orden.** De menor a mayor prioridad:

1. `default` de la variable.
2. Variable de entorno `TF_VAR_<nombre>`.
3. `terraform.tfvars` y `terraform.tfvars.json`.
4. `*.auto.tfvars` y `*.auto.tfvars.json`, en orden alfabético.
5. `-var` y `-var-file`, en el orden en que aparecen en la línea de comandos.

**Resultado esperado:** con todos activos, el nombre de la cola usa el valor de la última opción `-var` o `-var-file`. Un patrón habitual es un `.tfvars` por entorno (`dev.tfvars`, `prod.tfvars`) pasado con `-var-file`.

</details>

### 5. Validación de variables

Amplía el ejercicio 3 con bloques `validation` para que:

- `entorno` solo admita `dev`, `staging` o `prod`.
- `retencion_segundos` esté entre 60 y 1 209 600 (el rango que admite SQS).
- `proyecto` empiece por una letra, use solo minúsculas, números y guiones, y tenga entre 3 y 20 caracteres.

Cada validación debe dar un mensaje de error claro.

**Documentación oficial:** [Bloque `variable`: validation](https://developer.hashicorp.com/terraform/language/block/variable) · [Validar la configuración](https://developer.hashicorp.com/terraform/language/validate) · [`contains`](https://developer.hashicorp.com/terraform/language/functions/contains) · [`can`](https://developer.hashicorp.com/terraform/language/functions/can) · [`regex`](https://developer.hashicorp.com/terraform/language/functions/regex)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: valida `entorno` con `contains`.**

```hcl
variable "entorno" {
  type        = string
  description = "Entorno de despliegue"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.entorno)
    error_message = "El entorno debe ser dev, staging o prod."
  }
}
```

**Paso 2: valida un rango numérico.**

```hcl
variable "retencion_segundos" {
  type    = number
  default = 345600

  validation {
    condition     = var.retencion_segundos >= 60 && var.retencion_segundos <= 1209600
    error_message = "La retención debe estar entre 60 y 1209600 segundos (14 días)."
  }
}
```

**Paso 3: valida un patrón con `regex`.** `regex` falla si no hay coincidencia, y `can` convierte ese fallo en `false`.

```hcl
variable "proyecto" {
  type    = string
  default = "tfcurso"

  validation {
    condition     = can(regex("^[a-z][a-z0-9-]{2,19}$", var.proyecto))
    error_message = "El proyecto debe empezar por letra, usar minúsculas, números o guiones y tener 3-20 caracteres."
  }
}
```

**Paso 4: prueba valores inválidos.**

```bash
terraform plan -var="entorno=test"
terraform plan -var="entorno=dev" -var="retencion_segundos=10"
terraform plan -var="entorno=dev" -var="proyecto=Mi_Proyecto"
```

**Resultado esperado:** cada plan se detiene con tu `error_message` antes de contactar con AWS.

</details>

### 6. Outputs

Añade al ejercicio 3 tres outputs: la URL, el ARN y el nombre de la cola, cada uno con `description`. Después:

1. Consulta los outputs con `terraform output`.
2. Obtén solo la URL sin comillas.
3. Exporta todos los outputs en JSON.
4. Usa el output de la URL para enviar un mensaje a la cola con la AWS CLI.

**Documentación oficial:** [Usar outputs](https://developer.hashicorp.com/terraform/language/values/outputs) · [Bloque `output`](https://developer.hashicorp.com/terraform/language/block/output) · [`terraform output`](https://developer.hashicorp.com/terraform/cli/commands/output) · [Referencias a valores](https://developer.hashicorp.com/terraform/language/expressions/references)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea `outputs.tf`.** Se referencia un atributo con `<TIPO>.<NOMBRE>.<ATRIBUTO>`.

```hcl
output "url_cola" {
  description = "URL de la cola, necesaria para enviar mensajes"
  value       = aws_sqs_queue.cola.url
}

output "arn_cola" {
  description = "ARN de la cola, para políticas IAM"
  value       = aws_sqs_queue.cola.arn
}

output "nombre_cola" {
  description = "Nombre de la cola"
  value       = aws_sqs_queue.cola.name
}
```

**Paso 2: aplica y consulta.**

```bash
terraform apply -var="entorno=dev"
terraform output               # todos
terraform output url_cola      # uno, entre comillas
terraform output -raw url_cola # sin comillas, ideal para scripts
terraform output -json         # todos en JSON
```

**Paso 3: usa el output en un script.**

```bash
aws sqs send-message \
  --queue-url "$(terraform output -raw url_cola)" \
  --message-body "Hola desde Terraform"
```

**Resultado esperado:** el mensaje se envía correctamente. Los outputs son la interfaz pública de una configuración: los usarás en scripts, en otros proyectos (ejercicio 31) y en módulos (ejercicio 28).

</details>

### 7. Locals

En `ej07/`, crea dos colas SQS: una principal y una *dead-letter queue* (DLQ). Usa `locals` para:

- Calcular una sola vez el prefijo de nombres `<proyecto>-<entorno>`.
- Definir un mapa de etiquetas comunes y aplicarlo a ambas colas.

Configura la cola principal para que envíe a la DLQ los mensajes que fallen 3 veces (`redrive_policy`), generando el JSON con `jsonencode`.

**Documentación oficial:** [Usar locals](https://developer.hashicorp.com/terraform/language/values/locals) · [Bloque `locals`](https://developer.hashicorp.com/terraform/language/block/locals) · [`jsonencode`](https://developer.hashicorp.com/terraform/language/functions/jsonencode) · [Recurso `aws_sqs_queue`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara las variables.**

```hcl
variable "proyecto" {
  type    = string
  default = "tfcurso"
}

variable "entorno" {
  type    = string
  default = "dev"
}
```

**Paso 2: define los locals.** Un local es un valor calculado con nombre: evita repetir expresiones y se referencia con `local.<nombre>`.

```hcl
locals {
  prefijo = "${var.proyecto}-${var.entorno}"

  tags_comunes = {
    Proyecto      = var.proyecto
    Entorno       = var.entorno
    GestionadoPor = "Terraform"
  }
}
```

**Paso 3: úsalos en las colas.** `jsonencode` convierte un objeto HCL en JSON válido, sin escapar comillas a mano.

```hcl
resource "aws_sqs_queue" "dlq" {
  name = "${local.prefijo}-dlq"
  tags = local.tags_comunes
}

resource "aws_sqs_queue" "principal" {
  name = "${local.prefijo}-principal"
  tags = local.tags_comunes

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dlq.arn
    maxReceiveCount     = 3
  })
}
```

**Paso 4: aplica y comprueba.**

```bash
terraform init && terraform apply
aws sqs list-queues --queue-name-prefix tfcurso-dev
```

**Resultado esperado:** se crean `tfcurso-dev-dlq` y `tfcurso-dev-principal`, ambas con las mismas etiquetas. Si cambias el prefijo, cambia en un solo sitio.

</details>

### 8. Referencias y dependencias implícitas

En `ej08/`, crea una VPC, una subred dentro de ella, un security group en la VPC y una regla de entrada HTTP en ese security group. No uses `depends_on`. Después:

1. Observa en qué orden crea Terraform los recursos durante el `apply`.
2. Genera el grafo de dependencias con `terraform graph`.
3. Observa el orden de borrado en `destroy`.

**Documentación oficial:** [Referencias a valores](https://developer.hashicorp.com/terraform/language/expressions/references) · [`terraform graph`](https://developer.hashicorp.com/terraform/cli/commands/graph) · [Configurar un recurso](https://developer.hashicorp.com/terraform/language/resources/configure)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: encadena los recursos mediante referencias.** Cada referencia (`aws_vpc.main.id`) crea una dependencia implícita.

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags       = { Name = "tf-curso-vpc" }
}

resource "aws_subnet" "app" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}

resource "aws_security_group" "web" {
  name   = "tf-curso-web"
  vpc_id = aws_vpc.main.id
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}
```

**Paso 2: aplica y observa el orden.** La VPC se crea primero. La subred y el security group se crean en paralelo, porque no dependen entre sí. La regla se crea al final.

```bash
terraform init && terraform apply
```

**Paso 3: genera el grafo.** Necesitas Graphviz (`dot`) instalado, o puedes pegar la salida en un visor DOT online.

```bash
terraform graph > grafo.dot
dot -Tsvg grafo.dot > grafo.svg
```

**Paso 4: destruye.** El orden es el inverso: primero la regla y la subred, y por último la VPC.

```bash
terraform destroy
```

**Resultado esperado:** entiendes que en Terraform el orden de los bloques en los archivos no importa. Lo que determina el orden de ejecución son las referencias.

</details>

### 9. Data sources

En `ej09/`, usa data sources para obtener la cuenta de AWS actual, la región del provider y las zonas de disponibilidad disponibles. Con esos datos:

- Crea una VPC y una subred en la **primera** zona de disponibilidad.
- Saca como outputs el ID de la cuenta, la región y la lista de zonas.

**Documentación oficial:** [Data sources](https://developer.hashicorp.com/terraform/language/data-sources) · [Bloque `data`](https://developer.hashicorp.com/terraform/language/block/data) · [`aws_caller_identity`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) · [`aws_availability_zones`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/availability_zones)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara los data sources.** Un `data` lee información existente y no crea nada. Se referencia con `data.<TIPO>.<NOMBRE>`.

```hcl
data "aws_caller_identity" "actual" {}

data "aws_region" "actual" {}

data "aws_availability_zones" "disponibles" {
  state = "available"
}
```

**Paso 2: úsalos en recursos.**

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "primera_az" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = data.aws_availability_zones.disponibles.names[0]
}
```

**Paso 3: exponlos como outputs.**

```hcl
output "cuenta" {
  value = data.aws_caller_identity.actual.account_id
}

output "region" {
  value = data.aws_region.actual.region
}

output "zonas" {
  value = data.aws_availability_zones.disponibles.names
}
```

**Paso 4: aplica.**

```bash
terraform init && terraform apply
```

**Resultado esperado:** la subred queda en `us-east-1a` (o la primera AZ disponible) sin haber escrito la zona a mano. Los data sources hacen el código portable entre cuentas y regiones.

</details>

### 10. Tipos de datos complejos

En `ej10/`, declara una variable de cada tipo y observa su valor en `terraform console`:

- `list(string)`, `set(number)`, `map(string)`, `tuple([string, number])` y un `object`.

Después usa la variable `object` para configurar una tabla DynamoDB: su nombre, su clave de partición, si tiene protección contra borrado y sus etiquetas.

**Documentación oficial:** [Tipos y valores](https://developer.hashicorp.com/terraform/language/expressions/types) · [Restricciones de tipo](https://developer.hashicorp.com/terraform/language/expressions/type-constraints) · [`terraform console`](https://developer.hashicorp.com/terraform/cli/commands/console) · [`aws_dynamodb_table`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara las variables en `variables.tf`.**

```hcl
variable "zonas" {
  type    = list(string)
  default = ["us-east-1a", "us-east-1b"]
}

variable "puertos" {
  type    = set(number)
  default = [22, 80, 80, 443] # el set elimina el duplicado
}

variable "etiquetas" {
  type    = map(string)
  default = { Equipo = "datos", Coste = "1234" }
}

variable "par" {
  type    = tuple([string, number])
  default = ["web", 8080]
}

variable "tabla" {
  type = object({
    nombre          = string
    clave_particion = string
    proteccion      = bool
    tags            = map(string)
  })
  default = {
    nombre          = "tf-curso-usuarios"
    clave_particion = "UserId"
    proteccion      = false
    tags            = { Equipo = "datos" }
  }
}
```

**Paso 2: explora los valores en la consola.**

```bash
terraform init
terraform console
> var.puertos              # toset([22, 80, 443])
> var.zonas[1]             # "us-east-1b"
> var.etiquetas["Equipo"]  # "datos"
> var.par[1]               # 8080
> var.tabla.nombre         # "tf-curso-usuarios"
> type(var.tabla)          # muestra la estructura object({...})
> exit
```

**Paso 3: usa el objeto en un recurso.**

```hcl
resource "aws_dynamodb_table" "tabla" {
  name                        = var.tabla.nombre
  billing_mode                = "PAY_PER_REQUEST"
  hash_key                    = var.tabla.clave_particion
  deletion_protection_enabled = var.tabla.proteccion
  tags                        = var.tabla.tags

  attribute {
    name = var.tabla.clave_particion
    type = "S"
  }
}
```

**Paso 4: aplica y prueba un tipo incorrecto.**

```bash
terraform apply
terraform plan -var='par=["web", "texto"]'
# Error: Invalid value for input variable ... a number is required
```

**Resultado esperado:** la tabla se crea con la configuración del objeto, y Terraform rechaza los valores que no cumplen el tipo declarado.

</details>

### 11. `terraform console` y funciones integradas

Practica en `terraform console` con funciones de strings, colecciones y redes: `upper`, `lower`, `format`, `join`, `split`, `replace`, `substr`, `length`, `max`, `cidrsubnet` y `cidrsubnets`.

Después crea dos parámetros en SSM Parameter Store:

- `/<proyecto en minúsculas>/<entorno>/subredes`, de tipo `StringList`, con tres subredes `/24` calculadas a partir de `10.0.0.0/16`.
- `/<proyecto en minúsculas>/<entorno>/servidor`, con un valor de la forma `web-007` generado con `format`.

**Documentación oficial:** [Funciones integradas](https://developer.hashicorp.com/terraform/language/functions) · [Llamadas a funciones](https://developer.hashicorp.com/terraform/language/expressions/function-calls) · [`terraform console`](https://developer.hashicorp.com/terraform/cli/commands/console) · [`cidrsubnets`](https://developer.hashicorp.com/terraform/language/functions/cidrsubnets) · [`format`](https://developer.hashicorp.com/terraform/language/functions/format)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: experimenta en la consola.** No necesita archivos ni credenciales.

```bash
terraform console
> upper("dev")                              # "DEV"
> format("%s-%03d", "web", 7)               # "web-007"
> join("-", ["tf", "curso", "dev"])         # "tf-curso-dev"
> split(",", "a,b,c")                       # tolist(["a", "b", "c"])
> replace("hola mundo", " ", "-")           # "hola-mundo"
> substr("terraform", 0, 5)                 # "terra"
> length("terraform")                       # 9
> max(3, 7, 1)                              # 7
> cidrsubnet("10.0.0.0/16", 8, 2)           # "10.0.2.0/24"
> cidrsubnets("10.0.0.0/16", 8, 8, 8)       # tolist(["10.0.0.0/24", "10.0.1.0/24", "10.0.2.0/24"])
> exit
```

**Paso 2: declara las variables.**

```hcl
variable "proyecto" {
  type    = string
  default = "TfCurso"
}

variable "entorno" {
  type    = string
  default = "dev"
}
```

**Paso 3: combina funciones en los recursos.**

```hcl
resource "aws_ssm_parameter" "subredes" {
  name  = "/${lower(var.proyecto)}/${var.entorno}/subredes"
  type  = "StringList"
  value = join(",", cidrsubnets("10.0.0.0/16", 8, 8, 8))
}

resource "aws_ssm_parameter" "servidor" {
  name  = "/${lower(var.proyecto)}/${var.entorno}/servidor"
  type  = "String"
  value = format("%s-%03d", "web", 7)
}
```

**Paso 4: aplica y lee los parámetros.**

```bash
terraform init && terraform apply
aws ssm get-parameters-by-path --path /tfcurso/dev
```

**Resultado esperado:** existen `/tfcurso/dev/subredes` con valor `10.0.0.0/24,10.0.1.0/24,10.0.2.0/24` y `/tfcurso/dev/servidor` con valor `web-007`. La consola es la mejor forma de probar una expresión antes de escribirla en el código.

</details>

### 12. Etiquetado: `default_tags` y `merge()`

En `ej12/`, configura el provider para que **todos** los recursos reciban automáticamente las etiquetas `Proyecto`, `Entorno` y `GestionadoPor`. Después crea una cola SQS que, además, tenga etiquetas propias combinando un local con una etiqueta `Name` mediante `merge()`.

Saca como output las etiquetas finales de la cola y comprueba qué pasa cuando una etiqueta propia tiene la misma clave que una de `default_tags`.

**Documentación oficial:** [Provider de AWS: `default_tags`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) · [`merge`](https://developer.hashicorp.com/terraform/language/functions/merge) · [Bloque `provider`](https://developer.hashicorp.com/terraform/language/block/provider)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: añade `default_tags` al provider.** El bloque `provider` puede usar variables.

```hcl
variable "entorno" {
  type    = string
  default = "dev"
}

provider "aws" {
  region = "us-east-1"

  default_tags {
    tags = {
      Proyecto      = "tf-curso"
      Entorno       = var.entorno
      GestionadoPor = "Terraform"
    }
  }
}
```

**Paso 2: combina etiquetas propias con `merge`.** Si dos mapas tienen la misma clave, `merge` se queda con el valor del último.

```hcl
locals {
  tags_cola = {
    Equipo     = "backend"
    CostCenter = "1234"
  }
}

resource "aws_sqs_queue" "cola" {
  name = "tf-curso-etiquetada"
  tags = merge(local.tags_cola, { Name = "cola-principal" })
}
```

**Paso 3: muestra las etiquetas finales.** `tags` contiene solo las del recurso; `tags_all` contiene también las de `default_tags`.

```hcl
output "tags_finales" {
  value = aws_sqs_queue.cola.tags_all
}
```

**Paso 4: aplica y prueba un conflicto.**

```bash
terraform init && terraform apply
```

Añade `Entorno = "sobrescrito"` a `local.tags_cola` y vuelve a aplicar. En `tags_finales`, la etiqueta del recurso gana a la de `default_tags`.

**Resultado esperado:** la cola tiene 6 etiquetas sin haber repetido las comunes. `default_tags` es la forma recomendada de garantizar el etiquetado corporativo.

</details>

---

## Nivel Intermedio

### 13. `count`: varias instancias de un recurso

En `ej13/`, crea N colas SQS idénticas (por defecto 3) controladas por una variable `num_colas`. Llámalas `tf-curso-cola-1`, `tf-curso-cola-2`, etc., y saca como output la lista de URLs.

Después:

1. Reduce `num_colas` a 2 y observa qué cola se destruye.
2. Cambia a `count = length(var.nombres)` con una lista de nombres, elimina el **primer** nombre de la lista y analiza el plan.

**Documentación oficial:** [Meta-argumento `count`](https://developer.hashicorp.com/terraform/language/meta-arguments/count) · [Expresiones splat](https://developer.hashicorp.com/terraform/language/expressions/splat)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: usa `count` con un número.** `count.index` empieza en 0.

```hcl
variable "num_colas" {
  type    = number
  default = 3
}

resource "aws_sqs_queue" "colas" {
  count = var.num_colas
  name  = "tf-curso-cola-${count.index + 1}"
}

output "urls" {
  value = aws_sqs_queue.colas[*].url
}
```

**Paso 2: aplica y revisa las direcciones.** Cada instancia se identifica por su índice.

```bash
terraform init && terraform apply
terraform state list
# aws_sqs_queue.colas[0]
# aws_sqs_queue.colas[1]
# aws_sqs_queue.colas[2]
```

**Paso 3: reduce el número.** Se destruye siempre la última instancia, `colas[2]`.

```bash
terraform plan -var="num_colas=2"
```

**Paso 4: prueba con una lista** y elimina el primer elemento.

```hcl
variable "nombres" {
  type    = list(string)
  default = ["pedidos", "envios", "facturas"]
}

resource "aws_sqs_queue" "colas" {
  count = length(var.nombres)
  name  = "tf-curso-${var.nombres[count.index]}"
}
```

```bash
terraform apply
terraform plan -var='nombres=["envios", "facturas"]'
```

**Resultado esperado:** el plan quiere **recrear dos colas y destruir una**, porque todos los índices se desplazan. Por eso `count` es adecuado para copias idénticas y no para colecciones con identidad propia. Ese caso se resuelve con `for_each` en el ejercicio 14.

</details>

### 14. `for_each` con sets y mapas

En `ej14/`:

- Crea un usuario IAM por cada nombre de una lista, usando `for_each` con `toset()`.
- Crea un parámetro SSM por cada par clave/valor de un mapa.

Después elimina un nombre del **medio** de la lista y compara el plan con lo que pasaba con `count` en el ejercicio 13.

**Documentación oficial:** [Meta-argumento `for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) · [`toset`](https://developer.hashicorp.com/terraform/language/functions/toset) · [`aws_iam_user`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_user) · [`aws_ssm_parameter`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_parameter)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: itera sobre un set.** `for_each` solo acepta sets o mapas, así que una lista se convierte con `toset`. En un set, `each.key` y `each.value` son el mismo valor.

```hcl
variable "usuarios" {
  type    = list(string)
  default = ["ana", "carlos", "beatriz"]
}

resource "aws_iam_user" "usuarios" {
  for_each = toset(var.usuarios)
  name     = "tf-curso-${each.key}"
  path     = "/tf-curso/"
}
```

**Paso 2: itera sobre un mapa.** En un mapa, `each.key` es la clave y `each.value` su valor.

```hcl
variable "parametros" {
  type = map(string)
  default = {
    log_level      = "info"
    max_conexiones = "100"
  }
}

resource "aws_ssm_parameter" "config" {
  for_each = var.parametros
  name     = "/tf-curso/${each.key}"
  type     = "String"
  value    = each.value
}
```

**Paso 3: aplica y revisa las direcciones.** Las instancias se identifican por su clave, no por un índice.

```bash
terraform init && terraform apply
terraform state list
# aws_iam_user.usuarios["ana"]
# aws_iam_user.usuarios["beatriz"]
# aws_iam_user.usuarios["carlos"]
# ...
```

**Paso 4: elimina un elemento del medio.**

```bash
terraform plan -var='usuarios=["ana", "beatriz"]'
# Plan: 0 to add, 0 to change, 1 to destroy.
```

**Resultado esperado:** solo se destruye `aws_iam_user.usuarios["carlos"]`. Regla práctica: `for_each` para elementos con identidad propia, `count` para copias idénticas o para crear un recurso de forma condicional (ejercicio 18).

</details>

### 15. `for_each` con `map(object)`

En `ej15/`, define una variable que describa varias colas SQS como un mapa de objetos. Cada cola tiene su retención y un indicador `fifo`. Crea todas las colas con un único bloque `resource`, teniendo en cuenta que las colas FIFO deben acabar en `.fifo`.

Saca como output un mapa `nombre => url`.

**Documentación oficial:** [Meta-argumento `for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) · [Restricciones de tipo](https://developer.hashicorp.com/terraform/language/expressions/type-constraints) · [Expresiones condicionales](https://developer.hashicorp.com/terraform/language/expressions/conditionals)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: modela los datos.** La clave del mapa es el nombre lógico; el objeto, su configuración.

```hcl
variable "colas" {
  type = map(object({
    retencion = number
    fifo      = bool
  }))
  default = {
    pedidos        = { retencion = 86400, fifo = true }
    notificaciones = { retencion = 345600, fifo = false }
  }
}
```

**Paso 2: crea las colas.** `each.value` es el objeto completo.

```hcl
resource "aws_sqs_queue" "colas" {
  for_each = var.colas

  name                      = each.value.fifo ? "tf-curso-${each.key}.fifo" : "tf-curso-${each.key}"
  fifo_queue                = each.value.fifo
  message_retention_seconds = each.value.retencion
}
```

**Paso 3: construye el output.** Un recurso con `for_each` es un mapa de instancias, así que puedes recorrerlo con una expresión `for` (la verás a fondo en el ejercicio 16).

```hcl
output "urls" {
  value = { for nombre, cola in aws_sqs_queue.colas : nombre => cola.url }
}
```

**Paso 4: aplica y añade una cola** sin tocar el bloque `resource`.

```bash
terraform init && terraform apply
```

Añade `facturas = { retencion = 604800, fifo = false }` al mapa y aplica de nuevo: solo se crea la cola nueva.

**Resultado esperado:** la configuración de las colas vive en datos y no en código repetido. Este patrón (variable `map(object)` + `for_each`) es uno de los más usados en Terraform.

</details>

### 16. Expresiones `for`

Practica primero en `terraform console` las cuatro formas de la expresión `for`: lista a lista, lista a mapa, filtrado con `if` y agrupación con `...`.

Después, en `ej16/`, a partir de una lista de objetos `{ nombre, equipo, admin }`:

- Crea un usuario IAM por persona.
- Crea un grupo IAM `tf-curso-admins` que contenga **solo** a los usuarios con `admin = true`.
- Saca como output un mapa que agrupe los nombres por equipo.

**Documentación oficial:** [Expresiones `for`](https://developer.hashicorp.com/terraform/language/expressions/for) · [`aws_iam_group_membership`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_group_membership)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: practica en la consola.**

```bash
terraform console
> [for s in ["a", "b"] : upper(s)]                  # ["A", "B"]
> { for s in ["ana", "luis"] : s => length(s) }     # { ana = 3, luis = 4 }
> [for n in [1, 2, 3, 4] : n if n % 2 == 0]         # [2, 4]
> { for p in [{ e = "web", n = "ana" }, { e = "web", n = "luis" }] : p.e => p.n... }
                                                     # { web = ["ana", "luis"] }
> exit
```

Entre corchetes `[...]` el resultado es una lista; entre llaves `{...}`, un mapa. Los `...` agrupan los valores que comparten clave.

**Paso 2: define los datos.**

```hcl
variable "usuarios" {
  type = list(object({
    nombre = string
    equipo = string
    admin  = bool
  }))
  default = [
    { nombre = "ana", equipo = "plataforma", admin = true },
    { nombre = "luis", equipo = "plataforma", admin = false },
    { nombre = "marta", equipo = "datos", admin = true },
  ]
}
```

**Paso 3: convierte la lista en mapa para `for_each`.**

```hcl
resource "aws_iam_user" "usuarios" {
  for_each = { for u in var.usuarios : u.nombre => u }

  name = "tf-curso-${each.key}"
  tags = { Equipo = each.value.equipo }
}
```

**Paso 4: filtra con `if` para el grupo.** Referenciar `aws_iam_user.usuarios[...]` garantiza que los usuarios existan antes de añadirlos.

```hcl
resource "aws_iam_group" "admins" {
  name = "tf-curso-admins"
}

resource "aws_iam_group_membership" "admins" {
  name  = "tf-curso-admins-membership"
  group = aws_iam_group.admins.name
  users = [for u in var.usuarios : aws_iam_user.usuarios[u.nombre].name if u.admin]
}
```

**Paso 5: agrupa en el output.**

```hcl
output "por_equipo" {
  value = { for u in var.usuarios : u.equipo => u.nombre... }
}
```

```bash
terraform init && terraform apply
```

**Resultado esperado:** el grupo contiene a `tf-curso-ana` y `tf-curso-marta`, y el output muestra `{ datos = ["marta"], plataforma = ["ana", "luis"] }`.

</details>

### 17. Expresiones splat

En `ej17/`, crea una VPC con:

- 2 subredes públicas usando `count`.
- 2 subredes privadas usando `for_each` sobre un mapa `{ app = ..., datos = ... }`.

Saca como outputs las listas de IDs de cada grupo y las zonas de disponibilidad de las públicas, usando splat. Averigua por qué `[*]` no funciona directamente sobre el recurso con `for_each`.

**Documentación oficial:** [Expresiones splat](https://developer.hashicorp.com/terraform/language/expressions/splat) · [`values`](https://developer.hashicorp.com/terraform/language/functions/values) · [`cidrsubnet`](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la red.**

```hcl
data "aws_availability_zones" "disponibles" {
  state = "available"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "publicas" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(aws_vpc.main.cidr_block, 8, count.index)
  availability_zone = data.aws_availability_zones.disponibles.names[count.index]
}

resource "aws_subnet" "privadas" {
  for_each = {
    app   = "10.0.10.0/24"
    datos = "10.0.20.0/24"
  }
  vpc_id     = aws_vpc.main.id
  cidr_block = each.value
}
```

**Paso 2: usa splat sobre `count`.** Un recurso con `count` es una lista, así que `[*]` extrae un atributo de todos los elementos.

```hcl
output "ids_publicas" {
  value = aws_subnet.publicas[*].id
}

output "azs_publicas" {
  value = aws_subnet.publicas[*].availability_zone
}
```

**Paso 3: usa splat sobre `for_each`.** Un recurso con `for_each` es un **mapa**, y splat solo funciona sobre listas. Hay que convertirlo antes con `values()`, o usar una expresión `for`.

```hcl
output "ids_privadas" {
  value = values(aws_subnet.privadas)[*].id
}

output "ids_privadas_por_nombre" {
  value = { for k, s in aws_subnet.privadas : k => s.id }
}
```

**Paso 4: aplica.**

```bash
terraform init && terraform apply
```

**Resultado esperado:** `aws_subnet.publicas[*].id` equivale a `[for s in aws_subnet.publicas : s.id]`. Splat es un atajo para el caso más común.

</details>

### 18. Expresiones condicionales y recursos opcionales

En `ej18/`, crea una cola SQS principal y:

- Crea una DLQ **solo** si `var.crear_dlq` es `true`. Conecta la `redrive_policy` únicamente cuando exista.
- Usa 14 días de retención si `var.entorno` es `prod` y 1 día en cualquier otro caso.
- Saca como output el ARN de la DLQ, que debe ser `null` cuando no exista.

**Documentación oficial:** [Expresiones condicionales](https://developer.hashicorp.com/terraform/language/expressions/conditionals) · [Meta-argumento `count`](https://developer.hashicorp.com/terraform/language/meta-arguments/count) · [`one`](https://developer.hashicorp.com/terraform/language/functions/one)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara las variables.**

```hcl
variable "entorno" {
  type    = string
  default = "dev"
}

variable "crear_dlq" {
  type    = bool
  default = true
}
```

**Paso 2: crea la DLQ condicionalmente.** El patrón `count = condición ? 1 : 0` crea cero o una instancia.

```hcl
resource "aws_sqs_queue" "dlq" {
  count = var.crear_dlq ? 1 : 0
  name  = "tf-curso-${var.entorno}-dlq"
}
```

**Paso 3: usa condicionales en los argumentos.** Asignar `null` a un argumento equivale a no escribirlo.

```hcl
resource "aws_sqs_queue" "principal" {
  name                      = "tf-curso-${var.entorno}-principal"
  message_retention_seconds = var.entorno == "prod" ? 1209600 : 86400

  redrive_policy = var.crear_dlq ? jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dlq[0].arn
    maxReceiveCount     = 3
  }) : null
}
```

**Paso 4: devuelve un valor que puede no existir.** `one()` devuelve el único elemento de la lista, o `null` si está vacía.

```hcl
output "dlq_arn" {
  value = one(aws_sqs_queue.dlq[*].arn)
}
```

**Paso 5: prueba ambas ramas.**

```bash
terraform init && terraform apply
terraform plan -var="crear_dlq=false"   # destruye la DLQ y quita la redrive_policy
terraform plan -var="entorno=prod"      # cambia la retención a 14 días
```

**Resultado esperado:** con `crear_dlq=false`, el output `dlq_arn` es `null` y no hay errores al acceder a `dlq[0]`, porque esa rama de la condición no se evalúa.

</details>

### 19. Bloques `dynamic`

En `ej19/`, crea un security group cuyas reglas de entrada se generen a partir de una lista de objetos `{ puerto, cidr, descripcion }`, usando un bloque `dynamic "ingress"` con un `iterator` con nombre propio.

Después reescribe las reglas con el recurso independiente `aws_vpc_security_group_ingress_rule` y `for_each`, y compara los dos enfoques.

**Documentación oficial:** [Bloques `dynamic`](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks) · [`aws_security_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) · [`aws_vpc_security_group_ingress_rule`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_security_group_ingress_rule)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: define las reglas como datos.**

```hcl
variable "reglas" {
  type = list(object({
    puerto      = number
    cidr        = string
    descripcion = string
  }))
  default = [
    { puerto = 80, cidr = "0.0.0.0/0", descripcion = "HTTP" },
    { puerto = 443, cidr = "0.0.0.0/0", descripcion = "HTTPS" },
    { puerto = 22, cidr = "10.0.0.0/8", descripcion = "SSH interno" },
  ]
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}
```

**Paso 2: genera los bloques anidados con `dynamic`.** El `iterator` da nombre a la variable de iteración; sin él se llamaría como el bloque (`ingress`).

```hcl
resource "aws_security_group" "web" {
  name   = "tf-curso-web"
  vpc_id = aws_vpc.main.id

  dynamic "ingress" {
    for_each = var.reglas
    iterator = regla
    content {
      description = regla.value.descripcion
      from_port   = regla.value.puerto
      to_port     = regla.value.puerto
      protocol    = "tcp"
      cidr_blocks = [regla.value.cidr]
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

**Paso 3: aplica y revisa las reglas.**

```bash
terraform init && terraform apply
terraform state show aws_security_group.web
```

**Paso 4: versión alternativa con recursos independientes.** Sustituye los bloques `ingress` y `egress` por recursos propios (y elimínalos del security group):

```hcl
resource "aws_vpc_security_group_ingress_rule" "reglas" {
  for_each = { for r in var.reglas : r.descripcion => r }

  security_group_id = aws_security_group.web.id
  description       = each.value.descripcion
  cidr_ipv4         = each.value.cidr
  from_port         = each.value.puerto
  to_port           = each.value.puerto
  ip_protocol       = "tcp"
}
```

**Resultado esperado:** con `dynamic` todas las reglas viven dentro de un solo recurso. Con recursos independientes, cada regla tiene su propia dirección en el state y se puede añadir o quitar sin tocar las demás, que es lo que hoy recomienda el provider de AWS. `dynamic` sigue siendo útil para bloques anidados que no tienen recurso propio; úsalo con moderación, porque reduce la legibilidad.

</details>

### 20. Dependencias explícitas con `depends_on`

En `ej20/`, configura un bucket S3 para que envíe una notificación a una cola SQS cada vez que se sube un objeto. La cola necesita una política que permita a S3 enviarle mensajes.

El recurso de la notificación no referencia a la política, así que Terraform no sabe que debe esperar por ella. Resuélvelo con `depends_on` y comprueba el funcionamiento subiendo un archivo.

**Documentación oficial:** [Meta-argumento `depends_on`](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on) · [`aws_s3_bucket_notification`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_notification) · [`aws_sqs_queue_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue_policy)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el bucket y la cola.**

```hcl
resource "aws_s3_bucket" "datos" {
  bucket_prefix = "tf-curso-datos-"
  force_destroy = true
}

resource "aws_sqs_queue" "eventos" {
  name = "tf-curso-eventos-s3"
}
```

**Paso 2: permite que S3 escriba en la cola.**

```hcl
resource "aws_sqs_queue_policy" "permitir_s3" {
  queue_url = aws_sqs_queue.eventos.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "s3.amazonaws.com" }
      Action    = "sqs:SendMessage"
      Resource  = aws_sqs_queue.eventos.arn
      Condition = {
        ArnEquals = { "aws:SourceArn" = aws_s3_bucket.datos.arn }
      }
    }]
  })
}
```

**Paso 3: crea la notificación con `depends_on`.** La notificación solo referencia el bucket y la cola. Sin `depends_on`, Terraform podría crearla en paralelo con la política, y AWS respondería con *"Unable to validate the following destination configurations"*.

```hcl
resource "aws_s3_bucket_notification" "aviso" {
  bucket = aws_s3_bucket.datos.id

  queue {
    queue_arn = aws_sqs_queue.eventos.arn
    events    = ["s3:ObjectCreated:*"]
  }

  depends_on = [aws_sqs_queue_policy.permitir_s3]
}

output "bucket" {
  value = aws_s3_bucket.datos.id
}

output "url_cola" {
  value = aws_sqs_queue.eventos.url
}
```

**Paso 4: aplica y prueba.**

```bash
terraform init && terraform apply
echo "hola" > prueba.txt
aws s3 cp prueba.txt "s3://$(terraform output -raw bucket)/"
aws sqs receive-message --queue-url "$(terraform output -raw url_cola)"
```

**Resultado esperado:** recibes un mensaje con el evento `ObjectCreated:Put`. Usa `depends_on` solo cuando exista una dependencia real que Terraform no puede deducir de las referencias.

</details>

### 21. `lifecycle`: `prevent_destroy`, `ignore_changes` y `create_before_destroy`

En `ej21/`, prueba las tres opciones principales del bloque `lifecycle`:

1. Una tabla DynamoDB con `prevent_destroy`. Intenta destruirla.
2. Una cola SQS con `ignore_changes` sobre las etiquetas. Añádele una etiqueta desde la AWS CLI y comprueba que Terraform no la revierte.
3. Un security group con `create_before_destroy`. Cambia su descripción (lo que obliga a reemplazarlo) y observa el orden de las operaciones.

**Documentación oficial:** [Meta-argumento `lifecycle`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) · [Destruir un recurso](https://developer.hashicorp.com/terraform/language/resources/destroy)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: protege un recurso contra el borrado.**

```hcl
resource "aws_dynamodb_table" "critica" {
  name         = "tf-curso-critica"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "Id"

  attribute {
    name = "Id"
    type = "S"
  }

  lifecycle {
    prevent_destroy = true
  }
}
```

**Paso 2: ignora los cambios hechos fuera de Terraform.**

```hcl
resource "aws_sqs_queue" "cola" {
  name = "tf-curso-lifecycle"
  tags = { Entorno = "dev" }

  lifecycle {
    ignore_changes = [tags]
  }
}
```

**Paso 3: crea el reemplazo antes de destruir el original.** Con `name_prefix`, el nuevo security group puede convivir con el antiguo durante el reemplazo.

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_security_group" "app" {
  name_prefix = "tf-curso-app-"
  description = "Version 1"
  vpc_id      = aws_vpc.main.id

  lifecycle {
    create_before_destroy = true
  }
}
```

**Paso 4: prueba cada opción.**

```bash
terraform init && terraform apply

# 1. prevent_destroy
terraform destroy
# Error: Instance cannot be destroyed ... lifecycle.prevent_destroy set

# 2. ignore_changes
aws sqs tag-queue --queue-url "$(aws sqs get-queue-url --queue-name tf-curso-lifecycle --query QueueUrl --output text)" --tags Responsable=manual
terraform plan   # No changes

# 3. create_before_destroy: cambia description a "Version 2"
terraform apply  # el plan muestra "+/- create replacement and then destroy"
```

**Paso 5: limpieza.** Para destruir la tabla, quita antes `prevent_destroy` (o ponlo a `false`) y ejecuta `terraform destroy`.

**Resultado esperado:** `prevent_destroy` bloquea cualquier plan que destruya el recurso, incluidos los reemplazos. `ignore_changes` evita conflictos con cambios que hacen otros procesos. `create_before_destroy` reduce la interrupción del servicio en los reemplazos.

</details>

### 22. Plantillas con `templatefile()`

En `ej22/`, genera un archivo de configuración YAML a partir de una plantilla `.tftpl` que recorra una lista de servicios con una directiva `%{ for }`. Súbelo a un bucket S3 con `aws_s3_object`.

Después genera el mismo contenido con `yamlencode()` y compara los dos enfoques.

**Documentación oficial:** [`templatefile`](https://developer.hashicorp.com/terraform/language/functions/templatefile) · [Strings y directivas de plantilla](https://developer.hashicorp.com/terraform/language/expressions/strings) · [`yamlencode`](https://developer.hashicorp.com/terraform/language/functions/yamlencode) · [`aws_s3_object`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_object)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la plantilla `templates/config.yaml.tftpl`.** El `~` elimina el salto de línea que sigue a la directiva.

```yaml
entorno: ${entorno}
servicios:
%{ for s in servicios ~}
  - nombre: ${s.nombre}
    puerto: ${s.puerto}
%{ endfor ~}
```

**Paso 2: declara los datos.**

```hcl
variable "entorno" {
  type    = string
  default = "dev"
}

variable "servicios" {
  type = list(object({
    nombre = string
    puerto = number
  }))
  default = [
    { nombre = "api", puerto = 8080 },
    { nombre = "web", puerto = 80 },
  ]
}
```

**Paso 3: renderiza la plantilla y súbela.** `path.module` es la ruta de la carpeta del código.

```hcl
resource "aws_s3_bucket" "config" {
  bucket_prefix = "tf-curso-config-"
  force_destroy = true
}

resource "aws_s3_object" "config" {
  bucket       = aws_s3_bucket.config.id
  key          = "config/${var.entorno}.yaml"
  content_type = "application/yaml"
  content = templatefile("${path.module}/templates/config.yaml.tftpl", {
    entorno   = var.entorno
    servicios = var.servicios
  })
}

output "config_renderizada" {
  value = aws_s3_object.config.content
}
```

**Paso 4: aplica y revisa el resultado.**

```bash
terraform init && terraform apply
terraform output -raw config_renderizada
```

**Paso 5: compara con `yamlencode`.** Para generar YAML o JSON completos, las funciones de codificación garantizan una sintaxis válida.

```hcl
content = yamlencode({
  entorno   = var.entorno
  servicios = var.servicios
})
```

**Resultado esperado:** ves el YAML con los dos servicios. Usa `templatefile` para archivos de texto libre (scripts de `user_data`, configuraciones de nginx…) y `jsonencode`/`yamlencode` para datos estructurados.

</details>

### 23. Políticas IAM con el data source `aws_iam_policy_document`

En `ej23/`, crea un rol IAM para EC2 con permisos de lectura sobre un bucket S3. Escribe tanto la política de confianza como la de permisos con `data "aws_iam_policy_document"` en lugar de `jsonencode`.

Añade un `statement` de escritura que solo exista cuando `var.permitir_escritura` sea `true`.

**Documentación oficial:** [`aws_iam_policy_document`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) · [Bloques `dynamic`](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks) · [`aws_iam_role`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el bucket y la variable.**

```hcl
variable "permitir_escritura" {
  type    = bool
  default = false
}

resource "aws_s3_bucket" "datos" {
  bucket_prefix = "tf-curso-datos-"
  force_destroy = true
}
```

**Paso 2: escribe la política de confianza.** Define quién puede asumir el rol.

```hcl
data "aws_iam_policy_document" "confianza" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}
```

**Paso 3: escribe la política de permisos** con un `statement` condicional mediante `dynamic`.

```hcl
data "aws_iam_policy_document" "acceso_s3" {
  statement {
    sid       = "ListarBucket"
    actions   = ["s3:ListBucket"]
    resources = [aws_s3_bucket.datos.arn]
  }

  statement {
    sid       = "LeerObjetos"
    actions   = ["s3:GetObject"]
    resources = ["${aws_s3_bucket.datos.arn}/*"]
  }

  dynamic "statement" {
    for_each = var.permitir_escritura ? [1] : []
    content {
      sid       = "EscribirObjetos"
      actions   = ["s3:PutObject"]
      resources = ["${aws_s3_bucket.datos.arn}/*"]
    }
  }
}
```

**Paso 4: crea el rol con el atributo `.json`.**

```hcl
resource "aws_iam_role" "app" {
  name               = "tf-curso-app"
  assume_role_policy = data.aws_iam_policy_document.confianza.json
}

resource "aws_iam_role_policy" "acceso_s3" {
  name   = "acceso-s3"
  role   = aws_iam_role.app.id
  policy = data.aws_iam_policy_document.acceso_s3.json
}

output "politica" {
  value = data.aws_iam_policy_document.acceso_s3.json
}
```

**Paso 5: aplica y activa la escritura.**

```bash
terraform init && terraform apply
terraform apply -var="permitir_escritura=true"
```

**Resultado esperado:** el output muestra la política en JSON, con o sin el `statement` de escritura. El data source valida la estructura y permite combinar políticas con `source_policy_documents` y `override_policy_documents`.

</details>

### 24. Varios providers con `alias` (multi-región)

En `ej24/`, configura dos providers de AWS: el predeterminado en `us-east-1` y otro con alias `irlanda` en `eu-west-1`. Crea un bucket en cada región, y usa un data source con el provider alternativo para mostrar su región.

Explica cómo se pasaría el provider alternativo a un módulo.

**Documentación oficial:** [Bloque `provider`: alias](https://developer.hashicorp.com/terraform/language/block/provider) · [Meta-argumento `provider`](https://developer.hashicorp.com/terraform/language/meta-arguments/provider) · [Meta-argumento `providers`](https://developer.hashicorp.com/terraform/language/meta-arguments/providers)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara los dos providers** en `providers.tf`.

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "irlanda"
  region = "eu-west-1"
}
```

**Paso 2: elige el provider en cada recurso.** Sin el meta-argumento `provider`, se usa el predeterminado (el que no tiene alias).

```hcl
resource "aws_s3_bucket" "us" {
  bucket_prefix = "tf-curso-us-"
}

resource "aws_s3_bucket" "eu" {
  provider      = aws.irlanda
  bucket_prefix = "tf-curso-eu-"
}

data "aws_region" "eu" {
  provider = aws.irlanda
}

output "region_eu" {
  value = data.aws_region.eu.region
}

output "bucket_eu" {
  value = aws_s3_bucket.eu.id
}
```

**Paso 3: aplica y comprueba.**

```bash
terraform init && terraform apply
aws s3api get-bucket-location --bucket "$(terraform output -raw bucket_eu)"
# { "LocationConstraint": "eu-west-1" }
```

**Paso 4: pasa un provider a un módulo** con el meta-argumento `providers`.

```hcl
module "replica" {
  source = "./modules/bucket"
  providers = {
    aws = aws.irlanda
  }
}
```

**Resultado esperado:** hay un bucket en cada región, y el output muestra `eu-west-1`. Con el provider de AWS 6.x, muchos recursos aceptan además el argumento `region` para casos sencillos, sin necesidad de alias.

</details>

### 25. Inspeccionar el state y detectar drift

En `ej25/`, crea una cola SQS con la etiqueta `Entorno = "dev"`. Después:

1. Lista e inspecciona el state con `terraform state list`, `terraform state show` y `terraform show`.
2. Simula un cambio manual (*drift*) cambiando la etiqueta desde la AWS CLI.
3. Detéctalo con un plan `-refresh-only` y decide si aceptarlo en el state o revertirlo.

**Documentación oficial:** [State](https://developer.hashicorp.com/terraform/language/state) · [`terraform state list`](https://developer.hashicorp.com/terraform/cli/commands/state/list) · [`terraform state show`](https://developer.hashicorp.com/terraform/cli/commands/state/show) · [`terraform plan`: modo refresh-only](https://developer.hashicorp.com/terraform/cli/commands/plan)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el recurso.**

```hcl
resource "aws_sqs_queue" "cola" {
  name = "tf-curso-drift"
  tags = { Entorno = "dev" }
}

output "url" {
  value = aws_sqs_queue.cola.url
}
```

```bash
terraform init && terraform apply
```

**Paso 2: inspecciona el state.**

```bash
terraform state list                      # direcciones de todos los recursos
terraform state show aws_sqs_queue.cola   # atributos de un recurso
terraform show                            # todo el state, legible
terraform show -json | jq '.values.root_module.resources[0].values.tags'
```

**Paso 3: provoca un drift.**

```bash
aws sqs tag-queue --queue-url "$(terraform output -raw url)" --tags Entorno=manual
```

**Paso 4: detecta el drift.** `-refresh-only` compara el state con la realidad sin proponer cambios en la infraestructura.

```bash
terraform plan -refresh-only
# Note: Objects have changed outside of Terraform
#   ~ tags = { "Entorno" = "dev" -> "manual" }
```

**Paso 5: decide qué hacer.**

```bash
terraform plan    # propone devolver la etiqueta a "dev"
terraform apply   # revierte el cambio manual
```

Con `terraform apply -refresh-only` aceptarías el valor real en el state. Pero como el código sigue diciendo `dev`, el siguiente plan volvería a proponer el cambio: para aceptar un drift de forma permanente, hay que actualizar también el código.

**Resultado esperado:** entiendes que el state es la memoria de Terraform y que el plan compara tres cosas: el código, el state y la infraestructura real.

</details>

---

## Nivel Avanzado

### 26. Backend remoto en S3 con bloqueo

Prepara un backend remoto en dos proyectos separados:

1. `ej26/bootstrap/`: crea el bucket que guardará los states, con versionado, cifrado, bloqueo de acceso público y `prevent_destroy`.
2. `ej26/app/`: un proyecto con una cola SQS que guarda su state en ese bucket, con bloqueo nativo de S3 (`use_lockfile`).

Comprueba que el bloqueo impide que dos personas modifiquen el state a la vez.

**Documentación oficial:** [Configurar un backend](https://developer.hashicorp.com/terraform/language/backend) · [Backend `s3`](https://developer.hashicorp.com/terraform/language/backend/s3) · [Bloqueo del state](https://developer.hashicorp.com/terraform/language/state/locking) · [State en backends remotos](https://developer.hashicorp.com/terraform/language/state/backends)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el bucket del state** en `bootstrap/main.tf`. Este proyecto usa state local, porque el bucket aún no existe.

```hcl
resource "aws_s3_bucket" "estado" {
  bucket_prefix = "tf-curso-estado-"

  lifecycle {
    prevent_destroy = true
  }
}

resource "aws_s3_bucket_versioning" "estado" {
  bucket = aws_s3_bucket.estado.id
  versioning_configuration {
    status = "Enabled" # permite recuperar versiones anteriores del state
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "estado" {
  bucket = aws_s3_bucket.estado.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "estado" {
  bucket                  = aws_s3_bucket.estado.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

output "bucket_estado" {
  value = aws_s3_bucket.estado.id
}
```

```bash
cd ej26/bootstrap
terraform init && terraform apply
terraform output -raw bucket_estado   # apunta el nombre
```

**Paso 2: configura el backend** en `app/backend.tf`. Sustituye el nombre del bucket por el tuyo.

```hcl
terraform {
  backend "s3" {
    bucket       = "tf-curso-estado-XXXXXXXX"
    key          = "ej26/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true # bloqueo nativo de S3, sin DynamoDB
  }
}
```

**Paso 3: crea un recurso** en `app/main.tf`, inicializa y aplica.

```hcl
resource "aws_sqs_queue" "cola" {
  name = "tf-curso-remoto"
}
```

```bash
cd ../app
terraform init && terraform apply
aws s3 ls s3://tf-curso-estado-XXXXXXXX --recursive
# ej26/terraform.tfstate
```

**Paso 4: prueba el bloqueo.** En una terminal ejecuta `terraform apply` y **no** respondas a la confirmación. En otra terminal, desde la misma carpeta:

```bash
terraform plan
# Error: Error acquiring the state lock
```

Mientras dura el bloqueo, existe el objeto `ej26/terraform.tfstate.tflock` en el bucket.

**Resultado esperado:** el state ya no está en tu equipo, sino en S3, versionado y protegido contra modificaciones simultáneas. El bucket de bootstrap no se destruye: lo reutilizarás en los siguientes ejercicios.

</details>

### 27. Migrar el state y configuración parcial del backend

Toma el proyecto del ejercicio 6 (state local) y migra su state al bucket del ejercicio 26 sin perder recursos.

Usa **configuración parcial**: deja el bloque `backend "s3" {}` vacío en el código y pasa los valores desde un archivo `backend-dev.hcl`. Explica la diferencia entre `-migrate-state` y `-reconfigure`.

**Documentación oficial:** [Configurar un backend: configuración parcial](https://developer.hashicorp.com/terraform/language/backend) · [`terraform init`](https://developer.hashicorp.com/terraform/cli/commands/init) · [Backend `s3`](https://developer.hashicorp.com/terraform/language/backend/s3)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: comprueba el estado inicial.**

```bash
cd ej06
terraform state list   # aws_sqs_queue.cola
```

**Paso 2: declara un backend vacío** en `backend.tf`.

```hcl
terraform {
  backend "s3" {}
}
```

**Paso 3: crea el archivo de configuración parcial** `backend-dev.hcl`. Así el mismo código puede usar backends distintos por entorno.

```hcl
bucket       = "tf-curso-estado-XXXXXXXX"
key          = "ej06/dev/terraform.tfstate"
region       = "us-east-1"
encrypt      = true
use_lockfile = true
```

**Paso 4: migra el state.** Terraform detecta el cambio de backend y pregunta si copiar el state existente: responde `yes`.

```bash
terraform init -backend-config=backend-dev.hcl -migrate-state
```

**Paso 5: verifica la migración.**

```bash
terraform state list   # sigue apareciendo aws_sqs_queue.cola
terraform plan         # No changes
aws s3 ls s3://tf-curso-estado-XXXXXXXX/ej06/dev/
```

Cuando lo hayas comprobado, puedes borrar los archivos `terraform.tfstate*` locales.

**Resultado esperado:** los recursos no cambian y el state vive ahora en S3.

- `-migrate-state` copia el state del backend anterior al nuevo.
- `-reconfigure` ignora el backend anterior y empieza con el nuevo, sin copiar nada. Úsalo con cuidado.

</details>

### 28. Tu primer módulo local

En `ej28/`, crea el módulo `modules/cola-sqs` con la estructura estándar:

- `variables.tf`: `nombre` (con validación), `retencion`, `con_dlq` y `tags`.
- `main.tf`: una cola principal y, opcionalmente, su DLQ.
- `outputs.tf`: `url`, `arn` y `dlq_arn`.
- `versions.tf`: el provider que necesita, sin configurarlo.

Llama al módulo dos veces desde la raíz: una cola `pedidos` con DLQ y una cola `emails` sin ella.

**Documentación oficial:** [Desarrollar módulos](https://developer.hashicorp.com/terraform/language/modules/develop) · [Estructura estándar de un módulo](https://developer.hashicorp.com/terraform/language/modules/develop/structure) · [Bloque `module`](https://developer.hashicorp.com/terraform/language/block/module) · [Usar módulos](https://developer.hashicorp.com/terraform/language/modules/configuration)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: define la interfaz** en `modules/cola-sqs/variables.tf`.

```hcl
variable "nombre" {
  type        = string
  description = "Nombre de la cola"

  validation {
    condition     = can(regex("^[a-z0-9-]{1,76}$", var.nombre))
    error_message = "Usa minúsculas, números y guiones (máximo 76 caracteres)."
  }
}

variable "retencion" {
  type        = number
  description = "Retención de mensajes en segundos"
  default     = 345600
}

variable "con_dlq" {
  type        = bool
  description = "Si es true, crea una dead-letter queue"
  default     = false
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

**Paso 2: escribe los recursos** en `modules/cola-sqs/main.tf`. Por convención, el recurso principal de un módulo se llama `this`.

```hcl
resource "aws_sqs_queue" "dlq" {
  count = var.con_dlq ? 1 : 0
  name  = "${var.nombre}-dlq"
  tags  = var.tags
}

resource "aws_sqs_queue" "this" {
  name                      = var.nombre
  message_retention_seconds = var.retencion
  tags                      = var.tags

  redrive_policy = var.con_dlq ? jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dlq[0].arn
    maxReceiveCount     = 3
  }) : null
}
```

**Paso 3: expón los outputs y los requisitos.** Un módulo declara qué provider necesita, pero no lo configura: eso lo hace siempre el proyecto que lo llama.

`modules/cola-sqs/outputs.tf`:

```hcl
output "url" {
  value = aws_sqs_queue.this.url
}

output "arn" {
  value = aws_sqs_queue.this.arn
}

output "dlq_arn" {
  value = one(aws_sqs_queue.dlq[*].arn)
}
```

`modules/cola-sqs/versions.tf`:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 6.0"
    }
  }
}
```

**Paso 4: llama al módulo** desde `main.tf` en la raíz.

```hcl
module "pedidos" {
  source  = "./modules/cola-sqs"
  nombre  = "tf-curso-pedidos"
  con_dlq = true
}

module "emails" {
  source    = "./modules/cola-sqs"
  nombre    = "tf-curso-emails"
  retencion = 86400
}

output "url_pedidos" {
  value = module.pedidos.url
}
```

**Paso 5: inicializa y aplica.** `init` es necesario cada vez que añades un módulo.

```bash
terraform init && terraform apply
terraform state list
# module.emails.aws_sqs_queue.this
# module.pedidos.aws_sqs_queue.dlq[0]
# module.pedidos.aws_sqs_queue.this
```

**Resultado esperado:** se crean tres colas con un solo bloque de lógica. Reutilizarás este módulo en los ejercicios 33, 39, 40 y 49.

</details>

### 29. Composición de módulos y `for_each` en módulos

En `ej29/`, implementa un patrón *fan-out*: un topic SNS que reparte cada mensaje entre varias colas SQS.

- Crea un módulo `modules/cola-suscrita` que reciba `nombre` y `topic_arn`, y cree una cola, su política y la suscripción al topic.
- En la raíz, crea el topic y llama al módulo **con `for_each`** para tres consumidores: `facturacion`, `logistica` y `notificaciones`.

Publica un mensaje y comprueba que llega a las tres colas.

**Documentación oficial:** [Meta-argumento `for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) · [Composición de módulos](https://developer.hashicorp.com/terraform/language/modules/develop/composition) · [`aws_sns_topic_subscription`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_subscription)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el módulo** `modules/cola-suscrita/main.tf`. El módulo recibe el topic como dependencia en lugar de crearlo: eso es composición.

```hcl
variable "nombre" {
  type = string
}

variable "topic_arn" {
  type        = string
  description = "ARN del topic SNS al que se suscribe la cola"
}

resource "aws_sqs_queue" "this" {
  name = var.nombre
}

resource "aws_sqs_queue_policy" "this" {
  queue_url = aws_sqs_queue.this.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "sns.amazonaws.com" }
      Action    = "sqs:SendMessage"
      Resource  = aws_sqs_queue.this.arn
      Condition = { ArnEquals = { "aws:SourceArn" = var.topic_arn } }
    }]
  })
}

resource "aws_sns_topic_subscription" "this" {
  topic_arn            = var.topic_arn
  protocol             = "sqs"
  endpoint             = aws_sqs_queue.this.arn
  raw_message_delivery = true
}

output "url" {
  value = aws_sqs_queue.this.url
}
```

**Paso 2: compón en la raíz.** Con `for_each` en un módulo, cada instancia es `module.consumidores["<clave>"]`.

```hcl
resource "aws_sns_topic" "pedidos" {
  name = "tf-curso-pedidos"
}

module "consumidores" {
  source   = "./modules/cola-suscrita"
  for_each = toset(["facturacion", "logistica", "notificaciones"])

  nombre    = "tf-curso-${each.key}"
  topic_arn = aws_sns_topic.pedidos.arn
}

output "topic_arn" {
  value = aws_sns_topic.pedidos.arn
}

output "urls" {
  value = { for k, m in module.consumidores : k => m.url }
}
```

**Paso 3: aplica y prueba.**

```bash
terraform init && terraform apply
aws sns publish --topic-arn "$(terraform output -raw topic_arn)" --message "Pedido 1001"
terraform output -json urls | jq -r '.[]' | while read url; do
  aws sqs receive-message --queue-url "$url" --query 'Messages[0].Body'
done
```

**Resultado esperado:** las tres colas reciben `"Pedido 1001"`. Añadir un consumidor nuevo es añadir una palabra al set.

</details>

### 30. Módulos del Terraform Registry

En `ej30/`, crea una VPC con el módulo oficial `terraform-aws-modules/vpc/aws`, fijando la versión con `~> 6.0`. Debe tener 2 zonas de disponibilidad, 2 subredes públicas, 2 privadas y **sin NAT Gateway** (para que no tenga coste).

Revisa dónde descarga Terraform el módulo y consulta sus entradas y salidas en el Registry.

**Documentación oficial:** [Usar módulos](https://developer.hashicorp.com/terraform/language/modules/configuration) · [Restricciones de versión](https://developer.hashicorp.com/terraform/language/expressions/version-constraints) · [Módulo `vpc` en el Registry](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest) · [`slice`](https://developer.hashicorp.com/terraform/language/functions/slice)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: llama al módulo del Registry.** El argumento `version` solo existe para módulos del Registry.

```hcl
data "aws_availability_zones" "disponibles" {
  state = "available"
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name = "tf-curso-vpc"
  cidr = "10.0.0.0/16"
  azs  = slice(data.aws_availability_zones.disponibles.names, 0, 2)

  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.11.0/24", "10.0.12.0/24"]

  enable_nat_gateway = false
}
```

**Paso 2: expón sus outputs.** Los nombres de los outputs están en la pestaña *Outputs* del Registry.

```hcl
output "vpc_id" {
  value = module.vpc.vpc_id
}

output "subredes_privadas" {
  value = module.vpc.private_subnets
}
```

**Paso 3: inicializa y revisa la descarga.**

```bash
terraform init
ls .terraform/modules/
cat .terraform/modules/modules.json
```

**Paso 4: aplica y cuenta los recursos.**

```bash
terraform apply
terraform state list | grep module.vpc | wc -l
```

**Resultado esperado:** con unas 15 líneas de código obtienes una VPC completa (subredes, tablas de rutas, Internet Gateway…). `~> 6.0` acepta cualquier 6.x pero no la 7.0. En producción, muchos equipos fijan la versión exacta y la actualizan de forma deliberada.

</details>

### 31. Compartir datos entre proyectos con `terraform_remote_state`

Crea dos proyectos que guardan su state en el bucket del ejercicio 26:

- `ej31/red/`: crea una VPC y expone su ID y su CIDR como outputs.
- `ej31/app/`: lee esos outputs con `data "terraform_remote_state"` y crea un security group en esa VPC.

Después reescribe `app/` para encontrar la VPC con un data source `aws_vpc` filtrado por etiquetas, y compara los dos enfoques.

**Documentación oficial:** [Data source `terraform_remote_state`](https://developer.hashicorp.com/terraform/language/state/remote-state-data) · [Remote state](https://developer.hashicorp.com/terraform/language/state/remote) · [Data source `aws_vpc`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/vpc)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el proyecto productor** en `red/`.

```hcl
terraform {
  backend "s3" {
    bucket       = "tf-curso-estado-XXXXXXXX"
    key          = "ej31/red/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true
  }
}

resource "aws_vpc" "main" {
  cidr_block = "10.20.0.0/16"
  tags       = { Name = "tf-curso-red" }
}

output "vpc_id" {
  value = aws_vpc.main.id
}

output "vpc_cidr" {
  value = aws_vpc.main.cidr_block
}
```

```bash
cd ej31/red && terraform init && terraform apply
```

**Paso 2: consume sus outputs** desde `app/`. Solo son accesibles los outputs del proyecto `red`.

```hcl
data "terraform_remote_state" "red" {
  backend = "s3"
  config = {
    bucket = "tf-curso-estado-XXXXXXXX"
    key    = "ej31/red/terraform.tfstate"
    region = "us-east-1"
  }
}

resource "aws_security_group" "app" {
  name   = "tf-curso-app"
  vpc_id = data.terraform_remote_state.red.outputs.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "interno" {
  security_group_id = aws_security_group.app.id
  cidr_ipv4         = data.terraform_remote_state.red.outputs.vpc_cidr
  ip_protocol       = "-1"
}
```

```bash
cd ../app && terraform init && terraform apply
```

**Paso 3: alternativa sin acceso al state.**

```hcl
data "aws_vpc" "red" {
  tags = { Name = "tf-curso-red" }
}
# vpc_id = data.aws_vpc.red.id
```

**Resultado esperado:** el proyecto `app` usa la VPC sin conocer su ID.

- `terraform_remote_state` obliga a dar permiso de **lectura sobre todo el state** del otro proyecto, secretos incluidos.
- Los data sources por etiquetas desacoplan los proyectos y solo necesitan permisos de lectura sobre AWS, por eso suelen ser preferibles.

**Limpieza:** destruye primero `app/` y después `red/`.

</details>

### 32. Importar recursos existentes con el bloque `import`

Crea una cola SQS **a mano** con la AWS CLI, como si la hubiera creado otro equipo. Después pon esa cola bajo la gestión de Terraform:

1. Declara un bloque `import`.
2. Genera automáticamente la configuración con `-generate-config-out`.
3. Limpia el código generado y aplica la importación.

**Documentación oficial:** [Importar recursos](https://developer.hashicorp.com/terraform/language/import) · [Importar un recurso](https://developer.hashicorp.com/terraform/language/import/single-resource) · [Generar configuración](https://developer.hashicorp.com/terraform/language/import/generating-configuration) · [Bloque `import`](https://developer.hashicorp.com/terraform/language/block/import)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el recurso fuera de Terraform.**

```bash
aws sqs create-queue --queue-name tf-curso-importada --attributes MessageRetentionPeriod=86400
aws sqs get-queue-url --queue-name tf-curso-importada --query QueueUrl --output text
# https://sqs.us-east-1.amazonaws.com/123456789012/tf-curso-importada
```

**Paso 2: declara la importación** en `import.tf`. El formato del `id` depende del recurso y se indica al final de su página en el Registry. Para SQS es la URL de la cola.

```hcl
import {
  to = aws_sqs_queue.importada
  id = "https://sqs.us-east-1.amazonaws.com/123456789012/tf-curso-importada"
}
```

**Paso 3: genera la configuración.**

```bash
terraform init
terraform plan -generate-config-out=generado.tf
# Plan: 1 to import, 0 to add, 0 to change, 0 to destroy.
```

**Paso 4: limpia el código generado.** `generado.tf` incluye todos los atributos, muchos con valores por defecto. Muévelo a `main.tf` y quédate con lo esencial:

```hcl
resource "aws_sqs_queue" "importada" {
  name                      = "tf-curso-importada"
  message_retention_seconds = 86400
}
```

**Paso 5: aplica la importación.**

```bash
terraform plan    # debe seguir mostrando solo "1 to import"
terraform apply
terraform state list   # aws_sqs_queue.importada
```

Tras aplicar, puedes borrar el bloque `import`: ya no tiene efecto.

**Resultado esperado:** la cola existe en el state sin haberse recreado. A diferencia del comando antiguo `terraform import`, el bloque `import` se revisa en el plan, se puede aprobar en una Pull Request y admite `for_each` para importar en bloque.

</details>

### 33. Refactorizar sin destruir: el bloque `moved`

En `ej33/`, crea dos colas con `count` (`aws_sqs_queue.q[0]` y `q[1]`). Después refactoriza el código **sin destruir ni recrear nada**:

1. Cambia el nombre lógico a `aws_sqs_queue.colas` y pasa de `count` a `for_each` con las claves `pedidos` y `envios`.
2. *(Opcional)* Mueve la cola `pedidos` dentro del módulo `cola-sqs` del ejercicio 28.

**Documentación oficial:** [Bloque `moved`](https://developer.hashicorp.com/terraform/language/block/moved) · [Refactorizar módulos](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring) · [Refactorizar el state](https://developer.hashicorp.com/terraform/language/state/refactor)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: parte de esta versión** y aplícala.

```hcl
resource "aws_sqs_queue" "q" {
  count = 2
  name  = "tf-curso-mov-${count.index}"
}
```

```bash
terraform init && terraform apply
```

**Paso 2: refactoriza el código.** El mapa conserva los nombres reales de las colas, así que AWS no ve ningún cambio.

```hcl
resource "aws_sqs_queue" "colas" {
  for_each = {
    pedidos = "tf-curso-mov-0"
    envios  = "tf-curso-mov-1"
  }
  name = each.value
}
```

**Paso 3: indica a Terraform dónde ha ido cada instancia.**

```hcl
moved {
  from = aws_sqs_queue.q[0]
  to   = aws_sqs_queue.colas["pedidos"]
}

moved {
  from = aws_sqs_queue.q[1]
  to   = aws_sqs_queue.colas["envios"]
}
```

**Paso 4: comprueba el plan.** Sin los bloques `moved`, el plan destruiría dos colas y crearía otras dos.

```bash
terraform plan
# aws_sqs_queue.q[0] has moved to aws_sqs_queue.colas["pedidos"]
# Plan: 0 to add, 0 to change, 0 to destroy.
terraform apply
```

**Paso 5 (opcional): mueve el recurso a un módulo.** Copia `modules/cola-sqs` del ejercicio 28, quita `pedidos` del mapa y añade:

```hcl
module "pedidos" {
  source = "./modules/cola-sqs"
  nombre = "tf-curso-mov-0"
}

moved {
  from = aws_sqs_queue.colas["pedidos"]
  to   = module.pedidos.aws_sqs_queue.this
}
```

Ejecuta `terraform init` (hay un módulo nuevo) y `terraform plan`: el recurso se mueve, sin reemplazos.

**Resultado esperado:** puedes reorganizar el código libremente sin tocar la infraestructura. Mantén los bloques `moved` un tiempo en el código, sobre todo en módulos compartidos, para que los usuarios que actualicen tarde también migren sin problemas.

</details>

### 34. Dejar de gestionar un recurso sin destruirlo: el bloque `removed`

En `ej34/`, crea una cola llamada `tf-curso-legado`. Después haz que Terraform **deje de gestionarla sin borrarla de AWS**, por ejemplo porque otro equipo pasa a hacerse cargo de ella. Usa el bloque `removed` y compáralo con `terraform state rm`.

**Documentación oficial:** [Bloque `removed`](https://developer.hashicorp.com/terraform/language/block/removed) · [Eliminar un recurso del state](https://developer.hashicorp.com/terraform/language/state/remove) · [`terraform state rm`](https://developer.hashicorp.com/terraform/cli/commands/state/rm)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el recurso.**

```hcl
resource "aws_sqs_queue" "legado" {
  name = "tf-curso-legado"
}
```

```bash
terraform init && terraform apply
```

**Paso 2: sustituye el bloque `resource` por un bloque `removed`.** Con `destroy = false`, Terraform lo borra del state pero no de AWS.

```hcl
removed {
  from = aws_sqs_queue.legado

  lifecycle {
    destroy = false
  }
}
```

**Paso 3: revisa el plan y aplica.**

```bash
terraform plan
# aws_sqs_queue.legado will no longer be managed by Terraform
# Plan: 0 to add, 0 to change, 0 to destroy, 1 to forget.
terraform apply
```

**Paso 4: comprueba que la cola sigue existiendo.**

```bash
terraform state list                                   # vacío
aws sqs get-queue-url --queue-name tf-curso-legado     # la cola existe
```

**Paso 5: limpieza manual.** Terraform ya no la gestiona, así que hay que borrarla a mano:

```bash
aws sqs delete-queue --queue-url "$(aws sqs get-queue-url --queue-name tf-curso-legado --query QueueUrl --output text)"
```

**Resultado esperado:** `terraform state rm aws_sqs_queue.legado` consigue lo mismo, pero se ejecuta directamente sobre el state, sin plan ni revisión. El bloque `removed` deja el cambio en el código y se puede revisar en una Pull Request como cualquier otro.

</details>

### 35. Forzar la recreación con `-replace` y planes con `-target`

En `ej35/`, crea dos parámetros SSM, `a` y `b`. Después:

1. Fuerza la recreación de `a` sin cambiar el código.
2. Planifica y aplica solo los cambios de `b` con `-target`.

Explica por qué `terraform taint` ya no se recomienda y en qué casos está justificado usar `-target`.

**Documentación oficial:** [`terraform plan`: opciones `-replace` y `-target`](https://developer.hashicorp.com/terraform/cli/commands/plan) · [Forzar la recreación](https://developer.hashicorp.com/terraform/cli/state/taint) · [`terraform taint`](https://developer.hashicorp.com/terraform/cli/commands/taint)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea los recursos.**

```hcl
resource "aws_ssm_parameter" "a" {
  name  = "/tf-curso/replace/a"
  type  = "String"
  value = "valor-a"
}

resource "aws_ssm_parameter" "b" {
  name  = "/tf-curso/replace/b"
  type  = "String"
  value = "valor-b"
}
```

```bash
terraform init && terraform apply
```

**Paso 2: fuerza el reemplazo.** Es útil cuando un recurso está dañado o en mal estado aunque su configuración no haya cambiado.

```bash
terraform plan -replace="aws_ssm_parameter.a"
# -/+ resource "aws_ssm_parameter" "a" ... (replace, as requested)
terraform apply -replace="aws_ssm_parameter.a"
```

**Paso 3: limita el alcance con `-target`.** Cambia el valor de `b` a `"valor-b2"` y ejecuta:

```bash
terraform plan -target="aws_ssm_parameter.b"
# Warning: Resource targeting is in effect
terraform apply -target="aws_ssm_parameter.b"
```

**Resultado esperado:**

- `-replace` sustituye a `terraform taint`. `taint` marca el recurso en el state de inmediato y sin plan; `-replace` muestra el efecto en el plan antes de aplicar.
- `-target` es para situaciones excepcionales, como recuperarse de un error o romper una dependencia circular. Usarlo de forma habitual deja el state desalineado con el código: después ejecuta siempre un `plan` completo.

</details>

### 36. Valores sensibles

En `ej36/`, guarda un token de API en un parámetro SSM de tipo `SecureString`. El token llega por una variable marcada como `sensitive`. Crea también un output con el valor.

Comprueba qué oculta Terraform en el plan y en los outputs, y **qué no oculta**: busca el token dentro del archivo de state.

**Documentación oficial:** [Gestionar datos sensibles](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) · [Bloque `variable`: sensitive](https://developer.hashicorp.com/terraform/language/block/variable) · [Bloque `output`: sensitive](https://developer.hashicorp.com/terraform/language/block/output) · [`sensitive`](https://developer.hashicorp.com/terraform/language/functions/sensitive)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara la variable sensible.**

```hcl
variable "api_token" {
  type      = string
  sensitive = true
}
```

**Paso 2: úsala en un recurso.**

```hcl
resource "aws_ssm_parameter" "token" {
  name  = "/tf-curso/api-token"
  type  = "SecureString" # cifrado con la clave KMS gestionada por AWS
  value = var.api_token
}
```

**Paso 3: crea el output.** Si omites `sensitive = true`, Terraform da un error, porque el valor procede de una variable sensible.

```hcl
output "token" {
  value     = aws_ssm_parameter.token.value
  sensitive = true
}
```

**Paso 4: aplica y observa qué se oculta.** Usa un state local para poder inspeccionarlo.

```bash
export TF_VAR_api_token="mi-token-super-secreto"
terraform init && terraform apply   # el plan muestra value = (sensitive value)
terraform output                    # token = <sensitive>
terraform output -raw token         # muestra el valor: se puede leer a propósito
```

**Paso 5: busca el secreto en el state.**

```bash
grep -c "mi-token-super-secreto" terraform.tfstate
# 1 o más: el valor está en texto plano
unset TF_VAR_api_token
```

**Resultado esperado:** `sensitive` solo oculta el valor en la salida de la CLI; el state lo sigue guardando en claro. Por eso el state debe estar cifrado y con acceso restringido (ejercicio 26). En el ejercicio 41 verás cómo evitar que un secreto llegue al state.

</details>

### 37. Precondiciones y postcondiciones

En `ej37/`, crea una VPC y N subredes, una por zona de disponibilidad. Añade comprobaciones que fallen con un mensaje claro:

- **Postcondición** en el data source de zonas: la región debe tener al menos 2 zonas.
- **Precondición** en las subredes: N no puede superar el número de zonas disponibles.
- **Postcondición** en la VPC: la resolución DNS debe quedar activada.
- **Precondición** en un output.

**Documentación oficial:** [Validar la configuración](https://developer.hashicorp.com/terraform/language/validate) · [Meta-argumento `lifecycle`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) · [`element`](https://developer.hashicorp.com/terraform/language/functions/element)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: comprueba un data source con una postcondición.** `self` hace referencia al propio objeto.

```hcl
variable "num_subredes" {
  type    = number
  default = 2
}

data "aws_availability_zones" "disponibles" {
  state = "available"

  lifecycle {
    postcondition {
      condition     = length(self.names) >= 2
      error_message = "La región necesita al menos 2 zonas de disponibilidad."
    }
  }
}
```

**Paso 2: comprueba un resultado con una postcondición.**

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  lifecycle {
    postcondition {
      condition     = self.enable_dns_support && self.enable_dns_hostnames
      error_message = "La VPC debe tener la resolución DNS activada."
    }
  }
}
```

**Paso 3: comprueba una suposición con una precondición.** `element` evita un error de índice, para que sea la precondición la que dé el mensaje claro.

```hcl
resource "aws_subnet" "subredes" {
  count             = var.num_subredes
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(aws_vpc.main.cidr_block, 8, count.index)
  availability_zone = element(data.aws_availability_zones.disponibles.names, count.index)

  lifecycle {
    precondition {
      condition     = var.num_subredes <= length(data.aws_availability_zones.disponibles.names)
      error_message = "Pediste ${var.num_subredes} subredes, pero solo hay ${length(data.aws_availability_zones.disponibles.names)} zonas."
    }
  }
}
```

**Paso 4: protege un output con una precondición.**

```hcl
output "subredes" {
  value = aws_subnet.subredes[*].id

  precondition {
    condition     = length(aws_subnet.subredes) > 0
    error_message = "Debe existir al menos una subred."
  }
}
```

**Paso 5: provoca un fallo.**

```bash
terraform init
terraform plan -var="num_subredes=10"
# Error: Resource precondition failed ... Pediste 10 subredes, pero solo hay 6 zonas.
```

**Resultado esperado:**

- `validation` comprueba variables de forma aislada.
- `precondition` comprueba las suposiciones antes de crear o modificar un recurso.
- `postcondition` garantiza el resultado después.

Las tres bloquean la ejecución. En el ejercicio 38 verás una comprobación que solo avisa.

</details>

### 38. Bloques `check`: verificaciones continuas que no bloquean

En `ej38/`, añade dos bloques `check`:

- Uno con un **data source con alcance limitado** (provider `http`) que verifique que `https://checkip.amazonaws.com` responde con código 200.
- Otro que verifique que una cola SQS tiene la etiqueta `Propietario`.

Observa que un `check` que falla da un **aviso** pero no detiene el `apply`.

**Documentación oficial:** [Bloque `check`](https://developer.hashicorp.com/terraform/language/block/check) · [Validar la configuración](https://developer.hashicorp.com/terraform/language/validate) · [Data source `http`](https://registry.terraform.io/providers/hashicorp/http/latest/docs/data-sources/http)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: añade el provider `http`** en `versions.tf`.

```hcl
terraform {
  required_version = ">= 1.11"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    http = {
      source  = "hashicorp/http"
      version = "~> 3.4"
    }
  }
}
```

**Paso 2: crea un recurso sin la etiqueta.**

```hcl
resource "aws_sqs_queue" "cola" {
  name = "tf-curso-check"
  tags = { Entorno = "dev" }
}
```

**Paso 3: escribe los checks.** El data source de dentro de un `check` solo existe en ese bloque y, si falla, no rompe el plan.

```hcl
check "endpoint_publico" {
  data "http" "ip" {
    url = "https://checkip.amazonaws.com"
  }

  assert {
    condition     = data.http.ip.status_code == 200
    error_message = "checkip.amazonaws.com no responde con 200."
  }
}

check "etiqueta_propietario" {
  assert {
    condition     = contains(keys(aws_sqs_queue.cola.tags_all), "Propietario")
    error_message = "La cola ${aws_sqs_queue.cola.name} no tiene la etiqueta Propietario."
  }
}
```

**Paso 4: aplica y observa el aviso.**

```bash
terraform init && terraform apply
# Warning: Check block assertion failed
#   La cola tf-curso-check no tiene la etiqueta Propietario.
# Apply complete! Resources: 1 added
```

**Paso 5: corrige el problema.** Añade `Propietario = "tu-nombre"` a las etiquetas y vuelve a aplicar: el aviso desaparece.

**Resultado esperado:** los `check` se evalúan en cada plan y apply. Son ideales para vigilar el estado de la infraestructura (que un endpoint responda, que un certificado no caduque) sin bloquear los despliegues.

</details>

---

## Nivel Profesional

### 39. Pruebas con `terraform test`

Escribe pruebas para el módulo `cola-sqs` del ejercicio 28 en `modules/cola-sqs/tests/cola.tftest.hcl`. Deben comprobar:

- Que el nombre y la retención por defecto son correctos (con `command = plan`).
- Que se crea una DLQ cuando `con_dlq = true`.
- Que un nombre inválido es rechazado por la validación (`expect_failures`).
- *(Opcional)* Que una cola desplegada de verdad devuelve una URL válida (con `command = apply`).

**Documentación oficial:** [Probar la configuración](https://developer.hashicorp.com/terraform/language/tests) · [Archivos de test](https://developer.hashicorp.com/terraform/language/files/tests) · [`terraform test`](https://developer.hashicorp.com/terraform/cli/commands/test)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el archivo de test.** Un archivo `.tftest.hcl` puede configurar providers y variables comunes para todas sus pruebas.

```hcl
provider "aws" {
  region = "us-east-1"
}

variables {
  nombre = "tf-test-cola"
}
```

**Paso 2: prueba los valores por defecto** con `command = plan`, que no crea nada.

```hcl
run "valores_por_defecto" {
  command = plan

  assert {
    condition     = aws_sqs_queue.this.name == "tf-test-cola"
    error_message = "El nombre de la cola no es el esperado."
  }

  assert {
    condition     = aws_sqs_queue.this.message_retention_seconds == 345600
    error_message = "La retención por defecto debería ser de 4 días."
  }
}
```

**Paso 3: prueba la lógica condicional.** Las variables de un `run` sobrescriben las del archivo.

```hcl
run "crea_dlq_si_se_pide" {
  command = plan

  variables {
    con_dlq = true
  }

  assert {
    condition     = length(aws_sqs_queue.dlq) == 1
    error_message = "Con con_dlq = true debe crearse una DLQ."
  }
}
```

**Paso 4: prueba que la validación falla.** `expect_failures` convierte en éxito el fallo esperado.

```hcl
run "rechaza_nombre_invalido" {
  command = plan

  variables {
    nombre = "Nombre_Invalido"
  }

  expect_failures = [var.nombre]
}
```

**Paso 5 (opcional): prueba de integración.** `command = apply` crea recursos reales, y `terraform test` los destruye automáticamente al terminar.

```hcl
run "despliega_cola_real" {
  command = apply

  assert {
    condition     = startswith(output.url, "https://sqs.")
    error_message = "La URL de la cola no tiene el formato esperado."
  }
}
```

**Paso 6: ejecuta las pruebas** desde la carpeta del módulo.

```bash
cd modules/cola-sqs
terraform init
terraform test
# tests/cola.tftest.hcl... pass
#   run "valores_por_defecto"... pass
#   run "crea_dlq_si_se_pide"... pass
#   run "rechaza_nombre_invalido"... pass
#   run "despliega_cola_real"... pass
```

**Resultado esperado:** todas las pruebas pasan. Con `command = plan` las pruebas son rápidas, aunque siguen necesitando credenciales de AWS para inicializar el provider; en el ejercicio 40 eliminarás también esa dependencia.

</details>

### 40. Pruebas sin credenciales con mocks

En el mismo módulo, crea `tests/cola_mock.tftest.hcl` con un `mock_provider "aws"` para que las pruebas funcionen **sin credenciales y sin crear recursos**:

- Define valores simulados para los atributos que AWS calcula (`arn`, `url`).
- Usa `command = apply` contra el mock para comprobar que la `redrive_policy` apunta a la DLQ.
- Sobrescribe el ARN de la DLQ en una prueba concreta con `override_resource`.

**Documentación oficial:** [Mocks en pruebas](https://developer.hashicorp.com/terraform/language/tests/mocking) · [Probar la configuración](https://developer.hashicorp.com/terraform/language/tests) · [`jsondecode`](https://developer.hashicorp.com/terraform/language/functions/jsondecode)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara el provider simulado.** Sin `defaults`, Terraform genera valores aleatorios para los atributos calculados.

```hcl
mock_provider "aws" {
  mock_resource "aws_sqs_queue" {
    defaults = {
      arn = "arn:aws:sqs:us-east-1:123456789012:mock"
      url = "https://sqs.us-east-1.amazonaws.com/123456789012/mock"
    }
  }
}

variables {
  nombre  = "tf-mock"
  con_dlq = true
}
```

**Paso 2: haz un apply contra el mock.** Así los atributos calculados tienen valor y puedes probar la lógica que depende de ellos.

```hcl
run "redrive_apunta_a_la_dlq" {
  command = apply

  assert {
    condition     = jsondecode(aws_sqs_queue.this.redrive_policy).deadLetterTargetArn == aws_sqs_queue.dlq[0].arn
    error_message = "La redrive_policy no apunta a la DLQ."
  }

  assert {
    condition     = jsondecode(aws_sqs_queue.this.redrive_policy).maxReceiveCount == 3
    error_message = "maxReceiveCount debería ser 3."
  }
}
```

**Paso 3: sobrescribe un recurso concreto** dentro de una prueba.

```hcl
run "output_dlq_arn" {
  command = apply

  override_resource {
    target = aws_sqs_queue.dlq
    values = {
      arn = "arn:aws:sqs:us-east-1:123456789012:tf-mock-dlq"
    }
  }

  assert {
    condition     = output.dlq_arn == "arn:aws:sqs:us-east-1:123456789012:tf-mock-dlq"
    error_message = "El output dlq_arn no devuelve el ARN de la DLQ."
  }
}
```

**Paso 4: ejecuta las pruebas sin credenciales.**

```bash
env -u AWS_PROFILE -u AWS_ACCESS_KEY_ID -u AWS_SECRET_ACCESS_KEY \
  terraform test -filter=tests/cola_mock.tftest.hcl
```

**Resultado esperado:** las pruebas pasan en segundos, sin cuenta de AWS. Combina las dos estrategias: pruebas con mocks en cada commit, y pruebas de integración (`command = apply` real) antes de publicar una versión del módulo.

</details>

### 41. Valores efímeros y argumentos write-only

En `ej41/`, genera una contraseña con el recurso **efímero** `random_password` y guárdala en un parámetro SSM `SecureString` usando el argumento **write-only** `value_wo`.

Comprueba que la contraseña existe en AWS pero **no** en el state. Después rótala.

**Documentación oficial:** [Valores efímeros](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/ephemeral) · [Argumentos write-only](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only) · [Bloque `ephemeral`](https://developer.hashicorp.com/terraform/language/block/ephemeral) · [Recurso efímero `random_password`](https://registry.terraform.io/providers/hashicorp/random/latest/docs/ephemeral-resources/password)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: añade el provider `random`** en `versions.tf`.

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
  }
}
```

**Paso 2: genera la contraseña como recurso efímero.** Un bloque `ephemeral` existe solo durante la ejecución y nunca se guarda en el plan ni en el state.

```hcl
ephemeral "random_password" "db" {
  length           = 20
  special          = true
  override_special = "!#$%*-_=+"
}
```

**Paso 3: envíala con un argumento write-only.** Los argumentos `*_wo` se envían al provider pero no se almacenan. `value_wo_version` indica cuándo hay que volver a enviar el valor.

```hcl
variable "version_password" {
  type    = number
  default = 1
}

resource "aws_ssm_parameter" "db_password" {
  name             = "/tf-curso/db/password"
  type             = "SecureString"
  value_wo         = ephemeral.random_password.db.result
  value_wo_version = var.version_password
}
```

**Paso 4: aplica y comprueba dónde está la contraseña.**

```bash
terraform init && terraform apply
PASS=$(aws ssm get-parameter --name /tf-curso/db/password --with-decryption --query Parameter.Value --output text)
grep -c "$PASS" terraform.tfstate
# 0: la contraseña no está en el state
```

**Paso 5: rota la contraseña.** Si no cambia la versión, Terraform no reenvía el valor, aunque el recurso efímero genere una contraseña distinta en cada ejecución.

```bash
terraform plan                              # No changes
terraform apply -var="version_password=2"   # envía una contraseña nueva
```

**Resultado esperado:** el secreto viaja de un recurso efímero a AWS sin pasar por el state. Las variables también pueden declararse con `ephemeral = true`; en ese caso solo pueden usarse en argumentos write-only y otros contextos efímeros.

</details>

### 42. Workspaces

En `ej42/`, usa **la misma configuración** para desplegar una cola SQS en los workspaces `dev` y `prod`:

- El nombre debe incluir el workspace.
- La retención depende del workspace (1 día en `dev`, 14 días en `prod`).
- Una precondición impide desplegar en el workspace `default`.

Comprueba cómo se guardan los states de cada workspace en el backend S3 y analiza las limitaciones de este enfoque.

**Documentación oficial:** [Workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces) · [Gestionar workspaces en la CLI](https://developer.hashicorp.com/terraform/cli/workspaces) · [`terraform workspace`](https://developer.hashicorp.com/terraform/cli/commands/workspace)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: configura el backend** del ejercicio 26 con `key = "ej42/terraform.tfstate"`.

**Paso 2: usa `terraform.workspace` en el código.**

```hcl
locals {
  config = {
    dev  = { retencion = 86400 }
    prod = { retencion = 1209600 }
  }
  actual = lookup(local.config, terraform.workspace, local.config["dev"])
}

resource "aws_sqs_queue" "cola" {
  name                      = "tf-curso-${terraform.workspace}-cola"
  message_retention_seconds = local.actual.retencion

  lifecycle {
    precondition {
      condition     = contains(keys(local.config), terraform.workspace)
      error_message = "Workspace '${terraform.workspace}' no válido: usa dev o prod."
    }
  }
}
```

**Paso 3: comprueba la precondición en `default`.**

```bash
terraform init
terraform workspace show   # default
terraform plan             # Error: Workspace 'default' no válido
```

**Paso 4: crea y despliega cada workspace.**

```bash
terraform workspace new dev
terraform apply
terraform workspace new prod
terraform apply
terraform workspace list
#   default
#   dev
# * prod
```

**Paso 5: revisa el backend.** Cada workspace distinto de `default` se guarda bajo el prefijo `env:/`.

```bash
aws s3 ls s3://tf-curso-estado-XXXXXXXX/env:/ --recursive
# env:/dev/ej42/terraform.tfstate
# env:/prod/ej42/terraform.tfstate
```

**Paso 6: limpieza.** Un workspace solo se puede borrar si su state está vacío.

```bash
terraform workspace select prod && terraform destroy
terraform workspace select dev && terraform destroy
terraform workspace select default
terraform workspace delete dev
terraform workspace delete prod
```

**Resultado esperado:** dos entornos con un solo código. La limitación es que comparten backend, credenciales y versión del código, y no se ve en los archivos qué workspace está activo. Por eso, para entornos que deben estar aislados, se suele preferir la estructura del ejercicio 43.

</details>

### 43. Estructura multi-entorno por directorios

Organiza `ej43/` con un módulo compartido y una carpeta por entorno:

```text
ej43/
├── modules/
│   └── app/            # cola SQS + parámetro SSM con su configuración
└── envs/
    ├── dev/            # backend propio, valores de dev
    └── prod/           # backend propio, valores de prod
```

Cada entorno debe tener su propio state y sus propios valores. Compara este enfoque con los workspaces del ejercicio 42.

**Documentación oficial:** [Composición de módulos](https://developer.hashicorp.com/terraform/language/modules/develop/composition) · [Estructura estándar de un módulo](https://developer.hashicorp.com/terraform/language/modules/develop/structure) · [Backend `s3`](https://developer.hashicorp.com/terraform/language/backend/s3)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el módulo** `modules/app/main.tf`.

```hcl
variable "entorno" {
  type = string
}

variable "retencion" {
  type = number
}

variable "log_level" {
  type    = string
  default = "info"
}

resource "aws_sqs_queue" "this" {
  name                      = "tf-curso-${var.entorno}-app"
  message_retention_seconds = var.retencion
}

resource "aws_ssm_parameter" "log_level" {
  name  = "/tf-curso/${var.entorno}/log_level"
  type  = "String"
  value = var.log_level
}

output "url_cola" {
  value = aws_sqs_queue.this.url
}
```

**Paso 2: crea el entorno `dev`.** `envs/dev/backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket       = "tf-curso-estado-XXXXXXXX"
    key          = "ej43/dev/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true
  }
}
```

`envs/dev/main.tf` (con `versions.tf` y `providers.tf` del ejercicio 1):

```hcl
module "app" {
  source    = "../../modules/app"
  entorno   = "dev"
  retencion = 86400
  log_level = "debug"
}

output "url_cola" {
  value = module.app.url_cola
}
```

**Paso 3: crea `prod`** copiando `dev` y cambiando `key = "ej43/prod/terraform.tfstate"`, `entorno = "prod"`, `retencion = 1209600` y `log_level = "warn"`.

**Paso 4: despliega cada entorno** desde su carpeta.

```bash
cd envs/dev && terraform init && terraform apply
cd ../prod && terraform init && terraform apply
```

**Paso 5: compara los enfoques.**

| | Workspaces (ej. 42) | Directorios (ej. 43) |
| --- | --- | --- |
| Código | Idéntico para todos | Común en el módulo; cada entorno puede diferir |
| State | Mismo backend, prefijo `env:/` | Backend y clave propios |
| Credenciales | Compartidas | Pueden ser de cuentas distintas (ej. 45) |
| Entorno activo | Oculto (`workspace show`) | Visible en la ruta |
| Promoción de cambios | Simultánea | Entorno a entorno |

**Resultado esperado:** dos entornos aislados que comparten la lógica a través del módulo. Es la estructura más habitual en equipos con varias cuentas de AWS.

</details>

### 44. Restricciones de versión y lock file

En `ej44/`, trabaja con las versiones de los providers:

1. Revisa el contenido de `.terraform.lock.hcl` después de `terraform init`.
2. Cambia la restricción del provider de AWS a una incompatible con el lock file y observa el error.
3. Actualiza los providers de forma controlada con `init -upgrade`.
4. Genera hashes del lock file para Linux, macOS y Windows, para que todo el equipo y el CI usen exactamente los mismos binarios.

**Documentación oficial:** [Restricciones de versión](https://developer.hashicorp.com/terraform/language/expressions/version-constraints) · [Lock file de dependencias](https://developer.hashicorp.com/terraform/language/files/dependency-lock) · [`terraform providers lock`](https://developer.hashicorp.com/terraform/cli/commands/providers/lock) · [`terraform providers`](https://developer.hashicorp.com/terraform/cli/commands/providers)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: entiende los operadores.**

| Restricción | Acepta |
| --- | --- |
| `= 6.2.0` | Solo 6.2.0 |
| `>= 6.0` | 6.0 o superior, incluida la 7.x |
| `~> 6.0` | De 6.0 a 6.x (`>= 6.0, < 7.0`) |
| `~> 6.2.1` | De 6.2.1 a 6.2.x (`>= 6.2.1, < 6.3.0`) |
| `>= 6.0, < 6.10` | Rango explícito |

Regla práctica: en **módulos reutilizables**, `>=` con la versión mínima; en **proyectos raíz**, `~>`.

**Paso 2: crea el proyecto e inspecciona el lock file.** Usa el `versions.tf` del ejercicio 1 y un recurso sencillo:

```hcl
resource "aws_ssm_parameter" "version" {
  name  = "/tf-curso/lock"
  type  = "String"
  value = "v1"
}
```

```bash
terraform init
cat .terraform.lock.hcl   # versión exacta y hashes del provider aws
terraform providers       # árbol de providers requeridos
```

**Paso 3: provoca una incompatibilidad.** Cambia la restricción a `version = "~> 5.0"`:

```bash
terraform init
# Error: Failed to query available provider packages ...
# locked provider registry.terraform.io/hashicorp/aws 6.x.x does not match configured version constraint ~> 5.0
```

El lock file impide cambiar de versión por accidente. Vuelve a poner `~> 6.0`.

**Paso 4: actualiza de forma deliberada.** `-upgrade` elige la versión más reciente que cumpla la restricción y actualiza el lock file.

```bash
terraform init -upgrade
git diff .terraform.lock.hcl
```

**Paso 5: genera hashes para varias plataformas.**

```bash
terraform providers lock \
  -platform=linux_amd64 \
  -platform=darwin_arm64 \
  -platform=darwin_amd64 \
  -platform=windows_amd64
```

**Resultado esperado:** el lock file contiene hashes para las cuatro plataformas. Súbelo siempre al repositorio: garantiza que todo el equipo y el CI usan exactamente la misma versión del provider.

</details>

### 45. Despliegue con `assume_role` (multi-cuenta)

Practica el patrón multi-cuenta dentro de una sola cuenta de laboratorio:

1. `ej45/rol/`: crea un rol IAM `tf-curso-despliegue` que pueda asumir tu cuenta, con permisos solo sobre SQS.
2. `ej45/app/`: configura un provider con alias que **asuma ese rol** y crea con él una cola SQS. Muestra con `aws_caller_identity` qué identidad usa cada provider.

**Documentación oficial:** [Provider de AWS: `assume_role`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) · [Bloque `provider`](https://developer.hashicorp.com/terraform/language/block/provider) · [Meta-argumento `provider`](https://developer.hashicorp.com/terraform/language/meta-arguments/provider)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el rol** en `rol/main.tf`. En un escenario real este rol estaría en la cuenta destino y confiaría en la cuenta desde la que despliegas.

```hcl
data "aws_caller_identity" "actual" {}

data "aws_iam_policy_document" "confianza" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "AWS"
      identifiers = ["arn:aws:iam::${data.aws_caller_identity.actual.account_id}:root"]
    }
  }
}

resource "aws_iam_role" "despliegue" {
  name               = "tf-curso-despliegue"
  assume_role_policy = data.aws_iam_policy_document.confianza.json
}

resource "aws_iam_role_policy_attachment" "sqs" {
  role       = aws_iam_role.despliegue.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSQSFullAccess"
}

output "rol_arn" {
  value = aws_iam_role.despliegue.arn
}
```

```bash
cd ej45/rol && terraform init && terraform apply
```

**Paso 2: configura el provider que asume el rol** en `app/providers.tf`. El rol tiene que existir antes, por eso está en otro proyecto: la configuración de un provider no debe depender de recursos que se crean en el mismo plan.

```hcl
variable "rol_arn" {
  type = string
}

provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "despliegue"
  region = "us-east-1"

  assume_role {
    role_arn     = var.rol_arn
    session_name = "tf-curso"
  }
}
```

**Paso 3: crea recursos con el rol asumido** en `app/main.tf`.

```hcl
data "aws_caller_identity" "yo" {}

data "aws_caller_identity" "desplegador" {
  provider = aws.despliegue
}

resource "aws_sqs_queue" "cola" {
  provider = aws.despliegue
  name     = "tf-curso-assume-role"
}

output "identidad_local" {
  value = data.aws_caller_identity.yo.arn
}

output "identidad_desplegador" {
  value = data.aws_caller_identity.desplegador.arn
}
```

**Paso 4: aplica.** Si el rol se acaba de crear, espera unos segundos a que IAM lo propague.

```bash
cd ../app
terraform init
terraform apply -var="rol_arn=$(terraform -chdir=../rol output -raw rol_arn)"
# identidad_desplegador = "arn:aws:sts::123456789012:assumed-role/tf-curso-despliegue/tf-curso"
```

**Resultado esperado:** la cola la crea el rol asumido, no tu usuario. Si intentas crear con `aws.despliegue` un recurso que no sea de SQS, AWS lo rechaza (`AccessDenied`). Así se limita lo que puede hacer cada pipeline o cada entorno. **Limpieza:** destruye primero `app/` y después `rol/`.

</details>

### 46. Tipos con atributos opcionales y validaciones entre variables

En `ej46/`, define una variable `colas` de tipo `map(object)` en la que todos los atributos sean **opcionales con valor por defecto**: `retencion` (345600), `fifo` (false) y `visibilidad` (30). Añade dos validaciones:

- Todas las colas deben tener una retención entre 60 y 1 209 600 segundos.
- Si `var.entorno` es `prod`, todas deben retener al menos 1 día. Esta validación **depende de otra variable**.

**Documentación oficial:** [Restricciones de tipo: atributos opcionales](https://developer.hashicorp.com/terraform/language/expressions/type-constraints) · [Bloque `variable`: validation](https://developer.hashicorp.com/terraform/language/block/variable) · [`alltrue`](https://developer.hashicorp.com/terraform/language/functions/alltrue)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara el tipo con `optional()`.** El segundo argumento es el valor por defecto.

```hcl
variable "entorno" {
  type    = string
  default = "dev"
}

variable "colas" {
  type = map(object({
    retencion   = optional(number, 345600)
    fifo        = optional(bool, false)
    visibilidad = optional(number, 30)
  }))
  default = {
    pedidos = { fifo = true }
    logs    = { retencion = 86400 }
  }

  # Los bloques validation de los pasos 2 y 3 van aquí, dentro de esta misma variable
```

**Paso 2: valida todos los elementos con `alltrue`.**

```hcl
  validation {
    condition = alltrue([
      for c in values(var.colas) : c.retencion >= 60 && c.retencion <= 1209600
    ])
    error_message = "La retención de cada cola debe estar entre 60 y 1209600 segundos."
  }
```

**Paso 3: valida en función de otra variable.** Desde Terraform 1.9, una validación puede referenciar otras variables.

```hcl
  validation {
    condition = var.entorno != "prod" || alltrue([
      for c in values(var.colas) : c.retencion >= 86400
    ])
    error_message = "En prod todas las colas deben retener los mensajes al menos 1 día."
  }
}
```

**Paso 4: usa la variable.**

```hcl
resource "aws_sqs_queue" "colas" {
  for_each = var.colas

  name                       = each.value.fifo ? "tf-curso-${each.key}.fifo" : "tf-curso-${each.key}"
  fifo_queue                 = each.value.fifo
  message_retention_seconds  = each.value.retencion
  visibility_timeout_seconds = each.value.visibilidad
}
```

**Paso 5: comprueba los valores rellenados y las validaciones.**

```bash
terraform init
terraform console
> var.colas["pedidos"]   # { fifo = true, retencion = 345600, visibilidad = 30 }
> exit

terraform plan -var='entorno=prod' -var='colas={ temporal = { retencion = 3600 } }'
# Error: En prod todas las colas deben retener los mensajes al menos 1 día.
terraform plan -var='entorno=dev' -var='colas={ temporal = { retencion = 3600 } }'
# OK
```

**Resultado esperado:** quien usa la variable solo escribe lo que cambia, y las reglas de negocio se comprueban antes de tocar AWS.

</details>

### 47. Bucles anidados con `setproduct` y `flatten`

En `ej47/`, crea parámetros SSM a partir de dos estructuras:

1. **Combinaciones:** un parámetro `endpoint` por cada combinación de `entornos = ["dev", "prod"]` y `apps = ["api", "web"]`, usando `setproduct`.
2. **Estructura anidada:** un parámetro por cada ajuste de un mapa de mapas `{ app => { clave => valor } }`, usando `flatten`.

Cada instancia debe tener una clave estable y legible en el state.

**Documentación oficial:** [`setproduct`](https://developer.hashicorp.com/terraform/language/functions/setproduct) · [`flatten`](https://developer.hashicorp.com/terraform/language/functions/flatten) · [Expresiones `for`](https://developer.hashicorp.com/terraform/language/expressions/for) · [Meta-argumento `for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara los datos.**

```hcl
variable "entornos" {
  type    = list(string)
  default = ["dev", "prod"]
}

variable "apps" {
  type    = list(string)
  default = ["api", "web"]
}

variable "config" {
  type = map(map(string))
  default = {
    api = { log_level = "info", timeout = "30" }
    web = { log_level = "warn", cache = "true" }
  }
}
```

**Paso 2: explora las funciones en la consola.**

```bash
terraform init
terraform console
> setproduct(var.entornos, var.apps)
# [["dev","api"], ["dev","web"], ["prod","api"], ["prod","web"]]
> exit
```

**Paso 3: crea las combinaciones.** `for_each` necesita un mapa con claves únicas, así que se construye con una expresión `for`.

```hcl
resource "aws_ssm_parameter" "endpoint" {
  for_each = {
    for par in setproduct(var.entornos, var.apps) :
    "${par[0]}/${par[1]}" => { entorno = par[0], app = par[1] }
  }

  name  = "/tf-curso/${each.value.entorno}/${each.value.app}/endpoint"
  type  = "String"
  value = "https://${each.value.app}.${each.value.entorno}.ejemplo.com"
}
```

**Paso 4: aplana la estructura anidada.** Dos `for` anidados producen una lista de listas, y `flatten` la convierte en una sola lista.

```hcl
locals {
  ajustes = flatten([
    for app, valores in var.config : [
      for clave, valor in valores : {
        app   = app
        clave = clave
        valor = valor
      }
    ]
  ])
}

resource "aws_ssm_parameter" "config" {
  for_each = { for a in local.ajustes : "${a.app}.${a.clave}" => a }

  name  = "/tf-curso/config/${each.value.app}/${each.value.clave}"
  type  = "String"
  value = each.value.valor
}
```

**Paso 5: aplica y revisa las direcciones.**

```bash
terraform apply
terraform state list
# aws_ssm_parameter.config["api.log_level"]
# aws_ssm_parameter.endpoint["dev/api"]
# ...
```

**Resultado esperado:** 4 parámetros de endpoint y 4 de configuración. Las claves legibles (`"dev/api"`, `"api.log_level"`) hacen que añadir o quitar un elemento afecte solo a esa instancia.

</details>

### 48. `terraform_data` y `replace_triggered_by`

En `ej48/`:

1. Usa un recurso `terraform_data` para que un parámetro SSM se **recree** cada vez que cambie una variable `version_config`, aunque el parámetro no use esa variable en sus argumentos.
2. Encadena otro `terraform_data` con un provisioner `local-exec` que muestre un aviso cada vez que el parámetro se recrea.

**Documentación oficial:** [Recurso `terraform_data`](https://developer.hashicorp.com/terraform/language/resources/terraform-data) · [Meta-argumento `lifecycle`: `replace_triggered_by`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) · [Provisioners](https://developer.hashicorp.com/terraform/language/provisioners)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el disparador.** `triggers_replace` recrea el recurso `terraform_data` cuando cambia su valor.

```hcl
variable "version_config" {
  type    = string
  default = "v1"
}

resource "terraform_data" "version" {
  triggers_replace = var.version_config
}
```

**Paso 2: haz que el parámetro dependa del disparador.** `replace_triggered_by` solo acepta referencias a recursos, no a variables: por eso hace falta `terraform_data` como intermediario.

```hcl
resource "aws_ssm_parameter" "cache" {
  name  = "/tf-curso/app/cache"
  type  = "String"
  value = "cache-inicializada"

  lifecycle {
    replace_triggered_by = [terraform_data.version]
  }
}
```

**Paso 3: ejecuta una acción local tras cada recreación.**

```hcl
resource "terraform_data" "aviso" {
  provisioner "local-exec" {
    command = "echo 'Parámetro ${aws_ssm_parameter.cache.name} recreado con la versión ${var.version_config}'"
  }

  lifecycle {
    replace_triggered_by = [aws_ssm_parameter.cache]
  }
}
```

**Paso 4: aplica y cambia la versión.**

```bash
terraform init && terraform apply
terraform apply -var="version_config=v2"
# terraform_data.version must be replaced
# aws_ssm_parameter.cache will be replaced, as requested
# terraform_data.aviso (local-exec): Parámetro /tf-curso/app/cache recreado con la versión v2
```

**Resultado esperado:** cambiar `version_config` recrea toda la cadena. Los provisioners son el último recurso: Terraform no puede planificar su efecto. Si existe un recurso o un argumento del provider que haga lo mismo, úsalo en su lugar.

</details>

### 49. Versionar y consumir módulos desde Git

Publica el módulo `cola-sqs` del ejercicio 28 en un repositorio Git propio llamado `terraform-aws-cola-sqs`, con:

- Estructura estándar: `README.md`, `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf` y `examples/basico/`.
- Versiones con etiquetas semánticas (`v1.0.0`, `v1.1.0`).

Consúmelo desde otro proyecto fijando la versión con `?ref=`, y actualízalo a la versión siguiente.

**Documentación oficial:** [Bloque `module`: argumento `source`](https://developer.hashicorp.com/terraform/language/block/module) · [Publicar módulos](https://developer.hashicorp.com/terraform/language/modules/develop/publish) · [Estructura estándar de un módulo](https://developer.hashicorp.com/terraform/language/modules/develop/structure) · [`terraform get`](https://developer.hashicorp.com/terraform/cli/commands/get)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: prepara el repositorio.** Copia los archivos de `modules/cola-sqs` a la raíz del repositorio y añade un ejemplo en `examples/basico/main.tf`:

```hcl
module "cola" {
  source  = "../.."
  nombre  = "ejemplo-cola"
  con_dlq = true
}
```

El `README.md` debe explicar qué hace el módulo, sus entradas, sus salidas y un ejemplo de uso.

**Paso 2: publica la primera versión.**

```bash
git init && git add . && git commit -m "Módulo cola-sqs inicial"
git remote add origin https://github.com/TU_USUARIO/terraform-aws-cola-sqs.git
git push -u origin main
git tag v1.0.0 && git push origin v1.0.0
```

**Paso 3: consúmelo desde otro proyecto.** Para fuentes Git la versión se fija con `?ref=`; el argumento `version` solo vale para módulos del Registry.

```hcl
module "pedidos" {
  source  = "git::https://github.com/TU_USUARIO/terraform-aws-cola-sqs.git?ref=v1.0.0"
  nombre  = "tf-curso-git-pedidos"
  con_dlq = true
}
```

```bash
terraform init && terraform apply
```

**Paso 4: publica una versión nueva.** Añade un output al módulo (por ejemplo, `output "nombre" { value = aws_sqs_queue.this.name }`) y publícalo:

```bash
git commit -am "Añade output nombre" && git push
git tag v1.1.0 && git push origin v1.1.0
```

**Paso 5: actualiza el consumidor.** Cambia `?ref=v1.0.0` por `?ref=v1.1.0` y vuelve a descargar el módulo:

```bash
terraform init   # detecta el nuevo source y lo descarga
terraform plan   # sin cambios en la infraestructura
```

**Resultado esperado:** cada proyecto decide cuándo adoptar una versión nueva del módulo.

- Para un módulo dentro de un monorepo: `git::https://...git//modules/cola-sqs?ref=v1.0.0` (la doble barra separa repositorio y subcarpeta).
- Para publicarlo en el Registry público, el nombre del repositorio debe seguir el patrón `terraform-<PROVIDER>-<NOMBRE>`.

</details>

### 50. CI/CD con GitHub Actions y OIDC

Automatiza el despliegue de un proyecto Terraform (con el backend S3 del ejercicio 26) usando GitHub Actions:

- En cada **Pull Request**: `fmt -check`, `validate`, `test` y `plan`.
- En cada **push a `main`**: el mismo plan y, tras una aprobación manual en el environment `produccion`, `apply` del **plan guardado**.
- Autenticación con AWS mediante **OIDC**, sin claves de acceso guardadas en GitHub.

**Documentación oficial:** [Tutorial: Terraform con GitHub Actions](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions) · [Variables de entorno de la CLI](https://developer.hashicorp.com/terraform/cli/config/environment-variables) · [`terraform plan`](https://developer.hashicorp.com/terraform/cli/commands/plan) · [`terraform apply`](https://developer.hashicorp.com/terraform/cli/commands/apply)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el rol OIDC** (en un proyecto aparte, aplicado desde tu equipo). El `sub` del token cambia según el evento, así que se permiten los tres casos que usa el workflow.

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

data "aws_iam_policy_document" "confianza_github" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringLike"
      variable = "token.actions.githubusercontent.com:sub"
      values = [
        "repo:TU_USUARIO/TU_REPO:pull_request",
        "repo:TU_USUARIO/TU_REPO:ref:refs/heads/main",
        "repo:TU_USUARIO/TU_REPO:environment:produccion",
      ]
    }
  }
}

resource "aws_iam_role" "github" {
  name               = "tf-curso-github-actions"
  assume_role_policy = data.aws_iam_policy_document.confianza_github.json
}

# En laboratorio; en un proyecto real, limita los permisos a lo necesario
resource "aws_iam_role_policy_attachment" "github" {
  role       = aws_iam_role.github.name
  policy_arn = "arn:aws:iam::aws:policy/PowerUserAccess"
}

output "rol_arn" {
  value = aws_iam_role.github.arn
}
```

**Paso 2: configura el repositorio en GitHub.**

- En *Settings → Secrets and variables → Actions → Variables*, crea `AWS_ROLE_ARN` con el valor del output `rol_arn`.
- En *Settings → Environments*, crea `produccion` y añade revisores obligatorios.
- Coloca el código Terraform en la carpeta `infra/` del repositorio.

**Paso 3: escribe el workflow** `.github/workflows/terraform.yml`.

```yaml
name: terraform

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  id-token: write # necesario para OIDC
  contents: read

env:
  TF_IN_AUTOMATION: "true"
  AWS_REGION: us-east-1

defaults:
  run:
    working-directory: infra

jobs:
  plan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.16.0" # la misma versión que usáis en local

      - run: terraform init -input=false
      - run: terraform fmt -check -recursive
      - run: terraform validate
      - run: terraform test
      - run: terraform plan -input=false -out=tfplan

      - uses: actions/upload-artifact@v4
        with:
          name: tfplan
          path: infra/tfplan

  apply:
    if: github.event_name == 'push'
    needs: plan
    runs-on: ubuntu-latest
    environment: produccion # espera la aprobación manual
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.16.0"

      - run: terraform init -input=false

      - uses: actions/download-artifact@v4
        with:
          name: tfplan
          path: infra

      - run: terraform apply -input=false tfplan
```

**Paso 4: prueba el flujo.**

1. Crea una rama, cambia un recurso y abre una Pull Request: se ejecuta el job `plan`.
2. Introduce un error de formato a propósito: el paso `fmt -check` falla y bloquea la PR.
3. Haz *merge*: se ejecuta `plan` y el job `apply` queda esperando la aprobación en `produccion`.
4. Aprueba: se aplica **exactamente** el plan revisado. Si el state ha cambiado desde entonces, Terraform rechaza el plan por obsoleto (*stale*).

**Resultado esperado:** ningún cambio llega a AWS sin pasar por formato, validación, pruebas, plan y aprobación, y GitHub no guarda ninguna credencial de larga duración. El artefacto `tfplan` puede contener valores sensibles: limita quién puede descargar los artefactos del repositorio.

</details>

---

---

## Nivel Experto

### 51. Funciones de colecciones: `try`, `coalesce`, `lookup`, `one` y `zipmap`

En `ej51/`, lee la configuración de varios servicios desde un archivo `servicios.json` en el que **no todos los servicios definen todos los atributos**. Normaliza esa configuración aplicando valores por defecto y crea un parámetro SSM por servicio con su configuración final en JSON.

- `puerto` (por defecto `8000`), `log_level` (por defecto `info`, también si viene vacío) y `owners` (por defecto lista vacía, sin duplicados y ordenada).
- Saca como outputs un mapa `servicio => puerto`, la lista de todos los owners sin repetir y el **único** servicio que escucha en el puerto 8080.

**Documentación oficial:** [`try`](https://developer.hashicorp.com/terraform/language/functions/try) · [`coalesce`](https://developer.hashicorp.com/terraform/language/functions/coalesce) · [`lookup`](https://developer.hashicorp.com/terraform/language/functions/lookup) · [`one`](https://developer.hashicorp.com/terraform/language/functions/one) · [`zipmap`](https://developer.hashicorp.com/terraform/language/functions/zipmap) · [`jsondecode`](https://developer.hashicorp.com/terraform/language/functions/jsondecode) · [`file`](https://developer.hashicorp.com/terraform/language/functions/file)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea `servicios.json`** con datos incompletos a propósito.

```json
{
  "api":    { "puerto": 8080, "log_level": "debug", "owners": ["ana"] },
  "web":    { "puerto": 80 },
  "worker": { "log_level": "", "owners": ["carlos", "ana", "carlos"] }
}
```

**Paso 2: experimenta en la consola** antes de escribir el código.

```bash
terraform console
> try({ a = 1 }.b, "por defecto")   # "por defecto": try devuelve el primer valor que no da error
> coalesce("", null, "info")        # "info": coalesce salta null y strings vacíos
> lookup({ api = 8080 }, "web", 0)  # 0
> one([])                           # null
> one(["api"])                      # "api"
> zipmap(["a", "b"], [1, 2])        # { a = 1, b = 2 }
> exit
```

**Paso 3: normaliza la configuración en `locals`.** `try` cubre los atributos ausentes y `coalesce` además el string vacío de `worker`.

```hcl
locals {
  raw = jsondecode(file("${path.module}/servicios.json"))

  por_defecto = {
    puerto    = 8000
    log_level = "info"
  }

  servicios = {
    for nombre, s in local.raw : nombre => {
      puerto    = try(s.puerto, local.por_defecto.puerto)
      log_level = coalesce(try(s.log_level, ""), local.por_defecto.log_level)
      owners    = sort(distinct(try(s.owners, [])))
    }
  }

  # keys() y values() devuelven los elementos en el mismo orden (alfabético por clave)
  puertos = zipmap(keys(local.servicios), [for s in values(local.servicios) : s.puerto])

  owners = sort(distinct(flatten([for s in values(local.servicios) : s.owners])))

  # one() falla si hay más de un elemento: así detectas dos servicios en el mismo puerto
  servicio_8080 = one([for nombre, s in local.servicios : nombre if s.puerto == 8080])
}
```

**Paso 4: crea los parámetros y los outputs.**

```hcl
resource "aws_ssm_parameter" "servicio" {
  for_each = local.servicios

  name  = "/tf-curso/servicios/${each.key}"
  type  = "String"
  value = jsonencode(each.value)
}

output "puertos" {
  value = local.puertos
}

output "owners" {
  value = local.owners
}

output "servicio_8080" {
  value = local.servicio_8080
}

output "puerto_batch" {
  value = lookup(local.puertos, "batch", 0) # servicio inexistente: valor por defecto
}
```

**Paso 5: aplica y comprueba.**

```bash
terraform init && terraform apply
terraform output
aws ssm get-parameter --name /tf-curso/servicios/worker --query Parameter.Value --output text
# {"log_level":"info","owners":["ana","carlos"],"puerto":8000}
```

**Paso 6: provoca el error de `one`.** Cambia el puerto de `web` a `8080` y ejecuta `terraform plan`: falla con *must be a list, set, or tuple value with either zero or one elements*. Vuelve a dejarlo en `80`.

**Resultado esperado:** `worker` recibe `puerto = 8000` y `log_level = "info"`, y sus owners salen sin duplicar. `try` es la herramienta para datos externos (JSON, YAML) cuya forma no controlas; para variables propias es mejor un tipo con `optional()` como en el ejercicio 46.

</details>

### 52. Configuración externa en YAML y CSV: usuarios y grupos IAM

En `ej52/`, gestiona usuarios y grupos IAM a partir de dos archivos que mantendría otro equipo:

- `usuarios.yaml`: grupos con sus políticas administradas y usuarios con su equipo y sus grupos.
- `equipos.csv`: el centro de coste de cada equipo.

Crea los grupos, adjunta sus políticas, crea los usuarios con las etiquetas `Equipo` y `CentroCoste` y asígnales sus grupos. Si un usuario hace referencia a un grupo que no existe, el plan debe fallar con un mensaje claro.

**Documentación oficial:** [`yamldecode`](https://developer.hashicorp.com/terraform/language/functions/yamldecode) · [`csvdecode`](https://developer.hashicorp.com/terraform/language/functions/csvdecode) · [`flatten`](https://developer.hashicorp.com/terraform/language/functions/flatten) · [`aws_iam_user_group_membership`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_user_group_membership) · [`aws_iam_group_policy_attachment`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_group_policy_attachment)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea `usuarios.yaml`.**

```yaml
grupos:
  desarrolladores:
    politicas:
      - arn:aws:iam::aws:policy/ReadOnlyAccess
  operaciones:
    politicas:
      - arn:aws:iam::aws:policy/AmazonSQSFullAccess
      - arn:aws:iam::aws:policy/AmazonSNSFullAccess

usuarios:
  tf-ana:
    equipo: backend
    grupos: [desarrolladores]
  tf-beatriz:
    equipo: plataforma
    grupos: [desarrolladores, operaciones]
  tf-carlos:
    equipo: datos
    grupos: [operaciones]
```

**Paso 2: crea `equipos.csv`.** `csvdecode` usa la primera fila como nombres de columna.

```csv
equipo,centro_coste
backend,CC-100
plataforma,CC-200
datos,CC-300
```

**Paso 3: decodifica y prepara los datos.** Las parejas grupo-política se aplanan en un mapa con una clave estable, como en el ejercicio 47.

```hcl
locals {
  cfg = yamldecode(file("${path.module}/usuarios.yaml"))

  centros = {
    for fila in csvdecode(file("${path.module}/equipos.csv")) : fila.equipo => fila.centro_coste
  }

  adjuntos = {
    for p in flatten([
      for grupo, g in local.cfg.grupos : [
        for arn in g.politicas : { grupo = grupo, arn = arn }
      ]
    ]) : "${p.grupo}|${p.arn}" => p
  }
}
```

**Paso 4: crea los grupos y sus políticas.**

```hcl
resource "aws_iam_group" "g" {
  for_each = local.cfg.grupos
  name     = "tf-curso-${each.key}"
}

resource "aws_iam_group_policy_attachment" "g" {
  for_each   = local.adjuntos
  group      = aws_iam_group.g[each.value.grupo].name
  policy_arn = each.value.arn
}
```

**Paso 5: crea los usuarios y sus pertenencias.** El filtro `if` evita un error de índice, y la precondición convierte un grupo desconocido en un mensaje claro.

```hcl
resource "aws_iam_user" "u" {
  for_each      = local.cfg.usuarios
  name          = each.key
  force_destroy = true

  tags = {
    Equipo      = each.value.equipo
    CentroCoste = lookup(local.centros, each.value.equipo, "SIN-ASIGNAR")
  }
}

resource "aws_iam_user_group_membership" "u" {
  for_each = local.cfg.usuarios
  user     = aws_iam_user.u[each.key].name
  groups = [
    for g in each.value.grupos : aws_iam_group.g[g].name
    if contains(keys(local.cfg.grupos), g)
  ]

  lifecycle {
    precondition {
      condition     = alltrue([for g in each.value.grupos : contains(keys(local.cfg.grupos), g)])
      error_message = "El usuario ${each.key} pertenece a un grupo que no está definido en usuarios.yaml."
    }
  }
}
```

**Paso 6: aplica y comprueba.**

```bash
terraform init && terraform apply
aws iam list-groups-for-user --user-name tf-beatriz --query 'Groups[].GroupName'
aws iam list-user-tags --user-name tf-carlos
```

**Paso 7: prueba la validación.** Añade `auditores` a la lista de grupos de `tf-ana` en el YAML y ejecuta `terraform plan`: falla con tu `error_message`. Deshaz el cambio.

**Resultado esperado:** 2 grupos, 3 adjuntos de políticas, 3 usuarios con sus etiquetas y sus pertenencias, todo generado desde archivos que puede editar alguien que no sabe HCL. Añadir un usuario es añadir tres líneas al YAML.

</details>

### 53. Subir un directorio completo a S3 con `fileset`

En `ej53/`, crea una carpeta `sitio/` con varios archivos (`index.html`, `error.html`, `css/estilos.css`, `js/app.js` e `img/logo.svg`) y súbela entera a un bucket S3:

- Un objeto por archivo, con la ruta relativa como clave.
- El `Content-Type` correcto según la extensión.
- Ignora los archivos ocultos (los que empiezan por `.`).
- Al modificar un archivo, solo debe actualizarse ese objeto.

**Documentación oficial:** [`fileset`](https://developer.hashicorp.com/terraform/language/functions/fileset) · [`filemd5`](https://developer.hashicorp.com/terraform/language/functions/filemd5) · [`regex`](https://developer.hashicorp.com/terraform/language/functions/regex) · [`basename`](https://developer.hashicorp.com/terraform/language/functions/basename) · [`aws_s3_object`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_object)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el contenido.**

```bash
mkdir -p sitio/css sitio/js sitio/img
echo '<h1>Hola desde Terraform</h1><link rel="stylesheet" href="css/estilos.css"><script src="js/app.js"></script>' > sitio/index.html
echo '<h1>Página no encontrada</h1>' > sitio/error.html
echo 'h1 { color: #5c4ee5; }' > sitio/css/estilos.css
echo 'console.log("cargado");' > sitio/js/app.js
echo '<svg xmlns="http://www.w3.org/2000/svg" width="40" height="40"><circle cx="20" cy="20" r="18" fill="#5c4ee5"/></svg>' > sitio/img/logo.svg
touch sitio/.DS_Store   # un archivo oculto que no debe subirse
```

**Paso 2: calcula la lista de archivos y los tipos MIME.** `fileset` devuelve rutas relativas al directorio base; `**` incluye los subdirectorios.

```hcl
locals {
  dir = "${path.module}/sitio"

  archivos = toset([
    for f in fileset(local.dir, "**") : f
    if !startswith(basename(f), ".")
  ])

  mime = {
    ".html" = "text/html; charset=utf-8"
    ".css"  = "text/css"
    ".js"   = "application/javascript"
    ".svg"  = "image/svg+xml"
    ".png"  = "image/png"
    ".json" = "application/json"
  }
}
```

**Paso 3: crea el bucket y un objeto por archivo.** `etag` cambia cuando cambia el contenido, y eso es lo que hace que Terraform detecte la modificación.

```hcl
resource "aws_s3_bucket" "sitio" {
  bucket_prefix = "tf-curso-sitio-"
  force_destroy = true
}

resource "aws_s3_object" "archivo" {
  for_each = local.archivos

  bucket       = aws_s3_bucket.sitio.id
  key          = each.value
  source       = "${local.dir}/${each.value}"
  etag         = filemd5("${local.dir}/${each.value}")
  content_type = lookup(local.mime, try(regex("\\.[^.]+$", each.value), ""), "application/octet-stream")
}

output "bucket" {
  value = aws_s3_bucket.sitio.id
}

output "objetos" {
  value = sort(keys(aws_s3_object.archivo))
}
```

**Paso 4: aplica y comprueba los tipos.**

```bash
terraform init && terraform apply
aws s3 ls "s3://$(terraform output -raw bucket)" --recursive
aws s3api head-object --bucket "$(terraform output -raw bucket)" --key css/estilos.css --query ContentType
# "text/css"
```

**Paso 5: modifica y elimina archivos.**

```bash
echo 'h1 { color: tomato; }' > sitio/css/estilos.css
rm sitio/js/app.js
terraform plan
# ~ aws_s3_object.archivo["css/estilos.css"] will be updated in-place
# - aws_s3_object.archivo["js/app.js"] will be destroyed
```

**Resultado esperado:** 5 objetos en el bucket (no se sube `.DS_Store`), cada uno con su `Content-Type`. Usar la ruta como clave del `for_each` hace que añadir, cambiar o borrar un archivo afecte solo a ese objeto. Reutilizarás esta carpeta en el ejercicio 73. Si el bucket usa cifrado SSE-KMS, el ETag deja de ser el MD5 del archivo: en ese caso usa `source_hash` en lugar de `etag`.

</details>

### 54. Funciones definidas por el provider

Desde Terraform 1.8, los providers pueden aportar funciones propias, que se llaman con la sintaxis `provider::<nombre>::<función>`. En `ej54/`:

1. Explora en la consola `provider::aws::arn_parse`, `provider::aws::arn_build` y `provider::aws::trim_iam_role_path`.
2. Crea una cola SQS y extrae de su ARN la cuenta y la región.
3. Crea un rol IAM con la ruta `/servicios/` y obtén su ARN **sin la ruta**.
4. Da al rol permiso de lectura sobre los parámetros `/tf-curso/app/*`, construyendo el ARN con `arn_build`.

**Documentación oficial:** [Funciones de providers](https://developer.hashicorp.com/terraform/language/functions) · [Llamadas a funciones](https://developer.hashicorp.com/terraform/language/expressions/function-calls) · [`arn_parse`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/functions/arn_parse) · [`arn_build`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/functions/arn_build) · [`trim_iam_role_path`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/functions/trim_iam_role_path)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: explora las funciones.** Las funciones del provider solo están disponibles después de `terraform init`, porque las aporta el binario del provider.

```bash
terraform init
terraform console
> provider::aws::arn_parse("arn:aws:sqs:us-east-1:123456789012:pedidos")
# { account_id = "123456789012", partition = "aws", region = "us-east-1", resource = "pedidos", service = "sqs" }
> provider::aws::arn_build("aws", "ssm", "us-east-1", "123456789012", "parameter/tf-curso/app/*")
# "arn:aws:ssm:us-east-1:123456789012:parameter/tf-curso/app/*"
> provider::aws::trim_iam_role_path("arn:aws:iam::123456789012:role/servicios/lector")
# "arn:aws:iam::123456789012:role/lector"
> exit
```

**Paso 2: descompón el ARN de una cola real.**

```hcl
resource "aws_sqs_queue" "cola" {
  name = "tf-curso-arn"
}

locals {
  arn_cola = provider::aws::arn_parse(aws_sqs_queue.cola.arn)
}
```

**Paso 3: crea el rol con ruta.** Algunas políticas basadas en recursos no aceptan ARN de rol con ruta; `trim_iam_role_path` resuelve ese caso.

```hcl
data "aws_iam_policy_document" "confianza" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["lambda.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "lector" {
  name               = "tf-curso-lector"
  path               = "/servicios/"
  assume_role_policy = data.aws_iam_policy_document.confianza.json
}
```

**Paso 4: construye el ARN del permiso.** La cuenta y la región salen de la cola, sin data sources adicionales.

```hcl
data "aws_iam_policy_document" "leer_parametros" {
  statement {
    actions = ["ssm:GetParameter", "ssm:GetParametersByPath"]
    resources = [
      provider::aws::arn_build(
        "aws", "ssm", local.arn_cola.region, local.arn_cola.account_id, "parameter/tf-curso/app/*"
      )
    ]
  }
}

resource "aws_iam_role_policy" "leer_parametros" {
  name   = "leer-parametros"
  role   = aws_iam_role.lector.id
  policy = data.aws_iam_policy_document.leer_parametros.json
}
```

**Paso 5: añade los outputs y aplica.**

```hcl
output "cuenta" {
  value = local.arn_cola.account_id
}

output "region" {
  value = local.arn_cola.region
}

output "rol_con_ruta" {
  value = aws_iam_role.lector.arn
}

output "rol_sin_ruta" {
  value = provider::aws::trim_iam_role_path(aws_iam_role.lector.arn)
}
```

```bash
terraform apply
terraform output
```

**Resultado esperado:** `rol_con_ruta` termina en `role/servicios/tf-curso-lector` y `rol_sin_ruta` en `role/tf-curso-lector`, y la política del rol apunta a `parameter/tf-curso/app/*` de tu cuenta. Las funciones del provider sustituyen a muchas expresiones con `split` y `regex` difíciles de leer.

</details>

### 55. El argumento `region` por recurso (provider de AWS 6.x)

Con la versión 6 del provider de AWS, la mayoría de los recursos y data sources aceptan un argumento `region` que sobrescribe la región del provider. En `ej55/`, **sin usar providers con alias**:

- Crea una cola SQS en `us-east-1`, `eu-west-1` y `ap-southeast-1` con un solo bloque `resource`.
- Guarda en cada región un parámetro SSM con la URL de la cola de esa región.
- Obtén las zonas de disponibilidad de cada región.

Después cambia una de las regiones y analiza el plan. Compara este enfoque con el del ejercicio 24.

**Documentación oficial:** [Guía: soporte de región por recurso](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/guides/enhanced-region-support) · [Guía de actualización a la versión 6](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/guides/version-6-upgrade) · [Meta-argumento `for_each`](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara las regiones.**

```hcl
variable "regiones" {
  type    = set(string)
  default = ["us-east-1", "eu-west-1", "ap-southeast-1"]
}
```

**Paso 2: crea una cola por región.** El provider sigue configurado en `us-east-1`; el argumento `region` decide dónde se crea cada instancia.

```hcl
resource "aws_sqs_queue" "cola" {
  for_each = var.regiones

  region = each.key
  name   = "tf-curso-multirregion"
}
```

**Paso 3: escribe el parámetro en la misma región que su cola.**

```hcl
resource "aws_ssm_parameter" "url" {
  for_each = var.regiones

  region = each.key
  name   = "/tf-curso/cola/url"
  type   = "String"
  value  = aws_sqs_queue.cola[each.key].url
}
```

**Paso 4: los data sources también aceptan `region`.**

```hcl
data "aws_availability_zones" "zonas" {
  for_each = var.regiones

  region = each.key
  state  = "available"
}

output "zonas" {
  value = { for r, z in data.aws_availability_zones.zonas : r => z.names }
}

output "urls" {
  value = { for r, q in aws_sqs_queue.cola : r => q.url }
}
```

**Paso 5: aplica y comprueba cada región.**

```bash
terraform init && terraform apply
aws ssm get-parameter --name /tf-curso/cola/url --region eu-west-1 --query Parameter.Value --output text
terraform state show 'aws_sqs_queue.cola["ap-southeast-1"]' | grep region
```

**Paso 6: cambia una región.** Sustituye `ap-southeast-1` por `sa-east-1`:

```bash
terraform plan
# - aws_sqs_queue.cola["ap-southeast-1"] will be destroyed
# + aws_sqs_queue.cola["sa-east-1"] will be created
```

Si en lugar de cambiar la clave cambias solo el valor de `region` de un recurso existente, Terraform lo marca como `must be replaced`: un recurso no se puede mover de región.

**Paso 7: compara con los alias.**

| | Alias (ej. 24) | Argumento `region` (ej. 55) |
| --- | --- | --- |
| Providers configurados | Uno por región | Uno |
| Varias regiones con `for_each` | No (un alias no es dinámico) | Sí |
| Credenciales distintas por región o cuenta | Sí | No: usa las del provider |
| Servicios globales (IAM, CloudFront) | No aplica | No aceptan `region` |

**Resultado esperado:** tres colas en tres regiones gestionadas con un solo bloque y una lista. Los alias siguen siendo necesarios cuando cambian las **credenciales** (otra cuenta, otro rol), como en el ejercicio 45.

</details>
### 56. Recuperar el state: copias, versiones en S3 y `force-unlock`

Usando el backend S3 del ejercicio 26 (con versionado activado), crea en `ej56/` dos parámetros SSM y practica tres situaciones de emergencia:

1. Haz una copia de seguridad del state remoto con `terraform state pull`.
2. **Simula un error humano**: elimina por accidente un recurso del state y recupéralo restaurando una versión anterior del state desde S3.
3. **Simula un bloqueo huérfano** (un proceso que muere con el state bloqueado) y libéralo con `force-unlock`.

**Documentación oficial:** [`terraform state pull`](https://developer.hashicorp.com/terraform/cli/commands/state/pull) · [`terraform state push`](https://developer.hashicorp.com/terraform/cli/commands/state/push) · [`terraform force-unlock`](https://developer.hashicorp.com/terraform/cli/commands/force-unlock) · [Bloqueo del state](https://developer.hashicorp.com/terraform/language/state/locking) · [Backend `s3`](https://developer.hashicorp.com/terraform/language/backend/s3)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el proyecto** con `key = "ej56/terraform.tfstate"` en el backend y dos recursos:

```hcl
resource "aws_ssm_parameter" "a" {
  name  = "/tf-curso/ej56/a"
  type  = "String"
  value = "uno"
}

resource "aws_ssm_parameter" "b" {
  name  = "/tf-curso/ej56/b"
  type  = "String"
  value = "dos"
}
```

```bash
terraform init && terraform apply
```

**Paso 2: haz una copia de seguridad.** `state pull` descarga el state remoto, sea cual sea el backend.

```bash
terraform state pull > backup-$(date +%Y%m%d-%H%M).tfstate
jq '.serial, .lineage' backup-*.tfstate
```

`serial` aumenta con cada escritura y `lineage` identifica el state desde su creación: Terraform los usa para no sobrescribir un state con otro más antiguo o ajeno.

**Paso 3: provoca el desastre.** Tras eliminar `b` del state, Terraform cree que no existe e intentará crearlo de nuevo.

```bash
terraform state rm aws_ssm_parameter.b
terraform plan
# + aws_ssm_parameter.b will be created   (y el apply fallaría: ParameterAlreadyExists)
```

**Paso 4: localiza la versión anterior en S3.** Cada escritura del state es una versión nueva del objeto.

```bash
BUCKET=tf-curso-estado-XXXXXXXX
aws s3api list-object-versions --bucket "$BUCKET" --prefix ej56/terraform.tfstate \
  --query 'Versions[].{id:VersionId,fecha:LastModified,actual:IsLatest}' --output table

aws s3api get-object --bucket "$BUCKET" --key ej56/terraform.tfstate \
  --version-id ID_DE_LA_VERSION_ANTERIOR anterior.tfstate
```

**Paso 5: restaura el state.** `state push` se niega a subir un state con un `serial` menor que el remoto; `-force` omite esa protección, así que úsalo solo cuando sepas exactamente qué estás restaurando.

```bash
terraform state push anterior.tfstate
# Error: Failed to write state: cannot import state with serial N over newer state with serial N+1
terraform state push -force anterior.tfstate
terraform plan   # No changes
```

Si solo falta un recurso y conoces su ID, la alternativa más segura es volver a importarlo con un bloque `import` (ejercicio 32): queda revisado en un plan.

**Paso 6: provoca un bloqueo huérfano.** Cambia el valor de `a` a `uno-bis` y, en una terminal, lanza un apply sin responder a la confirmación: mientras espera, mantiene el bloqueo.

```bash
# Terminal 1
terraform apply
```

En una segunda terminal:

```bash
terraform plan
# Error: Error acquiring the state lock
# Lock Info:
#   ID:        3f6c2a1e-...
#   Path:      tf-curso-estado-XXXXXXXX/ej56/terraform.tfstate
#   Operation: OperationTypeApply
aws s3 ls "s3://$BUCKET/ej56/"   # aparece terraform.tfstate.tflock
```

Mata el proceso de la terminal 1 sin dejarle liberar el bloqueo (`kill -9 <PID>`) y comprueba que el bloqueo sigue ahí.

**Paso 7: espera o libera.** `-lock-timeout` reintenta durante un tiempo, útil en CI cuando otro job está terminando. Si el proceso que bloqueaba ya no existe, libera el bloqueo con su ID.

```bash
terraform plan -lock-timeout=30s       # sigue fallando: nadie va a liberar el bloqueo
terraform force-unlock 3f6c2a1e-...    # pide confirmación
terraform plan                         # funciona
```

**Resultado esperado:** recuperas el recurso perdido sin tocar AWS y liberas un bloqueo huérfano. Las dos reglas: no uses `force-unlock` si existe la mínima posibilidad de que otro proceso siga escribiendo, y mantén siempre el versionado activado en el bucket del state.

</details>

### 57. Importación masiva con `import` y `for_each`

Crea **a mano** con la AWS CLI tres colas SQS (`tf-curso-legado-pedidos`, `tf-curso-legado-pagos` y `tf-curso-legado-envios`), como si vinieran de un sistema anterior. En `ej57/`, impórtalas todas con **un solo** bloque `import` con `for_each`, gestionándolas con un único recurso, y añádeles después etiquetas desde Terraform.

**Documentación oficial:** [Bloque `import`](https://developer.hashicorp.com/terraform/language/block/import) · [Importar recursos](https://developer.hashicorp.com/terraform/language/import) · [Generar configuración](https://developer.hashicorp.com/terraform/language/import/generating-configuration) · [`aws_sqs_queue`: importación](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea las colas fuera de Terraform.**

```bash
for c in pedidos pagos envios; do
  aws sqs create-queue --queue-name "tf-curso-legado-$c" \
    --attributes MessageRetentionPeriod=86400
done
```

**Paso 2: describe las colas en un mapa.** La clave del mapa será también la clave de cada instancia en el state.

```hcl
locals {
  colas = {
    pedidos = { retencion = 86400 }
    pagos   = { retencion = 86400 }
    envios  = { retencion = 86400 }
  }
}

data "aws_caller_identity" "actual" {}
data "aws_region" "actual" {}
```

**Paso 3: declara el import con `for_each`.** El ID de importación de una cola SQS es su URL. El `id` debe conocerse durante el plan, y los data sources lo están.

```hcl
import {
  for_each = local.colas
  to       = aws_sqs_queue.legado[each.key]
  id       = "https://sqs.${data.aws_region.actual.region}.amazonaws.com/${data.aws_caller_identity.actual.account_id}/tf-curso-legado-${each.key}"
}
```

**Paso 4: escribe el recurso.** `-generate-config-out` no admite bloques `import` con `for_each`; un truco es generar la configuración de una sola cola con un `import` simple y generalizarla a mano.

```hcl
resource "aws_sqs_queue" "legado" {
  for_each = local.colas

  name                      = "tf-curso-legado-${each.key}"
  message_retention_seconds = each.value.retencion
}
```

**Paso 5: planifica e importa.**

```bash
terraform init
terraform plan
# Plan: 3 to import, 0 to add, 0 to change, 0 to destroy.
terraform apply
terraform state list
# aws_sqs_queue.legado["envios"]
# aws_sqs_queue.legado["pagos"]
# aws_sqs_queue.legado["pedidos"]
```

Si el plan muestra cambios (`~ update in-place`) además de las importaciones, tu código no coincide con la realidad: ajústalo hasta que solo queden importaciones.

**Paso 6: gestiona las colas desde Terraform.** Añade etiquetas y aplica.

```hcl
  tags = {
    Origen  = "legado"
    Dominio = each.key
  }
```

```bash
terraform apply   # 0 to add, 3 to change, 0 to destroy
```

**Paso 7: limpia.** Puedes borrar el bloque `import`: una vez importados, ya no hace nada. Mantenerlo en el repositorio documenta de dónde salieron los recursos.

**Resultado esperado:** tres colas creadas fuera de Terraform pasan a gestionarse con un solo bloque `resource`, sin recrearse. `terraform destroy` las borra como cualquier otro recurso gestionado.

</details>

### 58. Detección de drift programada en CI

Añade al repositorio del ejercicio 50 un workflow que, **cada día laborable a las 7:00**, compruebe si la infraestructura real se ha desviado del state (*drift*) y, en ese caso, abra un *issue* en GitHub con el detalle.

Antes de automatizarlo, practica en local con una cola SQS cuyas etiquetas cambias a mano, y aprende a interpretar los códigos de salida de `terraform plan -detailed-exitcode`.

**Documentación oficial:** [`terraform plan`: `-detailed-exitcode` y `-refresh-only`](https://developer.hashicorp.com/terraform/cli/commands/plan) · [Ejecutar Terraform en automatización](https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform) · [Variables de entorno de la CLI](https://developer.hashicorp.com/terraform/cli/config/environment-variables)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea un recurso de prueba.**

```hcl
resource "aws_sqs_queue" "vigilada" {
  name = "tf-curso-vigilada"
  tags = { Entorno = "dev" }
}
```

```bash
terraform init && terraform apply
```

**Paso 2: entiende los códigos de salida.**

| Código | Significado con `-detailed-exitcode` |
| --- | --- |
| `0` | Sin cambios |
| `1` | Error |
| `2` | Hay cambios |

```bash
terraform plan -refresh-only -detailed-exitcode; echo "código: $?"   # 0
URL=$(aws sqs get-queue-url --queue-name tf-curso-vigilada --query QueueUrl --output text)
aws sqs tag-queue --queue-url "$URL" --tags Entorno=manual
terraform plan -refresh-only -detailed-exitcode; echo "código: $?"   # 2
```

Con `-refresh-only` solo detectas cambios **hechos fuera de Terraform**. Sin esa opción, el código 2 también aparecería por cambios en el código que aún no se han aplicado.

**Paso 3: escribe `scripts/drift.sh`.** El script no usa `set -e`, para que el código 2 no lo detenga antes de poder interpretarlo.

```bash
#!/usr/bin/env bash
set -uo pipefail

terraform plan -refresh-only -detailed-exitcode -input=false -lock=false -no-color > drift.txt
codigo=$?

case "$codigo" in
  0) echo "Sin drift" ;;
  2) echo "Drift detectado"; cat drift.txt ;;
  *) echo "Error al ejecutar el plan"; cat drift.txt ;;
esac
exit "$codigo"
```

`-lock=false` es aceptable aquí porque el plan no escribe el state y no debe bloquear un despliegue que coincida en el tiempo.

**Paso 4: crea el workflow** `.github/workflows/drift.yml`. Reutiliza el rol OIDC del ejercicio 50 (en un proyecto real, un rol de solo lectura).

```yaml
name: drift

on:
  schedule:
    - cron: "0 5 * * 1-5" # 7:00 en Madrid en verano (el cron va en UTC)
  workflow_dispatch: {}

permissions:
  id-token: write
  contents: read
  issues: write

defaults:
  run:
    working-directory: infra

jobs:
  drift:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.16.0"
          terraform_wrapper: false # para recibir el código de salida real

      - run: terraform init -input=false

      - id: plan
        run: |
          set +e
          bash ../scripts/drift.sh
          echo "codigo=$?" >> "$GITHUB_OUTPUT"

      - if: steps.plan.outputs.codigo == '2'
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          {
            echo '```'
            cat drift.txt
            echo '```'
          } > cuerpo.md
          gh issue create --title "Drift detectado $(date +%F)" --body-file cuerpo.md

      - if: steps.plan.outputs.codigo == '1'
        run: exit 1
```

**Paso 5: pruébalo.** Lanza el workflow a mano desde *Actions → drift → Run workflow* con la etiqueta todavía modificada.

**Paso 6: resuelve el drift.** Decide como en el ejercicio 25: o lo reviertes con `terraform apply`, o aceptas el valor real actualizando el código.

**Resultado esperado:** un issue con el plan que muestra `Entorno: "dev" -> "manual"`. `terraform_wrapper: false` es importante: el *wrapper* de `setup-terraform` puede ocultar el código de salida real del comando.

</details>

### 59. Guardarraíles sobre el plan en JSON

`terraform show -json` convierte un plan guardado en un documento JSON que puedes analizar con cualquier herramienta. En `ej59/`, escribe un script con `jq` que **rechace el plan** si:

1. Algún recurso se va a **destruir o reemplazar** (salvo que se ejecute con `PERMITIR_BORRADO=1`).
2. Algún recurso etiquetable que se crea o se modifica **no tiene la etiqueta `Owner`**, teniendo en cuenta también `default_tags`.
3. Algún bucket S3 nuevo tiene `force_destroy = true` en el entorno `prod`.

**Documentación oficial:** [Formato JSON de Terraform](https://developer.hashicorp.com/terraform/internals/json-format) · [`terraform show`](https://developer.hashicorp.com/terraform/cli/commands/show) · [`terraform plan`](https://developer.hashicorp.com/terraform/cli/commands/plan)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea una configuración con problemas a propósito.**

```hcl
variable "entorno" {
  type    = string
  default = "prod"
}

provider "aws" {
  region = "us-east-1"
  default_tags {
    tags = { Entorno = var.entorno }
  }
}

resource "aws_sqs_queue" "con_owner" {
  name = "tf-curso-con-owner"
  tags = { Owner = "equipo-backend" }
}

resource "aws_sqs_queue" "sin_owner" {
  name = "tf-curso-sin-owner"
}

resource "aws_s3_bucket" "datos" {
  bucket_prefix = "tf-curso-datos-"
  force_destroy = true
}
```

**Paso 2: genera el plan en JSON** y explora su estructura.

```bash
terraform init
terraform plan -out=tfplan
terraform show -json tfplan > plan.json
jq '.resource_changes[0] | {address, type, actions: .change.actions}' plan.json
jq '.variables.entorno.value' plan.json
```

Cada elemento de `resource_changes` tiene `address`, `type` y `change`, con `actions` (`["create"]`, `["update"]`, `["delete"]`, `["delete","create"]` en un reemplazo…), `before` y `after`.

**Paso 3: escribe `guardarrailes.sh`.**

```bash
#!/usr/bin/env bash
set -euo pipefail
PLAN=${1:-plan.json}
fallos=0

# 1. Destrucciones y reemplazos
borrados=$(jq -r '.resource_changes[]
  | select(.change.actions | index("delete"))
  | .address' "$PLAN")
if [[ -n "$borrados" && "${PERMITIR_BORRADO:-0}" != "1" ]]; then
  echo "ERROR: el plan destruye o reemplaza recursos:"; echo "$borrados"
  fallos=1
fi

# 2. Etiqueta Owner (tags_all ya incluye default_tags)
sin_owner=$(jq -r '.resource_changes[]
  | select(.change.actions | index("create") or index("update"))
  | select(.change.after | type == "object" and has("tags_all"))
  | select((.change.after.tags_all // {}) | has("Owner") | not)
  | .address' "$PLAN")
if [[ -n "$sin_owner" ]]; then
  echo "ERROR: recursos sin etiqueta Owner:"; echo "$sin_owner"
  fallos=1
fi

# 3. force_destroy en prod
entorno=$(jq -r '.variables.entorno.value // "dev"' "$PLAN")
peligrosos=$(jq -r '.resource_changes[]
  | select(.type == "aws_s3_bucket" and (.change.actions | index("create")))
  | select(.change.after.force_destroy == true)
  | .address' "$PLAN")
if [[ "$entorno" == "prod" && -n "$peligrosos" ]]; then
  echo "ERROR: buckets con force_destroy en prod:"; echo "$peligrosos"
  fallos=1
fi

[[ $fallos -eq 0 ]] && echo "Plan aceptado"
exit $fallos
```

**Paso 4: ejecútalo.**

```bash
chmod +x guardarrailes.sh
./guardarrailes.sh plan.json; echo "código: $?"
# ERROR: recursos sin etiqueta Owner: aws_s3_bucket.datos, aws_sqs_queue.sin_owner
# ERROR: buckets con force_destroy en prod: aws_s3_bucket.datos
# código: 1
```

**Paso 5: corrige y comprueba la regla de borrado.** Añade `Owner` a `default_tags`, pon `force_destroy = var.entorno != "prod"` y aplica. Después elimina `aws_sqs_queue.sin_owner` del código:

```bash
terraform plan -out=tfplan && terraform show -json tfplan > plan.json
./guardarrailes.sh plan.json                      # ERROR: el plan destruye ... sin_owner
PERMITIR_BORRADO=1 ./guardarrailes.sh plan.json   # Plan aceptado
```

**Paso 6: intégralo en CI.** En el workflow del ejercicio 50, añade tras el `plan`:

```yaml
      - run: terraform show -json tfplan > plan.json
      - run: bash ../scripts/guardarrailes.sh plan.json
```

**Resultado esperado:** el script detiene los planes que incumplen las reglas antes de llegar al `apply`. Es la misma idea que las herramientas de *policy as code* (OPA, Sentinel, Checkov), construida solo con el JSON que genera Terraform.

</details>

### 60. Depurar con `TF_LOG`

Reutiliza el rol `tf-curso-despliegue` del ejercicio 45, que solo tiene permisos sobre SQS. En `ej60/`, configura el provider para que asuma ese rol e intenta crear un topic SNS. A partir del error:

1. Activa los logs de Terraform y guárdalos en un archivo.
2. Separa los logs del núcleo de Terraform y los del provider.
3. Localiza en los logs la petición fallida a AWS y la identidad que la hizo.
4. Corrige el problema.

**Documentación oficial:** [Depurar Terraform](https://developer.hashicorp.com/terraform/internals/debugging) · [Variables de entorno de la CLI](https://developer.hashicorp.com/terraform/cli/config/environment-variables) · [Provider de AWS: `assume_role`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: provoca el error.** Un provider no puede depender de un data source que use ese mismo provider, así que el ID de la cuenta entra como variable.

```hcl
variable "cuenta" {
  type        = string
  description = "ID de tu cuenta de AWS (aws sts get-caller-identity)"
}

provider "aws" {
  region = "us-east-1"
  assume_role {
    role_arn     = "arn:aws:iam::${var.cuenta}:role/tf-curso-despliegue"
    session_name = "tf-curso-debug"
  }
}

resource "aws_sns_topic" "prueba" {
  name = "tf-curso-debug"
}
```

```bash
export TF_VAR_cuenta=$(aws sts get-caller-identity --query Account --output text)
terraform init && terraform apply
# Error: creating SNS Topic (tf-curso-debug): ... AuthorizationError:
# User: arn:aws:sts::123456789012:assumed-role/tf-curso-despliegue/tf-curso-debug
# is not authorized to perform: SNS:CreateTopic
```

**Paso 2: activa los logs.** Los niveles, de más a menos detalle, son `TRACE`, `DEBUG`, `INFO`, `WARN` y `ERROR`.

```bash
export TF_LOG=DEBUG
export TF_LOG_PATH=./terraform.log
terraform apply -auto-approve || true
unset TF_LOG TF_LOG_PATH
ls -lh terraform.log
```

**Paso 3: separa núcleo y provider.** Así reduces el ruido cuando el problema está en la comunicación con AWS.

```bash
TF_LOG_CORE=WARN TF_LOG_PROVIDER=DEBUG TF_LOG_PATH=./provider.log terraform plan
```

**Paso 4: busca la petición fallida.**

```bash
grep -n -i "AssumeRole" provider.log | head          # el provider asume el rol
grep -n "CreateTopic" terraform.log | head           # la llamada a la API de SNS
grep -n -i "AuthorizationError\|AccessDenied" terraform.log | head
```

En los logs del provider verás la acción de la API, el código HTTP (403), el identificador de la petición (`RequestId`), útil para buscarla en CloudTrail, y los reintentos que hace el SDK.

**Paso 5: corrige el problema.** Añade al rol del ejercicio 45 permisos sobre SNS, o elimina el bloque `assume_role` para desplegar con tu propia identidad, y vuelve a aplicar.

**Paso 6: protege los logs.** Los logs en nivel `DEBUG` o `TRACE` pueden contener valores sensibles (cuerpos de peticiones y respuestas). Añade `*.log` al `.gitignore` y bórralos al terminar.

**Resultado esperado:** sabes generar logs, filtrarlos por componente y encontrar la llamada exacta que falla. `TF_LOG=JSON` produce los mismos logs en formato JSON, cómodo de procesar con `jq`. Si Terraform se cuelga, también genera un `crash.log`, que es lo que piden al abrir una incidencia.

</details>
### 61. Caché de providers y mirror local

El provider de AWS ocupa varios cientos de MB y `terraform init` lo descarga en **cada** carpeta (`ej01/`, `ej02/`…). En este ejercicio:

1. Activa una caché compartida de providers y comprueba que el segundo `init` no descarga nada.
2. Crea un *mirror* local de providers con `terraform providers mirror` para varias plataformas.
3. Configura una CLI que instale los providers de HashiCorp **solo** desde ese mirror y comprueba que `init` funciona sin acceso al Registry.

**Documentación oficial:** [Archivo de configuración de la CLI](https://developer.hashicorp.com/terraform/cli/config/config-file) · [`terraform providers mirror`](https://developer.hashicorp.com/terraform/cli/commands/providers/mirror) · [Variables de entorno de la CLI](https://developer.hashicorp.com/terraform/cli/config/environment-variables) · [Lock file de dependencias](https://developer.hashicorp.com/terraform/language/files/dependency-lock)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea dos proyectos idénticos.** Cada uno con el `versions.tf` y el `providers.tf` del ejercicio 1 y este `main.tf`:

```hcl
resource "aws_ssm_parameter" "cache" {
  name  = "/tf-curso/ej61"
  type  = "String"
  value = "cache"
}
```

```bash
mkdir -p ej61/a ej61/b   # copia los tres archivos en cada carpeta
du -sh ej61/a/.terraform 2>/dev/null || echo "aún sin inicializar"
```

**Paso 2: activa la caché.** Puede hacerse con una variable de entorno o en el archivo de configuración de la CLI (`~/.terraformrc` en Linux y macOS, `%APPDATA%\terraform.rc` en Windows).

```bash
mkdir -p "$HOME/.terraform.d/plugin-cache"
export TF_PLUGIN_CACHE_DIR="$HOME/.terraform.d/plugin-cache"

cd ej61/a && time terraform init   # descarga el provider y lo guarda en la caché
cd ../b && time terraform init     # lo enlaza desde la caché: mucho más rápido
ls -l .terraform/providers/registry.terraform.io/hashicorp/aws/*/*/
# ... -> /home/tu-usuario/.terraform.d/plugin-cache/registry.terraform.io/hashicorp/aws/...
```

Equivalente permanente en `~/.terraformrc`:

```hcl
plugin_cache_dir = "$HOME/.terraform.d/plugin-cache"
```

La caché respeta el lock file: si `.terraform.lock.hcl` no contiene el hash del paquete de tu plataforma, Terraform lo descarga igualmente. Por eso conviene generar hashes para todas las plataformas (ejercicio 44).

**Paso 3: crea el mirror.** Se genera desde un proyecto inicializado y descarga los providers que necesita, para las plataformas indicadas.

```bash
cd ../a
terraform providers mirror \
  -platform=linux_amd64 \
  -platform=darwin_arm64 \
  "$HOME/terraform-mirror"
find "$HOME/terraform-mirror" -maxdepth 4
```

**Paso 4: configura una CLI que use solo el mirror.** Escríbela en un archivo aparte, para no tocar tu configuración global, y actívala con `TF_CLI_CONFIG_FILE`.

`~/terraform-offline.tfrc`:

```hcl
provider_installation {
  filesystem_mirror {
    path    = "/home/tu-usuario/terraform-mirror"
    include = ["registry.terraform.io/hashicorp/*"]
  }
  direct {
    exclude = ["registry.terraform.io/hashicorp/*"]
  }
}
```

**Paso 5: comprueba que no usa el Registry.**

```bash
unset TF_PLUGIN_CACHE_DIR
cd ../b && rm -rf .terraform
TF_CLI_CONFIG_FILE="$HOME/terraform-offline.tfrc" terraform init
# - Installing hashicorp/aws v6.x.x...
# - Installed hashicorp/aws v6.x.x (unauthenticated)
```

`unauthenticated` indica que el paquete viene de un mirror local y no del Registry firmado. La comprobación la hace el lock file: si el paquete del mirror no coincide con los hashes registrados, `init` falla.

**Resultado esperado:** el segundo `init` tarda segundos y la carpeta `.terraform` solo contiene enlaces. Con el mirror puedes trabajar en entornos sin salida a Internet o con un registro interno: es el mismo mecanismo que usan muchas empresas para controlar qué providers se permiten.

</details>

### 62. Archivos override y `-chdir`

En `ej62/`, crea una cola SQS con una retención de 4 días y un `visibility_timeout_seconds` de 30. Después, **sin modificar `main.tf`**:

1. Crea un archivo `override.tf` que cambie la retención a 60 segundos y añada una etiqueta, y analiza el plan.
2. Crea un archivo `local_override.tf` y averigua en qué orden se aplican los overrides.
3. Ejecuta todos los comandos desde la carpeta padre con `-chdir`.

Explica cuándo tiene sentido usar overrides y por qué no conviene subirlos al repositorio.

**Documentación oficial:** [Archivos override](https://developer.hashicorp.com/terraform/language/files/override) · [Opción `-chdir`](https://developer.hashicorp.com/terraform/cli/commands) · [Archivos y directorios](https://developer.hashicorp.com/terraform/language/files)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la configuración base** en `main.tf`.

```hcl
resource "aws_sqs_queue" "cola" {
  name                       = "tf-curso-override"
  message_retention_seconds  = 345600
  visibility_timeout_seconds = 30
}

output "retencion" {
  value = aws_sqs_queue.cola.message_retention_seconds
}
```

**Paso 2: ejecuta desde la carpeta padre.** `-chdir` va antes del subcomando y hace que Terraform trabaje como si estuviera en esa carpeta.

```bash
cd ..
terraform -chdir=ej62 init
terraform -chdir=ej62 apply
```

**Paso 3: crea `ej62/override.tf`.** Un override no se suma a la configuración: **fusiona** cada bloque con el bloque del mismo tipo y nombre, argumento a argumento.

```hcl
resource "aws_sqs_queue" "cola" {
  message_retention_seconds = 60
  tags = {
    Override = "si"
  }
}
```

```bash
terraform -chdir=ej62 plan
# ~ message_retention_seconds = 345600 -> 60
# + tags = { "Override" = "si" }
# visibility_timeout_seconds no cambia: se conserva el valor de main.tf
```

**Paso 4: añade un segundo override** `ej62/local_override.tf`. Los archivos `override.tf` y `*_override.tf` se procesan en orden alfabético después de los normales, así que este gana a `override.tf`.

```hcl
resource "aws_sqs_queue" "cola" {
  message_retention_seconds = 120
}
```

```bash
terraform -chdir=ej62 plan   # message_retention_seconds = 345600 -> 120
```

**Paso 5: comprueba que un override no puede crear bloques.** Añade a `override.tf` un recurso que no exista en los archivos normales:

```hcl
resource "aws_sqs_queue" "nueva" {
  name = "tf-curso-nueva"
}
```

```bash
terraform -chdir=ej62 validate
# Error: Missing base resource ... There is no aws_sqs_queue resource named "nueva"
```

Elimina ese bloque.

**Paso 6: protege el repositorio.** Añade al `.gitignore`:

```gitignore
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

**Resultado esperado:** la retención final la decide `local_override.tf` (120). Los overrides sirven para ajustes **locales y temporales** (apuntar a otra región o probar un valor), o para herramientas que generan JSON. En el repositorio dificultan la lectura, porque el valor real de un argumento ya no está donde se declara.

</details>

### 63. Módulos multi-región con `configuration_aliases`

Crea en `ej63/modules/parametro-replicado/` un módulo que guarde el mismo parámetro SSM en dos regiones. El módulo **no debe configurar providers**: el proyecto raíz le pasa el de la región principal y el de la secundaria.

Después crea una segunda versión del módulo que use el argumento `region` del provider 6.x (ejercicio 55) y compara: ¿cuál de las dos admite `for_each` sobre una lista de regiones?

**Documentación oficial:** [Providers en módulos](https://developer.hashicorp.com/terraform/language/modules/develop/providers) · [Bloque `module`: argumento `providers`](https://developer.hashicorp.com/terraform/language/block/module) · [Requisitos de providers](https://developer.hashicorp.com/terraform/language/providers/requirements)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara los providers que espera el módulo** en `modules/parametro-replicado/versions.tf`. `configuration_aliases` anuncia que necesita una configuración adicional llamada `aws.secundaria`.

```hcl
terraform {
  required_providers {
    aws = {
      source                = "hashicorp/aws"
      version               = ">= 6.0"
      configuration_aliases = [aws.secundaria]
    }
  }
}
```

**Paso 2: escribe el módulo** en `modules/parametro-replicado/main.tf`.

```hcl
variable "nombre" {
  type = string
}

variable "valor" {
  type = string
}

resource "aws_ssm_parameter" "principal" {
  name  = var.nombre
  type  = "String"
  value = var.valor
}

resource "aws_ssm_parameter" "secundario" {
  provider = aws.secundaria

  name  = var.nombre
  type  = "String"
  value = var.valor
}

output "arns" {
  value = [aws_ssm_parameter.principal.arn, aws_ssm_parameter.secundario.arn]
}
```

**Paso 3: configura los providers en la raíz** (`ej63/providers.tf`).

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "irlanda"
  region = "eu-west-1"
}
```

**Paso 4: llama al módulo pasando los providers.** La clave es el nombre dentro del módulo; el valor, el provider de la raíz.

```hcl
module "config" {
  source = "./modules/parametro-replicado"

  providers = {
    aws            = aws
    aws.secundaria = aws.irlanda
  }

  nombre = "/tf-curso/ej63/version"
  valor  = "1.4.2"
}

output "arns" {
  value = module.config.arns
}
```

```bash
terraform init && terraform apply
# arns = ["arn:aws:ssm:us-east-1:...", "arn:aws:ssm:eu-west-1:..."]
```

**Paso 5: comprueba el error sin el mapeo.** Elimina el argumento `providers` y ejecuta `terraform validate`: Terraform exige que le pases `aws.secundaria`, porque el módulo no puede deducirlo.

**Paso 6: crea la versión con `region`** en `modules/parametro-multirregion/main.tf`. No necesita `configuration_aliases`.

```hcl
variable "nombre" {
  type = string
}

variable "valor" {
  type = string
}

variable "region" {
  type = string
}

resource "aws_ssm_parameter" "this" {
  region = var.region
  name   = var.nombre
  type   = "String"
  value  = var.valor
}
```

**Paso 7: úsala con `for_each`.** El mapeo `providers` de un módulo tiene que ser estático, así que con alias no podrías iterar sobre regiones.

```hcl
module "config_n" {
  source   = "./modules/parametro-multirregion"
  for_each = toset(["us-east-1", "eu-west-1", "eu-central-1"])

  region = each.key
  nombre = "/tf-curso/ej63/version-n"
  valor  = "1.4.2"
}
```

**Resultado esperado:** dos formas de desplegar en varias regiones desde un módulo. Con el provider 6.x, `region` es la opción más sencilla dentro de una misma cuenta; `configuration_aliases` sigue siendo la forma de pasar a un módulo providers con **credenciales distintas** (otra cuenta, otro rol). Nunca declares bloques `provider` dentro de un módulo reutilizable: impide usar `count`, `for_each` y `depends_on` en él.

</details>

### 64. Módulos robustos: `nullable`, precondiciones en outputs y módulos opcionales

Crea en `ej64/modules/topic-notificaciones/` un módulo para topics SNS con una interfaz difícil de usar mal:

- `nombre` (obligatorio, validado), `fifo` (por defecto `false`), `emails` (lista que **nunca** es `null`) y `cola_arn` (opcional, para suscribir una cola SQS).
- Los topics FIFO no admiten email: la combinación debe rechazarse al validar las variables.
- Una política del topic que solo permita publicar a la propia cuenta.
- Un output con precondición que garantice que un topic FIFO termina en `.fifo`.

En la raíz, haz que el módulo sea **opcional** con `count` y consume su output de forma segura.

**Documentación oficial:** [Bloque `variable`: `nullable` y `validation`](https://developer.hashicorp.com/terraform/language/block/variable) · [Bloque `output`: `precondition`](https://developer.hashicorp.com/terraform/language/block/output) · [Bloque `module`: `count`](https://developer.hashicorp.com/terraform/language/block/module) · [`aws_sns_topic_subscription`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_subscription)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: define las variables** en `modules/topic-notificaciones/variables.tf`. Con `nullable = false`, si alguien pasa `emails = null` el módulo recibe el valor por defecto en lugar de `null`.

```hcl
variable "nombre" {
  type        = string
  description = "Nombre del topic, sin el sufijo .fifo"

  validation {
    condition     = can(regex("^[a-zA-Z0-9_-]{1,251}$", var.nombre))
    error_message = "El nombre solo admite letras, números, guiones y guiones bajos."
  }
}

variable "fifo" {
  type    = bool
  default = false
}

variable "emails" {
  type     = list(string)
  default  = []
  nullable = false

  validation {
    condition     = !(var.fifo && length(var.emails) > 0)
    error_message = "Los topics FIFO no admiten suscripciones de email."
  }
}

variable "cola_arn" {
  type        = string
  default     = null
  description = "ARN de una cola SQS que se suscribirá al topic"
}
```

**Paso 2: crea los recursos** en `modules/topic-notificaciones/main.tf`.

```hcl
data "aws_caller_identity" "actual" {}

locals {
  nombre = var.fifo ? "${var.nombre}.fifo" : var.nombre
}

resource "aws_sns_topic" "this" {
  name       = local.nombre
  fifo_topic = var.fifo
}

resource "aws_sns_topic_policy" "this" {
  arn = aws_sns_topic.this.arn
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid       = "SoloMiCuenta"
      Effect    = "Allow"
      Principal = { AWS = "*" }
      Action    = "SNS:Publish"
      Resource  = aws_sns_topic.this.arn
      Condition = {
        StringEquals = { "AWS:SourceOwner" = data.aws_caller_identity.actual.account_id }
      }
    }]
  })
}

resource "aws_sns_topic_subscription" "email" {
  for_each  = toset(var.emails)
  topic_arn = aws_sns_topic.this.arn
  protocol  = "email"
  endpoint  = each.value
}

resource "aws_sns_topic_subscription" "cola" {
  count                = var.cola_arn == null ? 0 : 1
  topic_arn            = aws_sns_topic.this.arn
  protocol             = "sqs"
  endpoint             = var.cola_arn
  raw_message_delivery = true
}
```

**Paso 3: define los outputs** en `modules/topic-notificaciones/outputs.tf`. Una precondición en un output es una garantía para quien consume el módulo: si no se cumple, falla el plan del módulo y no el de quien lo usa.

```hcl
output "arn" {
  description = "ARN del topic"
  value       = aws_sns_topic.this.arn

  precondition {
    condition     = !var.fifo || endswith(aws_sns_topic.this.name, ".fifo")
    error_message = "Un topic FIFO debe terminar en .fifo."
  }
}

output "nombre" {
  value = aws_sns_topic.this.name
}

output "num_emails" {
  value = length(aws_sns_topic_subscription.email)
}
```

**Paso 4: usa el módulo de forma opcional en la raíz.** `one()` sobre el splat devuelve `null` si el módulo no se crea, en lugar de un error de índice.

```hcl
variable "crear_alertas" {
  type    = bool
  default = true
}

module "alertas" {
  source = "./modules/topic-notificaciones"
  count  = var.crear_alertas ? 1 : 0

  nombre = "tf-curso-alertas"
  emails = null # gracias a nullable = false, equivale a []
}

module "eventos" {
  source = "./modules/topic-notificaciones"
  nombre = "tf-curso-eventos"
  fifo   = true
}

output "alertas_arn" {
  value = one(module.alertas[*].arn)
}

output "eventos" {
  value = module.eventos.nombre
}
```

**Paso 5: aplica y prueba los límites.**

```bash
terraform init && terraform apply
terraform output   # eventos = "tf-curso-eventos.fifo"

terraform apply -var="crear_alertas=false"
terraform output alertas_arn   # null, sin errores
```

Prueba la validación cruzada añadiendo `emails = ["tu@correo.com"]` a `module.eventos`:

```bash
terraform plan
# Error: Invalid value for variable ... Los topics FIFO no admiten suscripciones de email.
```

**Paso 6: evita `depends_on` en módulos.** `depends_on = [module.alertas]` en otro módulo hace que **todo** ese módulo espere, y que sus data sources se lean durante el apply y no en el plan, con lo que el plan muestra más valores `(known after apply)` de los necesarios. Prefiere pasar outputs como variables: la dependencia queda implícita y precisa.

**Resultado esperado:** un módulo cuyos errores aparecen en `plan` con mensajes claros y que puede activarse o desactivarse con una variable. Probarás este mismo módulo en el ejercicio 65.

</details>

### 65. Pruebas avanzadas: módulos auxiliares, encadenar `run` y `override_data`

Escribe pruebas para el módulo `topic-notificaciones` del ejercicio 64:

1. **Integración** (`tests/integracion.tftest.hcl`): un módulo auxiliar crea una cola SQS, el módulo bajo prueba la suscribe al topic, y otro módulo auxiliar comprueba con data sources que el topic existe de verdad en AWS.
2. **Unitaria con mocks** (`tests/unitaria.tftest.hcl`): sin credenciales, fija la cuenta devuelta por `aws_caller_identity` con `override_data` y comprueba que la política del topic la usa.
3. Comprueba que la precondición y la validación cruzada fallan cuando deben.

**Documentación oficial:** [Probar la configuración](https://developer.hashicorp.com/terraform/language/tests) · [Mocks y overrides](https://developer.hashicorp.com/terraform/language/tests/mocking) · [Archivos de test](https://developer.hashicorp.com/terraform/language/files/tests) · [`terraform test`](https://developer.hashicorp.com/terraform/cli/commands/test)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el módulo auxiliar de preparación** en `modules/topic-notificaciones/tests/setup/main.tf`.

```hcl
resource "aws_sqs_queue" "destino" {
  name_prefix = "tf-test-destino-"
}

output "cola_arn" {
  value = aws_sqs_queue.destino.arn
}
```

**Paso 2: crea el módulo auxiliar de verificación** en `tests/verificar/main.tf`. Lee el topic con data sources, como lo haría cualquier otro proyecto.

```hcl
variable "nombre" {
  type = string
}

data "aws_sns_topic" "t" {
  name = var.nombre
}

output "arn" {
  value = data.aws_sns_topic.t.arn
}
```

**Paso 3: encadena los `run`** en `tests/integracion.tftest.hcl`. Cada `run` puede usar los outputs de los anteriores con `run.<nombre>.<output>`; los `run` sin bloque `module` prueban el módulo de la carpeta actual.

```hcl
provider "aws" {
  region = "us-east-1"
}

run "setup" {
  module {
    source = "./tests/setup"
  }
}

run "topic_con_cola" {
  variables {
    nombre   = "tf-test-integracion"
    cola_arn = run.setup.cola_arn
  }

  assert {
    condition     = length(aws_sns_topic_subscription.cola) == 1
    error_message = "Debería existir la suscripción de la cola."
  }

  assert {
    condition     = aws_sns_topic_subscription.cola[0].endpoint == run.setup.cola_arn
    error_message = "La suscripción no apunta a la cola de setup."
  }
}

run "verificar_en_aws" {
  module {
    source = "./tests/verificar"
  }

  variables {
    nombre = run.topic_con_cola.nombre
  }

  assert {
    condition     = output.arn == run.topic_con_cola.arn
    error_message = "El topic leído desde AWS no coincide con el creado."
  }
}
```

**Paso 4: escribe las pruebas con mocks** en `tests/unitaria.tftest.hcl`. `override_data` fija el resultado de un data source concreto.

```hcl
mock_provider "aws" {}

override_data {
  target = data.aws_caller_identity.actual
  values = {
    account_id = "111122223333"
  }
}

variables {
  nombre = "tf-mock"
}

run "politica_usa_la_cuenta" {
  command = apply

  assert {
    condition     = jsondecode(aws_sns_topic_policy.this.policy).Statement[0].Condition.StringEquals["AWS:SourceOwner"] == "111122223333"
    error_message = "La política debería restringir la publicación a la cuenta 111122223333."
  }
}

run "fifo_anade_sufijo" {
  command = apply

  variables {
    fifo = true
  }

  assert {
    condition     = aws_sns_topic.this.name == "tf-mock.fifo"
    error_message = "Un topic FIFO debe llamarse tf-mock.fifo."
  }
}

run "fifo_rechaza_emails" {
  command = plan

  variables {
    fifo   = true
    emails = ["a@example.com"]
  }

  expect_failures = [var.emails]
}
```

En el mock, el nombre del topic viene de la configuración, así que es `tf-mock.fifo`; los atributos calculados por AWS (como el ARN) serían aleatorios.

**Paso 5: ejecuta las pruebas.**

```bash
cd modules/topic-notificaciones
terraform init
env -u AWS_PROFILE -u AWS_ACCESS_KEY_ID -u AWS_SECRET_ACCESS_KEY \
  terraform test -filter=tests/unitaria.tftest.hcl
terraform test -filter=tests/integracion.tftest.hcl -verbose
```

`-verbose` muestra el plan o el state de cada `run`. Al terminar, `terraform test` destruye los recursos en orden inverso: primero los del módulo bajo prueba y al final la cola de `setup`.

**Resultado esperado:** las pruebas unitarias pasan en segundos sin cuenta de AWS, y la de integración demuestra que el módulo funciona con recursos reales creados por otro módulo. Los módulos auxiliares de `tests/` no forman parte del módulo publicado: solo existen para las pruebas.

</details>
### 66. Secretos de AWS sin pasar por el state: Secrets Manager efímero

Amplía el patrón del ejercicio 41 con Secrets Manager, en dos proyectos:

1. `ej66/productor/`: genera una contraseña con `ephemeral "random_password"` y guárdala en un secreto de Secrets Manager como JSON (`{"usuario": "app", "password": "..."}`) usando el argumento write-only `secret_string_wo`.
2. `ej66/consumidor/`: **lee** el secreto con el recurso efímero `aws_secretsmanager_secret_version` y copia solo la contraseña a un parámetro SSM `SecureString` con `value_wo`.

Comprueba que la contraseña no aparece en ninguno de los dos states, y observa qué error da Terraform si intentas usar el valor efímero en un argumento normal.

**Coste:** cada secreto de Secrets Manager cuesta unos 0,40 USD al mes, prorrateado por horas. Bórralo al terminar.

**Documentación oficial:** [Valores efímeros](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/ephemeral) · [Argumentos write-only](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only) · [`aws_secretsmanager_secret_version`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret_version) · [Recurso efímero `aws_secretsmanager_secret_version`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/ephemeral-resources/secretsmanager_secret_version)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: prepara el productor.** Usa el `versions.tf` del ejercicio 41 (providers `aws` y `random`).

```hcl
variable "version_secreto" {
  type    = number
  default = 1
}

ephemeral "random_password" "app" {
  length  = 24
  special = false
}

resource "aws_secretsmanager_secret" "app" {
  name                    = "tf-curso/app/db"
  recovery_window_in_days = 0 # borrado inmediato en laboratorio
}
```

**Paso 2: guarda el secreto con un argumento write-only.** `jsonencode` de un valor efímero también es efímero, así que puede ir a `secret_string_wo`.

```hcl
resource "aws_secretsmanager_secret_version" "app" {
  secret_id = aws_secretsmanager_secret.app.id
  secret_string_wo = jsonencode({
    usuario  = "app"
    password = ephemeral.random_password.app.result
  })
  secret_string_wo_version = var.version_secreto
}

output "secreto_arn" {
  value = aws_secretsmanager_secret.app.arn
}
```

```bash
cd ej66/productor
terraform init && terraform apply
```

**Paso 3: lee el secreto en el consumidor.** El recurso efímero se lee en cada ejecución y su valor nunca se guarda.

```hcl
ephemeral "aws_secretsmanager_secret_version" "app" {
  secret_id = "tf-curso/app/db"
}

locals {
  credenciales = jsondecode(ephemeral.aws_secretsmanager_secret_version.app.secret_string)
}

resource "aws_ssm_parameter" "password" {
  name             = "/tf-curso/app/db-password"
  type             = "SecureString"
  value_wo         = local.credenciales.password
  value_wo_version = 1
}
```

Un local calculado a partir de un valor efímero también es efímero.

**Paso 4: provoca el error.** Añade temporalmente este recurso:

```hcl
resource "aws_ssm_parameter" "mal" {
  name  = "/tf-curso/app/mal"
  type  = "SecureString"
  value = local.credenciales.password
}
```

```bash
terraform plan
# Error: Invalid use of ephemeral value
# Ephemeral values are not valid for "value", because it is not a write-only attribute
```

Elimínalo y aplica.

```bash
cd ../consumidor
terraform init && terraform apply
```

**Paso 5: comprueba ambos states.**

```bash
PASS=$(aws ssm get-parameter --name /tf-curso/app/db-password --with-decryption --query Parameter.Value --output text)
grep -c "$PASS" ../productor/terraform.tfstate terraform.tfstate
# ../productor/terraform.tfstate:0
# terraform.tfstate:0
```

**Paso 6: rota.** En el productor, `terraform apply -var="version_secreto=2"` genera y guarda una contraseña nueva. Para propagarla, sube `value_wo_version` en el consumidor y vuelve a aplicar.

**Resultado esperado:** la contraseña existe en Secrets Manager y en SSM, pero en ningún archivo de Terraform. Es el patrón que usarás con las bases de datos del ejercicio 90 (`password_wo`), aunque allí también existe la opción de que sea RDS quien gestione la contraseña.

</details>

### 67. Data sources con filtros: descubrir infraestructura existente

En `ej67/`, sin escribir ningún ID a mano, obtén con data sources:

- La VPC por defecto y sus subredes por defecto (una por zona).
- La última AMI de Amazon Linux 2023 para `x86_64` de **dos formas**: con `aws_ami` y con el parámetro público de SSM.
- El ARN de la política administrada `AmazonSSMManagedInstanceCore`.
- La lista de prefijos administrada de CloudFront (`com.amazonaws.global.cloudfront.origin-facing`).

Con estos datos, crea un security group en la VPC por defecto que solo acepte HTTPS desde CloudFront. Observa también qué ocurre cuando un data source no encuentra nada.

**Documentación oficial:** [Data sources](https://developer.hashicorp.com/terraform/language/data-sources) · [`aws_ami`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ami) · [`aws_subnets`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/subnets) · [`aws_ssm_parameter` (data)](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ssm_parameter) · [`aws_ec2_managed_prefix_list`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/ec2_managed_prefix_list) · [`aws_iam_policy` (data)](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: localiza la red por defecto.** Los filtros de `aws_subnets` usan los mismos nombres que la API de EC2 (`describe-subnets`).

```hcl
data "aws_vpc" "defecto" {
  default = true
}

data "aws_subnets" "defecto" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.defecto.id]
  }
  filter {
    name   = "default-for-az"
    values = ["true"]
  }
}
```

**Paso 2: busca la AMI de dos formas.**

```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
  filter {
    name   = "architecture"
    values = ["x86_64"]
  }
}

data "aws_ssm_parameter" "al2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}
```

El parámetro de SSM lo mantiene AWS y es más fiable que un filtro por nombre. En los dos casos el valor cambia cuando sale una AMI nueva, y una instancia que lo use se **reemplazaría**: fíjalo o usa `ignore_changes = [ami]` (lo verás en el ejercicio 86).

**Paso 3: obtén la política y la lista de prefijos.**

```hcl
data "aws_iam_policy" "ssm_core" {
  name = "AmazonSSMManagedInstanceCore"
}

data "aws_ec2_managed_prefix_list" "cloudfront" {
  name = "com.amazonaws.global.cloudfront.origin-facing"
}
```

**Paso 4: crea el security group.** Una lista de prefijos en una regla equivale a todos sus rangos, y AWS la mantiene actualizada.

```hcl
resource "aws_security_group" "desde_cloudfront" {
  name        = "tf-curso-desde-cloudfront"
  description = "Solo HTTPS desde CloudFront"
  vpc_id      = data.aws_vpc.defecto.id
}

resource "aws_vpc_security_group_ingress_rule" "https_cloudfront" {
  security_group_id = aws_security_group.desde_cloudfront.id
  prefix_list_id    = data.aws_ec2_managed_prefix_list.cloudfront.id
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
}
```

**Paso 5: añade los outputs y aplica.**

```hcl
output "vpc" {
  value = data.aws_vpc.defecto.id
}

output "subredes" {
  value = data.aws_subnets.defecto.ids
}

output "ami_filtro" {
  value = data.aws_ami.al2023.id
}

output "ami_ssm" {
  value     = nonsensitive(data.aws_ssm_parameter.al2023.value)
  sensitive = false
}

output "politica_ssm" {
  value = data.aws_iam_policy.ssm_core.arn
}
```

```bash
terraform init && terraform apply
terraform output
```

`ami_filtro` y `ami_ssm` deberían coincidir. El valor de un parámetro SSM leído con el data source se marca como sensible aunque sea público; `nonsensitive` lo desmarca cuando sabes que no es secreto.

**Paso 6: provoca un resultado vacío.** Cambia el filtro de la AMI a `al2023-ami-1999.*` y ejecuta `terraform plan`:

```bash
# Error: Your query returned no results. Please change your search criteria and try again.
```

Un data source que no encuentra nada **falla**, lo que detiene el plan antes de crear nada mal configurado. Los data sources en plural (`aws_subnets`, `aws_vpcs`) devuelven una lista vacía: compruébala con una precondición si necesitas al menos un elemento.

**Resultado esperado:** un security group que solo admite tráfico de CloudFront, construido sin un solo ID escrito a mano. El mismo código funciona en otra cuenta o región.

</details>

### 68. Backend centralizado: una cuenta para los states, `assume_role` y KMS

En empresas con muchas cuentas, los states suelen guardarse en una cuenta central. Simúlalo dentro de tu cuenta de laboratorio:

1. `ej68/central/`: crea una clave KMS para los states, un bucket cifrado con ella y un rol `tf-curso-estado` que **solo** pueda leer y escribir bajo el prefijo `equipos/pagos/`.
2. `ej68/pagos/`: configura un backend S3 que asuma ese rol y cifre el state con la clave KMS. El provider de AWS sigue usando tus credenciales.
3. Comprueba que el equipo de pagos no puede escribir su state fuera de su prefijo.

**Coste:** una clave KMS cuesta 1 USD al mes, prorrateado. Al destruirla queda programada para borrarse en 7 días.

**Documentación oficial:** [Backend `s3`: `assume_role`, `kms_key_id`](https://developer.hashicorp.com/terraform/language/backend/s3) · [`aws_kms_key`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/kms_key) · [`aws_s3_bucket_server_side_encryption_configuration`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_server_side_encryption_configuration)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la clave y el bucket** en `central/main.tf`.

```hcl
data "aws_caller_identity" "actual" {}

resource "aws_kms_key" "estado" {
  description             = "Cifrado de los states de Terraform"
  enable_key_rotation     = true
  deletion_window_in_days = 7
}

resource "aws_kms_alias" "estado" {
  name          = "alias/tf-curso-estado"
  target_key_id = aws_kms_key.estado.key_id
}

resource "aws_s3_bucket" "estado" {
  bucket_prefix = "tf-curso-estado-central-"
  force_destroy = true # solo en laboratorio
}

resource "aws_s3_bucket_versioning" "estado" {
  bucket = aws_s3_bucket.estado.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "estado" {
  bucket = aws_s3_bucket.estado.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.estado.arn
    }
    bucket_key_enabled = true
  }
}

resource "aws_s3_bucket_public_access_block" "estado" {
  bucket                  = aws_s3_bucket.estado.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

**Paso 2: crea el rol del equipo.** El backend S3 con `use_lockfile` necesita leer, escribir y borrar el state y su archivo `.tflock`, listar el bucket y usar la clave KMS.

```hcl
data "aws_iam_policy_document" "confianza" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "AWS"
      identifiers = ["arn:aws:iam::${data.aws_caller_identity.actual.account_id}:root"]
    }
  }
}

data "aws_iam_policy_document" "estado_pagos" {
  statement {
    actions   = ["s3:ListBucket"]
    resources = [aws_s3_bucket.estado.arn]
    condition {
      test     = "StringLike"
      variable = "s3:prefix"
      values   = ["equipos/pagos/*"]
    }
  }

  statement {
    actions   = ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"]
    resources = ["${aws_s3_bucket.estado.arn}/equipos/pagos/*"]
  }

  statement {
    actions   = ["kms:Encrypt", "kms:Decrypt", "kms:GenerateDataKey"]
    resources = [aws_kms_key.estado.arn]
  }
}

resource "aws_iam_role" "estado" {
  name               = "tf-curso-estado"
  assume_role_policy = data.aws_iam_policy_document.confianza.json
}

resource "aws_iam_role_policy" "estado" {
  name   = "estado-pagos"
  role   = aws_iam_role.estado.id
  policy = data.aws_iam_policy_document.estado_pagos.json
}

output "bucket" {
  value = aws_s3_bucket.estado.id
}

output "kms_key_arn" {
  value = aws_kms_key.estado.arn
}

output "rol_arn" {
  value = aws_iam_role.estado.arn
}
```

```bash
cd ej68/central
terraform init && terraform apply
```

**Paso 3: configura el backend del equipo** en `pagos/backend.tf`. En el backend, `assume_role` es un argumento de tipo objeto; las credenciales del backend son independientes de las del provider.

```hcl
terraform {
  backend "s3" {
    bucket       = "tf-curso-estado-central-XXXXXXXX"
    key          = "equipos/pagos/terraform.tfstate"
    region       = "us-east-1"
    use_lockfile = true
    encrypt      = true
    kms_key_id   = "arn:aws:kms:us-east-1:123456789012:key/XXXXXXXX"

    assume_role = {
      role_arn     = "arn:aws:iam::123456789012:role/tf-curso-estado"
      session_name = "tf-curso-pagos"
    }
  }
}
```

Sustituye los valores por los outputs del paso 2. Añade un recurso cualquiera en `pagos/main.tf`:

```hcl
resource "aws_sqs_queue" "pagos" {
  name = "tf-curso-pagos"
}
```

**Paso 4: despliega y comprueba el cifrado.**

```bash
cd ../pagos
terraform init && terraform apply
aws s3api head-object --bucket tf-curso-estado-central-XXXXXXXX \
  --key equipos/pagos/terraform.tfstate \
  --query '[ServerSideEncryption, SSEKMSKeyId]'
# ["aws:kms", "arn:aws:kms:us-east-1:...:key/..."]
```

**Paso 5: comprueba el aislamiento.** Cambia `key` a `equipos/datos/terraform.tfstate` y migra:

```bash
terraform init -migrate-state
# Error: ... AccessDenied ... not authorized to perform: s3:PutObject
```

Deja la `key` como estaba y ejecuta `terraform init -reconfigure`.

**Paso 6: limpieza.** Destruye primero `pagos/` y después `central/`.

**Resultado esperado:** el state de pagos se guarda cifrado con una clave propia y el rol del equipo solo puede tocar su prefijo. Un usuario con acceso de lectura al bucket pero sin permiso `kms:Decrypt` tampoco podría leer el state, aunque descargue el objeto.

</details>

### 69. Fechas, hashes y valores que cambian en cada plan

En `ej69/`:

1. Compara en la consola `timestamp()` y `plantimestamp()`, y practica con `formatdate`, `timeadd`, `sha256` y `base64encode`.
2. Etiqueta una cola SQS con `CreadoEl = timestamp()` y observa qué ocurre en planes sucesivos. Corrígelo de dos formas: con `ignore_changes` y con el recurso `time_static` del provider `hashicorp/time`.
3. Crea un parámetro SSM con una etiqueta `Caduca` 30 días después de su creación, que no cambie en cada plan.
4. Etiqueta la cola con un hash corto de su configuración (`ConfigHash`), para saber qué versión de la configuración está desplegada.

**Documentación oficial:** [`timestamp`](https://developer.hashicorp.com/terraform/language/functions/timestamp) · [`plantimestamp`](https://developer.hashicorp.com/terraform/language/functions/plantimestamp) · [`formatdate`](https://developer.hashicorp.com/terraform/language/functions/formatdate) · [`timeadd`](https://developer.hashicorp.com/terraform/language/functions/timeadd) · [`sha256`](https://developer.hashicorp.com/terraform/language/functions/sha256) · [Provider `time`: `time_static`](https://registry.terraform.io/providers/hashicorp/time/latest/docs/resources/static)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: explora las funciones.**

```bash
terraform console
> timestamp()                                       # (known after apply) durante un plan
> plantimestamp()                                   # "2026-10-21T12:30:00Z": fija durante todo el plan
> formatdate("DD/MM/YYYY hh:mm", plantimestamp())   # "21/10/2026 12:30"
> timeadd(plantimestamp(), "720h")                  # 30 días después
> sha256("hola")                                    # "b221d9db..."
> substr(sha256("hola"), 0, 12)                     # "b221d9dbb083"
> base64encode("#!/bin/bash")                       # "IyEvYmluL2Jhc2g="
> exit
```

`timestamp()` se evalúa en el apply, así que en el plan siempre aparece como desconocido. `plantimestamp()` se evalúa una sola vez al empezar el plan.

**Paso 2: provoca el problema.**

```hcl
resource "aws_sqs_queue" "cola" {
  name = "tf-curso-fechas"
  tags = {
    CreadoEl = timestamp()
  }
}
```

```bash
terraform init && terraform apply
terraform plan
# ~ tags = { ~ "CreadoEl" = "2026-10-21T12:30:00Z" -> (known after apply) }
```

Cada plan propone un cambio: la configuración nunca coincide con el state.

**Paso 3: solución 1, `ignore_changes`.** Terraform usa el valor solo al crear el recurso.

```hcl
  lifecycle {
    ignore_changes = [tags["CreadoEl"]]
  }
```

Funciona, pero oculta cualquier cambio futuro de esa etiqueta, incluido uno hecho a mano.

**Paso 4: solución 2, `time_static`.** Añade el provider `time` a `versions.tf`:

```hcl
    time = {
      source  = "hashicorp/time"
      version = "~> 0.13"
    }
```

`time_static` guarda la fecha en el state al crearse y no vuelve a cambiar.

```hcl
resource "time_static" "creacion" {}

locals {
  config_cola = {
    retencion   = 86400
    visibilidad = 60
  }
}

resource "aws_sqs_queue" "cola" {
  name                       = "tf-curso-fechas"
  message_retention_seconds  = local.config_cola.retencion
  visibility_timeout_seconds = local.config_cola.visibilidad

  tags = {
    CreadoEl   = time_static.creacion.rfc3339
    ConfigHash = substr(sha256(jsonencode(local.config_cola)), 0, 12)
  }
}
```

Elimina el `lifecycle` del paso 3 y aplica. `ConfigHash` solo cambia cuando cambia `local.config_cola`.

**Paso 5: calcula la caducidad.**

```hcl
resource "aws_ssm_parameter" "token" {
  name  = "/tf-curso/ej69/token"
  type  = "String"
  value = "valor-temporal"

  tags = {
    Caduca = formatdate("YYYY-MM-DD", timeadd(time_static.creacion.rfc3339, "720h"))
  }
}
```

**Paso 6: comprueba que el plan es estable.**

```bash
terraform init -upgrade && terraform apply
terraform plan   # No changes
```

Cambia `visibilidad` a `90` y vuelve a planificar: solo cambian ese argumento y `ConfigHash`.

**Resultado esperado:** ninguna función de tiempo provoca cambios perpetuos. Regla práctica: no uses `timestamp()` ni `uuid()` en argumentos de recursos; usa `plantimestamp()` para cálculos durante el plan y los recursos del provider `time` (`time_static`, `time_rotating`, `time_offset`) para fechas que deben persistir.

</details>

### 70. Recursos `aws_default_*`: adoptar y endurecer la red por defecto

Cada región de una cuenta nueva incluye una VPC por defecto con un security group por defecto que permite todo el tráfico entre sus miembros. Terraform no puede crear ni borrar esos recursos como los demás, pero sí **adoptarlos**. En `ej70/`:

- Adopta la VPC por defecto y etiquétala como `default-no-usar`.
- Deja el security group por defecto **sin ninguna regla**.
- Desactiva la asignación automática de IP pública en la subred por defecto de `us-east-1a`.

Averigua qué ocurre con estos recursos al ejecutar `terraform destroy`.

**Documentación oficial:** [`aws_default_vpc`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/default_vpc) · [`aws_default_security_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/default_security_group) · [`aws_default_subnet`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/default_subnet)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: revisa el estado inicial.**

```bash
SG=$(aws ec2 describe-security-groups --filters Name=group-name,Values=default \
  Name=vpc-id,Values=$(aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].VpcId' --output text) \
  --query 'SecurityGroups[0].GroupId' --output text)
aws ec2 describe-security-group-rules --filters Name=group-id,Values=$SG \
  --query 'SecurityGroupRules[].{entrada:!IsEgress,protocolo:IpProtocol}'
# una regla de entrada desde el propio grupo y una de salida a 0.0.0.0/0
```

**Paso 2: adopta la VPC.** Al crear un `aws_default_vpc`, Terraform no crea nada: incorpora la VPC por defecto existente a su state.

```hcl
resource "aws_default_vpc" "defecto" {
  tags = {
    Name = "default-no-usar"
  }
}
```

**Paso 3: vacía el security group por defecto.** Con este recurso, Terraform elimina **todas** las reglas que no estén declaradas dentro del bloque; sin bloques `ingress` ni `egress`, el grupo queda vacío.

```hcl
resource "aws_default_security_group" "defecto" {
  vpc_id = aws_default_vpc.defecto.id

  tags = {
    Name = "default-sin-reglas"
  }
}
```

**Paso 4: cambia la subred por defecto.**

```hcl
resource "aws_default_subnet" "a" {
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = false
}
```

**Paso 5: aplica y comprueba.**

```bash
terraform init && terraform apply
# Plan: 3 to add, 0 to change, 0 to destroy   ("add" significa adoptar)
aws ec2 describe-security-group-rules --filters Name=group-id,Values=$SG --query 'length(SecurityGroupRules)'
# 0
```

**Paso 6: destruye y observa.**

```bash
terraform destroy
aws ec2 describe-vpcs --filters Name=isDefault,Values=true --query 'Vpcs[0].Tags'
aws ec2 describe-security-group-rules --filters Name=group-id,Values=$SG --query 'length(SecurityGroupRules)'
# 0
```

`destroy` solo **elimina estos recursos del state**: la VPC, el grupo y la subred siguen existiendo y conservan la última configuración aplicada (el grupo sigue sin reglas). `aws_default_vpc` y `aws_default_subnet` admiten `force_destroy = true` para borrarlos de verdad, pero no lo hagas: algunas herramientas y servicios esperan la VPC por defecto.

**Resultado esperado:** la red por defecto queda identificada y su security group no permite ningún tráfico, una recomendación habitual de los benchmarks de seguridad (CIS). Si necesitas restaurar las reglas originales, vuelve a crearlas con `aws ec2 authorize-security-group-ingress --group-id $SG --source-group $SG --protocol -1`.

</details>
---

## Nivel Servicios AWS

A partir de aquí, Terraform se aplica a los servicios de AWS más habituales. Muchos ejercicios siguen siendo gratuitos o de coste casi nulo, pero algunos crean recursos que se facturan por hora (balanceadores, NAT gateways, bases de datos, tareas de Fargate): llevan una nota **Coste** y conviene destruirlos en cuanto termines.

### 71. Bucket S3 de referencia: cifrado KMS, solo TLS y registro de accesos

En `ej71/`, crea un bucket S3 que cumpla las recomendaciones de seguridad habituales:

- Versionado activado y acceso público bloqueado.
- `Object Ownership` en `BucketOwnerEnforced` (ACL desactivadas).
- Cifrado por defecto **SSE-KMS** con una clave propia con rotación, y *S3 Bucket Keys* para reducir las llamadas a KMS.
- Una política que **rechace** cualquier petición que no use TLS.
- Registro de accesos en un segundo bucket.

**Coste:** la clave KMS cuesta 1 USD al mes, prorrateado.

**Documentación oficial:** [`aws_s3_bucket_server_side_encryption_configuration`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_server_side_encryption_configuration) · [`aws_s3_bucket_ownership_controls`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_ownership_controls) · [`aws_s3_bucket_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_policy) · [`aws_s3_bucket_logging`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_logging) · [`aws_kms_key`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/kms_key)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la clave KMS.**

```hcl
data "aws_caller_identity" "actual" {}

resource "aws_kms_key" "datos" {
  description             = "Cifrado del bucket de datos"
  enable_key_rotation     = true
  deletion_window_in_days = 7
}

resource "aws_kms_alias" "datos" {
  name          = "alias/tf-curso-datos"
  target_key_id = aws_kms_key.datos.key_id
}
```

**Paso 2: crea el bucket de logs.** S3 escribe los logs de acceso con el principal de servicio `logging.s3.amazonaws.com`; el bucket de logs usa cifrado SSE-S3, el único que admite ese servicio.

```hcl
resource "aws_s3_bucket" "logs" {
  bucket_prefix = "tf-curso-logs-"
  force_destroy = true
}

resource "aws_s3_bucket_public_access_block" "logs" {
  bucket                  = aws_s3_bucket.logs.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

data "aws_iam_policy_document" "logs" {
  statement {
    sid       = "S3ServerAccessLogs"
    actions   = ["s3:PutObject"]
    resources = ["${aws_s3_bucket.logs.arn}/accesos/*"]
    principals {
      type        = "Service"
      identifiers = ["logging.s3.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "aws:SourceAccount"
      values   = [data.aws_caller_identity.actual.account_id]
    }
  }
}

resource "aws_s3_bucket_policy" "logs" {
  bucket = aws_s3_bucket.logs.id
  policy = data.aws_iam_policy_document.logs.json
}
```

**Paso 3: crea el bucket de datos** con versionado, propiedad de objetos y bloqueo público.

```hcl
resource "aws_s3_bucket" "datos" {
  bucket_prefix = "tf-curso-datos-"
  force_destroy = true
}

resource "aws_s3_bucket_versioning" "datos" {
  bucket = aws_s3_bucket.datos.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_ownership_controls" "datos" {
  bucket = aws_s3_bucket.datos.id
  rule {
    object_ownership = "BucketOwnerEnforced"
  }
}

resource "aws_s3_bucket_public_access_block" "datos" {
  bucket                  = aws_s3_bucket.datos.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

**Paso 4: configura el cifrado y el registro.**

```hcl
resource "aws_s3_bucket_server_side_encryption_configuration" "datos" {
  bucket = aws_s3_bucket.datos.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.datos.arn
    }
    bucket_key_enabled = true
  }
}

resource "aws_s3_bucket_logging" "datos" {
  bucket        = aws_s3_bucket.datos.id
  target_bucket = aws_s3_bucket.logs.id
  target_prefix = "accesos/"
}
```

**Paso 5: obliga a usar TLS.** Una denegación explícita gana a cualquier permiso. La política depende del bloqueo público para evitar conflictos al aplicarlos en paralelo.

```hcl
data "aws_iam_policy_document" "solo_tls" {
  statement {
    sid     = "DenegarSinTLS"
    effect  = "Deny"
    actions = ["s3:*"]
    resources = [
      aws_s3_bucket.datos.arn,
      "${aws_s3_bucket.datos.arn}/*",
    ]
    principals {
      type        = "*"
      identifiers = ["*"]
    }
    condition {
      test     = "Bool"
      variable = "aws:SecureTransport"
      values   = ["false"]
    }
  }
}

resource "aws_s3_bucket_policy" "datos" {
  bucket     = aws_s3_bucket.datos.id
  policy     = data.aws_iam_policy_document.solo_tls.json
  depends_on = [aws_s3_bucket_public_access_block.datos]
}

output "bucket" {
  value = aws_s3_bucket.datos.id
}
```

**Paso 6: aplica y comprueba.**

```bash
terraform init && terraform apply
B=$(terraform output -raw bucket)
echo "hola" > prueba.txt
aws s3 cp prueba.txt "s3://$B/prueba.txt"
aws s3api head-object --bucket "$B" --key prueba.txt --query '[ServerSideEncryption, SSEKMSKeyId, BucketKeyEnabled]'
# ["aws:kms", "arn:aws:kms:...", true]

aws s3api list-objects-v2 --bucket "$B" --endpoint-url http://s3.us-east-1.amazonaws.com
# An error occurred (AccessDenied) ... : la política rechaza HTTP
```

Los logs de acceso tardan hasta un par de horas en aparecer bajo `accesos/` en el bucket de logs.

**Resultado esperado:** los objetos se cifran con tu clave sin indicarlo en cada subida, las peticiones HTTP se rechazan y los accesos quedan registrados. Convertirás este bucket en un módulo en los proyectos del final.

</details>

### 72. Ciclo de vida y replicación entre regiones en S3

En `ej72/`, crea un bucket de origen en `us-east-1` y uno de destino en `eu-west-1` (con el argumento `region` del ejercicio 55):

- **Ciclo de vida** en el origen: los objetos de `logs/` pasan a `STANDARD_IA` a los 30 días, a `GLACIER` a los 90 y se borran a los 365; las versiones antiguas de cualquier objeto se borran a los 30 días, y las subidas multiparte incompletas a los 7.
- **Replicación**: los objetos de `datos/` se replican al destino en clase `STANDARD_IA`, incluidas las marcas de borrado.

**Documentación oficial:** [`aws_s3_bucket_lifecycle_configuration`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_lifecycle_configuration) · [`aws_s3_bucket_replication_configuration`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_replication_configuration) · [`aws_s3_bucket_versioning`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_versioning)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea los dos buckets versionados.** La replicación exige versionado en ambos.

```hcl
resource "aws_s3_bucket" "origen" {
  bucket_prefix = "tf-curso-origen-"
  force_destroy = true
}

resource "aws_s3_bucket" "destino" {
  region        = "eu-west-1"
  bucket_prefix = "tf-curso-destino-"
  force_destroy = true
}

resource "aws_s3_bucket_versioning" "origen" {
  bucket = aws_s3_bucket.origen.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_versioning" "destino" {
  region = "eu-west-1"
  bucket = aws_s3_bucket.destino.id
  versioning_configuration {
    status = "Enabled"
  }
}
```

**Paso 2: define el ciclo de vida.** Cada `rule` necesita un `filter`; un `filter {}` vacío se aplica a todo el bucket.

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "origen" {
  bucket = aws_s3_bucket.origen.id

  rule {
    id     = "logs"
    status = "Enabled"
    filter {
      prefix = "logs/"
    }
    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }
    transition {
      days          = 90
      storage_class = "GLACIER"
    }
    expiration {
      days = 365
    }
  }

  rule {
    id     = "limpieza"
    status = "Enabled"
    filter {}
    noncurrent_version_expiration {
      noncurrent_days = 30
    }
    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }

  depends_on = [aws_s3_bucket_versioning.origen]
}
```

**Paso 3: crea el rol de replicación.** S3 asume este rol para leer del origen y escribir en el destino.

```hcl
data "aws_iam_policy_document" "confianza_s3" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["s3.amazonaws.com"]
    }
  }
}

data "aws_iam_policy_document" "replicacion" {
  statement {
    actions   = ["s3:GetReplicationConfiguration", "s3:ListBucket"]
    resources = [aws_s3_bucket.origen.arn]
  }
  statement {
    actions = [
      "s3:GetObjectVersionForReplication",
      "s3:GetObjectVersionAcl",
      "s3:GetObjectVersionTagging",
    ]
    resources = ["${aws_s3_bucket.origen.arn}/*"]
  }
  statement {
    actions   = ["s3:ReplicateObject", "s3:ReplicateDelete", "s3:ReplicateTags"]
    resources = ["${aws_s3_bucket.destino.arn}/*"]
  }
}

resource "aws_iam_role" "replicacion" {
  name               = "tf-curso-replicacion-s3"
  assume_role_policy = data.aws_iam_policy_document.confianza_s3.json
}

resource "aws_iam_role_policy" "replicacion" {
  name   = "replicacion"
  role   = aws_iam_role.replicacion.id
  policy = data.aws_iam_policy_document.replicacion.json
}
```

**Paso 4: configura la replicación.** Una regla con `filter` exige declarar `delete_marker_replication`.

```hcl
resource "aws_s3_bucket_replication_configuration" "origen" {
  bucket = aws_s3_bucket.origen.id
  role   = aws_iam_role.replicacion.arn

  rule {
    id     = "datos"
    status = "Enabled"
    filter {
      prefix = "datos/"
    }
    delete_marker_replication {
      status = "Enabled"
    }
    destination {
      bucket        = aws_s3_bucket.destino.arn
      storage_class = "STANDARD_IA"
    }
  }

  depends_on = [
    aws_s3_bucket_versioning.origen,
    aws_s3_bucket_versioning.destino,
  ]
}

output "origen" {
  value = aws_s3_bucket.origen.id
}

output "destino" {
  value = aws_s3_bucket.destino.id
}
```

**Paso 5: aplica y prueba.**

```bash
terraform init && terraform apply
O=$(terraform output -raw origen); D=$(terraform output -raw destino)
echo "replicame" > a.txt
aws s3 cp a.txt "s3://$O/datos/a.txt"
aws s3 cp a.txt "s3://$O/otros/a.txt"   # fuera del filtro: no se replica
sleep 60
aws s3api head-object --bucket "$O" --key datos/a.txt --query ReplicationStatus   # "COMPLETED"
aws s3api head-object --bucket "$D" --key datos/a.txt --region eu-west-1 --query StorageClass
# "STANDARD_IA"
aws s3api get-bucket-lifecycle-configuration --bucket "$O" --query 'Rules[].ID'
```

**Resultado esperado:** solo `datos/a.txt` aparece en el destino, en `STANDARD_IA`. La replicación no copia los objetos que ya existían antes de configurarla: para ellos existe *S3 Batch Replication*. El ciclo de vida no se puede probar en minutos, pero `get-bucket-lifecycle-configuration` confirma las reglas.

</details>

### 73. Sitio web estático con S3 privado y CloudFront (OAC)

En `ej73/`, publica la carpeta `sitio/` del ejercicio 53 a través de CloudFront:

- El bucket es **privado**: solo CloudFront puede leerlo, mediante *Origin Access Control* (OAC).
- HTTPS obligatorio con el certificado por defecto de CloudFront, `index.html` como raíz y `error.html` para las páginas que no existen.
- Política de caché administrada `CachingOptimized`.

**Coste:** CloudFront tiene una capa gratuita amplia; en un laboratorio el coste es nulo o de céntimos.

**Documentación oficial:** [`aws_cloudfront_distribution`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudfront_distribution) · [`aws_cloudfront_origin_access_control`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudfront_origin_access_control) · [`aws_cloudfront_cache_policy` (data)](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/cloudfront_cache_policy) · [`aws_s3_bucket_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_policy)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el bucket privado y sube el sitio.** Copia `sitio/` del ejercicio 53 y reutiliza su `locals` (`dir`, `archivos`, `mime`).

```hcl
resource "aws_s3_bucket" "sitio" {
  bucket_prefix = "tf-curso-web-"
  force_destroy = true
}

resource "aws_s3_bucket_public_access_block" "sitio" {
  bucket                  = aws_s3_bucket.sitio.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_object" "archivo" {
  for_each = local.archivos

  bucket       = aws_s3_bucket.sitio.id
  key          = each.value
  source       = "${local.dir}/${each.value}"
  etag         = filemd5("${local.dir}/${each.value}")
  content_type = lookup(local.mime, try(regex("\\.[^.]+$", each.value), ""), "application/octet-stream")
}
```

**Paso 2: crea el OAC** y obtén la política de caché administrada.

```hcl
resource "aws_cloudfront_origin_access_control" "sitio" {
  name                              = "tf-curso-web"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

data "aws_cloudfront_cache_policy" "optimizada" {
  name = "Managed-CachingOptimized"
}
```

**Paso 3: crea la distribución.** El origen usa el nombre de dominio **regional** del bucket. Con OAC, un objeto que no existe devuelve 403 (CloudFront no puede listar el bucket), así que se traduce a un 404 con `error.html`.

```hcl
resource "aws_cloudfront_distribution" "sitio" {
  enabled             = true
  default_root_object = "index.html"
  price_class         = "PriceClass_100"
  comment             = "tf-curso sitio estatico"

  origin {
    origin_id                = "s3-sitio"
    domain_name              = aws_s3_bucket.sitio.bucket_regional_domain_name
    origin_access_control_id = aws_cloudfront_origin_access_control.sitio.id
  }

  default_cache_behavior {
    target_origin_id       = "s3-sitio"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    cache_policy_id        = data.aws_cloudfront_cache_policy.optimizada.id
    compress               = true
  }

  custom_error_response {
    error_code         = 403
    response_code      = 404
    response_page_path = "/error.html"
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }
}
```

**Paso 4: permite la lectura solo desde esta distribución.**

```hcl
data "aws_iam_policy_document" "cloudfront" {
  statement {
    actions   = ["s3:GetObject"]
    resources = ["${aws_s3_bucket.sitio.arn}/*"]
    principals {
      type        = "Service"
      identifiers = ["cloudfront.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "AWS:SourceArn"
      values   = [aws_cloudfront_distribution.sitio.arn]
    }
  }
}

resource "aws_s3_bucket_policy" "sitio" {
  bucket     = aws_s3_bucket.sitio.id
  policy     = data.aws_iam_policy_document.cloudfront.json
  depends_on = [aws_s3_bucket_public_access_block.sitio]
}

output "url" {
  value = "https://${aws_cloudfront_distribution.sitio.domain_name}"
}

output "distribucion_id" {
  value = aws_cloudfront_distribution.sitio.id
}

output "bucket_dominio" {
  value = aws_s3_bucket.sitio.bucket_regional_domain_name
}
```

**Paso 5: aplica y prueba.** La distribución tarda unos minutos en desplegarse.

```bash
terraform init && terraform apply
curl -sI "$(terraform output -raw url)" | head -1                 # HTTP/2 200
curl -s "$(terraform output -raw url)/no-existe" | head -1        # Página no encontrada
curl -sI "https://$(terraform output -raw bucket_dominio)/index.html" | head -1
# HTTP/1.1 403 Forbidden: el bucket no es accesible directamente
```

**Paso 6: actualiza el contenido.** Cambia `index.html`, aplica e invalida la caché para no esperar a que caduque:

```bash
terraform apply
aws cloudfront create-invalidation --distribution-id "$(terraform output -raw distribucion_id)" --paths "/*"
```

**Resultado esperado:** el sitio se sirve por HTTPS desde CloudFront y el bucket rechaza cualquier acceso directo. `terraform destroy` tarda varios minutos: CloudFront tiene que desactivar la distribución antes de borrarla.

</details>

### 74. Lambda con `archive_file`: un módulo reutilizable

En `ej74/`, crea un módulo `modules/lambda-python` que empaquete y despliegue una función Lambda en Python a partir de una carpeta de código. El módulo debe:

- Generar el `.zip` con el data source `archive_file` y redesplegar la función **solo** cuando cambie el código.
- Crear el grupo de logs con una retención configurable y logs en formato JSON.
- Crear un rol con permisos mínimos para escribir en ese grupo de logs, y admitir políticas adicionales.
- Aceptar variables de entorno opcionales.

Úsalo para desplegar una función `saludo` que devuelva un saludo con el nombre recibido en el evento. Reutilizarás este módulo en los ejercicios siguientes.

**Documentación oficial:** [`archive_file`](https://registry.terraform.io/providers/hashicorp/archive/latest/docs/data-sources/file) · [`aws_lambda_function`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function) · [`aws_cloudwatch_log_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) · [Bloques `dynamic`](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara los providers del módulo** en `modules/lambda-python/versions.tf`.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 6.0"
    }
    archive = {
      source  = "hashicorp/archive"
      version = ">= 2.7"
    }
  }
}
```

**Paso 2: define las variables** en `modules/lambda-python/variables.tf`.

```hcl
variable "nombre" {
  type = string
}

variable "codigo" {
  type        = string
  description = "Ruta a la carpeta con el código de la función"
}

variable "handler" {
  type    = string
  default = "app.handler"
}

variable "runtime" {
  type    = string
  default = "python3.13"
}

variable "timeout" {
  type    = number
  default = 10
}

variable "memoria" {
  type    = number
  default = 128
}

variable "variables" {
  type     = map(string)
  default  = {}
  nullable = false
}

variable "politicas" {
  type        = map(string)
  default     = {}
  nullable    = false
  description = "Políticas IAM adicionales en JSON, por nombre"
}

variable "retencion_logs" {
  type    = number
  default = 7
}
```

**Paso 3: empaqueta el código y crea los logs y el rol** en `modules/lambda-python/main.tf`. Las claves de `politicas` deben conocerse en el plan: por eso es un mapa y no una lista.

```hcl
data "archive_file" "zip" {
  type        = "zip"
  source_dir  = var.codigo
  output_path = "${path.root}/.build/${var.nombre}.zip"
}

resource "aws_cloudwatch_log_group" "this" {
  name              = "/aws/lambda/${var.nombre}"
  retention_in_days = var.retencion_logs
}

data "aws_iam_policy_document" "confianza" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["lambda.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "this" {
  name               = "${var.nombre}-lambda"
  assume_role_policy = data.aws_iam_policy_document.confianza.json
}

data "aws_iam_policy_document" "logs" {
  statement {
    actions   = ["logs:CreateLogStream", "logs:PutLogEvents"]
    resources = ["${aws_cloudwatch_log_group.this.arn}:*"]
  }
}

resource "aws_iam_role_policy" "logs" {
  name   = "logs"
  role   = aws_iam_role.this.id
  policy = data.aws_iam_policy_document.logs.json
}

resource "aws_iam_role_policy" "extra" {
  for_each = var.politicas
  name     = each.key
  role     = aws_iam_role.this.id
  policy   = each.value
}
```

**Paso 4: crea la función.** `source_code_hash` es lo que hace que Terraform detecte un cambio de código. El bloque `environment` solo se genera si hay variables.

```hcl
resource "aws_lambda_function" "this" {
  function_name    = var.nombre
  role             = aws_iam_role.this.arn
  handler          = var.handler
  runtime          = var.runtime
  timeout          = var.timeout
  memory_size      = var.memoria
  filename         = data.archive_file.zip.output_path
  source_code_hash = data.archive_file.zip.output_base64sha256

  dynamic "environment" {
    for_each = length(var.variables) > 0 ? [1] : []
    content {
      variables = var.variables
    }
  }

  logging_config {
    log_format = "JSON"
    log_group  = aws_cloudwatch_log_group.this.name
  }

  depends_on = [aws_iam_role_policy.logs]
}
```

**Paso 5: define los outputs** en `modules/lambda-python/outputs.tf`.

```hcl
output "nombre" {
  value = aws_lambda_function.this.function_name
}

output "arn" {
  value = aws_lambda_function.this.arn
}

output "invoke_arn" {
  value = aws_lambda_function.this.invoke_arn
}

output "rol_nombre" {
  value = aws_iam_role.this.name
}
```

**Paso 6: escribe el código** en `ej74/src/saludo/app.py`.

```python
import json
import os


def handler(event, context):
    nombre = event.get("nombre", "desconocido")
    saludo = os.environ.get("SALUDO", "Hola")
    print(json.dumps({"evento": "saludo", "nombre": nombre}))
    return {"mensaje": f"{saludo}, {nombre}"}
```

**Paso 7: usa el módulo** en `ej74/main.tf` (con `versions.tf` del ejercicio 1, añadiendo el provider `archive`).

```hcl
module "saludo" {
  source = "./modules/lambda-python"

  nombre    = "tf-curso-saludo"
  codigo    = "${path.module}/src/saludo"
  variables = { SALUDO = "Buenas" }
}

output "funcion" {
  value = module.saludo.nombre
}
```

**Paso 8: aplica, invoca y cambia el código.**

```bash
terraform init && terraform apply
aws lambda invoke --function-name tf-curso-saludo \
  --cli-binary-format raw-in-base64-out --payload '{"nombre": "Álvaro"}' salida.json
cat salida.json   # {"mensaje": "Buenas, Álvaro"}
aws logs tail /aws/lambda/tf-curso-saludo --since 5m

terraform plan    # No changes
sed -i 's/Hola/Hola de nuevo/' src/saludo/app.py
terraform plan    # ~ source_code_hash ... will be updated in-place
```

Añade `.build/` al `.gitignore`.

**Resultado esperado:** una función desplegada con un rol que solo puede escribir en su propio grupo de logs, y un módulo de ~80 líneas que convierte cualquier carpeta en una Lambda. El grupo de logs lo crea Terraform, así que se borra con `destroy` y tiene retención: si lo creara Lambda automáticamente, quedaría huérfano y sin caducidad.

</details>

### 75. Lambda que consume una cola SQS

En `ej75/`, usa el módulo del ejercicio 74 para desplegar una función que procese mensajes de una cola SQS:

- La cola tiene una DLQ a la que van los mensajes que fallan 3 veces.
- La función procesa lotes de hasta 10 mensajes y devuelve **fallos parciales**: si un mensaje contiene la palabra `error`, solo ese mensaje vuelve a la cola.
- Como máximo 2 ejecuciones concurrentes consumen la cola.
- La visibilidad de la cola es, al menos, 6 veces el *timeout* de la función.

**Documentación oficial:** [`aws_lambda_event_source_mapping`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_event_source_mapping) · [`aws_sqs_queue`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue) · [Bloque `module`: `source`](https://developer.hashicorp.com/terraform/language/block/module)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: escribe el código** en `src/procesador/app.py`. La respuesta `batchItemFailures` indica qué mensajes han fallado.

```python
import json


def handler(event, context):
    fallos = []
    for registro in event["Records"]:
        cuerpo = registro["body"]
        if "error" in cuerpo:
            print(json.dumps({"resultado": "fallo", "id": registro["messageId"]}))
            fallos.append({"itemIdentifier": registro["messageId"]})
        else:
            print(json.dumps({"resultado": "ok", "cuerpo": cuerpo}))
    return {"batchItemFailures": fallos}
```

**Paso 2: crea las colas.** La relación entre visibilidad y *timeout* se calcula en un local y se comprueba con una precondición.

```hcl
locals {
  timeout_funcion = 20
}

resource "aws_sqs_queue" "dlq" {
  name                      = "tf-curso-pedidos-dlq"
  message_retention_seconds = 1209600
}

resource "aws_sqs_queue" "pedidos" {
  name                       = "tf-curso-pedidos"
  visibility_timeout_seconds = local.timeout_funcion * 6

  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.dlq.arn
    maxReceiveCount     = 3
  })

  lifecycle {
    precondition {
      condition     = local.timeout_funcion * 6 <= 43200
      error_message = "La visibilidad no puede superar 12 horas."
    }
  }
}
```

**Paso 3: despliega la función con permisos sobre la cola.** Copia el `versions.tf` del ejercicio 74, que incluye el provider `archive`.

```hcl
data "aws_iam_policy_document" "consumir" {
  statement {
    actions = [
      "sqs:ReceiveMessage",
      "sqs:DeleteMessage",
      "sqs:GetQueueAttributes",
    ]
    resources = [aws_sqs_queue.pedidos.arn]
  }
}

module "procesador" {
  source = "../ej74/modules/lambda-python"

  nombre    = "tf-curso-procesador"
  codigo    = "${path.module}/src/procesador"
  timeout   = local.timeout_funcion
  politicas = { consumir-sqs = data.aws_iam_policy_document.consumir.json }
}
```

**Paso 4: conecta la cola con la función.**

```hcl
resource "aws_lambda_event_source_mapping" "pedidos" {
  event_source_arn                   = aws_sqs_queue.pedidos.arn
  function_name                      = module.procesador.arn
  batch_size                         = 10
  maximum_batching_window_in_seconds = 5
  function_response_types            = ["ReportBatchItemFailures"]

  scaling_config {
    maximum_concurrency = 2
  }
}

output "url_cola" {
  value = aws_sqs_queue.pedidos.url
}
```

**Paso 5: aplica y envía mensajes.**

```bash
terraform init && terraform apply
URL=$(terraform output -raw url_cola)
for i in 1 2 3 4; do aws sqs send-message --queue-url "$URL" --message-body "pedido-$i"; done
aws sqs send-message --queue-url "$URL" --message-body "pedido con error"
aws logs tail /aws/lambda/tf-curso-procesador --since 5m --follow
```

**Paso 6: comprueba la DLQ.** Tras 3 intentos (unos minutos, por la visibilidad de 120 s), el mensaje con `error` llega a la DLQ:

```bash
DLQ=$(aws sqs get-queue-url --queue-name tf-curso-pedidos-dlq --query QueueUrl --output text)
aws sqs receive-message --queue-url "$DLQ" --query 'Messages[].Body'
# ["pedido con error"]
```

**Resultado esperado:** los cuatro pedidos se procesan a la primera y solo el mensaje defectuoso se reintenta y acaba en la DLQ. Sin `ReportBatchItemFailures`, un solo fallo devolvería **todo el lote** a la cola. El módulo del ejercicio 74 se reutiliza tal cual: solo cambian el código y la política.

</details>
### 76. API HTTP con API Gateway y Lambda

En `ej76/`, publica una API HTTP (API Gateway v2) con dos rutas atendidas por una función Lambda creada con el módulo del ejercicio 74:

- `GET /hola/{nombre}` devuelve `{"mensaje": "Hola, <nombre>"}`.
- `POST /eco` devuelve el cuerpo recibido.

La API usa el *stage* `$default` con despliegue automático, CORS para cualquier origen, un límite de 5 peticiones por segundo y logs de acceso en CloudWatch en formato JSON.

**Documentación oficial:** [`aws_apigatewayv2_api`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/apigatewayv2_api) · [`aws_apigatewayv2_integration`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/apigatewayv2_integration) · [`aws_apigatewayv2_route`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/apigatewayv2_route) · [`aws_apigatewayv2_stage`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/apigatewayv2_stage) · [`aws_lambda_permission`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_permission)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: escribe la función** en `src/api/app.py`. Con el formato de evento 2.0, `routeKey` indica qué ruta se ha invocado.

```python
import json


def respuesta(codigo, cuerpo):
    return {
        "statusCode": codigo,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps(cuerpo),
    }


def handler(event, context):
    ruta = event["routeKey"]
    if ruta == "GET /hola/{nombre}":
        return respuesta(200, {"mensaje": f"Hola, {event['pathParameters']['nombre']}"})
    if ruta == "POST /eco":
        return respuesta(200, json.loads(event.get("body") or "{}"))
    return respuesta(404, {"error": "ruta no encontrada"})
```

**Paso 2: despliega la función** con el módulo del ejercicio 74 (copia su `versions.tf`, que incluye el provider `archive`).

```hcl
module "api" {
  source = "../ej74/modules/lambda-python"
  nombre = "tf-curso-api"
  codigo = "${path.module}/src/api"
}
```

**Paso 3: crea la API, la integración y las rutas.** Las rutas salen de un conjunto, así que añadir una ruta es añadir un elemento.

```hcl
resource "aws_apigatewayv2_api" "this" {
  name          = "tf-curso-api"
  protocol_type = "HTTP"

  cors_configuration {
    allow_origins = ["*"]
    allow_methods = ["GET", "POST"]
    allow_headers = ["content-type"]
  }
}

resource "aws_apigatewayv2_integration" "lambda" {
  api_id                 = aws_apigatewayv2_api.this.id
  integration_type       = "AWS_PROXY"
  integration_uri        = module.api.invoke_arn
  payload_format_version = "2.0"
}

resource "aws_apigatewayv2_route" "rutas" {
  for_each = toset(["GET /hola/{nombre}", "POST /eco"])

  api_id    = aws_apigatewayv2_api.this.id
  route_key = each.value
  target    = "integrations/${aws_apigatewayv2_integration.lambda.id}"
}
```

**Paso 4: crea el *stage* con logs y límites.**

```hcl
resource "aws_cloudwatch_log_group" "accesos" {
  name              = "/aws/apigateway/tf-curso-api"
  retention_in_days = 7
}

resource "aws_apigatewayv2_stage" "defecto" {
  api_id      = aws_apigatewayv2_api.this.id
  name        = "$default"
  auto_deploy = true

  default_route_settings {
    throttling_burst_limit = 10
    throttling_rate_limit  = 5
  }

  access_log_settings {
    destination_arn = aws_cloudwatch_log_group.accesos.arn
    format = jsonencode({
      requestId = "$context.requestId"
      ip        = "$context.identity.sourceIp"
      ruta      = "$context.routeKey"
      estado    = "$context.status"
      latencia  = "$context.integrationLatency"
    })
  }
}
```

**Paso 5: permite que API Gateway invoque la función.** Sin este permiso, la API responde `500` aunque todo lo demás esté bien.

```hcl
resource "aws_lambda_permission" "api" {
  statement_id  = "PermitirApiGateway"
  action        = "lambda:InvokeFunction"
  function_name = module.api.nombre
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.this.execution_arn}/*/*"
}

output "url" {
  value = aws_apigatewayv2_api.this.api_endpoint
}
```

**Paso 6: aplica y prueba.**

```bash
terraform init && terraform apply
URL=$(terraform output -raw url)
curl -s "$URL/hola/Alvaro"                                  # {"mensaje": "Hola, Alvaro"}
curl -s -X POST "$URL/eco" -H 'content-type: application/json' -d '{"a": 1}'   # {"a": 1}
curl -s -o /dev/null -w '%{http_code}\n' "$URL/otra"        # 404 (la ruta no existe en la API)
for i in $(seq 1 40); do curl -s -o /dev/null -w '%{http_code} ' "$URL/hola/x"; done; echo
# a partir de cierto punto aparecen 429: el límite funciona
aws logs tail /aws/apigateway/tf-curso-api --since 5m
```

**Resultado esperado:** una API pública con dos rutas, logs de acceso y límite de peticiones, sin servidores y con un coste nulo en la capa gratuita. La ruta `/otra` ni siquiera llega a la función: API Gateway responde `404` porque no hay ninguna ruta que coincida.

</details>

### 77. DynamoDB: índices secundarios, TTL, recuperación y streams

En `ej77/`, crea una tabla `tf-curso-pedidos` con diseño de tabla única:

- Clave primaria compuesta `PK` + `SK`, y un índice global `GSI1` sobre `GSI1PK` + `GSI1SK`.
- TTL sobre el atributo `caduca`, *point-in-time recovery* y protección contra borrado controlada por una variable.
- Un *stream* con las imágenes antigua y nueva, conectado a una Lambda (módulo del ejercicio 74) que solo reciba los eventos `INSERT` y `MODIFY`.
- Datos iniciales cargados desde Terraform.

**Documentación oficial:** [`aws_dynamodb_table`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table) · [`aws_dynamodb_table_item`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table_item) · [`aws_lambda_event_source_mapping`: `filter_criteria`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_event_source_mapping)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la tabla.** Solo se declaran como `attribute` los atributos que forman parte de alguna clave.

```hcl
variable "proteger" {
  type    = bool
  default = false
}

resource "aws_dynamodb_table" "pedidos" {
  name                        = "tf-curso-pedidos"
  billing_mode                = "PAY_PER_REQUEST"
  hash_key                    = "PK"
  range_key                   = "SK"
  deletion_protection_enabled = var.proteger
  stream_enabled              = true
  stream_view_type            = "NEW_AND_OLD_IMAGES"

  attribute {
    name = "PK"
    type = "S"
  }
  attribute {
    name = "SK"
    type = "S"
  }
  attribute {
    name = "GSI1PK"
    type = "S"
  }
  attribute {
    name = "GSI1SK"
    type = "S"
  }

  global_secondary_index {
    name            = "GSI1"
    hash_key        = "GSI1PK"
    range_key       = "GSI1SK"
    projection_type = "ALL"
  }

  ttl {
    attribute_name = "caduca"
    enabled        = true
  }

  point_in_time_recovery {
    enabled = true
  }
}
```

**Paso 2: carga datos iniciales.** `aws_dynamodb_table_item` espera el ítem en el formato JSON de DynamoDB (`{"S": "..."}`). Úsalo solo para datos de referencia pequeños, no para datos de la aplicación.

```hcl
locals {
  estados = {
    pendiente = "Pendiente de pago"
    pagado    = "Pagado"
    enviado   = "Enviado"
  }
}

resource "aws_dynamodb_table_item" "estado" {
  for_each   = local.estados
  table_name = aws_dynamodb_table.pedidos.name
  hash_key   = aws_dynamodb_table.pedidos.hash_key
  range_key  = aws_dynamodb_table.pedidos.range_key

  item = jsonencode({
    PK          = { S = "CATALOGO#ESTADO" }
    SK          = { S = each.key }
    descripcion = { S = each.value }
  })
}
```

**Paso 3: escribe la función del stream** en `src/stream/app.py`.

```python
import json


def handler(event, context):
    for r in event["Records"]:
        print(json.dumps({
            "evento": r["eventName"],
            "clave": r["dynamodb"]["Keys"],
            "nuevo": r["dynamodb"].get("NewImage"),
        }))
```

**Paso 4: despliega la función y conéctala al stream.** El filtro evita invocar la función para los borrados, incluidos los que hace el TTL.

```hcl
data "aws_iam_policy_document" "stream" {
  statement {
    actions = [
      "dynamodb:DescribeStream",
      "dynamodb:GetRecords",
      "dynamodb:GetShardIterator",
      "dynamodb:ListStreams",
    ]
    resources = [aws_dynamodb_table.pedidos.stream_arn]
  }
}

module "stream" {
  source    = "../ej74/modules/lambda-python"
  nombre    = "tf-curso-pedidos-stream"
  codigo    = "${path.module}/src/stream"
  politicas = { leer-stream = data.aws_iam_policy_document.stream.json }
}

resource "aws_lambda_event_source_mapping" "stream" {
  event_source_arn  = aws_dynamodb_table.pedidos.stream_arn
  function_name     = module.stream.arn
  starting_position = "LATEST"
  batch_size        = 50

  filter_criteria {
    filter {
      pattern = jsonencode({ eventName = ["INSERT", "MODIFY"] })
    }
  }
}
```

**Paso 5: aplica y usa la tabla.**

```bash
terraform init && terraform apply

CADUCA=$(( $(date +%s) + 3600 ))
aws dynamodb put-item --table-name tf-curso-pedidos --item "{
  \"PK\": {\"S\": \"CLIENTE#ana\"}, \"SK\": {\"S\": \"PEDIDO#001\"},
  \"GSI1PK\": {\"S\": \"ESTADO#pendiente\"}, \"GSI1SK\": {\"S\": \"2026-10-21\"},
  \"caduca\": {\"N\": \"$CADUCA\"}}"

# Todos los pedidos de un cliente (tabla principal)
aws dynamodb query --table-name tf-curso-pedidos \
  --key-condition-expression "PK = :pk" --expression-attribute-values '{":pk": {"S": "CLIENTE#ana"}}'

# Todos los pedidos pendientes (índice global)
aws dynamodb query --table-name tf-curso-pedidos --index-name GSI1 \
  --key-condition-expression "GSI1PK = :e" --expression-attribute-values '{":e": {"S": "ESTADO#pendiente"}}'

aws logs tail /aws/lambda/tf-curso-pedidos-stream --since 5m   # evento INSERT
```

**Paso 6: prueba la protección.**

```bash
terraform apply -var="proteger=true"
terraform destroy
# Error: deleting DynamoDB Table ... DeletionProtectionEnabled
terraform apply -var="proteger=false" && terraform destroy
```

**Resultado esperado:** la tabla responde a dos patrones de acceso distintos (por cliente y por estado) y cada alta o modificación genera un evento procesado por la Lambda. `deletion_protection_enabled` actúa en AWS, por lo que protege incluso frente a un borrado desde la consola; `prevent_destroy` (ejercicio 21) solo protege frente a Terraform.

</details>

### 78. *Fan-out* con SNS y SQS y políticas de filtrado

En `ej78/`, crea un topic SNS `tf-curso-pedidos` y tres colas SQS suscritas a él:

- `facturacion` recibe **todos** los mensajes.
- `envios` solo recibe los mensajes con `"tipo": "nuevo"`.
- `alertas` solo recibe los pedidos con `importe` mayor o igual que 1000.

El filtrado se hace sobre el **cuerpo** del mensaje JSON. Cada cola debe tener una política que solo permita escribir a ese topic. Define los suscriptores en un único mapa.

**Documentación oficial:** [`aws_sns_topic_subscription`: `filter_policy` y `filter_policy_scope`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_subscription) · [`aws_sqs_queue_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue_policy) · [`aws_sns_topic`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: define los suscriptores.** Un mapa de strings admite `null`, que aquí significa "sin filtro".

```hcl
locals {
  suscriptores = {
    facturacion = null
    envios      = jsonencode({ tipo = ["nuevo"] })
    alertas     = jsonencode({ importe = [{ numeric = [">=", 1000] }] })
  }
}
```

**Paso 2: crea el topic y las colas.**

```hcl
resource "aws_sns_topic" "pedidos" {
  name = "tf-curso-pedidos"
}

resource "aws_sqs_queue" "q" {
  for_each = local.suscriptores
  name     = "tf-curso-${each.key}"
}
```

**Paso 3: permite que el topic escriba en cada cola.** La condición `aws:SourceArn` impide que otros topics usen la cola.

```hcl
data "aws_iam_policy_document" "desde_sns" {
  for_each = local.suscriptores

  statement {
    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.q[each.key].arn]
    principals {
      type        = "Service"
      identifiers = ["sns.amazonaws.com"]
    }
    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_sns_topic.pedidos.arn]
    }
  }
}

resource "aws_sqs_queue_policy" "q" {
  for_each  = local.suscriptores
  queue_url = aws_sqs_queue.q[each.key].id
  policy    = data.aws_iam_policy_document.desde_sns[each.key].json
}
```

**Paso 4: crea las suscripciones.** Con `filter_policy_scope = "MessageBody"` el filtro se evalúa sobre el JSON del mensaje y no sobre sus atributos.

```hcl
resource "aws_sns_topic_subscription" "q" {
  for_each = local.suscriptores

  topic_arn            = aws_sns_topic.pedidos.arn
  protocol             = "sqs"
  endpoint             = aws_sqs_queue.q[each.key].arn
  raw_message_delivery = true
  filter_policy        = each.value
  filter_policy_scope  = each.value == null ? null : "MessageBody"

  depends_on = [aws_sqs_queue_policy.q]
}

output "topic_arn" {
  value = aws_sns_topic.pedidos.arn
}
```

**Paso 5: aplica y publica mensajes.**

```bash
terraform init && terraform apply
T=$(terraform output -raw topic_arn)
aws sns publish --topic-arn "$T" --message '{"tipo": "nuevo", "importe": 50}'
aws sns publish --topic-arn "$T" --message '{"tipo": "nuevo", "importe": 1500}'
aws sns publish --topic-arn "$T" --message '{"tipo": "cancelado", "importe": 2000}'
sleep 5
for c in facturacion envios alertas; do
  URL=$(aws sqs get-queue-url --queue-name "tf-curso-$c" --query QueueUrl --output text)
  echo "$c: $(aws sqs get-queue-attributes --queue-url "$URL" --attribute-names ApproximateNumberOfMessages --query Attributes.ApproximateNumberOfMessages --output text)"
done
# facturacion: 3
# envios: 2
# alertas: 2
```

**Resultado esperado:** cada consumidor recibe solo lo que le interesa sin que el productor sepa nada de ellos. Añadir un consumidor nuevo es añadir una línea al mapa. Con `raw_message_delivery = true`, cada cola recibe el JSON tal cual se publicó, sin el sobre de SNS.

</details>

### 79. EventBridge: bus propio, reglas, archivo y Scheduler

En `ej79/`, construye un bus de eventos para una tienda:

- Un bus `tf-curso-tienda` con un **archivo** que guarde los eventos 7 días, para poder reproducirlos.
- Una regla que envíe todos los eventos `PedidoCreado` de la fuente `tienda.pedidos` a una cola `tf-curso-pedidos-creados`.
- Una regla que envíe a una cola `tf-curso-pedidos-grandes` solo los pedidos con `importe` mayor o igual que 1000.
- Una planificación de **EventBridge Scheduler** que, de lunes a viernes a las 8:00 (hora de Madrid), envíe un mensaje `informe-diario` a una tercera cola.

**Documentación oficial:** [`aws_cloudwatch_event_bus`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_bus) · [`aws_cloudwatch_event_rule`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_rule) · [`aws_cloudwatch_event_target`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_target) · [`aws_cloudwatch_event_archive`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_archive) · [`aws_scheduler_schedule`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/scheduler_schedule)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el bus y su archivo.**

```hcl
resource "aws_cloudwatch_event_bus" "tienda" {
  name = "tf-curso-tienda"
}

resource "aws_cloudwatch_event_archive" "tienda" {
  name             = "tf-curso-tienda"
  event_source_arn = aws_cloudwatch_event_bus.tienda.arn
  retention_days   = 7
}
```

**Paso 2: define las reglas en un mapa.** Cada patrón se guarda ya codificado en JSON, así el mapa tiene un tipo uniforme (`map(string)`) aunque los patrones tengan formas distintas.

```hcl
locals {
  reglas = {
    pedidos-creados = jsonencode({
      source      = ["tienda.pedidos"]
      detail-type = ["PedidoCreado"]
    })
    pedidos-grandes = jsonencode({
      source      = ["tienda.pedidos"]
      detail-type = ["PedidoCreado"]
      detail      = { importe = [{ numeric = [">=", 1000] }] }
    })
  }
}

resource "aws_sqs_queue" "destino" {
  for_each = local.reglas
  name     = "tf-curso-${each.key}"
}

resource "aws_cloudwatch_event_rule" "r" {
  for_each       = local.reglas
  name           = "tf-curso-${each.key}"
  event_bus_name = aws_cloudwatch_event_bus.tienda.name
  event_pattern  = each.value
}

resource "aws_cloudwatch_event_target" "r" {
  for_each       = local.reglas
  rule           = aws_cloudwatch_event_rule.r[each.key].name
  event_bus_name = aws_cloudwatch_event_bus.tienda.name
  arn            = aws_sqs_queue.destino[each.key].arn
}
```

**Paso 3: permite que EventBridge escriba en las colas.**

```hcl
data "aws_iam_policy_document" "desde_eventbridge" {
  for_each = local.reglas

  statement {
    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.destino[each.key].arn]
    principals {
      type        = "Service"
      identifiers = ["events.amazonaws.com"]
    }
    condition {
      test     = "ArnEquals"
      variable = "aws:SourceArn"
      values   = [aws_cloudwatch_event_rule.r[each.key].arn]
    }
  }
}

resource "aws_sqs_queue_policy" "destino" {
  for_each  = local.reglas
  queue_url = aws_sqs_queue.destino[each.key].id
  policy    = data.aws_iam_policy_document.desde_eventbridge[each.key].json
}
```

**Paso 4: crea la planificación.** A diferencia de las reglas, Scheduler **asume un rol** para invocar el destino, y admite zona horaria.

```hcl
resource "aws_sqs_queue" "informes" {
  name = "tf-curso-informes"
}

data "aws_iam_policy_document" "confianza_scheduler" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["scheduler.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "scheduler" {
  name               = "tf-curso-scheduler"
  assume_role_policy = data.aws_iam_policy_document.confianza_scheduler.json
}

resource "aws_iam_role_policy" "scheduler" {
  name = "enviar-informes"
  role = aws_iam_role.scheduler.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "sqs:SendMessage"
      Resource = aws_sqs_queue.informes.arn
    }]
  })
}

resource "aws_scheduler_schedule" "informe_diario" {
  name                         = "tf-curso-informe-diario"
  schedule_expression          = "cron(0 8 ? * MON-FRI *)"
  schedule_expression_timezone = "Europe/Madrid"

  flexible_time_window {
    mode = "OFF"
  }

  target {
    arn      = aws_sqs_queue.informes.arn
    role_arn = aws_iam_role.scheduler.arn
    input    = jsonencode({ tarea = "informe-diario" })
  }
}
```

**Paso 5: aplica y envía eventos.**

```bash
terraform init && terraform apply
aws events put-events --entries '[
  {"EventBusName": "tf-curso-tienda", "Source": "tienda.pedidos", "DetailType": "PedidoCreado", "Detail": "{\"id\": \"1\", \"importe\": 40}"},
  {"EventBusName": "tf-curso-tienda", "Source": "tienda.pedidos", "DetailType": "PedidoCreado", "Detail": "{\"id\": \"2\", \"importe\": 1200}"}
]'
for c in pedidos-creados pedidos-grandes; do
  URL=$(aws sqs get-queue-url --queue-name "tf-curso-$c" --query QueueUrl --output text)
  echo "$c: $(aws sqs receive-message --queue-url "$URL" --max-number-of-messages 10 --query 'length(Messages)')"
done
# pedidos-creados: 2
# pedidos-grandes: 1
```

Para probar la planificación sin esperar, cambia temporalmente la expresión a `rate(2 minutes)`, aplica y revisa la cola `tf-curso-informes`.

**Resultado esperado:** los eventos se enrutan según su contenido y quedan archivados para reproducirlos (`aws events start-replay`). Recuerda la diferencia: las reglas de EventBridge escriben en SQS gracias a la **política de la cola**, mientras que Scheduler lo hace con un **rol** que asume.

</details>

### 80. Step Functions: un flujo sin código

En `ej80/`, crea una máquina de estados `tf-curso-pedido` que procese un pedido de la forma `{"id": "p1", "importe": 50}` **sin ninguna Lambda**, usando integraciones directas con servicios de AWS:

1. **Validar:** si `importe` es menor o igual que 0, termina en un estado de fallo `ImporteInvalido`.
2. **Guardar:** escribe el pedido en una tabla DynamoDB, con reintentos ante errores transitorios.
3. **Notificar:** envía el pedido a una cola SQS.

Genera la definición con `jsonencode` a partir de los ARN de los recursos.

**Documentación oficial:** [`aws_sfn_state_machine`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sfn_state_machine) · [`jsonencode`](https://developer.hashicorp.com/terraform/language/functions/jsonencode) · [`aws_iam_role_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea los destinos.**

```hcl
resource "aws_dynamodb_table" "pedidos" {
  name         = "tf-curso-sfn-pedidos"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

resource "aws_sqs_queue" "notificaciones" {
  name = "tf-curso-sfn-notificaciones"
}
```

**Paso 2: crea el rol de la máquina de estados.**

```hcl
data "aws_iam_policy_document" "confianza_sfn" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["states.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "sfn" {
  name               = "tf-curso-sfn-pedido"
  assume_role_policy = data.aws_iam_policy_document.confianza_sfn.json
}

data "aws_iam_policy_document" "sfn" {
  statement {
    actions   = ["dynamodb:PutItem"]
    resources = [aws_dynamodb_table.pedidos.arn]
  }
  statement {
    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.notificaciones.arn]
  }
}

resource "aws_iam_role_policy" "sfn" {
  name   = "pedido"
  role   = aws_iam_role.sfn.id
  policy = data.aws_iam_policy_document.sfn.json
}
```

**Paso 3: escribe la definición.** En Amazon States Language, una clave terminada en `.$` indica que su valor es una ruta o una función intrínseca, no un literal. En HCL esas claves van entre comillas.

```hcl
locals {
  definicion = {
    Comment = "Procesa un pedido"
    StartAt = "Validar"
    States = {
      Validar = {
        Type = "Choice"
        Choices = [{
          Variable              = "$.importe"
          NumericLessThanEquals = 0
          Next                  = "Rechazado"
        }]
        Default = "Guardar"
      }

      Guardar = {
        Type     = "Task"
        Resource = "arn:aws:states:::dynamodb:putItem"
        Parameters = {
          TableName = aws_dynamodb_table.pedidos.name
          Item = {
            id      = { "S.$" = "$.id" }
            importe = { "N.$" = "States.JsonToString($.importe)" }
          }
        }
        ResultPath = null # conserva la entrada original para el siguiente estado
        Retry = [{
          ErrorEquals     = ["States.TaskFailed"]
          IntervalSeconds = 2
          MaxAttempts     = 3
          BackoffRate     = 2
        }]
        Next = "Notificar"
      }

      Notificar = {
        Type     = "Task"
        Resource = "arn:aws:states:::sqs:sendMessage"
        Parameters = {
          QueueUrl        = aws_sqs_queue.notificaciones.url
          "MessageBody.$" = "$"
        }
        End = true
      }

      Rechazado = {
        Type  = "Fail"
        Error = "ImporteInvalido"
        Cause = "El importe debe ser mayor que 0"
      }
    }
  }
}
```

**Paso 4: crea la máquina de estados.**

```hcl
resource "aws_sfn_state_machine" "pedido" {
  name       = "tf-curso-pedido"
  type       = "STANDARD"
  role_arn   = aws_iam_role.sfn.arn
  definition = jsonencode(local.definicion)

  depends_on = [aws_iam_role_policy.sfn]
}

output "arn" {
  value = aws_sfn_state_machine.pedido.arn
}
```

**Paso 5: aplica y ejecuta.**

```bash
terraform init && terraform apply
SM=$(terraform output -raw arn)

E1=$(aws stepfunctions start-execution --state-machine-arn "$SM" \
  --input '{"id": "p1", "importe": 50}' --query executionArn --output text)
E2=$(aws stepfunctions start-execution --state-machine-arn "$SM" \
  --input '{"id": "p2", "importe": 0}' --query executionArn --output text)
sleep 5
aws stepfunctions describe-execution --execution-arn "$E1" --query status   # "SUCCEEDED"
aws stepfunctions describe-execution --execution-arn "$E2" --query '[status, error]'
# ["FAILED", "ImporteInvalido"]

aws dynamodb get-item --table-name tf-curso-sfn-pedidos --key '{"id": {"S": "p1"}}'
```

**Paso 6: revisa la ejecución en la consola.** En *Step Functions → tf-curso-pedido*, abre la ejecución `p1` y observa la entrada y la salida de cada estado en la vista de grafo.

**Resultado esperado:** un flujo de tres pasos sin una sola línea de código de aplicación. Al generar la definición con `jsonencode`, Terraform valida la sintaxis HCL e inserta los ARN y las URL reales; si prefieres mantener la definición en un archivo `.asl.json`, cárgala con `templatefile` (ejercicio 22).

</details>
### 81. Observabilidad con CloudWatch: filtros de métricas, alarmas y dashboard

En `ej81/`, despliega con el módulo del ejercicio 74 una función que escriba logs en JSON y falle cuando el evento incluya `"fallar": true`. Después:

- Crea un **filtro de métricas** que cuente las líneas de log con nivel `ERROR` en una métrica propia.
- Crea dos alarmas: una sobre esa métrica y otra sobre la métrica estándar `Errors` de Lambda. Ambas notifican a un topic SNS con una suscripción de email.
- Crea un **dashboard** con las invocaciones, los errores y la duración de la función, generado con `jsonencode`.

**Coste:** 10 alarmas y 3 dashboards entran en la capa gratuita.

**Documentación oficial:** [`aws_cloudwatch_log_metric_filter`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_metric_filter) · [`aws_cloudwatch_metric_alarm`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm) · [`aws_cloudwatch_dashboard`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_dashboard) · [`aws_sns_topic_subscription`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sns_topic_subscription)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: escribe la función** en `src/monitorizada/app.py`. Con el formato de logs JSON de Lambda, el módulo `logging` genera objetos con un campo `level`.

```python
import logging

logger = logging.getLogger()
logger.setLevel("INFO")


def handler(event, context):
    if event.get("fallar"):
        logger.error("fallo provocado")
        raise RuntimeError("fallo provocado")
    logger.info("todo bien")
    return {"ok": True}
```

**Paso 2: despliega la función y el topic** (con el `versions.tf` del ejercicio 74).

```hcl
variable "email" {
  type        = string
  description = "Email que recibirá las alarmas"
}

module "fn" {
  source = "../ej74/modules/lambda-python"
  nombre = "tf-curso-monitorizada"
  codigo = "${path.module}/src/monitorizada"
}

resource "aws_sns_topic" "alarmas" {
  name = "tf-curso-alarmas"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alarmas.arn
  protocol  = "email"
  endpoint  = var.email
}
```

**Paso 3: crea el filtro de métricas.** El patrón `{ $.level = "ERROR" }` selecciona las líneas JSON con ese valor.

```hcl
resource "aws_cloudwatch_log_metric_filter" "errores" {
  name           = "tf-curso-errores"
  log_group_name = "/aws/lambda/${module.fn.nombre}"
  pattern        = "{ $.level = \"ERROR\" }"

  metric_transformation {
    name          = "ErroresAplicacion"
    namespace     = "TfCurso"
    value         = "1"
    default_value = "0"
  }
}
```

**Paso 4: crea las alarmas.** `treat_missing_data = "notBreaching"` evita que la alarma pase a `INSUFFICIENT_DATA` cuando la función no se invoca.

```hcl
locals {
  alarmas = {
    errores-aplicacion = {
      namespace  = "TfCurso"
      metrica    = "ErroresAplicacion"
      dimensions = null
    }
    errores-lambda = {
      namespace  = "AWS/Lambda"
      metrica    = "Errors"
      dimensions = { FunctionName = module.fn.nombre }
    }
  }
}

resource "aws_cloudwatch_metric_alarm" "a" {
  for_each = local.alarmas

  alarm_name          = "tf-curso-${each.key}"
  namespace           = each.value.namespace
  metric_name         = each.value.metrica
  dimensions          = each.value.dimensions
  statistic           = "Sum"
  period              = 60
  evaluation_periods  = 1
  threshold           = 1
  comparison_operator = "GreaterThanOrEqualToThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alarmas.arn]
  ok_actions          = [aws_sns_topic.alarmas.arn]

  depends_on = [aws_cloudwatch_log_metric_filter.errores]
}
```

**Paso 5: crea el dashboard.** El cuerpo es un JSON con una lista de *widgets*; generarlo con `jsonencode` permite usar el nombre real de la función y la región.

```hcl
data "aws_region" "actual" {}

resource "aws_cloudwatch_dashboard" "fn" {
  dashboard_name = "tf-curso-monitorizada"
  dashboard_body = jsonencode({
    widgets = [
      for i, m in ["Invocations", "Errors", "Duration"] : {
        type   = "metric"
        x      = i * 8
        y      = 0
        width  = 8
        height = 6
        properties = {
          title   = m
          region  = data.aws_region.actual.region
          stat    = m == "Duration" ? "Average" : "Sum"
          period  = 60
          metrics = [["AWS/Lambda", m, "FunctionName", module.fn.nombre]]
        }
      }
    ]
  })
}
```

**Paso 6: aplica, confirma el email y provoca errores.**

```bash
terraform init && terraform apply -var="email=tu@correo.com"
# confirma la suscripción en el correo que recibes

for i in 1 2 3; do
  aws lambda invoke --function-name tf-curso-monitorizada \
    --cli-binary-format raw-in-base64-out --payload '{"fallar": true}' /dev/null
done
sleep 120
aws cloudwatch describe-alarms --alarm-name-prefix tf-curso- --query 'MetricAlarms[].[AlarmName,StateValue]'
# [["tf-curso-errores-aplicacion", "ALARM"], ["tf-curso-errores-lambda", "ALARM"]]
```

Para probar la notificación sin esperar, fuerza el estado: `aws cloudwatch set-alarm-state --alarm-name tf-curso-errores-lambda --state-value ALARM --state-reason prueba`.

**Resultado esperado:** recibes un email por cada alarma y el dashboard *tf-curso-monitorizada* muestra las tres métricas. La suscripción de email queda pendiente hasta que la confirmas: Terraform no puede confirmarla por ti.

</details>

### 82. Control de costes: presupuestos y detección de anomalías

En `ej82/`, protege tu cuenta de laboratorio frente a sustos en la factura:

- Un presupuesto mensual de 10 USD que avise por email al llegar al 80 % del gasto **real** y cuando la **previsión** supere el 100 %.
- Un segundo presupuesto que solo cuente el gasto de los recursos con la etiqueta `Proyecto = tf-curso`.
- *(Opcional)* Un monitor de anomalías de coste por servicio con un aviso diario cuando el impacto supere 5 USD.

**Documentación oficial:** [`aws_budgets_budget`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/budgets_budget) · [`aws_ce_anomaly_monitor`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ce_anomaly_monitor) · [`aws_ce_anomaly_subscription`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ce_anomaly_subscription)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: declara las variables.**

```hcl
variable "emails" {
  type = list(string)

  validation {
    condition     = length(var.emails) > 0 && alltrue([for e in var.emails : can(regex("^[^@\\s]+@[^@\\s]+\\.[^@\\s]+$", e))])
    error_message = "Indica al menos un email válido."
  }
}

variable "limite_usd" {
  type    = number
  default = 10
}
```

**Paso 2: define los avisos una sola vez** y genéralos con un bloque `dynamic`.

```hcl
locals {
  avisos = [
    { umbral = 80, tipo = "ACTUAL" },
    { umbral = 100, tipo = "FORECASTED" },
  ]
}

resource "aws_budgets_budget" "cuenta" {
  name         = "tf-curso-cuenta"
  budget_type  = "COST"
  limit_amount = tostring(var.limite_usd)
  limit_unit   = "USD"
  time_unit    = "MONTHLY"

  dynamic "notification" {
    for_each = local.avisos
    content {
      comparison_operator        = "GREATER_THAN"
      threshold                  = notification.value.umbral
      threshold_type             = "PERCENTAGE"
      notification_type          = notification.value.tipo
      subscriber_email_addresses = var.emails
    }
  }
}
```

**Paso 3: crea el presupuesto por etiqueta.** El filtro usa el formato `user:<clave>$<valor>`. La etiqueta debe estar **activada como etiqueta de asignación de costes** en *Billing → Cost allocation tags*; si no, el presupuesto siempre marca 0.

```hcl
resource "aws_budgets_budget" "proyecto" {
  name         = "tf-curso-proyecto"
  budget_type  = "COST"
  limit_amount = "5"
  limit_unit   = "USD"
  time_unit    = "MONTHLY"

  cost_filter {
    name   = "TagKeyValue"
    values = ["user:Proyecto$tf-curso"]
  }

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 100
    threshold_type             = "PERCENTAGE"
    notification_type          = "ACTUAL"
    subscriber_email_addresses = var.emails
  }
}
```

**Paso 4 (opcional): detecta anomalías.** Una cuenta solo admite un monitor de servicios: si ya existe uno (AWS crea uno por defecto en muchas cuentas), impórtalo con un bloque `import` en lugar de crearlo.

```hcl
resource "aws_ce_anomaly_monitor" "servicios" {
  name              = "tf-curso-servicios"
  monitor_type      = "DIMENSIONAL"
  monitor_dimension = "SERVICE"
}

resource "aws_ce_anomaly_subscription" "diaria" {
  name             = "tf-curso-anomalias"
  frequency        = "DAILY"
  monitor_arn_list = [aws_ce_anomaly_monitor.servicios.arn]

  dynamic "subscriber" {
    for_each = var.emails
    content {
      type    = "EMAIL"
      address = subscriber.value
    }
  }

  threshold_expression {
    dimension {
      key           = "ANOMALY_TOTAL_IMPACT_ABSOLUTE"
      match_options = ["GREATER_THAN_OR_EQUAL"]
      values        = ["5"]
    }
  }
}
```

**Paso 5: aplica y revisa.**

```bash
terraform init && terraform apply -var='emails=["tu@correo.com"]'
aws budgets describe-budgets --account-id "$(aws sts get-caller-identity --query Account --output text)" \
  --query 'Budgets[].[BudgetName, BudgetLimit.Amount, CalculatedSpend.ActualSpend.Amount]'
```

**Resultado esperado:** dos presupuestos visibles en *Billing → Budgets*. Son la primera pieza que conviene desplegar en cualquier cuenta de laboratorio; a diferencia del resto de ejercicios, puedes **mantenerlos** después del curso. Los datos de facturación se actualizan varias veces al día, no en tiempo real.

</details>

### 83. Módulo de VPC de referencia: subredes multi-AZ y NAT opcional

En `ej83/modules/vpc/`, escribe tu propio módulo de VPC (sin usar el del Registry) y úsalo desde `ej83/`:

- Entradas: nombre, CIDR, número de zonas (2 o 3), y dos interruptores: `crear_nat` y `nat_por_zona`.
- Una subred pública y una privada por zona, con CIDR calculados con `cidrsubnet`.
- Internet gateway, una tabla de rutas pública y una tabla privada **por zona**.
- Si `crear_nat = true`: un NAT gateway (o uno por zona si `nat_por_zona = true`) y la ruta por defecto de cada tabla privada hacia el NAT de su zona, o hacia el único NAT.
- Outputs en forma de mapas `zona => id`.

**Coste:** la VPC, las subredes y las tablas de rutas son gratuitas. Cada NAT gateway cuesta unos 0,045 USD por hora más el tráfico, y la IP elástica también se factura: deja `crear_nat = false` salvo cuando lo necesites.

**Documentación oficial:** [`aws_vpc`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc) · [`aws_subnet`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet) · [`aws_route_table`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table) · [`aws_nat_gateway`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/nat_gateway) · [`cidrsubnet`](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: define las variables** en `modules/vpc/variables.tf`.

```hcl
variable "nombre" {
  type = string
}

variable "cidr" {
  type    = string
  default = "10.0.0.0/16"

  validation {
    condition     = can(cidrhost(var.cidr, 0)) && tonumber(split("/", var.cidr)[1]) <= 20
    error_message = "Indica un CIDR válido de tamaño /20 o mayor."
  }
}

variable "num_zonas" {
  type    = number
  default = 2

  validation {
    condition     = contains([2, 3], var.num_zonas)
    error_message = "num_zonas debe ser 2 o 3."
  }
}

variable "crear_nat" {
  type    = bool
  default = false
}

variable "nat_por_zona" {
  type    = bool
  default = false
}
```

**Paso 2: calcula zonas y subredes** en `modules/vpc/main.tf`. Las públicas usan los bloques 0, 1, 2 y las privadas el 10, 11, 12, así que añadir una zona no cambia el CIDR de las existentes.

```hcl
data "aws_availability_zones" "disponibles" {
  state = "available"
}

locals {
  zonas = slice(data.aws_availability_zones.disponibles.names, 0, var.num_zonas)

  publicas  = { for i, z in local.zonas : z => cidrsubnet(var.cidr, 4, i) }
  privadas  = { for i, z in local.zonas : z => cidrsubnet(var.cidr, 4, i + 10) }
  zonas_nat = var.crear_nat ? (var.nat_por_zona ? local.zonas : [local.zonas[0]]) : []
}
```

Con una VPC `/16`, `cidrsubnet(var.cidr, 4, i)` produce subredes `/20` de 4096 direcciones.

**Paso 3: crea la VPC, las subredes y el internet gateway.**

```hcl
resource "aws_vpc" "this" {
  cidr_block           = var.cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                 = { Name = var.nombre }
}

resource "aws_subnet" "publica" {
  for_each = local.publicas

  vpc_id                  = aws_vpc.this.id
  availability_zone       = each.key
  cidr_block              = each.value
  map_public_ip_on_launch = true
  tags                    = { Name = "${var.nombre}-publica-${each.key}", Tipo = "publica" }
}

resource "aws_subnet" "privada" {
  for_each = local.privadas

  vpc_id            = aws_vpc.this.id
  availability_zone = each.key
  cidr_block        = each.value
  tags              = { Name = "${var.nombre}-privada-${each.key}", Tipo = "privada" }
}

resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id
  tags   = { Name = var.nombre }
}
```

**Paso 4: crea las tablas de rutas.**

```hcl
resource "aws_route_table" "publica" {
  vpc_id = aws_vpc.this.id
  tags   = { Name = "${var.nombre}-publica" }
}

resource "aws_route" "publica_internet" {
  route_table_id         = aws_route_table.publica.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.this.id
}

resource "aws_route_table_association" "publica" {
  for_each       = aws_subnet.publica
  subnet_id      = each.value.id
  route_table_id = aws_route_table.publica.id
}

resource "aws_route_table" "privada" {
  for_each = local.privadas
  vpc_id   = aws_vpc.this.id
  tags     = { Name = "${var.nombre}-privada-${each.key}" }
}

resource "aws_route_table_association" "privada" {
  for_each       = aws_subnet.privada
  subnet_id      = each.value.id
  route_table_id = aws_route_table.privada[each.key].id
}
```

**Paso 5: añade los NAT gateways opcionales.** Cada tabla privada apunta al NAT de su zona si existe; si no, al único NAT.

```hcl
resource "aws_eip" "nat" {
  for_each = toset(local.zonas_nat)
  domain   = "vpc"
  tags     = { Name = "${var.nombre}-nat-${each.key}" }
}

resource "aws_nat_gateway" "this" {
  for_each      = toset(local.zonas_nat)
  allocation_id = aws_eip.nat[each.key].id
  subnet_id     = aws_subnet.publica[each.key].id
  tags          = { Name = "${var.nombre}-${each.key}" }

  depends_on = [aws_internet_gateway.this]
}

resource "aws_route" "privada_nat" {
  for_each = var.crear_nat ? local.privadas : {}

  route_table_id         = aws_route_table.privada[each.key].id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = try(aws_nat_gateway.this[each.key].id, aws_nat_gateway.this[local.zonas_nat[0]].id)
}
```

**Paso 6: define los outputs** en `modules/vpc/outputs.tf`.

```hcl
output "vpc_id" {
  value = aws_vpc.this.id
}

output "cidr" {
  value = aws_vpc.this.cidr_block
}

output "subredes_publicas" {
  value = { for z, s in aws_subnet.publica : z => s.id }
}

output "subredes_privadas" {
  value = { for z, s in aws_subnet.privada : z => s.id }
}

output "tablas_privadas" {
  value = { for z, t in aws_route_table.privada : z => t.id }
}
```

**Paso 7: úsalo y prueba los interruptores** desde `ej83/main.tf`.

```hcl
variable "crear_nat" {
  type    = bool
  default = false
}

module "vpc" {
  source    = "./modules/vpc"
  nombre    = "tf-curso"
  cidr      = "10.20.0.0/16"
  num_zonas = 2
  crear_nat = var.crear_nat
}

output "red" {
  value = module.vpc
}
```

```bash
terraform init && terraform apply                 # 14 recursos, sin coste
terraform plan -var="crear_nat=true"              # + 1 EIP, 1 NAT, 2 rutas
```

**Resultado esperado:** una VPC de dos zonas con subredes `10.20.0.0/20` y `10.20.16.0/20` (públicas) y `10.20.160.0/20` y `10.20.176.0/20` (privadas). El NAT se activa y desactiva con una variable sin tocar el resto de la red. Este módulo es la base de los ejercicios 84 a 90 y del proyecto 97; destruye la VPC al terminar cada uno.

</details>

### 84. VPC endpoints y Flow Logs

En `ej84/`, usa el módulo de VPC del ejercicio 83 **sin NAT** y añade:

- **Endpoints de tipo gateway** para S3 y DynamoDB, asociados a las tablas de rutas privadas. El de S3 solo debe permitir el acceso a buckets de tu propia cuenta.
- **Endpoints de tipo interfaz** para `ssm`, `ssmmessages` y `ec2messages`, opcionales, con un security group que solo acepte HTTPS desde la VPC. Son los que permiten administrar instancias privadas con Session Manager sin salida a Internet (ejercicio 86).
- **Flow Logs** del tráfico rechazado en un bucket S3, en formato Parquet.

**Coste:** los endpoints gateway y la VPC son gratuitos. Cada endpoint de interfaz cuesta unos 0,01 USD por hora **y por zona**: tres endpoints en dos zonas son unos 0,06 USD por hora.

**Documentación oficial:** [`aws_vpc_endpoint`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_endpoint) · [`aws_flow_log`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/flow_log) · [`aws_vpc_endpoint_route_table_association`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_endpoint_route_table_association)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la red** reutilizando el módulo.

```hcl
module "vpc" {
  source = "../ej83/modules/vpc"
  nombre = "tf-curso-endpoints"
  cidr   = "10.30.0.0/16"
}

data "aws_region" "actual" {}
data "aws_caller_identity" "actual" {}

variable "endpoints_interfaz" {
  type    = bool
  default = false
}
```

**Paso 2: crea los endpoints gateway.** Añaden a las tablas de rutas indicadas una ruta hacia la lista de prefijos del servicio.

```hcl
data "aws_iam_policy_document" "s3_endpoint" {
  statement {
    actions   = ["s3:*"]
    resources = ["*"]
    principals {
      type        = "*"
      identifiers = ["*"]
    }
    condition {
      test     = "StringEquals"
      variable = "aws:ResourceAccount"
      values   = [data.aws_caller_identity.actual.account_id]
    }
  }
}

resource "aws_vpc_endpoint" "gateway" {
  for_each = {
    s3       = data.aws_iam_policy_document.s3_endpoint.json
    dynamodb = null
  }

  vpc_id            = module.vpc.vpc_id
  service_name      = "com.amazonaws.${data.aws_region.actual.region}.${each.key}"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = values(module.vpc.tablas_privadas)
  policy            = each.value
  tags              = { Name = "tf-curso-${each.key}" }
}
```

La política de S3 limitada a `aws:ResourceAccount` impide que una instancia comprometida suba datos a un bucket de otra cuenta, pero también bloquea los buckets de AWS (por ejemplo, los repositorios de paquetes de Amazon Linux). En producción, añade las excepciones que necesites.

**Paso 3: crea los endpoints de interfaz opcionales.**

```hcl
resource "aws_security_group" "endpoints" {
  count       = var.endpoints_interfaz ? 1 : 0
  name        = "tf-curso-endpoints"
  description = "HTTPS desde la VPC hacia los endpoints"
  vpc_id      = module.vpc.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "endpoints_https" {
  count             = var.endpoints_interfaz ? 1 : 0
  security_group_id = aws_security_group.endpoints[0].id
  cidr_ipv4         = module.vpc.cidr
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
}

resource "aws_vpc_endpoint" "interfaz" {
  for_each = var.endpoints_interfaz ? toset(["ssm", "ssmmessages", "ec2messages"]) : toset([])

  vpc_id              = module.vpc.vpc_id
  service_name        = "com.amazonaws.${data.aws_region.actual.region}.${each.key}"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = values(module.vpc.subredes_privadas)
  security_group_ids  = [aws_security_group.endpoints[0].id]
  private_dns_enabled = true
  tags                = { Name = "tf-curso-${each.key}" }
}
```

`private_dns_enabled = true` hace que `ssm.us-east-1.amazonaws.com` se resuelva a las IP privadas del endpoint dentro de la VPC, así que los clientes no necesitan ninguna configuración.

**Paso 4: activa los Flow Logs.** Al escribir en S3, el servicio de logs añade al bucket la política que necesita.

```hcl
resource "aws_s3_bucket" "flow_logs" {
  bucket_prefix = "tf-curso-flowlogs-"
  force_destroy = true
}

resource "aws_flow_log" "rechazado" {
  vpc_id                   = module.vpc.vpc_id
  traffic_type             = "REJECT"
  log_destination_type     = "s3"
  log_destination          = aws_s3_bucket.flow_logs.arn
  max_aggregation_interval = 60

  destination_options {
    file_format        = "parquet"
    per_hour_partition = true
  }
}
```

**Paso 5: aplica y comprueba las rutas.**

```bash
terraform init && terraform apply
aws ec2 describe-route-tables --filters Name=tag:Name,Values='tf-curso-endpoints-privada-*' \
  --query 'RouteTables[].Routes[].[DestinationPrefixListId, GatewayId]' --output table
# pl-xxxxxxxx   vpce-...   (S3)
# pl-yyyyyyyy   vpce-...   (DynamoDB)
```

Activa los de interfaz solo cuando los necesites: `terraform apply -var="endpoints_interfaz=true"`.

**Resultado esperado:** las subredes privadas llegan a S3 y DynamoDB sin NAT y sin coste, y el tráfico rechazado queda registrado en S3 (los primeros archivos tardan unos minutos). Los endpoints de interfaz son la alternativa al NAT para los servicios que no tienen endpoint gateway.

</details>

### 85. Security groups encadenados y Network ACLs

En `ej85/`, sobre la red del módulo del ejercicio 83, modela el tráfico de una aplicación de tres capas:

- `alb`: acepta HTTP y HTTPS desde Internet y solo puede enviar tráfico al puerto 8080 de `app`.
- `app`: acepta el puerto 8080 **solo desde el security group** `alb`, y puede salir por HTTPS a Internet y al 5432 de `db`.
- `db`: acepta el 5432 solo desde `app` y no tiene ninguna regla de salida.

Define todas las reglas en dos mapas (entrada y salida). Añade una Network ACL a las subredes privadas que solo permita tráfico desde la VPC y las respuestas de Internet, y explica por qué una ACL necesita reglas que un security group no necesita.

**Documentación oficial:** [`aws_vpc_security_group_ingress_rule`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_security_group_ingress_rule) · [`aws_vpc_security_group_egress_rule`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_security_group_egress_rule) · [`aws_network_acl`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/network_acl) · [`aws_network_acl_rule`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/network_acl_rule)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la red y los grupos.** Un `aws_security_group` creado por Terraform elimina la regla de salida por defecto, así que el grupo empieza sin ninguna regla.

```hcl
module "vpc" {
  source = "../ej83/modules/vpc"
  nombre = "tf-curso-capas"
  cidr   = "10.40.0.0/16"
}

resource "aws_security_group" "sg" {
  for_each    = toset(["alb", "app", "db"])
  name        = "tf-curso-${each.key}"
  description = "Capa ${each.key}"
  vpc_id      = module.vpc.vpc_id
  tags        = { Name = "tf-curso-${each.key}" }
}
```

**Paso 2: define las reglas en mapas.** Todos los elementos tienen los mismos atributos (`null` cuando no aplican), así el mapa tiene un tipo uniforme.

```hcl
locals {
  entrada = {
    alb-http      = { sg = "alb", puerto = 80, cidr = "0.0.0.0/0", origen = null }
    alb-https     = { sg = "alb", puerto = 443, cidr = "0.0.0.0/0", origen = null }
    app-desde-alb = { sg = "app", puerto = 8080, cidr = null, origen = "alb" }
    db-desde-app  = { sg = "db", puerto = 5432, cidr = null, origen = "app" }
  }

  salida = {
    alb-hacia-app = { sg = "alb", puerto = 8080, cidr = null, destino = "app" }
    app-https     = { sg = "app", puerto = 443, cidr = "0.0.0.0/0", destino = null }
    app-hacia-db  = { sg = "app", puerto = 5432, cidr = null, destino = "db" }
  }
}
```

**Paso 3: genera las reglas.** Una regla tiene o un CIDR o un security group de referencia, nunca los dos.

```hcl
resource "aws_vpc_security_group_ingress_rule" "r" {
  for_each = local.entrada

  security_group_id            = aws_security_group.sg[each.value.sg].id
  ip_protocol                  = "tcp"
  from_port                    = each.value.puerto
  to_port                      = each.value.puerto
  cidr_ipv4                    = each.value.cidr
  referenced_security_group_id = each.value.origen == null ? null : aws_security_group.sg[each.value.origen].id
  tags                         = { Name = each.key }
}

resource "aws_vpc_security_group_egress_rule" "r" {
  for_each = local.salida

  security_group_id            = aws_security_group.sg[each.value.sg].id
  ip_protocol                  = "tcp"
  from_port                    = each.value.puerto
  to_port                      = each.value.puerto
  cidr_ipv4                    = each.value.cidr
  referenced_security_group_id = each.value.destino == null ? null : aws_security_group.sg[each.value.destino].id
  tags                         = { Name = each.key }
}
```

**Paso 4: crea la ACL de las subredes privadas.** Las ACL **no tienen estado**: la respuesta a una conexión saliente entra por un puerto efímero (1024-65535) y necesita su propia regla de entrada. Los security groups sí tienen estado y permiten las respuestas automáticamente.

```hcl
resource "aws_network_acl" "privada" {
  vpc_id     = module.vpc.vpc_id
  subnet_ids = values(module.vpc.subredes_privadas)
  tags       = { Name = "tf-curso-privada" }
}

locals {
  acl = {
    100 = { salida = false, cidr = module.vpc.cidr, desde = 0, hasta = 0, protocolo = "-1" }
    110 = { salida = false, cidr = "0.0.0.0/0", desde = 1024, hasta = 65535, protocolo = "tcp" }
    200 = { salida = true, cidr = "0.0.0.0/0", desde = 0, hasta = 0, protocolo = "-1" }
  }
}

resource "aws_network_acl_rule" "r" {
  for_each = local.acl

  network_acl_id = aws_network_acl.privada.id
  rule_number    = tonumber(each.key)
  egress         = each.value.salida
  protocol       = each.value.protocolo
  rule_action    = "allow"
  cidr_block     = each.value.cidr
  from_port      = each.value.desde
  to_port        = each.value.hasta
}
```

Todo lo que no cumpla ninguna regla lo rechaza la regla final implícita `*` (deny).

**Paso 5: aplica y revisa.**

```bash
terraform init && terraform apply
SG_DB=$(aws ec2 describe-security-groups --filters Name=group-name,Values=tf-curso-db --query 'SecurityGroups[0].GroupId' --output text)
aws ec2 describe-security-group-rules --filters Name=group-id,Values=$SG_DB \
  --query 'SecurityGroupRules[].{salida:IsEgress,puerto:FromPort,origen:ReferencedGroupInfo.GroupId}'
# una sola regla de entrada al 5432 desde el grupo app, y ninguna de salida
```

**Resultado esperado:** cada capa solo puede hablar con la siguiente. Referenciar security groups en lugar de CIDR hace que las reglas sigan siendo válidas aunque las instancias cambien de IP o de subred. Mantén las ACL simples: son una segunda barrera a nivel de subred, no el sitio para modelar la aplicación.

</details>
### 86. Instancia EC2 sin SSH: Session Manager, IMDSv2 y `user_data`

En `ej86/`, lanza una instancia EC2 en una subred pública de la VPC del ejercicio 83 que se administre **solo** con AWS Systems Manager:

- AMI de Amazon Linux 2023 obtenida del parámetro público de SSM, sin que una AMI nueva provoque el reemplazo de la instancia.
- Sin par de claves y con un security group **sin reglas de entrada**.
- Un instance profile con la política `AmazonSSMManagedInstanceCore`.
- IMDSv2 obligatorio y volumen raíz `gp3` cifrado.
- Un script `user_data` generado con `templatefile` que instale nginx con una página cuyo título venga de una variable; si cambia el script, la instancia se reemplaza.

**Coste:** una `t3.micro` cuesta unos 0,01 USD por hora (gratis en las cuentas con capa gratuita).

**Documentación oficial:** [`aws_instance`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance) · [`aws_iam_instance_profile`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_instance_profile) · [`templatefile`](https://developer.hashicorp.com/terraform/language/functions/templatefile) · [Meta-argumento `lifecycle`](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la red, la AMI y el security group.** Sin reglas de entrada nadie puede conectarse a la instancia; la salida HTTPS basta para hablar con SSM y descargar paquetes.

```hcl
module "vpc" {
  source = "../ej83/modules/vpc"
  nombre = "tf-curso-ec2"
  cidr   = "10.50.0.0/16"
}

data "aws_ssm_parameter" "al2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

resource "aws_security_group" "web" {
  name        = "tf-curso-ec2"
  description = "Sin entrada, solo salida HTTPS"
  vpc_id      = module.vpc.vpc_id
}

resource "aws_vpc_security_group_egress_rule" "https" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 443
  to_port           = 443
  ip_protocol       = "tcp"
}
```

**Paso 2: crea el rol y el instance profile.** EC2 no usa el rol directamente, sino un *instance profile* que lo contiene.

```hcl
data "aws_iam_policy_document" "confianza_ec2" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "ec2" {
  name               = "tf-curso-ec2-ssm"
  assume_role_policy = data.aws_iam_policy_document.confianza_ec2.json
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.ec2.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "ec2" {
  name = "tf-curso-ec2-ssm"
  role = aws_iam_role.ec2.name
}
```

**Paso 3: escribe la plantilla** `templates/user_data.sh.tftpl`. Terraform sustituye `${titulo}` al renderizar; el resto es bash normal.

```bash
#!/bin/bash
set -euxo pipefail
dnf install -y nginx
cat > /usr/share/nginx/html/index.html <<'HTML'
<h1>${titulo}</h1>
HTML
systemctl enable --now nginx
```

**Paso 4: crea la instancia.**

```hcl
variable "titulo" {
  type    = string
  default = "Servidor gestionado por Terraform"
}

resource "aws_instance" "web" {
  ami                    = nonsensitive(data.aws_ssm_parameter.al2023.value)
  instance_type          = "t3.micro"
  subnet_id              = values(module.vpc.subredes_publicas)[0]
  vpc_security_group_ids = [aws_security_group.web.id]
  iam_instance_profile   = aws_iam_instance_profile.ec2.name

  user_data                   = templatefile("${path.module}/templates/user_data.sh.tftpl", { titulo = var.titulo })
  user_data_replace_on_change = true

  metadata_options {
    http_tokens                 = "required" # IMDSv2
    http_put_response_hop_limit = 1
  }

  root_block_device {
    volume_type = "gp3"
    volume_size = 8
    encrypted   = true
  }

  tags = { Name = "tf-curso-web" }

  lifecycle {
    ignore_changes = [ami]
  }
}

output "instancia" {
  value = aws_instance.web.id
}
```

**Paso 5: aplica y administra la instancia sin SSH.** Tras uno o dos minutos, la instancia aparece registrada en Systems Manager.

```bash
terraform init && terraform apply
ID=$(terraform output -raw instancia)
aws ssm describe-instance-information --filters Key=InstanceIds,Values=$ID --query 'InstanceInformationList[].PingStatus'
# ["Online"]

CMD=$(aws ssm send-command --instance-ids "$ID" --document-name AWS-RunShellScript \
  --parameters 'commands=["curl -s localhost"]' --query Command.CommandId --output text)
sleep 5
aws ssm get-command-invocation --command-id "$CMD" --instance-id "$ID" --query StandardOutputContent
# "<h1>Servidor gestionado por Terraform</h1>"
```

Si tienes instalado el *Session Manager plugin*, `aws ssm start-session --target $ID` abre una terminal interactiva.

**Paso 6: comprueba IMDSv2 y el reemplazo.**

```bash
aws ec2 describe-instances --instance-ids "$ID" --query 'Reservations[].Instances[].MetadataOptions.HttpTokens'
# ["required"]
terraform plan -var='titulo=Version 2'
# aws_instance.web must be replaced (user_data_replace_on_change)
```

**Resultado esperado:** una instancia administrable sin puertos abiertos, sin claves SSH y con IMDSv2, que es la mitigación principal frente al robo de credenciales por SSRF. Con `ignore_changes = [ami]`, una AMI nueva no reemplaza la instancia: la actualizas a propósito con `terraform apply -replace=aws_instance.web`.

</details>

### 87. Launch template, Auto Scaling y *instance refresh*

En `ej87/`, convierte la instancia del ejercicio 86 en un grupo de Auto Scaling:

- Un **launch template** con la AMI, el instance profile, IMDSv2, el volumen cifrado y el `user_data` del ejercicio 86 (codificado en base64).
- Un **Auto Scaling group** de 1 a 3 instancias (2 deseadas) repartidas entre las subredes públicas.
- Una política de **target tracking** que mantenga la CPU media en el 50 %.
- Un **instance refresh** automático: al cambiar el launch template, las instancias se sustituyen de forma progresiva manteniendo al menos el 50 % en servicio.

**Coste:** dos `t3.micro`, unos 0,02 USD por hora.

**Documentación oficial:** [`aws_launch_template`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/launch_template) · [`aws_autoscaling_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/autoscaling_group) · [`aws_autoscaling_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/autoscaling_policy) · [`base64encode`](https://developer.hashicorp.com/terraform/language/functions/base64encode)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: reutiliza la base del ejercicio 86.** Copia a `ej87/` el módulo `vpc`, el data source de la AMI, el security group, el rol con su instance profile, la variable `titulo` y la carpeta `templates/`.

**Paso 2: crea el launch template.** En un launch template, `user_data` debe ir en base64; `update_default_version` hace que cada cambio sea la nueva versión por defecto.

```hcl
resource "aws_launch_template" "web" {
  name_prefix            = "tf-curso-web-"
  image_id               = nonsensitive(data.aws_ssm_parameter.al2023.value)
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web.id]
  update_default_version = true

  user_data = base64encode(templatefile("${path.module}/templates/user_data.sh.tftpl", { titulo = var.titulo }))

  iam_instance_profile {
    name = aws_iam_instance_profile.ec2.name
  }

  metadata_options {
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }

  block_device_mappings {
    device_name = "/dev/xvda"
    ebs {
      volume_type = "gp3"
      volume_size = 8
      encrypted   = true
    }
  }

  tag_specifications {
    resource_type = "instance"
    tags          = { Name = "tf-curso-asg" }
  }
}
```

**Paso 3: crea el Auto Scaling group.** Al referenciar `latest_version`, cada versión nueva del launch template cambia el grupo, y el bloque `instance_refresh` hace que ese cambio sustituya las instancias.

```hcl
resource "aws_autoscaling_group" "web" {
  name                = "tf-curso-web"
  min_size            = 1
  max_size            = 3
  desired_capacity    = 2
  vpc_zone_identifier = values(module.vpc.subredes_publicas)
  health_check_type   = "EC2"

  launch_template {
    id      = aws_launch_template.web.id
    version = aws_launch_template.web.latest_version
  }

  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
      instance_warmup        = 60
    }
  }

  tag {
    key                 = "Proyecto"
    value               = "tf-curso"
    propagate_at_launch = true
  }

  lifecycle {
    ignore_changes = [desired_capacity] # la gestiona el escalado automático
  }
}
```

**Paso 4: añade el escalado por CPU.**

```hcl
resource "aws_autoscaling_policy" "cpu" {
  name                   = "cpu-50"
  autoscaling_group_name = aws_autoscaling_group.web.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    target_value = 50
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
  }
}
```

**Paso 5: aplica y comprueba.**

```bash
terraform init && terraform apply
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names tf-curso-web \
  --query 'AutoScalingGroups[0].Instances[].[InstanceId, AvailabilityZone, LifecycleState]' --output table
```

**Paso 6: provoca un instance refresh.**

```bash
terraform apply -var='titulo=Version 2'
# ~ aws_launch_template.web: latest_version 1 -> 2
# ~ aws_autoscaling_group.web: launch_template.version "1" -> "2"
aws autoscaling describe-instance-refreshes --auto-scaling-group-name tf-curso-web \
  --query 'InstanceRefreshes[0].[Status, PercentageComplete]'
# ["InProgress", 50]  ...  ["Successful", 100]
```

**Paso 7: prueba la autorreparación.** Termina una instancia a mano y observa cómo el grupo lanza otra para volver a la capacidad deseada:

```bash
aws ec2 terminate-instances --instance-ids <una-de-las-instancias>
```

**Resultado esperado:** dos instancias en zonas distintas que se sustituyen de forma progresiva cuando cambia su configuración. Sin `ignore_changes = [desired_capacity]`, cada `apply` devolvería el grupo a 2 instancias aunque el escalado automático hubiera decidido otra cosa.

</details>

### 88. Application Load Balancer delante del Auto Scaling group

En `ej88/`, añade un **ALB** público al ejercicio 87:

- El ALB está en las subredes públicas y acepta HTTP desde Internet.
- Las instancias solo aceptan el puerto 80 **desde el security group del ALB**.
- Un target group con *health check* en `/`, al que el ASG registra sus instancias, y un listener HTTP.
- El ASG usa los health checks del balanceador.
- La página de cada instancia muestra su ID, obtenido con IMDSv2 desde el `user_data`, para ver el reparto de carga.

**Coste:** un ALB cuesta unos 0,0225 USD por hora más el uso (LCU), además de las instancias.

**Documentación oficial:** [`aws_lb`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb) · [`aws_lb_target_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_target_group) · [`aws_lb_listener`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb_listener) · [Strings y plantillas: escapar `$${}`](https://developer.hashicorp.com/terraform/language/expressions/strings)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: cambia la plantilla** `templates/user_data.sh.tftpl`. En una plantilla de Terraform, `$${...}` produce un `${...}` literal para bash; `$VAR` sin llaves no necesita escaparse.

```bash
#!/bin/bash
set -euxo pipefail
dnf install -y nginx
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
echo "<h1>${titulo}</h1><p>Instancia: $${ID}</p>" > /usr/share/nginx/html/index.html
systemctl enable --now nginx
```

**Paso 2: crea los security groups.** El de las instancias referencia al del ALB.

```hcl
resource "aws_security_group" "alb" {
  name        = "tf-curso-alb"
  description = "HTTP desde Internet"
  vpc_id      = module.vpc.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "alb_http" {
  security_group_id = aws_security_group.alb.id
  cidr_ipv4         = "0.0.0.0/0"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "alb_a_instancias" {
  security_group_id            = aws_security_group.alb.id
  referenced_security_group_id = aws_security_group.web.id
  from_port                    = 80
  to_port                      = 80
  ip_protocol                  = "tcp"
}

resource "aws_vpc_security_group_ingress_rule" "web_desde_alb" {
  security_group_id            = aws_security_group.web.id
  referenced_security_group_id = aws_security_group.alb.id
  from_port                    = 80
  to_port                      = 80
  ip_protocol                  = "tcp"
}
```

**Paso 3: crea el balanceador, el target group y el listener.**

```hcl
resource "aws_lb" "web" {
  name               = "tf-curso-web"
  load_balancer_type = "application"
  subnets            = values(module.vpc.subredes_publicas)
  security_groups    = [aws_security_group.alb.id]
}

resource "aws_lb_target_group" "web" {
  name                 = "tf-curso-web"
  port                 = 80
  protocol             = "HTTP"
  vpc_id               = module.vpc.vpc_id
  deregistration_delay = 30

  health_check {
    path                = "/"
    matcher             = "200"
    interval            = 15
    healthy_threshold   = 2
    unhealthy_threshold = 2
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.web.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web.arn
  }
}
```

**Paso 4: conecta el ASG al target group.** Añade estos argumentos al `aws_autoscaling_group` del ejercicio 87 (y cambia `health_check_type`):

```hcl
  target_group_arns         = [aws_lb_target_group.web.arn]
  health_check_type         = "ELB"
  health_check_grace_period = 120
```

Con `ELB`, una instancia que falle el health check del balanceador se sustituye, aunque EC2 la considere sana.

**Paso 5: añade el output y aplica.**

```hcl
output "url" {
  value = "http://${aws_lb.web.dns_name}"
}

output "target_group_arn" {
  value = aws_lb_target_group.web.arn
}
```

```bash
terraform init && terraform apply
URL=$(terraform output -raw url)
sleep 90   # tiempo para que las instancias arranquen y pasen el health check
for i in $(seq 1 6); do curl -s "$URL" | grep -o 'i-[0-9a-f]*'; done
# alterna entre los IDs de las dos instancias
aws elbv2 describe-target-health --target-group-arn "$(terraform output -raw target_group_arn)" \
  --query 'TargetHealthDescriptions[].TargetHealth.State'
```

**Paso 6: comprueba que las instancias no son accesibles directamente.** La IP pública de una instancia no responde en el puerto 80: solo el ALB puede llegar a ella.

**Resultado esperado:** un servicio web con balanceo entre zonas, autorreparación y despliegues sin corte. Para HTTPS, añade un certificado de ACM (necesitas un dominio) y un segundo listener en el 443 que redirija el 80.

</details>

### 89. Contenedores: ECR y un servicio ECS en Fargate

En `ej89/`, despliega un contenedor sin gestionar servidores:

- Un repositorio **ECR** con escaneo al subir, etiquetas inmutables y una política de ciclo de vida que conserve las 10 últimas imágenes y borre las imágenes sin etiqueta al día siguiente.
- Un clúster ECS y un servicio **Fargate** con una tarea en una subred pública, que ejecute la imagen pública de nginx y escriba sus logs en CloudWatch.
- El puerto 80 de la tarea solo es accesible desde **tu IP**, obtenida con el data source `http`.
- El despliegue se revierte automáticamente si la nueva versión no arranca (*circuit breaker*).

Después, sube una imagen propia al repositorio y despliégala cambiando una variable.

**Coste:** una tarea Fargate de 0,25 vCPU y 0,5 GB cuesta aproximadamente 0,012 USD por hora.

**Documentación oficial:** [`aws_ecr_repository`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_repository) · [`aws_ecr_lifecycle_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecr_lifecycle_policy) · [`aws_ecs_task_definition`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_task_definition) · [`aws_ecs_service`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_service) · [Data source `http`](https://registry.terraform.io/providers/hashicorp/http/latest/docs/data-sources/http)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el repositorio y su ciclo de vida.**

```hcl
resource "aws_ecr_repository" "app" {
  name                 = "tf-curso/app"
  image_tag_mutability = "IMMUTABLE"
  force_delete         = true # solo en laboratorio

  image_scanning_configuration {
    scan_on_push = true
  }
}

resource "aws_ecr_lifecycle_policy" "app" {
  repository = aws_ecr_repository.app.name
  policy = jsonencode({
    rules = [
      {
        rulePriority = 1
        description  = "Borrar imagenes sin etiqueta"
        selection = {
          tagStatus   = "untagged"
          countType   = "sinceImagePushed"
          countUnit   = "days"
          countNumber = 1
        }
        action = { type = "expire" }
      },
      {
        rulePriority = 2
        description  = "Conservar las 10 ultimas"
        selection = {
          tagStatus   = "any"
          countType   = "imageCountMoreThan"
          countNumber = 10
        }
        action = { type = "expire" }
      },
    ]
  })
}
```

**Paso 2: obtén tu IP y prepara la red.** Añade el provider `hashicorp/http` a `versions.tf`, como en el ejercicio 38.

```hcl
data "http" "mi_ip" {
  url = "https://checkip.amazonaws.com"
}

module "vpc" {
  source = "../ej83/modules/vpc"
  nombre = "tf-curso-ecs"
  cidr   = "10.60.0.0/16"
}

resource "aws_security_group" "tarea" {
  name        = "tf-curso-ecs"
  description = "HTTP solo desde mi IP"
  vpc_id      = module.vpc.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "http_mi_ip" {
  security_group_id = aws_security_group.tarea.id
  cidr_ipv4         = "${chomp(data.http.mi_ip.response_body)}/32"
  from_port         = 80
  to_port           = 80
  ip_protocol       = "tcp"
}

resource "aws_vpc_security_group_egress_rule" "todo" {
  security_group_id = aws_security_group.tarea.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}
```

**Paso 3: crea el rol de ejecución y el grupo de logs.** El rol de **ejecución** lo usa ECS para descargar la imagen y escribir logs; si la aplicación necesitara llamar a AWS, tendría además un rol de **tarea**.

```hcl
data "aws_iam_policy_document" "confianza_ecs" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "ejecucion" {
  name               = "tf-curso-ecs-ejecucion"
  assume_role_policy = data.aws_iam_policy_document.confianza_ecs.json
}

resource "aws_iam_role_policy_attachment" "ejecucion" {
  role       = aws_iam_role.ejecucion.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/tf-curso-app"
  retention_in_days = 7
}
```

**Paso 4: define la tarea.** `container_definitions` es una lista JSON: generarla con `jsonencode` evita errores de sintaxis.

```hcl
variable "imagen" {
  type    = string
  default = "public.ecr.aws/nginx/nginx:stable-alpine"
}

data "aws_region" "actual" {}

resource "aws_ecs_task_definition" "app" {
  family                   = "tf-curso-app"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 256
  memory                   = 512
  execution_role_arn       = aws_iam_role.ejecucion.arn

  container_definitions = jsonencode([{
    name         = "app"
    image        = var.imagen
    essential    = true
    portMappings = [{ containerPort = 80, protocol = "tcp" }]
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        awslogs-group         = aws_cloudwatch_log_group.app.name
        awslogs-region        = data.aws_region.actual.region
        awslogs-stream-prefix = "app"
      }
    }
  }])
}
```

**Paso 5: crea el clúster y el servicio.** `wait_for_steady_state` hace que el `apply` espere a que la tarea esté en marcha y falle si no lo consigue.

```hcl
resource "aws_ecs_cluster" "this" {
  name = "tf-curso"
}

resource "aws_ecs_service" "app" {
  name                  = "app"
  cluster               = aws_ecs_cluster.this.id
  task_definition       = aws_ecs_task_definition.app.arn
  desired_count         = 1
  launch_type           = "FARGATE"
  wait_for_steady_state = true

  network_configuration {
    subnets          = values(module.vpc.subredes_publicas)
    security_groups  = [aws_security_group.tarea.id]
    assign_public_ip = true
  }

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }
}

output "repositorio" {
  value = aws_ecr_repository.app.repository_url
}
```

**Paso 6: aplica y accede a la tarea.**

```bash
terraform init && terraform apply
TAREA=$(aws ecs list-tasks --cluster tf-curso --service-name app --query 'taskArns[0]' --output text)
ENI=$(aws ecs describe-tasks --cluster tf-curso --tasks "$TAREA" \
  --query "tasks[0].attachments[0].details[?name=='networkInterfaceId'].value" --output text)
IP=$(aws ec2 describe-network-interfaces --network-interface-ids "$ENI" --query 'NetworkInterfaces[0].Association.PublicIp' --output text)
curl -s "http://$IP" | grep -o '<title>.*</title>'   # <title>Welcome to nginx!</title>
```

**Paso 7: despliega una imagen propia.**

```bash
REPO=$(terraform output -raw repositorio)
aws ecr get-login-password | docker login --username AWS --password-stdin "${REPO%%/*}"
mkdir -p app && printf 'FROM public.ecr.aws/nginx/nginx:stable-alpine\nRUN echo "<h1>Imagen propia</h1>" > /usr/share/nginx/html/index.html\n' > app/Dockerfile
docker build --platform linux/amd64 -t "$REPO:v1" app/
docker push "$REPO:v1"
terraform apply -var="imagen=$REPO:v1"
```

Al cambiar la imagen, Terraform crea una revisión nueva de la tarea y ECS sustituye la tarea en marcha.

**Resultado esperado:** un contenedor accesible solo desde tu IP, con logs en CloudWatch y despliegues que se revierten solos. Como las etiquetas son inmutables, `docker push` de nuevo con `v1` falla: cada versión necesita una etiqueta nueva. En un servicio real pondrías el ALB del ejercicio 88 delante y las tareas en subredes privadas.

</details>

### 90. RDS PostgreSQL con la contraseña gestionada fuera del state

En `ej90/`, crea una base de datos PostgreSQL en las subredes privadas de la VPC del ejercicio 83:

- Un *subnet group* con las subredes privadas y un security group que solo acepte el 5432 desde la VPC.
- Un *parameter group* propio que registre las consultas que tarden más de 500 ms.
- Almacenamiento `gp3` cifrado con autoescalado hasta 50 GB, copias de seguridad de 1 día y protección contra borrado controlada por una variable.
- La contraseña del usuario administrador la genera y la guarda **RDS en Secrets Manager** (`manage_master_user_password`), de modo que nunca pasa por Terraform.

Después, compara esta opción con la del argumento write-only `password_wo`.

**Coste:** una `db.t4g.micro` cuesta unos 0,016 USD por hora más el almacenamiento (gratis en las cuentas con capa gratuita). La creación tarda entre 5 y 10 minutos.

**Documentación oficial:** [`aws_db_instance`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance) · [`aws_db_subnet_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_subnet_group) · [`aws_db_parameter_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_parameter_group) · [Argumentos write-only](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: prepara la red.**

```hcl
module "vpc" {
  source = "../ej83/modules/vpc"
  nombre = "tf-curso-rds"
  cidr   = "10.70.0.0/16"
}

resource "aws_db_subnet_group" "this" {
  name       = "tf-curso-rds"
  subnet_ids = values(module.vpc.subredes_privadas)
}

resource "aws_security_group" "db" {
  name        = "tf-curso-rds"
  description = "PostgreSQL desde la VPC"
  vpc_id      = module.vpc.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "postgres" {
  security_group_id = aws_security_group.db.id
  cidr_ipv4         = module.vpc.cidr
  from_port         = 5432
  to_port           = 5432
  ip_protocol       = "tcp"
}
```

**Paso 2: crea el parameter group.** La familia debe coincidir con la versión mayor del motor.

```hcl
resource "aws_db_parameter_group" "this" {
  name   = "tf-curso-pg17"
  family = "postgres17"

  parameter {
    name  = "log_min_duration_statement"
    value = "500"
  }
}
```

**Paso 3: crea la instancia.**

```hcl
variable "proteger" {
  type    = bool
  default = false
}

resource "aws_db_instance" "this" {
  identifier     = "tf-curso-db"
  engine         = "postgres"
  engine_version = "17"
  instance_class = "db.t4g.micro"
  db_name        = "app"
  username       = "app_admin"

  manage_master_user_password = true

  allocated_storage     = 20
  max_allocated_storage = 50
  storage_type          = "gp3"
  storage_encrypted     = true

  db_subnet_group_name   = aws_db_subnet_group.this.name
  vpc_security_group_ids = [aws_security_group.db.id]
  parameter_group_name   = aws_db_parameter_group.this.name
  publicly_accessible    = false
  multi_az               = false

  backup_retention_period    = 1
  auto_minor_version_upgrade = true
  deletion_protection        = var.proteger
  skip_final_snapshot        = !var.proteger
  final_snapshot_identifier  = var.proteger ? "tf-curso-db-final" : null
  apply_immediately          = true
}

output "endpoint" {
  value = aws_db_instance.this.endpoint
}

output "secreto_arn" {
  value = aws_db_instance.this.master_user_secret[0].secret_arn
}
```

Con `engine_version = "17"` RDS elige la versión menor por defecto; si fijaras una versión menor, `auto_minor_version_upgrade` provocaría diferencias tras cada actualización automática.

**Paso 4: aplica y revisa.**

```bash
terraform init && terraform apply
aws rds describe-db-instances --db-instance-identifier tf-curso-db \
  --query 'DBInstances[0].[DBInstanceStatus, EngineVersion, StorageEncrypted, PubliclyAccessible]'
# ["available", "17.x", true, false]
aws secretsmanager get-secret-value --secret-id "$(terraform output -raw secreto_arn)" \
  --query SecretString --output text | jq 'keys'
# ["password", "username"]
grep -c '"password"' terraform.tfstate   # 0
```

Para conectarte, necesitas estar dentro de la VPC: por ejemplo, una instancia como la del ejercicio 86 en la misma red, con `dnf install -y postgresql17`.

**Paso 5: compara con `password_wo`.** Si prefieres generar tú la contraseña (por ejemplo, para guardarla en tu propio secreto como en el ejercicio 66), sustituye `manage_master_user_password` por:

```hcl
ephemeral "random_password" "db" {
  length  = 24
  special = false
}

# dentro de aws_db_instance:
#   password_wo         = ephemeral.random_password.db.result
#   password_wo_version = 1
```

| | `manage_master_user_password` | `password_wo` |
| --- | --- | --- |
| Quién genera la contraseña | RDS | Terraform (recurso efímero) |
| Dónde se guarda | Secreto de Secrets Manager creado por RDS | Donde tú decidas |
| Rotación | Automática, configurable en Secrets Manager | Cambiando `password_wo_version` |
| ¿Pasa por el state? | No | No |

**Resultado esperado:** una base de datos privada, cifrada y sin contraseñas en el state. Antes de destruirla, comprueba que `proteger = false`; con `proteger = true`, `destroy` falla por la protección contra borrado y, al desactivarla, RDS crea una instantánea final.

</details>
### 91. DNS privado con Route 53

En `ej91/`, crea una zona privada `tf-curso.internal` asociada a la VPC del ejercicio 83 y gestiona sus registros desde un único mapa:

- Un registro `A` `app` con dos IP, un `CNAME` `api` que apunte a `app` y un `TXT` con la versión de la infraestructura.
- Dos registros `A` `canary` con **enrutamiento ponderado**: el 90 % de las respuestas a una IP y el 10 % a otra.

Comprueba la resolución desde dentro de la VPC.

**Coste:** una zona alojada cuesta 0,50 USD al mes, pero no se cobra si la borras en las 12 horas siguientes a crearla.

**Documentación oficial:** [`aws_route53_zone`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53_zone) · [`aws_route53_record`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53_record) · [Expresiones `for`](https://developer.hashicorp.com/terraform/language/expressions/for)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la red y la zona privada.** Una zona es privada cuando tiene al menos un bloque `vpc`; la VPC necesita `enable_dns_support` y `enable_dns_hostnames`, que el módulo ya activa.

```hcl
module "vpc" {
  source = "../ej83/modules/vpc"
  nombre = "tf-curso-dns"
  cidr   = "10.80.0.0/16"
}

resource "aws_route53_zone" "interna" {
  name          = "tf-curso.internal"
  force_destroy = true

  vpc {
    vpc_id = module.vpc.vpc_id
  }
}
```

**Paso 2: define los registros simples.** El valor de un `TXT` va entre comillas dentro del propio registro.

```hcl
locals {
  registros = {
    app = { tipo = "A", valores = ["10.80.0.10", "10.80.16.10"] }
    api = { tipo = "CNAME", valores = ["app.tf-curso.internal"] }
    ver = { tipo = "TXT", valores = ["\"infra=v1.0.0\""] }
  }
}

resource "aws_route53_record" "simple" {
  for_each = local.registros

  zone_id = aws_route53_zone.interna.zone_id
  name    = "${each.key}.${aws_route53_zone.interna.name}"
  type    = each.value.tipo
  ttl     = 60
  records = each.value.valores
}
```

**Paso 3: añade los registros ponderados.** Varios registros con el mismo nombre y tipo se distinguen por `set_identifier`.

```hcl
locals {
  canary = {
    estable = { ip = "10.80.0.20", peso = 90 }
    nueva   = { ip = "10.80.0.30", peso = 10 }
  }
}

resource "aws_route53_record" "canary" {
  for_each = local.canary

  zone_id        = aws_route53_zone.interna.zone_id
  name           = "canary.${aws_route53_zone.interna.name}"
  type           = "A"
  ttl            = 30
  records        = [each.value.ip]
  set_identifier = each.key

  weighted_routing_policy {
    weight = each.value.peso
  }
}

output "zona" {
  value = aws_route53_zone.interna.zone_id
}
```

**Paso 4: aplica y revisa los registros.**

```bash
terraform init && terraform apply
aws route53 list-resource-record-sets --hosted-zone-id "$(terraform output -raw zona)" \
  --query 'ResourceRecordSets[].[Name, Type, SetIdentifier, Weight]' --output table
```

**Paso 5: resuelve desde la VPC.** La zona solo responde a consultas hechas desde la VPC asociada. Si lanzas en esta red una instancia como la del ejercicio 86, ejecuta con Run Command:

```bash
for i in $(seq 1 20); do dig +short canary.tf-curso.internal; done | sort | uniq -c
#  18 10.80.0.20
#   2 10.80.0.30
dig +short api.tf-curso.internal   # app.tf-curso.internal. seguido de las dos IP
```

Desde tu equipo, `dig app.tf-curso.internal` no devuelve nada: la zona no existe en el DNS público.

**Resultado esperado:** nombres internos estables para los servicios, gestionados como código. Para dar más peso a la versión nueva, basta con cambiar los pesos del mapa y aplicar. En los registros que apuntan a recursos de AWS (un ALB, CloudFront), usa un bloque `alias` en lugar de `records`.

</details>

### 92. Autenticación con Cognito y un *authorizer* JWT en la API

En `ej92/`, crea un **user pool** de Cognito para la API del ejercicio 76:

- Inicio de sesión con email, email verificado automáticamente, política de contraseñas exigente, MFA opcional con TOTP y protección contra borrado configurable.
- Un **app client** público (sin secreto) con los flujos `USER_SRP_AUTH` y `USER_PASSWORD_AUTH`, y tokens de acceso de 1 hora.
- Un grupo `admins`.
- Protege la ruta `POST /eco` de la API del ejercicio 76 con un *authorizer* JWT de API Gateway, y deja `GET /hola/{nombre}` pública.

**Documentación oficial:** [`aws_cognito_user_pool`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cognito_user_pool) · [`aws_cognito_user_pool_client`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cognito_user_pool_client) · [`aws_cognito_user_group`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cognito_user_group) · [`aws_apigatewayv2_authorizer`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/apigatewayv2_authorizer)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el user pool.**

```hcl
variable "proteger" {
  type    = bool
  default = false
}

resource "aws_cognito_user_pool" "usuarios" {
  name                     = "tf-curso-usuarios"
  username_attributes      = ["email"]
  auto_verified_attributes = ["email"]
  mfa_configuration        = "OPTIONAL"
  deletion_protection      = var.proteger ? "ACTIVE" : "INACTIVE"

  software_token_mfa_configuration {
    enabled = true
  }

  password_policy {
    minimum_length                   = 12
    require_lowercase                = true
    require_uppercase                = true
    require_numbers                  = true
    require_symbols                  = true
    temporary_password_validity_days = 3
  }

  account_recovery_setting {
    recovery_mechanism {
      name     = "verified_email"
      priority = 1
    }
  }
}
```

**Paso 2: crea el cliente y el grupo.** Un cliente público, como una web o una app móvil, no puede guardar un secreto, así que no se genera.

```hcl
resource "aws_cognito_user_pool_client" "web" {
  name            = "tf-curso-web"
  user_pool_id    = aws_cognito_user_pool.usuarios.id
  generate_secret = false

  explicit_auth_flows = [
    "ALLOW_USER_SRP_AUTH",
    "ALLOW_USER_PASSWORD_AUTH",
    "ALLOW_REFRESH_TOKEN_AUTH",
  ]

  access_token_validity  = 1
  id_token_validity      = 1
  refresh_token_validity = 30
  token_validity_units {
    access_token  = "hours"
    id_token      = "hours"
    refresh_token = "days"
  }

  prevent_user_existence_errors = "ENABLED"
}

resource "aws_cognito_user_group" "admins" {
  name         = "admins"
  user_pool_id = aws_cognito_user_pool.usuarios.id
}

output "pool_id" {
  value = aws_cognito_user_pool.usuarios.id
}

output "client_id" {
  value = aws_cognito_user_pool_client.web.id
}
```

`prevent_user_existence_errors` evita que un atacante averigüe qué emails están registrados a partir de los mensajes de error.

**Paso 3: añade el authorizer a la API del ejercicio 76.** Copia el código de `ej76/` a `ej92/` y añade:

```hcl
data "aws_region" "actual" {}

resource "aws_apigatewayv2_authorizer" "cognito" {
  api_id           = aws_apigatewayv2_api.this.id
  name             = "cognito"
  authorizer_type  = "JWT"
  identity_sources = ["$request.header.Authorization"]

  jwt_configuration {
    audience = [aws_cognito_user_pool_client.web.id]
    issuer   = "https://cognito-idp.${data.aws_region.actual.region}.amazonaws.com/${aws_cognito_user_pool.usuarios.id}"
  }
}
```

**Paso 4: protege solo una ruta.** Sustituye el recurso `aws_apigatewayv2_route.rutas` por uno que lea la autorización de un mapa:

```hcl
locals {
  rutas = {
    "GET /hola/{nombre}" = false
    "POST /eco"          = true # requiere token
  }
}

resource "aws_apigatewayv2_route" "rutas" {
  for_each = local.rutas

  api_id             = aws_apigatewayv2_api.this.id
  route_key          = each.key
  target             = "integrations/${aws_apigatewayv2_integration.lambda.id}"
  authorization_type = each.value ? "JWT" : "NONE"
  authorizer_id      = each.value ? aws_apigatewayv2_authorizer.cognito.id : null
}
```

**Paso 5: aplica, crea un usuario y obtén un token.**

```bash
terraform init && terraform apply
POOL=$(terraform output -raw pool_id); CLIENT=$(terraform output -raw client_id); URL=$(terraform output -raw url)

aws cognito-idp admin-create-user --user-pool-id "$POOL" --username ana@example.com \
  --user-attributes Name=email,Value=ana@example.com Name=email_verified,Value=true --message-action SUPPRESS
aws cognito-idp admin-set-user-password --user-pool-id "$POOL" --username ana@example.com \
  --password 'Curso-Terraform-2026!' --permanent

TOKEN=$(aws cognito-idp initiate-auth --client-id "$CLIENT" --auth-flow USER_PASSWORD_AUTH \
  --auth-parameters USERNAME=ana@example.com,PASSWORD='Curso-Terraform-2026!' \
  --query AuthenticationResult.IdToken --output text)
```

**Paso 6: prueba la API.**

```bash
curl -s "$URL/hola/ana"                                                     # 200: ruta pública
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$URL/eco" -d '{}'         # 401
curl -s -X POST "$URL/eco" -H "Authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' -d '{"autenticado": true}'           # {"autenticado": true}
```

**Resultado esperado:** la ruta protegida rechaza las peticiones sin token y acepta las que traen un token emitido por tu user pool para tu cliente. API Gateway valida la firma, el emisor, la audiencia y la caducidad del JWT sin llegar a invocar la Lambda. El `audience` se compara con la reclamación `aud`, que está en el *ID token*; con un *access token* tendrías que usar *scopes*.

</details>

### 93. Auditoría con CloudTrail y alarma de uso de la cuenta root

En `ej93/`, activa la auditoría de la cuenta:

- Un *trail* **multirregión** que guarde los eventos de gestión en un bucket S3 dedicado, con validación de integridad de los archivos de log.
- Envío de los eventos también a CloudWatch Logs, con un rol para CloudTrail.
- Un filtro de métricas y una alarma que avisen por email cada vez que se use la cuenta **root**.

**Coste:** la primera copia de los eventos de gestión de cada región es gratuita; pagas el almacenamiento en S3 y la ingesta en CloudWatch Logs, que en un laboratorio son céntimos.

**Documentación oficial:** [`aws_cloudtrail`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudtrail) · [`aws_s3_bucket_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_policy) · [`aws_cloudwatch_log_metric_filter`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_metric_filter) · [`aws_cloudwatch_metric_alarm`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_metric_alarm)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: calcula el ARN del trail de antemano.** La política del bucket necesita el ARN del trail y el trail necesita la política del bucket: construir el ARN a mano rompe ese ciclo.

```hcl
data "aws_caller_identity" "actual" {}
data "aws_region" "actual" {}

locals {
  nombre    = "tf-curso-auditoria"
  trail_arn = "arn:aws:cloudtrail:${data.aws_region.actual.region}:${data.aws_caller_identity.actual.account_id}:trail/${local.nombre}"
}
```

**Paso 2: crea el bucket y su política.**

```hcl
resource "aws_s3_bucket" "trail" {
  bucket_prefix = "tf-curso-cloudtrail-"
  force_destroy = true
}

resource "aws_s3_bucket_public_access_block" "trail" {
  bucket                  = aws_s3_bucket.trail.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

data "aws_iam_policy_document" "trail" {
  statement {
    actions   = ["s3:GetBucketAcl"]
    resources = [aws_s3_bucket.trail.arn]
    principals {
      type        = "Service"
      identifiers = ["cloudtrail.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "aws:SourceArn"
      values   = [local.trail_arn]
    }
  }

  statement {
    actions   = ["s3:PutObject"]
    resources = ["${aws_s3_bucket.trail.arn}/AWSLogs/${data.aws_caller_identity.actual.account_id}/*"]
    principals {
      type        = "Service"
      identifiers = ["cloudtrail.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = "s3:x-amz-acl"
      values   = ["bucket-owner-full-control"]
    }
    condition {
      test     = "StringEquals"
      variable = "aws:SourceArn"
      values   = [local.trail_arn]
    }
  }
}

resource "aws_s3_bucket_policy" "trail" {
  bucket     = aws_s3_bucket.trail.id
  policy     = data.aws_iam_policy_document.trail.json
  depends_on = [aws_s3_bucket_public_access_block.trail]
}
```

**Paso 3: prepara CloudWatch Logs.**

```hcl
resource "aws_cloudwatch_log_group" "trail" {
  name              = "/aws/cloudtrail/${local.nombre}"
  retention_in_days = 30
}

data "aws_iam_policy_document" "confianza_trail" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["cloudtrail.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "trail" {
  name               = "tf-curso-cloudtrail-logs"
  assume_role_policy = data.aws_iam_policy_document.confianza_trail.json
}

resource "aws_iam_role_policy" "trail" {
  name = "escribir-logs"
  role = aws_iam_role.trail.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = ["logs:CreateLogStream", "logs:PutLogEvents"]
      Resource = "${aws_cloudwatch_log_group.trail.arn}:*"
    }]
  })
}
```

**Paso 4: crea el trail.** `cloud_watch_logs_group_arn` exige el sufijo `:*`.

```hcl
resource "aws_cloudtrail" "auditoria" {
  name                          = local.nombre
  s3_bucket_name                = aws_s3_bucket.trail.id
  is_multi_region_trail         = true
  include_global_service_events = true
  enable_log_file_validation    = true
  cloud_watch_logs_group_arn    = "${aws_cloudwatch_log_group.trail.arn}:*"
  cloud_watch_logs_role_arn     = aws_iam_role.trail.arn

  depends_on = [aws_s3_bucket_policy.trail, aws_iam_role_policy.trail]
}
```

**Paso 5: crea la alarma de uso de root.** El patrón excluye las acciones que AWS hace en nombre de root.

```hcl
variable "email" {
  type = string
}

resource "aws_sns_topic" "seguridad" {
  name = "tf-curso-seguridad"
}

resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.seguridad.arn
  protocol  = "email"
  endpoint  = var.email
}

resource "aws_cloudwatch_log_metric_filter" "root" {
  name           = "uso-root"
  log_group_name = aws_cloudwatch_log_group.trail.name
  pattern        = "{ $.userIdentity.type = \"Root\" && $.userIdentity.invokedBy NOT EXISTS && $.eventType != \"AwsServiceEvent\" }"

  metric_transformation {
    name      = "UsoRoot"
    namespace = "TfCurso/Seguridad"
    value     = "1"
  }
}

resource "aws_cloudwatch_metric_alarm" "root" {
  alarm_name          = "tf-curso-uso-root"
  namespace           = "TfCurso/Seguridad"
  metric_name         = "UsoRoot"
  statistic           = "Sum"
  period              = 300
  evaluation_periods  = 1
  threshold           = 1
  comparison_operator = "GreaterThanOrEqualToThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.seguridad.arn]
}
```

**Paso 6: aplica y comprueba.**

```bash
terraform init && terraform apply -var="email=tu@correo.com"
aws cloudtrail get-trail-status --name tf-curso-auditoria --query IsLogging   # true
# Espera unos 15 minutos y revisa:
aws s3 ls "s3://$(aws cloudtrail describe-trails --trail-name-list tf-curso-auditoria \
  --query 'trailList[0].S3BucketName' --output text)/AWSLogs/" --recursive | head
aws cloudtrail validate-logs --trail-arn "$(aws cloudtrail describe-trails --trail-name-list tf-curso-auditoria \
  --query 'trailList[0].TrailARN' --output text)" --start-time "$(date -u -d '-1 hour' +%FT%TZ)"
```

Si inicias sesión en la consola con root, recibirás el aviso en pocos minutos.

**Resultado esperado:** todas las llamadas a la API de la cuenta, en cualquier región, quedan registradas en S3 de forma verificable y en CloudWatch Logs para alertar sobre ellas. `validate-logs` comprueba con los archivos *digest* que nadie ha modificado ni borrado los logs.

</details>

### 94. Permission boundaries: delegar la creación de roles sin perder el control

Los equipos necesitan crear roles para sus Lambdas, pero dar `iam:CreateRole` sin límites equivale a dar permisos de administrador. En `ej94/`:

1. `admin/`: crea una **permission boundary** `tf-curso-limite` que solo permita usar logs, SQS y DynamoDB sobre recursos `tf-curso-*`, y un rol `tf-curso-desarrollador` que pueda crear roles **solo** en la ruta `/apps/` y **solo** si les asigna esa boundary.
2. `dev/`: asumiendo el rol de desarrollador, crea un rol para una Lambda con la boundary (debe funcionar) y otro sin ella (debe fallar).

**Documentación oficial:** [`aws_iam_role`: `permissions_boundary`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) · [`aws_iam_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_policy) · [`aws_iam_policy_document`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea la boundary** en `admin/main.tf`. Una boundary no da permisos: fija el **máximo** que puede tener un rol, por muchas políticas que le adjunten.

```hcl
data "aws_caller_identity" "actual" {}

locals {
  cuenta = data.aws_caller_identity.actual.account_id
}

data "aws_iam_policy_document" "limite" {
  statement {
    sid     = "ServiciosPermitidos"
    actions = ["logs:*", "sqs:*", "dynamodb:*"]
    resources = [
      "arn:aws:logs:*:${local.cuenta}:log-group:/aws/lambda/tf-curso-*",
      "arn:aws:sqs:*:${local.cuenta}:tf-curso-*",
      "arn:aws:dynamodb:*:${local.cuenta}:table/tf-curso-*",
    ]
  }
}

resource "aws_iam_policy" "limite" {
  name   = "tf-curso-limite"
  policy = data.aws_iam_policy_document.limite.json
}
```

**Paso 2: define los permisos del desarrollador.** La clave es la condición `iam:PermissionsBoundary` y las denegaciones que impiden quitar la boundary o modificarla.

```hcl
locals {
  roles_apps = "arn:aws:iam::${local.cuenta}:role/apps/*"
}

data "aws_iam_policy_document" "desarrollador" {
  statement {
    sid       = "CrearRolesConLimite"
    actions   = ["iam:CreateRole", "iam:PutRolePolicy", "iam:AttachRolePolicy", "iam:DetachRolePolicy", "iam:DeleteRolePolicy"]
    resources = [local.roles_apps]
    condition {
      test     = "StringEquals"
      variable = "iam:PermissionsBoundary"
      values   = [aws_iam_policy.limite.arn]
    }
  }

  statement {
    sid       = "GestionarRolesApps"
    actions   = ["iam:DeleteRole", "iam:TagRole", "iam:UntagRole", "iam:UpdateAssumeRolePolicy"]
    resources = [local.roles_apps]
  }

  statement {
    sid       = "PasarRolesALambda"
    actions   = ["iam:PassRole"]
    resources = [local.roles_apps]
    condition {
      test     = "StringEquals"
      variable = "iam:PassedToService"
      values   = ["lambda.amazonaws.com"]
    }
  }

  statement {
    sid       = "Lectura"
    actions   = ["iam:Get*", "iam:List*"]
    resources = ["*"]
  }

  statement {
    sid       = "NoTocarLaBoundary"
    effect    = "Deny"
    actions   = ["iam:DeleteRolePermissionsBoundary", "iam:PutRolePermissionsBoundary"]
    resources = ["*"]
  }

  statement {
    sid       = "NoModificarLaPolitica"
    effect    = "Deny"
    actions   = ["iam:CreatePolicyVersion", "iam:DeletePolicy", "iam:DeletePolicyVersion", "iam:SetDefaultPolicyVersion"]
    resources = [aws_iam_policy.limite.arn]
  }
}
```

**Paso 3: crea el rol del desarrollador.**

```hcl
data "aws_iam_policy_document" "confianza" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "AWS"
      identifiers = ["arn:aws:iam::${local.cuenta}:root"]
    }
  }
}

resource "aws_iam_role" "desarrollador" {
  name               = "tf-curso-desarrollador"
  assume_role_policy = data.aws_iam_policy_document.confianza.json
}

resource "aws_iam_role_policy" "desarrollador" {
  name   = "delegacion"
  role   = aws_iam_role.desarrollador.id
  policy = data.aws_iam_policy_document.desarrollador.json
}

output "limite_arn" {
  value = aws_iam_policy.limite.arn
}

output "desarrollador_arn" {
  value = aws_iam_role.desarrollador.arn
}
```

```bash
cd ej94/admin && terraform init && terraform apply
```

**Paso 4: trabaja como desarrollador** en `dev/`. Como en el ejercicio 60, la cuenta entra por variable para poder usarla en el provider.

```hcl
variable "cuenta" {
  type = string
}

provider "aws" {
  region = "us-east-1"
  assume_role {
    role_arn = "arn:aws:iam::${var.cuenta}:role/tf-curso-desarrollador"
  }
}

data "aws_iam_policy_document" "confianza_lambda" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["lambda.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "con_limite" {
  name                 = "tf-curso-procesador"
  path                 = "/apps/"
  assume_role_policy   = data.aws_iam_policy_document.confianza_lambda.json
  permissions_boundary = "arn:aws:iam::${var.cuenta}:policy/tf-curso-limite"
}

resource "aws_iam_role_policy_attachment" "admin" {
  role       = aws_iam_role.con_limite.name
  policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess"
}
```

**Paso 5: aplica y comprueba el efecto.**

```bash
cd ../dev
export TF_VAR_cuenta=$(aws sts get-caller-identity --query Account --output text)
terraform init && terraform apply   # funciona
```

El rol tiene `AdministratorAccess`, pero su permiso **efectivo** es la intersección con la boundary: solo logs, SQS y DynamoDB sobre recursos `tf-curso-*`. Compruébalo con el simulador de políticas:

```bash
ROL=arn:aws:iam::$TF_VAR_cuenta:role/apps/tf-curso-procesador
aws iam simulate-principal-policy --policy-source-arn "$ROL" \
  --action-names sqs:SendMessage s3:ListAllMyBuckets \
  --resource-arns "arn:aws:sqs:us-east-1:$TF_VAR_cuenta:tf-curso-x" \
  --query 'EvaluationResults[].[EvalActionName, EvalDecision]'
# [["sqs:SendMessage", "allowed"], ["s3:ListAllMyBuckets", "implicitDeny"]]
```

**Paso 6: intenta saltarte el límite.** Comenta `permissions_boundary` y aplica:

```bash
terraform apply
# Error: ... is not authorized to perform: iam:DeleteRolePermissionsBoundary ... with an explicit deny
```

Prueba también a crear un rol nuevo sin `permissions_boundary`: falla con `not authorized to perform: iam:CreateRole`, porque no se cumple la condición.

Restaura la línea, destruye `dev/` y después `admin/`.

**Resultado esperado:** los equipos crean sus propios roles sin poder escalar privilegios: cualquier rol que creen queda limitado por la boundary, y no pueden quitársela ni modificarla. Es el patrón habitual para dar autonomía a los equipos en cuentas compartidas.

</details>

### 95. Línea base de seguridad de una cuenta

Escribe en `ej95/modules/linea-base/` un módulo que aplique la configuración de seguridad de nivel de **cuenta** que conviene tener en cualquier cuenta nueva, y aplícalo en `us-east-1` y `eu-west-1` con el argumento `region`:

- Política de contraseñas de IAM.
- Bloqueo de acceso público de S3 a nivel de cuenta.
- En cada región: cifrado de EBS por defecto, bloqueo del uso compartido público de snapshots de EBS, IMDSv2 obligatorio por defecto para las instancias nuevas y un analizador de IAM Access Analyzer.

Averigua qué ocurre con cada ajuste al ejecutar `terraform destroy`.

**Documentación oficial:** [`aws_iam_account_password_policy`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_account_password_policy) · [`aws_s3_account_public_access_block`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_account_public_access_block) · [`aws_ebs_encryption_by_default`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ebs_encryption_by_default) · [`aws_ebs_snapshot_block_public_access`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ebs_snapshot_block_public_access) · [`aws_ec2_instance_metadata_defaults`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ec2_instance_metadata_defaults) · [`aws_accessanalyzer_analyzer`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/accessanalyzer_analyzer)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: separa los ajustes globales de los regionales** en `modules/linea-base/main.tf`.

```hcl
variable "regiones" {
  type = set(string)
}

data "aws_caller_identity" "actual" {}

# --- Globales (una vez por cuenta) ---

resource "aws_iam_account_password_policy" "this" {
  minimum_password_length        = 14
  require_lowercase_characters   = true
  require_uppercase_characters   = true
  require_numbers                = true
  require_symbols                = true
  allow_users_to_change_password = true
  password_reuse_prevention      = 24
  max_password_age               = 90
}

resource "aws_s3_account_public_access_block" "this" {
  account_id              = data.aws_caller_identity.actual.account_id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

**Paso 2: añade los ajustes regionales** con `for_each` sobre las regiones.

```hcl
resource "aws_ebs_encryption_by_default" "this" {
  for_each = var.regiones
  region   = each.key
  enabled  = true
}

resource "aws_ebs_snapshot_block_public_access" "this" {
  for_each = var.regiones
  region   = each.key
  state    = "block-all-sharing"
}

resource "aws_ec2_instance_metadata_defaults" "this" {
  for_each                    = var.regiones
  region                      = each.key
  http_tokens                 = "required"
  http_put_response_hop_limit = 2
}

resource "aws_accessanalyzer_analyzer" "this" {
  for_each      = var.regiones
  region        = each.key
  analyzer_name = "tf-curso-cuenta"
  type          = "ACCOUNT"
}

output "analizadores" {
  value = { for r, a in aws_accessanalyzer_analyzer.this : r => a.arn }
}
```

`http_put_response_hop_limit = 2` permite que los contenedores que corren en una instancia también lleguen a IMDS; una instancia concreta puede seguir bajándolo a 1, como en el ejercicio 86.

**Paso 3: aplica el módulo** desde `ej95/main.tf`.

```hcl
module "linea_base" {
  source   = "./modules/linea-base"
  regiones = ["us-east-1", "eu-west-1"]
}

output "analizadores" {
  value = module.linea_base.analizadores
}
```

```bash
terraform init && terraform apply
```

**Paso 4: comprueba los ajustes.**

```bash
aws iam get-account-password-policy --query 'PasswordPolicy.MinimumPasswordLength'   # 14
aws s3control get-public-access-block --account-id "$(aws sts get-caller-identity --query Account --output text)"
for r in us-east-1 eu-west-1; do
  echo "$r: $(aws ec2 get-ebs-encryption-by-default --region $r --query EbsEncryptionByDefault) \
$(aws ec2 get-instance-metadata-defaults --region $r --query AccountLevel.HttpTokens)"
done
# us-east-1: true "required"
# eu-west-1: true "required"
aws accessanalyzer list-findings-v2 --max-results 5 \
  --analyzer-arn "$(terraform output -json analizadores | jq -r '."us-east-1"')"
```

Los hallazgos de Access Analyzer muestran los recursos compartidos con entidades externas a la cuenta.

**Paso 5: analiza el `destroy`.** Ejecuta `terraform plan -destroy` y observa que todos estos ajustes se **revierten**: la política de contraseñas se elimina, el cifrado por defecto se desactiva y el bloqueo público desaparece. Para evitarlo por accidente, añade a los recursos críticos:

```hcl
  lifecycle {
    prevent_destroy = true
  }
```

**Resultado esperado:** dos regiones con cifrado por defecto, IMDSv2 obligatorio y snapshots protegidos, y la cuenta con S3 privado por defecto y una política de contraseñas exigente. A diferencia de los demás ejercicios, una línea base se diseña para quedarse: en una organización con muchas cuentas, este mismo módulo se aplica a cada una de ellas al crearla.

</details>
---

## Proyectos integradores

Los cinco últimos ejercicios son proyectos que combinan lo aprendido. Cada uno reutiliza módulos de ejercicios anteriores: si no los tienes, la solución indica de dónde salen.

### 96. Proyecto: API serverless de tareas con módulos y pruebas

Construye en `ej96/` una API REST de tareas (*to-do*) completamente serverless, organizada en módulos:

- `GET /tareas`, `POST /tareas`, `GET /tareas/{id}` y `DELETE /tareas/{id}`.
- Una tabla DynamoDB y una sola Lambda (módulo del ejercicio 74) con permisos **solo** sobre esa tabla.
- Un módulo nuevo `modules/api-http` que reciba la función y un conjunto de rutas y cree la API, la integración, las rutas, el *stage* con logs y el permiso de invocación.
- Pruebas con mocks del módulo `api-http` y una prueba de humo con `curl` tras el despliegue.

**Documentación oficial:** [Composición de módulos](https://developer.hashicorp.com/terraform/language/modules/develop/composition) · [Probar la configuración](https://developer.hashicorp.com/terraform/language/tests) · [`aws_apigatewayv2_api`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/apigatewayv2_api) · [`aws_dynamodb_table`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: organiza el proyecto.**

```text
ej96/
├── versions.tf            # aws y archive (ejercicio 74)
├── providers.tf
├── main.tf
├── src/tareas/app.py
└── modules/
    └── api-http/
        ├── main.tf
        ├── variables.tf
        ├── outputs.tf
        └── tests/api.tftest.hcl
```

**Paso 2: escribe el módulo `api-http`.** `modules/api-http/variables.tf`:

```hcl
variable "nombre" {
  type = string
}

variable "lambda_nombre" {
  type = string
}

variable "lambda_invoke_arn" {
  type = string
}

variable "rutas" {
  type        = set(string)
  description = "Rutas en formato 'MÉTODO /ruta'"

  validation {
    condition     = alltrue([for r in var.rutas : can(regex("^(GET|POST|PUT|PATCH|DELETE) /", r))])
    error_message = "Cada ruta debe tener la forma 'MÉTODO /ruta'."
  }
}

variable "limite_rps" {
  type    = number
  default = 10
}
```

`modules/api-http/main.tf` reúne lo que hiciste en el ejercicio 76:

```hcl
resource "aws_apigatewayv2_api" "this" {
  name          = var.nombre
  protocol_type = "HTTP"
}

resource "aws_apigatewayv2_integration" "this" {
  api_id                 = aws_apigatewayv2_api.this.id
  integration_type       = "AWS_PROXY"
  integration_uri        = var.lambda_invoke_arn
  payload_format_version = "2.0"
}

resource "aws_apigatewayv2_route" "r" {
  for_each  = var.rutas
  api_id    = aws_apigatewayv2_api.this.id
  route_key = each.value
  target    = "integrations/${aws_apigatewayv2_integration.this.id}"
}

resource "aws_cloudwatch_log_group" "accesos" {
  name              = "/aws/apigateway/${var.nombre}"
  retention_in_days = 7
}

resource "aws_apigatewayv2_stage" "this" {
  api_id      = aws_apigatewayv2_api.this.id
  name        = "$default"
  auto_deploy = true

  default_route_settings {
    throttling_burst_limit = var.limite_rps * 2
    throttling_rate_limit  = var.limite_rps
  }

  access_log_settings {
    destination_arn = aws_cloudwatch_log_group.accesos.arn
    format = jsonencode({
      requestId = "$context.requestId"
      ruta      = "$context.routeKey"
      estado    = "$context.status"
    })
  }
}

resource "aws_lambda_permission" "api" {
  statement_id  = "PermitirApiGateway"
  action        = "lambda:InvokeFunction"
  function_name = var.lambda_nombre
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.this.execution_arn}/*/*"
}
```

`modules/api-http/outputs.tf`:

```hcl
output "url" {
  value = aws_apigatewayv2_api.this.api_endpoint
}

output "rutas" {
  value = sort(keys(aws_apigatewayv2_route.r))
}
```

**Paso 3: prueba el módulo con mocks** en `modules/api-http/tests/api.tftest.hcl`.

```hcl
mock_provider "aws" {
  mock_resource "aws_apigatewayv2_api" {
    defaults = {
      execution_arn = "arn:aws:execute-api:us-east-1:123456789012:abc123"
      api_endpoint  = "https://abc123.execute-api.us-east-1.amazonaws.com"
    }
  }
}

variables {
  nombre            = "tf-test-api"
  lambda_nombre     = "tf-test-fn"
  lambda_invoke_arn = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:123456789012:function:tf-test-fn/invocations"
  rutas             = ["GET /a", "POST /a"]
}

run "crea_una_ruta_por_elemento" {
  command = apply

  assert {
    condition     = length(aws_apigatewayv2_route.r) == 2
    error_message = "Debe existir una ruta por elemento de var.rutas."
  }

  assert {
    condition     = aws_lambda_permission.api.source_arn == "arn:aws:execute-api:us-east-1:123456789012:abc123/*/*"
    error_message = "El permiso debe limitarse a esta API."
  }
}

run "rechaza_rutas_mal_formadas" {
  command = plan

  variables {
    rutas = ["/sin-metodo"]
  }

  expect_failures = [var.rutas]
}
```

```bash
cd modules/api-http && terraform init && terraform test && cd ../..
```

**Paso 4: escribe la función** en `src/tareas/app.py`. `boto3` viene incluido en el runtime de Lambda.

```python
import json
import os
import uuid

import boto3

tabla = boto3.resource("dynamodb").Table(os.environ["TABLA"])


def respuesta(codigo, cuerpo=None):
    return {
        "statusCode": codigo,
        "headers": {"Content-Type": "application/json"},
        "body": "" if cuerpo is None else json.dumps(cuerpo, default=str),
    }


def handler(event, context):
    ruta = event["routeKey"]
    params = event.get("pathParameters") or {}

    if ruta == "GET /tareas":
        return respuesta(200, tabla.scan(Limit=100).get("Items", []))

    if ruta == "POST /tareas":
        datos = json.loads(event.get("body") or "{}")
        item = {"id": str(uuid.uuid4()), "titulo": datos.get("titulo", "sin título"), "hecha": False}
        tabla.put_item(Item=item)
        return respuesta(201, item)

    if ruta == "GET /tareas/{id}":
        item = tabla.get_item(Key={"id": params["id"]}).get("Item")
        return respuesta(200, item) if item else respuesta(404, {"error": "no existe"})

    if ruta == "DELETE /tareas/{id}":
        tabla.delete_item(Key={"id": params["id"]})
        return respuesta(204)

    return respuesta(404, {"error": "ruta no soportada"})
```

**Paso 5: compón la aplicación** en `main.tf`.

```hcl
locals {
  nombre = "tf-curso-tareas"
}

resource "aws_dynamodb_table" "tareas" {
  name         = local.nombre
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }

  point_in_time_recovery {
    enabled = true
  }
}

data "aws_iam_policy_document" "tabla" {
  statement {
    actions   = ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:DeleteItem", "dynamodb:Scan"]
    resources = [aws_dynamodb_table.tareas.arn]
  }
}

module "fn" {
  source    = "../ej74/modules/lambda-python"
  nombre    = local.nombre
  codigo    = "${path.module}/src/tareas"
  variables = { TABLA = aws_dynamodb_table.tareas.name }
  politicas = { tabla = data.aws_iam_policy_document.tabla.json }
}

module "api" {
  source            = "./modules/api-http"
  nombre            = local.nombre
  lambda_nombre     = module.fn.nombre
  lambda_invoke_arn = module.fn.invoke_arn
  rutas = [
    "GET /tareas",
    "POST /tareas",
    "GET /tareas/{id}",
    "DELETE /tareas/{id}",
  ]
}

output "url" {
  value = module.api.url
}
```

**Paso 6: despliega y haz la prueba de humo.** Guarda la prueba en `scripts/humo.sh` para reutilizarla en CI (ejercicio 100).

```bash
#!/usr/bin/env bash
set -euo pipefail
URL=$1

ID=$(curl -sf -X POST "$URL/tareas" -H 'content-type: application/json' \
  -d '{"titulo": "Aprender Terraform"}' | jq -r .id)
curl -sf "$URL/tareas/$ID" | jq -e '.titulo == "Aprender Terraform"' > /dev/null
curl -sf "$URL/tareas" | jq -e 'length >= 1' > /dev/null
curl -sf -X DELETE "$URL/tareas/$ID" -o /dev/null
test "$(curl -s -o /dev/null -w '%{http_code}' "$URL/tareas/$ID")" = "404"
echo "Prueba de humo superada"
```

```bash
terraform init && terraform apply
bash scripts/humo.sh "$(terraform output -raw url)"
```

**Resultado esperado:** una API CRUD con cuatro rutas, desplegada con dos módulos propios y probada en dos niveles: el módulo con mocks y la aplicación desplegada con una prueba de humo. Añadir una ruta nueva es añadir una línea a `rutas` y un `if` en la función.

</details>

### 97. Proyecto: aplicación web de tres capas en dos entornos

Construye en `ej97/` una arquitectura clásica de tres capas, componiendo módulos y desplegándola en `dev` y `prod` con la estructura del ejercicio 43:

- **Red:** el módulo de VPC del ejercicio 83. En `dev`, un solo NAT; en `prod`, un NAT por zona.
- **Web:** un módulo nuevo `modules/web` con el ALB, el launch template y el Auto Scaling group de los ejercicios 87 y 88, con las instancias en las **subredes privadas**.
- **Datos:** un módulo nuevo `modules/db` con la base de datos del ejercicio 90, accesible solo desde el security group de las instancias.
- La página de las instancias muestra el entorno y el endpoint de la base de datos.
- `dev` y `prod` solo se diferencian en un archivo de valores y en la clave del backend.

**Coste:** con NAT, ALB, instancias y RDS, `dev` cuesta del orden de 0,10 USD por hora y `prod` bastante más. Despliega `dev`, limítate a planificar `prod` y destruye todo al terminar.

**Documentación oficial:** [Composición de módulos](https://developer.hashicorp.com/terraform/language/modules/develop/composition) · [Estructura estándar de un módulo](https://developer.hashicorp.com/terraform/language/modules/develop/structure) · [Backend `s3`](https://developer.hashicorp.com/terraform/language/backend/s3) · [`aws_lb`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lb) · [`aws_db_instance`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: organiza el proyecto.** Copia el módulo `vpc` del ejercicio 83.

```text
ej97/
├── modules/
│   ├── vpc/         # ejercicio 83
│   ├── web/         # ejercicios 87 y 88
│   └── db/          # ejercicio 90
├── stack/           # composición común a todos los entornos
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
└── envs/
    ├── dev/         # backend.tf, main.tf, dev.tfvars
    └── prod/        # backend.tf, main.tf, prod.tfvars
```

`stack/` es un módulo más que compone los otros tres; cada entorno solo lo llama con sus valores. Así no se repite la composición en cada entorno.

**Paso 2: define la interfaz del módulo `web`.** `modules/web/variables.tf`:

```hcl
variable "nombre" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "subredes_publicas" {
  type        = list(string)
  description = "Subredes del ALB"
}

variable "subredes_privadas" {
  type        = list(string)
  description = "Subredes de las instancias"
}

variable "tipo_instancia" {
  type    = string
  default = "t3.micro"
}

variable "capacidad" {
  type = object({
    min     = number
    max     = number
    deseada = number
  })
}

variable "contenido" {
  type        = map(string)
  description = "Variables para la plantilla de user_data"
}
```

Mueve a `modules/web/main.tf` los recursos de los ejercicios 86 a 88 (security groups, rol e instance profile, launch template, ASG, política de escalado, ALB, target group y listener) con estos cambios:

- Usa `var.nombre` como prefijo de todos los nombres. Los nombres de ALB y target group admiten como máximo 32 caracteres.
- El ALB va en `var.subredes_publicas` y el ASG en `var.subredes_privadas`.
- `min_size`, `max_size` y `desired_capacity` salen de `var.capacidad`, e `instance_type` de `var.tipo_instancia`.
- La plantilla se renderiza con `templatefile("${path.module}/templates/user_data.sh.tftpl", var.contenido)`.
- Las instancias necesitan salida HTTPS (paquetes y SSM) además de la entrada desde el ALB; esa salida pasa por el NAT.

`modules/web/outputs.tf`:

```hcl
output "url" {
  value = "http://${aws_lb.web.dns_name}"
}

output "sg_instancias" {
  value = aws_security_group.web.id
}
```

**Paso 3: define el módulo `db`.** `modules/db/variables.tf`:

```hcl
variable "nombre" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "subredes" {
  type = list(string)
}

variable "permitir_desde_sg" {
  type        = string
  description = "Security group que puede conectarse a la base de datos"
}

variable "clase" {
  type    = string
  default = "db.t4g.micro"
}

variable "multi_az" {
  type    = bool
  default = false
}

variable "proteger" {
  type    = bool
  default = false
}
```

Mueve a `modules/db/main.tf` el subnet group, el parameter group y la instancia del ejercicio 90, usando estas variables. La regla del security group ahora referencia al grupo de las instancias en lugar de al CIDR de la VPC:

```hcl
resource "aws_vpc_security_group_ingress_rule" "postgres" {
  security_group_id            = aws_security_group.db.id
  referenced_security_group_id = var.permitir_desde_sg
  from_port                    = 5432
  to_port                      = 5432
  ip_protocol                  = "tcp"
}
```

`modules/db/outputs.tf`:

```hcl
output "endpoint" {
  value = aws_db_instance.this.address
}

output "secreto_arn" {
  value = aws_db_instance.this.master_user_secret[0].secret_arn
}
```

**Paso 4: compón los tres módulos** en `stack/`. `stack/variables.tf`:

```hcl
variable "entorno" {
  type = string

  validation {
    condition     = contains(["dev", "prod"], var.entorno)
    error_message = "El entorno debe ser dev o prod."
  }
}

variable "cidr" {
  type = string
}

variable "nat_por_zona" {
  type = bool
}

variable "capacidad" {
  type = object({ min = number, max = number, deseada = number })
}

variable "db_clase" {
  type = string
}

variable "db_multi_az" {
  type = bool
}
```

`stack/main.tf`. Las salidas de un módulo se convierten en entradas del siguiente, y Terraform deduce el orden.

```hcl
locals {
  nombre = "tf97-${var.entorno}"
}

module "vpc" {
  source       = "../modules/vpc"
  nombre       = local.nombre
  cidr         = var.cidr
  crear_nat    = true
  nat_por_zona = var.nat_por_zona
}

module "web" {
  source            = "../modules/web"
  nombre            = local.nombre
  vpc_id            = module.vpc.vpc_id
  subredes_publicas = values(module.vpc.subredes_publicas)
  subredes_privadas = values(module.vpc.subredes_privadas)
  capacidad         = var.capacidad
  contenido = {
    titulo  = "Entorno ${var.entorno}"
    db_host = module.db.endpoint
  }
}

module "db" {
  source            = "../modules/db"
  nombre            = local.nombre
  vpc_id            = module.vpc.vpc_id
  subredes          = values(module.vpc.subredes_privadas)
  permitir_desde_sg = module.web.sg_instancias
  clase             = var.db_clase
  multi_az          = var.db_multi_az
  proteger          = var.entorno == "prod"
}
```

`module.web` usa un output de `module.db` y `module.db` usa uno de `module.web`. No es un ciclo, porque Terraform construye el grafo a nivel de recurso: el endpoint depende de la instancia RDS, y el security group de las instancias no depende de nada de `db`.

`stack/outputs.tf`:

```hcl
output "url" {
  value = module.web.url
}

output "db_endpoint" {
  value = module.db.endpoint
}
```

**Paso 5: actualiza la plantilla** `modules/web/templates/user_data.sh.tftpl` para mostrar la nueva variable:

```bash
#!/bin/bash
set -euxo pipefail
dnf install -y nginx
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
echo "<h1>${titulo}</h1><p>Instancia: $${ID}</p><p>Base de datos: ${db_host}</p>" > /usr/share/nginx/html/index.html
systemctl enable --now nginx
```

**Paso 6: crea los entornos.** `envs/dev/backend.tf` usa el backend del ejercicio 26 con `key = "ej97/dev/terraform.tfstate"`, y `envs/dev/main.tf` (con `versions.tf` y `providers.tf`):

```hcl
variable "cidr" {
  type = string
}

variable "nat_por_zona" {
  type = bool
}

variable "capacidad" {
  type = object({ min = number, max = number, deseada = number })
}

variable "db_clase" {
  type = string
}

variable "db_multi_az" {
  type = bool
}

module "stack" {
  source       = "../../stack"
  entorno      = "dev"
  cidr         = var.cidr
  nat_por_zona = var.nat_por_zona
  capacidad    = var.capacidad
  db_clase     = var.db_clase
  db_multi_az  = var.db_multi_az
}

output "url" {
  value = module.stack.url
}
```

`envs/dev/dev.tfvars`:

```hcl
cidr         = "10.97.0.0/16"
nat_por_zona = false
capacidad    = { min = 1, max = 2, deseada = 1 }
db_clase     = "db.t4g.micro"
db_multi_az  = false
```

Para `prod`, copia la carpeta, cambia `entorno = "prod"` y la `key` del backend, y crea `prod.tfvars`:

```hcl
cidr         = "10.98.0.0/16"
nat_por_zona = true
capacidad    = { min = 2, max = 6, deseada = 2 }
db_clase     = "db.t4g.small"
db_multi_az  = true
```

**Paso 7: despliega `dev` y planifica `prod`.**

```bash
terraform -chdir=envs/dev init
terraform -chdir=envs/dev apply -var-file=dev.tfvars
curl -s "$(terraform -chdir=envs/dev output -raw url)"
# <h1>Entorno dev</h1><p>Instancia: i-...</p><p>Base de datos: tf97-dev-db....rds.amazonaws.com</p>

terraform -chdir=envs/prod init
terraform -chdir=envs/prod plan -var-file=prod.tfvars
# 2 NAT gateways, 2 instancias, RDS multi-AZ con deletion_protection
```

**Paso 8: limpieza.** `terraform -chdir=envs/dev destroy -var-file=dev.tfvars`. El RDS tarda varios minutos en borrarse.

**Resultado esperado:** la misma arquitectura en dos entornos con tamaños distintos, sin código duplicado: los entornos solo contienen valores. Las instancias no tienen IP pública ni puertos abiertos a Internet, y la base de datos solo acepta conexiones desde ellas.

</details>
### 98. Proyecto: pipeline de procesamiento de archivos orientado a eventos

Construye en `ej98/` un pipeline que analice automáticamente los archivos de texto que se suben a S3:

1. Un bucket envía sus eventos a **EventBridge**.
2. Una regla captura los objetos creados bajo `entrada/` y arranca una máquina de **Step Functions**.
3. La máquina invoca una **Lambda** (módulo del ejercicio 74) que cuenta las líneas y las palabras del archivo, con reintentos.
4. El resultado se guarda en **DynamoDB** mediante una integración directa.
5. Si algo falla, el evento original se envía a una cola SQS de errores y la ejecución termina en fallo.

**Documentación oficial:** [`aws_s3_bucket_notification`: `eventbridge`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_notification) · [`aws_cloudwatch_event_target`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_target) · [`aws_sfn_state_machine`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sfn_state_machine) · [`aws_lambda_function`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_function)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: crea el bucket con notificaciones a EventBridge.** Con `eventbridge = true`, S3 publica todos sus eventos en el bus por defecto y el filtrado se hace en la regla.

```hcl
resource "aws_s3_bucket" "archivos" {
  bucket_prefix = "tf-curso-archivos-"
  force_destroy = true
}

resource "aws_s3_bucket_notification" "archivos" {
  bucket      = aws_s3_bucket.archivos.id
  eventbridge = true
}
```

**Paso 2: crea la tabla de resultados y la cola de errores.**

```hcl
resource "aws_dynamodb_table" "resultados" {
  name         = "tf-curso-analisis"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "clave"

  attribute {
    name = "clave"
    type = "S"
  }
}

resource "aws_sqs_queue" "errores" {
  name                      = "tf-curso-analisis-errores"
  message_retention_seconds = 1209600
}
```

**Paso 3: escribe y despliega la Lambda** (`src/analizar/app.py`, con el `versions.tf` del ejercicio 74). Para simplificar, usa nombres de archivo sin espacios ni caracteres especiales: en los eventos de S3, la clave llega codificada como URL.

```python
import boto3

s3 = boto3.client("s3")


def handler(event, context):
    objeto = s3.get_object(Bucket=event["bucket"], Key=event["key"])
    texto = objeto["Body"].read().decode("utf-8")
    return {"lineas": len(texto.splitlines()), "palabras": len(texto.split())}
```

```hcl
data "aws_iam_policy_document" "leer_entrada" {
  statement {
    actions   = ["s3:GetObject"]
    resources = ["${aws_s3_bucket.archivos.arn}/entrada/*"]
  }
}

module "analizar" {
  source    = "../ej74/modules/lambda-python"
  nombre    = "tf-curso-analizar"
  codigo    = "${path.module}/src/analizar"
  politicas = { leer-entrada = data.aws_iam_policy_document.leer_entrada.json }
}
```

**Paso 4: define la máquina de estados.** `ResultSelector` se queda solo con lo útil de la respuesta de Lambda, `ResultPath` la añade a la entrada sin sustituirla, y `Catch` desvía cualquier error al estado de fallo.

```hcl
locals {
  flujo = {
    StartAt = "Analizar"
    States = {
      Analizar = {
        Type     = "Task"
        Resource = "arn:aws:states:::lambda:invoke"
        Parameters = {
          FunctionName = module.analizar.arn
          Payload = {
            "bucket.$" = "$.detail.bucket.name"
            "key.$"    = "$.detail.object.key"
          }
        }
        ResultSelector = {
          "lineas.$"   = "$.Payload.lineas"
          "palabras.$" = "$.Payload.palabras"
        }
        ResultPath = "$.analisis"
        Retry = [{
          ErrorEquals     = ["Lambda.ServiceException", "Lambda.TooManyRequestsException", "Lambda.SdkClientException"]
          IntervalSeconds = 2
          MaxAttempts     = 3
          BackoffRate     = 2
        }]
        Catch = [{
          ErrorEquals = ["States.ALL"]
          ResultPath  = "$.error"
          Next        = "EnviarError"
        }]
        Next = "Guardar"
      }

      Guardar = {
        Type     = "Task"
        Resource = "arn:aws:states:::dynamodb:putItem"
        Parameters = {
          TableName = aws_dynamodb_table.resultados.name
          Item = {
            clave    = { "S.$" = "$.detail.object.key" }
            lineas   = { "N.$" = "States.JsonToString($.analisis.lineas)" }
            palabras = { "N.$" = "States.JsonToString($.analisis.palabras)" }
            fecha    = { "S.$" = "$.time" }
          }
        }
        End = true
      }

      EnviarError = {
        Type     = "Task"
        Resource = "arn:aws:states:::sqs:sendMessage"
        Parameters = {
          QueueUrl        = aws_sqs_queue.errores.url
          "MessageBody.$" = "$"
        }
        Next = "Fallo"
      }

      Fallo = {
        Type  = "Fail"
        Error = "AnalisisFallido"
      }
    }
  }
}
```

**Paso 5: crea la máquina y su rol.**

```hcl
data "aws_iam_policy_document" "confianza_sfn" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["states.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "sfn" {
  name               = "tf-curso-analisis-sfn"
  assume_role_policy = data.aws_iam_policy_document.confianza_sfn.json
}

data "aws_iam_policy_document" "sfn" {
  statement {
    actions   = ["lambda:InvokeFunction"]
    resources = [module.analizar.arn]
  }
  statement {
    actions   = ["dynamodb:PutItem"]
    resources = [aws_dynamodb_table.resultados.arn]
  }
  statement {
    actions   = ["sqs:SendMessage"]
    resources = [aws_sqs_queue.errores.arn]
  }
}

resource "aws_iam_role_policy" "sfn" {
  name   = "analisis"
  role   = aws_iam_role.sfn.id
  policy = data.aws_iam_policy_document.sfn.json
}

resource "aws_sfn_state_machine" "analisis" {
  name       = "tf-curso-analisis"
  role_arn   = aws_iam_role.sfn.arn
  definition = jsonencode(local.flujo)
  depends_on = [aws_iam_role_policy.sfn]
}
```

**Paso 6: conecta EventBridge con la máquina.** El destino necesita un rol con `states:StartExecution`.

```hcl
resource "aws_cloudwatch_event_rule" "entrada" {
  name = "tf-curso-archivo-nuevo"
  event_pattern = jsonencode({
    source      = ["aws.s3"]
    detail-type = ["Object Created"]
    detail = {
      bucket = { name = [aws_s3_bucket.archivos.id] }
      object = { key = [{ prefix = "entrada/" }] }
    }
  })
}

data "aws_iam_policy_document" "confianza_events" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["events.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "events" {
  name               = "tf-curso-analisis-events"
  assume_role_policy = data.aws_iam_policy_document.confianza_events.json
}

resource "aws_iam_role_policy" "events" {
  name = "arrancar-sfn"
  role = aws_iam_role.events.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "states:StartExecution"
      Resource = aws_sfn_state_machine.analisis.arn
    }]
  })
}

resource "aws_cloudwatch_event_target" "sfn" {
  rule     = aws_cloudwatch_event_rule.entrada.name
  arn      = aws_sfn_state_machine.analisis.arn
  role_arn = aws_iam_role.events.arn
}

output "bucket" {
  value = aws_s3_bucket.archivos.id
}
```

**Paso 7: prueba el flujo completo.**

```bash
terraform init && terraform apply
B=$(terraform output -raw bucket)
printf 'Terraform es declarativo.\nAWS es el proveedor.\nTodo es código.\n' > notas.txt
aws s3 cp notas.txt "s3://$B/entrada/notas.txt"
aws s3 cp notas.txt "s3://$B/otros/notas.txt"   # fuera del prefijo: no arranca nada
sleep 20

aws stepfunctions list-executions --state-machine-arn \
  "$(aws stepfunctions list-state-machines --query "stateMachines[?name=='tf-curso-analisis'].stateMachineArn" --output text)" \
  --query 'executions[].[name, status]'
aws dynamodb get-item --table-name tf-curso-analisis --key '{"clave": {"S": "entrada/notas.txt"}}' \
  --query 'Item.[lineas.N, palabras.N]'
# ["3", "10"]
```

**Paso 8: provoca un fallo.** Sube un archivo binario, que no se puede decodificar como UTF-8:

```bash
head -c 1000 /dev/urandom > roto.txt
aws s3 cp roto.txt "s3://$B/entrada/roto.txt"
sleep 20
aws sqs receive-message --queue-url "$(aws sqs get-queue-url --queue-name tf-curso-analisis-errores --query QueueUrl --output text)" \
  --query 'Messages[0].Body' --output text | jq '.error.Error'
# "UnicodeDecodeError"
```

**Resultado esperado:** cada archivo de `entrada/` genera una ejecución que termina con su análisis en DynamoDB o con el evento en la cola de errores. Ningún componente conoce a los demás: puedes añadir otra regla sobre los mismos eventos sin tocar el pipeline.

</details>

### 99. Proyecto: API activa en dos regiones con una tabla global

Despliega en `ej99/` la API de tareas del ejercicio 96 en **dos regiones** (`us-east-1` y `eu-west-1`) que comparten los datos:

- Una **tabla global** de DynamoDB con réplica en `eu-west-1`.
- Una Lambda y una API en cada región, creadas con `for_each` sobre la lista de regiones. Para ello, añade a los módulos `lambda-python` (ejercicio 74) y `api-http` (ejercicio 96) una variable opcional `region`.
- Cada Lambda lee y escribe en la réplica de **su** región.

Comprueba que una tarea creada en una región se puede leer en la otra.

**Documentación oficial:** [`aws_dynamodb_table`: `replica`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dynamodb_table) · [Guía: soporte de región por recurso](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/guides/enhanced-region-support) · [Bloque `module`: `for_each`](https://developer.hashicorp.com/terraform/language/block/module)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: copia los módulos y añade la variable `region`.** Copia `ej74/modules/lambda-python` y `ej96/modules/api-http` a `ej99/modules/`. En el `variables.tf` de cada uno:

```hcl
variable "region" {
  type        = string
  default     = null
  description = "Región de los recursos; null usa la del provider"
}
```

Añade `region = var.region` a todos los recursos **regionales** de los dos módulos: en `lambda-python`, a `aws_cloudwatch_log_group` y `aws_lambda_function`; en `api-http`, a la API, la integración, las rutas, el grupo de logs, el *stage* y el permiso de Lambda. Los roles y las políticas de IAM son globales y no admiten `region`.

Como `null` significa "la región del provider", los ejercicios que ya usaban estos módulos siguen funcionando sin cambios.

**Paso 2: crea la tabla global.** Las réplicas exigen tener el *stream* activado con imágenes antigua y nueva.

```hcl
locals {
  nombre   = "tf-curso-global"
  regiones = toset(["us-east-1", "eu-west-1"])
}

data "aws_caller_identity" "actual" {}

resource "aws_dynamodb_table" "tareas" {
  name             = local.nombre
  billing_mode     = "PAY_PER_REQUEST"
  hash_key         = "id"
  stream_enabled   = true
  stream_view_type = "NEW_AND_OLD_IMAGES"

  attribute {
    name = "id"
    type = "S"
  }

  replica {
    region_name = "eu-west-1"
  }
}
```

**Paso 3: despliega una función y una API por región.** La política usa `*` como región para cubrir la tabla y su réplica. El nombre incluye la región porque los roles de IAM son globales y no pueden repetirse.

```hcl
data "aws_iam_policy_document" "tabla" {
  statement {
    actions   = ["dynamodb:GetItem", "dynamodb:PutItem", "dynamodb:DeleteItem", "dynamodb:Scan"]
    resources = ["arn:aws:dynamodb:*:${data.aws_caller_identity.actual.account_id}:table/${local.nombre}"]
  }
}

module "fn" {
  source   = "./modules/lambda-python"
  for_each = local.regiones

  region    = each.key
  nombre    = "${local.nombre}-${each.key}"
  codigo    = "${path.module}/../ej96/src/tareas"
  variables = { TABLA = aws_dynamodb_table.tareas.name }
  politicas = { tabla = data.aws_iam_policy_document.tabla.json }
}

module "api" {
  source   = "./modules/api-http"
  for_each = local.regiones

  region            = each.key
  nombre            = "${local.nombre}-${each.key}"
  lambda_nombre     = module.fn[each.key].nombre
  lambda_invoke_arn = module.fn[each.key].invoke_arn
  rutas             = ["GET /tareas", "POST /tareas", "GET /tareas/{id}", "DELETE /tareas/{id}"]
}

output "urls" {
  value = { for r, m in module.api : r => m.url }
}
```

La Lambda no necesita saber en qué región está: `boto3` usa por defecto la región en la que se ejecuta, así que cada función habla con su réplica local.

**Paso 4: aplica.** Crear la réplica tarda varios minutos.

```bash
terraform init && terraform apply
terraform output urls
```

**Paso 5: escribe en una región y lee en la otra.**

```bash
US=$(terraform output -json urls | jq -r '."us-east-1"')
EU=$(terraform output -json urls | jq -r '."eu-west-1"')

ID=$(curl -s -X POST "$US/tareas" -H 'content-type: application/json' -d '{"titulo": "Creada en Virginia"}' | jq -r .id)
sleep 3
curl -s "$EU/tareas/$ID"
# {"id": "...", "titulo": "Creada en Virginia", "hecha": false}
```

**Paso 6: limpieza.** `terraform destroy` borra primero la réplica y después la tabla; puede tardar varios minutos.

**Resultado esperado:** dos APIs independientes, una por región, que comparten datos con replicación de normalmente menos de un segundo. Con un dominio propio, el siguiente paso sería un registro de Route 53 con enrutamiento por latencia o de *failover* delante de las dos APIs. Añadir una tercera región es añadirla a `local.regiones` y como `replica` de la tabla.

</details>

### 100. Proyecto final: plataforma completa con entornos, pruebas, guardarraíles y CI/CD

Lleva a producción la API del ejercicio 96 aplicando todo lo aprendido. En un repositorio nuevo `tf-curso-plataforma`:

1. **Bootstrap** (ejercicios 26 y 68): bucket de states con versionado, cifrado y bloqueo nativo, y el rol OIDC de GitHub Actions (ejercicio 50).
2. **Módulo de aplicación** `modules/tareas` con la tabla, la Lambda y la API, con pruebas unitarias (mocks) y de integración.
3. **Entornos** `envs/dev` y `envs/prod` (ejercicio 43), cada uno con su backend, sus valores, su presupuesto (ejercicio 82) y las etiquetas `Proyecto`, `Entorno` y `Owner` por `default_tags`.
4. **CI/CD** que, en cada Pull Request, ejecute `fmt`, `validate`, `test` y `plan` de **los dos entornos** con los guardarraíles del ejercicio 59; y en cada push a `main`, aplique `dev`, ejecute la prueba de humo y, tras aprobación manual, aplique `prod`.
5. **Detección de drift** diaria en los dos entornos (ejercicio 58).

**Documentación oficial:** [Tutorial: Terraform con GitHub Actions](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions) · [Ejecutar Terraform en automatización](https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform) · [Probar la configuración](https://developer.hashicorp.com/terraform/language/tests) · [Estructura estándar de un módulo](https://developer.hashicorp.com/terraform/language/modules/develop/structure)

<details>
<summary>Ver solución paso a paso</summary>

**Paso 1: organiza el repositorio.**

```text
tf-curso-plataforma/
├── bootstrap/                 # se aplica una vez, desde tu equipo
│   └── main.tf                # bucket de states + rol OIDC
├── modules/
│   ├── lambda-python/         # ejercicio 74
│   ├── api-http/              # ejercicio 96
│   └── tareas/                # tabla + lambda + api
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       ├── src/app.py         # código del ejercicio 96
│       └── tests/
│           ├── unitaria.tftest.hcl
│           └── integracion.tftest.hcl
├── envs/
│   ├── dev/                   # backend.tf, main.tf, versions.tf
│   └── prod/
├── scripts/
│   ├── guardarrailes.sh       # ejercicio 59
│   ├── humo.sh                # ejercicio 96
│   └── drift.sh               # ejercicio 58
└── .github/workflows/
    ├── terraform.yml
    └── drift.yml
```

**Paso 2: aplica el bootstrap.** Reúne en `bootstrap/main.tf` el bucket del ejercicio 26 (o el del 68, con KMS) y el proveedor OIDC con su rol del ejercicio 50. Añade al trust policy del rol el entorno `dev` además de `produccion`:

```hcl
      values = [
        "repo:TU_USUARIO/tf-curso-plataforma:pull_request",
        "repo:TU_USUARIO/tf-curso-plataforma:ref:refs/heads/main",
        "repo:TU_USUARIO/tf-curso-plataforma:environment:dev",
        "repo:TU_USUARIO/tf-curso-plataforma:environment:produccion",
      ]
```

```bash
terraform -chdir=bootstrap init && terraform -chdir=bootstrap apply
```

El state del bootstrap se queda en local (o en otro bucket): es el único proyecto que no puede guardar su state en el bucket que él mismo crea. Añade `prevent_destroy` al bucket.

**Paso 3: escribe el módulo `tareas`.** `modules/tareas/variables.tf`:

```hcl
variable "entorno" {
  type = string
}

variable "limite_rps" {
  type    = number
  default = 10
}

variable "proteger_datos" {
  type    = bool
  default = false
}
```

`modules/tareas/main.tf` es el `main.tf` del ejercicio 96 con tres cambios: el nombre depende del entorno, la tabla usa `deletion_protection_enabled = var.proteger_datos`, y los módulos se referencian como hermanos.

```hcl
locals {
  nombre = "tareas-${var.entorno}"
}

# ... aws_dynamodb_table.tareas y data.aws_iam_policy_document.tabla del ejercicio 96 ...

module "fn" {
  source    = "../lambda-python"
  nombre    = local.nombre
  codigo    = "${path.module}/src"
  variables = { TABLA = aws_dynamodb_table.tareas.name }
  politicas = { tabla = data.aws_iam_policy_document.tabla.json }
}

module "api" {
  source            = "../api-http"
  nombre            = local.nombre
  lambda_nombre     = module.fn.nombre
  lambda_invoke_arn = module.fn.invoke_arn
  limite_rps        = var.limite_rps
  rutas             = ["GET /tareas", "POST /tareas", "GET /tareas/{id}", "DELETE /tareas/{id}"]
}
```

`modules/tareas/outputs.tf`:

```hcl
output "url" {
  value = module.api.url
}

output "tabla" {
  value = aws_dynamodb_table.tareas.name
}
```

**Paso 4: escribe sus pruebas.** `tests/unitaria.tftest.hcl` (sin credenciales):

```hcl
mock_provider "aws" {}
mock_provider "archive" {}

variables {
  entorno = "test"
}

run "nombres_por_entorno" {
  command = plan

  assert {
    condition     = aws_dynamodb_table.tareas.name == "tareas-test"
    error_message = "La tabla debe llamarse tareas-<entorno>."
  }
}

run "prod_protege_los_datos" {
  command = plan

  variables {
    entorno        = "prod"
    proteger_datos = true
  }

  assert {
    condition     = aws_dynamodb_table.tareas.deletion_protection_enabled
    error_message = "Con proteger_datos = true la tabla debe tener protección contra borrado."
  }
}
```

`tests/integracion.tftest.hcl` despliega de verdad y comprueba la URL. La prueba de humo completa se hará en CI contra `dev`.

```hcl
provider "aws" {
  region = "us-east-1"
}

variables {
  entorno = "it"
}

run "despliegue_real" {
  assert {
    condition     = startswith(output.url, "https://")
    error_message = "La API debería tener una URL HTTPS."
  }
}
```

**Paso 5: crea los entornos.** `envs/dev/versions.tf` exige Terraform y los providers como en el ejercicio 74; `envs/dev/backend.tf` usa `key = "plataforma/dev/terraform.tfstate"`. `envs/dev/main.tf`:

```hcl
locals {
  entorno = "dev"
}

provider "aws" {
  region = "us-east-1"
  default_tags {
    tags = {
      Proyecto = "tf-curso"
      Entorno  = local.entorno
      Owner    = "equipo-plataforma"
    }
  }
}

module "tareas" {
  source     = "../../modules/tareas"
  entorno    = local.entorno
  limite_rps = 5
}

resource "aws_budgets_budget" "entorno" {
  name         = "tf-curso-plataforma-${local.entorno}"
  budget_type  = "COST"
  limit_amount = "5"
  limit_unit   = "USD"
  time_unit    = "MONTHLY"

  cost_filter {
    name   = "TagKeyValue"
    values = [format("user:Entorno$%s", local.entorno)]
  }

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type             = "PERCENTAGE"
    notification_type          = "ACTUAL"
    subscriber_email_addresses = ["tu@correo.com"]
  }
}

output "url" {
  value = module.tareas.url
}
```

El filtro necesita el texto `user:Entorno$dev`. Se construye con `format` porque en un string de Terraform la secuencia `$${` es un escape que produce un `${` literal, y escribir el `$` junto a la interpolación resulta confuso. Compruébalo en `terraform console` con `format("user:Entorno$%s", "dev")`.

`envs/prod/` es una copia con `entorno = "prod"`, `key = "plataforma/prod/terraform.tfstate"`, `limite_rps = 50`, `proteger_datos = true` y un presupuesto mayor.

**Paso 6: escribe el workflow** `.github/workflows/terraform.yml`. Una **matriz** ejecuta los mismos pasos en los dos entornos.

```yaml
name: terraform

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

env:
  TF_IN_AUTOMATION: "true"
  TF_VERSION: "1.16.0"

jobs:
  calidad:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}
      - run: terraform fmt -check -recursive
      - name: Pruebas unitarias del módulo (sin credenciales)
        working-directory: modules/tareas
        run: terraform init -backend=false && terraform test -filter=tests/unitaria.tftest.hcl

  plan:
    needs: calidad
    runs-on: ubuntu-latest
    strategy:
      matrix:
        entorno: [dev, prod]
    defaults:
      run:
        working-directory: envs/${{ matrix.entorno }}
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}
          terraform_wrapper: false
      - run: terraform init -input=false
      - run: terraform validate
      - run: terraform plan -input=false -out=tfplan
      - run: terraform show -json tfplan > plan.json
      - run: bash ../../scripts/guardarrailes.sh plan.json
      - uses: actions/upload-artifact@v4
        with:
          name: tfplan-${{ matrix.entorno }}
          path: envs/${{ matrix.entorno }}/tfplan

  dev:
    if: github.event_name == 'push'
    needs: plan
    runs-on: ubuntu-latest
    environment: dev
    defaults:
      run:
        working-directory: envs/dev
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}
          terraform_wrapper: false
      - run: terraform init -input=false
      - uses: actions/download-artifact@v4
        with:
          name: tfplan-dev
          path: envs/dev
      - run: terraform apply -input=false tfplan
      - name: Prueba de humo
        run: bash ../../scripts/humo.sh "$(terraform output -raw url)"

  prod:
    needs: dev
    runs-on: ubuntu-latest
    environment: produccion # aprobación manual
    defaults:
      run:
        working-directory: envs/prod
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TF_VERSION }}
          terraform_wrapper: false
      - run: terraform init -input=false
      - uses: actions/download-artifact@v4
        with:
          name: tfplan-prod
          path: envs/prod
      - run: terraform apply -input=false tfplan
      - name: Prueba de humo
        run: bash ../../scripts/humo.sh "$(terraform output -raw url)"
```

Como `prod` aplica el plan generado **antes** de desplegar `dev`, lo que se aplica en producción es exactamente lo que se revisó en la Pull Request.

**Paso 7: añade el drift diario.** Copia el workflow del ejercicio 58 y conviértelo en una matriz `entorno: [dev, prod]` con `working-directory: envs/${{ matrix.entorno }}` y el entorno en el título del issue.

**Paso 8: ejecuta el ciclo completo.**

1. Crea una rama, cambia `limite_rps` de `dev` y abre una Pull Request: pasan la calidad, las pruebas unitarias y los dos planes con guardarraíles.
2. Añade a propósito un recurso sin `Owner` (por ejemplo, un `aws_sqs_queue` en un provider sin `default_tags`): el job `plan` falla en el guardarraíl.
3. Haz *merge*: se aplica `dev`, pasa la prueba de humo y `prod` queda esperando la aprobación.
4. Aprueba `prod` y comprueba las dos URL.
5. Cambia a mano una etiqueta de la tabla de `prod` y lanza el workflow de drift: se abre un issue.

**Paso 9: limpieza.** Desactiva la protección de la tabla de `prod` (`proteger_datos = false`) y aplica, destruye `prod` y `dev`, y por último el bootstrap si ya no lo necesitas.

**Resultado esperado:** una plataforma en la que ningún cambio llega a producción sin pasar por formato, pruebas, plan, guardarraíles, despliegue previo en `dev`, prueba de humo y aprobación; con states cifrados y versionados, credenciales temporales por OIDC, presupuestos por entorno y vigilancia diaria del drift. Es, a pequeña escala, la forma en que los equipos de plataforma trabajan con Terraform en AWS. ¡Enhorabuena por llegar hasta aquí!

</details>