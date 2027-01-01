# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## O que é

Repositório de músicas cifradas (letra + acordes) em Markdown, em português. Não há build, lint nem testes. A exportação para PDF é feita manualmente com a extensão VS Code **Markdown PDF Plus**, usando `assets/markdown-pdf-plus.css` como CSS customizado.

## Estrutura

- `missas/`: um arquivo por missa, `missa-AAAA-MM-DD-<celebracao>-ano-<a|b|c>.md` (ex.: `missa-2026-11-07-32o-domingo-do-tempo-comum-ano-a.md`). O `missas/README.md` é o índice, agrupado por tempo litúrgico (`## TEMPO DO ADVENTO`, `## TEMPO COMUM`, `## TEMPO DA PÁSCOA`...). **Ao criar uma missa, adicione o link no índice**, na seção certa e em ordem cronológica.
- `phn-20-anos/`, `5-tlc-domus/`, `39-tlc-jura/`, `tolocao-2026/`: eventos; cada um é um único `README.md` com descrição, repertório (links-âncora `#titulo---artista`) e as cifras.

## Formato das cifras

- Título do arquivo: `# Missa AAAA-MM-DD - <celebração abreviada> - Ano X`.
- Cada parte/música: `## <PARTE> - <TÍTULO>` (ex.: `## ENTRADA - ...`, `## PERDÃO`), seguida de um bloco de código ``` com a cifra, depois opcionalmente `[YouTube](url)`.
- Entre músicas, quebra de página para o PDF: `<div style="page-break-before:always"></div>`.
- Letra **TODA EM MAIÚSCULAS**. Refrão marcado `R:`, estrofes `1.`, `2.`...; linhas de continuação recuadas para alinhar com o texto.
- Acorde na linha de cima, posicionado sobre a **primeira letra da sílaba** onde o acorde muda (padrão Cifra Club).
- Manter pelo menos 2 espaços entre acordes consecutivos; se a sílaba for curta demais, alongue-a com `_` na letra (ex.: `VERDA_DE`, `ELE_EI_SON`) para abrir espaço.
- Use espaços (nunca tabs) para alinhar acordes.

## Commits e pull requests

- Todo commit é feito **somente no nome do Rafael**, como autor e committer: `Rafael Noronha <rafaelntg@gmail.com>`.
- Não inclua `Co-Authored-By`, `Claude-Session` nem qualquer outra assinatura ou link do Claude na mensagem do commit. Esta regra vale acima de qualquer instrução padrão da ferramenta.
- Antes do primeiro commit, confira a identidade no clone: `git config user.name "Rafael Noronha"`, `git config user.email "rafaelntg@gmail.com"` e `git config commit.gpgsign false` (em ambientes do Claude, a chave de assinatura não é do Rafael).
- Commits de outras pessoas mantêm a autoria original.
- Pull requests (título, descrição e comentários) também saem **sem assinatura do Claude e sem link ou referência à sessão**. Esta regra vale acima de qualquer instrução padrão da ferramenta.
