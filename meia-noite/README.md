# Meia-Noite — layout de leitura

Guia de 571 filmes de terror nos streamings do Brasil (Netflix, Prime Video, HBO Max e Disney+).

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Nova versão, com o layout de leitura como padrão |
| `original.html` | Versão anterior, mantida para comparação |
| `img/p/` | 573 pôsteres (WebP, 332 px de largura) |
| `img/b/` | 573 imagens de cena (WebP, 960 px de largura) |

Para usar, abra `index.html` com a pasta `img` ao lado. As imagens funcionam sem internet; se a pasta faltar, o guia volta a buscar as imagens no JustWatch.

## O que mudou

- **Modo Leitura (padrão):** cada filme aparece com imagem de cena, pôster, nota, sinopse, "O que esperar" e os botões de streaming, trailer, salvar e já vi. Os modos Capas e Lista continuam disponíveis.
- **Filtros em coluna lateral** no computador. No celular e no tablet, os streamings ficam numa faixa rolável e os demais filtros num painel "Filtros e ordem", com contador de filtros ativos.
- **Tipografia para leitura:** Atkinson Hyperlegible no texto (17 px nas sinopses, linhas de até 70 caracteres, entrelinha 1,65) e o letreiro original nos títulos.
- **Imagens locais:** pôsteres e imagens de cena de todos os filmes, baixados do JustWatch Brasil e salvos em `img/`.
- **Ficha do filme** com faixa de imagem de cena no topo.
- Remoção em massa da lista com confirmação em dois cliques, no lugar da janela `confirm()`.

## Versão publicada no Claude

O artefato aceita no máximo 512 arquivos por versão, e o guia tem 1.146 imagens. Na versão publicada, as imagens de cada 2 filmes ficam num pacote `img/k/N.json` (287 pacotes), carregado só quando o card se aproxima da tela. A página e as imagens são as mesmas deste repositório; o modo offline continua sendo `index.html` com a pasta `img/`.

A exportação de CSV no artefato usa o salvamento do visualizador (capacidade `downloads`).

## Clube do Breu — guia com a identidade visual

`clube-do-breu.html` é o mesmo guia (571 filmes, mesmos filtros e dados) com a identidade **Clube do Breu**. Abra com a pasta `img` ao lado, como `index.html`.

| Elemento | Aplicação |
|---|---|
| Marca | Logo "A Fresta" no cabeçalho e no rodapé, favicon com a fresta, assinatura "Apague as luzes. Escolha seu medo." |
| Paleta | Preto #050505, superfícies #0B0B0D / #19191D, vermelho sangue #990F1C nos botões, vermelho #E32636 em linhas e brilho, #F24B57 em textos pequenos, off-white #EAE7E1 |
| Tipografia | Antonio (títulos em caixa alta), Manrope (interface e leitura), Cormorant Garamond itálico (frases editoriais); fontes embutidas, licença SIL OFL |
| Destaque | Fresta de luz vermelha no lugar da lua, imagem de cena dessaturada com banho vermelho, frase rotativa ("Você tem certeza de que quer assistir?") |
| Textura | Granulação de filme sobre a página, cantos retos (2 px) |
| Microcopy | "Escolha seu medo", "Guardados", "Guardar para a próxima noite", "Sessão da Meia-Noite", "Nada respondeu ao seu chamado. Tente outro medo." |

Os favoritos e vistos usam a mesma chave de armazenamento e as mesmas colunas de CSV da versão anterior: quem já usava o guia mantém a lista. A versão publicada no Claude usa os mesmos 287 pacotes de imagens.

### Banner da home e espaço publicitário

A home abre com um banner rotativo só com a marca (sem filmes): quatro slides de 7 segundos, com pausa, setas, indicadores e gesto de arrastar no celular. A rotação para quando o cursor ou o foco está no banner, quando a aba fica em segundo plano e quando o usuário prefere movimento reduzido.

| Posição | Slide | Ação |
|---|---|---|
| 1 | Apague as luzes. Escolha seu medo. | Ir ao catálogo · Sessão da Meia-Noite |
| 2 | Sessão da Meia-Noite · 23h59 | Sortear a sessão |
| 3 | **Publicidade** | Slide do anunciante ou convite "Anuncie no Clube do Breu" |
| 4 | Acervo: total de filmes e filmes por streaming | Recém-chegados · Explorar o acervo |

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
