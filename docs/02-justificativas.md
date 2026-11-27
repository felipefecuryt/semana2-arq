# Parte 2 — Decisão e justificativa (versão completa)

Para cada sistema: o estilo escolhido, a justificativa técnica, a de negócio, **os estilos que
foram descartados e por quê**, e a consequência assumida. O resumo está no
[README](../README.md); a análise de requisitos que fundamenta tudo isto está em
[01-analise-dos-sistemas.md](01-analise-dos-sistemas.md).

---

## Os estilos que estavam na mesa

Antes de decidir, os candidatos considerados nos três casos:

| Estilo | Em uma frase | Força principal | Fraqueza principal |
|---|---|---|---|
| Monolito | Tudo em um processo e um banco | Simplicidade de operação e transações | Escala vertical; vira bola de lama sem disciplina |
| Monolito modular | Um processo, módulos com fronteiras explícitas | Simplicidade sem hipotecar o futuro | Exige disciplina de equipe para não degradar |
| Microsserviços | Serviços independentes, deploy independente | Escala e autonomia seletivas | Complexidade operacional e de rede |
| Orientado a eventos | Serviços reagem a eventos publicados | Desacoplamento e absorção de picos | Depuração difícil; consistência eventual |
| SOA | Serviços de negócio via barramento (ESB) | Governança e reúso corporativo | O barramento vira gargalo e ponto único de falha |
| Cliente-Servidor | Clientes conversam com um servidor autoritativo | Simples, direto, controle central | O servidor concentra carga e risco |
| Peer-to-Peer | Os nós conversam entre si, sem servidor central | Sem custo de servidor; escala com os pares | Sem autoridade: impossível confiar no estado |

---

## 1. E-commerce → Microsserviços orientados a eventos

### Decisão

**Microsserviços** para os domínios de negócio (catálogo, busca, carrinho, pedidos, pagamentos,
estoque, entrega), com um **barramento de eventos** conectando o que pode ser assíncrono.

### Justificativa técnica

O gargalo do e-commerce nunca é o sistema inteiro ao mesmo tempo. Na Black Friday, o que
sofre é **busca e catálogo** — leitura massiva —, enquanto pagamentos continua com um volume
proporcionalmente muito menor. Microsserviços permitem subir 40 réplicas de catálogo sem tocar
em nada mais. Em um monolito, escalar o catálogo significa replicar o processo inteiro,
carregando junto todos os módulos que não estão sob pressão: desperdício de memória e de
licença de banco.

A camada de eventos resolve a segunda metade do problema. Quando um pedido é criado, três
coisas precisam acontecer: baixar estoque, mandar e-mail e rodar antifraude. Se o pedido
esperar as três de forma síncrona, o cliente espera o pior dos três tempos — e uma falha em
qualquer uma derruba a compra. Publicando um evento `PedidoCriado`, a resposta volta imediata e
os três consumidores processam no seu ritmo; se o antifraude estiver lento, a fila segura o
trabalho em vez de derrubar a venda.

### Justificativa de negócio

O time de catálogo publica sem esperar o time de pagamentos. Com dezenas de pessoas no produto,
deploy independente deixa de ser preferência técnica e vira **velocidade de mercado** — e, na
prática, também reduz conflito político entre times, porque ninguém mais bloqueia o release do
outro.

A elasticidade também é um argumento financeiro direto: provisionar o ano inteiro para o pico
de novembro custaria várias vezes mais do que escalar sob demanda.

### Estilos descartados

- **Monolito modular** — foi o segundo colocado, e seria a escolha certa se o time fosse
  pequeno. Descartado pela incapacidade de escalar seletivamente: na Black Friday,
  replicaríamos pagamentos junto com catálogo sem necessidade.
- **SOA com ESB** — resolve integração corporativa, mas o barramento central vira gargalo
  justamente no pico, além de ponto único de falha. O evento publicado em um broker distribuído
  entrega o desacoplamento sem o gargalo.
- **Peer-to-Peer** — não se aplica: catálogo e preço precisam de uma fonte de verdade.

### Consequências assumidas

**Prós:** escalabilidade seletiva; deploy independente por time; isolamento de falhas (busca
cai, checkout continua); liberdade de stack por serviço.

**Contras / dívidas assumidas:**

- **Complexidade operacional.** Rastreamento distribuído, correlação de logs, monitoramento por
  serviço e um pipeline por serviço. É o maior custo e é permanente.
- **Consistência eventual no estoque.** É possível vender o último item duas vezes. Mitigação:
  reserva temporária no checkout e política de reembolso automático — ou seja, resolvemos no
  **processo de negócio** o que a arquitetura não garante.
- **Latência de rede entre serviços.** Uma página de produto pode tocar 4 ou 5 serviços.
  Mitigação: cache agressivo e composição no gateway.
- **Pré-requisito de equipe.** Esta decisão só se sustenta com time grande, plantão e cultura de
  observabilidade. **Para um time de cinco pessoas, a mesma decisão seria um erro.**

---

## 2. App Bancário → Monolito modular

### Decisão

**Monolito modular**: um único processo implantável, um banco relacional transacional, com
módulos internos de fronteira explícita (contas, transferências, cartões, extrato, auditoria).

### Justificativa técnica

Uma transferência debita de uma conta e credita em outra, ou não acontece. Dentro de um único
processo com um único banco, isso é uma transação ACID: `BEGIN`, as duas operações, `COMMIT`.
O banco garante atomicidade e a aplicação não precisa pensar no assunto.

Distribuído, a mesma operação vira uma **saga**: debita no serviço A, publica evento, credita no
serviço B, e se B falhar, executa uma compensação em A. Isso introduz três problemas que não
existiam: estados intermediários visíveis ao cliente (saldo "sumido" por alguns segundos), a
necessidade de tornar toda operação idempotente, e a pergunta desconfortável de o que fazer
quando **a própria compensação falha**. Nada disso é impossível — é apenas um preço altíssimo
para comprar uma elasticidade que este sistema não precisa, porque o volume de um banco é
previsível e cresce devagar.

### Justificativa de negócio

Auditoria interna e reguladores querem rastrear cada operação. Uma base com trilha única é
incomparavelmente mais simples de auditar — e de defender em uma fiscalização — do que doze
bancos conversando por mensagens, onde reconstruir a ordem dos fatos vira um projeto.

Há ainda o argumento de custo: um time médio operando um sistema único gasta muito menos em
infraestrutura e em plantão do que o mesmo time operando doze serviços.

### Por que "modular" e não monolito puro

Porque a simplicidade de hoje não deve hipotecar o amanhã. As fronteiras internas são
explícitas, com contratos entre módulos e proibição de um módulo ler a tabela do outro. Se o
módulo de cartões passar a ter um perfil de carga próprio, ele pode ser extraído como serviço
sem reescrever o sistema. É a opção mais barata de manter aberta.

### Estilos descartados

- **Microsserviços** — descartado pelo custo de consistência descrito acima. O ganho
  (escalabilidade horizontal) resolve um problema que o banco não tem.
- **Orientado a eventos como estilo principal** — descartado para o núcleo transacional pelo
  mesmo motivo. Usamos eventos **internamente** apenas para o que é genuinamente assíncrono:
  notificação push, e-mail de extrato, alimentação do data warehouse.
- **SOA** — herda o problema da consistência distribuída e ainda adiciona o barramento.

### Consequências assumidas

**Prós:** transações ACID nativas; trilha de auditoria única; depuração simples (um processo, um
log, um stack trace); custo operacional baixo; menor superfície de ataque exposta.

**Contras / dívidas assumidas:**

- **Escala vertical.** Crescer é comprar máquina maior. Há um teto, e quando ele chegar, será
  preciso extrair módulos.
- **Deploy único.** Todo mundo sobe junto, então a esteira de testes é inegociável e uma
  regressão em cartões pode impedir o release de transferências.
- **Risco de degradar.** Sem disciplina de módulos, em dez anos isso é a bola de lama. Mitigação:
  revisão de arquitetura e verificação automática de dependências entre módulos no CI.
- **Acoplamento tecnológico.** Uma linguagem e um framework para o sistema inteiro.

---

## 3. Jogo Multiplayer → Cliente-Servidor autoritativo em tempo real

### Decisão

**Cliente-Servidor autoritativo**: um processo dedicado por partida é o dono do estado, com
comunicação em UDP. Serviços de apoio (matchmaking, perfil, loja, ranking) em
cliente-servidor convencional sobre HTTPS, fora do laço do jogo.

### Justificativa técnica

O servidor da partida mantém o estado em memória e transmite cerca de **30 snapshots por
segundo** para cada cliente; o cliente envia comandos e aplica previsão local
(*client-side prediction*) para mascarar o tempo de ida e volta.

A decisão central, e a que mais importa defender, é que **nenhuma chamada HTTP entre serviços
acontece dentro do laço do jogo**. Cada salto de rede adicional é latência que o jogador sente
na mão. Um encadeamento de três serviços a 15 ms cada já consome mais do que o orçamento inteiro
de latência da partida. É exatamente por isso que microsserviços — cuja flexibilidade vem
justamente de poder encadear chamadas — seriam a escolha errada: o que dá agilidade ao
e-commerce destrói o produto aqui.

O servidor ser autoritativo também é o que sustenta o anticheat: o cliente propõe ações, o
servidor decide. Se o cliente decidisse, qualquer jogador alteraria a própria munição.

### Justificativa de negócio

Anticheat é retenção. Jogo competitivo com trapaça perde base de jogadores rápido, e base de
jogadores é a receita. Arquitetura autoritativa é o que torna o anticheat possível —
é uma decisão de produto antes de ser técnica.

### Arquitetura deliberadamente híbrida

Matchmaking, login, perfil, loja e ranking são REST comuns. Ali 200 ms não fazem diferença
alguma, então usamos o estilo mais simples e mais barato de operar, e reservamos a engenharia
cara de tempo real só para onde ela se paga. **Reconhecer que partes diferentes do mesmo
sistema podem ter estilos diferentes é parte da decisão, não uma inconsistência dela.**

### Estilos descartados

- **Peer-to-Peer** — tecnicamente atraente (latência direta entre jogadores, custo de servidor
  zero) e usado em jogos antigos. Descartado por causa do anticheat: sem autoridade central, o
  estado é o que a maioria dos pares disser que é, e o jogador com a conexão manipulada vence.
  Também expõe o IP dos jogadores entre si, o que habilita ataques de negação de serviço durante
  partidas — problema real em cenário competitivo.
- **Microsserviços** — descartado pela latência, conforme acima.
- **Orientado a eventos no laço do jogo** — descartado: broker adiciona salto e jitter. Usamos
  eventos **depois** da partida, para telemetria, progressão e ranking.

### Consequências assumidas

**Prós:** latência mínima no caminho crítico; autoridade única que viabiliza anticheat;
isolamento natural entre partidas (uma partida que trava não afeta as outras); escalabilidade
simples de raciocinar — mais partidas, mais processos.

**Contras / dívidas assumidas:**

- **Estado volátil.** Se o processo da partida cai, a partida cai junto. Não há como
  reprocessar. Mitigação parcial: salvar o resultado por eventos a cada marco relevante, para
  não perder a progressão dos jogadores — mas a partida em si é perdida, e isso é aceito.
- **Custo de infraestrutura regional.** Servidores precisam estar perto dos jogadores, o que
  significa pagar presença em várias regiões, com ocupação desigual.
- **UDP é trabalho manual.** Sem garantia de entrega e sem ordem, cabe à aplicação implementar
  confirmação seletiva, reordenação e interpolação. É código difícil e de responsabilidade do
  time.
- **O servidor concentra carga.** Mitigação: um processo por partida, de modo que o raio de
  alcance de uma falha seja uma partida, e não o jogo inteiro.
