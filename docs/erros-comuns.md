# Erros comuns

Todos os erros que aparecem nas páginas do wiki, reunidos em um lugar. Use ++ctrl+f++ (ou ++cmd+f++ no Mac) e cole um pedaço da mensagem de erro.

!!! tip "Antes de tudo"
    1. **Leia a mensagem inteira.** Muitas vezes ela já diz o comando que resolve.
    2. **Rode `pwd`** para ver onde você está, e **`git status`** para ver em que situação o repositório está.
    3. Ainda travado? Mande para quem te ajuda **o comando que rodou e a mensagem completa**.

## Terminal

| Mensagem | O que significa | Como resolver |
|---|---|---|
| `command not found` / `não é reconhecido como um comando` | O comando foi digitado errado ou o programa não está instalado | Confira a digitação. Se acabou de instalar, feche e abra o terminal |
| `No such file or directory` | A pasta ou arquivo não existe onde você está | `pwd` para ver onde está, `ls` para ver o que existe |
| Terminal "travado" | Um comando está rodando ou esperando algo | ++ctrl+c++ cancela |
| Tela estranha, não consigo sair (vim) | Você caiu no editor `vim` | ++esc++, digite `:q!` e ++enter++ |

## Git e GitHub

| Mensagem | O que significa | Como resolver |
|---|---|---|
| `fatal: not a git repository` | Você não está dentro de um repositório | `cd` para a pasta do projeto |
| `nothing to commit, working tree clean` | Não há mudanças para salvar | Salvou o arquivo no editor? |
| `nothing added to commit but untracked files present` | Arquivo novo sem `git add` | `git add nome-do-arquivo` |
| `! [rejected] main -> main (fetch first)` | O GitHub tem commits que você não tem | `git pull` e depois `git push` |
| `The current branch X has no upstream branch` | Primeira vez enviando essa branch | `git push -u origin nome-da-branch` |
| `Authentication failed` / `Permission denied` | O computador não está logado no GitHub | `gh auth status`; se preciso, `gh auth login` |
| `Your local changes would be overwritten by checkout` | Mudanças não salvas ao trocar de branch | Faça o commit antes de trocar |
| `CONFLICT (content): Merge conflict in ...` | Duas versões mudaram a mesma linha | Veja [E se der conflito?](01-git-github/branches-e-pull-requests.md#e-se-der-conflito) |

## AWS

| Mensagem | O que significa | Como resolver |
|---|---|---|
| "Meu recurso sumiu" | Você está olhando outra região ou outra conta | Confira conta e região no canto superior direito do console (`eu-west-1`) |
| `Error loading SSO Token` / `Token has expired` / `SSO session ... has expired` | Sessão do SSO não iniciada ou expirada | `aws sso login` |
| `Unable to locate credentials` | O terminal não sabe qual profile usar | `export AWS_PROFILE=sandbox` ou `--profile sandbox` |
| `The config profile (...) could not be found` | Nome de profile errado | `aws configure list-profiles` |
| `AccessDenied ... explicit deny in a service control policy` | Regra da landing zone (SCP) | Não é erro seu. Confira região e tags; se precisar, fale com quem administra |
| `BucketAlreadyExists` | Nome de bucket já usado por alguém no mundo | Escolha um nome mais único |
| A sandbox não aparece no portal | Seu usuário não tem acesso liberado | Fale com quem administra a landing zone |

## Terraform

| Mensagem | O que significa | Como resolver |
|---|---|---|
| `No valid credential sources found` / erro de SSO | Sessão do SSO expirada ou `AWS_PROFILE` vazio | `aws sts get-caller-identity`; se falhar, `aws sso login` |
| `Error: No configuration files` | Você está na pasta errada | `pwd` e `cd` para a pasta do exercício |
| `Required plugins are not installed` / `Module not installed` | Faltou rodar o init | `terraform init` |
| `Backend configuration changed` / `Backend initialization required` | O `backend.tf` foi criado ou mudou | `terraform init` (ou `terraform init -migrate-state`) |
| `No value for required variable` | Variável obrigatória sem valor | Confira o `terraform.tfvars` na pasta |
| `Unsupported argument` / `Reference to undeclared ...` | Nome de campo, variável ou recurso errado | Confira a digitação e a documentação do recurso |
| `Error acquiring the state lock` | Outra execução está usando o state | Espere; se tiver certeza de que nada roda, `terraform force-unlock ID` |
| O plan quer **apagar** algo que você não esperava | `key` do backend errada, pasta errada ou mudança que força recriação | **Não aplique.** Confira `terraform state list` e procure `forces replacement` no plan |
| `AccessDenied ... service control policy` | Regra da landing zone | Confira região e tags no `default_tags`; se precisar, fale com quem administra |

## GitHub Actions

| Mensagem | O que significa | Como resolver |
|---|---|---|
| Os checks não aparecem no PR | Arquivo do workflow no lugar errado ou com erro | Caminho exato: `.github/workflows/terraform.yml`; veja a aba **Actions** |
| `Invalid workflow file` | Erro de indentação no YAML | 2 espaços por nível, nunca tab; a mensagem diz a linha |
| Passo `terraform fmt` falhou | Arquivo fora do padrão de formatação | `terraform fmt -recursive`, commit e push |
| tflint: `declared but not used` | Variável declarada e não usada | Use a variável ou apague a declaração |
| tflint: `is an invalid value as instance_type` | Tipo de instância que não existe | Corrija o `instance_type` (ex.: `t3.micro`) |
| Pasta nova sem check | Pasta fora da matrix | Adicione na lista `pasta:` do workflow |

