# Entrega 2 — Prototipação (AgroConecta)

*Adicione esta seção ao documento único, após a Entrega 1 (Design Thinking).*

> ⚠️ O enunciado define a entrega como 26/11/2026. Verifiquem com a professora se o
> prazo da Equipe ainda está em aberto antes de submeter.

## 1. Fidelidade e tipo de protótipo (horizontal, vertical ou evolutivo)

Optamos por um **protótipo computacional de alta fidelidade (hi-fi), do tipo
HORIZONTAL**, implementado em código (HTML/CSS/JS, em uma ferramenta de canvas de
design equivalente a um protótipo feito no Figma), interativo e navegável.

**Por que hi-fi:** a Entrega 2 exige aparência próxima de um app real e navegação e
interações funcionando — um wireframe de baixa fidelidade não atende a esse
requisito, e o público-alvo (produtores com baixo letramento digital e compradores
urbanos) só consegue avaliar usabilidade de forma realista diante de cores,
tipografia e componentes parecidos com os de um app de verdade.

**Por que horizontal (e não vertical ou evolutivo):** o objetivo desta entrega é
demonstrar a **largura** do produto — todo o mapa de navegação, as duas personas
(produtor e comprador) e as quatro user stories de prioridade alta — para que a
Avaliação 3 possa validar os fluxos completos com usuários reais. Por isso o
protótipo cobre *todas* as telas e trocas de tela, mas a **profundidade** de cada
funcionalidade é simulada: os cadastros, edições e o envio pelo WhatsApp têm
interações reais na tela (formulário, toggle, confirmação), porém não persistem
dados entre sessões nem dependem de banco de dados ou servidor, como autorizado pelo
enunciado. Um protótipo vertical (uma única jornada completa e profunda) deixaria de
cobrir o lado comprador ou o produtor; um evolutivo (código de produção reaproveitado
depois) teria custo e prazo incompatíveis com esta fase do projeto, que ainda será
revalidada e pode mudar após a Avaliação 3.

## 2. Mapa de navegação

O protótipo tem 7 telas, organizadas em duas jornadas (Produtor e Comprador) a partir
de uma tela inicial de escolha de perfil:

```
Tela Inicial
 ├── Comprador: Vitrine (US03) → Detalhe do Produto (US03)
 │         (Detalhe → Vitrine: botão Voltar no cabeçalho)
 └── Produtor: Painel do Produtor
           ├── Cadastrar Produto (US01) → volta ao Painel
           ├── Editar Preço/Disponibilidade (US04) → volta ao Painel
           └── Compartilhar no WhatsApp (US02) → volta ao Painel
```

Todas as telas, exceto a Tela Inicial, têm um ícone **← Voltar** no cabeçalho que
retorna para a tela anterior da mesma trilha — por isso o mapa mostra avanço (seta
cheia) e retorno (seta pontilhada/botão voltar) entre as telas.

Um diagrama visual completo do mapa de navegação foi incluído como uma tela adicional
dentro do próprio protótipo (abaixo das telas do app, no canvas).

## 3. Cobertura das histórias de usuário de prioridade alta

| História | Onde está no protótipo |
|---|---|
| **US01** — Produtor cadastra seus produtos | Tela "Cadastrar Produto": formulário com foto, nome, categoria, preço, unidade, descrição e disponibilidade; ao salvar, mostra confirmação e retorna ao Painel. |
| **US02** — Produtor compartilha os produtos pelo WhatsApp | Tela "Compartilhar no WhatsApp": pré-visualização da mensagem pronta e escolha de destino (grupo de clientes, status, contato); botão "Compartilhar no WhatsApp" confirma o envio. |
| **US03** — Comprador visualiza os produtos e categorias | Tela "Vitrine": lista de produtos com filtro por categoria (Verduras, Frutas, Raízes, Derivados); tela "Detalhe do Produto": informações completas e contato com o produtor. |
| **US04** — Produtor atualiza preços e disponibilidade | Toggle rápido de disponibilidade direto na lista do Painel, e tela dedicada "Editar Preço/Disponibilidade" com campo de preço e chave de disponibilidade, com confirmação ao salvar. |

## 4. Acessibilidade

O público-alvo do problema (produtores com baixo letramento digital e também
compradores em geral, incluindo pessoas idosas) orientou decisões de design:

- **Linguagem simples**: textos curtos e diretos ("Cadastrar novo produto", "Falar
  com o produtor"), sem termos técnicos.
- **Alvos de toque grandes**: todos os botões principais têm pelo menos 44–56px de
  altura (recomendação mínima de toque), inclusive os botões de ação dentro das
  listas (Editar, Compartilhar, Ver).
- **Contraste adequado**: texto escuro (#22301C) sobre fundos claros (#FAF8F3/#fff)
  e botões com fundo sólido e texto claro, evitando textos finos sobre fundos
  coloridos.
- **Categoria nunca depende só da cor**: cada categoria de produto tem um ícone e um
  rótulo em texto (Verduras, Frutas, Raízes, Derivados), além da cor do cartão —
  importante para quem tem dificuldade de distinguir cores.
- **Elementos reais de formulário**: campos de texto com `<label>`, botões
  verdadeiros (não divs clicáveis), para compatibilidade com leitores de tela.

## 5. Contribuição de cada integrante

> Divisão sugerida pela equipe para esta entrega; ajustar se não refletir o que
> cada um realmente fez.

| Integrante | Contribuição nesta entrega |
|---|---|
| Gabriel Davi Monteiro Pinheiro | Construção das telas do Produtor no protótipo (Painel, Cadastrar Produto, Editar Preço/Disponibilidade, Compartilhar no WhatsApp), integração de todas as telas no canvas e publicação/organização do link do protótipo. |
| João Pedro Araújo Franca | Construção das telas do Comprador (Vitrine com filtro de categorias, Detalhe do Produto) e do diagrama do Mapa de Navegação, incluindo a checagem de que não há telas órfãs nem becos sem saída. |
| Albino de Barros Castro Neto | Redação do relatório da Entrega 2 (classificação do protótipo, cobertura das user stories de prioridade alta, seção de acessibilidade), organização do repositório no GitHub e revisão final da entrega. |

## 6. Link do protótipo

Protótipo interativo: https://claude.ai/artifact/2w84xCyPbfzVsRNE8jK7z2

> Lembrete: o link está privado por padrão. Para os colegas de equipe e a professora
> acessarem, é preciso compartilhá-lo pelo menu "Share" da própria página.
