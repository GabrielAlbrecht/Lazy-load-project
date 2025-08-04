# Lazy Load com JavaScript

Este é um projeto simples de **lazy loading** (carregamento preguiçoso) de imagens usando JavaScript puro e a API `IntersectionObserver`. Ele carrega imagens de animais populares à medida que o usuário rola a página, otimizando o desempenho e economizando largura de banda. Projeto feito com fins educacionais.

## Demonstração

![Demonstração do lazy-load](img-demo//Lazy-load-demo.png)

Imagens começam carregadas em baixa resolução e são substituídas automaticamente por versões de alta qualidade quando entram na tela.

## Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript (ES6)
- `IntersectionObserver API` para detectar quando a imagem entra na viewport.

## Como Funciona

1. As imagens são carregadas inicialmente com `w=10` (baixa resolução).
2. Quando uma imagem entra no campo de visão (viewport), o `IntersectionObserver` detecta.
3. O script troca o valor `w=10` por `w=1000` na URL, carregando a imagem em alta resolução.
4. A imagem observada é então desativada (`unobserve`) para evitar chamadas repetidas.

## Como Executar

1. Clone ou baixe este repositório.
2. Abra o arquivo `index.html` em qualquer navegador moderno.
3. Role a página para ver as imagens sendo carregadas dinamicamente em alta resolução.

## Créditos das Imagens

As imagens utilizadas são fornecidas via [Unsplash](https://unsplash.com), com parâmetros de URL para controle de qualidade e tamanho.

## Contato

- [LinkedIn](www.linkedin.com/in/gabriel-albrecht-280905314)
- [Instagram](https://www.instagram.com/dwizo.pdf/)