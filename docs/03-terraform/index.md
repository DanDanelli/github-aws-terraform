# Terraform

Na etapa de AWS você criou um bucket clicando e digitando comandos. Agora você vai **descrever** o que quer em arquivos de texto, e o Terraform cria, altera e apaga tudo para você.

## Por que usar Terraform em vez do console

| Pelo console | Com Terraform |
|---|---|
| Você lembra (ou não) do que clicou | O código **é** a documentação do que existe |
| Repetir em outra conta = clicar tudo de novo | Repetir = rodar o mesmo código |
| Ninguém revisa um clique | O código passa por **Pull Request** e revisão |
| Apagar tudo = caçar recurso por recurso | `terraform destroy` apaga tudo o que ele criou |

## Os termos, em uma linha cada

| Termo | O que é |
|---|---|
| **HCL** | A linguagem dos arquivos `.tf`. Lembra JSON, mas é mais fácil de ler |
| **Provider** | O "plugin" que sabe falar com um serviço. Vamos usar o provider `aws` |
| **Resource** | Algo que o Terraform cria e gerencia (um bucket, uma VPC, um servidor) |
| **Data source** | Algo que o Terraform só **lê**, sem criar (ex.: "qual a imagem mais nova do Amazon Linux?") |
| **Variable / Output** | Entradas e saídas do seu código |
| **State** | O arquivo onde o Terraform anota tudo o que criou |
| **Module** | Um pedaço de código Terraform reaproveitável |

## O ciclo do Terraform

```mermaid
flowchart LR
    A["Escrever<br/>arquivos .tf"] --> B["terraform init<br/>(prepara a pasta)"]
    B --> C["terraform plan<br/>(mostra o que vai mudar)"]
    C --> D["terraform apply<br/>(executa)"]
    D -.-> |"mudou o código"| C
    D --> E["terraform destroy<br/>(apaga tudo)"]
```

- `init`: uma vez por pasta (e sempre que mudar provider, módulo ou backend).
- `plan`: **sempre** antes do `apply`. Ele mostra o que vai ser criado (`+`), alterado (`~`) ou destruído (`-`).
- `apply`: mostra o plano de novo e só executa se você digitar `yes`.
- `destroy`: apaga tudo o que aquele código criou.

!!! danger "Leia o plan. Sempre."
    O `plan` é a sua última chance de ver um erro antes de ele acontecer na AWS. Se aparecer um `destroy` que você não esperava, **pare** e entenda o porquê antes de digitar `yes`.

## Checklist da etapa

- [ ] [Instalar e preparar o repositório](instalar.md)
- [ ] [Seu primeiro recurso](primeiro-recurso.md)
- [ ] [Variáveis e outputs](variaveis-e-outputs.md)
- [ ] [State: o caderno do Terraform](state.md)
- [ ] [Rede e servidor do zero (VPC e EC2)](vpc-e-ec2.md)
- [ ] [Módulos](modulos.md)

**Próximo passo:** [Instalar e preparar o repositório](instalar.md)
