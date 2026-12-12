# CALISTENIA

Plataforma local-first para avaliação, biblioteca e progressão de habilidades na calistenia.

O projeto foi criado para quem quer entender o próprio nível, registrar habilidades dominadas e encontrar o próximo passo de treino com mais contexto. A interface funciona sem conta, sem backend e sem dependências externas: os dados ficam no `LocalStorage` do navegador.

## Funcionalidades

- Dashboard com índice geral, inventário e progresso por categoria;
- autoavaliação de habilidades com quatro estados;
- biblioteca de movimentos com ficha, pré-requisitos e progressões sugeridas;
- inventário pessoal com filtros e estados visuais;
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
- SVG para o ícone e ilustração visual;
- LocalStorage para persistência local;
- GitHub Pages para hospedagem.

Não há React, Vue, Angular, TypeScript, Bootstrap, Tailwind, Node.js, PHP, banco de dados ou API obrigatória.

## Estrutura

```text
calistenia/
├── .github/workflows/pages.yml
├── assets/icon.svg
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

O deploy é feito automaticamente pelo GitHub Actions na branch `main`, usando GitHub Pages. URL esperada:

<https://gabrielaraujo-eng.github.io/calistenia/>

## Privacidade e limites

O CALISTENIA não coleta dados nem envia avaliações para um servidor. Limpar os dados do navegador ou trocar de dispositivo pode remover o inventário local; use a exportação JSON para fazer uma cópia. As orientações são educacionais e não substituem avaliação de um profissional de educação física ou saúde.

## Autoria

Desenvolvido por **Gabriel Lúcio de Araújo** · [github.com/gabrielaraujo-eng](https://github.com/gabrielaraujo-eng)
