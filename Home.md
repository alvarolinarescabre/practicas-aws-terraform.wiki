# Prácticas de Terraform en AWS

50 ejercicios progresivos para **aprender Terraform**: el lenguaje HCL, el flujo de trabajo, el state, los módulos, las pruebas y la automatización. AWS es solo el entorno de trabajo. Por eso los ejercicios usan sobre todo recursos gratuitos o de coste casi nulo (S3, SQS, SNS, IAM, SSM Parameter Store, VPC), y así el foco está en Terraform y no en la factura.

Cada ejercicio incluye enlaces a la documentación oficial y una solución paso a paso, oculta por defecto. Intenta resolverlo antes de desplegarla.

## Antes de empezar

- **Terraform 1.11 o superior** (`terraform version`). Algunos ejercicios avanzados usan funciones que necesitan esa versión.
- **AWS CLI configurado** con credenciales de una cuenta de laboratorio (`aws sts get-caller-identity`).
- **Una carpeta por ejercicio** (`ej01/`, `ej02/`…). Salvo que el ejercicio diga otra cosa, cada carpeta lleva los archivos `versions.tf` y `providers.tf` del ejercicio 1.
- **Limpieza:** al terminar cada ejercicio ejecuta `terraform destroy`. Los ejercicios que requieren una limpieza especial lo indican.

## Índice

- [Nivel Básico](#nivel-básico) (1–12): primer proyecto, flujo de trabajo, variables, outputs, locals, data sources, tipos y funciones.
- [Nivel Intermedio](#nivel-intermedio) (13–25): `count`, `for_each`, expresiones `for`, splat, condicionales, `dynamic`, `lifecycle`, plantillas, providers con alias y state.
- [Nivel Avanzado](#nivel-avanzado) (26–38): backend remoto, módulos, `terraform_remote_state`, `import`, `moved`, `removed`, valores sensibles y validaciones.
- [Nivel Profesional](#nivel-profesional) (39–50): `terraform test`, mocks, valores efímeros, entornos, lock file, multi-cuenta, tipos avanzados, módulos versionados y CI/CD.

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

¡Enhorabuena! Has recorrido Terraform desde el primer `terraform init` hasta un pipeline de CI/CD. Para seguir aprendiendo, consulta los [tutoriales oficiales de Terraform](https://developer.hashicorp.com/terraform/tutorials) y la preparación de la [certificación Terraform Associate](https://developer.hashicorp.com/certifications/infrastructure-automation).