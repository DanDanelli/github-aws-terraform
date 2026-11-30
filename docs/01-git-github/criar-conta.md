# Criar sua conta no GitHub

!!! abstract "Nesta página"
    - Criar uma conta gratuita no GitHub
    - Escolher um bom nome de usuário
    - Proteger a conta com verificação em duas etapas
    - Tempo estimado: 15 minutos

## Mão na massa

### 1. Escolha o nome de usuário antes de começar

!!! tip "Dicas para o nome de usuário"
    - Use algo profissional, como `brunosilva` ou `bruno-silva`. Evite `xXbrunoGamerXx`.
    - Só letras, números e hífen. Sem espaços nem acentos.
    - Você vai digitar esse nome muitas vezes, então prefira algo curto.
    - Dá para mudar depois, mas os links antigos podem quebrar.

### 2. Crie a conta

1. Acesse [github.com/signup](https://github.com/signup).
2. Digite seu **e-mail**. Use um e-mail pessoal que você vai ter para sempre, não o do trabalho.
3. Crie uma **senha** forte. Se você usa um gerenciador de senhas, deixe ele gerar.
4. Digite o **nome de usuário** que você escolheu.
5. Resolva o desafio de verificação (aquele "prove que você não é um robô").
6. O GitHub manda um **código para o seu e-mail**. Abra o e-mail e digite o código no site.
7. Se perguntarem sobre plano, escolha o **Free** (gratuito). Ele tem tudo o que você precisa.

Pronto: você deve estar vendo a página inicial do GitHub (o *dashboard*).

### 3. Ative a verificação em duas etapas (2FA)

A verificação em duas etapas pede, além da senha, um código que muda a cada 30 segundos no seu celular.
Mesmo que alguém descubra sua senha, não consegue entrar. O GitHub exige isso de quem envia código, então é melhor fazer agora.

1. Instale no celular um app autenticador: **Google Authenticator**, **Microsoft Authenticator** ou **Authy**.
2. No GitHub, clique na sua foto (canto superior direito) → **Settings**.
3. No menu da esquerda, clique em **Password and authentication**.
4. Clique em **Enable two-factor authentication**.
5. Escaneie o QR code com o app do celular e digite o código de 6 dígitos que aparecer.
6. O GitHub vai mostrar **códigos de recuperação**. Baixe e guarde em lugar seguro.

!!! danger "Guarde os códigos de recuperação"
    Se você perder o celular e não tiver esses códigos, **pode perder a conta para sempre**.
    Guarde o arquivo em um lugar seguro (um gerenciador de senhas é o ideal, ou impresso numa gaveta).

### 4. Deixe seu e-mail privado (recomendado)

Cada commit que você fizer leva o seu e-mail junto, e ele fica público. Para evitar spam:

1. Vá em **Settings → Emails**.
2. Marque **Keep my email addresses private**.
3. Logo abaixo, o GitHub mostra um e-mail no formato `12345678+seu-usuario@users.noreply.github.com`. **Anote esse e-mail**: vamos usar ele ao configurar o Git.

### 5. Complete o perfil (opcional, mas vale a pena)

Em **Settings → Public profile**, coloque uma foto, seu nome e uma frase curta sobre você.

## Erros comuns

??? failure "\"Username is not available\""
    Alguém já usa esse nome. Tente uma variação: com hífen, com sobrenome ou com uma inicial.

??? failure "O código de verificação não chegou no e-mail"
    Olhe a pasta de spam ou lixo eletrônico. Espere 2 minutos e peça para reenviar.

??? failure "O código do app autenticador não funciona"
    O relógio do celular precisa estar certo. Nas configurações do celular, ative **data e hora automáticas**.

## Exercício

Encontre o perfil de alguém que você conhece no GitHub (ou o seu próprio) e responda: quantos repositórios públicos essa pessoa tem?

??? success "Ver a solução"
    Acesse `github.com/nome-do-usuario`. O número aparece na aba **Repositories**, logo abaixo do nome da pessoa.

## Resumo

- A conta é gratuita e o nome de usuário vira parte do endereço dos seus projetos.
- Ative a verificação em duas etapas e guarde os códigos de recuperação.
- Deixe o e-mail privado e anote o e-mail `...@users.noreply.github.com`.

**Próximo passo:** [Primeiro repositório (pelo site)](primeiro-repositorio.md)
