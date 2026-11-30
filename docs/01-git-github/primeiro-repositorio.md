# Primeiro repositório (pelo site)

!!! abstract "Nesta página"
    - Criar um repositório no GitHub
    - Editar um arquivo e fazer seu primeiro commit, tudo pelo navegador
    - Ver o histórico de versões
    - Tempo estimado: 20 minutos
    - Pré-requisito: [Criar sua conta](criar-conta.md)

## Mão na massa

### 1. Crie o repositório

1. No GitHub, clique no **+** no canto superior direito → **New repository**.
2. Preencha:

    | Campo | O que colocar |
    |---|---|
    | **Repository name** | `meu-primeiro-repo` |
    | **Description** | `Meu primeiro repositório no GitHub` |
    | **Public / Private** | **Public** (assim você pode mostrar para outras pessoas) |
    | **Add a README file** | **Marque esta opção** |

3. Clique em **Create repository**.

Você vai cair na página do repositório, com um arquivo chamado `README.md`.

### 2. Edite o README

1. Clique no arquivo `README.md`.
2. Clique no ícone de **lápis** (Edit this file), no canto direito.
3. Abaixo da primeira linha, escreva algo como:

    ```markdown
    Este é o repositório onde estou aprendendo Git e GitHub.

    ## O que já aprendi

    - Criar uma conta no GitHub
    - Criar um repositório
    ```

4. Clique na aba **Preview** para ver como fica formatado.

### 3. Faça seu primeiro commit

1. Clique no botão verde **Commit changes...**
2. No campo da mensagem, escreva: `Adiciona descrição ao README`
3. Deixe marcado **Commit directly to the `main` branch**.
4. Clique em **Commit changes**.

Parabéns: você acabou de fazer um **commit**, ou seja, salvou uma versão do projeto com uma mensagem explicando o que mudou.

!!! tip "Como escrever boas mensagens de commit"
    Imagine completar a frase "Este commit...". Exemplos bons: `Adiciona seção de contato`, `Corrige erro de digitação no título`.
    Exemplos ruins: `alterações`, `asdf`, `final`. Daqui a um mês você não vai lembrar o que eles significam.

### 4. Veja o histórico

1. Volte para a página principal do repositório (clique no nome dele no topo).
2. Acima da lista de arquivos, clique em **commits** (aparece com um ícone de relógio e um número).

Você vai ver dois commits: o `Initial commit` (criado junto com o repositório) e o seu `Adiciona descrição ao README`.
Clique no seu commit: o GitHub mostra em **verde** as linhas adicionadas e em **vermelho** as removidas.

**Esse é o superpoder do Git:** para sempre, você sabe o que mudou, quando e por quem.

### 5. Crie um arquivo novo

1. Na página principal do repositório, clique em **Add file → Create new file**.
2. No nome, digite `anotacoes.txt`.
3. No conteúdo, escreva qualquer coisa, por exemplo `Hoje aprendi o que é um commit.`
4. Clique em **Commit changes...**, escreva a mensagem `Cria arquivo de anotações` e confirme.

## Erros comuns

??? failure "Não acho o botão de lápis para editar"
    Você precisa estar **dentro** do arquivo (clicou nele) e logado na sua conta. Em telas pequenas, o lápis pode estar escondido no menu **...**.

??? failure "Criei o repositório sem marcar \"Add a README file\""
    Sem problema. A página vai mostrar instruções de terminal. Ignore-as por enquanto e clique no link **creating a new file**, ou em **Add file → Create new file**, e crie um arquivo chamado `README.md`.

## Exercício

No `meu-primeiro-repo`:

1. Edite o `anotacoes.txt` e adicione uma segunda linha.
2. Faça o commit com uma boa mensagem.
3. Abra o histórico e encontre exatamente qual linha você adicionou.

??? success "Ver a solução"
    1. Clique em `anotacoes.txt` → lápis → escreva a nova linha.
    2. **Commit changes...** → mensagem como `Adiciona segunda anotação` → **Commit changes**.
    3. Na página do repositório, clique em **commits** → clique no seu commit mais recente. A linha nova aparece em verde, com um `+` no começo.

## Resumo

- Um repositório é uma pasta de projeto com histórico.
- Um commit é uma versão salva, sempre com uma mensagem que explica a mudança.
- O histórico mostra cada mudança em verde (adicionado) e vermelho (removido).
- Até aqui, tudo foi feito pelo site. Agora vamos fazer o mesmo pelo seu computador.

**Próximo passo:** [Instalar o Git no computador](instalar-git.md)
