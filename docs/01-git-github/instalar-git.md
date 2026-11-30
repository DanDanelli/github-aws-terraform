# Instalar o Git no computador

!!! abstract "Nesta página"
    - Instalar o VS Code (editor), o Git e o GitHub CLI
    - Dizer ao Git quem você é
    - Conectar o seu computador à sua conta do GitHub
    - Tempo estimado: 30 minutos
    - Pré-requisito: [Criar sua conta](criar-conta.md)

## O que vamos instalar

| Programa | Para que serve |
|---|---|
| **VS Code** | Editor de texto feito para código. É onde você vai escrever e editar arquivos. |
| **Git** | O programa que guarda o histórico de versões. |
| **GitHub CLI** (`gh`) | Faz o login no GitHub pelo terminal de um jeito fácil. |

## Mão na massa

Escolha o seu sistema nas abas abaixo. As abas das próximas páginas mudam juntas.

### 1. Instale o VS Code

1. Acesse [code.visualstudio.com](https://code.visualstudio.com/) e baixe a versão para o seu sistema.
2. Instale como qualquer outro programa.

=== "Windows"

    Durante a instalação, marque a opção **Add "Open with Code" action** (os dois checkboxes). Assim você pode clicar com o botão direito numa pasta e abrir no VS Code.

=== "Mac"

    Arraste o **Visual Studio Code** para a pasta **Aplicativos**.

### 2. Instale o Git e o GitHub CLI

=== "Windows"

    **Git:**

    1. Acesse [git-scm.com/downloads/win](https://git-scm.com/downloads/win) e baixe o instalador **64-bit**.
    2. Abra o instalador e vá clicando em **Next**. Os padrões estão bons, **com duas exceções**:
        - Na tela **Choosing the default editor used by Git**, escolha **Use Visual Studio Code as Git's default editor**.
        - Na tela **Adjusting the name of the initial branch**, escolha **Override the default branch name** e deixe `main`.
    3. Clique em **Install** e depois em **Finish**.

    **GitHub CLI:**

    1. Acesse [cli.github.com](https://cli.github.com/) e clique em **Download for Windows**.
    2. Instale clicando em **Next** até o fim.

    !!! warning "Feche e abra o terminal de novo"
        Programas instalados só aparecem em terminais abertos **depois** da instalação.
        A partir de agora, use o **Git Bash** (procure por ele no menu Iniciar).

=== "Mac"

    No Mac vamos usar o **Homebrew**, um "instalador de programas" pelo terminal.

    1. Abra o Terminal e cole este comando (ele é longo mesmo):

        ```bash
        /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
        ```

    2. Ele vai pedir a **senha do seu Mac**. Ao digitar, nada aparece na tela: isso é normal, é por segurança. Digite e aperte ++enter++.
    3. Se aparecer uma pergunta sobre **Command Line Tools**, aceite. Pode demorar alguns minutos.
    4. **Importante:** no final, o instalador mostra uma seção **Next steps** com dois ou três comandos. Copie e rode esses comandos exatamente como aparecem. Sem eles, o comando `brew` não vai funcionar.
    5. Feche e abra o Terminal. Depois instale o Git e o GitHub CLI:

        ```bash
        brew install git gh
        ```

### 3. Confira se deu certo

```bash
git --version
gh --version
```

O que você deve ver (os números podem ser diferentes):

```
git version 2.47.1
gh version 2.63.0 (2024-11-27)
```

Se aparecer `command not found`, feche o terminal, abra de novo e tente outra vez.

### 4. Diga ao Git quem você é

Todo commit leva um nome e um e-mail. Configure uma vez e o Git lembra para sempre.
Troque os valores entre aspas pelos seus. No e-mail, use o `...@users.noreply.github.com` que você anotou em [Criar sua conta](criar-conta.md#4-deixe-seu-e-mail-privado-recomendado).

```bash
git config --global user.name "Bruno Silva"
git config --global user.email "12345678+seu-usuario@users.noreply.github.com"
git config --global init.defaultBranch main
```

=== "Windows"

    O editor já foi configurado no instalador. Nada a fazer aqui.

=== "Mac"

    Configure o `nano` como editor do Git. Ele é bem mais simples que o padrão (o `vim`, famoso por ninguém conseguir sair dele):

    ```bash
    git config --global core.editor nano
    ```

Confira o que ficou salvo:

```bash
git config --global --list
```

O que você deve ver (entre outras linhas):

```
user.name=Bruno Silva
user.email=12345678+seu-usuario@users.noreply.github.com
init.defaultbranch=main
```

### 5. Conecte o computador à sua conta do GitHub

O GitHub precisa saber que é **você** quem está enviando os arquivos. O `gh` resolve isso:

```bash
gh auth login
```

Ele vai fazer algumas perguntas. Use as setas ++arrow-up++ ++arrow-down++ para escolher e ++enter++ para confirmar:

| Pergunta | Responda |
|---|---|
| Where do you use GitHub? | **GitHub.com** |
| What is your preferred protocol for Git operations on this host? | **HTTPS** |
| Authenticate Git with your GitHub credentials? | **Yes** |
| How would you like to authenticate GitHub CLI? | **Login with a web browser** |

Depois disso:

1. O terminal mostra um código de 8 caracteres, tipo `ABCD-1234`. Copie.
2. Aperte ++enter++ e o navegador abre.
3. Cole o código, clique em **Authorize** e confirme com o seu 2FA.

Confira se deu certo:

```bash
gh auth status
```

O que você deve ver:

```
github.com
  ✓ Logged in to github.com account seu-usuario (keyring)
```

## Erros comuns

??? failure "`brew: command not found` (Mac)"
    Você pulou os comandos da seção **Next steps** no final da instalação do Homebrew. Rode o instalador de novo: ele mostra os comandos outra vez no final.

??? failure "`git: command not found` ou `'git' não é reconhecido` (Windows)"
    Feche **todas** as janelas de terminal e abra o **Git Bash** de novo. Se continuar, reinstale o Git.

??? failure "O terminal abriu uma tela estranha e não consigo sair"
    Provavelmente você caiu no editor `vim`. Aperte ++esc++, digite `:q!` e aperte ++enter++.
    Depois configure um editor mais simples (passo 4).

??? failure "Errei o nome ou o e-mail no `git config`"
    É só rodar o mesmo comando de novo com o valor certo. O novo substitui o antigo.

## Exercício

Sem olhar esta página, responda rodando comandos: qual nome e qual e-mail o seu Git vai colocar nos commits? Você está logado no GitHub?

??? success "Ver a solução"
    ```bash
    git config --global user.name
    git config --global user.email
    gh auth status
    ```

## Resumo

- VS Code é o editor, Git guarda o histórico e `gh` conecta você ao GitHub.
- `git config --global` diz ao Git seu nome e e-mail (só precisa fazer uma vez).
- `gh auth login` conecta o seu computador à sua conta.

**Próximo passo:** [Clonar, alterar e enviar](clonar-e-enviar.md)
