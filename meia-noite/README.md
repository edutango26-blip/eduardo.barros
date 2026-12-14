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
