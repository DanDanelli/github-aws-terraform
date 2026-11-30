# AWS

Você não precisa criar uma conta na AWS: você já tem uma **conta sandbox** dentro da **landing zone** da empresa, e entra nela com o seu usuário corporativo, pelo **SSO**.

Nesta etapa você vai entrar na sandbox pelo navegador, configurar o terminal para usar a mesma conta e criar o seu primeiro recurso: um bucket S3.

## Como a sua conta se encaixa

```mermaid
flowchart TB
    subgraph LZ["Landing zone da empresa (AWS Organizations)"]
        direction TB
        OU1["OU: Produção"] --> P["contas de produção"]
        OU2["OU: Não-produção"] --> N["contas de dev/teste"]
        OU3["OU: Sandbox"] --> S["<b>sua conta sandbox</b>"]
    end
    U["Você<br/>(usuário corporativo)"] -- "login + MFA" --> SSO["Portal de acesso<br/>(IAM Identity Center)"]
    SSO -- "permission set<br/>AdministratorAccess" --> S
```

## Os termos, em uma linha cada

| Termo | O que é |
|---|---|
| **Landing zone** | O conjunto de contas AWS da empresa, já configurado com regras de segurança, login centralizado e logs |
| **Conta (AWS account)** | Um "espaço" isolado na AWS, com recursos e custos próprios. A empresa tem várias; uma delas é a sua sandbox |
| **Sandbox** | Conta para estudar e experimentar. Não tem nada de produção: pode errar à vontade (dentro das regras) |
| **SSO / IAM Identity Center** | Login único: você entra uma vez com o usuário da empresa e acessa as contas liberadas para você |
| **Portal de acesso** | A página onde aparecem as contas que você pode acessar (endereço do tipo `https://xxxx.awsapps.com/start`) |
| **Permission set** | O "crachá" com que você entra na conta. Define o que você pode fazer. Na sandbox, normalmente `AdministratorAccess` |
| **SCP** | Regras da landing zone que valem **acima** das suas permissões. Mesmo sendo administrador, algumas ações são bloqueadas |
| **Região** | Conjunto de data centers em um lugar do mundo. Recursos ficam **em uma região** |
| **AWS CLI** | Programa para usar a AWS pelo terminal (`aws ...`) |
| **S3** | Armazenamento de arquivos. Cada "pasta raiz" se chama **bucket** |

## O que você precisa receber de quem administra a landing zone

Esses dados não ficam neste wiki por segurança. Peça para quem te passou o wiki e anote em um lugar seu:

| Dado | Exemplo | O seu |
|---|---|---|
| **URL do portal de acesso** | `https://d-1234567890.awsapps.com/start` | |
| **Região do SSO** | `eu-west-1` | |
| **Nome da sua conta sandbox** | `SANDBOX-XX` | |
| **Permission set** | `AdministratorAccess` | |
| **Região de trabalho** | `eu-west-1` | |

## Qual região usar

Neste curso vamos usar **`eu-west-1` (Irlanda)**, a região principal da landing zone. Use sempre a mesma.

!!! warning "\"Meu recurso sumiu!\""
    O erro número 1 de quem começa: criar algo numa região e procurar em outra. O console mostra a região atual no **canto superior direito**. Confira sempre que algo "desaparecer".

## Regras da sandbox

!!! danger "A sandbox é da empresa"
    - **Não guarde dados reais** da empresa nem dados pessoais de ninguém na sandbox.
    - **Nada público:** não abra buckets nem servidores para a internet.
    - **O custo é da empresa:** tudo o que você criar em um exercício, apague no mesmo dia.
    - **Nunca coloque credenciais** (chaves, tokens, senhas) em arquivos do Git.

!!! info "\"AccessDenied\" mesmo sendo administrador?"
    É normal. A landing zone tem regras (SCPs) que bloqueiam algumas ações em todas as contas, por exemplo usar regiões não autorizadas ou desligar os logs de auditoria. Se a mensagem disser **`explicit deny in a service control policy`**, não é erro seu: é uma regra da empresa. Se precisar daquilo, fale com quem administra.

!!! tip "Console em português"
    Se o seu navegador estiver em português, o console também vai estar. Este wiki usa os nomes em inglês. Para trocar: ícone de engrenagem no topo do console → **Language** → **English (US)**.

## Checklist da etapa

- [ ] [Entrar na sandbox pelo portal SSO](portal-sso.md)
- [ ] [AWS CLI com SSO](aws-cli.md)
- [ ] [Primeiro serviço: S3](s3.md)

**Próximo passo:** [Entrar na sandbox pelo portal SSO](portal-sso.md)
