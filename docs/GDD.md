# GDD: O Último Carteiro (The Last Airmail)

Documento de design do jogo: regras, conteúdo e sensação. Histórias e aceite ficam no [PRD](PRD.md); visual no [DESIGN](../DESIGN.md); origem dos arquivos em [ASSETS](ASSETS.md).

Status: aprovado em 2026-12-26 (Lucas).

Como ler: o que não tem marca foi decidido pelo Lucas em 2026-12-25. O que tem **(proposta)** foi sugerido por IA e aceito como ponto de partida nessa aprovação; pode mudar com o protótipo.

## 1. Resumo
- **Em uma frase:** quatro aprendizes voam num balão sem leme, procurando em cada altura o vento que leva as cartas até ilhas no céu.
- **Gênero, câmera e jogadores:** aventura cooperativa de voo e entrega, em 3D com pixel art e contorno suave. De 1 a 4 pessoas, sozinho ou online. Câmera oblíqua que acompanha o balão (proposta).
- **Duração:** 6 ilhas, cerca de 1 hora com entregas e cenas.
- **Clima:** emocionante, em ritmo calmo com apertos.
- **Pilares**, em ordem de desempate (proposta):
  1. A carta importa mais que o voo. Tudo leva à hora em que alguém lê.
  2. Ninguém manda no vento. O grupo escolhe a altura, e a altura escolhe o rumo.
  3. Nada se perde para sempre. O aperto custa tempo, nunca a história.

### Parentes próximos e o que muda

| Jogo | Em comum | O que muda aqui |
|---|---|---|
| SkyMail Simulator (não lançado) | Correio de balão acima das nuvens, até quatro pessoas | Uma história com fim, cartas escritas uma a uma e um posto para cada pessoa |
| A Short Hike | Ritmo calmo, gente para conhecer | Voo em equipe, com função para cada um |
| Mail Time | Entregar cartas a pé | O caminho é o jogo, e o vento muda em cada ilha |

## 2. Ciclo de jogo
- **A cada segundo:** ler o vento, pedir uma altura, subir ou descer, equilibrar o cesto, cuidar da sacola.
- **A cada voo:** escolher a ilha, dividir os postos, voar, pousar, entregar em mãos, ouvir a carta.
- **Entre voos:** cena curta, álbum, próxima ilha.

## 3. Regras

### Balão e vento
1. O balão não tem leme nem motor. Quem joga só muda a altura (proposta).
2. O céu tem cinco faixas de altura, e em cada uma o vento sopra para um lado e com uma força (proposta).
3. O vento do voo é o da ilha de destino. Por isso, as ilhas podem ser visitadas em qualquer ordem (proposta).
4. Nenhuma faixa leva até a ilha: todas se desviam pelo menos 50 graus da linha reta. É preciso alternar entre um vento que puxa para a esquerda e outro que puxa para a direita (proposta).
5. Cada voo parte da ilha onde a equipe está. Depois da entrega, a cena na agência aparece sem voo de volta (proposta).
6. Quem passa da ilha ou se afasta demais não se perde: o vento faz a curva e traz de volta (proposta).
7. Em volta de cada ilha o ar é calmo. Ali o balão desce sem ser levado (proposta).
8. O balão começa pequeno e cresce duas vezes com a história, depois da segunda e da quarta entrega. O maior balança menos (proposta).

### Postos
As funções são fixas dentro do voo e trocam entre os voos. O jogo sugere o rodízio, e o grupo pode mudar (proposta).

| Posto | O que faz | O que decide (proposta) |
|---|---|---|
| Fogo | Acende o maçarico para subir, abre a válvula para descer | Quando parar, porque o balão demora a responder |
| Lastro | Move os sacos para nivelar o cesto, solta água para subir depressa, joga a corda no pouso | Quando gastar a água, que só volta ao atravessar nuvem |
| Mapa | Lê o vento com a luneta e marca no mastro a altura pedida | Que faixa seguir e quando trocar |
| Cartas | Segura a sacola, recolhe carta caída com a rede, remenda furo com selos | O que proteger primeiro |

Só quem está no mapa vê o vento das outras faixas. Os demais veem a marca no mastro (proposta).

Todo posto sempre tem dono. Com menos gente, alguém fica com mais de um e troca só entre os seus, com um botão (proposta). Posto deixado sozinho fica como estava: fogo mantém a altura, sacos parados, sacola amarrada (proposta).

| Pessoas (proposta) | Divisão sugerida, que o grupo pode mudar antes de sair |
|---|---|
| 4 | Um posto para cada pessoa |
| 3 | Uma pessoa cuida do mapa e das cartas |
| 2 | Uma cuida do fogo e do lastro; a outra, do mapa e das cartas |
| 1 | Fogo, lastro e mapa; um ajudante já cuida das cartas desde o primeiro voo |

### Cartas
1. Cada ilha recebe cinco cartas: uma principal e quatro curtas (proposta).
2. A carta principal vai no bolso de quem voa e nunca cai. A história não depende de sorte (proposta).
3. As quatro curtas vão na sacola. Cesto muito inclinado ou pouso forte derruba uma por vez (proposta).
4. **Carta caída desce até as nuvens mais baixas, e dá para buscá-la num desvio do caminho.** Ela plana com o mesmo vento do balão, então basta descer logo (proposta). O desvio deve levar de 1 a 3 minutos (estimativa, a conferir no protótipo).
5. Carta que ninguém buscou fica marcada no mapa, no caminho da ilha para onde ia. Para buscá-la depois, a equipe voa de novo para essa ilha, com o vento dela. Nunca some (proposta).

### Entrega
1. O balão pousa, e o grupo leva as cartas a pé até as caixas e a porta de quem recebe, em até 60 metros (proposta).
2. Quem recebe lê um trecho em voz alta, em texto na tela.
3. Depois, o trecho fica num álbum para reler.
4. Durante a leitura não há relógio nem aperto (proposta).

### Apertos
O voo é tranquilo, interrompido por tempestade, furo no balão ou pouso difícil. Todo aperto avisa antes (proposta).

| Aperto | A partir de (proposta) | Como funciona (proposta) |
|---|---|---|
| Pouso difícil | Primeiro voo | Descer a mais de 2 m/s derruba uma carta. A corda ajuda a frear |
| Furo no balão | Segundo voo | O balão perde altura até levar três selos de remendo. Não há queda: ele pousa nas nuvens baixas e espera |
| Tempestade | Terceiro voo | Dura 30 segundos e inclina o cesto. Dá para passar por cima, por baixo ou atravessar nivelando |

O voo tem no máximo um aperto além do pouso; o quinto e o sexto têm dois. Nenhum aperto encerra o voo (proposta).

### Ajudantes
Ganham-se ajudantes ao longo da história, e cada um automatiza uma tarefa. Não há dinheiro nem loja: eles chegam com as entregas (proposta).

| Ajudante (proposta) | Chega | O que faz |
|---|---|---|
| Quem separa a correspondência | Depois da primeira entrega; sozinho, já no primeiro voo | Segura a sacola e remenda furo |
| Quem cuida da horta | Depois da segunda | Nivela o cesto e joga a corda |
| Quem acende os lampiões | Depois da quarta | Sobe ou desce até a altura marcada |

São vizinhos da agência que perdem o medo de voar conforme as cartas chegam. Não existe ajudante de mapa, porque escolher o vento é o jogo (proposta). Num posto com pessoa, o ajudante só ajuda, e o trabalho sai um quarto mais rápido (proposta).

### Dificuldade
Fácil, médio e difícil, escolhidos antes do voo. O que muda é proposta.

| Muda | Fácil | Médio | Difícil |
|---|---|---|---|
| Faixas que o mapa mostra | todas | duas acima e duas abaixo | uma acima e uma abaixo |
| Aviso antes do aperto | 8 s | 5 s | 3 s |
| Inclinação que a sacola aguenta | 35 graus | 25 graus | 18 graus |

O mapa guarda o vento que já viu. As cartas e a história são iguais nas três. No cálculo, fácil e médio dão voos do mesmo tamanho; a diferença está na sacola e nos avisos.

### Número de pessoas
A ilha, o vento e as cartas são os mesmos (proposta). Mais gente significa mais mãos, não mais carta.

### Casos de borda (proposta)
- **Entrar no meio do voo:** a pessoa aparece no cesto e assume um posto de quem tem mais de um.
- **Alguém cai da conexão:** os postos passam para quem tem menos. Carta que estava na mão volta para a sacola.
- **Quem abriu a sala sai:** o voo termina sem valer. As cartas continuam na agência.
- **Dois pegam a mesma carta:** fica com quem o anfitrião viu primeiro.
- **Pausa sozinho:** o jogo para. **Pausa online:** só abre o menu de quem pausou.
- **Sair no meio do voo:** a ilha continua por fazer, sem castigo.

## 4. Números de balanceamento
Todos são proposta e moram em um arquivo de dados.

| Número | Valor inicial |
|---|---|
| Faixas de vento | 5, com 60 metros cada |
| Subir ou descer | 3 m/s; soltar água dobra a subida por 10 s |
| Água | 3 cargas; cada nuvem devolve uma |
| Ar calmo em volta da ilha | 120 metros |
| Vento que traz de volta | ao passar da ilha ou a 300 metros da linha reta |
| Remendo | 3 selos, 4 s cada |
| Balão | pequeno, médio e grande: balanço de 1, 0,85 e 0,7 vez |

### Vento de cada ilha
Desvio em relação à linha reta até a ilha, da faixa mais baixa para a mais alta. Negativo é para a direita.

| Ilha (proposta) | Desvio por faixa | Velocidade | Jeito próprio |
|---|---|---|---|
| Farol | 55°, −50°, 65°, −60°, 120° | 4 a 6 m/s | O vento não muda. Serve para aprender |
| Moinhos | −65°, 65°, −70°, 75°, −120° | 4,5 a 6,5 m/s | O rumo vai e volta a cada 4 minutos, até 15 graus |
| Varais | 60°, −55°, 50°, −65°, 110° | 4 a 6 m/s | Rajadas a cada 20 segundos; a roupa nos varais mostra quando vêm |
| Neblina | −60°, 50°, −50°, 55°, −130° | 4 a 5,2 m/s | Vento mais fraco, e o mapa só mostra uma faixa acima e uma abaixo; o sino indica a ilha |
| Chaminés | −55°, 60°, −50°, 55°, 125° | 4 a 6 m/s | O ar quente empurra para cima: sobe rápido, desce devagar |
| Neve | −60°, 55°, −60°, 50°, −120° | 5 a 7,4 m/s | Vento forte e ar frio: o fogo rende pouco mais da metade |

### Tempo de voo
Calculado por simulação das 36 rotas possíveis, sem contar apertos, buscas e pouso difícil. A média é entre todas as origens.

| Ilha | Em grupo, no médio | Sozinho, no médio | Em grupo, no difícil | Sozinho, no difícil |
|---|---|---|---|---|
| Farol | 6:53 | 6:29 | 6:47 | 6:37 |
| Moinhos | 7:11 | 7:20 | 7:11 | 7:19 |
| Varais | 5:46 | 6:10 | 5:46 | 6:16 |
| Neblina | 5:56 | 5:56 | 5:56 | 5:56 |
| Chaminés | 6:10 | 6:36 | 6:24 | 6:01 |
| Neve | 5:40 | 6:05 | 6:00 | 6:43 |

O voo mais longo de todos leva 11:33. Quem fica parado numa faixa só não chega: foram testadas as cinco faixas nas 36 rotas, 180 casos, e nenhum chegou.

Somando os seis voos, nas 720 ordens possíveis, são de 25 a 49 minutos em grupo, com média de 38; sozinho, a média é 39. Pouso, entrega e leitura somam cerca de 15 minutos, e as cenas com o voo final, cerca de 5 (estimativa). A história fica perto de 1 hora. Apertos e buscas acrescentam alguns minutos. O protótipo confirma.

## 5. Controles (proposta)

| Ação | Teclado e mouse | Controle |
|---|---|---|
| Mover saco, luneta e rede; andar na ilha | WASD ou mouse | Analógico esquerdo |
| Ação do posto: acender, soltar água, marcar altura, segurar a sacola | Espaço ou clique, segurar | A / Cruz |
| Segunda ação: válvula, corda, apagar marca, remendar | Shift, segurar | Gatilho direito, segurar |
| Pegar e entregar carta | E | X / Quadrado |
| Trocar entre os próprios postos | Q | Y / Triângulo |
| Aceno rápido | 1 a 4 | Direcional |
| Abrir o álbum | Tab | Select |
| Pausar | Esc | Start |

Toda tecla pode ser trocada. Não há voz no jogo. O **aceno rápido** aparece sobre a pessoa e diz "sobe", "desce", "espera" ou "olha ali".

## 6. Personagens
Pessoas, quatro aprendizes de carteiro. Só a aparência muda; todos fazem qualquer posto. Cada um tem cor, símbolo e silhueta (proposta):
- **Aprendiz de cachecol comprido:** alta, o cachecol mostra para onde o vento sopra.
- **Aprendiz de boné grande demais:** baixo, o boné cobre um olho.
- **Aprendiz de bolsa de selos:** redonda, com selos colados até no sapato.
- **Aprendiz de guarda-chuva nas costas:** magro, preparado para qualquer nuvem.

Duas pessoas não usam o mesmo aprendiz (proposta).

**Seu Anselmo** (nome proposto) é quem cuidou do correio a vida toda. Ele se aposenta, passa o balão adiante e fica na agência.

## 7. História
O último carteiro. Quem cuidava do correio se aposenta e passa o balão adiante; cada entrega mostra o que essa pessoa significou para as ilhas.

As ilhas podem ser visitadas em qualquer ordem. Por isso, a carta e a conversa são da ilha, e as cenas da agência contam as entregas feitas, não o lugar (proposta).

| Ilha (proposta) | Quem recebe | A carta principal | O que Seu Anselmo significou |
|---|---|---|---|
| Farol | Zuleide, que acende o farol | Da irmã com quem não fala há anos | Voltou todo mês com a mesma carta, até ela aceitar abrir |
| Moinhos | Tobias, que mói a farinha | De quem aprendeu com ele e abriu o próprio moinho | Levava farinha escondida a quem não podia pagar |
| Varais | Irene, que costura velas | Do marido, que trabalha em outro céu | Costurou com ela o pano deste balão |
| Neblina | Caio, menino que toca o sino | Da mãe, que volta no fim da estação | Dizia que só pousava por causa do sino, e era verdade |
| Chaminés | Lourdes, que fundia sinos | De uma ilha inteira, pedindo um sino novo | Inventava encomendas para ela não apagar o forno |
| Neve | Otávio, que observa estrelas | De uma criança que leu o livro dele | Subia até lá sem carta nenhuma, só para conversar |

| Entregas feitas (proposta) | Cena na agência |
|---|---|
| Nenhuma | Seu Anselmo entrega o quepe e o balão. Diz que quase ninguém mais escreve |
| 1 e 2 | Alguém manda uma resposta de volta. A caixa da agência, vazia há tempos, tem uma carta |
| 3 e 4 | Os aprendizes percebem que ele nunca recebeu uma carta em seu nome |
| 5 | As ilhas combinam alguma coisa e pedem segredo |
| 6 | A sacola volta cheia, e todas as cartas têm o mesmo destinatário |
| Final | Um último voo curto, sem aperto, até a casa dele. A última entrega é para quem sempre entregou |

Seu Anselmo está vivo e bem. O jogo é de saudade e gratidão, não de luto (proposta). Cenas de até 20 segundos, com texto, que podem ser puladas quando todos concordam (proposta).

## 8. Conteúdo do lançamento
- Um mapa com 6 ilhas em qualquer ordem, a agência no centro e o voo final.
- 30 cartas (proposta): 6 principais, de até 80 palavras, e 24 curtas, de até 40. O final acrescenta 6 respostas curtas.
- 4 aprendizes, 3 ajudantes (proposta), 3 tamanhos de balão (proposta) e 3 apertos.
- História completa, sozinho ou online.

### Depois do lançamento
Melhorias e enfeites no balão, e a versão em inglês.

## 9. Som e música (proposta)
- Cada faixa de vento tem um som, do grave ao agudo. Dá para achar a altura de ouvido.
- O maçarico é a respiração do jogo: longo, quente, com silêncio depois.
- A música quase some no voo e volta na leitura da carta, com o instrumento daquela ilha.
- No voo final tocam os seis instrumentos juntos.
- Toda ação importante responde em som e imagem, sem mudar o estado do jogo.

## 10. Progressão
- A ilha entregue fica guardada e pode ser visitada de novo, para buscar carta ou reler com quem recebeu.
- Online, o correio é de quem abriu a sala. Quem visita joga tudo e leva para o próprio álbum as cartas que ouviu, mas as ilhas não avançam no correio dele (proposta).
- Guarda (proposta): ilhas entregues, cartas no álbum, cartas nas nuvens, ajudantes e tamanho do balão.

## 11. Acessibilidade (proposta)
- Teclas e botões configuráveis; segurar ou alternar para fogo, válvula e sacola.
- Reduzir movimento: o cesto não balança na tela, e o clarão da tempestade some.
- Vento aparece em seta, número e som, nunca só em cor.
- A carta fica na tela até a pessoa avançar. Tamanho do texto ajustável, com fonte simples no lugar da letra de mão.

## 12. Fora do primeiro lançamento
Melhorias no balão, enfeitar o balão, duas pessoas no mesmo computador, outros idiomas e jogar com desconhecidos. Também ficam fora (proposta): voz gravada, escrever cartas para outros jogadores, celular e console.

## 13. Perguntas do protótipo e do playtest
1. Procurar o vento é gostoso sem carta nenhuma?
2. A pessoa entende, sem ler, que a altura muda o rumo?
3. Dá para perceber a altura do balão nesta câmera?
4. Os quatro postos têm o que fazer, mesmo no trecho calmo?
5. Sozinho, trocar de posto combina com o ritmo calmo?
6. Buscar uma carta caída parece vontade ou obrigação?
7. Alguém quis ler a carta até o fim? Alguém releu?
