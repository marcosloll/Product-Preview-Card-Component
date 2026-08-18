# Product Preview Card Component

![Preview do projeto](./design/desktop-preview.jpg)

## Sobre o projeto

Este projeto é uma solução para o desafio **Product Preview Card Component** do [Frontend Mentor](https://www.frontendmentor.io/).

O objetivo foi recriar um card de produto utilizando HTML e CSS, buscando deixar o resultado o mais próximo possível do design de referência e adaptá-lo para diferentes tamanhos de tela.

Este foi um projeto importante para praticar principalmente organização de elementos com Flexbox e responsividade.

## Tecnologias utilizadas

* HTML5
* CSS3
* Flexbox
* Media Queries
* Google Fonts
* Git e GitHub

## O que aprendi

Durante o desenvolvimento deste projeto, pratiquei vários conceitos de HTML e CSS.

Um dos principais aprendizados foi entender melhor como funciona a relação entre elementos pais e filhos no Flexbox. Passei a separar melhor a responsabilidade de cada elemento, usando o elemento pai para organizar os filhos e as classes individuais para definir a aparência de cada item.

Também aprendi a trabalhar com imagens responsivas utilizando as tags `<picture>` e `<source>`, permitindo utilizar uma imagem diferente no desktop e no mobile.

Outros conceitos que pratiquei durante o desafio:

* `flex-direction`
* `justify-content`
* `align-items`
* `gap`
* `margin` e `padding`
* `object-fit`
* `display: block`
* pseudo-classe `:hover`
* breakpoints com `@media`
* uso das fontes Montserrat e Fraunces

## Principais dificuldades

Uma das maiores dificuldades foi organizar corretamente os elementos dentro do card, principalmente entender quando deveria estilizar o elemento pai e quando deveria estilizar cada filho separadamente.

Também tive dificuldade na adaptação da imagem entre desktop e mobile. Para resolver isso, utilizei `<picture>` e `<source>`, além de `object-fit: cover` para controlar melhor o preenchimento da imagem.

A responsividade também exigiu alguns ajustes para que o breakpoint do CSS e a troca da imagem acontecessem de forma consistente.

## Layout responsivo

O projeto possui dois layouts principais:

* **Mobile:** conteúdo organizado em coluna, com a imagem acima das informações.
* **Desktop:** imagem e informações posicionadas lado a lado.

O breakpoint utilizado separa o layout mobile do desktop em aproximadamente `768px`.

## Links

* **Repositório:** adicionar link do GitHub aqui
* **Site:** adicionar link do GitHub Pages aqui

## Autor

Desenvolvido por **Marcos Davy**.

Desafio disponibilizado por [Frontend Mentor](https://www.frontendmentor.io/).
