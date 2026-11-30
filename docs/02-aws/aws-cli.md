# AWS CLI com SSO

!!! abstract "Nesta página"
    - Instalar o AWS CLI
    - Configurar o login por SSO no terminal (`aws configure sso`)
    - O comando do dia a dia: `aws sso login`
    - Tempo estimado: 20 minutos
    - Pré-requisito: [Entrar na sandbox pelo portal SSO](portal-sso.md)

## Por que isso importa

O Terraform usa as mesmas credenciais do AWS CLI. Se o `aws` funciona no seu terminal, o Terraform também vai funcionar.

Com SSO, o terminal pega **credenciais temporárias** direto do portal de acesso. Você não copia nem guarda nenhuma chave.

!!! danger "Não use Access Keys nem `aws configure` com chaves"
    Muitos tutoriais mandam criar uma **Access Key** (`AKIA...`) e rodar `aws configure`. **Não faça isso** na conta da empresa.
    Chaves fixas não expiram e, se vazarem (por exemplo, num commit no GitHub), dão acesso à conta para qualquer pessoa.

## Mão na massa

### 1. Instale o AWS CLI

=== "Windows"

    1. Baixe o instalador: [awscli.amazonaws.com/AWSCLIV2.msi](https://awscli.amazonaws.com/AWSCLIV2.msi).
    2. Abra e clique em **Next** até o fim.
    3. Feche e abra o **Git Bash** de novo.

=== "Mac"

    ```bash
    brew install awscli
    ```

Confira:

```bash
aws --version
```

```
aws-cli/2.32.5 Python/3.13.9 Darwin/25.1.0 source/arm64
```

O importante é começar com `aws-cli/2`. Se aparecer `aws-cli/1...`, você tem a versão antiga: desinstale e instale de novo pelo link acima.

### 2. Configure o SSO

Tenha em mãos a **URL do portal** e a **região do SSO** (da tabela [O que você precisa receber](index.md#o-que-voce-precisa-receber-de-quem-administra-a-landing-zone)).

```bash
aws configure sso
```

O CLI faz algumas perguntas. Responda assim:

| Pergunta | Responda |
|---|---|
| `SSO session name (Recommended):` | `empresa` |
| `SSO start URL [None]:` | a **URL do portal de acesso** |
| `SSO region [None]:` | a **região do SSO** (ex.: `eu-west-1`) |
| `SSO registration scopes [sso:account:access]:` | só aperte ++enter++ |

Agora o navegador abre:

1. Se pedir, entre com o usuário corporativo.
2. Confirme que o código mostrado no navegador é o mesmo do terminal (quando aparecer) e clique em **Allow access** (ou **Confirm and continue**).
3. Volte ao terminal.

O CLI continua perguntando:

| Pergunta | Responda |
|---|---|
| `There are N AWS accounts available to you.` | Use as setas para escolher a **sua sandbox** e ++enter++ (se você só tiver uma conta, ele escolhe sozinho) |
| `There are N roles available to you.` | Escolha **`AdministratorAccess`** (ou o permission set que você recebeu) |
| `Default client Region [None]:` | `eu-west-1` |
| `CLI default output format [None]:` | `json` |
| `Profile name [...]:` | `sandbox` |

No final ele mostra um exemplo de comando, como `aws s3 ls --profile sandbox`.

!!! info "O que foi criado?"
    O CLI salvou a configuração no arquivo `~/.aws/config`. Dê uma olhada:

    ```bash
    cat ~/.aws/config
    ```

    ```ini
    [profile sandbox]
    sso_session = empresa
    sso_account_id = 123456789012
    sso_role_name = AdministratorAccess
    region = eu-west-1
    output = json

    [sso-session empresa]
    sso_start_url = https://d-1234567890.awsapps.com/start
    sso_region = eu-west-1
    sso_registration_scopes = sso:account:access
    ```

    Esse arquivo **não tem senhas nem chaves**, só "onde e como fazer login". Um **profile** é um conjunto de configurações com nome; se um dia você tiver acesso a mais contas, cada uma vira um profile.

### 3. Confira quem você é

```bash
aws sts get-caller-identity --profile sandbox
```

```json
{
    "UserId": "AROAXXXXXXXXXXXXXXXXX:bruno@empresa.com",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/AWSReservedSSO_AdministratorAccess_1a2b3c4d5e6f7a8b/bruno@empresa.com"
}
```

- `Account`: confira que é o número da sua sandbox.
- `Arn`: mostra o permission set (`AdministratorAccess`) e o seu usuário.

!!! info "O que é um ARN?"
    É o "endereço completo" de qualquer coisa na AWS: `arn:aws:<serviço>:<região>:<conta>:<recurso>`. Você vai ver muitos.

### 4. Pare de digitar `--profile`

Em vez de colocar `--profile sandbox` em todo comando, defina o profile padrão do terminal:

=== "Windows (Git Bash)"

    ```bash
    echo 'export AWS_PROFILE=sandbox' >> ~/.bashrc
    source ~/.bashrc
    ```

=== "Mac"

    ```bash
    echo 'export AWS_PROFILE=sandbox' >> ~/.zshrc
    source ~/.zshrc
    ```

Teste sem o `--profile`:

```bash
aws sts get-caller-identity
```

O Terraform também lê o `AWS_PROFILE`, então isso já deixa tudo pronto para a próxima etapa.

### 5. O dia a dia: `aws sso login`

A configuração do passo 2 é feita **uma vez só**. Depois, quando a sessão expirar (algumas horas, conforme a regra da empresa), os comandos começam a dar erro de token. É só rodar:

```bash
aws sso login
```

O navegador abre, você confirma, e pronto.

!!! tip "O navegador não abriu?"
    Rode `aws sso login --use-device-code`. O terminal mostra um link e um código: abra o link em qualquer navegador e digite o código.

### 6. Primeiros comandos

```bash
aws s3 ls                                   # lista os buckets S3 da conta
aws ec2 describe-regions --output table     # lista as regiões habilitadas na conta
```

!!! tip "Como descobrir comandos"
    Todo comando aceita `help`: `aws s3 help`, `aws ec2 help`. Para sair da ajuda, aperte ++q++.

## Erros comuns

??? failure "`Error loading SSO Token: Token for empresa does not exist` ou `The SSO session associated with this profile has expired`"
    Você ainda não fez login hoje, ou a sessão expirou. Rode `aws sso login`.

??? failure "`Unable to locate credentials`"
    O terminal não sabe qual profile usar. Rode `echo $AWS_PROFILE`: se não aparecer `sandbox`, refaça o passo 4 (ou use `--profile sandbox`).

??? failure "`The config profile (sandbox) could not be found`"
    O profile tem outro nome. Veja os nomes existentes com `aws configure list-profiles`.

??? failure "A lista de contas não mostra a sandbox durante o `aws configure sso`"
    O seu usuário não tem acesso a ela no SSO. Confira no portal pelo navegador; se também não aparecer lá, fale com quem administra a landing zone.

??? failure "`AccessDenied ... with an explicit deny in a service control policy`"
    Regra da landing zone, não erro seu. Veja [Regras da sandbox](index.md#regras-da-sandbox).

??? failure "`An error occurred (InvalidClientTokenId)` ou o `Arn` mostra outro usuário"
    Existe uma credencial antiga no seu computador, de algum tutorial anterior. Rode `aws configure list` para ver de onde ela vem. Se aparecer uma chave começando com `AKIA`, apague o arquivo `~/.aws/credentials` e rode `aws sso login` de novo.

## Exercício

Pelo terminal, sem abrir o console:

1. Mostre só o número da conta.
2. Descubra quantas regiões estão habilitadas na sua conta.

??? success "Ver a solução"
    ```bash
    aws sts get-caller-identity --query Account --output text
    aws ec2 describe-regions --query "length(Regions)"
    ```

    O `--query` filtra o resultado e mostra só o que você pediu.

## Resumo

- `aws configure sso` é feito uma vez; depois, `aws sso login` quando a sessão expirar.
- O `~/.aws/config` guarda só "onde fazer login", sem segredos.
- `AWS_PROFILE=sandbox` evita digitar `--profile` em todo comando (e o Terraform também usa).
- `aws sts get-caller-identity` responde "quem sou eu e em qual conta".

**Próximo passo:** [Primeiro serviço: S3](s3.md)
