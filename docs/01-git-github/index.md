# Git e GitHub

Nesta etapa você cria sua conta, instala o Git e aprende o fluxo usado no dia a dia de qualquer time: **branch → commit → push → Pull Request → merge**.

## Os termos, em uma linha cada

| Termo | O que é |
|---|---|
| **Repositório** | Pasta de projeto com histórico de versões |
| **Commit** | Uma versão salva, com mensagem dizendo o que mudou |
| **Push / Pull** | Enviar commits para o GitHub / trazer commits do GitHub |
| **Clone** | Baixar um repositório do GitHub para o computador |
| **Branch** | Linha paralela de trabalho, para não mexer direto na `main` |
| **Pull Request (PR)** | Pedido para juntar uma branch na `main`, com revisão |

```mermaid
flowchart LR
    subgraph PC["Seu computador"]
        A["edita arquivos"] --> B["git add + git commit"]
    end
    subgraph GH["GitHub"]
        C["repositório"]
    end
    B -- "git push" --> C
    C -- "git pull" --> A
```

## Checklist da etapa

- [ ] [Criar sua conta](criar-conta.md)
- [ ] [Primeiro repositório (pelo site)](primeiro-repositorio.md)
- [ ] [Instalar o Git no computador](instalar-git.md)
- [ ] [Clonar, alterar e enviar](clonar-e-enviar.md)
- [ ] [Branches e Pull Requests](branches-e-pull-requests.md)

**Próximo passo:** [Criar sua conta](criar-conta.md)
