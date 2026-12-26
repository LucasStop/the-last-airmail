# O Último Carteiro: DESIGN.md

Fonte única da identidade visual e dos padrões de interface. Regras do jogo ficam no [GDD](docs/GDD.md).

Status do design system: aprovado em 2026-12-26 (Lucas).

## 1. Brand
- Produto: jogo de voo em balão, em que uma equipe entrega cartas entre ilhas do céu.
- Público: de 1 a 4 pessoas, no computador; quem procura história e um ritmo mais calmo.
- Personalidade: terno, calmo, saudoso.
- Conceito visual: selo postal e carta guardada. O balão é um envelope com lacre.
- Visual do jogo: contorno suave e colorido, tons de aquarela e papel antigo.
- Anti-referências: fofura genérica, traço de anime, mascote, tristeza pesada.
- Logo, ícone, cores, fontes e regras de uso: [design/brand/README.md](design/brand/README.md)

## 2. Princípios
1. Ler a carta vem antes de enfeitar.
2. A silhueta identifica; a cor confirma.
3. Perigo aparece sempre em som e imagem.
4. O jogo é pixelado; o texto é nítido.

## 3. Imagem do jogo (proposta)

| Item | Regra |
|---|---|
| Altura interna | 360 linhas, ampliadas por número inteiro com `nearest` |
| Janela fora de 16:9 | O fator continua inteiro e a câmera mostra mais céu; nunca estica |
| Câmera | Ortográfica, oblíqua, acompanha o balão e mostra mais céu à frente. Não gira |
| Contorno | 1 pixel externo, suave: um tom mais escuro da própria cor do objeto; só o balão usa a cor `outline` |
| Luz | Cada ilha tem uma hora do dia, em 4 níveis, sombra de borda macia em pontilhado |
| Formas | Papel antigo, selo picotado, manchas de aquarela nas nuvens |
| Altura | Régua de cinco faixas ao lado do balão, com seta de vento em cada uma que o mapa já viu |
| Resposta | Entrega cola um selo na tela; aperto escurece as bordas, sem cobrir o balão |

Diferença para os outros jogos do estúdio: céu aberto, contorno colorido e suave, muito espaço vazio e poucos elementos na tela.

## 4. Tokens da interface (proposta)
Valores no tema da Godot. Nenhum componente usa valor literal. Tema único, claro.

### 4.1 Cor

| Token | Valor | Uso | Contraste |
|---|---|---|---|
| `background` | `#F6ECD9` | Fundo de tela |  |
| `surface` | `#FFFAF0` | Painel e HUD |  |
| `foreground` | `#263A5E` | Texto | 9,6 |
| `muted` | `#4E5D7A` | Texto secundário | 5,6 |
| `outline` | `#263A5E` | Bordas e contorno do jogo | 9,6 |
| `primary` | `#263A5E` | Ação principal, com texto branco | 11,3 |
| `highlight` | `#D9A441` | Seleção e destaque, com texto `foreground` | 5,0 |
| `danger` | `#9E352F` | Erro e perigo, com texto branco | 6,9 |
| `warning` | `#75490A` | Atenção | 6,6 |
| `focus-ring` | `#7A2E7A` | Foco de teclado e controle | 7,1 |

Contraste medido contra `background`, ou contra o texto indicado.

HUD sobre o jogo usa painel opaco, nunca texto solto.

### 4.2 Tipografia
Títulos em Gloock, texto e interface em Nunito. As duas têm licença OFL e acentos do português.

| Estilo | Tamanho / linha em 1080p | Fonte | Uso |
|---|---|---|---|
| `display` | 72 / 80 | Gloock | Entregue em mãos |
| `h1` | 48 / 56 | Gloock | Título de tela |
| `h2` | 32 / 40 | Gloock | Seção |
| `body` | 24 / 32 | Nunito 600 | Texto e botões |
| `caption` | 20 / 28 | Nunito 600 | Dicas e legendas |
| `code` | 40 / 48 | Nunito 700 | Código da sala |

O texto acompanha a altura da janela. A opção de tamanho vai de 100% a 150%.

### 4.3 Espaço, forma e movimento
- Escala em 1080p: 8, 16, 24, 32, 48, 64. Margem de segurança: 48.
- Raio de 8 em botão e 16 em painel. Borda de 3. Elevação é faixa sólida de 4, sem desfoque.
- Resposta de botão em 100 ms, painel em 200 ms, resultado em 400 ms.
- Com "reduzir movimento", a câmera não treme e o painel aparece sem deslizar.

### 4.4 Ícones
PNG de 16 × 16 ampliado por número inteiro, com contorno. O ícone de botão muda conforme teclado ou controle.

## 5. Componentes
Estados obrigatórios: padrão, foco, pressionado e desabilitado; carregando e erro quando houver rede.

| Componente | Variantes | Telas |
|---|---|---|
| Botão | primário, secundário, perigo | todas |
| Cartão de aprendiz | livre, ocupado, escolhido | T04 |
| Cartão de posto | livre, de uma pessoa, do ajudante, sugerido | T04 |
| Selo de ilha | por visitar, entregue, com carta nas nuvens | T02 |
| Seletor de dificuldade | fácil, médio, difícil | T02 |
| Campo de código | vazio, preenchido, erro | T03 |
| Régua de faixas | vista, não vista, atual, marcada | T05 |
| Nível do cesto | nivelado, perto do limite, inclinado | T05 |
| Sacola | número de cartas, carta caindo, vazia | T05 |
| Aviso de aperto | tempestade, furo, pouso rápido | T05 |
| Aceno rápido | sobe, desce, espera, olha ali | T05 |
| Folha de carta | lendo, avançar, letra de mão, fonte simples | T06, T07 |
| Página do álbum | carta guardada, espaço vazio | T07 |
| Quadro de cena | texto, avançar, pular | T08 |
| Linha de tecla | normal, ouvindo, conflito | T08 |
| Diálogo e aviso | confirmação, informação, erro | todas |

## 6. Padrões
- Tudo funciona só com teclado ou só com controle. O foco começa na ação principal.
- Um botão primário por tela.
- Espera de rede mostra texto depois de 300 ms, sempre com opção de cancelar.
- Só sair no meio do voo e apagar um correio pedem confirmação.

## 7. Acessibilidade
- Contraste mínimo de 4,5:1 em texto e 3:1 em ícone.
- Teclas configuráveis, texto ajustável, legendas, reduzir movimento.
- Vento, inclinação e aperto aparecem em seta, número ou som, nunca só em cor.
- Conferência manual com teclado, controle, imagem em cinza e som desligado.

## 8. Texto
- Português do Brasil, "você", frases curtas. Botão começa com verbo: "Criar sala".
- Erro diz o que houve e o que fazer: "Sala não encontrada. Confira o código com quem criou."
- Texto mora em `ui/texts.csv`, nunca na cena. O inglês entra depois, na mesma tabela.

## 9. Regras
Nenhuma tela é prototipada antes da B00 aprovada, nem implementada sem protótipo aprovado ([design/telas.md](design/telas.md)). Mudança em token ou componente atualiza este arquivo no mesmo PR.

## Histórico
- 2026-12-25: marca escolhida pelo Lucas; primeira versão deste documento.
