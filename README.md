# GitHub, AWS e Terraform na prática

Guia passo a passo de **GitHub, AWS e Terraform** para quem está começando do zero.

Site: https://dandanelli.github.io/github-aws-terraform/

O site é gerado com [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) a partir dos arquivos Markdown em `docs/`.

## Ver o wiki no seu computador

```bash
python3 -m venv .venv
source .venv/bin/activate        # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve
```

Abra http://127.0.0.1:8000. A página recarrega sozinha quando você salva um arquivo.

## Publicar no GitHub Pages

1. Suba este repositório para o GitHub.
2. No repositório, vá em **Settings → Pages** e, em **Source**, escolha **GitHub Actions**.
3. Cada push na branch `main` publica o site automaticamente (workflow em `.github/workflows/deploy.yml`).

## Escrevendo páginas novas

Use o [MODELO-DE-PAGINA.md](MODELO-DE-PAGINA.md) como ponto de partida e adicione a página no `nav` do `mkdocs.yml`.
