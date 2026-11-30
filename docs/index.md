# Comece aqui

Guia prático para sair do zero e chegar a uma infraestrutura na AWS criada com Terraform e versionada no GitHub.
Cada página é um passo a passo: você faz junto, confere a saída esperada e termina com um exercício.

## A trilha

Siga na ordem. Cada etapa usa o que foi montado na anterior.

```mermaid
flowchart LR
    A["1. Git e GitHub"] --> B["2. AWS"]
    B --> C["3. Terraform"]
    C --> D["4. Juntando tudo"]
```

| Etapa | No final dela você vai ter |
|---|---|
| **[1. Git e GitHub](01-git-github/index.md)** | Conta no GitHub, Git instalado e o fluxo de branch e Pull Request funcionando |
| **[2. AWS](02-aws/index.md)** | Acesso à sua sandbox pelo SSO, AWS CLI configurado e o primeiro bucket S3 |
| **[3. Terraform](03-terraform/index.md)** | Bucket, rede (VPC) e servidor (EC2) criados e destruídos a partir de código |
| **[4. Juntando tudo](04-juntando-tudo/index.md)** | O GitHub validando o seu código Terraform a cada Pull Request, e o fluxo de trabalho completo |

## Como usar

- **Comandos:** passe o mouse sobre o bloco e clique no ícone de copiar. Copie só o comando, não o `$` ou `%` do começo da linha.
- **Windows ou Mac:** quando o passo muda, a página tem abas. Escolha a sua uma vez e todas as abas acompanham.
- **Travou?** Veja "Erros comuns" no fim da página ou a página [Erros comuns](erros-comuns.md). Se não resolver, mande para quem te ajuda **o comando que rodou e a mensagem de erro completa**.
- **Palavra nova?** Está no [Glossário](glossario.md).

!!! danger "Blocos vermelhos falam de custo ou segurança"
    Você vai trabalhar numa conta sandbox da empresa: um descuido pode gerar custo ou abrir uma brecha de segurança. Nunca pule um bloco como este.

**Próximo passo:** [Git e GitHub](01-git-github/index.md)
