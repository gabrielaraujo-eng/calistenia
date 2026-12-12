# CALISTENIA

![Banner do CALISTENIA](assets/calistenia-banner.png)

![Top Language](https://img.shields.io/github/languages/top/gabrielaraujo-eng/calistenia)
![Languages Count](https://img.shields.io/github/languages/count/gabrielaraujo-eng/calistenia)
![Code Size](https://img.shields.io/github/languages/code-size/gabrielaraujo-eng/calistenia)
![Repository Size](https://img.shields.io/github/repo-size/gabrielaraujo-eng/calistenia)
![Deploy Status](https://github.com/gabrielaraujo-eng/calistenia/actions/workflows/pages.yml/badge.svg)

Plataforma local-first para avaliação, biblioteca e progressão de habilidades na calistenia.

O CALISTENIA ajuda o praticante a registrar habilidades, consultar critérios de execução e acompanhar quais progressões fazem sentido para o nível atual. A interface funciona sem conta, sem backend e sem dependências externas: os dados ficam no `LocalStorage` do navegador.

## Funcionalidades

- Dashboard com índice geral, inventário e progresso por categoria;
- autoavaliação de habilidades com quatro estados;
- biblioteca de movimentos com ficha, requisitos e progressões sugeridas;
- inventário pessoal com pesquisa, filtros e estados visuais;
- registro de tempo, repetições, qualidade técnica e observações;
- exercícios auxiliares e alertas de segurança;
- glossário pesquisável de termos técnicos;
- perfil local com objetivo, experiência e frequência;
- exportação e importação dos dados em JSON;
- tema escuro e tema claro;
- HTML semântico, metadados sociais, canonical, sitemap, robots e JSON-LD;
- layout responsivo para celular, tablet e computador.

## Tecnologias

- HTML5 semântico;
- CSS3 com Grid, Flexbox, variáveis e responsividade;
- JavaScript puro (Vanilla JS);
- SVG para o ícone e o banner do projeto;
- LocalStorage para persistência local;
- GitHub Pages para hospedagem.

Não há React, Vue, Angular, TypeScript, Bootstrap, Tailwind, Node.js, PHP, banco de dados ou API obrigatória.

## Estrutura

```text
calistenia/
├── .github/workflows/pages.yml
├── assets/calistenia-banner.png
├── assets/icon.png
├── css/style.css
├── js/app.js
├── 404.html
├── index.html
├── robots.txt
├── sitemap.xml
└── README.md
```

## Execução

Abra o `index.html` no navegador. Como o projeto não possui backend nem dependências, ele também pode ser servido por qualquer hospedagem estática.

## Publicação

O deploy é feito pelo GitHub Actions na branch `main`, usando GitHub Pages. URL esperada:

<https://gabrielaraujo-eng.github.io/calistenia/>

## Privacidade e limites

O CALISTENIA não coleta dados nem envia avaliações para um servidor. Limpar os dados do navegador ou trocar de dispositivo pode remover o inventário local; use a exportação JSON para fazer uma cópia. As orientações são educacionais e não substituem avaliação de um profissional de educação física ou saúde.

## Créditos

Projeto desenvolvido por **Gabriel Lúcio de Araújo** — [@gabrielaraujo-eng](https://github.com/gabrielaraujo-eng).
