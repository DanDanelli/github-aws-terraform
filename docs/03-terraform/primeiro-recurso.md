# Seu primeiro recurso

!!! abstract "Nesta página"
    - Escrever o código de um bucket S3
    - Rodar o ciclo completo: `init`, `plan`, `apply`, alterar, `destroy`
    - Salvar o código no GitHub com branch e Pull Request
    - Tempo estimado: 40 minutos
    - Pré-requisito: [Instalar e preparar o repositório](instalar.md)

## Mão na massa

### 1. Crie uma branch e a pasta do exercício

```bash
cd ~/projetos/estudos-terraform
git switch main && git pull
git switch -c primeiro-bucket
mkdir 01-primeiro-bucket
cd 01-primeiro-bucket
```

Cada pasta é um projeto Terraform independente. O Terraform lê **todos** os arquivos `.tf` da pasta em que você está.

### 2. Escreva o código

Crie o arquivo **`providers.tf`** (no VS Code: botão direito na pasta `01-primeiro-bucket` → **New File**):

```hcl title="01-primeiro-bucket/providers.tf"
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
  region = "eu-west-1"

  default_tags {
    tags = {
      projeto    = "estudos-terraform"
      gerenciado = "terraform"
    }
  }
}
```

O que cada parte faz:

- **`terraform { ... }`**: exige Terraform 1.10 ou maior e o provider `aws` na versão 6.x (`~> 6.0` aceita 6.1, 6.74... mas não 7.0, que poderia quebrar o código).
- **`provider "aws"`**: diz em qual região trabalhar. As credenciais vêm do `AWS_PROFILE`, igual ao AWS CLI.
- **`default_tags`**: tags colocadas automaticamente em **todos** os recursos. Assim qualquer pessoa sabe que eles vieram deste projeto.

!!! info "Tags da landing zone"
    Se a sua landing zone exige tags específicas (como `owner` ou `cost-center`), coloque elas aqui no `default_tags`. Assim você não esquece em nenhum recurso.

Agora crie o **`main.tf`**:

```hcl title="01-primeiro-bucket/main.tf"
resource "aws_s3_bucket" "meu_bucket" {
  bucket_prefix = "bruno-tf-"
  force_destroy = true
}
```

Lendo a linha de cima: **crie um recurso do tipo `aws_s3_bucket`, que neste código vai se chamar `meu_bucket`**.

- `aws_s3_bucket` é o **tipo**: vem do provider e diz o que será criado.
- `meu_bucket` é o **nome interno**: só existe dentro do seu código, para você referenciar o recurso depois.
- `bucket_prefix`: o Terraform gera um nome único começando com `bruno-tf-`. Assim você não esbarra em nomes que já existem no mundo.
- `force_destroy`: permite apagar o bucket mesmo com arquivos dentro. Ótimo para estudar, **perigoso em produção**.

!!! tip "Onde descobrir os recursos e os campos?"
    Na documentação do provider: [registry.terraform.io/providers/hashicorp/aws/latest/docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs). Busque por `aws_s3_bucket`: a página tem exemplos e a lista de todos os campos.

### 3. `terraform init`

```bash
terraform init
```

```
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 6.0"...
- Installing hashicorp/aws v6.74.0...
- Installed hashicorp/aws v6.74.0 (signed by HashiCorp)
Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above.
...
Terraform has been successfully initialized!
```

O `init` baixou o provider para a pasta `.terraform/` (que o `.gitignore` ignora) e criou o **`.terraform.lock.hcl`**, que trava a versão exata do provider. Esse arquivo **vai** para o Git, para todo mundo usar a mesma versão.

### 4. `terraform plan`

```bash
terraform plan
```

```
Terraform will perform the following actions:

  # aws_s3_bucket.meu_bucket will be created
  + resource "aws_s3_bucket" "meu_bucket" {
      + arn                         = (known after apply)
      + bucket                      = (known after apply)
      + bucket_prefix               = "bruno-tf-"
      + force_destroy               = true
      + id                          = (known after apply)
      + region                      = "eu-west-1"
      + tags_all                    = {
          + "gerenciado" = "terraform"
          + "projeto"    = "estudos-terraform"
        }
      ...
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

Como ler:

- O `+` verde significa **criar**.
- `(known after apply)`: o valor só vai existir depois que a AWS criar o recurso. O nome final do bucket, por exemplo.
- **A última linha é a mais importante:** `1 to add, 0 to change, 0 to destroy`.

O `plan` **não muda nada** na AWS. Pode rodar quantas vezes quiser.

### 5. `terraform apply`

```bash
terraform apply
```

O Terraform mostra o plano de novo e pergunta:

```
Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value:
```

Digite `yes` e aperte ++enter++.

```
aws_s3_bucket.meu_bucket: Creating...
aws_s3_bucket.meu_bucket: Creation complete after 2s [id=bruno-tf-20261130140211234500000001]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

Confira que o bucket existe:

```bash
aws s3 ls | grep bruno-tf
```

Abra o bucket no console e veja a aba **Properties** → **Tags**: as tags do `default_tags` estão lá.

### 6. Altere o código

Adicione uma tag só para este bucket no `main.tf`:

```hcl title="01-primeiro-bucket/main.tf" hl_lines="5-7"
resource "aws_s3_bucket" "meu_bucket" {
  bucket_prefix = "bruno-tf-"
  force_destroy = true

  tags = {
    Name = "meu-primeiro-bucket"
  }
}
```

```bash
terraform plan
```

```
  # aws_s3_bucket.meu_bucket will be updated in-place
  ~ resource "aws_s3_bucket" "meu_bucket" {
        id       = "bruno-tf-20261130140211234500000001"
      ~ tags     = {
          + "Name" = "meu-primeiro-bucket"
        }
      ~ tags_all = {
          + "Name"       = "meu-primeiro-bucket"
            # (2 unchanged elements hidden)
        }
        # (12 unchanged attributes hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

O `~` amarelo significa **alterar no lugar**: o bucket continua o mesmo, só a tag muda. Aplique:

```bash
terraform apply
```

!!! warning "Cuidado com `must be replaced`"
    Algumas mudanças não podem ser feitas no lugar: o Terraform precisa **apagar e recriar** o recurso. O plan mostra `-/+` e a frase `must be replaced`. Num bucket com arquivos ou num servidor em uso, isso significa perder dados. Sempre leia o plan.

### 7. `terraform destroy`

```bash
terraform destroy
```

Ele mostra tudo o que vai apagar (`-` vermelho) e pede `yes`:

```
Destroy complete! Resources: 1 destroyed.
```

Confira: `aws s3 ls | grep bruno-tf` não deve mostrar nada.

### 8. Salve no Git

```bash
cd ~/projetos/estudos-terraform
git status
```

Confira a lista: devem aparecer só `01-primeiro-bucket/providers.tf`, `main.tf` e `.terraform.lock.hcl`. **Nenhum `.tfstate`** (o `.gitignore` está cuidando disso).

```bash
git add .
git commit -m "Adiciona primeiro bucket S3 com Terraform"
git push -u origin primeiro-bucket
```

Abra o Pull Request no GitHub, olhe a aba **Files changed** e faça o merge. Depois:

```bash
git switch main && git pull
git branch -d primeiro-bucket
```

Daqui para frente, **cada página desta etapa termina com uma branch e um PR**. É assim que se trabalha com Terraform em times.

## Erros comuns

??? failure "`No valid credential sources found` ou `failed to refresh cached credentials ... SSO`"
    A sessão do SSO expirou ou o `AWS_PROFILE` não está definido. Rode `aws sts get-caller-identity`; se falhar, `aws sso login`.

??? failure "`Error: Inconsistent dependency lock file` ou `Required plugins are not installed`"
    Você mudou a versão do provider ou ainda não rodou o init nesta pasta. Rode `terraform init` (ou `terraform init -upgrade`, se mudou a versão).

??? failure "`Error: Unsupported argument` ou `An argument named \"...\" is not expected here`"
    Um campo foi digitado errado ou está no bloco errado. Confira na documentação do recurso. A extensão do VS Code sublinha esses erros em vermelho.

??? failure "`AccessDenied ... explicit deny in a service control policy`"
    Regra da landing zone. Confira a região e se a landing zone exige alguma tag; coloque as tags exigidas no `default_tags`.

??? failure "`Error: No configuration files`"
    Você está na pasta errada. Rode `pwd`: você precisa estar dentro de `01-primeiro-bucket`.

## Exercício

1. Crie o bucket de novo com `terraform apply`.
2. Mude o `bucket_prefix` para `bruno-teste-` e rode `terraform plan`. O que o Terraform quer fazer? Por quê?
3. Desfaça a mudança (volte para `bruno-tf-`) e rode `terraform destroy`.

??? success "Ver a solução"
    O plan mostra `-/+` e `forces replacement` no `bucket_prefix`, com `1 to add, 0 to change, 1 to destroy`.
    O nome de um bucket não pode ser alterado na AWS. Para "mudar" o nome, o Terraform precisa apagar o bucket antigo e criar outro. Por isso é tão importante ler o plan: com dados dentro, você perderia tudo.

## Resumo

- `resource "tipo" "nome"`: o tipo vem do provider, o nome é só seu.
- `init` → `plan` → `apply` → `destroy`. **Sempre leia o plan.**
- `+` cria, `~` altera, `-` apaga, `-/+` apaga e recria.
- `.terraform.lock.hcl` vai para o Git; `.tfstate` **nunca**.

**Próximo passo:** [Variáveis e outputs](variaveis-e-outputs.md)
