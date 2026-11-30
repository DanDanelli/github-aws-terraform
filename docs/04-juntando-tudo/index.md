# Juntando tudo

Você já sabe usar Git, entrar na AWS e escrever Terraform. Nesta etapa você junta as três coisas num **fluxo de trabalho** igual ao de um time de infraestrutura:

- o GitHub **confere o seu código** automaticamente a cada Pull Request;
- você roda o `plan` na sua máquina e **anexa o resultado ao PR**, para quem revisa ver o que vai mudar na AWS;
- depois do merge, você aplica a partir da `main`, que passa a ser a fonte da verdade da sua infraestrutura.

## O que o GitHub faz e o que ele **não** faz

| O GitHub faz (sem acesso à AWS) | Você faz (com o seu SSO) |
|---|---|
| Confere a formatação (`terraform fmt`) | `terraform plan` |
| Confere se o código é válido (`terraform validate`) | `terraform apply` |
| Procura erros comuns e más práticas (`tflint`) | `terraform destroy` |
| Avisa quando sai versão nova do provider (Dependabot) | |

!!! danger "Por que o GitHub não acessa a AWS aqui"
    Em muitas empresas, o próprio GitHub roda `plan` e `apply`, usando uma conexão sem senha chamada **OIDC**. Mas isso só é seguro quando o repositório, as permissões e a confiança entre GitHub e AWS são **controlados pela empresa**.

    Ligar um repositório **pessoal** a uma conta que está dentro da organização da empresa abriria uma porta fora desse controle: qualquer pessoa com permissão de escrita no repositório, ou quem invadisse a sua conta do GitHub, poderia mexer na conta da empresa.

    Por isso, neste curso, **as credenciais da AWS ficam só com você**, pelo SSO. O GitHub só confere o código, sem nenhuma credencial.

## Checklist da etapa

- [ ] [Validação automática no Pull Request](validacao-no-pr.md)
- [ ] [O fluxo completo (e o projeto final)](fluxo-completo.md)

**Próximo passo:** [Validação automática no Pull Request](validacao-no-pr.md)
