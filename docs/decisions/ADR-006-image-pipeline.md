# ADR-006: Original reduzido, recorte normalizado e versão derivada para a tela

- **Status:** DECIDED (owner, 2026-12-16)
- **Data:** 2026-12-16
- **Relacionado:** [ADR-005](ADR-005-touch-display-2-dsi.md) (tela 1280 × 720)

## Contexto

O design original reduzia toda imagem para 1280 × 720 no celular antes do envio. Isso tinha dois problemas:

1. **Pixel art quebrava.** Reduzir com suavização mistura as cores dos pixels, e a ampliação por fator inteiro deixa de ser possível.
2. **O conteúdo ficava preso à tela.** Se a tela mudar, toda imagem teria de ser enviada de novo.

## Decisão

Cada envio produz, no celular, até três coisas:

| Peça | Fotos, ilustrações, bilhetes | Pixel art |
| --- | --- | --- |
| **Original** (guardado para sempre) | JPEG com lado maior de até 2048 px | PNG no tamanho original, sem reamostragem |
| **Recorte** (metadado) | Só em fotos: `{ x, y, w, h }` normalizado de 0 a 1 sobre o original | Não tem |
| **Versão para a tela** (arquivo derivado) | Foto: 1280 × 720 já recortada. Ilustração e bilhete: reduzida para caber na área segura, sem fundo | PNG ampliado pelo maior fator inteiro que cabe na área segura, por vizinho mais próximo |

- O Pi baixa **só a versão para a tela**. O original fica no backend.
- O player compõe o fundo (papel ou cor sólida) e a margem de segurança. A versão para a tela não leva fundo nem margem embutidos.
- Pixel art que não cabe na área segura nem com fator 1 é recusada no envio, com uma mensagem clara.
- Se a tela mudar, um script regenera as versões para a tela a partir do original e do recorte, sem pedir novos envios.

## Consequências

- O schema de `items` precisa de campos para os dois arquivos: caminho, sha256, largura e altura de cada um, além de `crop` (anulável), tipo e cor de fundo.
- O envio fica um pouco mais pesado: até ~2048 px em vez de 1280 px. Mesmo assim, fica muito abaixo do limite de armazenamento do plano gratuito, se o backend for o Supabase Free.
- A geração no celular usa Canvas. A pixel art precisa de `imageSmoothingEnabled = false`.
- O Pi continua decodificando só imagens pequenas, de algumas centenas de KB.

## Alternativas consideradas

- **Só 1280 × 720 no celular** (design original): rejeitada pelos dois problemas do contexto.
- **O Pi gerar a versão para a tela a partir do original:** rejeitada. Decodificar 2048 px no Pi 3B é mais lento e põe trabalho pesado no dispositivo.
- **Um servidor gerar a versão para a tela:** adiada. Exigiria uma função no backend, e o celular já faz isso bem.

## Validação ainda necessária

- Conferir no celular real (iPhone e Android) que a pixel art sai sem suavização.
- Conferir a 2 m que a versão para a tela fica nítida (experimento 3 da revisão).
