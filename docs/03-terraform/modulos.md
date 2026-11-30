# Módulos

!!! abstract "Nesta página"
    - Criar o seu próprio módulo: um "bucket seguro" reaproveitável
    - Usar o mesmo módulo várias vezes com valores diferentes
    - Usar módulos prontos do Terraform Registry
    - Tempo estimado: 40 minutos
    - Pré-requisito: [Rede e servidor do zero](vpc-e-ec2.md)

## O que é

Um **módulo** é uma pasta com código Terraform que você usa como uma peça pronta. Você define uma vez como um "bucket seguro" deve ser (bloqueio público, versionamento...) e depois só pede "quero um bucket seguro chamado X".

Na verdade, toda pasta com `.tf` já é um módulo. A pasta onde você roda o `terraform` é o **módulo raiz**; as pastas que ele chama são os **módulos filhos**.

```mermaid
flowchart LR
    R["03-modulos/main.tf<br/>(módulo raiz)"] -- "nome = bruno-fotos" --> M1["modules/bucket-seguro"]
    R -- "nome = bruno-logs<br/>versionamento = false" --> M2["modules/bucket-seguro"]
    M1 --> B1["bucket + bloqueio público<br/>+ versionamento"]
    M2 --> B2["bucket + bloqueio público<br/>+ versionamento suspenso"]
```

| Função comum | Módulo Terraform |
|---|---|
| Parâmetros da função | `variable` dentro do módulo |
| Valor de retorno | `output` dentro do módulo |
| Chamar a função | bloco `module` no módulo raiz |

## Mão na massa

### 1. Prepare a pasta

```bash
cd ~/projetos/estudos-terraform
git switch main && git pull
git switch -c modulos
mkdir -p 03-modulos/modules/bucket-seguro
cp 01-primeiro-bucket/providers.tf 01-primeiro-bucket/variables.tf 01-primeiro-bucket/terraform.tfvars 01-primeiro-bucket/backend.tf 03-modulos/
cd 03-modulos
```

Troque a `key` no **`backend.tf`** para `03-modulos/terraform.tfstate`.

A estrutura final vai ser:

```
03-modulos/
├── backend.tf
├── main.tf
├── outputs.tf
├── providers.tf
├── terraform.tfvars
├── variables.tf
└── modules/
    └── bucket-seguro/
        ├── main.tf
        ├── outputs.tf
        ├── variables.tf
        └── versions.tf
```

### 2. Escreva o módulo

As **entradas** do módulo, em **`modules/bucket-seguro/variables.tf`**:

```hcl title="03-modulos/modules/bucket-seguro/variables.tf"
variable "nome" {
  description = "Prefixo do nome do bucket"
  type        = string
}

variable "versionamento" {
  description = "Liga o versionamento dos objetos"
  type        = bool
  default     = true
}
```

O que o módulo **cria**, em **`modules/bucket-seguro/main.tf`**:

```hcl title="03-modulos/modules/bucket-seguro/main.tf"
resource "aws_s3_bucket" "este" {
  bucket_prefix = "${var.nome}-"
  force_destroy = true
}

resource "aws_s3_bucket_public_access_block" "este" {
  bucket = aws_s3_bucket.este.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "este" {
  bucket = aws_s3_bucket.este.id

  versioning_configuration {
    status = var.versionamento ? "Enabled" : "Suspended"
  }
}
```

!!! tip "Por que `este`?"
    Dentro de um módulo que cria **um** recurso de cada tipo, é comum usar um nome genérico como `este` (ou `this`, em inglês). Quem dá o nome "de verdade" é quem chama o módulo.

As **saídas** do módulo, em **`modules/bucket-seguro/outputs.tf`**:

```hcl title="03-modulos/modules/bucket-seguro/outputs.tf"
output "nome" {
  description = "Nome gerado para o bucket"
  value       = aws_s3_bucket.este.bucket
}

output "arn" {
  description = "ARN do bucket"
  value       = aws_s3_bucket.este.arn
}
```

Por fim, o **`modules/bucket-seguro/versions.tf`**, dizendo de quais versões o módulo precisa:

```hcl title="03-modulos/modules/bucket-seguro/versions.tf"
terraform {
  required_version = ">= 1.10"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

!!! info "O módulo declara o provider, mas não configura"
    O módulo diz **qual** provider precisa (`required_providers`), mas não tem um bloco `provider "aws" { ... }`. Ele usa o provider configurado no módulo raiz (região, tags padrão, credenciais). Assim, o mesmo módulo funciona em qualquer conta ou região.

### 3. Use o módulo duas vezes

No módulo raiz, crie o **`main.tf`**:

```hcl title="03-modulos/main.tf"
module "bucket_fotos" {
  source = "./modules/bucket-seguro"

  nome = "${var.prefixo}-fotos"
}

module "bucket_logs" {
  source = "./modules/bucket-seguro"

  nome          = "${var.prefixo}-logs"
  versionamento = false
}
```

- **`source`**: onde está o módulo. `./` significa "a partir desta pasta".
- Os outros campos são as **variáveis do módulo**. `versionamento` tem default, então só o `bucket_logs` precisa informar.

E o **`outputs.tf`**, lendo as saídas dos módulos com `module.<nome>.<output>`:

```hcl title="03-modulos/outputs.tf"
output "buckets" {
  description = "Nomes dos buckets criados pelo módulo"
  value = {
    fotos = module.bucket_fotos.nome
    logs  = module.bucket_logs.nome
  }
}
```

### 4. Init, plan e apply

```bash
terraform init
terraform plan
```

O `init` também "instala" os módulos. Toda vez que você adicionar um bloco `module` ou mudar o `source`, rode `terraform init` de novo.

O plan mostra os recursos com o caminho do módulo na frente:

```
  # module.bucket_fotos.aws_s3_bucket.este will be created
  # module.bucket_fotos.aws_s3_bucket_public_access_block.este will be created
  # module.bucket_fotos.aws_s3_bucket_versioning.este will be created
  # module.bucket_logs.aws_s3_bucket.este will be created
  # module.bucket_logs.aws_s3_bucket_public_access_block.este will be created
  # module.bucket_logs.aws_s3_bucket_versioning.este will be created

Plan: 6 to add, 0 to change, 0 to destroy.
```

Três blocos de código no módulo, chamados duas vezes: seis recursos.

```bash
terraform apply
```

```
Outputs:

buckets = {
  "fotos" = "bruno-fotos-20261130171005123400000001"
  "logs" = "bruno-logs-20261130171005123400000002"
}
```

### 5. Use um módulo pronto do Registry

Você não precisa escrever tudo do zero. O [Terraform Registry](https://registry.terraform.io/browse/modules?provider=aws) tem milhares de módulos prontos. O mais usado para redes é o [`terraform-aws-modules/vpc/aws`](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest), mantido pela comunidade.

A rede inteira que você escreveu em `rede.tf` (e um pouco mais, com duas zonas de disponibilidade) ficaria assim:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name = "${var.prefixo}-vpc-modulo"
  cidr = "10.0.0.0/16"

  azs            = ["eu-west-1a", "eu-west-1b"]
  public_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
}
```

- **`source`** sem `./` = módulo do Registry.
- **`version`**: sempre fixe a versão de módulos externos, como você faz com o provider. Sem isso, uma atualização do módulo pode mudar a sua infraestrutura sem aviso.

!!! tip "Escrever o seu ou usar um pronto?"
    Para aprender, escrever o seu (como no `rede.tf`) é muito melhor: você entende cada peça. No trabalho, módulos maduros do Registry economizam tempo e já seguem boas práticas. Mas **leia a documentação** do módulo antes: ele pode criar mais coisas do que você imagina (e cada coisa pode custar).

### 6. Destrua e salve no Git

```bash
terraform destroy
cd ..
git status
git add .
git commit -m "Adiciona módulo de bucket seguro"
git push -u origin modulos
```

Abra o PR, faça o merge e volte para a `main`.

## Erros comuns

??? failure "`Module not installed` / `Module source has changed`"
    Você adicionou ou mudou um `module`. Rode `terraform init`.

??? failure "`Unsupported argument` dentro do bloco `module`"
    Você passou um campo que não existe como `variable` no módulo. Confira o `variables.tf` do módulo.

??? failure "`Missing required argument` no bloco `module`"
    O módulo tem uma variável sem default (como `nome`) e você não informou. Adicione o campo no bloco `module`.

??? failure "`Unsupported attribute` ao usar `module.x.y`"
    O módulo não tem um `output` chamado `y`. Só os outputs do módulo ficam visíveis de fora.

## Exercício

1. Adicione um terceiro bucket, `bruno-backups`, usando o mesmo módulo.
2. Adicione ao módulo um output `versionamento_ativo` que mostre `true` ou `false`.
3. Aplique, confira os outputs e destrua.

??? success "Ver a solução"
    No `main.tf` do módulo raiz:

    ```hcl
    module "bucket_backups" {
      source = "./modules/bucket-seguro"

      nome = "${var.prefixo}-backups"
    }
    ```

    No `modules/bucket-seguro/outputs.tf`:

    ```hcl
    output "versionamento_ativo" {
      description = "Se o versionamento está ligado"
      value       = var.versionamento
    }
    ```

    No `outputs.tf` do módulo raiz, adicione `backups = module.bucket_backups.nome` ao mapa. Rode `terraform init` (módulo novo!), `plan` (`3 to add`) e `apply`. Depois, `terraform destroy`.

## Resumo

- Módulo = pasta com `.tf`, com `variable` (entradas) e `output` (saídas).
- `module "nome" { source = ... }` usa o módulo; `module.nome.output` lê a saída.
- Mudou um `module`? `terraform init`.
- Módulos do Registry: sempre com `version` fixa e documentação lida.

🎉 **Você terminou a etapa de Terraform!** Você criou um bucket, uma rede completa e um servidor só com código, guardou o state com segurança e montou um módulo reaproveitável. Na última etapa, você vai juntar tudo num fluxo de trabalho de verdade, com o GitHub conferindo o seu código a cada Pull Request.

**Próximo passo:** [Juntando tudo](../04-juntando-tudo/index.md)
