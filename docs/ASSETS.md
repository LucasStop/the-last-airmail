# Assets: O Último Carteiro

Lista de produção e registro de origem. Arquivo sem linha aqui não entra no jogo. A coluna IA alimenta a declaração exigida por itch.io e Steam.

Regra: só entra em repositório público o que permite redistribuição do arquivo.

## Onde cada coisa é feita

| Tipo | Ferramenta | Original | No jogo |
|---|---|---|---|
| Aprendizes, balão, ilhas e objetos | Blockbench | `art/models/*.bbmodel` | `assets/models/*.glb` |
| Paleta e peças da interface | Pixelorama | `art/ui/*.pxo` | `assets/ui/*.png` |
| Montagem das ilhas | Editor da Godot | `game/ilhas/*.tscn` | o mesmo arquivo |
| Efeitos sonoros | A decidir na issue de áudio; o Templo Torto usa Earshot | `art/audio/` | `assets/audio/sfx/` |
| Música | A decidir na issue de áudio; o Templo Torto usa ACE-Step | pedido em texto, anotado aqui | `assets/audio/music/` |
| Logo e ícone | SVG gerado por script | `design/brand/` | `assets/ui/` |

## Lista de produção
Status: aprovado em 2026-12-26 (Lucas).

| ID | Nome | Tipo | Marco | Estado |
|---|---|---|---|---|
| A01 | Quatro aprendizes | personagem | fatia | a fazer |
| A02 | Balão em três tamanhos, com cesto | objeto | fatia | a fazer |
| A03 | Ilhas Farol, Moinhos e Varais | cenário | fatia | a fazer |
| A04 | Zuleide, Tobias e Irene | personagem | fatia | a fazer |
| A05 | Três ajudantes | personagem | fatia | a fazer |
| A06 | Cartas, sacola, selos e rede | objeto | fatia | a fazer |
| A07 | Agência e Seu Anselmo | cenário e personagem | lançamento | a fazer |
| A08 | Ilhas Neblina, Chaminés e Neve | cenário | lançamento | a fazer |
| A09 | Caio, Lourdes e Otávio | personagem | lançamento | a fazer |
| A10 | Tempestade e nuvens | efeito | lançamento | a fazer |
| A11 | 36 cartas e respostas | texto | lançamento | a fazer |
| A12 | Cenas da história | ilustração | lançamento | a fazer |

## Origem e licença

| Arquivo | Autor / fonte | Licença | IA | Alterações |
|---|---|---|---|---|
| `design/brand/logo-*`, `design/brand/icone*` | Claude (IA), escolha de Lucas Stopinski | reservada, ver `LICENSE-ASSETS.md` | sim | nenhuma |
| `design/brand/fonte/Gloock-Regular.ttf` | Gloock, Google Fonts | SIL OFL 1.1 | não | nenhuma |
