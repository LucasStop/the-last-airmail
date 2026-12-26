# Arquitetura: O Último Carteiro

Visão das partes do sistema e de como se conectam. Cada parte aqui ganha uma linha em [TESTING.md](TESTING.md). Decisões difíceis de reverter viram ADR em [adr/](adr/). Telas em [../design/telas.md](../design/telas.md).

Status: aprovado em 2026-12-26 (Lucas).

## 1. Contexto
- **O que o sistema faz:** jogo cooperativo de voo e entrega para computador. Sozinho, roda sem internet. Online, uma pessoa hospeda e até três entram. Regras no [GDD](GDD.md).
- **Quem usa e quem integra:** jogadores; Epic Online Services (EOS) para salas; um formulário externo para suporte; loja de jogos.
- **Restrições:** orçamento zero até a Steam, uma pessoa desenvolvendo, repositório público, Mac, Windows e Linux.

## 2. Partes do sistema

| Parte | Responsabilidade | Tecnologia | Pasta | Depende de | Dado sensível? |
|---|---|---|---|---|---|
| Regras | Balão, vento, inclinação, cartas, postos, ajudantes, apertos, ordem da história | GDScript puro, sem nó de cena | `core/` | nada | não |
| Dados | Ilhas, ventos, apertos, dificuldades, lista de cartas | Recursos `.tres` em texto | `data/` | Regras | não |
| Partida | Céu, balão, ilhas, personagens, câmera, efeitos | Cenas da Godot | `game/` | Regras, Dados, Rede | não |
| Rede | Criar e entrar em sala, transportar mensagens, avisar queda | Multiplayer da Godot, netfox, ENet, EOSG | `net/` | EOS | identificador do aparelho, IP |
| Interface | Menu, mapa, sala, HUD, carta, álbum, cenas, opções | `Control`, textos em `ui/texts.csv` | `ui/` | Rede, Regras, Progresso | não |
| Progresso e opções | Ler e gravar arquivos locais, converter versão antiga | JSON e `ConfigFile` | `game/save/` | Regras | não |
| Suporte | Abrir o formulário no navegador, com jogo e versão | `OS.shell_open` | `ui/` | formulário externo | contato, só se a pessoa quiser |
| Arte e áudio | Originais e arquivos prontos | ver [ASSETS](ASSETS.md) | `art/`, `assets/` | | não |
| CI e exportação | Verificar e gerar os três builds | GitHub Actions | `.github/` | Godot | credenciais em secrets |

Não existem: servidor próprio, API, banco de dados, contas e tarefas agendadas.

### O que vem do Templo Torto
Copiado, sem biblioteca comum: `game/controls.gd`, `game/save/`, `game/pixel_view.gd`, `net/session.gd`, `net/eos.gd`, `ui/ui_kit.gd`, tela de opções, `tests/run.sh` e `tests/export.sh`. Conferir na cópia o que era só do templo.

## 3. Diagrama

```mermaid
flowchart LR
  UI[ui/ menu, sala, HUD, álbum] --> G[game/ partida]
  UI --> N[net/ sala e transporte]
  UI -->|abre no navegador| F[Formulário de suporte]
  G --> C[core/ regras puras]
  G --> D[(data/ ilhas, ventos, apertos e cartas)]
  G --> N
  G --> S[(user:// progresso e opções)]
  N -->|teste local| E[ENet]
  N -->|online| O[EOS]
```

Regra de dependência: `core/` não conhece ninguém. Só `net/` conhece ENet e EOS.

## 4. Fluxos principais

### Sozinho (US-05)
O mesmo voo roda com um anfitrião local e nenhum convidado. Nada de `net/eos.gd` é carregado, então falta de internet, de cadastro ou do addon não impede jogar.

### Voo (US-01 a US-03)
1. O grupo escolhe a ilha. O vento do voo vem dos dados dela, medido a partir da linha reta entre a origem e o destino.
2. Quem está no mapa marca uma altura. Quem está no fogo sobe ou desce.
3. `core/` calcula altura, faixa, rumo e posição em passo fixo. Se o balão passa da ilha ou se afasta demais, a linha reta recomeça de onde ele está.
4. No ar calmo da ilha, o vento para e começa o pouso.

### Carta (US-04, US-07 e US-08)
1. Toda carta tem número e um lugar por vez: agência, bolso, sacola, nuvem, mão ou entregue.
2. Inclinação ou pouso acima do limite tira uma carta curta da sacola. `core/` decide qual e onde ela para.
3. Entregue a principal, a leitura abre para todos, e o trecho entra no álbum.

### História em qualquer ordem (US-18)
A conversa e a carta são da ilha. A cena da agência depende só do número de entregas. Um teste percorre as 720 ordens e confere que nenhuma cena cita ilha não visitada.

### Online: quem decide o quê (US-06)

| Dado | Quem calcula | O que trafega |
|---|---|---|
| Fogo, válvula, água, sacos, corda, remendo | Quem hospeda | Pedido e resultado |
| Marca de altura no mastro | Quem hospeda, a pedido do mapa | Mensagem confiável |
| Balão: posição, altura, inclinação | Quem hospeda, com `core/` | Estado, 20 vezes por segundo |
| Cartas: onde está cada uma | Quem hospeda, em ordem de chegada | Mensagem confiável |
| Andar na ilha | Cada um prevê o seu; quem hospeda corrige | Comandos e posição |
| Apertos, entregas, ajudantes | Quem hospeda, com `core/` | Mensagem confiável |
| Avançar o texto da carta | Cada um no seu ritmo; o voo espera todos | Aviso de pronto |
| Nuvem, chama, balanço visual, som | Cada computador | Nada |

Pessoas no cesto têm posição relativa a ele, então o atraso não as faz escorregar. Motivos no [ADR 0002](adr/0002-balao-e-cartas.md).

### Suporte (US-20)
1. O botão "Fale com a gente" fica no menu e na pausa.
2. Ele abre o formulário no navegador. O endereço leva só o nome do jogo e a versão.
3. O formulário pede tipo (ajuda, erro ou ideia) e mensagem. Contato é opcional, com caixa de consentimento.
4. Se o navegador não abrir, a tela mostra o endereço para copiar.

**Ferramenta: [Tally](https://tally.so).** Vale para os seis jogos, com um formulário só. Conferido em 2026-12-25 nas páginas da empresa:

| Critério | Tally, plano grátis | Google Forms |
|---|---|---|
| Quem responde precisa de conta | Não; resposta enviada sem login em 2026-12-26 | Relatos de pedido de login; anexo exige conta Google |
| Limite de respostas | Sem limite no [uso normal](https://tally.so/help/fair-use-policy) (referência: 50 mil por mês) | não conferido |
| Jogo e versão pelo endereço | [Campo oculto, grátis](https://tally.so/help/hidden-fields) | não conferido |
| Exportar e apagar | [Sim, à mão](https://tally.so/help/gdpr); apagar sozinho por prazo só no plano pago | não conferido |
| Onde ficam os dados | Europa, criptografados | não conferido |

**Endereço:** `https://tally.so/r/OQ0x98?game=the-last-airmail&version=<versão>`. Os campos ocultos são `game` (sempre `the-last-airmail`) e `version` (a versão do jogo, por exemplo `0.1.0`).

O formulário está na conta do Lucas. O endereço fica em um único lugar do código, para trocar de ferramenta sem mexer no resto.

## 5. Dados

| Dado | Onde | Observação |
|---|---|---|
| Partida em andamento | Memória de quem hospeda | Some ao fim |
| Progresso | `user://correio.json` | Número de versão; ilhas entregues, cartas no álbum e nas nuvens, ajudantes e tamanho do balão |
| Opções | `user://options.cfg` | Valor inválido volta ao padrão |
| Salas | EOS | Somem quando esvaziam |
| Mensagens de suporte | Ferramenta do formulário | Fora do jogo |

- **Gravação segura:** arquivo temporário, cópia `.bak`, troca. Se o principal não abrir, usa a cópia.
- **Versão:** mudança de formato leva função de conversão e teste com arquivo antigo.

## 6. Segurança e privacidade
- **Autenticação:** sem cadastro. A EOS usa um identificador anônimo do aparelho, só no modo online.
- **Mensagem da rede não é confiável:** quem hospeda valida remetente, tipo, tamanho e limites. Nenhum objeto da Godot é lido da rede.
- **Segredos:** nomes em `.env.example`, valores fora do git. O que vai dentro do jogo pode ser extraído, então a política do cliente na EOS recebe só o necessário para salas. Este jogo tem cadastro próprio na Epic, feito pelo Lucas.
- **LGPD, no suporte:** contato opcional, usado só para responder; aviso de privacidade no formulário; apagar a pedido e, à mão, depois de 12 meses. Não pedir idade, documento, nome completo nem anexo.
- **LGPD, no online:** a página do jogo informa que o IP e o identificador do aparelho passam pela Epic e que, em conexão direta, participantes da sala podem descobrir o IP uns dos outros.
- **Addons:** versão fixa e leitura antes de instalar.

## 7. Ambientes e deploy
- **Ambientes:** local com ENet, teste com EOS, lançamento. Não há servidor web nem porta local fixa.
- **Distribuição:** grátis por enquanto; a loja é definida na issue `loja`. Voltar atrás é publicar de novo a versão anterior.
- **Mac e Windows:** sem assinatura paga, o sistema avisa ao abrir. As instruções ficam na página.

## 8. Qualidade e operação
- **Testes:** [TESTING.md](TESTING.md).
- **Diagnóstico:** log local, sem envio automático, sem código de sala nem IP.
- **Metas:** 60 quadros por segundo no Mac M4 Pro e no Nitro; jogável com 100 ms de atraso; build de até 300 MB.

## 9. Riscos

| Risco | Impacto | Resposta |
|---|---|---|
| Procurar o vento virar espera | A ideia central cai | Primeira pergunta do playtest, sem carta e sem arte |
| Não dar para perceber a altura na câmera ortográfica | A pessoa não entende o rumo | Régua de faixas ao lado, sombra na nuvem e som por faixa; testar no protótipo |
| Um posto ficar sem o que fazer no trecho calmo | Uma pessoa assiste às outras | Quarta pergunta do playtest; juntar lastro e cartas |
| Uma pessoa mandar em todas pelo mapa | Três obedecem | Rodízio sugerido a cada voo |
| Carta longa ou fraca | O pilar principal cai | Limite de palavras, leitura em voz alta, issue própria de revisão |
| Ordem livre quebrar a história | Cena fala do que ninguém viu | Teste das 720 ordens |
| Rota que não chega | Voo sem fim | `ventos_test.gd` percorre as 36 rotas em toda dificuldade |
| Carta duplicada ou perdida, com atraso | Entrega errada | Um lugar por carta, decidido por quem hospeda; teste a 100 ms |
| Parecer SkyMail Simulator | Comparação na loja | História, cartas e postos em primeiro plano na página |
| Serviço da Epic mudar ou cair | Online para | Solo não depende dele; `net/` isolado |

## 10. Decisões (ADR)

| ADR | Decisão | Status |
|---|---|---|
| [0001](adr/0001-stack.md) | Godot 4.7.2 e as ferramentas do Templo Torto | aceita |
| [0002](adr/0002-balao-e-cartas.md) | Balão, vento e cartas em conta própria, decididos por quem hospeda | aceita |
