# ADR 0001: Stack do projeto

- Status: aceita, aprovada em 2026-12-26 (Lucas)
- Data: 2026-12-25

## Contexto
Jogo cooperativo de voo em balão em 3D com pixel art, sozinho ou com até 4 pessoas online, para Mac, Windows e Linux, feito por uma pessoa com ajuda de agentes de código e orçamento zero até a Steam. O Templo Torto já usa e testou este conjunto.

## Decisão
Usar as mesmas ferramentas e versões do Templo Torto. As versões foram conferidas lá em 2026-12-22 e precisam de nova conferência ao começar o código.

| Camada | Escolha | Segunda opção | Motivo | Versão |
|---|---|---|---|---|
| Engine | Godot | Unity | Licença MIT, cenas em texto, exporta para os três sistemas a partir do Mac | 4.7.2 |
| Linguagem | GDScript tipado | C# | O netfox é feito nela | da engine |
| Rede | Multiplayer da Godot e netfox | Suavização sem previsão | Prevê o próprio movimento | 1.49.12 |
| Salas online | EOS pelo EOSG | noray | Atravessa o roteador sem servidor pago nem conta de quem joga | 3.1.0 |
| Testes | gdUnit4 | GUT | Roda por linha de comando e testa cenas | 6.2.3 |
| Lint e formato | gdtoolkit | formatador da GDQuest | gdlint e gdformat | 4.8.0 |
| CI | GitHub Actions e setup-godot | godot-ci | Grátis em repositório público | 2.5.0 |

## Alternativas consideradas
- **Unity:** madura, mas de código fechado e sem o que já está pronto no Templo Torto.
- **Biblioteca comum entre os jogos:** adiada. Só vale quando a mesma correção se repetir em vários repositórios.

## Consequências
- **Positivas:** custo zero, código e testes reaproveitados, uma só ferramenta para aprender.
- **Negativas:** correção no código copiado precisa ser levada de um jogo para o outro; dependência de addons mantidos por poucas pessoas.
- **Impacto em testes:** o CI não tem placa de vídeo, então visual e desempenho são conferidos em máquina real.
