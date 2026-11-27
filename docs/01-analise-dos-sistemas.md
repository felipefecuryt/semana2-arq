# Parte 1 — Análise dos sistemas

Detalhamento do contexto, dos requisitos não-funcionais e dos cenários de pico dos três
sistemas. O resumo das decisões está no [README](../README.md).

Sempre que possível os RNFs estão escritos com **número**, e não com adjetivo: "rápido" não é
requisito, "p95 abaixo de 300 ms" é. Os valores abaixo são premissas assumidas pelo grupo para
tornar o exercício concreto — em um projeto real viriam do negócio.

---

## 1. E-commerce

### Contexto

Marketplace de varejo com catálogo de alguns milhões de SKUs, milhares de vendedores parceiros e
tráfego fortemente sazonal. O fluxo principal é: o cliente busca um produto, vê a página,
coloca no carrinho, paga e acompanha a entrega. O negócio vive de **conversão** — o cliente que
não consegue finalizar a compra não volta mais tarde, ele compra no concorrente.

Perfil de carga muito desigual: a operação de um dia comum é confortável; a de um dia de pico é
outro sistema.

### Requisitos não-funcionais

| # | RNF | Meta assumida | Por que importa |
|---|---|---|---|
| 1 | Escalabilidade elástica | Absorver 50x o tráfego base em até 10 min, e devolver a capacidade depois | O pico dura horas; pagar por ele o ano inteiro é desperdício |
| 2 | Tolerância a falhas | Falha de busca ou recomendação não derruba o checkout | Falha parcial não pode virar falha total |
| 3 | Desempenho | Busca com p95 ≤ 300 ms; página de produto ≤ 1 s | Cada 100 ms a mais derruba conversão |
| 4 | Disponibilidade | 99,9% no fluxo de compra | ~43 min de indisponibilidade por mês é tolerável fora do pico |
| 5 | Consistência | **Eventual** é aceitável em estoque, recomendação e avaliações | É essa folga que permite escalar leitura agressivamente |
| 6 | Evolutibilidade | Times publicam de forma independente, várias vezes ao dia | Dezenas de pessoas não cabem em um deploy único |

### Cenário de pico (teste de estresse da arquitetura)

> Black Friday, 00h05. O tráfego de busca multiplica por 50 em poucos minutos. Um produto
> âncora recebe 20 mil visualizações por segundo e tem 300 unidades em estoque.

A arquitetura precisa conseguir: escalar **só** a busca e o catálogo, segurar a escrita de
pedidos em fila se o pagamento engasgar, e tratar a corrida pelo estoque sem travar o site
inteiro em um *lock* de banco.

### Atributo de qualidade nº 1 (ISO/IEC 25010)

**Eficiência de desempenho / Capacidade**, com **Confiabilidade (tolerância a falhas)** logo
atrás. Segurança é obrigatória (dados de cartão), mas é resolvida delegando o pagamento a um
provedor certificado — não é ela que molda o estilo arquitetural.

---

## 2. App Bancário

### Contexto

Banco digital com conta corrente, Pix, transferências, cartões e extrato. Opera sob regulação
do Banco Central e sob a LGPD, com auditoria interna e externa recorrente. O fluxo principal é
a movimentação de dinheiro entre contas.

Perfil de carga **previsível**: picos conhecidos (dia de pagamento, véspera de feriado) e
crescimento anual gradual. Não existe "Black Friday do banco".

### Requisitos não-funcionais

| # | RNF | Meta assumida | Por que importa |
|---|---|---|---|
| 1 | Consistência forte (ACID) | Zero divergência de saldo. Débito e crédito são atômicos | Saldo errado não é bug, é incidente regulatório |
| 2 | Segurança | MFA, criptografia em trânsito e em repouso, segregação de acesso por papel | Vazamento tem custo legal, não só reputacional |
| 3 | Auditabilidade | Trilha imutável de 100% das operações, retida por 5 anos | O regulador pergunta "quem, quando, por quê" |
| 4 | Disponibilidade | 99,95%, **subordinada à consistência** | Diante da dúvida, recusar a operação é melhor que concluí-la errado |
| 5 | Rastreabilidade | Toda transação correlacionável ponta a ponta por um identificador único | Investigação de fraude e contestação de cliente |
| 6 | Desempenho | Transferência confirmada em ≤ 2 s | Importa, mas é o requisito que cede primeiro |

### Cenário de pico (teste de estresse da arquitetura)

> Falha de rede no meio de uma transferência de R$ 10.000: o débito foi gravado, a confirmação
> do crédito não voltou.

A arquitetura precisa garantir que o sistema termine em **um** de dois estados — operação
completa ou operação inexistente — e nunca em um terceiro. É esse cenário, e não o volume, que
determina a escolha do estilo.

### Atributo de qualidade nº 1 (ISO/IEC 25010)

**Segurança**, empatada com **Confiabilidade (maturidade e recuperabilidade)**. A
**Eficiência de desempenho** é explicitamente despriorizada: o sistema pode ser mais lento,
desde que esteja certo.

---

## 3. Jogo Multiplayer

### Contexto

Jogo competitivo online, partidas curtas de poucos jogadores, resolvidas em tempo real. O
resultado depende de reflexo do jogador, então **a experiência é o produto**: um jogo que
"borracha" é um jogo abandonado, por melhor que seja o resto.

Perfil de carga: pico brutal no lançamento e em eventos, com variação diária previsível
(mais jogadores à noite).

### Requisitos não-funcionais

| # | RNF | Meta assumida | Por que importa |
|---|---|---|---|
| 1 | Latência | RTT ≤ 50 ms na região do jogador; nunca acima de 100 ms | É o requisito que manda em todos os outros |
| 2 | Sincronização de estado | 30 atualizações de estado por segundo, com uma autoridade única | Todos precisam ver a mesma realidade |
| 3 | Integridade / anticheat | O cliente nunca decide o estado do jogo | Sem isso, o jogo competitivo não existe |
| 4 | Elasticidade | Alocar e liberar processos de partida em segundos | Escala em partidas simultâneas, não em requisições |
| 5 | Disponibilidade | 99,5% no matchmaking | Queda de partida é ruim, mas tolerável; não poder entrar é pior |
| 6 | Durabilidade do estado da partida | **Não é requisito** — estado vive em memória | Admitido de propósito: durabilidade custaria latência |

Note o RNF 6: é o único caso dos três sistemas em que **abrir mão** de um atributo é decisão
consciente, e não omissão.

### Cenário de pico (teste de estresse da arquitetura)

> Lançamento, 19h. 200 mil jogadores tentam entrar na primeira hora, formando 25 mil partidas
> simultâneas, distribuídas por quatro regiões geográficas.

A arquitetura precisa: alocar processos de partida rápido, colocar cada jogador em um servidor
**próximo**, e não deixar que a fila de matchmaking (que é HTTP) contamine a latência das
partidas já em andamento.

### Atributo de qualidade nº 1 (ISO/IEC 25010)

**Eficiência de desempenho (comportamento temporal)**, de forma isolada e sem empate. Todos os
demais atributos são negociados em favor dele.

---

## Quadro comparativo

| Dimensão | E-commerce | App Bancário | Jogo Multiplayer |
|---|---|---|---|
| Atributo nº 1 | Capacidade / desempenho | Segurança e consistência | Latência |
| Consistência exigida | Eventual | Forte (ACID) | Em memória, por partida |
| Perfil de carga | Sazonal extremo (50x) | Previsível, crescimento lento | Pico de lançamento, por partida |
| Protocolo do caminho crítico | HTTPS/REST | HTTPS/REST | UDP |
| Onde vive o estado | Bancos por serviço | Banco único transacional | Memória do processo da partida |
| O que se aceita perder | Consistência imediata | Elasticidade horizontal | Durabilidade do estado |
| Tamanho de time pressuposto | Grande, vários times | Médio, um produto | Pequeno e especializado |

A última linha é a que mais costuma ser esquecida em exercícios de arquitetura — e é
frequentemente a que mais pesa na decisão real.
