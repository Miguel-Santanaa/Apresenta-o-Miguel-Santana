# Apresentação Profissional | Miguel Santana

Site pessoal de apresentação profissional, criado para ser enviado a recrutadores e usado em entrevistas de emprego. Reúne em uma única página a trajetória, os objetivos, a experiência e os cursos de Miguel Santana Ferreira Santos.

## Sobre o projeto

O objetivo é apresentar de forma clara, amigável e profissional quem é o Miguel, o que ele já faz e para onde quer crescer. O visual é leve, em tons de azul e amarelo, com cantos arredondados e animações suaves.

## Seções do site

- **Início:** apresentação, cargo e resumo da atuação atual, com os sistemas e portais que já utilizou (Salesforce, Inpart, Opmenexo e Gtplan) e a formação complementar.
- **Sobre mim:** quem é, objetivo profissional e planos para o futuro.
- **Experiência:** atuação na Johnson & Johnson MedTech, na área de Cotação (Commercial Operation / Commercial Excellence).
- **Escolaridade:** EMEF República do Panamá.
- **Cursos:** Fundação Bradesco e Sebrae.
- **Contato:** formas de falar com o Miguel.

## Recursos

- Layout responsivo, pensado primeiro para o celular.
- Tema claro e escuro, com botão para alternar e respeito à preferência do aparelho.
- Animações de entrada e de rolagem, que são desativadas para quem prefere movimento reduzido.
- Menu fixo no topo, que destaca a seção em que a pessoa está.
- Pode ser impresso ou salvo em PDF, com estilos próprios para impressão.
- Arquivo único, sem dependências para instalar.

## Tecnologias

- **HTML5:** estrutura e conteúdo.
- **CSS3:** variáveis de cor, Grid, Flexbox, transições e animações.
- **JavaScript:** alternância de tema, aparecimento dos elementos ao rolar e destaque do menu.
- **Fonte:** [Nunito](https://fonts.google.com/specimen/Nunito), carregada do Google Fonts.

## Estrutura

```
.
├── index.html   # site completo (HTML, CSS e JavaScript)
└── README.md    # este arquivo
```

## Como usar

Basta abrir o `index.html` em qualquer navegador. Para publicar na internet, é possível usar o GitHub Pages: em **Settings > Pages**, escolha a branch `main` e a pasta `/ (root)`.

## Como editar

- **Textos:** estão dentro da tag `<main>` do `index.html`.
- **Cores:** ficam no início do arquivo, na regra `:root`, em variáveis como `--accent`, `--sun` e `--bg`.
- **Novos cursos:** copie um item `<li><b>...</b><span>...</span></li>` da lista de cursos e troque o texto.

## Privacidade

O arquivo inclui a marcação `noindex`, que pede aos buscadores que não listem a página. Ela não impede o acesso de quem tiver o link.

## Autor

Miguel Santana Ferreira Santos
