# PRD: O Último Carteiro (The Last Airmail)

Jogo de voo e entrega para 1 a 4 pessoas, sozinho ou online, em que aprendizes levam cartas entre ilhas do céu num balão sem leme. Regras completas no [GDD](GDD.md).

Status: aprovado em 2026-12-26 (Lucas).

## Problem Statement
Quem gosta de jogo calmo e com história costuma jogar sozinho, porque os jogos para amigos são quase todos barulhentos e corridos. Falta um que o grupo possa jogar junto, sem pressa, e lembrar depois pelo que leu e não pelo que venceu.

## Solution
Um balão sem leme, em que a equipe procura em cada altura o vento que leva até a próxima ilha. Quatro postos dividem o voo; com menos gente, ajudantes cobrem parte dele. Em cada uma das 6 ilhas alguém lê uma carta, e cada entrega mostra quem foi a pessoa que cuidou do correio antes.

## User Stories
Cada história tem critério de aceite, que vira teste ([TESTING.md](TESTING.md), Rastreabilidade). História com tela aparece em [../design/telas.md](../design/telas.md).

Marcos: "P" é o protótipo cinza; "V", as três primeiras ilhas completas, com arte; "L", o lançamento; "D", depois dele. Os critérios com números são proposta, como no GDD.

| ID | Marco | História | Critério de aceite (dado / quando / então) |
|---|---|---|---|
| US-01 | P | Como jogador, quero subir e descer para achar o vento certo, para chegar sem leme | Dado o balão no ar, quando mudo de faixa, então o rumo e a velocidade passam a ser os daquela faixa; parado em qualquer uma delas, não chego à ilha; se passo dela ou me afasto 300 metros da linha reta, o vento me traz de volta |
| US-02 | P | Como jogador, quero ver o vento das outras faixas e marcar uma altura, para guiar o grupo | Dado que estou no mapa, quando olho a luneta, então vejo rumo e força das faixas que a dificuldade permite; a marca no mastro aparece para todos; quem não está no mapa vê só a marca |
| US-03 | P | Como jogador, quero cuidar de um posto fixo no voo, para depender da minha equipe | Dado de 1 a 4 pessoas, quando o voo começa, então os quatro postos têm dono; quem tem mais de um troca só entre os seus; posto deixado fica como estava; no voo seguinte, o jogo sugere outro posto |
| US-04 | P | Como jogador, quero buscar a carta que caiu, para nenhuma história se perder | Dado uma carta curta que caiu, quando desço até as nuvens baixas, então consigo pegá-la com a rede; se não busco, ela fica marcada no mapa e aparece de novo quando voo para a mesma ilha; o total de cartas sempre fecha, e a principal nunca cai |
| US-05 | P | Como jogador, quero voar sozinho e sem internet, para jogar em qualquer lugar | Dado um computador sem internet, sem addon da Epic e sem credencial, quando começo um voo, então tenho um ajudante que cuida das cartas e consigo chegar à ilha |
| US-06 | P | Como jogador, quero entrar no correio de um amigo com um código, para voar de casas diferentes | Dado dois computadores em redes diferentes, quando um cria a sala e o outro digita o código, então o voo começa sem mexer no roteador; com 100 ms de atraso, todos veem as mesmas cartas entregues; quando um convidado cai, então os postos dele passam para quem tem menos; quando quem hospeda sai, então todos veem o aviso em até 10 segundos |
| US-07 | V | Como jogador, quero pousar com cuidado e levar as cartas até a porta, para a entrega ser minha | Dado o ar calmo da ilha, quando toco o chão a até 2 m/s, então nenhuma carta cai; acima disso, cai uma; a pé, chego a todas as caixas e à porta em até 60 metros |
| US-08 | V | Como jogador, quero ouvir quem recebe ler um trecho e reler depois, para me importar com a entrega | Dado a carta principal entregue, quando a pessoa lê, então o trecho fica na tela até eu avançar, sem relógio nem aperto; depois ele está no álbum, junto das curtas entregues |
| US-09 | V | Como jogador, quero visitar três ilhas em qualquer ordem, para escolher meu caminho | Dado as três ilhas, quando voo entre elas em qualquer ordem no médio, então cada voo chega em até 12 minutos, sozinho ou em grupo; o vento de cada uma segue a regra do GDD |
| US-10 | V | Como jogador, quero remendar um furo com selos, para salvar o voo em equipe | Dado o aviso de furo, quando três selos são colados, então o balão volta a subir; sem remendo, ele desce até as nuvens baixas e espera; o voo nunca termina por isso |
| US-11 | V | Como jogador, quero ganhar ajuda conforme entrego, para cuidar do que importa | Dado as entregas feitas, quando chego a 1, 2 e 4, então cada ajudante aparece uma vez e faz só a sua tarefa; em 2 e 4, o balão cresce e balança menos; não existe ajudante de mapa nem compra |
| US-12 | V | Como jogador, quero fácil, médio e difícil, para ajustar o desafio | Dado a escolha antes do voo, quando mudo a dificuldade, então mudam só as faixas visíveis, o tempo de aviso e a inclinação que a sacola aguenta; cartas e história são iguais |
| US-13 | V | Como jogador, quero escolher um aprendiz, para me reconhecer no cesto | Dado qualquer aprendiz, quando escolho, então só a aparência muda; duas pessoas não usam o mesmo; os quatro se distinguem também em imagem cinza |
| US-14 | V | Como jogador, quero que ilhas, cartas e ajudantes fiquem guardados, para continuar depois | Dado uma entrega concluída, quando o jogo fecha no meio da gravação ou abre um arquivo de versão antiga, então o progresso anterior continua legível; arquivo de versão mais nova não é sobrescrito |
| US-15 | V | Como jogador, quero ajustar som, controles, texto e movimento, para jogar com conforto | Dado as opções, quando mudo algo e reabro o jogo, então a escolha continua valendo; tudo funciona só com teclado ou só com controle; a letra de mão pode virar fonte simples; reduzir movimento tira o balanço da tela e o clarão |
| US-16 | L | Como jogador, quero enfrentar uma tempestade em equipe, para o voo calmo ter um aperto | Dado o aviso, quando a tempestade chega, então ela dura 30 segundos e dá para passar por cima, por baixo ou atravessar; com o cesto nivelado, nenhuma carta cai; o voo nunca termina por isso |
| US-17 | L | Como jogador, quero completar as seis ilhas em qualquer ordem, para conhecer todo o céu | Dado as 36 rotas possíveis, quando voo em qualquer uma, em qualquer dificuldade, sozinho ou em grupo, então chego em até 12 minutos sem contar apertos; o quinto e o sexto voo têm dois apertos, seja qual for a ilha |
| US-18 | L | Como jogador, quero descobrir quem foi o carteiro, para entender o que recebi | Dado qualquer ordem de ilhas, quando faço cada entrega, então a cena da agência combina com o número de entregas e nunca cita ilha ainda não visitada; a cena pula na hora sozinho e, em grupo, quando todos aceitam |
| US-19 | L | Como jogador, quero levar as respostas a quem sempre entregou, para fechar a história | Dado as seis ilhas entregues, quando termina a cena da sexta entrega, então abre um voo curto, sem aperto, até a casa de Seu Anselmo, com uma resposta de cada ilha; carta curta não buscada não impede o final |
| US-20 | L | Como quem joga, comprou ou instalou, quero pedir ajuda, avisar de erro ou mandar ideia, para o jogo melhorar | Dado o menu ou a pausa, quando escolho Fale com a gente, então o formulário abre no navegador com jogo e versão, e nada mais, no endereço; o contato é opcional e pede consentimento; sem navegador, a tela mostra o endereço para copiar |
| US-21 | L | Como jogador de Mac, Windows ou Linux, quero baixar e abrir sem ajuda, para jogar com qualquer amigo | Dado um computador limpo de cada sistema, quando sigo as instruções da página, então o jogo abre e entra na mesma sala que os outros dois |
| US-22 | D | Como jogador de fora do Brasil, quero jogar em inglês, para entender as cartas | Dado a opção de idioma, quando escolho inglês, então todo o texto aparece em inglês, com o nome e o logo The Last Airmail |
| US-23 | D | Como jogador, quero melhorar e enfeitar o balão, para ele ter a cara da minha equipe | Dado a atualização instalada, quando abro um correio antigo, então as cartas continuam iguais e o balão aceita melhorias e enfeites; enfeite não muda regra |

## Implementation Decisions
- Godot 4.7.2 com GDScript tipado, com partes copiadas do Templo Torto: [ADR 0001](adr/0001-stack.md).
- Balão, vento e cartas são conta própria, em passo fixo, decidida por quem hospeda: [ADR 0002](adr/0002-balao-e-cartas.md).
- O online é provado no protótipo, antes da primeira ilha com arte.
- Sem servidor, banco de dados nem cadastro.
- Suporte pelo mesmo formulário dos seis jogos ([ARCHITECTURE](ARCHITECTURE.md)).

## Design Decisions
- Marca, cores e interface: [../DESIGN.md](../DESIGN.md) e [guia de marca](../design/brand/README.md).
- 3D com pixel art e contorno suave, câmera ortográfica, com o `pixel_view.gd` do Templo Torto.
- Lançamento só em português. Todo texto, inclusive as cartas, já nasce em arquivo de tradução.

## Testing Decisions
- Estratégia por parte: [TESTING.md](TESTING.md).
- Os dois testes mais importantes: toda ilha é alcançável a partir de qualquer outra, em toda dificuldade; e nenhuma carta some nem se duplica.
- Se a carta emociona, só gente lendo diz.

## Out of Scope
- Do lançamento: melhorias no balão, enfeitar o balão, duas pessoas no mesmo computador, outros idiomas e jogar com desconhecidos.
- Proposta: voz gravada, escrever cartas para outros jogadores, celular e console.

## Medidas de sucesso (proposta)
- **Protótipo:** o agente testa no Mac e no Nitro, sozinho e com as duas máquinas na mesma sala, e tudo funciona. Quando o Lucas joga, o sinal bom é: ele percebe, sem explicação, que a altura muda o rumo. Se não, a regra do vento muda antes da arte. O teste com três pessoas foi adiado em 2026-12-26; o teste do Lucas não trava. A diversão que ninguém testou é um risco aceito.
- **Lançamento:** três pessoas de fora terminam a história online, uma em cada sistema, sem ajuda, e pelo menos uma relê uma carta no álbum.

## Further Notes
- **Parecido no tema.** SkyMail Simulator, ainda não lançado, também tem correio de balão e até quatro pessoas. O nosso se separa pela história com fim, pelas cartas escritas e pelos postos. Conferir de novo antes da página da loja.
- **Emoção sem apelação.** Ninguém morre na história. Saudade e gratidão, com humor leve.
- **Cartas são o conteúdo mais caro.** São 36 textos curtos com as respostas do final, escritos, revisados e testados em voz alta. Texto feito com IA é registrado em `docs/ASSETS.md`.
- **Preço:** grátis por enquanto, decisão do Lucas de 2026-12-25.

### Decisões da revisão
Valem desde a aprovação de 2026-12-26:
1. O balão não tem leme: a equipe só muda de altura para achar o vento certo.
2. A carta principal nunca cai, e carta curta que caiu pode ser buscada depois, sem se perder de vez.
3. O jogo não tem dinheiro nem loja; os três ajudantes e o balão maior chegam com as entregas.
4. As seis ilhas são Farol, Moinhos, Varais, Neblina, Chaminés e Neve, cada uma com seu vento e sua pessoa.
5. O carteiro aposentado se chama Seu Anselmo, está vivo, e a última entrega são as primeiras cartas que ele recebe na vida.
6. O final da história fica visível no repositório público.
7. O jogo é grátis por enquanto, como os outros cinco.
