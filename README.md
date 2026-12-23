# Fila de Ofertas — página para GitHub Pages

Página estática de endereço fixo gratuito. O Aron abre o endereço uma vez no
celular do canal (WhatsApp Business), adiciona à tela inicial e usa como
aplicativo. Quando a Muse atualiza a fila, ela edita `fila.json` no
repositório; o Aron toca **⟳ Atualizar** no aparelho e puxa a versão nova,
sem baixar arquivo e sem perder o registro do que já enviou.

## Arquivos

- `index.html` — página autocontida (CSS/JS inline, sem dependências).
- `fila.json` — dados da fila (versão, estado inicial, itens).
- `teste.mjs` — teste da lógica: `node teste.mjs` (9 testes).

## Como funciona

- 3 abas: **Pronto para envio**, **Aguardando link**, **Aguardando promo**.
- Aguardando link tem filtro **Todos / AliExpress / Shopee**. Colar o link de
  afiliado e tocar **Adicionar à fila** monta o anúncio na aba Pronto e
  **continua na tela de aguardando link**, com filtro e posição mantidos.
- Copiar/compartilhar marca como enviado (verde) e move pra Aguardando promo.
  Menu **⋮** em cada anúncio: marcar enviado, desmarcar, copiar, compartilhar.
  Em baixa primeiro, com selo 🔻.
- Compartilhar tenta foto + texto (Web Share API). Sem foto conferida, avisa
  na tela e compartilha só o texto; se o compartilhamento não abrir, copia o
  texto. Nunca "clicar e nada acontecer".
- Progresso salvo no aparelho (`localStorage`): enviados, links colados, aba,
  filtro e posição de rolagem. A última `fila.json` baixada fica em cache no
  aparelho, então a página abre mesmo sem conexão (mostra aviso).
- **⟳ Atualizar** busca `fila.json` novo (cache-bust) e mescla: item novo
  entra, preço atualizado entra, estado e link colado do aparelho são
  preservados, nada reseta. Mostra "Fila atualizada ✓" ou "Já está na versão
  mais recente ✓" comparando o campo `versao`.

## Estado inicial (IMPORTANTE — fechar com o Aron)

O Aron relatou em 23/12/2026 que no celular do canal **já mandou quase tudo e
só faltam 2 prontos não enviados** (nomes ainda não informados). Por isso os
22 prontos identificáveis do histórico começam em **Aguardando promo** (já
enviados) — nada é apresentado como não enviado em massa.

Quando ele passar os nomes dos 2 que faltam, coloque os `id`s deles em
`estadoInicial.prontosPendentes` no `fila.json` (e suba a `versao`). Eles
passam a começar em **Pronto para envio** para quem ainda não mexeu neles no
aparelho. Se o Aron já tiver aberto a página e marcado/desmarcado algo, o
progresso do aparelho manda e não é sobrescrito.

Ids dos 22 prontos identificáveis:

| id | produto | preço (data no card) | link de afiliado |
|---|---|---|---|
| vara-mifine-microbite-ajing | Vara MIFINE MICROBITE AJING | R$ 268,45 | mapeado |
| molinete-piscifun-carbon-x | Molinete Piscifun Carbon X | R$ 261,06 | **não mapeado** |
| molinete-handing-m1 | Molinete Handing M1 | R$ 91,99 | mapeado |
| molinete-handing-elite-2000 | Molinete Handing Elite 2000 | R$ 122,99 | mapeado |
| kit-6-ferrinhos-akakuma | Kit 6 ferrinhos Akakuma | R$ 16,99 | mapeado |
| molinete-billings-2000 | Molinete Billings 2000 | R$ 46,57 | mapeado |
| carretilha-kyomo-air | Carretilha KYOMO AIR | R$ 221,24 | **não mapeado** |
| carretilha-dc-c1dc | Carretilha DC C1DC | R$ 120,99 | **não mapeado** |
| carretilha-falcan-iv-dc-seaknight | Carretilha FALCAN IV DC (SeaKnight) | R$ 251,36 | **não mapeado** |
| vara-biutifu-carbono | Vara BIUTIFU carbono | R$ 161,59 | mapeado |
| kit-50-iscas-vib | Kit 50 iscas VIB | R$ 49,63 | mapeado |
| vara-mavllos-resolute-bfs | Vara Mavllos Resolute BFS | R$ 145,40 | mapeado |
| ferrinho-vib-metal-5g | Ferrinho VIB metal 5g | R$ 13,81 | mapeado |
| kit-5-ferrinhos-gobass-caixa | Kit 5 ferrinhos GOBASS + caixa | R$ 16,23 | mapeado |
| carretilha-anatono-starfall-dc | Carretilha ANATONO Starfall DC | R$ 442,99 | mapeado |
| carretilha-lizard-golf-dc | Carretilha Lizard Golf DC | R$ 157,43 | mapeado |
| vara-hasida-butterfly-bfs | Vara HASIDA Butterfly BFS | R$ 245,10 | mapeado |
| molinete-kingdom-tertia-te1000 | Molinete Kingdom TERTIA TE1000 | R$ 188,83 | **não mapeado** |
| vara-daisen-akame | Vara Daisen Akame | R$ 185,16 no Pix | mapeado |
| mochila-bassdash | Mochila Bassdash | a partir de R$ 138,99 | **não mapeado** |
| molinete-seasir-oer-1500 | Molinete SEASIR OER 1500 | a partir de R$ 88,09 | **não mapeado** |
| micro-tappy | Micro Tappy | R$ 17,34 | **não mapeado** |

Os 8 sem link mapeado mostram campo pra colar o link de afiliado no card
(nenhum link foi inventado). Aguardando link começa com os **80** produtos
das levas de 20–23/12 (40 AliExpress + 40 Shopee), preço da data da indicação
mostrado no card.

## Atualizar a fila (rotina)

1. Editar `fila.json`: preços confirmados, quedas (`"queda": true`), indicações
   novas em `estadoInicial: "aguardando_link"` com id único e link limpo.
2. Subir `versao` (ex.: `2026-12-24.1`) e `atualizadoEm`.
3. Commit/push no repositório do GitHub Pages e avisar o Aron que tem
   atualização — ele toca ⟳ Atualizar e puxa.

Regras: nunca alterar link de afiliado dele; preço padrão em R$ (nunca 1ª
compra); não inventar preço/frete/cupom/foto; foto só a real do anúncio,
conferida — quando houver, preencher o campo `foto` com a URL da imagem e o
compartilhar passa a tentar foto + texto.
