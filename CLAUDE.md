# CLAUDE.md

## O que é
**Phrame**: app web local que monta colagens de fotos prontas para Instagram e Facebook. Roda só no navegador:
sem backend, sem upload, nenhuma imagem trafega pela rede. React + Vite + TypeScript, Tailwind v4, shadcn/ui (Radix),
Zustand, dnd-kit, react-dropzone, lucide-react, pica. Repo: `medeirosnvk/web-colagem-fotos`.

Tela única: bandeja de fotos à esquerda, colagem no centro com a faixa de lâminas (carrossel) embaixo, painel com
abas (Formato, Layout, Ajustes) à direita, exportação no topo. Sem wizard; tudo com desfazer/refazer.
Interface e código (arquivos, variáveis, tipos, componentes) em pt-BR. Mantenha.

## Fluxo de trabalho
- Commit e push direto na `main`, sempre, na mesma tarefa, sem perguntar. Sem branch nem PR.
- Antes de commitar: `npx tsc -b`; para efeito visual, exercitar o app no navegador (`docs/verificacao-e-armadilhas.md`).
- Feature nova sobe a versão em `package.json` (minor feature, patch correção); o cabeçalho mostra `v{__VERSAO__}`.
- Não commitar artefatos de teste (`.testes-locais/` e `.playwright-mcp/` estão no `.gitignore`).
- Comandos: `npm run dev`, `npm run build`, `npm run lint` (oxlint). Sem deploy em servidor (app local).

## Invariantes (não quebrar)
1. Nada vai para a rede: sem fetch de imagem, CDN ou telemetria. Fotos entram por Object URL e são revogadas ao remover.
2. A exportação não é print de tela (nada de html2canvas): `ctx.drawImage` num canvas com a largura/altura exatas do formato.
3. Editor e exportação compartilham a geometria (`src/lib/cover.ts`). Mudou uma, mude a outra na mesma edição.
4. Formatos e layouts são dados (`src/data/formatos.ts`, `src/data/layouts.ts`), nunca dimensões dentro de componentes.
5. Overlays do editor (zonas seguras, anel de seleção, placeholders) não são exportados.

## Mapa rápido
Estado: `src/store/useColagemStore.ts` (documento + histórico), `useExportacaoStore.ts`, `useTemaStore.ts`.
Lógica: `src/lib/` (`cover`, `exportarColagem`, `sugerirLayouts`, `layoutEfetivo`, `girarImagem`, `dataCaptura`).
UI: `src/componentes/` (app, em pt-BR) e `src/components/ui/` (shadcn, gerado pelo CLI; não renomear).
Tabela completa de arquivos e comportamentos: `docs/arquitetura.md`.

## Armadilhas principais
- Documento = lista de lâminas (`Lamina[]`); use `laminaAtiva(s)` e `naLaminaAtiva()`, nunca `s.slots`/`s.layoutId`.
- Toda mutação passa por `editar()` (histórico); ações contínuas precisam de `tag` para fundir passos.
- `removerImagem` não revoga o URL na hora (o desfazer quebraria); `coletarLixo()` cuida disso.
- A colagem não acompanha o tema: `TelaColagem`, `SlotEditor` e `PreviewLayout` mantêm cores literais.
- Ids do dnd-kit são por instância na tela (`useId()` como `instancia`), senão o arrasto falha sem erro.
- Mexer em painéis: altere o conteúdo (`ConteudoFotos`, `ConteudoLaminas`), que serve às colunas e à gaveta compacta (<1024px).
- Padrão do feed é 3:4 (flag `recomendado` em `formatos.ts`). Zonas seguras de Stories/Reels não cortam nada.
- Mais armadilhas e como verificar pixels do arquivo exportado: `docs/verificacao-e-armadilhas.md`.

Outras docs: `docs/linkedin.md`.
