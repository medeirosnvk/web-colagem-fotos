# Como verificar e detalhes que confundem

## Como verificar

Typecheck não basta para mudanças visuais ou de geometria. O que funciona bem
aqui é dirigir o app com Playwright e conferir os **pixels do arquivo
exportado**, não a aparência da tela:

1. Interceptar o download trocando `HTMLAnchorElement.prototype.click` e
   guardando o `href` do blob (fetch nele expira em 10 s por causa do
   `revokeObjectURL`).
2. `createImageBitmap` no blob, desenhar num canvas e ler pixels com
   `getImageData`.
3. Para checar paridade: medir a geometria do slot no DOM do editor
   (`getBoundingClientRect` do slot e da `<img>`), mapear um ponto do canvas
   exportado de volta para a foto original com essa geometria e comparar o RGB.
   Se bater, editor e exportação concordam.

Checagens que já pegaram problema real: dimensões exatas do PNG, cor pura do
fundo nos vãos, banda de contorno entre fotos sobrepostas, posição do filete.

## Detalhes que costumam confundir

- **Os ids do dnd-kit precisam ser únicos por instância na tela, não por
  slot.** Os ids de slot (`s1`, `s2`…) vêm do layout e se repetem entre
  lâminas, e a mesma lâmina aparece duas vezes de uma vez: na colagem grande
  e na miniatura do painel. Com id repetido o dnd-kit não acha droppable
  nenhum e o `over` volta `null`: o arrasto simplesmente não faz nada, **sem
  erro no console**. Por isso `TelaColagem` gera um `useId()` e o repassa como
  `instancia` para os ids de `SlotEditor`. `disabled: true` nas miniaturas não
  basta, o id continua registrado.
- **As faixas de cabeçalho das colunas vêm de `ui/faixa.ts`.** Elas
  formam uma linha só de ponta a ponta; se uma usar padding próprio em vez da
  altura fixa, o alinhamento quebra.
- **A exportação não é uma etapa nem uma aba**, é o seletor de formato mais o
  botão, no topo, disponíveis o tempo todo. O estado dela (`tipo`, `ocupado`,
  `erro`, `gerados`) mora num store próprio porque seletor e botão são
  componentes irmãos: com `useState` num deles, o outro não enxergaria. Como
  não há mais painel de exportação, o retorno (arquivo gerado, tamanho, slots
  vazios, erro) aparece no próprio botão e no seu tooltip, se você acrescentar
  algo ao resultado da exportação, é lá que precisa aparecer.
- **O padrão do feed do Instagram é 3:4** (`recomendado` em `formatos.ts`), não
  4:5. É a única proporção que casa com a miniatura do grid do perfil, então
  nada é recortado. Mudar o padrão é mudar a flag `recomendado`, o estado
  inicial e a troca de plataforma/destino leem dela, não de um id fixo.
- **Zonas seguras (250 px) em Stories/Reels não são corte.** Nada é cortado em
  9:16, as faixas marcam onde o app desenha perfil, legenda e botões **por
  cima**. O aviso de recorte de verdade é outro: o grid do perfil do Instagram
  corta para 3:4, avisado na aba Formato.
- **O arrasto de uma foto faz duas coisas, separadas pela seleção.** Foto não
  selecionada: o arrasto a leva para outro slot (troca). Foto selecionada
  (depois de um clique): o mesmo gesto reposiciona a imagem dentro do slot.
  Um clique curto, ponteiro desce e sobe a menos de 4 px, é o que seleciona.
  Em `SlotEditor` isso é o `disabled` do `useDraggable` (`podeMudarDeSlot`), e
  o `onPointerDown` do dnd-kit tem que ser **composto** com o nosso: como o
  spread de `listeners` vem antes no JSX, um `onPointerDown` declarado depois
  substituiria o do sensor e o arrasto pararia de funcionar em silêncio.
  A alça continua movendo a foto mesmo com o slot selecionado, e por isso é um
  segundo `useDraggable` com id próprio.
  Clicar **fora da imagem** desseleciona: o fundo da `AreaColagem` chama
  `selecionarSlot(null)` no pointerdown, e `SlotEditor` só interrompe a
  propagação quando o slot tem foto, em slot vazio e nos vãos da colagem o
  evento sobe e desseleciona, que é o esperado. O desselecionar é escopado à
  área da colagem de propósito: mexer nos sliders do painel não pode tirar a
  seleção da foto que se está ajustando.
- **`offsetX = 1` revela o lado esquerdo da foto**, porque o offset move a
  imagem para a direita. É manipulação direta, não é bug.
- **Ícones de marca saíram do lucide-react.** Instagram/Facebook usam `Camera` e
  `Users` como substitutos.
- O `outline` do contorno no editor sofre arredondamento sub-pixel do Chrome; o
  arquivo exportado usa a matemática exata. A diferença é só no preview.
