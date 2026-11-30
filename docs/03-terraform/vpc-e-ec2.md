# Rede e servidor do zero (VPC e EC2)

!!! abstract "Nesta página"
    - Criar uma rede completa: VPC, subnet, internet gateway e tabela de rotas
    - Criar um servidor EC2 **sem nenhuma porta aberta** para a internet
    - Acessar o servidor pelo navegador com o Session Manager
    - Destruir tudo com um comando
    - Tempo estimado: 60 minutos
    - Pré-requisito: [State](state.md)

## O que vamos montar

```mermaid
flowchart TB
    Internet((Internet))
    subgraph VPC["VPC 10.0.0.0/16"]
        IGW["Internet Gateway"]
        RT["Tabela de rotas<br/>0.0.0.0/0 → IGW"]
        subgraph SUB["Subnet pública 10.0.1.0/24"]
            EC2["Servidor EC2<br/>Amazon Linux 2023 + nginx"]
        end
    end
    SSM["Session Manager<br/>(console da AWS)"]
    Internet <--> IGW
    RT -.-> SUB
    EC2 -- "conexão de saída" --> IGW
    SSM -. "você acessa por aqui" .-> EC2
```

| Peça | Analogia |
|---|---|
| **VPC** | O terreno: sua rede privada, isolada de todas as outras |
| **Subnet** | Um lote dentro do terreno, numa zona de disponibilidade (um data center) |
| **Internet Gateway** | O portão do terreno para a rua (internet) |
| **Tabela de rotas** | As placas: "para ir para a internet (`0.0.0.0/0`), saia pelo portão" |
| **Security group** | O porteiro do servidor: decide quem entra e sai |
| **IAM role** | O crachá do servidor: permite que ele converse com outros serviços da AWS |

!!! info "Por que sem SSH?"
    O jeito antigo de acessar um servidor é abrir a porta 22 (SSH) e usar uma chave. Isso expõe o servidor à internet e exige guardar a chave.
    Com o **Session Manager**, o próprio servidor abre uma conexão **de saída** para a AWS, e você acessa pelo console. **Nenhuma porta de entrada fica aberta.** É o padrão recomendado e combina com a regra "nada público" da sandbox.

!!! warning "Custo"
    Um `t3.small` ligado custa uns 2 centavos de dólar por hora (mais o IP público). Destrua no mesmo dia.

## Mão na massa

### 1. Prepare a pasta

```bash
cd ~/projetos/estudos-terraform
git switch main && git pull
git switch -c vpc-e-ec2
mkdir 02-vpc-ec2
cp 01-primeiro-bucket/providers.tf 01-primeiro-bucket/variables.tf 01-primeiro-bucket/terraform.tfvars 01-primeiro-bucket/backend.tf 02-vpc-ec2/
cd 02-vpc-ec2
```

Abra o `backend.tf` e **troque a `key`**:

```hcl title="02-vpc-ec2/backend.tf" hl_lines="4"
terraform {
  backend "s3" {
    bucket       = "bruno-tfstate-123456789012"
    key          = "02-vpc-ec2/terraform.tfstate"
    region       = "eu-west-1"
    use_lockfile = true
  }
}
```

!!! danger "Não esqueça de trocar a `key`"
    Se ficar `01-primeiro-bucket/...`, este código vai usar o state do outro exercício. O plan mostraria que quer **apagar** o bucket do exercício anterior.

### 2. A rede

Crie o **`rede.tf`**:

```hcl title="02-vpc-ec2/rede.tf"
data "aws_availability_zones" "disponiveis" {
  state = "available"
}

resource "aws_vpc" "principal" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "${var.prefixo}-vpc"
  }
}

resource "aws_internet_gateway" "principal" {
  vpc_id = aws_vpc.principal.id

  tags = {
    Name = "${var.prefixo}-igw"
  }
}

resource "aws_subnet" "publica" {
  vpc_id                  = aws_vpc.principal.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = data.aws_availability_zones.disponiveis.names[0]
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.prefixo}-subnet-publica"
  }
}

resource "aws_route_table" "publica" {
  vpc_id = aws_vpc.principal.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.principal.id
  }

  tags = {
    Name = "${var.prefixo}-rt-publica"
  }
}

resource "aws_route_table_association" "publica" {
  subnet_id      = aws_subnet.publica.id
  route_table_id = aws_route_table.publica.id
}
```

Pontos importantes:

- **`data "aws_availability_zones"`**: um *data source*. Ele não cria nada, só pergunta à AWS quais zonas existem. `names[0]` pega a primeira (ex.: `eu-west-1a`).
- **`10.0.0.0/16`**: o "tamanho" da rede. O `/16` permite cerca de 65 mil endereços; a subnet `/24` usa 256 deles.
- **`map_public_ip_on_launch`**: servidores nesta subnet ganham um IP público, para conseguirem **sair** para a internet (baixar pacotes e falar com o Session Manager). Ter IP público **não** abre portas: quem decide isso é o security group.
- **`tags = { Name = ... }`**: a tag `Name` é o nome que aparece no console.

### 3. O servidor

Crie o **`servidor.tf`**:

```hcl title="02-vpc-ec2/servidor.tf"
# Imagem mais recente do Amazon Linux 2023
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }
}

# Firewall: nenhuma porta de entrada aberta; saída liberada
resource "aws_security_group" "servidor" {
  name_prefix = "${var.prefixo}-servidor-"
  description = "Sem entrada. Saida liberada para atualizacoes e Session Manager"
  vpc_id      = aws_vpc.principal.id
}

resource "aws_vpc_security_group_egress_rule" "saida_total" {
  security_group_id = aws_security_group.servidor.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}

# Permissão para o servidor falar com o Session Manager (acesso sem SSH)
resource "aws_iam_role" "servidor" {
  name_prefix = "${var.prefixo}-servidor-"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.servidor.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "servidor" {
  name_prefix = "${var.prefixo}-servidor-"
  role        = aws_iam_role.servidor.name
}

resource "aws_instance" "servidor" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = "t3.small"
  subnet_id              = aws_subnet.publica.id
  vpc_security_group_ids = [aws_security_group.servidor.id]
  iam_instance_profile   = aws_iam_instance_profile.servidor.name

  metadata_options {
    http_tokens = "required"
  }

  user_data = <<-EOT
    #!/bin/bash
    dnf install -y nginx
    echo "<h1>Ola! Este servidor foi criado com Terraform.</h1>" > /usr/share/nginx/html/index.html
    systemctl enable --now nginx
  EOT

  tags = {
    Name = "${var.prefixo}-servidor"
  }
}
```

O que cada bloco faz:

- **`data "aws_ami"`**: busca a imagem mais nova do Amazon Linux 2023. Assim você não precisa copiar um ID de AMI, que muda a cada atualização.
- **Security group sem regra de entrada**: só tem a regra de **saída** (`egress`). Ninguém na internet consegue iniciar uma conexão com o servidor.
- **IAM role + instance profile**: o "crachá" do servidor. A política `AmazonSSMManagedInstanceCore` é a permissão mínima para o Session Manager funcionar. O *instance profile* é o "porta-crachá" que liga a role à instância.
- **`metadata_options { http_tokens = "required" }`**: liga o **IMDSv2**, uma proteção do serviço interno de metadados do servidor. Muitas landing zones exigem isso.
- **`instance_type = "t3.small"`**: 2 vCPUs e 2 GB de memória. O `t3.micro` (1 GB) é mais barato, mas às vezes trava instalando pacotes.
- **`user_data`**: um script que roda **uma vez**, na primeira vez que o servidor liga. Aqui ele instala o nginx (servidor web) e cria uma página.

!!! tip "Organize por assunto"
    O Terraform junta todos os `.tf` da pasta, então o nome dos arquivos é só para você se organizar. `rede.tf` e `servidor.tf` deixam claro onde está cada coisa.

### 4. Os outputs

Crie o **`outputs.tf`**:

```hcl title="02-vpc-ec2/outputs.tf"
output "id_do_servidor" {
  description = "ID da instância EC2"
  value       = aws_instance.servidor.id
}

output "ip_privado" {
  description = "IP privado do servidor dentro da VPC"
  value       = aws_instance.servidor.private_ip
}

output "ami_usada" {
  description = "Nome da imagem usada"
  value       = data.aws_ami.amazon_linux.name
}
```

### 5. Init, plan e apply

```bash
terraform init
terraform plan
```

O plan deve terminar com:

```
Plan: 11 to add, 0 to change, 0 to destroy.
```

São os 11 blocos `resource` do código: VPC, internet gateway, subnet, tabela de rotas, associação, security group, regra de saída, role, anexo da política, instance profile e a instância. Os dois blocos `data` não entram na conta, porque não criam nada.

```bash
terraform apply
```

Leva de 1 a 2 minutos. No final:

```
Apply complete! Resources: 11 added, 0 changed, 0 destroyed.

Outputs:

ami_usada = "al2023-ami-2023.9.20261117.0-kernel-6.12-x86_64"
id_do_servidor = "i-0abc123def4567890"
ip_privado = "10.0.1.27"
```

### 6. Acesse o servidor

Espere **uns 3 minutos** depois do apply: o servidor precisa ligar, rodar o `user_data` e se registrar no Session Manager.

1. No console, abra **EC2** → **Instances** e marque `bruno-servidor`.
2. Clique em **Connect** → aba **Session Manager** → **Connect**.
3. Um terminal abre no navegador. Você está **dentro** do servidor. Teste a página que o `user_data` criou:

    ```bash
    curl localhost
    ```

    ```
    <h1>Ola! Este servidor foi criado com Terraform.</h1>
    ```

4. Explore um pouco:

    ```bash
    whoami                    # ssm-user
    cat /etc/os-release       # Amazon Linux 2023
    systemctl status nginx    # o nginx rodando (aperte q para sair)
    ```

5. Clique em **Terminate** (canto superior direito) para encerrar a sessão.

Repare: o site funciona **dentro** do servidor, mas ninguém na internet consegue acessar, porque o security group não deixa nada entrar. É exatamente o que queremos numa sandbox.

### 7. Veja a rede no console

Abra o serviço **VPC** e procure os recursos com o seu prefixo: **Your VPCs**, **Subnets**, **Route tables** e **Internet gateways**. Tudo o que você escreveu em código está lá, com as tags.

### 8. Destrua tudo

```bash
terraform destroy
```

```
Destroy complete! Resources: 11 destroyed.
```

Um comando apagou os 11 recursos, **na ordem certa** (primeiro o servidor, por último a VPC). Pelo console, você teria que fazer isso na mão, um por um.

### 9. Salve no Git

```bash
cd ..
git status        # nenhum .tfstate, nenhum terraform.tfvars
git add .
git commit -m "Adiciona VPC e servidor EC2 acessível por Session Manager"
git push -u origin vpc-e-ec2
```

Abra o PR, faça o merge e volte para a `main`.

## Erros comuns

??? failure "O botão **Connect** do Session Manager está cinza ou diz \"SSM Agent is not online\""
    Espere mais alguns minutos: o registro pode demorar. Se passar de 10 minutos, confira se a instância tem o instance profile (EC2 → instância → aba **Security** → **IAM Role**) e se a subnet tem rota para o internet gateway.

??? failure "O Session Manager conecta mas trava, ou o `curl localhost` volta vazio"
    O servidor provavelmente ficou sem memória durante o `dnf install`. Em EC2 → instância → aba **Monitoring**, a CPU fica alta (acima de 80%) por vários minutos. Confira se o `instance_type` é `t3.small`: o `t3.micro` tem só 1 GB e às vezes trava nesse passo.

    Para recomeçar com um servidor novo (o `user_data` só roda na primeira vez que a instância liga):

    ```bash
    terraform apply -replace=aws_instance.servidor
    ```

??? failure "`AccessDenied` ao criar a IAM role (`iam:CreateRole`)"
    Algumas landing zones restringem a criação de roles (por exemplo, exigem um prefixo no nome ou um *permissions boundary*). Mostre o erro para quem administra a landing zone.

??? failure "`AccessDenied ... explicit deny in a service control policy` ao criar VPC, internet gateway ou instância"
    Regra da landing zone. Pode ser restrição de região, de tipo de instância ou de tags obrigatórias. Leia a mensagem e, se precisar, pergunte para quem administra.

??? failure "`InvalidParameterValue: Value (...) for parameter GroupDescription is invalid`"
    A descrição do security group não aceita acentos nem cedilha. Use só letras sem acento, números e pontuação simples.

??? failure "O `destroy` demora ou falha no internet gateway ou na subnet"
    Algum recurso criado **fora** do Terraform (por exemplo, uma instância criada pelo console nesta VPC) está impedindo. Apague esse recurso manualmente e rode `terraform destroy` de novo.

??? failure "O plan quer criar tudo de novo, mas já existe"
    A `key` do `backend.tf` está errada ou você está na pasta errada. Confira com `terraform state list`.

## Exercício

Mude o `user_data` para a página mostrar o seu nome, aplique e confira com `curl localhost` no Session Manager.

1. O que o plan mostra para a instância? Por quê?
2. Depois, destrua tudo.

??? success "Ver a solução"
    O plan mostra `~ update in-place` para o `user_data`, mas a página **não muda** sozinha: o `user_data` só roda na primeira vez que o servidor liga.

    Para o script rodar de novo, o servidor precisa ser recriado. Adicione no `aws_instance`:

    ```hcl
    user_data_replace_on_change = true
    ```

    Agora o plan mostra `-/+` (`forces replacement`): o servidor antigo é apagado e um novo é criado com o script novo. Espere uns 3 minutos e confira com `curl localhost`.

    Não esqueça: `terraform destroy`.

## Resumo

- Uma rede na AWS = VPC + subnet + internet gateway + tabela de rotas (+ associação).
- Security group sem regras de entrada + Session Manager = servidor acessível **sem nenhuma porta aberta**.
- `data` lê informações da AWS sem criar nada.
- `terraform destroy` apaga tudo na ordem certa, em um comando.

**Próximo passo:** [Módulos](modulos.md)
