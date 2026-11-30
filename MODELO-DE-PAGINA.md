# Modelo de página

Copie este arquivo para dentro de `docs/` e siga a estrutura. Cada página ensina **uma coisa só**.

````markdown
# Título curto (o que a pessoa vai conseguir fazer)

!!! abstract "Nesta página"
    - O que você vai aprender (1 a 3 itens)
    - Tempo estimado: X minutos
    - Pré-requisito: [página anterior](link.md)

## Por que isso importa (opcional)

Só quando não for óbvio: duas ou três frases dizendo qual problema isso resolve.
O leitor já sabe para que servem as ferramentas; o foco é o passo a passo.

## Mão na massa

Passos numerados. Cada comando em um bloco próprio, seguido da saída esperada.

```bash
comando aqui
```

O que você deve ver:

```
saída esperada
```

## Erros comuns

??? failure "mensagem de erro exatamente como aparece"
    Por que acontece e como resolver.

## Exercício

Um desafio pequeno que usa o que foi ensinado.

??? success "Ver a solução"
    Passo a passo da solução.

## Resumo

- 3 a 5 bullets com o essencial.

**Próximo passo:** [Nome da próxima página](proxima.md)
````
