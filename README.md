# landing-pages

Páginas de demonstração usadas na prospecção. Cada landing page fica em uma pasta própria, sem build, sem CDN e sem dependência externa. O GitHub Pages publica a raiz do repositório.

**Índice:** https://yurilimadev.github.io/landing-pages/

## Estrutura

```
.
├── index.html              # índice das páginas
├── robots.txt              # noindex para todas as páginas
├── .nojekyll               # serve arquivos como estão
└── arquitetas-fortaleza/   # uma pasta por landing page
    ├── index.html
    └── README.md
```

## Páginas

| Pasta | Página | Estado |
|---|---|---|
| `arquitetas-fortaleza/` | Estúdio de arquitetura em Fortaleza | demonstração |

## Adicionar uma landing page

1. Crie a pasta com o slug da página: `minha-pagina/index.html`.
2. Coloque todos os assets dentro da pasta, com caminhos relativos. Nada de CDN nem arquivo fora da pasta.
3. Adicione um card no `index.html` da raiz e uma linha na tabela acima.
4. Abra pull request para `main`. O Pages publica sozinho.

## Regras

- **Demonstração é demonstração.** Conteúdo de exemplo leva a faixa "DEMONSTRAÇÃO" no topo e `<meta name="robots" content="noindex, nofollow">` no `<head>`.
- **Não inventar prova.** Sem depoimento, nota ou número de cliente real sem autorização.
- **Autocontida.** Uma pasta precisa funcionar sozinha, offline, em qualquer servidor estático.
- **Sem dado de cliente no repositório.** Público por padrão, então nada de telefone, e-mail ou documento real.

## Origem

A página `arquitetas-fortaleza/` foi importada do VPS em `~/prospeccao/demos/arquitetas-fortaleza` (04/12/2026). A partir daqui, a versão publicada é esta. Se o demo no VPS mudar, traga a mudança manualmente — não sobrescreva a pasta com `rsync`, senão o `noindex` e o README somem.

## Publicar

O Pages está configurado para a branch `main`, pasta raiz. Para conferir:

```bash
gh api repos/yurilimadev/landing-pages/pages --jq '.status'
```

Para publicar manualmente uma página nova:

```bash
git checkout main
git pull
git add .
git commit -m "lp: minha-pagina"
git push
```
