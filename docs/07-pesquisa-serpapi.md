# Pesquisa no Google pelo SerpApi (artigos do Guia)

Decisão do cliente em 07/12/2026: **os artigos novos do Guia usam o SerpApi**.
Antes disso (17/11) a cota ficava só com a Alpha DL. Para abrir espaço, a
revisão diária da Alpha DL passou de 2 páginas para 1 por dia.

## A cota é compartilhada

- Plano de **250 pesquisas por mês**, a mesma conta e a mesma chave da Alpha DL.
- O registro é um só: `docs/seo/cota-serpapi.md`, no repositório
  `alphadl-site`. Toda pesquisa do Guia entra lá, numa linha que começa com
  "Guia Viver em Alphaville".
- **Antes de pesquisar, leia o total do mês nesse registro.** Com o mês em
  **230 ou mais**, o Guia não pesquisa: escreve o artigo pelas fontes oficiais,
  como antes, e diz isso no relatório. As 20 restantes ficam para as rotinas da
  Alpha DL fecharem o mês.
- Cota esgotada ou erro de chave: pare a pesquisa e avise. Nunca peça a chave
  na conversa; ela está no cofre do ambiente (segredo de rede de
  `mcp.serpapi.com`) e o proxy a envia sozinho.

## Quanto cada artigo gasta

- **1 busca principal**: página de resultados (como celular) e autocompletar,
  mais a visão de IA em duas etapas quando ela vier só com token. De 2 a 3
  pesquisas.
- **Busca secundária** só com o mês abaixo de 150.
- Nada de pesquisa em massa nem de repetir no mesmo dia uma busca já feita.
- O Guia não tem revisão diária: pesquisa só para artigo pedido.

## Como pesquisar

Parâmetros e a função `serp` são os do CLAUDE.md da Alpha DL, seção "Pesquisa
no Google pelo SerpApi": Google Brasil, pt-BR, celular, região padrão Barueri
(`Barueri,State of Sao Paulo,Brazil`); Santana de Parnaíba quando o assunto é
de lá; São Paulo para assunto nacional. O autocompletar sai pelo Brasil.

De cada busca, traga: autocompletar, "As pessoas também perguntam", "Outras
pessoas pesquisaram", visão de IA (texto e quem ela cita), orgânicos com
posição e, em busca local, o mapa.

## O que a pesquisa muda no artigo

- **Título, H2 e perguntas frequentes** seguem as perguntas reais do Google.
- **Formato**: se o topo é portal de anúncio, lista ou ferramenta, anote no
  doc e decida se o Guia tem algo a oferecer ali; se não tem, escolha outro
  tema.
- **Canibalização**: confira se a busca já é de uma página do Guia ou do blog
  da Alpha DL (150+ artigos). Se for, o tema não vira artigo novo do Guia.
- **O Google não é fonte.** A visão de IA e os resultados mostram o que as
  pessoas perguntam, não o que é verdade. Fato entra só com fonte oficial ou
  dois veículos independentes, como sempre.

## Evidência

Em `docs/pesquisa/serp/<slug>.md`: um JSON enxuto de cada busca (busca, data,
autocompletar, perguntas, outras pesquisas, texto e fontes da visão de IA,
orgânicos com posição, título e endereço), sem `page_token`, links do serpapi
ou cookies, e uma tabela do que cada dado mudou no texto. As buscas que
ficaram de fora e valem um artigo do Guia entram como pauta no mesmo doc.
