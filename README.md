# Estilo Livre

Projeto de landing page para uma barbearia fictícia, desenvolvido com HTML5 e Bootstrap.

## Objetivo

Criar uma página comercial moderna, responsiva e visualmente atrativa, com as seções principais de uma barbearia: início, sobre, serviços, depoimentos e contato.

## Tecnologias utilizadas

- HTML5
- Bootstrap 5
- CSS customizado
- Sass

## Estrutura do projeto

```text
06-module-Barber-shop/
├── index.html
├── README.md
├── package.json
├── Css/
│   ├── custom.css
│   └── estilos/
│       └── custom.scss
├── node_modules/
└── img/
```

## Como executar

1. Abra o projeto em um navegador.
2. Se preferir rodar localmente com servidor, use qualquer servidor estático simples, por exemplo:

```bash
npx serve .
```

3. Acesse a URL indicada no terminal.

## Como compilar o Sass

Se você alterar o arquivo `Css/estilos/custom.scss`, compile novamente com:

```bash
npx sass Css/estilos/custom.scss Css/custom.css
```

## Observações

- O projeto utiliza Bootstrap via `node_modules`.
- A página foi criada para ser responsiva em diferentes tamanhos de tela.
- Os textos, serviços e dados são fictícios, conforme a proposta da atividade.
