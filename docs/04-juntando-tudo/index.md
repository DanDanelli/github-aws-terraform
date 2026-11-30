# Juntando tudo

!!! warning "Em construção"
    Esta etapa ainda está sendo escrita. Ela depende das etapas de [Git e GitHub](../01-git-github/index.md), [AWS](../02-aws/index.md) e [Terraform](../03-terraform/index.md).

## O que vem por aí

- [ ] **GitHub Actions**: o que é CI/CD e como o GitHub roda comandos sozinho a cada push
- [ ] **Conectar o GitHub à AWS sem chaves** (OIDC): por que nunca colocar credenciais da AWS no GitHub
- [ ] **`terraform plan` automático no Pull Request**: ver o que vai mudar na AWS antes de aprovar
- [ ] **`terraform apply` automático no merge**: a `main` passa a ser a fonte da verdade da sua infraestrutura

!!! info "Depende da landing zone"
    Para o GitHub acessar a sandbox, é preciso criar um *identity provider* OIDC e uma role na conta. Em algumas landing zones isso é bloqueado ou feito pelo time de plataforma. Vamos confirmar antes de escrever esta etapa.
