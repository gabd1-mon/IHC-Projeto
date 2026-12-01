# INSTITUTO FEDERAL DO MARANHÃO
### Campus Monte Castelo — Curso de Sistemas de Informação

**Gabriel Davi Monteiro Pinheiro**
**João Pedro Araújo Franca**
**Albino de Barros Castro Neto**

## COMERCIALIZAÇÃO DA PRODUÇÃO DA AGRICULTURA FAMILIAR NO MARANHÃO — AgroConecta

Entregas 1 e 2 — Design Thinking (Empatia, Definição e Ideação) e Prototipação

Disciplina: Interação Humano-Computador
Professor(a): **Eveline Sá**
Equipe D — Problema 2

São Luís — MA, 2026

> ⚠️ **Atenção às datas**: o enunciado original registra a entrega do relatório de
> Design Thinking em 10/11/2026 e a Entrega 2 (Prototipação) em 26/11/2026. A data
> de hoje, no momento da montagem final deste documento, é 01/12/2026 — **confirmem
> com a professora se o prazo da equipe ainda está em aberto** antes de submeter.

---

# PARTE 1 — ENTREGA 1: DESIGN THINKING (EMPATIA, DEFINIÇÃO E IDEAÇÃO)

## 1. Apresentação do projeto

A agricultura familiar tem grande importância para a economia e para a alimentação
da população maranhense. Em 2017, o Censo Agropecuário contou 219.765
estabelecimentos agropecuários no Maranhão, dos quais 187.118 (85,14%) eram de
agricultura familiar (SANTOS et al., 2020). Apesar desse peso, pequenos produtores
podem enfrentar dificuldades para divulgar e vender sua produção diretamente, o que
muitas vezes os leva a depender de intermediários.

Este trabalho busca compreender essas dificuldades e identificar oportunidades
para facilitar a comercialização direta da produção. O público principal definido pela
equipe são os **pequenos produtores rurais do Maranhão**. Os **compradores**
(consumidores, comércios, associações, cooperativas e instituições públicas) são o
público secundário, pois fazem parte do processo de comercialização.

Adota-se a abordagem Design Thinking, com as etapas de Empatia, Definição e
Ideação, conforme solicitado na atividade da disciplina Interação Humano-Computador.

**Objetivo geral:** propor uma solução digital simples e acessível que aproxime
pequenos produtores rurais e compradores, facilitando a divulgação e a
comercialização de produtos da agricultura familiar.

**Objetivos específicos:**
- Levantar dados públicos sobre agricultura familiar, comercialização e acesso à
  tecnologia no Maranhão.
- Analisar canais de comercialização existentes e identificar oportunidades.
- Construir proto-personas, mapas de empatia e a jornada atual do usuário.
- Definir o problema central e o escopo do projeto.
- Gerar, organizar e priorizar ideias, histórias de usuário e uma proposta inicial de
  solução.

### 1.1 Como as informações estão classificadas

Para que o leitor saiba o que foi comprovado e o que ainda precisa ser validado, as
informações deste relatório seguem a classificação abaixo (Quadro 1).

| Classe | Significado |
|---|---|
| **Dado** | Informação extraída de fonte pública identificada nas referências, com link e data de acesso. |
| **Atividade** | Definição que vem da proposta da disciplina (problema, público e etapas do Design Thinking). |
| **Hipótese** | Suposição da equipe, construída a partir dos dados, ainda **não validada** com usuários reais. Inclui proto-personas, mapas de empatia e jornada. |
| **Campo a preencher** | Informação que depende da equipe, destacada entre colchetes. |

*Fonte: elaborado pela equipe (2026).*

**Entrega do relatório:** 10 de novembro de 2026. **Primeira versão do protótipo:**
26 de novembro de 2026, conforme a Profa. Eveline Sá. **Entrega final (Avaliação 3,
com validação do protótipo junto a usuários):** data a confirmar com a professora —
ver nota de atenção sobre as datas no topo deste documento.

## 2. Fase de Empatia

### 2.1 Kick-off

**Legado.** O projeto parte da observação de que pequenos produtores rurais podem
ter dificuldade para encontrar compradores e divulgar a produção, o que pode limitar
sua renda e autonomia. Ao mesmo tempo, há políticas públicas de compra direta da
agricultura familiar em expansão, como o PNAE e o PAA, que precisam de produtores
organizados e informados para serem acessadas. A equipe se motivou por perceber que
essa é uma lacuna onde a tecnologia pode ter impacto real e de baixo custo, sem
depender de grandes investimentos em infraestrutura.

**Expectativas:**
- Compreender as dificuldades dos produtores na comercialização.
- Identificar como produtores divulgam e vendem hoje seus produtos.
- Conhecer o nível de acesso e familiaridade com ferramentas digitais no meio
  rural.
- Verificar oportunidades em programas públicos de compra.
- Propor uma solução simples e adequada ao contexto dos usuários.

**Resultados esperados:**
- Proto-personas e mapas de empatia fundamentados em dados públicos.
- Problema central e escopo claramente definidos.
- Conjunto priorizado de funcionalidades e histórias de usuário.
- Base para o desenvolvimento do protótipo.

### 2.2 Concept Planning

O planejamento conceitual foi dividido em dois eixos: **pesquisa de mercado**, para
analisar os canais de comercialização existentes e evitar uma solução que apenas
reproduza o que já há; e **pesquisa de usuários**, por meio de proto-personas e de
netnografia, isto é, a observação de relatos públicos.

### 2.3 Pesquisa secundária

A pesquisa secundária reuniu dados públicos do IBGE, estudos acadêmicos, a
legislação federal e notícias de órgãos e veículos identificados. Os dados do Censo
Agropecuário referem-se a 2017; as informações sobre programas públicos
referem-se a 2026.

#### 2.3.1 Agricultura familiar no Maranhão

Os valores de "total" incluem agricultura familiar e não familiar; os valores de
"agricultura familiar" referem-se apenas a ela. Os dois grupos não devem ser somados
nem confundidos.

| Indicador | Valor | Classe | Fonte |
|---|---|---|---|
| Estabelecimentos agropecuários (total) | 219.765 | Dado | Santos et al. (2020), com dados IBGE/SIDRA |
| Estabelecimentos de agricultura familiar | 187.118 (85,14% do total) | Dado | Santos et al. (2020) |
| Área ocupada pela agricultura familiar | 3.780.319 ha (30,88% da área total) | Dado | Santos et al. (2020) |
| Pessoas ocupadas (total) e na agricultura familiar | 898.046 no total; 697.236 na agricultura familiar (77,64%) | Dado | Santos et al. (2020) |
| Participação da agricultura familiar no valor da produção | 25,69% (R$ 1,86 bilhão de R$ 7,24 bilhões) | Dado | Santos et al. (2020) |
| Estabelecimentos familiares que receberam assistência técnica | 2,89% (5.408 de 187.118) | Dado | Santos et al. (2020) |
| Estabelecimentos familiares que obtiveram financiamento | 8,96% (16.768 de 187.118) | Dado | Santos et al. (2020) |

*Fonte: Santos et al. (2020), a partir de IBGE/SIDRA (2019). Organizado pela equipe.*

Os autores destacam ainda que, entre as pessoas que dirigem estabelecimentos da
agricultura familiar, 42,31% declararam não saber ler, e que os dirigentes são, em
maioria, pessoas de meia-idade: a faixa de 45 a menos de 55 anos é a mais frequente
(23,35%) (SANTOS et al., 2020). Esses dados importam para o projeto porque indicam
que uma solução precisa exigir pouca leitura e poucos passos.

No Brasil, a agricultura familiar corresponde a 77% dos estabelecimentos
agropecuários (IBGE, 2019). Os dados do Maranhão (85,14%) confirmam que o
estado tem proporção ainda maior.

#### 2.3.2 Dificuldades de comercialização

Estudo sobre a comercialização de hortifrutícolas na região de São Luís identificou
que os produtos chegam aos centros de distribuição, como as CEASAs, muitas vezes
em embalagens sem identificação do produtor, e que os consumidores locais, em
geral, confiam na origem e na qualidade do que é ofertado nesses centros (COELHO
et al., 2021). Isso sugere que o produtor pode perder visibilidade da própria marca e
do contato direto com quem compra.

Relatos publicados na imprensa maranhense apontam preocupação constante dos
pequenos agricultores em ter para quem vender e a queixa de que a venda a
atravessadores ocorre abaixo do preço de mercado (O IMPARCIAL, 2018b). Esses
relatos são analisados na seção 2.5, com ressalvas sobre sua origem.

#### 2.3.3 Acesso à tecnologia no meio rural

No Brasil, 1.430.156 produtores declararam ter acesso à internet em 2017, sendo
659 mil por banda larga e 909 mil por internet móvel. Em 2006, eram cerca de 75 mil
estabelecimentos (IBGE, 2019). Para o Maranhão, os dados preliminares do Censo
apontaram 27.069 estabelecimentos com acesso à internet e 192.685 sem acesso (O
IMPARCIAL, 2018a). Pelo cálculo da equipe sobre esses números preliminares, cerca
de 12% dos estabelecimentos tinham internet. **Atenção:** são dados preliminares, de
todos os estabelecimentos (familiares e não familiares) e de 2017; o dado definitivo
da tabela do SIDRA não foi localizado até o fechamento deste relatório, por isso a
equipe manteve o número preliminar com a devida ressalva.

Esses números reforçam que o acesso pode ser limitado no campo. Por isso,
ferramentas já conhecidas, como o WhatsApp, devem ser consideradas. Um estudo de
caso em Ituiutaba (MG) — **fora do Maranhão e, portanto, não generalizável** —
encontrou que 64,7% dos agricultores familiares pesquisados eram contatados por
mensagem (WhatsApp, Facebook e Instagram) para pedidos futuros (ZANCHIM, s.d.).

#### 2.3.4 Compras públicas e agricultura familiar

A Lei nº 15.226/2025 alterou a Lei nº 11.947/2009 e elevou de 30% para 45% o
percentual mínimo dos recursos repassados pelo FNDE ao Programa Nacional de
Alimentação Escolar (PNAE) que deve ser usado na compra de alimentos da
agricultura familiar e do empreendedor familiar rural. A mudança vale desde 1º de
janeiro de 2026 (BRASIL, 2025).

Para o Maranhão, a previsão de 2026 é de cerca de R$ 337 milhões do PNAE, dos
quais ao menos R$ 151,6 milhões devem ser aplicados na compra de produtos da
agricultura familiar (O IMPARCIAL, 2026). A mesma matéria informa que as escolas
poderão adquirir esses alimentos por meio da plataforma federal Contrata+Brasil.

O Programa de Aquisição de Alimentos (PAA) é uma ação do Governo Federal que
busca fortalecer a produção local, gerar renda no campo e ampliar o acesso a
alimentos. Em abril de 2026, o Governo do Maranhão, por meio da Secretaria de
Estado da Agricultura Familiar (SAF), abriu chamada pública do PAA, com dispensa de
licitação e investimento de R$ 4,6 milhões, com inscrições até 20 de abril de 2026
(SOARES, 2026; CERRADO RURAL AGRONEGÓCIOS, 2026). Esse prazo já se
encerrou; o dado mostra a existência da política e seu porte, não uma oportunidade
aberta hoje. O edital completo pode ser consultado no site da SAF (saf.ma.gov.br).

#### 2.3.5 Principais conclusões da pesquisa

- A agricultura familiar é a maioria dos estabelecimentos do Maranhão, mas gera
  cerca de um quarto do valor da produção (**dado**).
- Assistência técnica, crédito e escolaridade dos dirigentes são baixos (**dado**),
  o que sugere que a solução deve ser muito simples (**hipótese**).
- O acesso à internet no campo cresceu, mas ainda era limitado em 2017
  (**dado**).
- As compras públicas são uma oportunidade concreta e crescente (**dado**).
- Pequenos produtores podem ter dificuldade para encontrar compradores e
  depender de intermediários (**hipótese apoiada por relatos pontuais**).

*As dificuldades específicas de cada produtor ainda precisam ser confirmadas por
conversas e entrevistas com usuários reais.*

### 2.4 Análise de mercado: canais existentes

O objetivo desta análise é comparar como o produtor vende hoje, para que a
proposta não repita o que já existe.

| Canal | O que oferece | Limitações para o pequeno produtor | Base |
|---|---|---|---|
| **WhatsApp** | Contato direto e rápido entre produtor e comprador; ferramenta já conhecida. | Divulgação depende de contatos pessoais e grupos; sem catálogo organizado nem busca por produtor ou categoria (leitura da equipe). | Zanchim (s.d.): contato por mensagem em 64,7% dos casos (estudo em MG). |
| **Redes sociais** (Instagram, Facebook) | Divulgação com fotos e vídeos; relacionamento mais próximo com clientes. | Exige tempo para produzir conteúdo e regularidade; no estudo de MG, 44,1% dos agricultores pesquisados não divulgavam produtos. | Zanchim (s.d.). |
| **Feiras** | Contato presencial; valorização da produção local; no Maranhão há feira estadual (Femaf). | Exigem deslocamento e tempo; no estudo de MG, houve queda de fluxo após a pandemia e dificuldade com pagamento digital. | Mirante News (2026); Zanchim (s.d.). |
| **Marketplaces** | Ambiente de comércio eletrônico que intermedeia a venda entre muitos vendedores e compradores. | No estudo de MG, produtores optaram por não usar, por considerarem as redes sociais mais fáceis e mais próximas do cliente. | Zanchim (s.d.). |
| **Programas públicos** (PNAE, PAA, Procaf) | Compra institucional direta, com demanda previsível e, no PNAE, mínimo legal de 45% para a agricultura familiar. | Exigem organização (cadastro, associação ou cooperativa) e atendimento a editais com prazos; não atendem a venda cotidiana a consumidores. | Brasil (2025); O Imparcial (2018b; 2026); Soares (2026). |

*Fonte: elaborado pela equipe com base nas fontes indicadas (2026).*

**Oportunidade identificada:** a pesquisa indica que cada canal resolve uma parte
do problema, mas nenhum, sozinho, combina simplicidade de uso, apresentação
organizada dos produtos e contato direto pelo WhatsApp. A proposta **não substitui**
feiras, redes sociais ou programas públicos; busca complementá-los com uma vitrine
simples. Essa é uma **hipótese da equipe**, a validar na Avaliação 3.

### 2.5 Netnografia

A netnografia consiste em observar relatos públicos em ambientes digitais para
identificar padrões de comportamento, queixas e expectativas. Nesta entrega, foram
usados somente relatos publicados em veículos de imprensa e em estudos acadêmicos
que podem ser identificados e consultados pelo link. Nenhum relato foi criado ou
parafraseado de fonte não identificada.

| Categoria | Relato identificado (parafraseado) | Origem | Ressalva |
|---|---|---|---|
| Intermediários | Joselina Lima, agricultora do povoado Arraial, em São Luís, afirma que, com o atravessador, apenas ele ganha e o agricultor vende abaixo do preço de mercado. | O Imparcial (2018b) | Matéria sobre programa do governo estadual; a fala foi selecionada pela reportagem. |
| Busca por compradores | Gracilene de Jesus, de associação de quebradeiras de coco babaçu em Chapadinha, diz que quanto mais tem para quem vender, mais motivada fica para produzir. | O Imparcial (2018b) | Mesma ressalva. |
| Organização coletiva | A associação de Gracilene produz hortaliças, leguminosas e produtos de babaçu, que passaram a complementar a merenda de escolas do município. | O Imparcial (2018b) | Mesma ressalva; dado de 2018. |
| Divulgação e venda presencial | Maria Nice Machado Aires, liderança de quebradeiras de coco no Maranhão, relatou que, na pandemia, não era possível trabalhar em mutirão, ir à feira nem sair vendendo. | Outras Palavras (2020) | Contexto da pandemia de 2020; relato de liderança, não de todas as produtoras. |
| Tecnologia e pagamento | Representante de sindicato rural em Ituiutaba (MG) relatou queda no movimento das feiras e resistência de agricultores a Pix e cartão. | Zanchim (s.d.) | Estudo fora do Maranhão; não generalizar. |

*Fonte: elaborado pela equipe a partir das fontes indicadas (2026).*

**Leitura da equipe (hipótese):** os relatos apontam que (a) ter para quem vender
é uma preocupação central, (b) a dependência de intermediários pode reduzir o
ganho, (c) a organização em associações ajuda a acessar compradores institucionais
e (d) a venda presencial é frágil em períodos de restrição. São poucos relatos e **não
formam amostra representativa**. Por isso, a validação com produtores reais continua
prevista.

### 2.6 Proto-personas

As proto-personas são perfis **fictícios**, criados a partir da pesquisa secundária.
São **hipóteses** e não representam entrevistas realizadas. As ocupações escolhidas
têm base em dados: a mandioca é a cultura com maior participação da agricultura
familiar na produção do Maranhão (87,81%), e o estado concentra cerca de 93% da
produção nacional de amêndoas de babaçu (SANTOS et al., 2020). A idade do primeiro
perfil está na faixa mais frequente entre os dirigentes de estabelecimentos familiares.

**Proto-persona 1 — José Carlos, 52 anos (hipótese)**

- **Perfil:** pequeno produtor rural; cultiva mandioca, frutas e hortaliças; usa o
  celular principalmente para comunicação e, possivelmente, o WhatsApp para
  falar com clientes.
- **Objetivos:** vender por melhores preços; encontrar novos compradores;
  divulgar sua produção; reduzir a dependência de intermediários.
- **Hábitos:** trabalha diariamente na propriedade; usa o celular para
  comunicação; mantém contato com compradores conhecidos.
- **Frustrações:** dificuldade para encontrar novos clientes; pouca divulgação;
  dificuldade para alcançar consumidores de outras regiões.
- **Hipóteses a validar:** familiaridade com aplicativos, qualidade da internet e
  frequência de uso do WhatsApp para vendas.

**Proto-persona 2 — Maria de Jesus, 43 anos (hipótese)**

- **Perfil:** produtora rural e integrante de associação; trabalha com derivados
  do babaçu; participa de atividades coletivas; usa o celular para comunicação.
- **Objetivos:** ampliar a comercialização; conseguir compradores com mais
  frequência; divulgar o trabalho da associação; melhorar a renda familiar.
- **Hábitos:** participa da produção; mantém contato com outras produtoras;
  usa meios de comunicação simples.
- **Frustrações:** dificuldade para divulgar os produtos; poucas oportunidades
  de venda; dificuldade para organizar pedidos e contatos de compradores.
- **Hipóteses a validar:** como a associação organiza pedidos hoje e quem
  cuida da divulgação.

### 2.7 Mapas de empatia

Os mapas abaixo são **hipóteses** construídas a partir das proto-personas. As falas
são ilustrativas.

**Mapa de empatia de José Carlos (hipótese)**

| Elemento | Descrição |
|---|---|
| O que vê? | Outros produtores vendendo e compradores negociando por meio de intermediários. |
| O que ouve? | Comentários sobre preços, vendas e dificuldades de comercialização. |
| O que fala? | "Preciso encontrar mais pessoas interessadas nos meus produtos." |
| O que faz? | Produz alimentos, procura compradores e usa o celular para se comunicar. |
| O que pensa? | Gostaria de vender diretamente e ter melhores oportunidades. |
| O que sente? | Preocupação com as vendas e insegurança sobre como alcançar novos compradores. |
| Dores | Poucos compradores, divulgação limitada e dependência de intermediários. |
| Ganhos desejados | Mais clientes, melhores negociações e maior renda. |

**Mapa de empatia de Maria de Jesus (hipótese)**

| Elemento | Descrição |
|---|---|
| O que vê? | Dificuldades de comercialização de produtoras e associações. |
| O que ouve? | Conversas sobre oportunidades de venda e divulgação. |
| O que fala? | "Precisamos divulgar melhor nossos produtos." |
| O que faz? | Participa da produção, organiza atividades e mantém contato com outras produtoras. |
| O que pensa? | Gostaria de encontrar compradores para os produtos da associação. |
| O que sente? | Preocupação com as oportunidades de comercialização. |
| Dores | Dificuldade de divulgação, de organização de pedidos e de alcance de compradores. |
| Ganhos desejados | Mais oportunidades de venda, reconhecimento e renda. |

*Fonte: elaborado pela equipe (2026).*

### 2.8 Jornada atual do usuário

Jornada **hipotética** de José Carlos no processo de comercialização.

| Etapa | Descrição | Ponto de atrito |
|---|---|---|
| 1. Produção | Cultiva e prepara os produtos para a venda. | Pouco atrito identificado. |
| 2. Busca por compradores | Procura pessoas interessadas em comprar. | Dificuldade para encontrar clientes. |
| 3. Divulgação | Usa contatos pessoais e possíveis grupos de WhatsApp. | Alcance limitado. |
| 4. Negociação | Conversa com compradores e combina preços e quantidades. | Dificuldade para comparar oportunidades. |
| 5. Entrega e pagamento | Organiza a entrega e recebe o pagamento. | Possíveis dificuldades logísticas. |

*Fonte: elaborado pela equipe (2026).*

**Principais pontos de atrito (hipóteses):** dificuldade para encontrar novos
compradores; divulgação limitada; dependência de intermediários; dificuldade para
organizar pedidos e negociações; possíveis problemas de entrega. A jornada deverá
ser validada com produtores reais.

## 3. Fase de Definição

### 3.1 Análise de insights

| Insight | Evidência | Classe | Implicação para o projeto |
|---|---|---|---|
| Produtores podem ter dificuldade para encontrar compradores. | Relatos em O Imparcial (2018b); sem amostra representativa. | Hipótese | Facilitar a divulgação dos produtos. |
| A dependência de intermediários pode reduzir o ganho do produtor. | Relato de agricultora de São Luís (O Imparcial, 2018b). | Hipótese | Aproximar produtores e compradores. |
| O acesso e a familiaridade digital podem ser limitados. | Cerca de 12% dos estabelecimentos do MA com internet (preliminar); 42,31% dos dirigentes familiares não sabem ler; 2,89% com assistência técnica. | Dado, com conclusão da equipe | Criar experiência simples, com fotos e textos curtos. |
| Associações podem facilitar a venda coletiva e o acesso a compradores institucionais. | Programas públicos compram de associações (O Imparcial, 2018b); Persona 2. | Dado (programas) e hipótese | Considerar a divulgação por organizações. |
| Compras públicas são uma oportunidade concreta. | PNAE com mínimo de 45% (Lei 15.226/2025); ao menos R$ 151,6 milhões no MA em 2026; PAA com R$ 4,6 milhões. | Dado | Informar sobre oportunidades institucionais (prioridade baixa no protótipo). |
| Mensagens e WhatsApp são canais naturais de contato. | Estudo de caso em MG: 64,7% dos pesquisados são contatados por mensagem. | Hipótese (outro estado) | Usar o WhatsApp para o contato. |

*Fonte: elaborado pela equipe (2026).*

Os insights indicam que a solução precisa considerar tanto as dificuldades comerciais
quanto as limitações tecnológicas dos produtores.

### 3.2 Problema central

Pequenos produtores rurais do Maranhão enfrentam dificuldades para divulgar e
comercializar seus produtos diretamente aos compradores, principalmente pela
dificuldade de encontrar novos clientes, pela dependência de intermediários e pelas
limitações de acesso e familiaridade com ferramentas digitais.

**Declaração do problema (Como podemos...?):** como podemos facilitar a
aproximação entre pequenos produtores rurais e compradores, oferecendo uma forma
simples e acessível de divulgar e comercializar seus produtos?

### 3.3 Escopo do projeto

**Funcionalidades incluídas:**
- Cadastro e divulgação de produtos.
- Apresentação de preços e disponibilidade.
- Visualização dos produtos pelos compradores.
- Facilitação do contato entre produtores e compradores.
- Divulgação por meio do WhatsApp.
- Organização das informações de produtores e associações.

**Funcionalidades fora do escopo inicial:**
- Sistema completo de pagamentos.
- Serviço próprio de transporte e entrega.
- Gestão financeira dos produtores.
- Controle avançado de estoque.
- Integração completa com sistemas governamentais.

O objetivo inicial é uma proposta simples que facilite a divulgação e a aproximação
entre produtores e compradores. A solução não substitui os canais e programas
existentes.

## 4. Fase de Ideação

### 4.1 Brainstorming

Foram utilizadas duas técnicas: mapa mental e SCAMPER.

**4.1.1 Mapa mental**
- Catálogo digital de produtos agrícolas.
- Divulgação de produtos por WhatsApp.
- Contato direto entre produtores e compradores.
- Informações sobre preços e disponibilidade.
- Divulgação de associações e cooperativas.
- Organização de produtos por categorias.
- Divulgação de oportunidades de compras públicas.
- Busca de produtores por localização.

**4.1.2 SCAMPER**

| Técnica | Aplicação |
|---|---|
| Substituir | Substituir a divulgação informal e dispersa por um catálogo organizado de produtos. |
| Combinar | Combinar a apresentação dos produtos (foto, preço, disponibilidade) com o contato direto pelo WhatsApp. |
| Adaptar | Adaptar a experiência para pessoas com pouca familiaridade digital: poucas telas, textos curtos e muitas imagens. |
| Modificar | Modificar a forma de apresentar o produto, usando fotos e informações simples no lugar de textos longos. |
| Propor outros usos | Usar o mesmo catálogo como vitrine para associações e cooperativas apresentarem a produção coletiva a compradores, inclusive institucionais. |
| Eliminar | Eliminar etapas desnecessárias para o comprador entrar em contato com o produtor. |
| Reorganizar | Reorganizar a oferta por categoria e por localização, em vez de depender de grupos e listas de contatos. |

*Fonte: elaborado pela equipe (2026).*

**4.1.3 Votação (Dot Voting)**

Critérios de votação: relevância para os produtores; viabilidade técnica; potencial de
ampliar vendas; simplicidade de uso.

> A votação será realizada na próxima etapa; as ideias priorizadas abaixo (seção 4.4)
> refletem o consenso da equipe sobre o que atende às principais dificuldades
> identificadas na pesquisa. [Equipe: preencher aqui os nomes dos participantes e os
> votos, caso a votação formal seja realizada antes da entrega.]

### 4.2 Histórias de usuário

| ID | História | Critérios de aceitação | Observações e riscos | Estim. | Prior. |
|---|---|---|---|---|---|
| **US01** | Como produtor rural, quero cadastrar meus produtos, para que os compradores conheçam minha produção. | Permitir informar nome, descrição, preço e disponibilidade do produto. | Obs.: cadastro simples e intuitivo. Risco: dificuldade de uso por pessoas com pouca familiaridade digital. | Média | **Alta** |
| **US02** | Como produtor rural, quero divulgar meus produtos pelo WhatsApp, para alcançar mais compradores. | Disponibilizar forma de compartilhar as informações dos produtos. | Obs.: usar ferramenta já conhecida. Risco: dependência de conexão com a internet. | Baixa | **Alta** |
| **US03** | Como comprador, quero visualizar os produtos disponíveis, para encontrar produtores interessados em vender. | Apresentar produtos, imagens e informações, organizados por categoria. | Obs.: organização por categorias. Risco: informações desatualizadas. | Média | **Alta** |
| **US04** | Como produtor rural, quero informar preços e disponibilidade, para que os compradores saibam o que está disponível. | Permitir atualizar preço e disponibilidade. | Obs.: informações claras. Risco: dados desatualizados. | Baixa | **Alta** |
| US05 | Como associação de produtores, quero divulgar os produtos dos associados, para ampliar suas oportunidades de venda. | Permitir apresentar informações dos produtos associados. | Obs.: facilitar a divulgação coletiva. Risco: dificuldade na organização das informações. | Média | Média |
| US06 | Como comprador institucional, quero encontrar informações sobre produtores, para identificar possíveis fornecedores. | Apresentar dados dos produtores e de seus produtos. | Obs.: considerar compras institucionais. Risco: necessidade de verificar requisitos de cada programa. | Alta | Média |

*Fonte: elaborado pela equipe (2026). Estimativas e prioridades são propostas iniciais
da equipe.*

**Critérios gerais de aceitação:** cada produto deve ter identificação; as
informações devem ser claras e simples; o comprador deve conseguir contatar o
produtor; o produtor deve conseguir atualizar seus dados.

**Riscos gerais:** dados desatualizados podem prejudicar a confiança; a solução
depende de internet; a privacidade de contatos e de localização deve ser tratada com
cuidado; a validação com usuários reais pode alterar as prioridades.

> **US01, US02, US03 e US04 são as quatro histórias de prioridade alta** que a
> Entrega 2 (Parte 2 deste documento) cobre no protótipo hi-fi.

### 4.3 Diagrama de afinidades

| Tema | Conteúdo | Histórias |
|---|---|---|
| Divulgação | Cadastro de produtos, fotos, descrição e apresentação da produção. | US01, US03 |
| Comunicação | Contato direto entre produtores e compradores; compartilhamento pelo WhatsApp. | US02 |
| Comercialização | Informações de preço e disponibilidade; busca por fornecedores. | US04, US06 |
| Organização | Participação de associações e divulgação coletiva dos produtos. | US05 |

*Fonte: elaborado pela equipe (2026).*

### 4.4 Priorização das funcionalidades

A classificação considera o valor para o usuário e a viabilidade técnica. É uma
**proposta inicial da equipe**, sujeita à validação.

| Funcionalidade | Valor | Viabilidade | Prioridade |
|---|---|---|---|
| Cadastro de produtos | Alto | Alta | **Alta** |
| Divulgação pelo WhatsApp | Alto | Alta | **Alta** |
| Visualização dos produtos | Alto | Alta | **Alta** |
| Informação de preços | Alto | Alta | **Alta** |
| Divulgação por associações | Médio | Média | Média |
| Integração com compras públicas | Alto | Baixa | Baixa |

*Fonte: elaborado pela equipe (2026).*

As funcionalidades de alta prioridade devem ser consideradas primeiro no
desenvolvimento do protótipo, pois atendem diretamente às principais dificuldades
identificadas — é exatamente o que a Entrega 2 faz (ver Parte 2).

### 4.5 Prova de conceito

**Situação:** esta foi a proposta inicial da Entrega 1. Até aquela data, nenhum
protótipo havia sido desenvolvido ou testado com usuários — isso foi endereçado na
Entrega 2, descrita na Parte 2 deste documento.

**Conceito da solução:** plataforma digital simples em que o produtor divulga seus
produtos e o comprador os encontra e entra em contato direto, inclusive pelo
WhatsApp.

**Processo previsto:**
1. O produtor cadastra produtos, preços e disponibilidade.
2. O sistema organiza as informações em um catálogo por categoria.
3. O comprador consulta o catálogo.
4. O comprador contata o produtor diretamente pelo WhatsApp.
5. Produtor e comprador combinam entrega e pagamento fora da plataforma.

**Canais:** plataforma web responsiva; acesso por celular; compartilhamento por
WhatsApp.

**Pessoas envolvidas:** produtores rurais; compradores; associações e
cooperativas; compradores institucionais.

**Entregas previstas:** tela de cadastro de produtos; catálogo de produtos; botão
de contato por WhatsApp; atualização de preços e disponibilidade.

**Resultado esperado:** demonstrar, em protótipo, que uma solução simples pode
aproximar produtores e compradores e facilitar a divulgação da produção. Essa
expectativa foi testada na Entrega 2 (Parte 2).

## 5. Cronograma

| Data | Atividade | Responsáveis |
|---|---|---|
| 10/11/2026 | Entrega do relatório de Design Thinking (Empatia, Definição e Ideação). | Equipe |
| 11 a 20/11/2026 | Desenvolvimento das funcionalidades de prioridade alta (telas do Produtor e do Comprador). | Gabriel Davi Monteiro Pinheiro (telas do Produtor); João Pedro Araújo Franca (telas do Comprador) |
| 21 a 24/11/2026 | Testes internos de navegação e ajustes visuais do protótipo. | Equipe |
| 25/11/2026 | Refinamento do protótipo e redação do relatório da Entrega 2. | Albino de Barros Castro Neto |
| 26/11/2026 (ou data confirmada com a professora) | Entrega da primeira versão do protótipo (Entrega 2). | Equipe |
| A combinar com a Profa. Eveline Sá | Validação das hipóteses e do protótipo com produtores e compradores reais. | Equipe |
| A confirmar (Avaliação 3) | Entrega final. | Equipe |

*Fonte: elaborado pela equipe (2026).*

## 6. Considerações finais (Entrega 1)

A aplicação do Design Thinking permitiu compreender melhor os desafios de
pequenos produtores rurais do Maranhão na comercialização de seus produtos. A
pesquisa secundária mostrou que a agricultura familiar é maioria dos estabelecimentos
do estado e que as compras públicas ampliam as oportunidades de venda. Mostrou
também que assistência técnica, crédito e escolaridade são baixos e que o acesso à
internet no campo ainda era limitado em 2017.

Com base nesses dados, a equipe construiu proto-personas, mapas de empatia e
uma jornada, todos como hipóteses. Na etapa de Definição, estabeleceu-se como
problema central a dificuldade de aproximar produtores e compradores de forma
simples e acessível. Na etapa de Ideação, foram organizadas possibilidades de
solução, com prioridade para o cadastro de produtos, a divulgação e o contato direto
pelo WhatsApp.

O trabalho teve limitações: baseia-se em pesquisa secundária, em poucos relatos
públicos e em dados de 2017 para o campo; parte dos indicadores é preliminar; e não
houve entrevistas com produtores nem testes de protótipo nesta primeira etapa. Essas
lacunas começaram a ser tratadas na Entrega 2, com a construção de um protótipo
hi-fi navegável (Parte 2 deste documento), que prepara o terreno para a validação com
usuários reais prevista para a Avaliação 3.

## Referências

BRASIL. **Lei nº 15.226, de 30 de setembro de 2025**. Altera a Lei nº 11.947, de 16
de junho de 2009, para dispor sobre o prazo de validade dos gêneros alimentícios
adquiridos no âmbito do Programa Nacional de Alimentação Escolar (PNAE) e para
estabelecer em 45% o percentual mínimo para aquisição de gêneros alimentícios da
agricultura familiar e do empreendedor familiar rural. Brasília, DF: Presidência da
República, 2025. Disponível em: https://www.planalto.gov.br/CCIVIL_03/_Ato2023-2026/2025/Lei/L15226.htm. Acesso em: 10 nov. 2026.

CERRADO RURAL AGRONEGÓCIOS. **Maranhão investe R$ 4,6 milhões na compra
de alimentos do PAA**. 6 abr. 2026. Disponível em:
https://cerradoruralagronegocios.com.br/Publicacao.aspx?id=660383. Acesso em: 10
nov. 2026.

COELHO, Tharcisio Campos et al. Estratégias e dificuldades encontradas na
comercialização de hortifrutícolas em São Luís – MA. **Research, Society and
Development**, v. 10, n. 5, e1310514632, 2021. DOI: 10.33448/rsd-v10i5.14632.
Disponível em: https://rsdjournal.org/rsd/article/view/14632. Acesso em: 10 nov. 2026.

INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA (IBGE). Censo Agro
2017: população ocupada nos estabelecimentos agropecuários cai 8,8%. **Agência de
Notícias IBGE**, 25 out. 2019. Disponível em:
https://agenciadenoticias.ibge.gov.br/agencia-sala-de-imprensa/2013-agencia-de-noticias/releases/25789-censo-agro-2017-populacao. Acesso em: 10 nov. 2026.

MIRANTE NEWS. **Governo lança a 4ª Feira Maranhense da Agricultura Familiar**.
São Luís, 26 mar. 2026. Disponível em:
https://m.imirante.com/mirantenews/noticias/sao-luis/2026/03/26/governo-lanca-a-4a-feira-maranhense-da-agricultura-familiar. Acesso em: 10 nov. 2026.

O IMPARCIAL. Diminui a quantidade de estabelecimentos agropecuários no
Maranhão, aponta Censo. **O Imparcial**, São Luís, 29 jul. 2018a. Disponível em:
https://oimparcial.com.br/cidades/2018/07/diminui-a-quantidade-de-estabelecimentos-agropecuarios-no-maranhao-aponta-censo/. Acesso em: 10 nov. 2026.

O IMPARCIAL. Governo compra R$ 3 milhões em alimentos de agricultores
familiares. **O Imparcial**, São Luís, 23 out. 2018b. Disponível em:
https://oimparcial.com.br/cidades/2018/10/governo-compra-r-3-milhoes-em-alimentos-de-agricultores-familiares/. Acesso em: 10 nov. 2026.

O IMPARCIAL. Plataforma deve ampliar compra de alimentos da agricultura familiar
para merenda escolar no Maranhão. **O Imparcial**, São Luís, maio 2026. Disponível
em: https://oimparcial.com.br/brasil/2026/05/plataforma-deve-ampliar-compra-de-alimentos-da-agricultura-familiar-para-merenda-escolar-no-maranhao/. Acesso em: 10
nov. 2026. [Inserir o dia exato da publicação.]

OUTRAS PALAVRAS. **Em crise, agricultura familiar teme o êxodo**. [ano e data da
publicação]. Disponível em: https://outraspalavras.net/outrasmidias/em-crise-agricultura-familiar-teme-o-exodo/. Acesso em: 10 nov. 2026.

SANTOS, Itaan Pastor et al. Agricultura familiar no Maranhão: uma breve análise do
Censo Agropecuário 2017. **Revista Econômica do Nordeste**, Fortaleza, v. 51,
suplemento especial, p. 55-70, ago. 2020. Disponível em:
https://bnb.gov.br/revista/ren/article/download/1262/847/3955. Acesso em: 10 nov.
2026.

SOARES, Zeca. **SAF anuncia investimento de R$ 4,6 milhões na agricultura
familiar**. 1 abr. 2026. Disponível em:
https://www.zecasoares.com/2026/04/01/saf-anuncia-investimento-de-r-46-milhoes-na-agricultura-familiar/. Acesso em: 10 nov. 2026.

ZANCHIM, Gabriel Ramos. **Vender ou vender, eis a solução! A comercialização
on-line de produtos agroalimentares da agricultura familiar**. Orientadora: Rejane
Alexandrina Domingues Pereira do Prado. Universidade Federal de Uberlândia, s.d.
Disponível em: https://repositorio.ufu.br/bitstream/123456789/39892/1/VenderVenderSolu%c3%a7%c3%a3o.pdf. Acesso em: 10 nov. 2026.

---

# PARTE 2 — ENTREGA 2: PROTOTIPAÇÃO

## 1. Fidelidade e tipo de protótipo (horizontal, vertical ou evolutivo)

Optamos por um **protótipo computacional de alta fidelidade (hi-fi), do tipo
HORIZONTAL**, implementado em código (HTML/CSS/JS, em uma ferramenta de canvas
de design equivalente a um protótipo feito no Figma), interativo e navegável.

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
interações reais na tela (formulário, toggle, confirmação), porém não persistem dados
entre sessões nem dependem de banco de dados ou servidor, como autorizado pelo
enunciado. Um protótipo vertical (uma única jornada completa e profunda) deixaria de
cobrir o lado comprador ou o produtor; um evolutivo (código de produção reaproveitado
depois) teria custo e prazo incompatíveis com esta fase do projeto, que ainda será
revalidada e pode mudar após a Avaliação 3.

## 2. Mapa de navegação

O protótipo tem 7 telas, organizadas em duas jornadas (Produtor e Comprador) a
partir de uma tela inicial de escolha de perfil:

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
cheia) e retorno (seta pontilhada/botão voltar) entre as telas, e nenhuma tela fica
órfã ou sem saída.

Um diagrama visual completo do mapa de navegação foi incluído como uma tela
adicional dentro do próprio protótipo (abaixo das telas do app, no canvas — ver link
na seção 6).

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

> Divisão sugerida pela equipe para esta entrega; ajustar se não refletir o que cada
> um realmente fez.

| Integrante | Contribuição nesta entrega |
|---|---|
| Gabriel Davi Monteiro Pinheiro | Construção das telas do Produtor no protótipo (Painel, Cadastrar Produto, Editar Preço/Disponibilidade, Compartilhar no WhatsApp), integração de todas as telas no canvas e publicação/organização do link do protótipo. |
| João Pedro Araújo Franca | Construção das telas do Comprador (Vitrine com filtro de categorias, Detalhe do Produto) e do diagrama do Mapa de Navegação, incluindo a checagem de que não há telas órfãs nem becos sem saída. |
| Albino de Barros Castro Neto | Redação do relatório da Entrega 2 (classificação do protótipo, cobertura das user stories de prioridade alta, seção de acessibilidade), organização do repositório no GitHub e revisão final da entrega. |

## 6. Link do protótipo

Protótipo interativo: https://claude.ai/artifact/2w84xCyPbfzVsRNE8jK7z2

> Lembrete: o link está privado por padrão. Para os colegas de equipe e a
> professora acessarem, é preciso compartilhá-lo pelo menu "Share" da própria
> página.

## 7. Considerações finais (conjunto das duas entregas)

A Entrega 1 levantou dados públicos sobre a agricultura familiar no Maranhão e
construiu hipóteses — proto-personas, mapa de empatia, jornada do usuário e
histórias de usuário — sobre as dificuldades de pequenos produtores para
comercializar sua produção. A Entrega 2 traduziu as quatro histórias de prioridade
alta (US01–US04) em um protótipo hi-fi navegável, horizontal, cobrindo as duas
personas (produtor e comprador) em sete telas interligadas, sem telas órfãs ou becos
sem saída, com atenção à acessibilidade do público-alvo. O próximo passo, fora do
escopo deste documento, é a validação das hipóteses e do protótipo com usuários
reais na Avaliação 3.
