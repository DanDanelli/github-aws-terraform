# Clonar, alterar e enviar

!!! abstract "Nesta página"
    - Baixar um repositório do GitHub para o seu computador (`clone`)
    - O ciclo do dia a dia: editar, `add`, `commit`, `push`
    - Trazer mudanças do GitHub para o computador (`pull`)
    - Tempo estimado: 40 minutos
    - Pré-requisito: [Instalar o Git](instalar-git.md) e o `meu-primeiro-repo` da página [Primeiro repositório](primeiro-repositorio.md)

## O ciclo

Agora os commits saem do seu computador. O ciclo é sempre o mesmo:

```mermaid
flowchart LR
    A["1. Editar<br/>arquivos"] --> B["2. git add<br/>(escolher o que entra)"]
    B --> C["3. git commit<br/>(salvar a versão)"]
    C --> D["4. git push<br/>(enviar ao GitHub)"]
    D -.-> A
```

!!! info "Por que existe o `git add` antes do `commit`?"
    Pense numa foto de grupo. O `git add` é chamar as pessoas para a foto; o `git commit` é tirar a foto.
    Assim você escolhe exatamente quais mudanças entram em cada commit, mesmo que tenha mexido em vários arquivos.

## Mão na massa

!!! note "Mensagens em português"
    Se o seu sistema estiver em português, o Git pode mostrar as mensagens em português. O significado é o mesmo dos exemplos abaixo.

### 1. Copie o endereço do repositório

1. No GitHub, abra o seu `meu-primeiro-repo`.
2. Clique no botão verde **Code**.
3. Na aba **HTTPS**, copie o endereço. Ele é parecido com `https://github.com/seu-usuario/meu-primeiro-repo.git`.

### 2. Clone o repositório

**Clonar** é baixar o repositório inteiro, com todo o histórico, para o seu computador.

```bash
cd ~/projetos
git clone https://github.com/seu-usuario/meu-primeiro-repo.git
```

O que você deve ver:

```
Cloning into 'meu-primeiro-repo'...
remote: Enumerating objects: 9, done.
...
Receiving objects: 100% (9/9), done.
```

Entre na pasta e veja os arquivos:

```bash
cd meu-primeiro-repo
ls
```

```
README.md  anotacoes.txt
```

São os mesmos arquivos que você criou pelo site. Veja o histórico também:

```bash
git log --oneline
```

```
a1b2c3d (HEAD -> main, origin/main) Adiciona segunda anotação
e4f5a6b Cria arquivo de anotações
c7d8e9f Adiciona descrição ao README
0a1b2c3 Initial commit
```

Cada linha é um commit. O código no começo (`a1b2c3d`) é o identificador único dele. O seu vai ser diferente.

### 3. Abra a pasta no VS Code

=== "Windows"

    ```bash
    code .
    ```

    O ponto (`.`) significa "esta pasta".

=== "Mac"

    Abra o VS Code e vá em **File → Open Folder...** e escolha `projetos/meu-primeiro-repo`.

    !!! tip "Para usar `code .` no Mac"
        No VS Code, aperte ++cmd+shift+p++, digite **shell command** e escolha **Shell Command: Install 'code' command in PATH**. Depois disso, `code .` funciona no terminal.

### 4. Edite um arquivo

No VS Code, abra o `README.md` e adicione uma linha na lista "O que já aprendi":

```markdown
- Clonar um repositório para o meu computador
```

Salve com ++ctrl+s++ (Windows) ou ++cmd+s++ (Mac).

### 5. Veja o que mudou (`git status` e `git diff`)

Volte para o terminal:

```bash
git status
```

```
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
        modified:   README.md
```

O Git percebeu que o `README.md` mudou, mas ele ainda **não está na foto**. Para ver exatamente o que mudou:

```bash
git diff
```

```diff
+- Clonar um repositório para o meu computador
```

Linhas com `+` foram adicionadas; com `-`, removidas. (Aperte ++q++ para sair, se a tela não voltar sozinha.)

!!! tip "Rode `git status` o tempo todo"
    Ele é o seu GPS. Antes e depois de cada comando, `git status` mostra em que situação você está.

### 6. Prepare e salve a versão (`git add` e `git commit`)

```bash
git add README.md
git status
```

```
Changes to be committed:
        modified:   README.md
```

Agora o arquivo está pronto para entrar no commit. Faça o commit com uma mensagem (`-m`):

```bash
git commit -m "Adiciona clone na lista de aprendizados"
```

```
[main 9f8e7d6] Adiciona clone na lista de aprendizados
 1 file changed, 1 insertion(+)
```

### 7. Envie para o GitHub (`git push`)

O commit está salvo **só no seu computador**. Para mandar para o GitHub:

```bash
git push
```

```
To https://github.com/seu-usuario/meu-primeiro-repo.git
   a1b2c3d..9f8e7d6  main -> main
```

Abra o repositório no navegador e atualize a página: a sua linha nova está lá, e o commit aparece no histórico.

### 8. O caminho contrário (`git pull`)

Às vezes a mudança acontece no GitHub (outra pessoa, ou você mesmo pelo site). Para trazer para o computador:

1. No GitHub, edite o `anotacoes.txt` pelo site, adicione uma linha e faça o commit.
2. No terminal:

    ```bash
    git pull
    ```

    ```
    Updating 9f8e7d6..1a2b3c4
    Fast-forward
     anotacoes.txt | 1 +
     1 file changed, 1 insertion(+)
    ```

3. Abra o `anotacoes.txt` no VS Code: a linha nova está lá.

!!! warning "Regra de ouro"
    Sempre rode `git pull` **antes** de começar a trabalhar. Assim você parte da versão mais recente e evita conflitos.

### Resumo dos comandos

| Comando | O que faz |
|---|---|
| `git clone <endereço>` | Baixa um repositório do GitHub (só uma vez por projeto) |
| `git status` | Mostra o que mudou e em que situação você está |
| `git diff` | Mostra exatamente quais linhas mudaram |
| `git add <arquivo>` | Coloca o arquivo "na foto" do próximo commit |
| `git add .` | Coloca **todos** os arquivos alterados na foto |
| `git commit -m "mensagem"` | Salva a versão no seu computador |
| `git push` | Envia seus commits para o GitHub |
| `git pull` | Traz commits do GitHub para o seu computador |
| `git log --oneline` | Mostra o histórico resumido |

## Erros comuns

??? failure "`fatal: not a git repository`"
    Você não está dentro da pasta do repositório. Rode `pwd` para ver onde está e use `cd` para entrar em `meu-primeiro-repo`.

??? failure "`nothing to commit, working tree clean`"
    Não há mudanças para salvar. Você salvou o arquivo no VS Code? (Um círculo branco na aba do arquivo indica que ele não foi salvo.)

??? failure "`nothing added to commit but untracked files present`"
    Você criou um arquivo novo, mas esqueceu do `git add`. Rode `git add nome-do-arquivo` e tente o commit de novo.

??? failure "`! [rejected] main -> main (fetch first)`"
    O GitHub tem commits que você ainda não tem no computador. Rode `git pull` e depois `git push` de novo.

??? failure "`Authentication failed` ou `Permission denied`"
    O computador não está conectado à sua conta. Rode `gh auth status`; se não estiver logado, rode `gh auth login` (veja [Instalar o Git](instalar-git.md#5-conecte-o-computador-a-sua-conta-do-github)).

??? failure "Rodei `git commit` sem o `-m` e abriu um editor"
    O Git quer que você escreva a mensagem ali. Escreva a mensagem na primeira linha, salve e feche:

    - **VS Code:** salve (++ctrl+s++) e feche a aba.
    - **nano:** aperte ++ctrl+o++, ++enter++ e depois ++ctrl+x++.
    - **vim:** aperte ++esc++, digite `:wq` e ++enter++.

## Exercício

Faça o ciclo completo sozinho:

1. Crie um arquivo novo chamado `links.md` com um link de que você goste.
2. Faça o commit e envie para o GitHub.
3. Confirme no navegador que o arquivo apareceu.

??? success "Ver a solução"
    Crie o arquivo pelo VS Code (**File → New File**, salve como `links.md`) e depois:

    ```bash
    git status                 # links.md aparece como "untracked"
    git add links.md
    git commit -m "Adiciona arquivo de links"
    git push
    ```

## Resumo

- `git clone` baixa o repositório uma vez. Depois, você só usa `pull` e `push`.
- O ciclo é: **editar → `git add` → `git commit` → `git push`**.
- `git status` é o seu GPS: use sempre.
- Comece o dia com `git pull`.

**Próximo passo:** [Branches e Pull Requests](branches-e-pull-requests.md)
