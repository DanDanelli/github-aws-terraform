# Validação automática no Pull Request

!!! abstract "Nesta página"
    - O que é o GitHub Actions
    - Criar um workflow que confere o código Terraform a cada PR
    - Ver o check falhar, corrigir e ver passar
    - Deixar o Dependabot avisar sobre versões novas
    - Tempo estimado: 40 minutos
    - Pré-requisito: etapa de [Terraform](../03-terraform/index.md) completa, com as pastas `01`, `02` e `03` no `estudos-terraform`

## O que é

O **GitHub Actions** roda comandos numa máquina temporária do GitHub sempre que algo acontece no repositório, como um push ou um Pull Request. O resultado aparece no PR como um **check**: ✅ passou ou ❌ falhou.

Isso tem nome: **CI** (*Continuous Integration*, integração contínua). Toda mudança é conferida automaticamente antes de entrar na `main`.

| Termo | O que é |
|---|---|
| **Workflow** | Um arquivo `.yml` em `.github/workflows/` que diz **quando** rodar e **o quê** |
| **Job** | Um conjunto de passos que roda numa máquina |
| **Step** | Um passo: um comando (`run`) ou uma action pronta (`uses`) |
| **Action** | Um passo pronto, feito por alguém (ex.: "instalar o Terraform") |
| **Matrix** | Roda o mesmo job várias vezes, uma para cada valor (aqui, uma para cada pasta) |

!!! info "Você já viu um workflow funcionando"
    Este wiki é publicado por um workflow do GitHub Actions: a cada push na `main`, o GitHub gera o site e publica. É a mesma ideia.

## Mão na massa

### 1. Crie a branch

```bash
cd ~/projetos/estudos-terraform
git switch main && git pull
git switch -c ci-terraform
mkdir -p .github/workflows
```

### 2. Configure o tflint

O **tflint** procura problemas que o `terraform validate` não pega: variáveis declaradas e nunca usadas, tipos de instância que não existem, versões de provider sem restrição...

Crie o **`.tflint.hcl`** na **raiz** do repositório:

```hcl title=".tflint.hcl"
plugin "terraform" {
  enabled = true
  preset  = "recommended"
}

plugin "aws" {
  enabled = true
  version = "0.50.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}
```

- **`terraform` com `recommended`**: as regras de boas práticas mais comuns.
- **`aws`**: regras específicas da AWS, como "esse tipo de instância existe?".

### 3. Crie o workflow

Crie o **`.github/workflows/terraform.yml`**:

```yaml title=".github/workflows/terraform.yml"
name: Terraform

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  validar:
    name: Validar ${{ matrix.pasta }}
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        pasta:
          - 01-primeiro-bucket
          - 02-vpc-ec2
          - 03-modulos
    defaults:
      run:
        working-directory: ${{ matrix.pasta }}

    steps:
      - name: Baixar o código
        uses: actions/checkout@v7

      - name: Instalar o Terraform
        uses: hashicorp/setup-terraform@v4

      - name: Instalar o TFLint
        uses: terraform-linters/setup-tflint@v6

      - name: Formatação (terraform fmt)
        run: terraform fmt -check -recursive -diff

      - name: Preparar (terraform init sem backend)
        run: terraform init -backend=false -input=false

      - name: Validar (terraform validate)
        run: terraform validate -no-color

      - name: Boas práticas (tflint)
        env:
          GITHUB_TOKEN: ${{ github.token }}
        run: |
          tflint --init --config "$GITHUB_WORKSPACE/.tflint.hcl"
          tflint --config "$GITHUB_WORKSPACE/.tflint.hcl" --format compact
```

Lendo de cima para baixo:

- **`on`**: roda em todo Pull Request e em todo push na `main`.
- **`permissions: contents: read`**: o workflow só pode **ler** o repositório. Sempre dê a menor permissão possível.
- **`matrix.pasta`**: o job roda três vezes em paralelo, uma por pasta. Cada uma aparece como um check separado no PR.
- **`terraform fmt -check`**: falha se algum arquivo não estiver formatado. O `-diff` mostra o que está fora do padrão.
- **`terraform init -backend=false`**: baixa o provider e os módulos, mas **não** conecta no backend S3. Por isso o workflow **não precisa de nenhuma credencial da AWS**.
- **`terraform validate`**: confere se o código faz sentido (campos certos, referências que existem).
- **`tflint`**: as regras do `.tflint.hcl`. O `GITHUB_TOKEN` é usado só para baixar o plugin da AWS.

!!! warning "Criou uma pasta nova?"
    Adicione o nome dela na lista `pasta:` da matrix. Senão, ela não é conferida.

### 4. Envie e abra o PR

```bash
git add .tflint.hcl .github/workflows/terraform.yml
git commit -m "Adiciona validação automática do Terraform"
git push -u origin ci-terraform
```

Abra o Pull Request no GitHub. Logo abaixo da descrição aparece a seção de **checks**, com três itens rodando (bolinha amarela):

```
🟡 Terraform / Validar 01-primeiro-bucket
🟡 Terraform / Validar 02-vpc-ec2
🟡 Terraform / Validar 03-modulos
```

Em um ou dois minutos, eles devem ficar verdes ✅. Clique em **Details** em qualquer um para ver o log de cada passo.

!!! tip "A aba Actions"
    Todas as execuções ficam na aba **Actions** do repositório, com o histórico e os logs completos.

### 5. Faça o check falhar de propósito

Ainda na branch `ci-terraform`, abra o `01-primeiro-bucket/main.tf` e **bagunce a formatação**, por exemplo tirando o alinhamento:

```hcl
resource "aws_s3_bucket" "meu_bucket" {
  bucket_prefix="${var.prefixo}-tf-"
      force_destroy = true
}
```

Desligue o **Format On Save** do VS Code antes de salvar (senão ele arruma sozinho). Depois:

```bash
git commit -am "Teste: formatação errada"
git push
```

No PR, o check `Validar 01-primeiro-bucket` fica vermelho ❌. Clique em **Details** → passo **Formatação (terraform fmt)**: o `-diff` mostra exatamente o que está errado.

Agora corrija:

```bash
cd 01-primeiro-bucket
terraform fmt
cd ..
git commit -am "Corrige formatação"
git push
```

O check volta a ficar verde ✅. **É assim que o CI protege a `main`**: ninguém precisa lembrar de conferir, o GitHub confere sempre.

!!! tip "Rode antes de enviar"
    Os mesmos comandos funcionam na sua máquina: `terraform fmt -recursive` (arruma) e `terraform validate` (confere). Rodar antes do push evita check vermelho.

### 6. Deixe o Dependabot avisar sobre versões novas

O **Dependabot** é um robô do GitHub que abre Pull Requests quando sai versão nova de algo que você usa. Com o CI, cada PR dele já chega conferido.

Crie o **`.github/dependabot.yml`**:

```yaml title=".github/dependabot.yml"
version: 2
updates:
  - package-ecosystem: "terraform"
    directories:
      - "/01-primeiro-bucket"
      - "/02-vpc-ec2"
      - "/03-modulos"
    schedule:
      interval: "monthly"

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "monthly"
```

- **`terraform`**: confere as versões de providers e módulos em cada pasta.
- **`github-actions`**: confere as versões das actions do workflow (`checkout`, `setup-terraform`...).

```bash
git add .github/dependabot.yml
git commit -m "Adiciona Dependabot"
git push
```

!!! info "O Dependabot não abriu nenhum PR?"
    Normal. Ele só começa a funcionar depois que o arquivo chega na `main` (passo 7), e só abre PR quando existe versão nova. Para conferir que ele rodou, veja a aba **Actions**: aparecem execuções com nomes como `terraform in /01-primeiro-bucket...` e `github_actions in /.`.

### 7. Faça o merge

Com os checks verdes, faça o merge do PR e volte para a `main`:

```bash
git switch main && git pull
git branch -d ci-terraform
```

!!! info "Dá para bloquear o merge com check vermelho?"
    Sim, com **regras de proteção de branch** (Settings → Rules → Rulesets), exigindo que os checks passem antes do merge. Em repositórios **privados**, isso precisa do plano pago do GitHub. Por enquanto, a regra é sua: **não faça merge com check vermelho**.

## Erros comuns

??? failure "Os checks não aparecem no PR"
    Confira o caminho do arquivo: precisa ser exatamente `.github/workflows/terraform.yml` (com o ponto no começo de `.github`). Veja também a aba **Actions**: se o YAML tiver erro, ela mostra a mensagem.

??? failure "`Invalid workflow file` na aba Actions"
    Erro de indentação no YAML. No YAML, os espaços importam: use 2 espaços por nível e **nunca** tab. A mensagem diz a linha do problema.

??? failure "O passo `terraform fmt` falha"
    Algum arquivo não está formatado. Rode `terraform fmt -recursive` na pasta, faça o commit e o push.

??? failure "O tflint acusa `variable \"x\" is declared but not used`"
    Uma variável foi declarada no `variables.tf` e não é usada em nenhum lugar. Use a variável ou apague a declaração.

??? failure "O tflint falha no `--init` com erro de download ou de `rate limit`"
    Confira se o passo tem o `env: GITHUB_TOKEN: ${{ github.token }}`. Sem ele, o GitHub limita os downloads do plugin.

??? failure "O check de uma pasta nova não aparece"
    Faltou adicionar a pasta na lista `pasta:` da matrix.

## Exercício

Faça o tflint encontrar um erro: em `02-vpc-ec2/servidor.tf`, troque o `instance_type` para `t3.minusculo` e abra um PR. Qual passo falha, e o que ele diz?

??? success "Ver a solução"
    O `terraform validate` **passa**: para o Terraform, `instance_type` é só um texto. Quem falha é o **tflint**, com a regra `aws_instance_invalid_type`, dizendo que `t3.minusculo` não é um tipo de instância válido.

    É exatamente esse tipo de erro que o tflint existe para pegar: sem ele, você só descobriria no `apply`. Volte para `t3.small`, confira que o check fica verde e feche o PR sem merge (ou faça o merge da correção).

## Resumo

- GitHub Actions roda comandos a cada push ou PR; o resultado vira um check no PR.
- `fmt`, `validate` e `tflint` conferem o código **sem nenhuma credencial da AWS**.
- Permissão mínima no workflow: `contents: read`.
- Dependabot abre PRs de atualização, e o CI confere cada um.

**Próximo passo:** [O fluxo completo (e o projeto final)](fluxo-completo.md)
