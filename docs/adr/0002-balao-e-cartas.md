# ADR 0002: Balão, vento e cartas

- Status: aceita, aprovada em 2026-12-26 (Lucas)
- Data: 2026-12-26

## Contexto
Até quatro pessoas mexem no mesmo balão, e o rumo depende da altura a cada instante. As ilhas podem ser visitadas em qualquer ordem, o que dá 36 rotas, e nenhuma pode ficar sem saída. Uma simulação feita no planejamento mostrou o risco: com um vento fixo em cada região do céu, 12 das 36 rotas não chegavam no médio. Mostrou também o contrário: com faixas a menos de 50 graus da linha reta, ficar parado numa delas chegava em 84 de 180 casos, e a escolha da altura perdia o sentido. A física da engine não garante resultado igual em computadores diferentes.

## Decisão
1. O balão é conta de `core/`, em passo fixo: altura, faixa, posição e inclinação.
2. O vento do voo pertence à ilha de destino e é medido a partir da linha reta até ela.
3. Se o balão passa da ilha ou se afasta 300 metros da linha, ela recomeça de onde ele está. O vento sempre traz de volta.
   Por isso, toda faixa se desvia pelo menos 50 graus da linha, e um teste confere que nenhuma chega sozinha.
4. Toda carta tem número e um lugar por vez: agência, bolso, sacola, nuvem, mão ou entregue.
5. Quem hospeda decide balão, cartas e apertos. O convidado envia pedido.
6. A chama e o som aparecem na hora para quem apertou. A mudança de altura chega com a confirmação.

## Alternativas consideradas
- **Vento fixo por região do céu:** mais natural, mas deixou rotas sem saída na simulação.
- **Balão com a física da engine:** balanço mais solto, mas difícil de igualar na rede e de testar.
- **Leme ou hélice:** mais fácil de entender, mas tira a ideia central do voo.

## Como confirmar
Protótipo cinza com quatro instâncias, a 100 ms, em cinco voos seguidos com queda e busca de carta. Aprovado quando nenhuma carta some ou se duplica, a entrega final é igual em todos, o balão não salta mais de 0,5 m e a altura começa a mudar até 250 ms depois do botão do convidado.

## Consequências
- **Positivas:** todas as rotas testáveis sem cena; pouca coisa trafega; ilha nova é só dado novo.
- **Negativas:** o vento não é realista, e o jogo precisa mostrar com clareza que ele muda de ilha para ilha.
