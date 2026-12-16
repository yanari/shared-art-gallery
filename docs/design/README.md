# Design — propostas visuais

**Status:** WORKING HYPOTHESIS. Este é um design exploratório. Ele não muda decisões por conta própria: os pontos marcados como DECIDED abaixo foram decididos pela owner e estão registrados em `docs/decisions/` ou em `REQUIREMENTS.md`.

Os nomes que aparecem nas telas ("Ana", "[apelido]") são exemplos. Nomes reais e apelidos ficam na configuração do app, fora do repositório.

## O que tem nesta pasta

- `screens/` — uma imagem por quadro. Comece por aqui.
- `source/` — o arquivo-fonte de cada quadro, exportado do canvas de design. É HTML com estilos inline. Os marcadores `{{ nome }}`, as tags `<sc-for>` / `<sc-if>` e o script `class Component extends DCLogic` são a sintaxe da ferramenta de design (dados de exemplo e estado). Use como especificação visual, não como código de produção.

| Quadro | Imagem | Fonte |
| --- | --- | --- |
| Objeto: direção Retro TV × Soft Box | [01-objeto-retro-tv.png](screens/01-objeto-retro-tv.png) | [Main.dc.html](source/Main.dc.html) |
| Os quatro conceitos de objeto | [02-quatro-conceitos.png](screens/02-quatro-conceitos.png) | [Conceitos.dc.html](source/Conceitos.dc.html) |
| Regras de exibição na tela | [03-regras-de-exibicao.png](screens/03-regras-de-exibicao.png) | [Exibicao.dc.html](source/Exibicao.dc.html) |
| App · Entrar | [04-app-entrar.png](screens/04-app-entrar.png) | [App-Entrar.dc.html](source/App-Entrar.dc.html) |
| App · Galeria | [05-app-galeria.png](screens/05-app-galeria.png) | [App-Galeria.dc.html](source/App-Galeria.dc.html) |
| App · Enviar com recorte | [06-app-enviar.png](screens/06-app-enviar.png) | [App-Enviar.dc.html](source/App-Enviar.dc.html) |
| App · Agora na galeria | [07-app-agora.png](screens/07-app-agora.png) | [App-Agora.dc.html](source/App-Agora.dc.html) |

## O que é decisão e o que é proposta

- **DECIDED** — rótulos de autoria (seção própria abaixo).
- **DECIDED** — imagens: original reduzido + recorte normalizado + versão para a tela derivada. Ver [ADR-006](../decisions/ADR-006-image-pipeline.md).
- **DECIDED** — tela: Raspberry Pi Touch Display 2 (DSI, 1280×720 em paisagem). Ver [ADR-005](../decisions/ADR-005-touch-display-2-dsi.md).
- **WORKING HYPOTHESIS** — telas, tokens visuais, regras de exibição e direção do objeto. Servem de base para implementar e revisar.
- **OPEN, mas o design assume uma opção:**
  - Acesso: o design usa login por e-mail com link, sem senha. O modelo de autenticação continua OPEN.
  - Backend: o design não depende de um provedor específico.

## Tokens visuais

- Cores: fundo do app `#F7F7FA`; fundo dos quadros `#F3F4F7`; texto `#16181D`; texto secundário `#4F5560` e `#5C6270`; destaque `#3A4BE0` (pressionado `#2A37B0`); destaque suave `#EEF0FF`; bordas `#D5D9E2` e `#E1E4EA`; tela do dispositivo `#24283A`; moldura `#2A2E36`; papel `#F2EDE4`.
- Acabamentos do objeto: Menta `#A9D9C6`, Lavanda `#C8C1EA`, Areia `#E7DCC9`, Grafite `#3A3E46`.
- Tipografia: Space Grotesk 700 nos títulos; Inter 400/500/600 na interface. Caveat 600 aparece só como exemplo de bilhete manuscrito.
- Raios: cartões 16 px; botões e campos 14 px; chips totalmente arredondados. Alvos de toque com pelo menos 44 px. Tela de celular 390 × 844.
- Textos da interface em português do Brasil.

## Telas do app e comportamento

1. **Entrar** — só e-mail, sem senha: o link de acesso chega por e-mail. Só as duas pessoas entram.
2. **Galeria** — cumprimenta quem entrou ("Oi, Ana."). Filtros: Todos, Fotos, Ilustrações, Bilhetes, Pixel art. Cartões em duas colunas: miniatura 16:9, tipo, rótulo de autoria e botão de ocultar. O botão só aparece em itens que a pessoa pode ocultar (FR-13): os que ela enviou, ou qualquer item se ela tem o objeto no quarto. Item oculto continua na lista, esmaecido, com "Mostrar".
3. **Enviar** — "Enviando como {nome}". Prévia 16:9 na proporção exata da tela do dispositivo. O tipo escolhido (Foto, Ilustração, Bilhete, Pixel art) muda a dica; os cantos de recorte aparecem só em fotos. O celular gera o original reduzido (até 2048 px; pixel art em PNG no tamanho original), o recorte normalizado e a versão para a tela, um arquivo derivado. Ver [ADR-006](../decisions/ADR-006-image-pipeline.md). O texto "reduzida para 1280×720" em `screens/06` e `source/App-Enviar.dc.html` está desatualizado.
4. **Agora na galeria** — **fora do MVP** (owner, 16/12/2026). Fica registrada como ideia futura: mostraria o item atual e os anteriores, sem estado da tela. Só volta depois de combinar com quem tem o objeto no quarto, porque expõe o que acontece lá. Exigiria um fluxo novo do dispositivo para o backend, que a arquitetura do MVP não tem.

No MVP, as telas 2 e 3 têm barra inferior só com Galeria e Enviar. As imagens `screens/05–07` e os arquivos em `source/` ainda mostram a aba Agora: estão desatualizados nesse ponto.

## Ocultar itens

**DECIDED** pela owner em 16/12/2026 (FR-13).

- Cada pessoa oculta e mostra de novo o que ela mesma enviou.
- Quem tem o objeto no quarto pode ocultar e mostrar qualquer item.

Implementação sugerida: um campo no perfil marca quem tem o objeto. Uma política RLS só deixa mudar `hidden` se a pessoa é a autora do item ou tem essa marca. O cliente esconde o botão quando a pessoa não pode ocultar, mas quem garante a regra é o banco.

## Rótulos de autoria

**DECIDED** pela owner em 16/12/2026.

- Um item enviado pela pessoa logada mostra o nome de exibição dela ("por Ana").
- Um item enviado pela outra pessoa mostra um apelido carinhoso configurável ("por [apelido]").
- A regra vale nos dois sentidos: cada pessoa vê o próprio nome e o apelido da outra.

Implementação sugerida: guardar só o nome de exibição real de cada usuário no banco. O apelido fica na configuração do app e o rótulo é calculado no cliente. O apelido nunca é gravado no banco nem neste repositório.

## Regras de exibição no dispositivo (1280 × 720)

- Foto: preenche a tela (cover); o recorte é escolhido no upload.
- Ilustração ou desenho: aparece inteiro (contain), sobre fundo cor de papel.
- Bilhete manuscrito: aparece inteiro; letras com ~10% da altura da tela, ou seja, 3–4 linhas curtas.
- Pixel art: ampliação pelo maior fator inteiro que cabe na área segura, sem suavização, centralizada sobre cor sólida. A ampliação já vem na versão para a tela (ADR-006); o player mantém `image-rendering: pixelated` como proteção.
- Item novo: entra na próxima troca depois da sincronização, tem peso 3× por 72 horas e usa uma revelação lenta (~4 s) só na primeira aparição. Sem badge, som ou contador.
- Rotação: 3–5 minutos por item, configurável; sorteio tipo baralho, para nada repetir antes de todos passarem.

## Objeto físico (Retro TV × Soft Box)

- MDF opaco cortado a laser: corpo de 6 mm, moldura frontal de 3 mm. Tampa traseira parafusada.
- Abertura arredondada, no estilo tubo, igual à área visível oficial do Touch Display 2: 155,5 × 88 mm.
- Tamanho externo estimado: ~230 × 170 × 100–110 mm. Confirmar com o desenho mecânico oficial antes do corte.
- Ar entra pela base e sai pela grade traseira superior. Um único cabo de energia sai por trás.
- Opaco de propósito: nenhum LED do Raspberry Pi ou da placa da tela pode aparecer à noite.

## Pendências

- "Nossa galeria", na tela de entrada, é um título provisório.
- Miniaturas marcadas "Foto" representam fotos reais.
