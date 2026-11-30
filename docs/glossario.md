# Glossário

Palavras que aparecem no wiki, em ordem alfabética. Use ++ctrl+f++ (ou ++cmd+f++ no Mac) para buscar.

**2FA** (verificação em duas etapas)
:   Proteção que pede, além da senha, um código temporário gerado no seu celular.

**`gh`** (GitHub CLI)
:   Programa de terminal para usar o GitHub: fazer login, abrir Pull Requests e mais.

**`main`**
:   O nome da branch principal de um repositório. É a versão "oficial" do projeto.

**`origin`**
:   O apelido que o Git dá para o repositório no GitHub de onde você clonou.

**ARN**
:   O "endereço completo" de qualquer recurso na AWS: `arn:aws:<serviço>:<região>:<conta>:<recurso>`.

**AWS CLI**
:   Programa para usar a AWS pelo terminal (`aws ...`). Veja [AWS CLI com SSO](02-aws/aws-cli.md).

**Branch**
:   Linha paralela de trabalho em um repositório. Permite mexer em algo sem afetar a `main`. Veja [Branches e Pull Requests](01-git-github/branches-e-pull-requests.md).

**Bucket**
:   Um "contêiner" de arquivos no S3. O nome é único no mundo inteiro.

**Clone**
:   Cópia completa de um repositório do GitHub no seu computador, com todo o histórico.

**Commit**
:   Uma versão salva do projeto, com autor, data e uma mensagem explicando o que mudou.

**Conflito**
:   Quando duas branches mudam a mesma linha de um arquivo e o Git pede para você escolher qual versão fica.

**Console (AWS)**
:   O site onde você gerencia a AWS clicando: [console.aws.amazon.com](https://console.aws.amazon.com).

**Conta (AWS account)**
:   Um espaço isolado na AWS, com recursos e custos próprios. A landing zone da empresa tem várias contas; uma delas é a sua sandbox.

**Diff**
:   A diferença entre duas versões de um arquivo: linhas adicionadas (`+`, verde) e removidas (`-`, vermelho).

**EC2**
:   Serviço de servidores virtuais da AWS. Cada servidor é uma **instância**. Vamos usar na etapa de Terraform.

**Git**
:   Programa que guarda o histórico de versões dos seus arquivos. Roda no seu computador.

**GitHub**
:   Site onde você guarda repositórios Git na nuvem e colabora com outras pessoas.

**HEAD**
:   Um "você está aqui" do Git: aponta para o commit e a branch em que você está agora.

**IAM**
:   Serviço que controla quem pode fazer o quê dentro de uma conta AWS. Na landing zone, o seu acesso vem pelo IAM Identity Center (SSO).

**IAM Identity Center**
:   O serviço de login único (SSO) da AWS. É ele que mostra o portal de acesso com as contas liberadas para você.

**Landing zone**
:   O conjunto de contas AWS da empresa, já configurado com regras de segurança, login centralizado (SSO) e logs.

**Markdown** (`.md`)
:   Jeito simples de formatar texto: `# Título`, `**negrito**`, `- item de lista`. Este wiki inteiro é escrito em Markdown.

**Merge**
:   Juntar as mudanças de uma branch em outra (normalmente na `main`).

**MFA**
:   Verificação em duas etapas (senha + código ou aprovação no celular). Mesma ideia do 2FA.

**OU (Organizational Unit)**
:   Uma "pasta" que agrupa contas na landing zone (ex.: Produção, Sandbox). As regras da OU valem para todas as contas dentro dela.

**Permission set**
:   O "crachá" com que você entra numa conta pelo SSO. Define o que você pode fazer (ex.: `AdministratorAccess`).

**Política (policy)**
:   Documento que define permissões na AWS. Ex.: `AdministratorAccess` permite tudo.

**Portal de acesso**
:   A página do SSO (`https://xxxx.awsapps.com/start`) onde aparecem as contas que você pode acessar.

**Profile (perfil)**
:   Um conjunto de configurações do AWS CLI com nome (ex.: `sandbox`), guardado em `~/.aws/config`. Escolhido com `--profile` ou `AWS_PROFILE`.

**Prompt**
:   O texto que o terminal mostra antes do cursor, indicando que está esperando um comando.

**Pull**
:   Trazer do GitHub para o seu computador os commits que você ainda não tem.

**Pull Request** (PR)
:   Pedido para juntar as mudanças de uma branch na `main`, com espaço para revisão e comentários.

**Push**
:   Enviar os seus commits do computador para o GitHub.

**Região**
:   Conjunto de data centers da AWS em um lugar do mundo. Ex.: `eu-west-1` (Irlanda), `us-east-1` (Virgínia).

**Repositório** (repo)
:   Uma pasta de projeto acompanhada pelo Git, com todo o histórico de mudanças.

**S3**
:   Serviço de armazenamento de arquivos da AWS.

**Sandbox**
:   Conta AWS para estudar e experimentar, sem nada de produção.

**SCP (Service Control Policy)**
:   Regra da landing zone que vale acima das suas permissões. Mesmo sendo administrador, uma ação bloqueada por SCP dá `AccessDenied`.

**SSO**
:   *Single sign-on*, ou login único: você entra uma vez com o usuário da empresa e acessa várias contas e sistemas.

**Staging** (área de preparação)
:   Onde ficam as mudanças que você marcou com `git add` e que vão entrar no próximo commit.

**Terminal**
:   Janela onde você usa o computador digitando comandos. No Windows, use o **Git Bash**; no Mac, o app **Terminal**.

**VPC**
:   Sua rede privada dentro da AWS. Vamos criar uma do zero na etapa de Terraform.
