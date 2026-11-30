# Entrar na sandbox pelo portal SSO

!!! abstract "Nesta página"
    - Entrar no portal de acesso com o seu usuário da empresa
    - Abrir o console da AWS na sua conta sandbox
    - Conferir em qual conta, com qual permissão e em qual região você está
    - Tempo estimado: 10 minutos
    - Pré-requisito: os dados da tabela [O que você precisa receber](index.md#o-que-voce-precisa-receber-de-quem-administra-a-landing-zone)

## Mão na massa

### 1. Entre no portal de acesso

1. Abra a **URL do portal de acesso** que você recebeu (`https://xxxx.awsapps.com/start`).
2. Faça login com o seu **usuário corporativo**, do mesmo jeito que você entra no e-mail da empresa, incluindo o MFA.
3. Você vai ver a página **AWS access portal**, com a aba **Accounts**.

!!! tip "Salve nos favoritos"
    É por essa URL que você vai entrar na AWS daqui para frente. Não existe outra senha da AWS para você.

### 2. Abra a sua conta sandbox

1. Na lista de contas, clique na sua **conta sandbox** para expandir.
2. Aparece o **permission set** (ex.: `AdministratorAccess`). Clique no **nome** dele.
3. O console da AWS abre em uma nova aba, já logado na sandbox.

!!! info "E o link \"Access keys\"?"
    Ao lado do permission set existe um link **Access keys**. Ele mostra credenciais temporárias para copiar e colar. **Não use:** na próxima página vamos configurar o terminal para buscar essas credenciais sozinho, sem copiar nada.

### 3. Confira onde você está

No canto superior direito do console:

1. Clique no nome que aparece ali. O menu mostra:
    - **Account ID**: o número (12 dígitos) da conta. Confira que é a sua sandbox.
    - **Federated user**: algo como `AWSReservedSSO_AdministratorAccess_1a2b3c/bruno@empresa.com`. Contém o permission set e o seu usuário.
2. Ao lado, confira a **região**. Se não for **Europe (Ireland) eu-west-1**, clique e troque.

!!! warning "Sempre confira a conta antes de criar ou apagar algo"
    Se você tiver acesso a mais de uma conta, é muito fácil se confundir. Olhe o **Account ID** antes de qualquer ação.

### 4. Dê uma volta pelo console

- **Barra de busca** (topo): digite o nome de um serviço (`S3`, `EC2`, `IAM`) para abri-lo.
- **Estrela** ao lado de um serviço na busca: adiciona aos favoritos, que aparecem na barra do topo.
- **CloudShell** (ícone de terminal no topo): um terminal no navegador, já logado na conta. Útil para testes rápidos.

### 5. Quando a sessão expirar

A sessão dura algumas horas (o tempo é definido pela empresa). Quando expirar, o console pede para entrar de novo: volte ao portal de acesso e clique no permission set outra vez.

## Erros comuns

??? failure "A sandbox não aparece na lista de contas"
    Seu usuário ainda não tem acesso a ela. Fale com quem administra a landing zone e informe o seu usuário corporativo.

??? failure "\"You do not have any applications\" ou a lista de contas está vazia"
    Mesmo caso: falta a liberação de acesso. Confira também se entrou com o usuário corporativo certo.

??? failure "Um serviço mostra \"You don't have permission\" ou \"AccessDenied\""
    Pode ser uma regra da landing zone (SCP). Veja o aviso [AccessDenied mesmo sendo administrador](index.md#regras-da-sandbox). Confira também a região: algumas regiões podem estar bloqueadas.

??? failure "Abri o console e aparece outra conta"
    Você clicou no permission set de outra conta no portal. Volte ao portal e confira o nome da conta antes de clicar.

## Exercício

Sem ajuda da página, responda:

1. Qual o **Account ID** da sua sandbox?
2. Qual o nome do seu **permission set**?
3. Em qual **região** você está?

??? success "Ver a solução"
    Tudo está no menu do canto superior direito do console: o Account ID e o *Federated user* (`<permission set>/<seu usuário>`) aparecem ao clicar no nome; a região aparece ao lado.

## Resumo

- Você entra na AWS pelo **portal de acesso**, com o usuário da empresa. Não existe senha da AWS separada.
- Conta + permission set = onde você está e o que pode fazer.
- Antes de criar ou apagar algo, confira **conta** e **região**.

**Próximo passo:** [AWS CLI com SSO](aws-cli.md)
