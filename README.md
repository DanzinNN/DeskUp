# DeskUp

Front-end de uma loja virtual de acessórios para escritório, feito só com HTML e CSS. O site tem quatro telas: início, carrinho, login e cadastro.

> Empresa fictícia. Os produtos, preços e avaliações são exemplos.

## Estrutura

```
trabalho de web/
├── index.html                 # tela inicial: banner e grade de 10 produtos
├── login.html                 # tela de login
├── cadastro.html              # tela de cadastro
├── carrinho.html              # tela do carrinho: itens, resumo, cupom e finalizar (ainda não criada)
├── style.css                  # estilos de todas as telas (cores em variáveis CSS)
└── README.md
```

## Páginas

- **index.html (Início):** barra lateral com logo, menu e botões de conta; banner "Acessórios inteligentes para o seu escritório"; grade com 10 produtos, cada um com selo de desconto (quando há), avaliação, preço e botão "Adicionar ao carrinho"; rodapé.
- **carrinho.html (Carrinho):** lista de itens com controle de quantidade, resumo do pedido, campo de cupom e botão "Finalizar compra". A tela está desenhada no Figma, mas ainda não existe em HTML.
- **login.html (Login):** formulário com e-mail, senha, opção "Lembrar de mim" e link "Esqueci a senha".
- **cadastro.html (Cadastro):** formulário com nome, e-mail, senha, confirmação de senha e aceite dos termos.

## Como usar

1. Abra `index.html` em qualquer navegador moderno.
2. Use a barra lateral (no celular, a barra fica no topo) para ir ao início, ao login ou ao cadastro.
3. As telas se adaptam a tablet e celular (quebras em 900 px, 700 px e 420 px).

## Tecnologia

- HTML5 e CSS3, sem JavaScript.
- Cores definidas como variáveis CSS em `:root` (fundo preto, dourado e tons de cinza).
- Fonte Poppins, carregada do Google Fonts.
- Tema escuro fixo, que é a identidade visual da marca.

## Design no Figma

Arquivo: https://www.figma.com/design/cVSctY2YCbFr1HJLOCl2EX

Tem o guia de estilos (paleta de cores e tipografia), a home em desktop e mobile, login, cadastro e carrinho. As fotos dos produtos no Figma são placeholders.

## Limitações

- O HTML aponta para `imagens/produtoN.svg`, mas a pasta correta é `tsi_deskup_imagens_svg/`, e os nomes dos arquivos são outros. Por isso, as fotos dos produtos não aparecem como estão no código.
- O botão "Adicionar ao carrinho" não faz nada: não há JavaScript nem carrinho.
- A página `carrinho.html` ainda não foi criada. Por isso, o link do carrinho na barra lateral ainda não existe no site.
- Os formulários de login e cadastro não validam nem enviam dados. O link "Esqueci a senha" é apenas um marcador (`#`).
- Os links "Promoções", "Mais vendidos", "Sobre nós" e "Contato" ainda não levam a páginas próprias.
