# State: o caderno do Terraform

!!! abstract "Nesta página"
    - O que é o state e por que ele é tão importante
    - Comandos para consultar o state
    - Guardar o state no S3 (backend remoto), com trava contra uso simultâneo
    - Tempo estimado: 40 minutos
    - Pré-requisito: [Variáveis e outputs](variaveis-e-outputs.md)

## O que é

Quando você roda `apply`, o Terraform anota num arquivo **tudo o que criou**: o tipo, o nome interno, o ID real na AWS e todos os atributos. Esse arquivo é o **state** (`terraform.tfstate`).

É assim que ele sabe que `aws_s3_bucket.meu_bucket` no seu código é o bucket `bruno-tf-2026...` na AWS. Sem o state, o Terraform não sabe o que já existe e tentaria criar tudo de novo.

```mermaid
flowchart LR
    C["Código (.tf)<br/>o que você QUER"] --> T{"terraform plan<br/>compara os três"}
    S["State<br/>o que ele CRIOU"] --> T
    A["AWS<br/>o que EXISTE"] --> T
    T --> P["+ criar<br/>~ alterar<br/>- apagar"]
```

## Por que guardar o state no S3

Até agora o state ficou na sua pasta (`terraform.tfstate`). Isso tem problemas:

- Se você perder o computador, o Terraform "esquece" tudo o que criou.
- Se outra pessoa (ou o GitHub Actions, na próxima etapa) rodar o mesmo código, ela não tem o seu state.
- O state pode conter **dados sensíveis** e não pode ir para o Git.

A solução é um **backend remoto**: o state fica num bucket S3 com versionamento (dá para voltar a uma versão antiga) e com uma **trava** (*lock*) que impede duas pessoas de rodar `apply` ao mesmo tempo.

!!! danger "Regras do state"
    - **Nunca** coloque o state no Git.
    - **Nunca** edite o arquivo de state na mão.
    - **Nunca** apague o bucket do state enquanto existirem recursos criados com ele.

## Mão na massa

### 1. Veja o que tem no state hoje

Na pasta `01-primeiro-bucket`, crie os recursos de novo:

```bash
cd ~/projetos/estudos-terraform/01-primeiro-bucket
terraform apply
```

Liste o que o Terraform está gerenciando:

```bash
terraform state list
```

```
aws_s3_bucket.meu_bucket
aws_s3_bucket_versioning.meu_bucket
```

Veja todos os detalhes de um recurso:

```bash
terraform state show aws_s3_bucket.meu_bucket
```

Abra o arquivo `terraform.tfstate` no VS Code só para olhar (**não edite**): é um JSON com tudo isso.

### 2. Crie o bucket do state

O bucket do state é criado **uma vez**, pelo AWS CLI, e serve para todos os exercícios. Ele não é criado pelo Terraform porque o Terraform precisa dele **antes** de começar.

O nome inclui o número da sua conta, para ser único no mundo:

```bash
CONTA=$(aws sts get-caller-identity --query Account --output text)
BUCKET_STATE="bruno-tfstate-$CONTA"
echo $BUCKET_STATE
```

```
bruno-tfstate-123456789012
```

Anote esse nome. Agora crie o bucket e ligue o versionamento:

```bash
aws s3api create-bucket \
  --bucket "$BUCKET_STATE" \
  --region eu-west-1 \
  --create-bucket-configuration LocationConstraint=eu-west-1

aws s3api put-bucket-versioning \
  --bucket "$BUCKET_STATE" \
  --versioning-configuration Status=Enabled
```

!!! info "Este bucket fica"
    Diferente dos exercícios, o bucket do state **não** é apagado no fim do dia. Ele guarda o state de todos os exercícios, custa centavos e só deve ser removido no fim do curso, depois de um `terraform destroy` em todas as pastas.

### 3. Configure o backend

Crie o **`backend.tf`** na pasta `01-primeiro-bucket`, trocando o nome do bucket pelo seu:

```hcl title="01-primeiro-bucket/backend.tf"
terraform {
  backend "s3" {
    bucket       = "bruno-tfstate-123456789012"
    key          = "01-primeiro-bucket/terraform.tfstate"
    region       = "eu-west-1"
    use_lockfile = true
  }
}
```

- **`bucket`**: o bucket que você acabou de criar.
- **`key`**: o caminho do arquivo dentro do bucket. **Cada pasta do repositório precisa de uma `key` diferente**, senão um exercício sobrescreve o state do outro.
- **`use_lockfile`**: cria uma trava no próprio S3 enquanto alguém está rodando `plan` ou `apply`.

!!! tip "Backend não aceita variáveis"
    Dentro do bloco `backend`, não dá para usar `var.alguma_coisa`. Os valores precisam estar escritos direto. Por isso você coloca o nome real do bucket aqui.

### 4. Migre o state local para o S3

```bash
terraform init -migrate-state
```

```
Initializing the backend...
Do you want to copy existing state to the new backend?
  Pre-existing state was found while migrating the previous "local" backend to the
  newly configured "s3" backend. No existing state was found in the newly
  configured "s3" backend. Do you want to copy this state to the new "s3"
  backend? Enter "yes" to copy and "no" to start with an empty state.

  Enter a value:
```

Digite `yes`.

Confira que o state está no S3:

```bash
aws s3 ls s3://$BUCKET_STATE --recursive
```

```
2026-11-30 16:20:41       3527 01-primeiro-bucket/terraform.tfstate
```

E que o Terraform continua sabendo de tudo:

```bash
terraform plan
```

```
No changes. Your infrastructure matches the configuration.
```

Agora apague os arquivos de state locais, que não são mais usados:

```bash
rm -f terraform.tfstate terraform.tfstate.backup
terraform plan     # continua "No changes": o state vem do S3
```

### 5. Veja a trava funcionando

Abra **dois terminais** na pasta `01-primeiro-bucket`. No primeiro, rode `terraform apply` e **não responda** à pergunta. No segundo, rode `terraform plan`:

```
Error: Error acquiring the state lock
...
Lock Info:
  Path:      bruno-tfstate-123456789012/01-primeiro-bucket/terraform.tfstate
  Operation: OperationTypeApply
  Who:       bruno@MacBook-do-Bruno
```

O segundo terminal foi bloqueado porque o primeiro está usando o state. Responda `no` no primeiro terminal e o segundo volta a funcionar.

### 6. Destrua e salve no Git

```bash
terraform destroy
cd ..
git switch -c backend-s3
git add .
git commit -m "Guarda o state no S3 com trava"
git push -u origin backend-s3
```

Abra o PR, faça o merge e volte para a `main`.

## Erros comuns

??? failure "`Error: Backend configuration changed` / `Backend initialization required`"
    Você criou ou mudou o `backend.tf`. Rode `terraform init` (ou `terraform init -migrate-state` se já existia um state).

??? failure "`Error acquiring the state lock`"
    Outra execução está usando o state: outro terminal, o GitHub Actions ou uma execução que travou. Espere terminar. Se tiver **certeza** de que nada está rodando (por exemplo, o terminal fechou no meio de um apply), use o `ID` mostrado no erro:

    ```bash
    terraform force-unlock ID-DA-TRAVA
    ```

??? failure "`NoSuchBucket` ao rodar `terraform init`"
    O nome do bucket no `backend.tf` está errado ou o bucket não existe. Confira com `aws s3 ls | grep tfstate`.

??? failure "`IllegalLocationConstraintException` ao criar o bucket"
    Faltou o `--create-bucket-configuration LocationConstraint=eu-west-1`. Fora da região `us-east-1`, esse parâmetro é obrigatório.

## Exercício

Sem rodar `apply`, responda usando só comandos de leitura:

1. Quantos recursos o state da pasta `01-primeiro-bucket` tem agora (depois do destroy)?
2. Quantas versões do arquivo de state existem no S3?

??? success "Ver a solução"
    ```bash
    terraform state list          # vazio: o destroy removeu tudo do state
    BUCKET_STATE="bruno-tfstate-$(aws sts get-caller-identity --query Account --output text)"
    aws s3api list-object-versions \
      --bucket "$BUCKET_STATE" \
      --prefix 01-primeiro-bucket/ \
      --query "length(Versions)"
    ```

    Cada `apply` e `destroy` gerou uma versão nova do state. Por isso o versionamento é tão útil: se o state for corrompido, dá para voltar a uma versão anterior.

## Resumo

- O state liga o seu código aos recursos reais na AWS.
- Backend S3: state fora do computador, com versionamento e trava (`use_lockfile`).
- Uma `key` diferente para cada pasta.
- Nunca no Git, nunca editado na mão.

**Próximo passo:** [Rede e servidor do zero (VPC e EC2)](vpc-e-ec2.md)
