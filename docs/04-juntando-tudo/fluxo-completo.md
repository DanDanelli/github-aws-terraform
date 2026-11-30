# O fluxo completo (e o projeto final)

!!! abstract "Nesta página"
    - O fluxo de trabalho de ponta a ponta: da branch ao `apply`
    - Anexar o `terraform plan` ao Pull Request
    - Por que nada que é do Terraform se muda pelo console
    - O projeto final, juntando tudo o que você aprendeu
    - Tempo estimado: 1h30
    - Pré-requisito: [Validação automática no Pull Request](validacao-no-pr.md)

## O fluxo

```mermaid
flowchart TB
    A["1. git switch -c minha-mudanca"] --> B["2. Escreve o código .tf"]
    B --> C["3. terraform fmt + validate<br/>(na sua máquina)"]
    C --> D["4. terraform plan<br/>(com o seu SSO)"]
    D --> E["5. push + Pull Request<br/>com o plan anexado"]
    E --> F{"6. CI verde<br/>e revisão ok?"}
    F -- "não" --> B
    F -- "sim" --> G["7. merge na main"]
    G --> H["8. git switch main && git pull<br/>terraform plan + apply"]
```

A regra que amarra tudo: **o que está na `main` é o que existe na AWS.** Você só roda `apply` a partir da `main` atualizada, depois do merge.

## Mão na massa: o fluxo, passo a passo

Vamos praticar com uma mudança pequena: adicionar uma tag ao bucket do `01-primeiro-bucket`.

### 1. Parta da `main` e crie os recursos atuais

```bash
cd ~/projetos/estudos-terraform
git switch main && git pull
cd 01-primeiro-bucket
aws sso login          # se a sessão tiver expirado
terraform apply
```

### 2. Crie a branch e faça a mudança

```bash
git switch -c tag-ambiente
```

No `main.tf`, adicione uma tag ao bucket:

```hcl title="01-primeiro-bucket/main.tf" hl_lines="5-7"
resource "aws_s3_bucket" "meu_bucket" {
  bucket_prefix = "${var.prefixo}-tf-"
  force_destroy = true

  tags = {
    ambiente = "estudos"
  }
}
```

### 3. Confira na sua máquina

```bash
terraform fmt -recursive
terraform validate
```

### 4. Rode o plan

```bash
terraform plan -no-color > plano.txt
cat plano.txt
```

O plan deve mostrar `0 to add, 1 to change, 0 to destroy`. O `> plano.txt` salva o resultado num arquivo para você anexar ao PR.

!!! warning "Não faça commit do `plano.txt`"
    Ele é só para colar no PR. Apague depois (passo 6) ou adicione `plano.txt` ao `.gitignore`.

### 5. Envie e abra o PR com o plan

```bash
cd ..
git add 01-primeiro-bucket/main.tf
git commit -m "Adiciona tag de ambiente ao bucket"
git push -u origin tag-ambiente
```

Abra o PR e, na descrição, explique **o que** muda e **por quê**. Depois cole o plan dentro de um bloco recolhível. Copie este modelo:

````markdown
Adiciona a tag `ambiente = estudos` ao bucket, para identificar recursos de estudo.

<details>
<summary>terraform plan (01-primeiro-bucket)</summary>

```
cole aqui o conteúdo do plano.txt
```

</details>
````

!!! tip "Pelo terminal, com o `gh`"
    O GitHub CLI consegue comentar o plan no PR direto do terminal:

    ```bash
    cd 01-primeiro-bucket
    {
      echo "<details><summary>terraform plan (01-primeiro-bucket)</summary>"
      echo
      echo '```'
      cat plano.txt
      echo '```'
      echo "</details>"
    } > comentario.md
    gh pr comment --body-file comentario.md
    rm comentario.md
    ```

!!! danger "Confira o plan antes de colar"
    O plan pode mostrar dados da conta (IDs, ARNs, nomes). O seu repositório é **privado**, então tudo bem, mas **nunca** cole plan em repositório público nem em lugar aberto. Se algum dia aparecer senha ou chave no plan, não cole: marque a variável com `sensitive = true`.

### 6. Revisão e merge

1. Espere os checks do CI ficarem verdes ✅.
2. Releia o seu PR como se fosse de outra pessoa: o plan bate com a descrição? Tem algum `destroy` inesperado?
3. Se puder, peça para alguém revisar (por exemplo, quem te passou este wiki).
4. Faça o merge.

### 7. Aplique a partir da `main`

```bash
git switch main && git pull
git branch -d tag-ambiente
cd 01-primeiro-bucket
rm -f plano.txt
terraform plan      # deve mostrar a mesma mudança do PR
terraform apply
```

!!! info "Por que rodar o plan de novo?"
    Entre o PR e o merge, outra mudança pode ter entrado na `main`, ou alguém pode ter mexido na AWS. O plan da `main` é o que vale. Se ele for diferente do que estava no PR, **pare e entenda**.

## O que é do Terraform não se muda pelo console

Se alguém muda pelo console um recurso que o Terraform gerencia, o código e a realidade ficam diferentes. Isso se chama **drift** (desvio). Veja acontecer:

1. No console, abra o bucket do `01-primeiro-bucket` → **Properties** → **Tags** → **Edit** e mude `ambiente` para `teste`.
2. Rode `terraform plan`:

    ```
      # aws_s3_bucket.meu_bucket will be updated in-place
      ~ resource "aws_s3_bucket" "meu_bucket" {
          ~ tags     = {
              ~ "ambiente" = "teste" -> "estudos"
            }
    ```

O Terraform quer **desfazer** a mudança feita no console, porque o código diz `estudos`. Se alguém aplicar sem ler, a mudança manual some.

!!! danger "Regra de ouro"
    Recurso criado pelo Terraform só muda pelo Terraform: código → PR → merge → `apply`. Se precisar de uma correção urgente pelo console, leve a mesma mudança para o código logo em seguida.

Rode `terraform apply` para voltar a tag para `estudos` e, no fim, `terraform destroy`.

## Projeto final

Hora de juntar tudo, sozinho. Use o fluxo completo desta página do começo ao fim.

### O desafio

Na pasta **`04-projeto-final`**, crie com Terraform:

- [ ] Uma **VPC** com subnet pública, internet gateway e tabela de rotas (pode partir do `02-vpc-ec2`)
- [ ] Um **bucket** criado com o seu módulo `bucket-seguro` (sem copiar o módulo: use `source = "../03-modulos/modules/bucket-seguro"`)
- [ ] Um arquivo **`index.html`** dentro do bucket, criado pelo Terraform
- [ ] Um **servidor EC2** sem nenhuma porta de entrada, acessível pelo Session Manager
- [ ] O servidor, ao ligar, **baixa o `index.html` do bucket** e serve com o nginx
- [ ] O servidor só tem permissão para **ler** esse arquivo, e nada mais no S3
- [ ] Outputs com o ID do servidor e o nome do bucket
- [ ] A pasta adicionada à matrix do CI e o state com a sua própria `key`

**Como saber que deu certo:** no Session Manager, `curl localhost` mostra a página que veio do S3.

### Dicas

??? tip "Dica 1: criar o arquivo no S3"
    Procure o recurso `aws_s3_object` na documentação do provider. Os campos `content` e `content_type` resolvem.

??? tip "Dica 2: a permissão do servidor"
    O servidor já tem uma IAM role (do `02-vpc-ec2`). Adicione a ela uma política com o recurso `aws_iam_role_policy`, permitindo só a ação `s3:GetObject` no ARN do bucket seguido de `/*`.

??? tip "Dica 3: baixar o arquivo ao ligar"
    O Amazon Linux 2023 já vem com o AWS CLI. No `user_data`, um `aws s3 cp` resolve. Para usar o nome do bucket dentro do script, use `${module.bucket_site.nome}`.

??? tip "Dica 4: a ordem das coisas"
    O servidor precisa ligar **depois** que o arquivo e a permissão existirem. O Terraform não tem como saber disso sozinho: veja o argumento `depends_on`.

### Solução

Tente sozinho antes de abrir!

??? success "Ver a solução"
    Copie a base do exercício anterior:

    ```bash
    cd ~/projetos/estudos-terraform
    git switch main && git pull
    git switch -c projeto-final
    mkdir 04-projeto-final
    cp 02-vpc-ec2/{providers.tf,variables.tf,terraform.tfvars,backend.tf,rede.tf,servidor.tf} 04-projeto-final/
    cd 04-projeto-final
    ```

    No `backend.tf`, troque a `key` para `04-projeto-final/terraform.tfstate`.

    Crie o **`site.tf`**:

    ```hcl title="04-projeto-final/site.tf"
    module "bucket_site" {
      source = "../03-modulos/modules/bucket-seguro"

      nome = "${var.prefixo}-site"
    }

    resource "aws_s3_object" "index" {
      bucket       = module.bucket_site.nome
      key          = "index.html"
      content      = "<h1>Ola! Esta pagina veio do S3.</h1>"
      content_type = "text/html"
    }

    # Permissão mínima: o servidor só pode LER os arquivos deste bucket
    resource "aws_iam_role_policy" "ler_site" {
      name = "ler-bucket-site"
      role = aws_iam_role.servidor.id

      policy = jsonencode({
        Version = "2012-10-17"
        Statement = [{
          Effect   = "Allow"
          Action   = "s3:GetObject"
          Resource = "${module.bucket_site.arn}/*"
        }]
      })
    }
    ```

    No **`servidor.tf`**, troque o `user_data` do `aws_instance`:

    ```hcl title="04-projeto-final/servidor.tf (trecho do aws_instance)"
      user_data                   = <<-EOT
        #!/bin/bash
        dnf install -y nginx
        aws s3 cp s3://${module.bucket_site.nome}/index.html /usr/share/nginx/html/index.html --region ${var.regiao}
        systemctl enable --now nginx
      EOT
      user_data_replace_on_change = true

      # O arquivo e a permissão precisam existir antes de o servidor ligar
      depends_on = [aws_s3_object.index, aws_iam_role_policy.ler_site]
    ```

    Troque o **`outputs.tf`**:

    ```hcl title="04-projeto-final/outputs.tf"
    output "id_do_servidor" {
      description = "ID da instância EC2"
      value       = aws_instance.servidor.id
    }

    output "bucket_do_site" {
      description = "Bucket de onde o servidor baixa a página"
      value       = module.bucket_site.nome
    }
    ```

    No **`.github/workflows/terraform.yml`**, adicione `- 04-projeto-final` à lista `pasta:` (e ao `dependabot.yml`, se quiser).

    Depois, o fluxo completo:

    ```bash
    terraform fmt -recursive
    terraform init
    terraform validate
    terraform plan -no-color > plano.txt     # Plan: 16 to add
    ```

    Envie, abra o PR com o plan, espere o CI, faça o merge, volte para a `main`, `terraform apply`, espere uns 3 minutos e confira com `curl localhost` no Session Manager.

    **Não esqueça:** `terraform destroy` no final.

## Fim do curso: limpeza geral

Quando terminar de estudar:

1. Em **cada** pasta (`01`, `02`, `03`, `04`), rode `terraform destroy` e confira que `terraform state list` está vazio.
2. Só depois, apague o bucket do state. Como ele tem versionamento, guarda todas as versões antigas do state, e o `aws s3 rb --force` **não** consegue apagar essas versões. Por isso, esvazie pelo console primeiro:
    1. No console, abra o S3 → o bucket `bruno-tfstate-...` → **Empty**.
    2. Digite `permanently delete` para confirmar. Isso apaga também as versões antigas.
    3. Volte para a lista de buckets, selecione o bucket → **Delete** e confirme com o nome dele.

3. Confira no console (S3, EC2, VPC, IAM → Roles) que não sobrou nada com o seu prefixo.

## Resumo

- Fluxo: branch → código → `fmt`/`validate` → `plan` → PR com o plan → CI + revisão → merge → `apply` a partir da `main`.
- O que está na `main` é o que existe na AWS.
- Recurso do Terraform só muda pelo Terraform. Mudança pelo console vira **drift**.
- Credenciais da AWS ficam com você, pelo SSO. O GitHub só confere o código.

🎉 **Parabéns, você terminou o curso!** Você sabe versionar código com Git e GitHub, trabalhar numa conta AWS de forma segura, criar infraestrutura com Terraform e seguir o fluxo de trabalho de um time de infraestrutura.
