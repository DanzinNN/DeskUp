# DeskUp

Front-end de uma loja virtual de acessórios para escritório, feito só com HTML e CSS. O site tem três telas: início, carrinho e perfil.

> Empresa fictícia. Os produtos, preços e avaliações são exemplos.

## Estrutura

```
DeskUp/
├── assets/
│   ├── css/          # folhas de estilo (ainda vazia)
│   └── img/          # fotos dos produtos e logo
├── home.html         # tela inicial: banner e grade de produtos
├── carrinho.html     # tela do carrinho: itens, resumo, cupom e finalizar
├── perfil.html       # tela do perfil: dados do cliente e pedidos
└── README.md
```

Estado atual: os três arquivos HTML e a pasta `assets/css/` ainda estão vazios. O layout de cada tela está no Figma.

## Páginas

- **home.html (Início):** cabeçalho com logo, menu lateral e botões de Login e Cadastrar; banner "Acessórios inteligentes para o seu escritório"; grade com 10 produtos, cada um com selo de desconto (quando há), avaliação, preço e botão "Adicionar ao carrinho"; rodapé.
- **carrinho.html (Carrinho):** lista de itens com controle de quantidade, resumo do pedido, campo de cupom e botão "Finalizar compra".
- **perfil.html (Perfil):** dados do cliente e histórico de pedidos. Ainda não foi desenhada no Figma.

## Como usar

1. Abra `home.html` em qualquer navegador moderno.
2. Use o menu lateral (no celular, o menu fica no topo) para ir ao início, ao carrinho e ao perfil.
3. As telas devem se adaptar a tablet e celular.

## Tecnologia

- HTML5 e CSS3, sem JavaScript.
- Cores definidas como variáveis CSS em `:root` (fundo preto, dourado e tons de cinza).
- Fonte Poppins, carregada do Google Fonts.
- Tema escuro fixo, que é a identidade visual da marca.

## Design no Figma

Arquivo: https://www.figma.com/design/cVSctY2YCbFr1HJLOCl2EX

Tem o guia de estilos (paleta de cores e tipografia), a home em desktop e mobile, login, cadastro e carrinho. No Figma, as fotos dos produtos são placeholders; as imagens reais estão em `assets/img/`.

## Imagens

- `assets/img/foto_produto01` a `foto_produto10`: fotos dos 10 produtos. Os produtos 01 a 06, 09 e 10 estão com fundo transparente em PNG. Os produtos 07 (luminária) e 08 (hub USB-C) mantêm o fundo original, porque são fotos.
- `assets/img/logo_sidebar_deskup.png`: logo da barra lateral, em PNG com fundo transparente.
- `assets/img/logo_deskup.svg`: logo em SVG.

## Limitações

- As páginas HTML e a folha de estilo ainda não foram escritas.
- O botão "Adicionar ao carrinho" não faz nada: não há JavaScript nem carrinho.
- Os nomes das páginas de login e cadastro existem no Figma, mas não fazem parte da estrutura atual do projeto.
- Os links "Promoções", "Mais vendidos", "Sobre nós" e "Contato" ainda não levam a páginas próprias.
