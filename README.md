# RGALVÃO SEGURANÇA ELETRÔNICA

App PWA de orçamentos e gestão financeira (orçamentos, clientes, financeiro, dashboard e PDF), com PIN, cadastro da empresa, logo opcional, margem de lucro geral e por item e menu lateral.

Site estático, sem build e sem CDN: tudo está nesta pasta. Os dados ficam no navegador de cada aparelho; use "Exportar backup" no app para guardar uma cópia.

## Publicar no GitHub Pages

1. Mantenha o `index.html` na raiz do repositório.
2. Em *Settings > Pages*, escolha *Deploy from a branch*, a branch `main` e a pasta `/ (root)`.
3. O site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Estrutura

```
index.html            página
css/                  estilos (style.css e tailwind.css)
js/app.js             lógica do app
js/logo.js            logo R Galvão
js/vendor/            gráficos e gerador de PDF
manifest.webmanifest  nome e ícones da instalação
sw.js                 service worker
icon-*.png            ícones
```
