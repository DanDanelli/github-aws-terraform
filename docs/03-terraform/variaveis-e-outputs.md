# Variáveis e outputs

!!! abstract "Nesta página"
    - Tirar valores fixos do código com **variáveis**
    - Mostrar informações úteis no final com **outputs**
    - Ligar um recurso a outro (referências)
    - Tempo estimado: 30 minutos
    - Pré-requisito: [Seu primeiro recurso](primeiro-recurso.md)

## Por que isso importa

Hoje o seu código tem `"bruno"` e `"eu-west-1"` escritos no meio dele. Se outra pessoa quiser usar, ou se você quiser outra região, precisa caçar e trocar em vários lugares. Variáveis resolvem isso: o código fica igual e só os valores mudam.

## Mão na massa

Continue na pasta `01-primeiro-bucket`, numa branch nova:

```bash
cd ~/projetos/estudos-terraform
git switch main && git pull
git switch -c variaveis-e-outputs
cd 01-primeiro-bucket
```

### 1. Declare as variáveis

Crie o **`variables.tf`**:

```hcl title="01-primeiro-bucket/variables.tf"
variable "regiao" {
  description = "Região da AWS onde os recursos serão criados"
  type        = string
  default     = "eu-west-1"
}

variable "prefixo" {
  description = "Prefixo dos nomes dos recursos (use o seu nome, em minúsculas)"
  type        = string
}
```

- `regiao` tem um `default`: se ninguém informar, usa `eu-west-1`.
- `prefixo` **não tem** default: é obrigatória.

### 2. Use as variáveis

Troque o **`providers.tf`** (só o bloco `provider` muda):

```hcl title="01-primeiro-bucket/providers.tf" hl_lines="13 19"
terraform {
  required_version = ">= 1.10"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.regiao

  default_tags {
    tags = {
      projeto    = "estudos-terraform"
      gerenciado = "terraform"
      dono       = var.prefixo
    }
  }
}
```

E o **`main.tf`**. Vamos aproveitar para ligar o **versionamento** do bucket, que é um recurso separado:

```hcl title="01-primeiro-bucket/main.tf"
resource "aws_s3_bucket" "meu_bucket" {
  bucket_prefix = "${var.prefixo}-tf-"
  force_destroy = true
}

resource "aws_s3_bucket_versioning" "meu_bucket" {
  bucket = aws_s3_bucket.meu_bucket.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

Duas novidades:

- **`"${var.prefixo}-tf-"`**: monta um texto com o valor da variável. Com `prefixo = "bruno"`, vira `"bruno-tf-"`.
- **`aws_s3_bucket.meu_bucket.id`**: uma **referência**. Lê-se "o `id` do recurso `aws_s3_bucket` chamado `meu_bucket`". Com isso, o Terraform entende que precisa criar o bucket **antes** do versionamento. Você não precisa dizer a ordem: ele descobre pelas referências.

### 3. Dê valor às variáveis

Crie o **`terraform.tfvars`**:

```hcl title="01-primeiro-bucket/terraform.tfvars"
prefixo = "bruno"
```

O Terraform lê esse arquivo automaticamente.

!!! info "O `.tfvars` não vai para o Git"
    O `.gitignore` do Terraform ignora `*.tfvars`, porque em projetos reais eles costumam ter valores sensíveis. O nosso não tem nada secreto, mas mantenha o hábito. Para documentar quais variáveis existem, crie uma cópia com valores de exemplo:

    ```bash
    cp terraform.tfvars terraform.tfvars.example
    ```

    O `.example` vai para o Git; quem clonar o repositório copia e ajusta.

### 4. Declare os outputs

Crie o **`outputs.tf`**:

```hcl title="01-primeiro-bucket/outputs.tf"
output "nome_do_bucket" {
  description = "Nome gerado para o bucket"
  value       = aws_s3_bucket.meu_bucket.bucket
}

output "arn_do_bucket" {
  description = "ARN do bucket"
  value       = aws_s3_bucket.meu_bucket.arn
}
```

### 5. Aplique

```bash
terraform plan
terraform apply
```

O plan agora mostra **2 to add** (o bucket e o versionamento). Depois do `yes`, o final mostra os outputs:

```
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

Outputs:

arn_do_bucket = "arn:aws:s3:::bruno-tf-20261130151502123400000001"
nome_do_bucket = "bruno-tf-20261130151502123400000001"
```

Para ver os outputs de novo, a qualquer momento:

```bash
terraform output
terraform output -raw nome_do_bucket
```

O `-raw` mostra só o valor, sem aspas. Isso é útil para usar em outros comandos:

```bash
echo "teste" > teste.txt
aws s3 cp teste.txt s3://$(terraform output -raw nome_do_bucket)/
```

### 6. Mude um valor sem mexer no código

Variáveis também podem ser passadas na linha de comando. Veja o que aconteceria com outro prefixo:

```bash
terraform plan -var="prefixo=teste"
```

O plan mostra que o bucket seria **recriado** (`-/+`), porque o nome muda. Não aplique: era só para ver.

!!! tip "Ordem de prioridade das variáveis"
    Da mais fraca para a mais forte: `default` no `variables.tf` → `terraform.tfvars` → `-var` na linha de comando.

### 7. Destrua e salve no Git

```bash
terraform destroy
cd ..
git status        # confira: nenhum .tfstate e nenhum terraform.tfvars
git add .
git commit -m "Adiciona variáveis, outputs e versionamento ao bucket"
git push -u origin variaveis-e-outputs
```

Abra o PR, faça o merge e volte para a `main` (`git switch main && git pull`).

## Erros comuns

??? failure "`No value for required variable` / pede `var.prefixo` no terminal"
    O Terraform não achou o valor de `prefixo`. Confira se o arquivo se chama exatamente `terraform.tfvars` e está na mesma pasta.

??? failure "`Reference to undeclared input variable`"
    Você usou `var.alguma_coisa` que não existe no `variables.tf`. Confira o nome, letra por letra.

??? failure "`Reference to undeclared resource`"
    A referência aponta para um recurso que não existe ou está com nome errado. O formato é sempre `tipo.nome.atributo`, ex.: `aws_s3_bucket.meu_bucket.id`.

## Exercício

Crie uma variável `versionamento_ativo` do tipo `bool`, com default `true`, e use para decidir o `status` do versionamento (`"Enabled"` ou `"Suspended"`).

??? success "Ver a solução"
    No `variables.tf`:

    ```hcl
    variable "versionamento_ativo" {
      description = "Liga ou desliga o versionamento do bucket"
      type        = bool
      default     = true
    }
    ```

    No `main.tf`:

    ```hcl
    versioning_configuration {
      status = var.versionamento_ativo ? "Enabled" : "Suspended"
    }
    ```

    O `condição ? valor_se_verdadeiro : valor_se_falso` é o "se" do Terraform. Teste com `terraform plan -var="versionamento_ativo=false"`.

## Resumo

- `variable` declara uma entrada; `var.nome` usa o valor.
- `terraform.tfvars` dá os valores (e não vai para o Git; use um `.example`).
- `output` mostra informações no final; `terraform output -raw` serve para usar em outros comandos.
- Referências (`tipo.nome.atributo`) ligam recursos e definem a ordem de criação.

**Próximo passo:** [State: o caderno do Terraform](state.md)
