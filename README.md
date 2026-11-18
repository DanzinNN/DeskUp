# Nodo Eletrônicos

Front-end de uma loja virtual de eletrônicos, feito só com HTML e CSS. O site tem três telas: início, carrinho e perfil.

## Estrutura

```
Nodo Eletrônicos-Loja/
├── assets/
│   ├── css/          # folhas de estilo
│   └── img/          # imagens dos produtos e do site
├── home.html         # tela inicial: destaque, categorias e grade de produtos
├── carrinho.html     # tela do carrinho: itens, resumo, cupom e finalizar
├── perfil.html       # tela do perfil: dados do cliente e pedidos
└── README.md         # este arquivo
```

## Páginas

- **home.html (Início):** cabeçalho com busca, destaque, filtros por categoria e grade com 10 produtos.
- **carrinho.html (Carrinho):** lista de itens com controle de quantidade, resumo do pedido, cupom e botão de finalizar.
- **perfil.html (Perfil):** dados do cliente, endereço de entrega e histórico de pedidos.
- **Rodapé:** links, newsletter e formas de pagamento. Está só no Figma por enquanto.

## Como usar

1. Abra `home.html` em qualquer navegador moderno.
2. Use o menu para trocar entre Início, Carrinho e Perfil.
3. Para ver o carrinho com itens, adicione produtos na tela inicial.
4. Cupom de teste: `NODO10` (10% de desconto).

## Tecnologia

- HTML5 e CSS3, com variáveis CSS para as cores.
- JavaScript puro, sem bibliotecas.
- Fontes Space Grotesk e Inter (Google Fonts).
- Modo escuro automático pela preferência do sistema. Pode ser fixado com `data-theme="dark"` ou `data-theme="light"` no elemento `<html>`.
- Layout responsivo, adaptado para celular.

## Design no Figma

Arquivo: https://www.figma.com/design/sO7R48v8tHxvfJRnegMAXU

Tem as telas inicial, carrinho e perfil, com o tema escuro e o rodapé.

## Repositório

https://github.com/DanzinNN/NodoEletronicos

## Limitações

- Os dados são fictícios. Os produtos, preços e pedidos estão no código.
- Os produtos aparecem com siglas no lugar de fotos.
- Finalizar compra e salvar perfil só mostram uma mensagem. Não há backend nem pagamento.
- O Figma tem o rodapé e o tema escuro, mas as páginas HTML ainda não.
