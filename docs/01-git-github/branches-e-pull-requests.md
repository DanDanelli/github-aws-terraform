# Branches e Pull Requests

!!! abstract "Nesta página"
    - O que é uma branch e por que não se trabalha direto na `main`
    - Criar uma branch, enviar e abrir um Pull Request
    - Juntar (fazer *merge*) o Pull Request e limpar a casa
    - Tempo estimado: 40 minutos
    - Pré-requisito: [Clonar, alterar e enviar](clonar-e-enviar.md)

## O fluxo

Cada mudança nasce numa **branch**, vira um **Pull Request** para revisão e, aprovada, entra na `main` com um **merge**.

```mermaid
gitGraph
    commit id: "Initial commit"
    commit id: "Adiciona descrição"
    branch adiciona-hobbies
    checkout adiciona-hobbies
    commit id: "Adiciona hobbies"
    commit id: "Corrige typo"
    checkout main
    merge adiciona-hobbies id: "Merge do PR"
    commit id: "Próximo trabalho"
```

!!! tip "Por que isso importa para o resto do curso"
    Todo o código Terraform que você escrever vai passar por este fluxo. Na etapa 4, o GitHub vai até conferir o seu código automaticamente a cada PR.

## Mão na massa

Vamos continuar no `meu-primeiro-repo`.

### 1. Parta da versão mais recente

```bash
cd ~/projetos/meu-primeiro-repo
git switch main
git pull
```

### 2. Crie uma branch

```bash
git switch -c adiciona-hobbies
```

```
Switched to a new branch 'adiciona-hobbies'
```

O `-c` significa *create* (criar). Confira em qual branch você está:

```bash
git branch
```

```
* adiciona-hobbies
  main
```

O asterisco (`*`) mostra a branch atual.

!!! tip "Bons nomes de branch"
    Curtos, em minúsculas, com hífen, dizendo o que você vai fazer: `adiciona-hobbies`, `corrige-titulo`, `cria-bucket-s3`.

### 3. Faça suas mudanças e commits

No VS Code, crie o arquivo `hobbies.md`:

```markdown
# Meus hobbies

- Futebol
- Videogame
```

Depois, o ciclo que você já conhece:

```bash
git add hobbies.md
git commit -m "Adiciona lista de hobbies"
```

### 4. Envie a branch para o GitHub

A primeira vez que você envia uma branch nova, o comando é um pouco maior:

```bash
git push -u origin adiciona-hobbies
```

O `-u origin adiciona-hobbies` diz: "crie essa branch também no GitHub e lembre a ligação entre elas". Nas próximas vezes, nessa branch, basta `git push`.

### 5. Abra o Pull Request

1. Abra o repositório no GitHub. Vai aparecer uma faixa amarela: **adiciona-hobbies had recent pushes**.
2. Clique em **Compare & pull request**.
3. Confira no topo: **base: `main`** ← **compare: `adiciona-hobbies`**. Ou seja, "levar as mudanças de `adiciona-hobbies` para a `main`".
4. Preencha:
    - **Título:** `Adiciona lista de hobbies`
    - **Descrição:** explique o que fez e por quê. Ex.: `Cria o arquivo hobbies.md com meus hobbies, para treinar branches e PRs.`
5. Clique em **Create pull request**.

!!! tip "Pelo terminal também dá"
    ```bash
    gh pr create --fill
    ```
    O `--fill` usa a mensagem do commit como título e descrição.

### 6. Revise o Pull Request

Na página do PR, clique na aba **Files changed**. Ela mostra todas as mudanças em verde e vermelho, como no histórico de commits.

Em um time, é aqui que outra pessoa lê seu código, deixa comentários e aprova. Para treinar, peça para alguém olhar o seu PR, ou passe o mouse sobre uma linha, clique no **+** azul e deixe um comentário você mesmo.

### 7. Faça o merge

1. Volte para a aba **Conversation**.
2. Clique em **Merge pull request** → **Confirm merge**.
3. Clique em **Delete branch**. A branch já cumpriu seu papel; o histórico continua guardado na `main`.

Abra a página principal do repositório: o `hobbies.md` agora está na `main`.

### 8. Atualize o seu computador

O merge aconteceu no GitHub. O seu computador ainda não sabe disso:

```bash
git switch main
git pull
git branch -d adiciona-hobbies
```

O último comando apaga a branch local, que não é mais necessária.

### O fluxo completo, resumido

```bash
git switch main && git pull           # 1. parte da versão mais recente
git switch -c nome-da-branch          # 2. cria a branch
# ... edita arquivos ...
git add . && git commit -m "mensagem" # 3. salva a versão
git push -u origin nome-da-branch     # 4. envia
# 5. abre o PR no GitHub, revisa e faz o merge
git switch main && git pull           # 6. atualiza o computador
git branch -d nome-da-branch          # 7. limpa a casa
```

Esse é o fluxo usado em praticamente todas as empresas. Vale a pena repetir até ficar automático.

## E se der conflito?

Um **conflito** acontece quando duas branches mudam **a mesma linha** do mesmo arquivo. O Git não sabe qual versão manter e pede para você decidir.

O arquivo fica assim:

```
<<<<<<< HEAD
- Futebol
=======
- Basquete
>>>>>>> outra-branch
```

- Entre `<<<<<<<` e `=======` está uma versão; entre `=======` e `>>>>>>>`, a outra.
- Edite o arquivo deixando como deve ficar (pode ser uma, a outra ou as duas) e **apague as três linhas de marcação**.
- Depois: `git add arquivo` e `git commit`.

O VS Code ajuda: ele mostra botões como **Accept Current Change**, **Accept Incoming Change** e **Accept Both Changes** em cima do conflito.

!!! tip "Como evitar conflitos"
    Faça `git pull` com frequência, mantenha as branches curtas (poucos dias) e faça o merge logo.

## Erros comuns

??? failure "`fatal: The current branch X has no upstream branch`"
    É a primeira vez que você envia essa branch. Use `git push -u origin nome-da-branch` (o próprio erro mostra o comando certo).

??? failure "Fiz commits na `main` sem querer, era para ser numa branch"
    Se ainda **não** fez push: crie a branch a partir de onde você está (`git switch -c nome-da-branch`), envie a branch e abra o PR normalmente. Depois, volte a `main` para o estado do GitHub:

    ```bash
    git switch main
    git reset --hard origin/main
    ```

    !!! danger "Cuidado com `reset --hard`"
        Ele apaga mudanças que não estão em nenhum commit. Só use depois de confirmar que seus commits estão salvos na branch nova (`git log --oneline nome-da-branch`).

??? failure "Não aparece a faixa amarela \"Compare & pull request\""
    Ela some depois de um tempo. Vá na aba **Pull requests** → **New pull request**, escolha a sua branch em **compare** e continue normalmente.

??? failure "`error: Your local changes would be overwritten by checkout`"
    Você tem mudanças não salvas e tentou trocar de branch. Faça o commit delas antes (ou descarte com `git restore nome-do-arquivo`, se não precisar delas).

## Exercício

Faça o fluxo completo sozinho, do começo ao fim:

1. Crie uma branch `atualiza-readme`.
2. No `README.md`, adicione "Criar branches e Pull Requests" na lista "O que já aprendi".
3. Envie, abra o PR, faça o merge e apague a branch.
4. Atualize a `main` no seu computador e confira com `git log --oneline` que o seu commit está lá.

??? success "Ver a solução"
    ```bash
    git switch main && git pull
    git switch -c atualiza-readme
    # edite o README.md no VS Code e salve
    git add README.md
    git commit -m "Adiciona branches e PRs aos aprendizados"
    git push -u origin atualiza-readme
    ```

    No GitHub: **Compare & pull request** → **Create pull request** → **Merge pull request** → **Confirm merge** → **Delete branch**.

    ```bash
    git switch main
    git pull
    git branch -d atualiza-readme
    git log --oneline
    ```

    No topo do `git log` aparece um commit `Merge pull request #2 from seu-usuario/atualiza-readme`.

## Resumo

- Nunca trabalhe direto na `main`: crie uma branch para cada mudança.
- O Pull Request é o pedido para juntar a branch na `main`, com revisão.
- Depois do merge: `git switch main`, `git pull` e apague a branch.
- Conflito não é erro grave: é o Git pedindo para você escolher qual versão fica.

🎉 **Você terminou a etapa de Git e GitHub!** Você já sabe o fluxo que é usado no dia a dia de times de tecnologia no mundo todo.

**Próximo passo:** [AWS](../02-aws/index.md)
