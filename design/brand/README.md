# Guia de marca: O Último Carteiro

Status: aprovada em 2026-12-25 (Lucas).

Em português: **O Último Carteiro**. Em inglês: **The Last Airmail**. Estúdio: **Draft Take**.

## Conceito
- **Produto:** jogo de voo em balão, em que uma equipe entrega cartas entre ilhas do céu.
- **Público:** de 1 a 4 pessoas, no computador; quem procura história e um ritmo mais calmo.
- **Personalidade:** terno, calmo, saudoso.
- **Ideia central:** selo postal e carta guardada. O balão é um envelope com lacre.
- **Visual do jogo:** contorno suave e colorido, tons de aquarela e papel antigo.
- **Evitar:** fofura genérica, traço de anime, mascote, tristeza pesada.

## Logo

| Arquivo | Uso |
|---|---|
| `logo-pt.svg`, `logo-pt.png` | Versão completa em português |
| `logo-en.svg`, `logo-en.png` | Versão completa em inglês, com o mesmo desenho |
| `logo-pt-uma-cor.svg`, `logo-en-uma-cor.svg` (e PNG) | Uma cor só: impressão, carimbo, marca d'água |
| `icone.svg`, `icone.png`, `icone-32.png` | Versão reduzida: balão em forma de envelope. Aplicativo, avatar, janela |

- **Regra própria:** O lacre é sempre vermelho. O carimbo postal nunca cobre o nome.
- **Área livre:** 5% da largura do logo em todos os lados.
- **Tamanho mínimo:** logo completo com 240 px de largura; abaixo disso, usar o ícone.
- **Fundos:** creme, branco ou azul bem claro. Não usar sobre noite, vermelho ou céu da marca. Sobre cena do jogo ou fundo escuro, pôr uma chapa clara atrás.
- **Dentro do jogo:** usar o PNG. A Godot pode não desenhar os filtros e recortes do SVG.
- **Origem:** gerado por `draft-take/ferramentas/`, fora deste repositório. O SVG daqui é o mestre.

## Cores

| Nome | Cor | Função |
|---|---|---|
| céu | `#8CB9D9` | fundo do selo e do ícone |
| vermelho | `#B8433F` | segunda linha do nome, lacre |
| noite | `#263A5E` | contorno e texto |
| creme | `#F6ECD9` | papel e balão |
| dourado | `#D9A441` | cesto, sublinhado, luz |

Contraste medido. Texto pequeno pede pelo menos 4,5; texto grande e ícone, 3.

| Texto | Fundo | Contraste | Uso |
|---|---|---|---|
| noite | creme | 9,6 | qualquer texto |
| vermelho | creme | 4,5 | qualquer texto |
| noite | céu | 5,4 | qualquer texto |
| noite | dourado | 5,0 | qualquer texto |

## Fontes
- **Título e logo:** Gloock, em `fonte/Gloock-Regular.ttf`, licença OFL em `fonte/OFL.txt`. Tem os acentos do português. Só em títulos curtos.
- **Texto e interface:** Nunito (proposta), licença OFL, a mesma do Templo Torto. Entra em `assets/fonts/` quando a interface começar.

## Tom de voz
Frases curtas, em português do Brasil, com "você". Humor na situação, nunca contra quem joga. Erro diz o que houve e o próximo passo.

| Momento | Exemplo |
|---|---|
| Entrega | Ela leu duas vezes antes de responder. |
| Carta caída | Uma carta desceu para as nuvens baixas. Dá para buscar. |
| Tempestade | Vento forte à frente. Baixem o fogo. |

## Usos proibidos
- Esticar, girar, trocar cores ou refazer o nome com outra fonte.
- Acrescentar brilho, degradê ou sombra que não esteja no desenho.
- Usar a versão completa em tamanho de ícone.
- Misturar o nome em português com o desenho em inglês, ou o contrário.

## Loja
Capas e imagens da Steam e do itch.io dependem de cenas do jogo e ficam para uma issue própria. O logo vai sobre arte do jogo, sem frase de propaganda. A capa pequena usa logo grande e, no máximo, um personagem.

## Uso de IA
Logo e ícone foram desenhados por IA (Claude, em SVG) e escolhidos por Lucas Stopinski. Isso entra em `docs/ASSETS.md` e na declaração da Steam.
