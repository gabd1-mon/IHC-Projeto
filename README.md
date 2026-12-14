# IHC — Projeto AgroConecta

Disciplina de Interação Humano Computador (IFMA — DCOMP), Avaliação II.
Problema 2: **Comercialização da produção da agricultura familiar**.

AgroConecta é um app simples que aproxima agricultores familiares de compradores,
facilitando a divulgação dos produtos (via WhatsApp) e a visualização de produtos e
categorias pelo comprador.

## Protótipo

O protótipo de alta fidelidade (hi-fi), interativo e navegável, foi construído em um
canvas de telas (artboards) da plataforma de Artifacts do Claude. Para navegar de
verdade entre as telas, use o link abaixo (o código-fonte das telas também está
disponível em [`prototipo/`](./prototipo) como referência/documentação, mas depende do
runtime da plataforma, então não roda como site estático neste repositório):

**Link do protótipo (navegável):** https://claude.ai/artifact/2w84xCyPbfzVsRNE8jK7z2

### Telas

| Tela | Arquivo | História de usuário |
|---|---|---|
| Tela Inicial (escolher perfil) | `Main.dc.html` | — |
| Vitrine (Comprador) | `CompradorHome.dc.html` | US03 |
| Detalhe do Produto | `CompradorProduto.dc.html` | US03 |
| Painel do Produtor | `ProdutorPainel.dc.html` | US04 (toggle rápido) |
| Cadastrar Produto | `ProdutorCadastrar.dc.html` | US01 |
| Editar Preço/Disponibilidade | `ProdutorEditar.dc.html` | US04 |
| Compartilhar no WhatsApp | `ProdutorCompartilhar.dc.html` | US02 |
| Carrinho de Compras | `CompradorCarrinho.dc.html` | US05 (novo) |
| Acessibilidade (local das opções) | `Acessibilidade.dc.html` | RNF07 (novo) |
| Mapa de Navegação (diagrama) | `MapaNavegacao.dc.html` | — |

## Documento de Requisitos

Requisitos funcionais e não funcionais (incluindo US05, US06 e RNF07) em uma única
tabela, com rastreabilidade por história de usuário e, principalmente, um passo a passo
de **como usar o sistema** — o fluxo de telas do Produtor e do Comprador, cada uma com
print do protótipo — em
[`relatorio/Documento_de_Requisitos.md`](./relatorio/Documento_de_Requisitos.md).

## Relatório

O relatório único, combinando a Entrega 1 (Design Thinking: Empatia, Definição e
Ideação) e a Entrega 2 (Prototipação: tipo de protótipo e justificativa, mapa de
navegação, cobertura das histórias de usuário, acessibilidade e contribuição da
equipe), está em
[`relatorio/Relatorio_IHC_AgroConecta_Completo.md`](./relatorio/Relatorio_IHC_AgroConecta_Completo.md).

## Apresentação

Slides da apresentação (dividida em 3 partes, uma por integrante, com um slide sobre
o carrinho de compras e os favoritos, e um slide novo sobre a Acessibilidade):

**Link dos slides:** https://claude.ai/artifact/TCypvWEk2UTz6GEfVSNTjp

O código-fonte de cada slide também está em
[`apresentacao/`](./apresentacao) como referência/documentação (mesma ressalva do
protótipo: depende do runtime da plataforma de Artifacts, não roda como site estático
aqui).

O roteiro de fala de cada parte está em
[`relatorio/Falas_Apresentacao.md`](./relatorio/Falas_Apresentacao.md).

## Arquivo compactado do projeto

Todo o conteúdo deste repositório (protótipo, apresentação, relatório e este README)
também está disponível compactado em um único arquivo:
[`AgroConecta-Projeto-Completo.zip`](./AgroConecta-Projeto-Completo.zip).

## Equipe

- Gabriel Davi Monteiro Pinheiro
- João Pedro Araújo Franca
- Albino de Barros Castro Neto
