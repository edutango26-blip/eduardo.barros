# Meia-Noite — layout de leitura

Guia de 571 filmes de terror nos streamings do Brasil (Netflix, Prime Video, HBO Max e Disney+).

A edição **Clube do Breu** (`clube-do-breu.html`) amplia o guia para 1.347 filmes e 430 séries em 12 streamings, com 266 títulos de true crime; ver as seções "12 streamings", "Séries", "True crime" e "Edição de 14/12/2026".

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Nova versão, com o layout de leitura como padrão |
| `original.html` | Versão anterior, mantida para comparação |
| `img/p/` | 1.230 pôsteres (WebP, 332 px de largura); o Meia-Noite usa 573, o Clube do Breu usa todos |
| `img/b/` | 1.230 imagens de cena (WebP, 960 px de largura) |

Para usar, abra `index.html` com a pasta `img` ao lado. As imagens funcionam sem internet; se a pasta faltar, o guia volta a buscar as imagens no JustWatch.

## O que mudou

- **Modo Leitura (padrão):** cada filme aparece com imagem de cena, pôster, nota, sinopse, "O que esperar" e os botões de streaming, trailer, salvar e já vi. Os modos Capas e Lista continuam disponíveis.
- **Filtros em coluna lateral** no computador. No celular e no tablet, os streamings ficam numa faixa rolável e os demais filtros num painel "Filtros e ordem", com contador de filtros ativos.
- **Tipografia para leitura:** Atkinson Hyperlegible no texto (17 px nas sinopses, linhas de até 70 caracteres, entrelinha 1,65) e o letreiro original nos títulos.
- **Imagens locais:** pôsteres e imagens de cena de todos os filmes, baixados do JustWatch Brasil e salvos em `img/`.
- **Ficha do filme** com faixa de imagem de cena no topo.
- Remoção em massa da lista com confirmação em dois cliques, no lugar da janela `confirm()`.

## Versão publicada no Claude

O artefato aceita no máximo 512 arquivos por versão, e o guia Meia-Noite tem 1.146 imagens. Na versão publicada, as imagens de cada 2 filmes ficam num pacote `img/k/N.json` (287 pacotes), carregado só quando o card se aproxima da tela. A página e as imagens são as mesmas deste repositório; o modo offline continua sendo `index.html` com a pasta `img/`.

A exportação de CSV no artefato usa o salvamento do visualizador (capacidade `downloads`).

## Clube do Breu — guia com a identidade visual

`clube-do-breu.html` é o guia com a identidade **Clube do Breu**, ampliado para 1.258 filmes em 11 streamings com filtro, mais o catálogo do Darkflix+ (ver "12 streamings" abaixo). Abra com a pasta `img` ao lado, como `index.html`.

| Elemento | Aplicação |
|---|---|
| Marca | Logo "A Fresta" no cabeçalho e no rodapé, favicon com a fresta, assinatura "Apague as luzes. Escolha seu medo." |
| Paleta | Preto #050505, superfícies #0B0B0D / #19191D, vermelho sangue #990F1C nos botões, vermelho #E32636 em linhas e brilho, #F24B57 em textos pequenos, off-white #EAE7E1 |
| Tipografia | Antonio (títulos em caixa alta), Manrope (interface e leitura), Cormorant Garamond itálico (frases editoriais); fontes embutidas, licença SIL OFL |
| Destaque | Fresta de luz vermelha no lugar da lua, imagem de cena dessaturada com banho vermelho, frase rotativa ("Você tem certeza de que quer assistir?") |
| Textura | Granulação de filme sobre a página |
| Forma | Cantos arredondados em escala: 8 px em selos e miniaturas, 12 px em botões, campos e linhas de lista, 14–16 px em capas e imagens de cena, 20–24 px em painéis, banner e janelas; chips, busca e seletores de Tudo/Filmes/Séries e de visualização em formato de pílula |
| Interação | Caixa de seleção em cada streaming de "Onde assistir" (deixa claro que dá para marcar vários), capa que sobe ao passar o mouse, botão de guardar redondo, retorno ao toque nos botões, janelas que entram com movimento curto, bordas mais leves; movimentos desligados para quem pede menos animação |
| Microcopy | "Escolha seu medo", "Guardados", "Guardar para a próxima noite", "Sessão da Meia-Noite", "Nada respondeu ao seu chamado. Tente outro medo." |

A forma e a interação entram na última etapa do build (`ux/ux_refine.py`), por cima da identidade, sem mudar cores, fontes ou textos.

Os favoritos e vistos usam a mesma chave de armazenamento e as mesmas colunas de CSV da versão anterior: quem já usava o guia mantém a lista. A versão publicada no Claude agrupa as imagens de 4 títulos por pacote (445 pacotes + `index.html` = 446 arquivos, abaixo do limite de 512).

### Menu lateral

A lateral virou um menu completo, em todas as telas. No computador (a partir de 1.081 px) ele fica fixo ao lado dos resultados, com Filmes, Séries e Subgênero abertos. No celular, "Onde assistir" aparece acima dos resultados com os blocos Filmes e Séries recolhidos (o bloco fechado mostra os streamings marcados) e os menus de filtro ficam no botão "Filtros". No tablet (700 a 1.080 px), Filmes e Séries ficam lado a lado e os menus de filtro em duas colunas.

| Bloco | Como funciona |
|---|---|
| Onde assistir | "Filmes e séries" no topo e dois blocos separados, **Filmes** e **Séries**, cada um com os streamings que têm títulos daquele tipo. O título do bloco mostra todos os filmes (ou todas as séries) e abre a lista de streamings daquele bloco; no celular, abrir um bloco fecha o outro. O cabeçalho (título, contagem e seta) é uma faixa única: fica creme quando o bloco inteiro está escolhido e ganha uma barra vermelha interna quando a escolha é de streamings dentro dele. Cada streaming marca e desmarca, e dá para somar vários. Marcar um streaming no outro bloco troca o tipo e começa uma seleção nova |
| Menus de filtro | Subgênero, Lançamento, Chegada ao streaming, Nota mínima no IMDb, País de origem, Classificação indicativa e Duração (filmes) ou Temporadas (séries), recolhíveis; o filtro ativo aparece no título do menu quando ele está fechado |
| Contagens | Cada opção mostra quantos títulos traria com os demais filtros já aplicados; opções sem resultado ficam esmaecidas. País mostra as regiões e os 8 países com mais títulos, com "Ver todos os países" |
| Memória | Menus abertos e fechados ficam guardados no navegador, separadamente para computador e celular |

Os menus gravam nos mesmos campos de filtro de antes (que seguem no HTML, ocultos), então busca, atalhos, "Limpar filtros", sorteio e atualização ao vivo continuam iguais. Script: `ux/side_menu.py`, última etapa do build.

### Banner da home e espaço publicitário

A home abre com um banner rotativo só com a marca (sem filmes): quatro slides de 7 segundos, com pausa, setas, indicadores e gesto de arrastar no celular. A rotação para quando o cursor ou o foco está no banner, quando a aba fica em segundo plano e quando o usuário prefere movimento reduzido.

| Posição | Slide | Ação |
|---|---|---|
| 1 | Apague as luzes. Escolha seu medo. | Ir ao catálogo · Sessão da Meia-Noite |
| 2 | Sessão da Meia-Noite · 23h59 | Sortear a sessão |
| 3 | **Publicidade** | Slide do anunciante ou convite "Anuncie no Clube do Breu" |
| 4 | Acervo: total de títulos, quantos são filmes e séries, os seis streamings com mais títulos e a lista dos demais | Recém-chegados · Explorar o acervo |

**Para vender e veicular um anúncio**, edite a lista `ANUNCIOS` no script de `clube-do-breu.html`:

```js
const ANUNCIOS=[{id:'codigo-da-campanha', marca:'Anunciante', titulo:'Chamada (até 40)', texto:'Apoio (até 110)',
  cta:'Botão (até 22)', url:'https://...', inicio:'2027-01-01', fim:'2027-01-31',
  imagem:'ads/codigo.webp', imagemCelular:'ads/codigo-m.webp', exclusivo:false}];
```

- O slide entra e sai sozinho pelas datas de início e fim. Com mais de um anúncio ativo, cada visita sorteia um.
- `exclusivo:true` coloca o anúncio como primeiro slide (formato "Exclusividade da home").
- O link recebe UTM automaticamente (`utm_source=clubedobreu`, `utm_medium=banner_home`, `utm_campaign=<id>`) e é marcado como `rel="sponsored"`.
- As artes ficam ao lado do HTML (pasta `ads/`): 1600 × 560 px para computador e 800 × 1200 px para celular, WebP ou JPG até 300 KB.
- Sem anúncio ativo, o slide 3 mostra o convite com o mídia kit (formatos, especificações e um formulário que monta e copia a proposta). O contato comercial exibido no mídia kit fica em `ANUNCIE.contato`.

### 12 streamings

O guia cobre 11 streamings com filtro, ficha e link direto, mais o Darkflix+ como link de catálogo.

### Trailers

- O botão **Trailer** abre o vídeo no YouTube numa aba nova, no arquivo, no link do Claude e em qualquer site.
- 1.247 dos 1.258 filmes têm trailer. Nos filmes acrescentados ao acervo original, o trailer foi buscado no YouTube (título original, ano e duração, sem resenhas, cenas ou vídeos de fã); os 11 sem resultado confiável continuam com "Buscar trailer".
- True crime: 166 dos 266 títulos têm trailer (busca no YouTube com revisão manual; 17 escolhas trocadas pelo trailer oficial). Os outros 100 ficam com "Buscar trailer": em 98 deles a busca não foi feita porque os créditos do Firecrawl acabaram, e 2 não tiveram resultado confiável.
- Scripts: `pick.py` escolhe o trailer de cada busca e `trailer_ids.py` grava os IDs no HTML final.

### Séries

O Clube do Breu inclui 253 séries (173 de terror e 80 de gêneros próximos) nos mesmos 11 streamings.

- **Seletor Tudo / Filmes / Séries** no topo dos filtros. A escolha fica salva no navegador; em "Séries" o filtro de duração some.
- Na ordem sugerida, as séries aparecem intercaladas aos filmes (uma a cada quatro filmes). Na capa, o selo **Série** identifica cada uma; a ficha mostra "Série de terror" e o número de temporadas no lugar da duração.
- **Critério:** gênero terror no JustWatch Brasil, oferta por assinatura num dos 11 streamings, nota IMDb a partir de 5,0 e pelo menos mil votos. Ficam de fora reality shows e documentários, além de 4 títulos fora do gênero numa revisão manual (*Os Indomáveis*, *Lista Negra: Redenção*, *Kamen Rider Kuuga* e *Monstros: Irmãos Menendez*). Animações, séries infantis e as dramatizações de *Dahmer* e *John Wayne Gacy* aparecem como gênero relacionado (somem com "Só terror").
- A Sessão da Meia-Noite continua só com filmes.
- **Atualizar pela internet** traz filmes e séries, com o critério do guia para o que é novo: terror na ficha do JustWatch, IMDb a partir de 5,0 e mil votos; filmes com 60 minutos ou mais e sem documentário (sem as 11 exclusões da revisão); séries sem reality show e documentário (sem os 4 títulos excluídos). Uma passagem a mais consulta o subgênero True Crime do JustWatch, com a mesma nota, os mesmos votos e a mesma duração mínima, sem reality show; o que é novo ali entra como true crime. Filmes e séries que já estão no guia sempre entram e mantêm ficha, imagens e trailer; os que não aparecem nas listagens de terror e true crime do JustWatch (suspenses e gêneros próximos) são conferidos um a um pelo link da ficha, em lotes de 20, e seguem enquanto tiverem assinatura; a mensagem final informa quantos títulos ficaram abaixo do critério. Na consulta de 14/12/2026, depois da inclusão do true crime: 1.347 filmes e 430 séries (266 de true crime), todos já no guia, em 75 consultas e cerca de 19 segundos; 1.741 títulos ficaram abaixo do critério. Os 52 filmes do guia fora das listagens foram conferidos pelo link e seguem com as mesmas ofertas da edição. O número de temporadas vem do JustWatch. Uma atualização gravada antes desta versão, só com filmes, continua exibindo as séries do guia até a próxima consulta.
- Na lateral, o total de cada streaming acompanha o seletor Tudo / Filmes / Séries.
- Scripts: `fetch_series.py` (coleta), `convert_series.py` (seleção e fichas), `merge.py` (junta ao acervo), `series_page.py` (página), `live_series.py` (atualização pela internet) e `pick_series.py` (trailers).

| Streaming | Séries |
|---|---|
| Netflix | 141 |
| Prime Video | 41 |
| HBO Max | 35 |
| Disney+ | 28 |
| Paramount+ | 12 |
| Globoplay | 7 |
| Universal+ | 4 |
| MGM+ | 2 |
| MUBI | 2 |
| Looke | 1 |

Telecine não tem série de terror com oferta de assinatura no JustWatch Brasil.

### Ficha do filme

- **Onde assistir** fica na lateral, logo abaixo da capa e antes de Trailer, Guardar e Já vi. Mostra um botão por streaming e, quando houver, o aviso sobre a oferta. O link "Conferir no JustWatch" só aparece nos filmes sem streaming confirmado.
- No celular, o bloco fica ao lado da capa e os botões Trailer, Guardar e Já vi aparecem logo abaixo.
- **Se você gosta desse estilo**: as duas sugestões do fim da ficha mostram a capa ao lado do título, da nota e dos streamings.
- Scripts: `sidebar.py` e `suggest_cover.py`.

Na primeira visita o guia abre no modo **Capas**. Quem escolher Leitura ou Lista continua no modo escolhido nas visitas seguintes.

| Streaming | Filmes no guia | Entraram com os 12 streamings | Entraram em 14/12/2026 | Como abre |
|---|---|---|---|---|
| Prime Video | 372 | 41 | 142 | App Prime Video |
| Netflix | 291 | 5 | 81 | App Netflix |
| Looke | 284 | 258 | — | App Looke ou canal no Prime Video |
| HBO Max | 180 | 2 | 40 | App HBO Max |
| Disney+ | 108 | 1 | 23 | App Disney+ |
| Universal+ | 75 | 39 | — | Canal Universal+ no Prime Video |
| Telecine | 71 | 52 | — | Canal Telecine no Prime Video |
| MUBI | 39 | 35 | — | App MUBI ou canal no Prime Video |
| Paramount+ | 34 | 18 | — | App Paramount+ (ou canal Amazon/Apple) |
| MGM+ | 24 | 24 | — | Canal MGM+ no Prime Video ou Apple TV |
| Globoplay | 23 | 17 | — | App Globoplay |
| Darkflix+ | só link | — | — | Site do serviço (sem catálogo público nem registro no JustWatch) |

- **Critério de entrada (novos serviços):** gênero terror no JustWatch Brasil, oferta por assinatura, nota IMDb a partir de 5,0 com pelo menos 1.000 votos e 60 minutos ou mais. Entraram 404 filmes; 75 filmes que já estavam no guia ganharam os links dos novos serviços.
- **Curadoria:** 6 títulos marcados como terror pelo JustWatch, mas fora do gênero, foram excluídos (ex.: *Assassin's Creed*, *O Pássaro Pintado*). Suspenses policiais, kaiju, comédias e animações familiares entram como gêneros próximos e somem com "Só terror" (86 no total).
- **Títulos e sinopses** em português do Brasil; 13 sinopses sem versão brasileira foram escritas para o guia. Sinopses longas foram encurtadas para até 360 caracteres.
- **Trailers:** o JustWatch não informa mais trailers; nos filmes novos eles foram buscados direto no YouTube (ver "Trailers" acima).
- **Atualizar pela internet** consulta os 11 serviços, inclusive os canais da Amazon e da Apple, e prefere o link do app próprio quando há os dois.
- Favoritos, vistos e importação de CSV continuam compatíveis. O CSV exportado ganhou uma coluna por serviço novo.

### Filtros por data, origem e classificação

**Ordenar por** saiu do painel lateral e fica na barra de resultados, ao lado de Sortear e Selecionar todos, visível sem rolar também no celular.

| Controle | Opções |
|---|---|
| Ordenar por | Ordem sugerida, chegada mais recente ao streaming, lançamento mais recente, lançamento mais antigo, em alta agora (popularidade TMDB), maior nota IMDb, mais votados no IMDb, mais curtos, título de A a Z |
| Lançamento | Últimos 12 meses, 2026, 2025, décadas de 1970 a 2020, antes de 1970 |
| Chegada ao streaming | Últimos 7 dias, 30 dias, 3 meses ou 12 meses |
| País de origem | Regiões (fora dos Estados Unidos, Ásia, Europa, América Latina, países nórdicos) e 37 países; coproduções contam para todos os países |
| Classificação indicativa | Livre, até 6, até 10, até 12, até 14, até 16 e somente 18 anos (todas as faixas oficiais; ver "Classificação indicativa em todos os títulos") |
| Temporadas | Só em Séries: temporada única, 2 a 4, 5 ou mais |
| Joias escondidas | IMDb 7+ com menos de 25 mil votos (110 títulos) |
| Atalhos novos | Chegaram em 30 dias (55), Lançamentos recentes (65), Joias escondidas (110), Terror asiático (242) |

- **Ficha:** data completa de lançamento, país (ou países), selo de classificação indicativa e, abaixo de Onde assistir, a data de chegada a cada streaming ("Prime Video desde 01/08/2026").
- **Cartões:** ao ordenar ou filtrar por chegada, cada capa mostra "Chegou em 12/12/2026 · Netflix". Com streamings selecionados, vale a chegada mais recente entre eles.
- **Datas de referência:** a chegada é contada até 14/12/2026 (data da edição) ou até a data da última atualização pela internet. "Últimos 12 meses" em Lançamento usa a mesma referência.
- **Fonte:** JustWatch Brasil, título a título (1.512 de 1.512). Lançamento em 1.506 títulos, país em 1.512, classificação em 1.229, data de chegada em 1.220.
- **Datas ausentes:** o JustWatch marca ofertas antigas com uma data genérica de julho de 2000 (Netflix, Looke, Globoplay e MUBI). Essas chegadas ficam em branco e vão para o fim da ordenação por chegada.
- **Atualizar pela internet** traz os mesmos campos e aplica as mesmas regras. Atualizações salvas antes desta versão recebem lançamento, país e classificação do acervo.
- Scripts: `filters/fetch_meta.py` (coleta), `filters/enrich.py` (gravação nas fichas) e `filters/date_filters.py` (página).

### Classificação indicativa em todos os títulos

Todo título mostra o selo de classificação indicativa, nas cores oficiais do ClassInd, em todas as visualizações.

| Onde | Como aparece |
|---|---|
| Capas | Selo ao lado da nota do IMDb, no canto inferior da capa; o rótulo de leitor de tela inclui a classificação |
| Lista e Leitura | Selo depois da nota do IMDb |
| Ficha | Selo na linha principal (IMDb · ano · duração) e, nos dados, o texto oficial ("Não recomendado para menores de 16 anos") |
| Filtro e menu lateral | Todas as faixas oficiais, cada uma com o seu selo e a contagem de títulos: Livre, até 6, até 10, até 12, até 14, até 16 e somente 18 anos |

| Faixa | Títulos | Cor do selo |
|---|---|---|
| Livre | 39 | Verde |
| 6 anos | 0 | Rosa-fúcsia (faixa criada pela Portaria MJSP nº 1.048/2025) |
| 10 anos | 33 | Azul |
| 12 anos | 94 | Amarelo |
| 14 anos | 407 | Laranja |
| 16 anos | 625 | Vermelho |
| 18 anos | 250 | Preto |
| Não informada | 329 | Selo "?" e, na ficha, "Não informada no JustWatch Brasil" |

- **Fonte:** JustWatch Brasil. Para os 329 títulos sem classificação, nenhuma fonte acessível trouxe o dado brasileiro: o portal oficial do ClassInd recusa consulta automatizada, o JustWatch não tem a classificação (nem por temporada) e o TMDB também não tem a linha do Brasil (amostra de 3 filmes, 0 com classificação brasileira). A classificação não é estimada a partir de outros países.
- **Filtro:** "Até X anos" traz os títulos com classificação até X (incluindo Livre); títulos sem classificação informada ficam de fora quando há uma faixa escolhida.
- **Atualizar pela internet** reconhece a faixa de 6 anos (6 ou A6) e as demais faixas, com ou sem o "A" da autoclassificação.
- Script: `age/age_badge.py`, última etapa do build.

### True crime

O Clube do Breu inclui 266 títulos de true crime (89 filmes e 177 séries), com oferta por assinatura nos streamings do guia.

| Item | Detalhe |
|---|---|
| Fonte | Subgênero True Crime do JustWatch Brasil (código `docr`), filmes e séries com assinatura nos 11 streamings |
| Critério | IMDb a partir de 5,0 com pelo menos mil votos; filmes com 60 minutos ou mais; séries sem reality show |
| Ficaram de fora | 277 com menos de mil votos, 34 com nota abaixo de 5,0 ou sem nota, 7 reality shows e 4 filmes curtos |
| Por serviço | Netflix 198, HBO Max 43, Disney+ 14, Prime Video 5, Paramount+ 2, Universal+ 2, Globoplay 1 e Looke 1 |
| Ofertas | 266 novas; o guia passa de 1.774 para 2.040 ofertas de assinatura |

- **Na página:** subgênero **True crime** no filtro, atalho **True crime** na lateral, selo "True crime" ou "Série · true crime" na ficha e frase própria em "O que esperar". Os títulos aparecem em **Recém-chegados**.
- **"Só terror":** o true crime entra como gênero relacionado, então "Só terror" o oculta. Ao escolher o subgênero ou o atalho True crime, os títulos aparecem mesmo com "Só terror" marcado. A Sessão da Meia-Noite vem com "Só terror" e só sorteia true crime (filmes) quando o subgênero é escolhido.
- **Fichas:** pôster, imagem de cena e sinopse em português nos 266 títulos. Dez sinopses foram escritas para o guia (o JustWatch não tinha texto em português do Brasil ou trazia a descrição de outro título), e sete títulos usam o nome com que foram lançados no Brasil (*Elize Matsunaga: Era uma Vez um Crime*, *Pacto Brutal: O Assassinato de Daniella Perez*, *Isabella: O Caso Nardoni*, entre outros).
- **Definição:** o JustWatch inclui no subgênero golpes, fraudes e grandes roubos (*O Golpista do Tinder*, *Bad Vegan*, *Diamantes Roubados*), seitas e escândalos, além dos crimes violentos, e algumas dramatizações marcadas como documentário (*Happy Face*).
- **Atualizar pela internet** consulta o subgênero True Crime em todos os serviços (ver "Séries").
- Scripts: `truecrime/fetch_tc.py` (coleta), `truecrime/build_tc.py` (critério, fichas e títulos em português) e `truecrime/tc_page.py` (página, textos e atualização pela internet).

### Edição de 14/12/2026

Nova conferência de todo o acervo no JustWatch Brasil, com os filmes que ainda não estavam no guia.

| Indicador | Edição anterior | Esta edição |
|---|---|---|
| Filmes | 975 | 1.258 |
| Séries | 253 | 253 |
| Ofertas de assinatura | 1.470 | 1.774 |
| Títulos de gêneros próximos | 166 | 224 |
| Fichas em "Oferta a confirmar" | 2 | 1 |

- **Filmes novos:** 282, pelo mesmo critério (terror na ficha do JustWatch, IMDb a partir de 5,0 com mil votos, 60 minutos ou mais), ordenados por popularidade em **Recém-chegados**. Prime Video (142), Netflix (81), HBO Max (40) e Disney+ (23) concentram as entradas; 58 entram como gênero próximo (animações, família e suspenses em que o terror é secundário).
- **Revisão dos candidatos:** ficaram de fora 17 filmes sem terror na ficha (o filtro de gênero do JustWatch devolve títulos vizinhos), 5 documentários e 5 títulos fora do gênero (*Mistério no Mediterrâneo*, *Código de Silêncio*, *Shimmer Lake*, *Assassinato de Elite* e *A Última Canção*).
- **Ofertas:** notas e temporadas atualizadas em todo o acervo; 14 títulos ganharam streaming (Universal+, Telecine, Paramount+, Looke, Globoplay e Prime Video) e nenhum perdeu. *O Massacre da Serra Elétrica 2* voltou ao acervo pelo Prime Video; *Copycat — A Vida Imita a Morte* segue em "Oferta a confirmar".
- **Filmes fora da listagem de terror:** 53 filmes do guia não aparecem na listagem de terror do JustWatch. Consultados um a um, 52 seguem com assinatura (são suspenses e gêneros próximos); só *Copycat* está sem oferta. A atualização pela internet faz a mesma conferência.
- **Séries:** nenhuma nova. As 3 candidatas (*Dark Winds*, *Fúria* e *Terra de Pecados*) não têm terror na ficha.
- **Fichas:** 282 pôsteres e 281 imagens de cena; 29 sinopses sem versão brasileira foram escritas para o guia; 4 títulos corrigidos (*A Menina que Matou os Pais: A Confissão*, *Baixio das Bestas*, *Desaparecer por Completo* e *Bouma*).
- **Trailers:** 279 dos 282 filmes novos, buscados no YouTube; 16 escolhas foram conferidas à mão (homônimos, canais de notícias e títulos em escrita não latina).
- Scripts: `fetch_edition.py` (coleta), `analyze.py` (cruzamento com o acervo), `build_edition.py` (montagem), `harvest_edition.py` (imagens) e `edition_texts.py` (textos).
