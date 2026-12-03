# Landing da distribuidora de bebidas

Página única, mobile-first, feita para vender no WhatsApp. Cerveja, destilado e gelo, balcão e delivery.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | A página inteira (HTML + Tailwind v4 + um script pequeno) |
| `vercel.json` | Deploy estático na Vercel, com cabeçalhos de segurança e cache |
| `README.md` | Este guia |

## Antes de publicar: preencha

Abra o `index.html` e use localizar e substituir (Ctrl+F) nestes marcadores:

| Marcador | Troque por |
|---|---|
| `[NOME DO NEGOCIO]` | Nome da distribuidora |
| `[CIDADE E BAIRRO]` | Ex.: Embu das Artes, Centro |
| `[WHATSAPP]` | Só números com DDD, ex.: `11999998888` |

O WhatsApp fica em um lugar só: a constante `CFG`, no começo do `<script>` no fim do arquivo. Se `[WHATSAPP]` não for trocado, o botão mostra um aviso em vez de abrir a conversa.

### Tudo que está como AJUSTAR

Esses campos aparecem com fundo amarelo tracejado. Nada foi inventado: preço, marca, bairro, horário, taxa, tempo de entrega e fotos são do dono. Preencha e **apague a classe `aj`** do `<span>` para o amarelo sumir.

- Diferencial real (cartão do topo e da frase do hero)
- Temperatura da câmara fria (só coloque se for medida de verdade)
- Preços e marcas de cada item (cerveja, destilados, gelo)
- Desconto por quantidade (ou remova a frase)
- Bairros atendidos, taxa, tempo médio e pedido mínimo
- Horário por dia e endereço do balcão
- Duas fotos: câmara fria cheia e estoque

Para trocar o espaço da foto por uma imagem real, coloque o arquivo na mesma pasta (ex.: `camara-fria.webp`) e substitua o conteúdo do `<div class="foto">` por:

```html
<img src="camara-fria.webp" alt="Câmara fria com a cerveja gelada" class="h-full w-full rounded object-cover" loading="lazy">
```

Se o número de itens mudar, copie ou apague linhas `<div class="linha" data-item="...">`. O pedido e a mensagem do WhatsApp se ajustam sozinhos.

## Como o botão do WhatsApp funciona

- Botões do topo e do hero abrem o WhatsApp com: "Oi, [nome]! Vim pelo site. O que vocês têm gelado agora?"
- O botão "Enviar pedido" e a barra fixa do celular levam os itens escolhidos, endereço e forma de pagamento. Se nada foi escolhido, vai a mensagem curta.

## Publicar na Vercel

1. Coloque os três arquivos (e as fotos) na mesma pasta.
2. Com a CLI: `npx vercel --prod`. Ou arraste a pasta em vercel.com/new.
3. Não precisa de build. O projeto é estático.

## Observações

- O Tailwind v4 carrega pelo script `@tailwindcss/browser@4.1.0`. Para o site ficar mais rápido, mais tarde dá para compilar o CSS e remover esse script.
- A fonte (Barlow) vem do Google Fonts, com fallback do sistema.
- A página não tem depoimento, avaliação nem número de clientes de propósito. Só adicione se for real.
- Aviso de venda para maiores de 18 anos já está no rodapé.
