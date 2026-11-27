# Arquitetura de Software — Estilos Arquiteturais e Estudo de Caso

**Entregável da Semana 02.** Estudo de caso sobre a escolha de estilos arquiteturais para três
sistemas fictícios: um **e-commerce**, um **app bancário** e um **jogo multiplayer**.
Entrega 100% teórica/modelagem — sem código.

## Conteúdo do repositório

| Pasta | O que tem |
|---|---|
| [`docs/`](docs/) | Análise dos sistemas (Parte 1) e justificativas completas (Parte 2) |
| [`slides/`](slides/) | `apresentacao-estilos-arquiteturais.pdf` — apoio da apresentação oral (Parte 3) |
| [`diagramas/`](diagramas/) | Diagrama C4 do jogo multiplayer — bônus (`.drawio` editável + PDF/SVG/PNG) |

---

## As três decisões

| Sistema | Atributo de qualidade nº 1 | Estilo arquitetural escolhido |
|---|---|---|
| E-commerce | Escalabilidade elástica | **Microsserviços orientados a eventos** |
| App Bancário | Consistência e segurança | **Monolito modular** |
| Jogo Multiplayer | Latência (tempo real) | **Cliente-Servidor autoritativo** |

Repare que nenhum estilo se repete. Isso não foi busca por variedade: é consequência direta de
os três sistemas terem atributos de qualidade nº 1 diferentes. Se tivéssemos respondido
"microsserviços" nos três — a resposta da moda — teríamos matado a latência do jogo e
transformado uma transferência bancária em uma saga distribuída.

---

## Parte 1 — Análise dos sistemas

Resumo abaixo; a análise completa, com todos os RNFs e os cenários de pico de cada sistema,
está em [`docs/01-analise-dos-sistemas.md`](docs/01-analise-dos-sistemas.md).

### E-commerce

**Contexto.** Loja online de varejo com catálogo grande, milhares de vendedores e tráfego
altamente sazonal. O negócio vive de conversão: o cliente que não consegue finalizar a compra
não volta depois, compra no concorrente.

**RNFs críticos.**

| RNF | Por que é crítico |
|---|---|
| Escalabilidade elástica | Black Friday chega a 50x o tráfego de um dia comum, concentrado em horas. Dimensionar o ano inteiro para o pico é desperdício; não dimensionar é prejuízo. |
| Tolerância a falhas | O checkout tem que continuar de pé mesmo se a recomendação ou a busca caírem. Falha parcial não pode virar falha total. |
| Consistência eventual (aceitável) | Estoque e recomendação podem ficar alguns segundos desatualizados sem dano relevante — e essa folga é o que permite escalar. |
| Evolutibilidade | Dezenas de pessoas em times separados precisam publicar sem coordenar um deploy único. |

### App Bancário

**Contexto.** Aplicativo de banco digital com conta corrente, Pix, cartões e transferências.
Opera sob regulação (BACEN, LGPD) e sob auditoria constante.

**RNFs críticos.**

| RNF | Por que é crítico |
|---|---|
| Consistência forte (ACID) | Um débito sem o crédito correspondente não é "inconsistência temporária", é dinheiro sumido. Saldo errado é incidente regulatório. |
| Segurança | Autenticação forte, criptografia em trânsito e em repouso, segregação de acesso. Vazamento tem custo legal, não só reputacional. |
| Auditabilidade | Toda operação precisa de uma trilha imutável que responda "quem, quando, por quê". |
| Disponibilidade | Alta, mas **subordinada à consistência**: diante da dúvida, é melhor recusar a operação do que concluí-la errado. |

### Jogo Multiplayer

**Contexto.** Jogo competitivo online com partidas de poucos jogadores em tempo real, onde o
resultado depende de reflexo. A experiência é o produto.

**RNFs críticos.**

| RNF | Por que é crítico |
|---|---|
| Latência ultrabaixa | Acima de ~100 ms de ida e volta o jogo "borracha". É o requisito que manda em todos os outros. |
| Sincronização de estado | Todos os jogadores precisam ver a mesma realidade, resolvida por uma autoridade única. |
| Integridade (anticheat) | Se o cliente decidisse o estado, qualquer jogador alteraria a própria munição. |
| Elasticidade por partida | Escala em número de partidas simultâneas, com pico forte no lançamento. |

---

## Parte 2 — Decisão e justificativa

Justificativas completas, com os estilos que foram **descartados** e por quê, em
[`docs/02-justificativas.md`](docs/02-justificativas.md).

### E-commerce → Microsserviços orientados a eventos

**Justificativa técnica.** O gargalo do e-commerce não é o sistema inteiro ao mesmo tempo: é o
catálogo e a busca na Black Friday. Com microsserviços, escalamos 40 réplicas de catálogo sem
tocar no serviço de pagamentos. Em um monolito, escalar o catálogo significa replicar o
sistema todo — inclusive os módulos que não estão sob pressão. A camada de eventos resolve o
resto: "pedido criado" dispara estoque, e-mail de confirmação e antifraude em paralelo, sem
que o cliente espere nenhum dos três.

**Justificativa de negócio.** O time de catálogo publica sem esperar o time de pagamentos.
Com dezenas de pessoas no produto, deploy independente deixa de ser preferência técnica e vira
velocidade de mercado.

**Consequência assumida.** Complexidade operacional: rastreamento distribuído, monitoramento
por serviço, um pipeline por serviço. E consistência eventual no estoque — é possível vender o
último item duas vezes, o que mitigamos com reserva temporária no checkout e política de
reembolso. Essa escolha só se sustenta porque a equipe é grande o bastante para operar isso e
tem cultura de observabilidade. Para um time de cinco pessoas, a mesma decisão seria um erro.

### App Bancário → Monolito modular

**Justificativa técnica.** Uma transferência debita de uma conta e credita em outra, ou não
acontece. Dentro de um único processo com um único banco, isso é uma transação ACID —
`BEGIN`, `COMMIT`, acabou. Distribuído, a mesma operação vira uma saga com compensação, estados
intermediários visíveis ao cliente e a pergunta desconfortável de o que fazer quando a
compensação também falha. Não compensa pagar esse preço para ganhar uma elasticidade que o
sistema não precisa: o volume de um banco é previsível e cresce devagar.

**Justificativa de negócio.** Auditoria interna e reguladores querem rastrear cada operação.
Uma base com trilha única é incomparavelmente mais simples de auditar — e de defender em uma
fiscalização — do que doze bancos conversando por mensagens.

**Por que "modular" e não só "monolito".** As fronteiras internas (contas, transferências,
cartões, extrato) são explícitas, com contratos entre módulos. Isso preserva a opção de extrair
um serviço no futuro, se algum módulo passar a ter um perfil de carga próprio.

**Consequência assumida.** Escala vertical: crescer é comprar máquina maior, não somar
máquinas. O deploy é único, então toda a esteira de testes precisa ser levada a sério, porque
todo mundo sobe junto. E a dívida de longo prazo é conhecida: sem disciplina de módulos, dez
anos depois isso vira a "bola de lama". Aceitamos conscientemente: consistência vale mais que
elasticidade neste domínio.

### Jogo Multiplayer → Cliente-Servidor autoritativo em tempo real

**Justificativa técnica.** Um processo dedicado por partida é o dono do estado e transmite
cerca de 30 snapshots por segundo via UDP; o cliente envia comandos e faz previsão local para
mascarar a latência. A decisão central é **não haver nenhuma chamada HTTP entre serviços dentro
do laço do jogo** — cada salto de rede extra é latência que o jogador sente na mão. Por isso
microsserviços estariam errados aqui: o encadeamento de chamadas que dá flexibilidade ao
e-commerce é exatamente o que destrói a experiência do jogo.

**Justificativa de negócio.** O servidor ser a autoridade é o que sustenta o anticheat, e
anticheat é o que mantém a base de jogadores em um jogo competitivo. Jogo com trapaça perde
público rápido, e público é a receita.

**Onde entra HTTP.** Matchmaking, login, perfil, loja e ranking são serviços REST comuns, fora
do laço do jogo. Ali 200 ms não fazem diferença alguma, então usamos o estilo mais simples e
barato de operar. A arquitetura é híbrida de propósito: tempo real onde a latência manda,
cliente-servidor convencional no resto.

**Consequência assumida.** O estado vive em memória — se o processo da partida cai, a partida
cai junto, sem como reprocessar. Manter servidores próximos dos jogadores em várias regiões
encarrega a infraestrutura. E escalar é alocar mais processos de partida, não fatiar o sistema
em mais serviços.

---

## Parte 3 — Apresentação e bônus

- **Slides:** [`slides/apresentacao-estilos-arquiteturais.pdf`](slides/apresentacao-estilos-arquiteturais.pdf) — 12 slides, pensados como apoio visual. Os argumentos ficam na fala, não no slide.
- **Bônus — diagrama:** diagrama de containers (C4 nível 2) do jogo multiplayer, mostrando como os componentes se comunicam e **qual caminho é crítico de latência**.

![Diagrama C4 do jogo multiplayer](diagramas/c4-jogo-multiplayer.svg)

O que o diagrama mostra de propósito: as setas vermelhas pontilhadas são o canal de tempo real
(UDP, dentro do laço do jogo) e as cinzas tracejadas são as dependências síncronas comuns
(REST/HTTPS). A separação visual entre os dois é o argumento inteiro da decisão.

---

## Parte 4 — Reflexão

### Por que não existe uma "bala de prata" na engenharia de software?

Porque **todo estilo arquitetural resolve um problema criando outro**. Não existe escolha sem
fatura — existe escolha com fatura escondida, que é pior.

Dá para ver isso nas três decisões deste estudo:

- **Microsserviços** resolvem escala e autonomia de times, e cobram complexidade operacional:
  rede, monitoramento distribuído, consistência eventual. Você troca complexidade *de código*
  por complexidade *de operação* — e a segunda é mais cara de manter, porque exige gente de
  plantão.
- **O monolito** resolve simplicidade e consistência, e cobra elasticidade: cresce para cima,
  não para os lados, e vira um pesadelo se crescer sem organização interna. É mais fácil de
  começar e mais difícil de abandonar.
- **Cliente-servidor em tempo real** resolve latência, e cobra resiliência de estado e custo de
  infraestrutura regional.

Por isso a pergunta "qual é a melhor arquitetura?" não tem resposta. A pergunta útil é **"qual
problema eu aceito ter?"**. Um arquiteto não escolhe a opção sem defeitos; escolhe o conjunto
de defeitos que o negócio consegue conviver.

Vale dizer também que **a arquitetura certa hoje pode ser a errada em dois anos**. Nenhuma
dessas decisões é definitiva: são decisões tomadas para o momento atual do sistema, com a
expectativa explícita de serem revisitadas quando o contexto mudar.

### Como o contexto de negócio influencia a escolha?

A parte técnica raramente é o fator decisivo. O que decide, na prática:

**Equipe.** Microsserviços exigem gente para operá-los. Cinco pessoas cuidando de doze serviços
não estão fazendo arquitetura distribuída, estão fazendo plantão. O tamanho e a maturidade do
time definem qual complexidade é sustentável — e é por isso que a mesma decisão pode ser
acertada em uma empresa e desastrosa em outra, com o mesmo requisito técnico.

**Orçamento.** Doze serviços são doze pipelines, doze painéis, doze conjuntos de alerta. O
custo de microsserviços não está em escrevê-los, está em mantê-los vivos. Quando o orçamento é
apertado, o monolito modular costuma ser a decisão financeiramente honesta.

**Tempo de mercado.** Um monolito modular bem fatiado coloca produto na rua em semanas. Começar
distribuído atrasa a validação de um produto que talvez nem tenha mercado — e arquitetura
perfeita para um produto que ninguém quis é desperdício puro.

**Momento da empresa.** Startup validando hipótese e empresa consolidada escalando operação não
têm o mesmo problema, logo não deveriam ter a mesma arquitetura. A decisão correta é a que
resolve o problema **de agora** sem fechar portas demais para o problema seguinte — foi por isso
que escolhemos "monolito *modular*" no banco em vez de monolito puro: paga a simplicidade de
hoje sem hipotecar a extração de serviços amanhã.

---

## Ferramenta

Diagrama feito em [draw.io](https://app.diagrams.net) com a biblioteca UML/C4. O arquivo-fonte
`.drawio` está versionado junto com as exportações, para que o diagrama possa ser editado sem
precisar refazê-lo.
