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
