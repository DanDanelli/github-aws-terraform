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

**Apply**
:   Comando do Terraform que executa o plano e cria, altera ou apaga recursos na AWS. Pede `yes` antes.

**ARN**
:   O "endereço completo" de qualquer recurso na AWS: `arn:aws:<serviço>:<região>:<conta>:<recurso>`.

**AWS CLI**
:   Programa para usar a AWS pelo terminal (`aws ...`). Veja [AWS CLI com SSO](02-aws/aws-cli.md).

**Backend**
:   Onde o Terraform guarda o state. Neste curso, um bucket S3 com trava (`use_lockfile`). Veja [State](03-terraform/state.md).

**Branch**
:   Linha paralela de trabalho em um repositório. Permite mexer em algo sem afetar a `main`. Veja [Branches e Pull Requests](01-git-github/branches-e-pull-requests.md).

**Bucket**
:   Um "contêiner" de arquivos no S3. O nome é único no mundo inteiro.

**Check**
:   O resultado de um workflow que aparece no Pull Request: ✅ passou ou ❌ falhou.

**CI (Continuous Integration)**
:   Conferir automaticamente cada mudança antes de ela entrar na `main`. Veja [Validação automática no Pull Request](04-juntando-tudo/validacao-no-pr.md).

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

**Data source**
:   Bloco `data` do Terraform: lê uma informação da AWS sem criar nada (ex.: a AMI mais recente).

**Dependabot**
:   Robô do GitHub que abre Pull Requests quando sai versão nova de algo que o repositório usa.

**Destroy**
:   Comando do Terraform que apaga tudo o que aquele código criou.

**Diff**
:   A diferença entre duas versões de um arquivo: linhas adicionadas (`+`, verde) e removidas (`-`, vermelho).

**Drift**
:   Quando a AWS fica diferente do código Terraform, normalmente porque alguém mudou algo pelo console.

**EC2**
:   Serviço de servidores virtuais da AWS. Cada servidor é uma **instância**. Veja [Rede e servidor do zero](03-terraform/vpc-e-ec2.md).

**Git**
:   Programa que guarda o histórico de versões dos seus arquivos. Roda no seu computador.

**GitHub**
:   Site onde você guarda repositórios Git na nuvem e colabora com outras pessoas.

**GitHub Actions**
:   Serviço do GitHub que roda comandos automaticamente a cada push, Pull Request ou outro evento.

**HCL**
:   A linguagem dos arquivos `.tf` do Terraform.

**HEAD**
:   Um "você está aqui" do Git: aponta para o commit e a branch em que você está agora.

**IAM**
:   Serviço que controla quem pode fazer o quê dentro de uma conta AWS. Na landing zone, o seu acesso vem pelo IAM Identity Center (SSO).

**IAM Identity Center**
:   O serviço de login único (SSO) da AWS. É ele que mostra o portal de acesso com as contas liberadas para você.

**IAM role**
:   Uma identidade com permissões que um serviço (como uma instância EC2) ou uma pessoa pode "vestir" temporariamente.

**Internet Gateway**
:   O "portão" entre a VPC e a internet.

**Landing zone**
:   O conjunto de contas AWS da empresa, já configurado com regras de segurança, login centralizado (SSO) e logs.

**Lock (trava)**
:   Proteção que impede duas execuções do Terraform de mexerem no mesmo state ao mesmo tempo.

**Markdown** (`.md`)
:   Jeito simples de formatar texto: `# Título`, `**negrito**`, `- item de lista`. Este wiki inteiro é escrito em Markdown.

**Merge**
:   Juntar as mudanças de uma branch em outra (normalmente na `main`).

**MFA**
:   Verificação em duas etapas (senha + código ou aprovação no celular). Mesma ideia do 2FA.

**Módulo**
:   Uma pasta de código Terraform reaproveitável, com variáveis de entrada e outputs. Veja [Módulos](03-terraform/modulos.md).

**OIDC**
:   Forma de um sistema (como o GitHub Actions) acessar a AWS sem senha fixa. Só é seguro quando a empresa controla o repositório e as permissões; por isso não usamos neste curso.

**OU (Organizational Unit)**
:   Uma "pasta" que agrupa contas na landing zone (ex.: Produção, Sandbox). As regras da OU valem para todas as contas dentro dela.

**Output**
:   Valor que o Terraform mostra no final do `apply` (ex.: nome do bucket). Também é a "saída" de um módulo.

**Permission set**
:   O "crachá" com que você entra numa conta pelo SSO. Define o que você pode fazer (ex.: `AdministratorAccess`).

**Plan**
:   Comando do Terraform que mostra o que vai mudar (`+` criar, `~` alterar, `-` apagar) sem mudar nada.

**Política (policy)**
:   Documento que define permissões na AWS. Ex.: `AdministratorAccess` permite tudo.

**Portal de acesso**
:   A página do SSO (`https://xxxx.awsapps.com/start`) onde aparecem as contas que você pode acessar.

**Profile (perfil)**
:   Um conjunto de configurações do AWS CLI com nome (ex.: `sandbox`), guardado em `~/.aws/config`. Escolhido com `--profile` ou `AWS_PROFILE`.

**Prompt**
:   O texto que o terminal mostra antes do cursor, indicando que está esperando um comando.

**Provider**
:   Plugin do Terraform que sabe falar com um serviço (ex.: `hashicorp/aws`).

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

**Resource**
:   Bloco `resource` do Terraform: algo que ele cria e gerencia (bucket, VPC, servidor).

**S3**
:   Serviço de armazenamento de arquivos da AWS.

**Sandbox**
:   Conta AWS para estudar e experimentar, sem nada de produção.

**SCP (Service Control Policy)**
:   Regra da landing zone que vale acima das suas permissões. Mesmo sendo administrador, uma ação bloqueada por SCP dá `AccessDenied`.

**Security group**
:   Firewall de uma instância EC2: define quem pode entrar e sair, e por quais portas.

**Session Manager**
:   Forma de acessar um servidor EC2 pelo console da AWS sem abrir portas nem usar chaves SSH.

**SSO**
:   *Single sign-on*, ou login único: você entra uma vez com o usuário da empresa e acessa várias contas e sistemas.

**Staging** (área de preparação)
:   Onde ficam as mudanças que você marcou com `git add` e que vão entrar no próximo commit.

**State**
:   Arquivo onde o Terraform anota tudo o que criou. Nunca vai para o Git e nunca é editado na mão.

**Subnet**
:   Uma parte da VPC, dentro de uma zona de disponibilidade (um data center).

**Terminal**
:   Janela onde você usa o computador digitando comandos. No Windows, use o **Git Bash**; no Mac, o app **Terminal**.

**Terraform**
:   Ferramenta de infraestrutura como código: você descreve os recursos em arquivos `.tf` e ele cria tudo.

**tflint**
:   Ferramenta que procura erros e más práticas no código Terraform que o `terraform validate` não pega.

**tfvars**
:   Arquivo (`terraform.tfvars`) com os valores das variáveis. Não vai para o Git; use um `.example`.

**Variable**
:   Entrada do código Terraform, declarada com `variable` e usada com `var.nome`.

**VPC**
:   Sua rede privada dentro da AWS. Veja [Rede e servidor do zero](03-terraform/vpc-e-ec2.md).

**Workflow**
:   Arquivo `.yml` em `.github/workflows/` que diz ao GitHub Actions quando rodar e o que fazer.
