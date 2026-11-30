# Instalar e preparar o repositório

!!! abstract "Nesta página"
    - Instalar o Terraform e a extensão do VS Code
    - Criar no GitHub o repositório onde vai ficar todo o seu código Terraform
    - Tempo estimado: 20 minutos
    - Pré-requisito: [AWS CLI com SSO](../02-aws/aws-cli.md) funcionando

## Mão na massa

### 1. Instale o Terraform

=== "Windows"

    Abra o **PowerShell** (não o Git Bash) e rode:

    ```powershell
    winget install --id Hashicorp.Terraform -e
    ```

    Depois feche **todos** os terminais e abra o Git Bash de novo.

=== "Mac"

    ```bash
    brew tap hashicorp/tap
    brew install hashicorp/tap/terraform
    ```

Confira:

```bash
terraform -version
```

```
Terraform v1.17.2
on darwin_arm64
```

Qualquer versão **1.10 ou maior** serve para este curso.

### 2. Instale a extensão do VS Code

1. No VS Code, abra a aba **Extensions** (++ctrl+shift+x++ no Windows, ++cmd+shift+x++ no Mac).
2. Busque **HashiCorp Terraform** (do publicador **HashiCorp**) → **Install**.

Ela colore o código, completa nomes de recursos e mostra erros enquanto você digita.

!!! tip "Formatação automática"
    Abra as configurações do VS Code (++ctrl+comma++ ou ++cmd+comma++), busque **Format On Save** e marque. Assim todo arquivo `.tf` é formatado ao salvar.

### 3. Crie o repositório `estudos-terraform`

Todo o código desta etapa vai para um repositório só seu, com uma pasta por exercício.

1. No GitHub: **+** → **New repository**.
2. Preencha:

    | Campo | O que colocar |
    |---|---|
    | **Repository name** | `estudos-terraform` |
    | **Public / Private** | **Private** (é código da sua conta da empresa) |
    | **Add a README file** | Marque |
    | **Add .gitignore** | Escolha o template **Terraform** |

3. **Create repository**.

Clone para o computador e abra no VS Code:

```bash
cd ~/projetos
git clone https://github.com/seu-usuario/estudos-terraform.git
cd estudos-terraform
code .
```

### 4. Entenda o `.gitignore` do Terraform

Abra o `.gitignore` que o GitHub criou. As linhas mais importantes:

```gitignore
# Pasta onde o Terraform baixa os providers (pesada, é recriada pelo init)
**/.terraform/*

# Arquivos de state: podem conter dados sensíveis e NUNCA vão para o Git
*.tfstate
*.tfstate.*

# Arquivos de variáveis: costumam ter valores sensíveis
*.tfvars
*.tfvars.json
```

!!! danger "State e credenciais nunca vão para o Git"
    O `.gitignore` é a sua rede de segurança. Antes de todo `git add`, rode `git status` e confira que não aparece nenhum `.tfstate`.

### 5. Confira que o Terraform vai achar suas credenciais

O Terraform usa as mesmas credenciais do AWS CLI. Se este comando funciona, o Terraform também vai funcionar:

```bash
aws sts get-caller-identity
```

Se der erro de token, rode `aws sso login`. Se der `Unable to locate credentials`, confira o `AWS_PROFILE` ([AWS CLI com SSO, passo 4](../02-aws/aws-cli.md#4-pare-de-digitar-profile)).

## Erros comuns

??? failure "`terraform: command not found`"
    Feche todos os terminais e abra de novo. No Windows, confira se o `winget` terminou sem erro; se continuar, rode o `winget install` de novo no PowerShell.

??? failure "`winget` não é reconhecido"
    O `winget` vem com o **App Installer** da Microsoft Store. Atualize o App Installer pela Store, ou baixe o Terraform em [developer.hashicorp.com/terraform/install](https://developer.hashicorp.com/terraform/install) (arquivo `.zip`) e peça ajuda para colocar no PATH.

## Resumo

- Terraform instalado (1.10+) e extensão HashiCorp Terraform no VS Code.
- Repositório **privado** `estudos-terraform` com o `.gitignore` do Terraform.
- Se o `aws sts get-caller-identity` funciona, o Terraform está pronto.

**Próximo passo:** [Seu primeiro recurso](primeiro-recurso.md)
