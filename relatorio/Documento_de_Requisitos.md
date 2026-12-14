# Documento de Requisitos — AgroConecta

Disciplina de Interação Humano-Computador (IFMA — DCOMP), Avaliação II.
Problema 2: **Comercialização da produção da agricultura familiar**.

Este documento consolida os requisitos do AgroConecta a partir do que foi levantado nas
fases de Design Thinking (Entrega 1) e refinado durante a Prototipação (Entrega 2),
incluindo as novas funcionalidades adicionadas ao protótipo: **carrinho de compras** e
**favoritos**.

## 1. Visão geral

O AgroConecta é um aplicativo que aproxima agricultores familiares de compradores,
facilitando a divulgação dos produtos (via WhatsApp) e a visualização de produtos,
categorias, carrinho e favoritos pelo lado do comprador.

## 2. Perfis de usuário (personas)

| Perfil | Persona | Necessidade principal |
|---|---|---|
| Produtor | José Carlos | Divulgar e vender seus produtos sem depender de ferramentas complexas |
| Comprador | Maria de Jesus | Encontrar produtos frescos, comparar, guardar favoritos e comprar direto do produtor |

## 3. Requisitos

Todos os requisitos — funcionais e não funcionais — reunidos em uma única tabela:

| Código | Tipo | Requisito | História de usuário | Status |
|---|---|---|---|---|
| RF01 | Funcional | O produtor deve poder cadastrar um produto (nome, categoria, preço, unidade, descrição, disponibilidade) | US01 | Implementado |
| RF02 | Funcional | O produtor deve poder compartilhar seus produtos pelo WhatsApp | US02 | Implementado |
| RF03 | Funcional | O comprador deve poder visualizar produtos e filtrar por categoria | US03 | Implementado |
| RF04 | Funcional | O produtor deve poder atualizar preço e disponibilidade rapidamente | US04 | Implementado |
| RF05 | Funcional | O comprador deve poder adicionar produtos a um **carrinho de compras**, ajustar quantidades, remover itens e ver o total | US05 (novo) | Implementado |
| RF06 | Funcional | O comprador deve poder finalizar o pedido do carrinho, combinando a entrega com os produtores pelo WhatsApp | US05 (novo) | Implementado (simulado) |
| RF07 | Funcional | O comprador deve poder marcar e desmarcar produtos como **favoritos**, e filtrar a vitrine apenas pelos favoritos | US06 (novo) | Implementado |
| RF08 | Funcional | O sistema deve indicar visualmente quando um produto foi adicionado ao carrinho ou aos favoritos | US05/US06 (novo) | Implementado |
| RNF01 | Não funcional | Linguagem simples e direta, sem termos técnicos, considerando o baixo letramento digital do público | — | Implementado |
| RNF02 | Não funcional | Alvos de toque de no mínimo 44px, para uso confortável em celular por qualquer idade | — | Implementado |
| RNF03 | Não funcional | Contraste de cores adequado (mínimo 4,5:1 para texto comum) | — | Implementado |
| RNF04 | Não funcional | Categorias e status nunca dependem só da cor — sempre com ícone e texto | — | Implementado |
| RNF05 | Não funcional | O app não deve exigir cadastro complexo nem dependência de conexão de dados constante para o produtor divulgar produtos | — | Implementado |
| RNF06 | Não funcional | O protótipo não persiste dados entre sessões nem depende de banco de dados ou servidor (autorizado pelo enunciado da disciplina) | — | Implementado |
| RNF07 | Não funcional | O app deve ter um local único e visível de configurações de acessibilidade: aumentar tamanho do texto, alto contraste, leitura em voz alta (compatível com leitores de tela) e linguagem simples | — | Implementado (nesta tela) |

### Novas funcionalidades desta rodada

- **Carrinho de compras (RF05–RF06):** o comprador acumula produtos de diferentes
  produtores no carrinho, ajusta a quantidade de cada item, vê o subtotal por produto e o
  total geral, e finaliza o pedido — que, fiel ao conceito do AgroConecta, não processa
  pagamento no app: apenas prepara o contato com cada produtor pelo WhatsApp para combinar
  entrega e pagamento.
- **Favoritos (RF07–RF08):** pensada para compradores que compram dos mesmos produtores
  com frequência, permite marcar produtos com um ícone de coração na Vitrine e no Detalhe
  do Produto, e filtrar a lista só pelos favoritos — reduzindo o tempo de busca em visitas
  recorrentes.

Essas duas funcionalidades foram escolhidas porque aprofundam a jornada do **comprador**
(US03), que na Entrega 2 cobria apenas visualização — sem elas, o comprador via os produtos
mas não tinha como reuni-los numa compra única nem voltar rápido aos que mais usa.

> A tela "Acessibilidade" do protótipo (acessível pelo ícone no cabeçalho da Tela
> Inicial, da Vitrine e do Painel do Produtor) já tem os 4 controles funcionando de
> verdade **dentro dela mesma**: "Aumentar texto" aumenta o tamanho das letras da tela,
> "Alto contraste" troca as cores para fundo escuro/texto branco, "Linguagem simples"
> troca as descrições por versões mais curtas, e "Leitura em voz alta" mostra um aviso
> confirmando que a tela seria lida por um leitor de tela do aparelho (a leitura em si
> depende do sistema operacional, não do protótipo). A limitação é de arquitetura, não de
> escopo: cada tela do protótipo guarda seu próprio estado, então levar o mesmo ajuste a
> outra tela significa implementá-lo de novo, localmente, nela. Isso já foi feito na
> **Vitrine** (`CompradorHome.dc.html`), no **Painel do Produtor**
> (`ProdutorPainel.dc.html`), no **Detalhe do Produto** (`CompradorProduto.dc.html`) e
> no **Carrinho** (`CompradorCarrinho.dc.html`): todas ganharam os botões "Texto maior"
> e "Alto contraste" logo abaixo do cabeçalho, com efeito real sobre cards, textos,
> botões e campos daquela tela.

## 4. Escopo e limitações do protótipo

- O protótipo é **horizontal**: cobre a largura das duas jornadas (Produtor e Comprador),
  mas a profundidade de cada funcionalidade é simulada (sem persistência real, sem backend).
- O carrinho de compras usa dados de demonstração (itens pré-carregados) para evidenciar o
  fluxo de ajustar quantidade, remover item e finalizar pedido; em uma versão futura, os
  itens viriam do que o comprador realmente adicionou durante a navegação.
- Pagamento online está fora do escopo: a proposta do AgroConecta é aproximar produtor e
  comprador, não processar transações financeiras.

## 5. Rastreabilidade

| História de usuário | Onde está no protótipo |
|---|---|
| US01 — Produtor cadastra produtos | Tela "Cadastrar Produto" |
| US02 — Produtor compartilha pelo WhatsApp | Tela "Compartilhar no WhatsApp" |
| US03 — Comprador visualiza produtos e categorias | Telas "Vitrine" e "Detalhe do Produto" |
| US04 — Produtor atualiza preço/disponibilidade | Tela "Editar Preço/Disponibilidade" |
| US05 — Comprador usa o carrinho de compras (novo) | Telas "Vitrine", "Detalhe do Produto" (botão Adicionar ao carrinho) e "Carrinho de Compras" |
| US06 — Comprador marca favoritos (novo) | Telas "Vitrine" (chip Favoritos + ícone de coração) e "Detalhe do Produto" |
| RNF07 — Acessibilidade (novo) | Tela "Acessibilidade" (4 controles) e botões de texto maior/alto contraste em Vitrine, Painel do Produtor, Detalhe do Produto e Carrinho |

## 6. Próximos passos

- Validar o carrinho e os favoritos com produtores e compradores reais.
- Avaliar, na Avaliação 3, se o carrinho deve enviar um pedido por produtor (já que a
  entrega é combinada individualmente) em vez de um único pedido consolidado.
- Levar o alto contraste e o texto maior também para as telas de cadastro/edição do
  produtor (`ProdutorCadastrar.dc.html`, `ProdutorEditar.dc.html`,
  `ProdutorCompartilhar.dc.html`), que ainda não têm os botões.
- Unificar a leitura em voz alta num único lugar persistente, em vez de reimplementar
  os botões tela a tela (limitação de arquitetura: cada tela guarda seu próprio estado).
