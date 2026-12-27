# Backlog: O Último Carteiro

Fonte das issues iniciais. `~/.claude/templates/criar-issues.sh` lê este arquivo e cria uma issue por bloco `## `. Depois de criadas, a issue no GitHub é a fonte e este arquivo vira histórico.

Formato do bloco: `## título`, linhas de metadado (`id:`, `labels:`, `pai:` vira sub-issue, `depende:` vira "bloqueada por") e corpo em Markdown.

Status: Aprovado em 2026-12-26 (Lucas).

## epic: Fundação
id: fundacao
labels: epic

Base do projeto antes do protótipo: esteira, contas externas e projeto vazio.

## epic: MVP
id: mvp
labels: epic
depende: fundacao

Protótipo cinza, três primeiras ilhas completas com arte e lançamento com as 6 ilhas e o voo final.

## epic: Depois do lançamento
id: depois
labels: epic
depende: mvp

Versão em inglês, melhorias e enfeites no balão. Novas histórias entram aqui.

## chore(ci): esteira de CI e lefthook rodando
id: ci
labels: fundacao
pai: fundacao

Rodar cada passo do CI localmente, `lefthook install`, ligar o CI no GitHub e marcar como obrigatório.

Aceite: PR de teste passa no CI; commit com segredo é barrado pelo hook.

## chore(net): cadastro do jogo na Epic
id: epic-cadastro
labels: fundacao
pai: fundacao

O Lucas cria o produto na Epic e guarda as credenciais fora do git. O repositório recebe só os nomes das variáveis.

Aceite: `.env.example` com os nomes; sala criada em teste local.

## chore(suporte): ligar o jogo ao formulário comum
id: formulario
labels: fundacao
pai: fundacao

O formulário é o mesmo dos seis jogos, criado na issue de suporte do Palco Abaixo. Aqui entra só o nome do jogo e o endereço.

Aceite: resposta de teste chega com O Último Carteiro e a versão.

## chore(build): projeto vazio exportado para os três sistemas
id: esqueleto
labels: prototipo
pai: mvp
depende: ci

Criar `project.godot`, pastas, gdUnit4 e `export_presets.cfg`, copiando do Templo Torto o que a arquitetura lista. Conferir de novo as versões do ADR 0001 antes de instalar.

Aceite: os três arquivos saem do CI e abrem em máquina real.

## feat(net): quatro postos com atraso simulado no mesmo Mac
id: rede-local
labels: prototipo
pai: mvp
depende: us-03, us-04

Quatro instâncias, a 100 ms, com troca de altura, queda e busca de carta, conforme o ADR 0002.

Aceite: os critérios do ADR 0002 cumpridos em cinco voos seguidos; resultado registrado nele.

## test(playtest): protótipo cinza com gente jogando
id: playtest
labels: prototipo
pai: mvp
depende: us-05, us-06

Roteiro com as perguntas da seção 13 do GDD: primeiro só o voo, depois com uma carta de verdade para ler, sozinho e online.

Aceite: respostas registradas e decisão do Lucas: seguir, mudar ou parar.

## docs(design): prototipar e aprovar as telas
id: telas
labels: fatia-vertical, design
pai: mvp
depende: playtest

Um protótipo por tela de `design/telas.md`, com os tokens do `DESIGN.md`.

Aceite: toda tela do lançamento com protótipo e data de aprovação.

## feat(ui): menu, mapa, sala, postos, HUD, entrega e pausa
id: interface
labels: fatia-vertical, design
pai: mvp
depende: telas, us-06, us-09, us-11, us-12, us-13

Telas T01 a T06, T10 e T12 no lugar dos textos e atalhos do protótipo. As outras telas ficam nas próprias histórias.

Aceite: cada tela igual ao protótipo aprovado, usável só com teclado ou só com controle; sala criada e acessada por código sem linha de comando.

## docs(assets): teste de arte de uma ilha e do balão
id: arte
labels: fatia-vertical, design
pai: mvp
depende: playtest

Um aprendiz, o balão pequeno e a ilha do Farol na Godot, com contorno suave e tons de aquarela. O teste também mostra se dá para perceber a altura.

Aceite: vídeo curto e capturas em três tamanhos de janela aprovados pelo Lucas, com a faixa de vento legível.

## docs(cartas): escrever as cartas das três primeiras ilhas
id: textos-fatia
labels: fatia-vertical
pai: mvp
depende: playtest

As 3 cartas principais e as 12 curtas de Farol, Moinhos e Varais, em `ui/texts.csv`.

Aceite: todas lidas em voz alta e aprovadas pelo Lucas, dentro do tamanho do GDD; origem registrada em `docs/ASSETS.md`.

## docs(cartas): escrever as cartas restantes e o final
id: textos
labels: lancamento
pai: mvp
depende: textos-fatia, us-08

As 3 cartas principais e as 12 curtas de Neblina, Chaminés e Neve, e as 6 respostas do final, em `ui/texts.csv`.

Aceite: todas lidas em voz alta e aprovadas pelo Lucas, dentro do tamanho do GDD; origem registrada em `docs/ASSETS.md`.

## feat(audio): som e música do lançamento
id: audio
labels: lancamento
pai: mvp
depende: us-19

Maçarico, faixas de vento, apertos, papel, sino e música das seis ilhas, com origem em `docs/ASSETS.md`.

Aceite: toda ação importante tem som e equivalente visual.

## US-01: voar pela altura
id: us-01
labels: feature, prototipo
pai: mvp
depende: esqueleto

Como jogador, quero subir e descer para achar o vento certo, para chegar sem leme.

No protótipo, o balão é um bloco cinza e as faixas são linhas no céu, com o vento da ilha Farol.

Aceite: Dado o balão no ar, quando mudo de faixa, então o rumo e a velocidade passam a ser os daquela faixa; parado em qualquer uma delas, não chego à ilha; se passo dela ou me afasto 300 metros da linha reta, o vento me traz de volta.

## US-02: ler o vento no mapa
id: us-02
labels: feature, prototipo
pai: mvp
depende: us-01

Como jogador, quero ver o vento das outras faixas e marcar uma altura, para guiar o grupo.

Aceite: Dado que estou no mapa, quando olho a luneta, então vejo rumo e força das faixas que a dificuldade permite; a marca no mastro aparece para todos; quem não está no mapa vê só a marca.

## US-03: quatro postos
id: us-03
labels: feature, prototipo
pai: mvp
depende: us-02

Como jogador, quero cuidar de um posto fixo no voo, para depender da minha equipe.

Aceite: Dado de 1 a 4 pessoas, quando o voo começa, então os quatro postos têm dono; quem tem mais de um troca só entre os seus; posto deixado fica como estava; no voo seguinte, o jogo sugere outro posto.

## US-04: carta que cai e volta
id: us-04
labels: feature, prototipo
pai: mvp
depende: us-01

Como jogador, quero buscar a carta que caiu, para nenhuma história se perder.

No protótipo, uma tecla derruba a carta, sem aperto.

Aceite: Dado uma carta curta que caiu, quando desço até as nuvens baixas, então consigo pegá-la com a rede; se não busco, ela fica marcada no mapa e aparece de novo quando voo para a mesma ilha; o total de cartas sempre fecha, e a principal nunca cai.

## US-05: jogar sozinho sem internet
id: us-05
labels: feature, prototipo
pai: mvp
depende: us-03, us-04

Como jogador, quero voar sozinho e sem internet, para jogar em qualquer lugar.

No protótipo, o voo abre direto, sem menu.

Aceite: Dado um computador sem internet, sem addon da Epic e sem credencial, quando começo um voo, então tenho um ajudante que cuida das cartas e consigo chegar à ilha.

## US-06: jogar com amigos pela internet
id: us-06
labels: feature, prototipo
pai: mvp
depende: rede-local, epic-cadastro

Como jogador, quero entrar no correio de um amigo com um código, para voar de casas diferentes.

No protótipo, criar e entrar na sala é por argumento de linha de comando, sem tela. A tela da sala vem na issue `interface`.

Aceite: Dado dois computadores em redes diferentes, quando um cria a sala e o outro digita o código, então o voo começa sem mexer no roteador; com 100 ms de atraso, todos veem as mesmas cartas entregues; quando um convidado cai, então os postos dele passam para quem tem menos; quando quem hospeda sai, então todos veem o aviso em até 10 segundos.

## US-07: pouso e entrega a pé
id: us-07
labels: feature, fatia-vertical
pai: mvp
depende: us-04

Como jogador, quero pousar com cuidado e levar as cartas até a porta, para a entrega ser minha.

Aceite: Dado o ar calmo da ilha, quando toco o chão a até 2 m/s, então nenhuma carta cai; acima disso, cai uma; a pé, chego a todas as caixas e à porta em até 60 metros.

## US-08: carta lida e álbum
id: us-08
labels: feature, fatia-vertical
pai: mvp
depende: us-07, telas

Como jogador, quero ouvir quem recebe ler um trecho e reler depois, para me importar com a entrega.

Aceite: Dado a carta principal entregue, quando a pessoa lê, então o trecho fica na tela até eu avançar, sem relógio nem aperto; depois ele está no álbum, junto das curtas entregues.

## US-09: ilhas Farol, Moinhos e Varais
id: us-09
labels: feature, fatia-vertical
pai: mvp
depende: us-07, arte, textos-fatia

Como jogador, quero visitar três ilhas em qualquer ordem, para escolher meu caminho.

Aceite: Dado as três ilhas, quando voo entre elas em qualquer ordem no médio, então cada voo chega em até 12 minutos, sozinho ou em grupo; o vento de cada uma segue a regra do GDD.

## US-10: furo no balão
id: us-10
labels: feature, fatia-vertical
pai: mvp
depende: us-03

Como jogador, quero remendar um furo com selos, para salvar o voo em equipe.

Aceite: Dado o aviso de furo, quando três selos são colados, então o balão volta a subir; sem remendo, ele desce até as nuvens baixas e espera; o voo nunca termina por isso.

## US-11: ajudantes e balão que cresce
id: us-11
labels: feature, fatia-vertical
pai: mvp
depende: us-03, us-07

Como jogador, quero ganhar ajuda conforme entrego, para cuidar do que importa.

Aceite: Dado as entregas feitas, quando chego a 1, 2 e 4, então cada ajudante aparece uma vez e faz só a sua tarefa; em 2 e 4, o balão cresce e balança menos; não existe ajudante de mapa nem compra.

## US-12: três dificuldades
id: us-12
labels: feature, fatia-vertical
pai: mvp
depende: us-10

Como jogador, quero fácil, médio e difícil, para ajustar o desafio.

Aceite: Dado a escolha antes do voo, quando mudo a dificuldade, então mudam só as faixas visíveis, o tempo de aviso e a inclinação que a sacola aguenta; cartas e história são iguais.

## US-13: quatro aprendizes
id: us-13
labels: feature, fatia-vertical
pai: mvp
depende: telas

Como jogador, quero escolher um aprendiz, para me reconhecer no cesto.

Aceite: Dado qualquer aprendiz, quando escolho, então só a aparência muda; duas pessoas não usam o mesmo; os quatro se distinguem também em imagem cinza.

## US-14: correio guardado
id: us-14
labels: feature, fatia-vertical
pai: mvp
depende: us-08, us-11

Como jogador, quero que ilhas, cartas e ajudantes fiquem guardados, para continuar depois.

Aceite: Dado uma entrega concluída, quando o jogo fecha no meio da gravação ou abre um arquivo de versão antiga, então o progresso anterior continua legível; arquivo de versão mais nova não é sobrescrito.

## US-15: opções e acessibilidade
id: us-15
labels: feature, fatia-vertical
pai: mvp
depende: telas

Como jogador, quero ajustar som, controles, texto e movimento, para jogar com conforto.

Aceite: Dado as opções, quando mudo algo e reabro o jogo, então a escolha continua valendo; tudo funciona só com teclado ou só com controle; a letra de mão pode virar fonte simples; reduzir movimento tira o balanço da tela e o clarão.

## US-16: tempestade
id: us-16
labels: feature, lancamento
pai: mvp
depende: us-10

Como jogador, quero enfrentar uma tempestade em equipe, para o voo calmo ter um aperto.

Aceite: Dado o aviso, quando a tempestade chega, então ela dura 30 segundos e dá para passar por cima, por baixo ou atravessar; com o cesto nivelado, nenhuma carta cai; o voo nunca termina por isso.

## US-17: ilhas Neblina, Chaminés e Neve
id: us-17
labels: feature, lancamento
pai: mvp
depende: us-09, us-16

Como jogador, quero completar as seis ilhas em qualquer ordem, para conhecer todo o céu.

Aceite: Dado as 36 rotas possíveis, quando voo em qualquer uma, em qualquer dificuldade, sozinho ou em grupo, então chego em até 12 minutos sem contar apertos; o quinto e o sexto voo têm dois apertos, seja qual for a ilha.

## US-18: história do correio
id: us-18
labels: feature, lancamento
pai: mvp
depende: us-17, telas

Como jogador, quero descobrir quem foi o carteiro, para entender o que recebi.

Aceite: Dado qualquer ordem de ilhas, quando faço cada entrega, então a cena da agência combina com o número de entregas e nunca cita ilha ainda não visitada; a cena pula na hora sozinho e, em grupo, quando todos aceitam.

## US-19: última entrega
id: us-19
labels: feature, lancamento
pai: mvp
depende: us-18

Como jogador, quero levar as respostas a quem sempre entregou, para fechar a história.

Aceite: Dado as seis ilhas entregues, quando termina a cena da sexta entrega, então abre um voo curto, sem aperto, até a casa de Seu Anselmo, com uma resposta de cada ilha; carta curta não buscada não impede o final.

## US-20: falar com a gente
id: us-20
labels: feature, lancamento
pai: mvp
depende: telas, formulario

Como quem joga, comprou ou instalou, quero pedir ajuda, avisar de erro ou mandar ideia, para o jogo melhorar.

Aceite: Dado o menu ou a pausa, quando escolho Fale com a gente, então o formulário abre no navegador com jogo e versão, e nada mais, no endereço; o contato é opcional e pede consentimento; sem navegador, a tela mostra o endereço para copiar.

## US-21: baixar e abrir
id: us-21
labels: feature, lancamento
pai: mvp
depende: us-05, us-06, us-12, us-13, us-14, us-15, us-19, us-20, audio, loja

Como jogador de Mac, Windows ou Linux, quero baixar e abrir sem ajuda, para jogar com qualquer amigo.

Aceite: Dado um computador limpo de cada sistema, quando sigo as instruções da página, então o jogo abre e entra na mesma sala que os outros dois.

## US-22: versão em inglês
id: us-22
labels: feature, depois-do-lancamento
pai: depois
depende: us-21

Como jogador de fora do Brasil, quero jogar em inglês, para entender as cartas.

Aceite: Dado a opção de idioma, quando escolho inglês, então todo o texto aparece em inglês, com o nome e o logo The Last Airmail.

## US-23: melhorias e enfeites no balão
id: us-23
labels: feature, depois-do-lancamento
pai: depois
depende: us-21

Como jogador, quero melhorar e enfeitar o balão, para ele ter a cara da minha equipe.

Aceite: Dado a atualização instalada, quando abro um correio antigo, então as cartas continuam iguais e o balão aceita melhorias e enfeites; enfeite não muda regra.

## docs(loja): página, capa e imagens da loja
id: loja
labels: lancamento, design
pai: mvp
depende: us-19, arte, textos

Capa com o logo sobre arte do jogo, imagem do balão entre duas ilhas, texto da página, instruções para abrir, aviso de privacidade e declaração de uso de IA. Comparar antes com SkyMail Simulator.

Aceite: página completa em rascunho, sem contar o final, aprovada pelo Lucas antes de publicar.

Mídia e divulgação (GIFs, banner, trailer, miniatura, devlog e conferência) seguem `docs/PUBLISH.md` da pasta `draft-take` do estúdio, fora deste repositório.
