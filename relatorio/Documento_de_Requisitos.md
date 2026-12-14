# Documento de Requisitos — AgroConecta

Disciplina de Interação Humano-Computador (IFMA — DCOMP), Avaliação II.
Problema 2: **Comercialização da produção da agricultura familiar**.

Este documento consolida os requisitos do AgroConecta a partir do que foi levantado nas
fases de Design Thinking (Entrega 1) e refinado durante a Prototipação (Entrega 2),
incluindo as funcionalidades adicionadas ao protótipo: **carrinho de compras**,
**favoritos** e **acessibilidade**.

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

### 3.1 Requisitos funcionais (RF)

| Código | Requisito | História de usuário | Status |
|---|---|---|---|
| RF01 | O produtor deve poder cadastrar um produto (nome, categoria, preço, unidade, descrição, disponibilidade) | US01 | Implementado |
| RF02 | O produtor deve poder compartilhar seus produtos pelo WhatsApp | US02 | Implementado |
| RF03 | O comprador deve poder visualizar produtos e filtrar por categoria | US03 | Implementado |
| RF04 | O produtor deve poder atualizar preço e disponibilidade rapidamente | US04 | Implementado |
| RF05 | O comprador deve poder adicionar produtos a um **carrinho de compras**, ajustar quantidades, remover itens e ver o total | US05 | Implementado |
| RF06 | O comprador deve poder finalizar o pedido do carrinho, combinando a entrega com os produtores pelo WhatsApp | US05 | Implementado (simulado) |
| RF07 | O comprador deve poder marcar e desmarcar produtos como **favoritos**, e filtrar a vitrine apenas pelos favoritos | US06 | Implementado |
| RF08 | O sistema deve indicar visualmente quando um produto foi adicionado ao carrinho ou aos favoritos | US05/US06 | Implementado |

### 3.2 Requisitos não funcionais (RNF)

| Código | Requisito | Status |
|---|---|---|
| RNF01 | Linguagem simples e direta, sem termos técnicos, considerando o baixo letramento digital do público | Implementado |
| RNF02 | Alvos de toque de no mínimo 44px, para uso confortável em celular por qualquer idade | Implementado |
| RNF03 | Contraste de cores adequado (mínimo 4,5:1 para texto comum) | Implementado |
| RNF04 | Categorias e status nunca dependem só da cor — sempre com ícone e texto | Implementado |
| RNF05 | O app não deve exigir cadastro complexo nem dependência de conexão de dados constante para o produtor divulgar produtos | Implementado |
| RNF06 | O protótipo não persiste dados entre sessões nem depende de banco de dados ou servidor (autorizado pelo enunciado da disciplina) | Implementado |
| RNF07 | O app deve ter um local único e visível de configurações de acessibilidade: aumentar tamanho do texto, alto contraste, leitura em voz alta (compatível com leitores de tela) e linguagem simples | Implementado (nesta tela) |
| RNF08 | O protótipo deve rodar direto no navegador, sem instalação, dentro da plataforma de Artifacts do Claude (Design Canvas) | Implementado |
| RNF09 | O app final (fora do protótipo) deve rodar como aplicativo para **smartphone (Android e iOS)**, com layout responsivo otimizado para tela de celular — o dispositivo mais usado pelo público-alvo | Planejado |
| RNF10 | O app deve funcionar de forma aceitável com conexão de internet instável/intermitente (comum em zona rural), sem travar nem perder dados já preenchidos | Planejado |

### 3.3 Ambiente de execução

- **Protótipo (Entrega 2):** navegador web, via link da plataforma de Artifacts do
  Claude (`https://claude.ai/artifact/...`); não requer instalação, conta ou servidor
  próprio. Funciona em desktop e também em navegador mobile, mas foi desenhado no
  formato de tela de smartphone (390×844px).
- **App final (fora do escopo desta entrega):** aplicativo nativo ou híbrido para
  **Android e iOS**, já que produtores e compradores do público-alvo usam
  predominantemente o celular (o mesmo motivo pelo qual o WhatsApp foi escolhido como
  canal de comunicação, em vez de e-mail ou de um sistema de mensagens próprio).
- **Backend/dados:** nesta entrega, nenhum — todo o estado é local a cada tela do
  protótipo (RNF06). Numa versão real, seria necessário um backend simples (cadastro de
  produtos e produtores) hospedado em nuvem, mas isso está fora do escopo da disciplina.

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

## 5. Como usar o sistema (fluxo de telas)

A navegação parte sempre da **Tela Inicial**, onde a pessoa escolhe se é Produtor ou
Comprador. A partir daí, o app segue dois fluxos independentes — resumidos no diagrama
abaixo e detalhados, tela a tela com prints do protótipo, nas seções seguintes.

```
                    Tela Inicial
                (escolher perfil)
                 /              \
        Sou Produtor          Sou Comprador
             |                      |
     Painel do Produtor         Vitrine de Produtos
      /      |       \              |       \
 Cadastrar Editar  Compartilhar  Detalhe   (favoritos/filtro
 Produto   Preço    no WhatsApp  do Produto  por categoria)
                                      |
                                 Adicionar ao Carrinho
                                      |
                              Carrinho de Compras
                                      |
                         Finalizar pedido pelo WhatsApp
```

(O mapa de navegação completo, em diagrama, está em `MapaNavegacao.dc.html`.)

### 5.1 Tela Inicial

![Tela Inicial](imagens/01-main.png)

A pessoa abre o app e escolhe um dos dois perfis — **Sou Produtor** ou **Sou
Comprador** — ou acessa a tela de **Acessibilidade** pelo link no rodapé.

### 5.2 Fluxo do Comprador

**Vitrine de Produtos** — tela inicial do comprador. Lista todos os produtos
disponíveis, com busca por categoria (Verduras, Frutas, Raízes, Derivados), o ícone de
carrinho (com contador de itens) e o coração de favoritos em cada produto.

![Vitrine de Produtos](imagens/02-vitrine.png)

**Detalhe do Produto** — aberta pelo botão "Ver" de qualquer item. Mostra descrição,
preço, categoria e dois botões de ação: **Adicionar ao carrinho** ou **Falar com o
produtor** (abre o WhatsApp).

![Detalhe do Produto](imagens/03-detalhe-produto.png)

**Carrinho de Compras** — aberta pelo ícone do carrinho no cabeçalho da Vitrine. Permite
ajustar a quantidade de cada item (+/−), remover produtos, ver o subtotal por item e o
total geral, e finalizar o pedido, que abre uma conversa de WhatsApp com cada produtor
para combinar entrega e pagamento (o app não processa pagamento).

![Carrinho de Compras](imagens/04-carrinho.png)

### 5.3 Fluxo do Produtor

**Painel do Produtor** — tela inicial do produtor, com a lista de produtos já
cadastrados, um interruptor rápido de "Disponível/Indisponível" em cada um, e os botões
**Editar** e **Compartilhar** por produto, além do botão **Cadastrar novo produto** no
topo.

![Painel do Produtor](imagens/05-painel-produtor.png)

**Cadastrar Produto** — formulário para adicionar um novo produto: foto, nome,
categoria, preço, unidade, descrição e disponibilidade.

![Cadastrar Produto](imagens/08-cadastrar-produto.png)

**Editar Preço/Disponibilidade** — aberta pelo botão "Editar" de um produto já
cadastrado. Permite atualizar rapidamente preço, unidade e se o produto está disponível
para venda.

![Editar Produto](imagens/06-editar-produto.png)

**Compartilhar no WhatsApp** — aberta pelo botão "Compartilhar". Mostra uma
pré-visualização da mensagem (nome, preço e link do produto) e o destino do envio
(grupo de clientes, status do WhatsApp ou um contato específico).

![Compartilhar no WhatsApp](imagens/07-compartilhar-whatsapp.png)

### 5.4 Acessibilidade

Acessível pelo ícone de acessibilidade no cabeçalho da Tela Inicial, da Vitrine e do
Painel do Produtor. Reúne em um único lugar as 4 opções descritas no RNF07 — aumentar
texto, alto contraste, leitura em voz alta e linguagem simples — todas funcionando de
verdade dentro desta tela (veja a tabela de RNF na seção 3.2).

![Tela de Acessibilidade](imagens/09-acessibilidade.png)

## 6. Rastreabilidade

| História de usuário | Onde está no protótipo |
|---|---|
| US01 — Produtor cadastra produtos | Tela "Cadastrar Produto" |
| US02 — Produtor compartilha pelo WhatsApp | Tela "Compartilhar no WhatsApp" |
| US03 — Comprador visualiza produtos e categorias | Telas "Vitrine" e "Detalhe do Produto" |
| US04 — Produtor atualiza preço/disponibilidade | Tela "Editar Preço/Disponibilidade" |
| US05 — Comprador usa o carrinho de compras | Telas "Vitrine", "Detalhe do Produto" (botão Adicionar ao carrinho) e "Carrinho de Compras" |
| US06 — Comprador marca favoritos | Telas "Vitrine" (chip Favoritos + ícone de coração) e "Detalhe do Produto" |
| RNF07 — Acessibilidade | Tela "Acessibilidade" (4 controles) e botões de texto maior/alto contraste em Vitrine, Painel do Produtor, Detalhe do Produto e Carrinho |

## 7. Próximos passos

- Validar o carrinho e os favoritos com produtores e compradores reais.
- Avaliar, na Avaliação 3, se o carrinho deve enviar um pedido por produtor (já que a
  entrega é combinada individualmente) em vez de um único pedido consolidado.
- Levar o alto contraste e o texto maior também para as telas de cadastro/edição do
  produtor (`ProdutorCadastrar.dc.html`, `ProdutorEditar.dc.html`,
  `ProdutorCompartilhar.dc.html`), que ainda não têm os botões.
- Unificar a leitura em voz alta num único lugar persistente, em vez de reimplementar
  os botões tela a tela (limitação de arquitetura: cada tela guarda seu próprio estado).
