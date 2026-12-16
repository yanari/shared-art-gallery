# Validação independente — Galeria de arte compartilhada

16/12/2026 · Revisão feita pelo Claude (Anthropic) a pedido da owner do projeto.

> **Status:** REVISÃO EXTERNA. Nada aqui é decisão até a owner aceitar (ver ADR-004). Os rótulos [FATO], [HIPÓTESE], [RECOMENDAÇÃO] e [DECISÃO SUA] são do próprio documento; [DECISÃO SUA] equivale a OPEN neste repositório. Preços e estoques são de 16/12/2026.

## Como ler este documento

Cada afirmação importante leva um rótulo:

- **\[FATO\]** — está em documentação oficial ou numa página de produto. O link fica na seção Fontes.
- **\[HIPÓTESE\]** — é inferência minha. Só vale depois de testada no hardware real.
- **\[RECOMENDAÇÃO\]** — é a minha opinião de revisor, com o argumento ao lado.
- **\[DECISÃO SUA\]** — depende de você. Não decidi por você.

Concordância entre ChatGPT, Gemini e Claude não conta como validação. Toda hipótese crítica aqui tem um experimento de validação associado.

## 1. Veredito geral

**Viável, com condições: em 7 dias cabe um MVP confiável só se a tela for comprada hoje e o web app sair mínimo.** \[RECOMENDAÇÃO\]

O conceito é coerente, e nenhuma decisão já tomada contradiz o hardware. O Pi 3B dá conta de uma galeria de imagens estáticas. O risco real não está no software, que é o seu ponto forte. Está na cadeia física: tela chegando, backlight validado, caixa cortada e acabada, tudo na semana do Natal.

- Trabalho ativo estimado: 48–77 h sem editores de desenho e pixel art; 58–93 h com eles. Detalhe na seção 7. \[HIPÓTESE\]
- Sete dias a partir de hoje terminam em 23/12, véspera de Natal. Entregas e serviços de corte costumam desacelerar nessa semana. \[HIPÓTESE\]
- Minha estimativa: \~50% de chance de entregar em 23/12 com tudo confiável; \~85% em 12 dias. \[HIPÓTESE\]

Três condições para manter os 7 dias:

1. Comprar a tela hoje (16/12), com entrega até 18/12.
2. Validar o desligamento real do backlight no dia em que a tela chegar, antes de cortar qualquer peça da caixa.
3. Entregar o web app mínimo: login, upload com recorte e ocultar. Ele é o único componente que pode evoluir depois da entrega sem mexer no objeto.

Se a condição 1 ou 2 falhar, mude para o plano de 10–14 dias da seção 7.

## 2. O que está bem definido

O brief acerta nas decisões que mais reduzem risco: escopo negativo, offline-first e separação entre player e sincronização.

- **Escopo negativo explícito.** Sem chat, notificações, RFID, relógio ou dashboard. Isso elimina metade do software possível e impede o objeto de virar mais um gadget.
- **Offline-first com galeria curada.** O objeto funciona no primeiro dia mesmo sem Wi-Fi nem conta criada. Isso neutraliza o maior risco de instalar algo na casa de outra pessoa.
- **Player separado da sincronização.** É a decisão certa. Permite troca atômica de arquivos e deixa o player imune a falhas de rede.
- **Requisito de backlight testável.** "Imagem preta não atende" é um critério de aceite objetivo. Dá para medir com corrente elétrica e com uma foto no escuro.
- **Distância de 2 m informada.** Permite calcular tamanho de tela, legibilidade e tamanho mínimo de texto (seção 3).
- **Stack alinhada com a sua experiência.** Player web, React/TypeScript e um backend gerenciado concentram o trabalho onde você é rápida. A eletrônica fica reduzida a conectar cabos e medir corrente.
- **Meta realista.** MVP confiável e apresentável, sem pretensão de produto industrial.

## 3. O que está mal definido ou precisa ser questionado

O ponto mais fraco do brief não é técnico: é a assimetria entre as duas pessoas, que decide se a galeria continua viva depois do primeiro mês.

### Produto e experiência

- **A assimetria é o risco central de engajamento.** O objeto fica num quarto só. Quem contribui de fora não vê o resultado, e sem retorno a vontade de enviar cai. É isso que leva ao cenário em que só uma pessoa adiciona. \[HIPÓTESE\]
  - Proposta: uma tela "Agora na galeria" no web app, só leitura, aberta quando a pessoa quiser. Mostra o item atual e os últimos exibidos. Não envia nada e não avisa ninguém. \[RECOMENDAÇÃO\]
  - Pode entrar depois da entrega, porque vive só no web app.
- **Repetição é garantida com galeria pequena.** Com 40 itens e 3 min por item, o ciclo dura 2 h. Em 16 h por dia, cada item aparece \~8 vezes por dia. Com 100 itens, \~3 vezes.
  - Galeria inicial de 60–80 itens e intervalo padrão de 3–5 min, configurável. \[RECOMENDAÇÃO\]
  - Sorteio tipo baralho: embaralha, mostra todos, reembaralha. Nada repete antes de todos passarem.
  - O ritmo certo só aparece convivendo 2–3 dias com o protótipo (experimento 3). \[HIPÓTESE\]
- **Novidade sem notificação.** Sem badge, som ou contador. \[RECOMENDAÇÃO\]
  - Item novo entra na próxima troca depois da sincronização.
  - Nas primeiras 72 h, ele tem peso 3× no sorteio.
  - Na primeira aparição, usa uma transição diferente: revelação lenta de \~4 s. Só quem estiver olhando percebe.
- **Mistura de formatos sem regra de exibição.** Foto, ilustração, bilhete e pixel art pedem tratamentos diferentes. Sem regra, a galeria parece inconsistente. \[RECOMENDAÇÃO\]
  - Foto: preenche a tela (cover), com recorte escolhido no upload.
  - Ilustração e desenho: cabem inteiros (contain) sobre fundo cor de papel.
  - Pixel art: ampliação por fator inteiro, sem suavização (`image-rendering: pixelated`), centralizada sobre cor sólida.
  - O upload mostra a prévia exatamente na proporção da tela escolhida.
- **"Desenho à mão livre" é um editor, não um upload.** Um editor de desenho no celular custa 4–6 h; um de pixel art, 6–10 h. No MVP, aceite foto do papel ou imagem feita em outro app. \[RECOMENDAÇÃO\]
- **Quem pode ocultar o quê.** Não está definido se uma pessoa pode ocultar o conteúdo da outra. \[DECISÃO SUA\]

### Tela e distância de 2 m

- **7" a 2 m é pequeno.** A área ativa tem \~15,5 cm de largura, cerca de 4,4° do campo visual. É como ver uma foto 10×15 do outro lado do quarto.
- **Resolução não é o gargalo.** A 2 m o olho resolve \~0,58 mm, ou \~44 ppi. Tanto 1024×600 (\~169 ppi) quanto 1280×720 (\~210 ppi) sobram. A essa distância importam contraste, brilho, ângulo de visão e reflexo.
- **6" perde \~27% de área** em relação a 7" na mesma proporção. Para 2 m, descarte o 6". \[RECOMENDAÇÃO\]
- **Bilhete manuscrito precisa ser grande.** Uma letra lida com conforto a 2 m tem \~9 mm de altura, \~10% da altura da tela. Na prática, 3–4 linhas curtas (\~10–15 palavras) por bilhete. \[HIPÓTESE; validar no experimento 3\]

### Técnico

- **Horário sem internet.** A ficha oficial do Pi 3B não lista relógio de tempo real. Se reiniciar sem rede, o horário pode sair errado e o desligamento noturno falha. Um módulo RTC DS3231 resolve por \~R$ 16. \[RECOMENDAÇÃO\]
- **Wi-Fi da casa de destino.** O Wi-Fi do Pi 3B é só 2,4 GHz \[FATO\]. O roteador precisa ter essa banda ativa. Se for surpresa, você não tem a senha: a configuração acontece na entrega, e o objeto funciona offline até lá.
- **Luz parasita à noite.** Apagar o backlight não deixa o objeto escuro. LEDs do Pi (vermelho e verde) e da placa da tela podem vazar pelas frestas. Desative os do Pi por configuração e cubra os da tela. \[HIPÓTESE; validar no escuro\]
- **Manutenção depois da entrega.** O objeto vai morar em outra casa, e cada bug vira visita. Opção: acesso remoto via Tailscale, combinado com a pessoa. \[DECISÃO SUA\]
- **A noite como janela de manutenção.** Com o Pi ligado e a tela apagada, a madrugada serve para baixar arquivos e reiniciar o Chromium por volta das 04:00. Isso esconde vazamentos de memória. \[RECOMENDAÇÃO\]

### Escopo do MVP

| Recurso | No dia da entrega | Depois |
| --- | --- | --- |
| Galeria inicial curada (60–80 itens) gravada no cartão | Sim | — |
| Rotação com crossfade, sorteio tipo baralho, regra por tipo | Sim | — |
| Cache offline com troca atômica | Sim | — |
| Backlight desligado à noite e recuperação após reboot | Sim | — |
| Login das duas pessoas, upload com recorte, ocultar | Sim, mínimo | Polimento |
| Peso para novidades e transição de estreia | Se sobrar tempo | Sim |
| Tela "Agora na galeria" | Não | Sim |
| Editor de desenho | Não | Sim |
| Editor de pixel art | Não | Sim |
| Legendas, datas, estatísticas | Não | Avaliar |

## 4. Riscos técnicos priorizados

Os três riscos que mais ameaçam o prazo são físicos: backlight, entregas na semana do Natal e horas subestimadas. Ordem por impacto no prazo e no requisito crítico.

| # | Risco | Probabilidade | Impacto | Como validar | Quando | Se não validar |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Backlight não desliga de verdade por software. Média com o Touch Display 2; alta com tela HDMI genérica. | Média | Alto | Experimento 1: corrente no medidor USB e foto no escuro | Dia em que a tela chegar, antes de cortar a caixa | Caixa feita para a tela errada; luz no quarto à noite |
| 2 | Atraso de entrega e de serviços de corte na semana do Natal | Alta | Alto | Confirmar estoque e prazo para o seu CEP antes de pagar; perguntar prazo ao serviço de corte | Hoje, 16/12 | Atraso em cascata em tudo que é físico |
| 3 | Horas de trabalho subestimadas | Alta | Alto | Comparar horas reais com o plano no fim do dia 2 | 18/12 | Noites viradas e bugs no presente |
| 4 | Subtensão na alimentação | Média | Alto | `vcgencmd get_throttled` depois de 24 h deve dar `0x0`; conferir com medidor USB | 19–20/12 | Travamentos aleatórios e cartão corrompido |
| 5 | Cartão SD corrompido em queda de energia | Média | Alto | Tirar da tomada 10 vezes durante downloads; conferir boot e cache | 20/12 | Objeto parado na casa de outra pessoa |
| 6 | Calor dentro da caixa fechada | Média | Médio | 24 h dentro do mockup com `vcgencmd measure_temp`; o throttling começa em 80 °C \[FATO\] | 20–21/12 | Lentidão e instabilidade no verão |
| 7 | Chromium no Pi 3B (1 GB) degrada em execuções longas | Média | Médio | 24–48 h com 60 imagens trocando a cada 10 s; registrar `free -m` | 18–20/12 | Travadas depois de dias; o reinício diário mitiga |
| 8 | Rotação para paisagem do Touch Display 2 pesa no Pi 3B | Média | Médio | Medir a fluidez do crossfade já rotacionado | Dia em que a tela chegar | Transições engasgando; trocar por corte seco |
| 9 | Relógio errado depois de reboot sem rede | Média | Médio | Reiniciar sem Wi-Fi e conferir `date` | 19/12 | Tela acesa de madrugada |
| 10 | Luz parasita de LEDs à noite | Alta | Médio | Quarto escuro e foto no modo noturno do celular | 21–22/12 | Objeto "desligado" mas brilhando |
| 11 | Wi-Fi do destino: só 2,4 GHz e senha desconhecida | Média | Médio | Confirmar roteador e senha com alguém da casa | Antes da entrega | Conteúdo novo não chega; o offline continua |
| 12 | Repetição e habituação visual | Média | Médio | Conviver 2–3 dias com o protótipo | 20–22/12 | O objeto vira paisagem |
| 13 | Projeto Supabase Free pausado por baixa atividade em 7 dias \[FATO\] | Baixa | Alto | A documentação diz que poucas consultas por dia bastam; o dispositivo consulta a cada 5 min. Conferir o painel após 2 semanas | Depois da entrega | Sincronização para; o offline continua; o aviso chega por e-mail uma semana antes |
| 14 | Fotos privadas expostas | Baixa | Alto | Bucket privado com URL assinada; testar acesso anônimo | 19/12 | Fotos pessoais acessíveis por link |

## 5. Avaliação dos quatro conceitos de design

Para 7 dias, a melhor alternativa é **Retro TV com os cantos e proporções do Soft Box, em MDF opaco cortado a laser**. Prism e Pixel Glass têm o teto estético mais alto, mas só com fabricação de precisão e fiação impecável. \[RECOMENDAÇÃO\]

| Critério | Soft Box | Prism | Retro TV | Pixel Glass |
| --- | --- | --- | --- | --- |
| Processo provável | Impressão 3D, ou MDF com cantos lixados | Acrílico cristal cortado a laser e colado | MDF cortado a laser e peças pequenas (moldura, pés, botão) | Acrílico jateado cortado a laser e colado |
| Materiais no Brasil | PLA/PETG; MDF 3–6 mm comum em serviços de corte | Acrílico cristal 3 mm em serviços de corte | MDF 3–6 mm, primer, spray, lixa | Acrílico jateado: menos opções de cor e espessura \[HIPÓTESE\] |
| Custo relativo \[HIPÓTESE\] | Médio | Alto | Baixo | Alto |
| Tolerância a erro de acabamento | Média: curvas revelam lixa malfeita | Baixa: cola, risco e digital aparecem | Alta: a moldura cobre bordas e imprecisões | Baixa: o minimalismo expõe qualquer desvio |
| Espaço interno | Médio | Pequeno: a estética pede caixa justa | Grande | Pequeno |
| Ventilação | Furos discretos na base e no topo | Fácil, mas visível | Fácil: a grade traseira faz parte do estilo | Difícil sem quebrar o minimalismo |
| Cabos | Escondidos | Visíveis: viram parte do design | Escondidos | Sombreados pelo translúcido |
| Manutenção | Tampa traseira parafusada | Frágil: peças coladas | Tampa traseira parafusada | Frágil: peças coladas |
| Luz à noite | Bloqueada | Vaza: LEDs aparentes | Bloqueada | Vaza difusa: o translúcido acende com qualquer LED |
| Tempo em 7 dias | Impressão 3D de 15–25 h para uma caixa desse porte \[HIPÓTESE\] | Corte rápido, montagem lenta | Corte rápido, montagem simples | Igual ao Prism |
| Teto estético | Alto, se bem acabado | Muito alto, com precisão | Alto, com personalidade | Muito alto, com precisão |

**Por que o Retro TV ganha sem confundir facilidade com qualidade.** A forma dele esconde exatamente os defeitos que um primeiro projeto produz: bordas da tela, cabos e LEDs. A personalidade vem de detalhes pequenos, que são baratos de refazer.

- **Construção sugerida.** Corpo em MDF 6 mm com encaixes; moldura frontal em MDF 3 mm com recorte de cantos arredondados, no estilo tubo. Pés, um botão decorativo e grade traseira de ventilação. Tampa traseira com parafusos, para tirar Pi e tela sem quebrar nada. \[RECOMENDAÇÃO\]
- **Dimensões estimadas com o Touch Display 2.** Tela de 120 × 189,5 mm e 15 mm de profundidade \[FATO\], com o Pi parafusado atrás. Caixa externa de \~230 × 170 × 100–110 mm. \[HIPÓTESE; refazer com o desenho mecânico oficial\]
- **Projetar antes de a tela chegar.** O desenho mecânico oficial dá a área visível de 88 × 155,5 mm \[FATO\]. Com isso, o arquivo de corte sai antes da entrega da tela. Telas genéricas variam entre lotes, então ali é preciso medir a unidade real.
- **O acabamento é caminho crítico.** Primer, duas demãos de spray e cura somam 24–48 h de calendário. Alternativa rápida e tolerante: revestir com tecido ou lâmina de madeira, que também puxa para o Soft Box. \[HIPÓTESE\]
- **Orçamento de corte.** Peça cotação a dois serviços de corte a laser hoje, com prazo explícito para 19/12. \[RECOMENDAÇÃO\]

## 6. Arquitetura recomendada: hardware

**Recomendo Raspberry Pi 3B com o Raspberry Pi Touch Display 2 (7", DSI), e não uma tela HDMI.** Isso contraria a sua preferência por HDMI, então é \[DECISÃO SUA\]. O argumento é o requisito crítico: o Touch Display 2 tem controle de brilho no próprio sistema, então o desligamento real tende a ser só software. Nas telas HDMI à venda hoje, o controle é físico, exige solda ou não está documentado.

### O Pi 3B serve?

Sim, para uma galeria de imagens estáticas. \[RECOMENDAÇÃO\]

- &#91;FATO\] Quatro núcleos Cortex-A53 a 1,2 GHz, 1 GB de RAM, Wi-Fi só 2,4 GHz, porta DSI e produção garantida até janeiro de 2028.
- &#91;FATO\] O Raspberry Pi OS atual é baseado em Debian Trixie. O compositor labwc vale para todos os modelos, e a Raspberry Pi afirma que ele roda tão rápido quanto X nos modelos antigos.
- &#91;HIPÓTESE\] Chromium com duas imagens 1280×720 e um crossfade CSS é leve o bastante. Pan e zoom contínuos devem engasgar.
- &#91;RECOMENDAÇÃO\] Redimensione no upload para a resolução exata da tela. O Pi só decodifica JPEGs de algumas centenas de KB, nunca fotos de 12 MP.
- &#91;HIPÓTESE forte, por relatos consistentes da comunidade\] Com o driver KMS padrão, `vcgencmd display_power` não desliga mais a tela. O caminho é `wlr-randr --output <saída> --off`.

### Telas comparadas (consulta em 16/12)

| Opção | Interface e resolução | Desligar o backlight | Preço | Situação |
| --- | --- | --- | --- | --- |
| [Raspberry Pi Touch Display 2, 7"](https://www.robocore.net/acessorios-raspberry-pi/raspberry-pi-touch-display-2) | DSI; 720×1280 em retrato, 1280×720 girada; fita de 15 vias para Pi 3B incluída | Brilho ajustável no sistema \[FATO\]; desligar total via `wlr-randr` ou sysfs \[HIPÓTESE\] | R$ 759,05 (RoboCore) | Em estoque |
| [Display Touchscreen 7" HDMI 1024×600](https://www.robocore.net/acessorios-raspberry-pi/display-touch-7pol-hdmi) | HDMI e micro USB; marca e tipo de painel não informados | A página não informa | R$ 512,90 no PIX (RoboCore) | Em estoque |
| [Display LCD 7" HDMI 1024×600, ref. SK3977](https://www.smartkits.com.br/display-lcd-7-hdmi-touchscreen-1024x600-para-raspberry-pi) | HDMI; área ativa de 154,21 × 85,92 mm, igual à da Waveshare (C) | Desconhecido | — | Indisponível |
| [Waveshare 7inch HDMI LCD (H)](https://www.usinainfo.com.br/display-arduino/display-7-hdmi-lcd-ips-touch-screen-1024x600-para-raspberry-pi-waveshare-8778.html) | HDMI; 1024×600 IPS; menu na tela | Brilho pelo menu na tela | R$ 853,56 (Usinainfo) | Chegada prevista em 04/01/2027 |

Referência útil para medir: na [Waveshare 7inch HDMI LCD (C)](<https://waveshare.com/wiki/7inch_HDMI_LCD_(C)>), o fabricante documenta \~490 mA com backlight ligado e \~90 mA desligado, a 5 V \[FATO\]. Uma queda dessa ordem é o sinal de backlight realmente apagado.

A RoboCore se declara distribuidora oficial da Raspberry Pi no Brasil e fica em Santana de Parnaíba/SP \[FATO\]. A entrega em São Paulo deve ser rápida, mas confirme o prazo para o seu CEP antes de pagar. \[HIPÓTESE\]

### Prós e contras do Touch Display 2

- **A favor:** compatibilidade documentada com Pi B+ em diante e detecção automática \[FATO\]. Uma fita e dois fios no GPIO, sem cabo HDMI, adaptador e micro USB dentro da caixa. O Pi parafusa atrás da tela, com oito parafusos M2,5 incluídos \[FATO\]. Superfície antirreflexo, 15 mm de profundidade e produção até 2030 \[FATO\].
- **Contra:** custa R$ 246 a mais que a HDMI em estoque. É nativa em retrato e precisa girar 90°; o custo disso no Pi 3B é desconhecido \[HIPÓTESE; risco 8\]. É alimentada pelo 5 V do GPIO e o consumo não é publicado \[FATO\]. A proporção 16:9 difere de 1024×600 (\~17:10), então o recorte no web app depende dessa escolha.

### Plano B se o experimento 1 falhar

1. Cortar o 5 V da tela com um MOSFET ou com o relé que você já tem, comandado por um GPIO. Testar antes se o módulo aciona com 3,3 V. \[HIPÓTESE\]
2. Com tela tipo Waveshare (C): ligar o pad de PWM a um GPIO, como o fabricante documenta. Exige remover um resistor de 0 Ω e um sinal PWM de 3,3 V acima de 1 kHz. \[FATO para o procedimento\]

Cuidado no plano B com HDMI: a tela pode continuar parcialmente alimentada pelo próprio cabo quando a fonte dela é cortada. \[HIPÓTESE; medir\]

### O que sobra do seu hardware

- ESP8266, RFID RC522 e shield TFT 2,8" ficam fora deste projeto. O shield provavelmente é de formato Arduino e não serve para o Pi sem muito trabalho. \[HIPÓTESE\]
- O relé de 4 canais só entra como plano B do backlight.

### Lista de compras

| Item | Para quê | Onde | Preço |
| --- | --- | --- | --- |
| [Raspberry Pi Touch Display 2, 7"](https://www.robocore.net/acessorios-raspberry-pi/raspberry-pi-touch-display-2) | Tela | RoboCore | R$ 759,05 |
| [Fonte oficial Raspberry Pi 12,5 W micro USB](https://www.robocore.net/acessorios-raspberry-pi/fonte-raspberry-pi-12_5w-micro-usb) (5,1 V, 2,5 A) | Alimentar Pi e tela juntos | RoboCore, esgotada na consulta; buscar a oficial em outra loja | R$ 99,75 |
| [RTC DS3231 para Raspberry Pi](https://www.robocore.net/outros-componentes-eletronicos/rtc-ds3231-raspberry-pi) | Horário certo sem internet | RoboCore | R$ 15,90 (página de categoria; confirmar) |
| [Testador USB de tensão e corrente, 3 A](https://www.usinainfo.com.br/testadores-e-medidores-diversos/testador-usb-com-amperimetro-voltimetro-e-conexao-180-6275.html) | Experimentos 1 e 2 | Usinainfo | R$ 46,29 |
| [Dissipador para Raspberry Pi](https://www.robocore.net/raspberry-pi/dissipador-de-calor-para-raspberry-pi) | Calor na caixa | RoboCore | R$ 4,90 (página de categoria) |
| microSD 32 GB A1, linha de alta durabilidade | Sistema e cache | Loja confiável | — |

Total sem caixa e sem cartão: \~R$ 926. Evite a fonte genérica de 5 V 3 A: na página dela, a própria loja recomenda a fonte oficial para o Pi 3 e clientes relatam aviso de subtensão. \[FATO\]

## 6a. Como as peças se conectam

```text
Web app (celular) --upload--> Supabase: Auth + Postgres (items, devices) + Storage privado
                                   |
                     itens visíveis + URLs assinadas
                                   v
Raspberry Pi 3B
  Sincronização (Node.js + TS) -> Cache local (arquivos por sha256 + manifest.json, troca atômica)
                                   -> Player (Chromium kiosk, 127.0.0.1; reserva: galeria embutida)
                                   -> Touch Display 2 (DSI, 1280×720 girada)
  RTC DS3231 -> Timers do systemd (horário noturno, checagem no boot) -> backlight do Touch Display 2
```

A sincronização é a única peça que fala com a internet. O player lê só o manifesto local, então queda de rede nunca interrompe a exibição. O backlight é controlado fora do player, por timers, e o RTC garante o horário sem rede.

## 6b. Arquitetura recomendada: software

**A arquitetura candidata está certa. Falta o contrato entre as peças: um manifesto local, trocado de forma atômica, que é a única coisa que o player lê.** \[RECOMENDAÇÃO\]

### Backend: Supabase

- &#91;FATO\] O plano Free inclui 1 GB de arquivos e 5 GB de tráfego de saída. Projetos Free pausam após 7 dias de pouca atividade no banco; poucas consultas por dia bastam, e o aviso chega uma semana antes. Planos pagos nunca pausam; o Pro custa US$ 25/mês.
- &#91;FATO\] No Firebase, o Cloud Storage exige o plano Blaze, com cartão cadastrado, mesmo havendo uso sem custo. Para um presente de longa duração, cartão vinculado é risco desnecessário. \[RECOMENDAÇÃO\]
- &#91;HIPÓTESE\] 200 imagens de \~250 KB somam \~50 MB, e cada uma desce uma vez para o Pi. O consumo fica muito abaixo dos limites.
- &#91;RECOMENDAÇÃO\] Tabela `items` com id, autora, tipo, caminho, sha256, largura, altura, modo de encaixe, cor de fundo, data e oculto. Tabela `devices` com o último contato. Bucket privado.
- &#91;RECOMENDAÇÃO\] O dispositivo entra com uma conta própria, só leitura, via RLS. Nunca coloque a chave `service_role` no Pi. Downloads por URL assinada.

### Sincronização em Node.js e TypeScript

Node em vez de Python porque você reaproveita os tipos e o cliente do Supabase do web app. \[RECOMENDAÇÃO\]

1. A cada 5 min, buscar os itens visíveis: id, sha256 e data de atualização.
2. Baixar cada arquivo ausente para `tmp/<id>.part`.
3. Conferir tamanho e sha256. Se baterem, gravar em disco com `fsync` e renomear para `files/<sha256>.jpg`. O nome pelo conteúdo torna tudo idempotente.
4. Escrever `manifest.json.tmp` só com itens conferidos, aplicar `fsync` e renomear para `manifest.json`. O rename no mesmo sistema de arquivos é atômico.
5. Apagar arquivos ausentes dos dois últimos manifestos. Nunca apagar antes de gravar o manifesto novo.
6. Em qualquer erro, manter o manifesto anterior e tentar de novo com espera crescente.
7. Atualizar `devices.last_seen`, o que também mantém o projeto Supabase ativo.

### Player

- Página estática servida em `127.0.0.1` e aberta no Chromium em modo kiosk.
- Lê só o `manifest.json` local, a cada 60 s. Nunca fala com a internet.
- Pré-carrega a próxima imagem com `img.decode()` e só troca quando a decodificação termina. Imagem incompleta nunca aparece.
- Manifesto vazio ou inválido: usa a galeria curada embutida, somente leitura.
- Sorteio tipo baralho, peso para novidades e regra de exibição por tipo (seção 3).

### Noite, reboot e falhas

- O liga e desliga não mora no player. Timers do systemd chamam os scripts `tela-off` e `tela-on`.
- No boot, um serviço decide se a tela deve estar ligada naquele horário. Sem isso, um reboot às 2h acende a tela.
- `Restart=always` nos serviços de sync e kiosk, mais o watchdog de hardware do Pi.
- Logs em memória para poupar o cartão. Quando tudo estiver pronto, uma imagem completa do cartão como backup.
- Sistema de arquivos somente leitura: adie para depois da entrega, porque complica atualizações.

### O que dá para adiar sem retrabalho

- **Pode adiar:** editores de desenho e pixel art, tela "Agora na galeria", legendas, atualização remota do player, sistema somente leitura e brilho por horário.
- **Não adie:** a escolha da tela (define proporção e recorte), os campos do esquema, o modelo de autenticação do dispositivo e a regra de nomes do cache.
- **Seguro contra troca de tela:** guarde também o original reduzido, com lado maior de até 2048 px, e o recorte em coordenadas normalizadas. Se a tela mudar, as versões são regeradas sem novos uploads. \[RECOMENDAÇÃO\]

## 7. Estimativa de tempo e cronograma

**O MVP exige 48–77 h de trabalho ativo, mais cerca de 4 dias de espera de calendário.** As esperas são entrega, corte, cura da tinta e teste contínuo. Em 7 dias, isso só fecha com 8–10 h por dia e as esperas correndo em paralelo. \[HIPÓTESE; ajuste às horas que você realmente tem\]

### Horas por etapa

| Etapa | Horas ativas | A IA acelera? | Exige teste físico? |
| --- | --- | --- | --- |
| Compras e conferência das peças | 2–3 | Não | Sim |
| Sistema, kiosk, autostart, backlight, RTC | 6–10 | Em parte: comandos e arquivos do systemd | Sim |
| Player | 4–6 | Muito | Sim: fluidez na tela real |
| Sincronização e cache atômico | 6–9 | Muito | Sim: quedas de rede e energia |
| Backend Supabase | 3–5 | Muito | Não |
| Web app mínimo | 8–12 | Muito | Pouco: testar no celular |
| Curadoria da galeria inicial (60–80 itens) | 5–8 | Pouco | Sim: ver a 2 m |
| Projeto da caixa para corte a laser | 4–6 | Em parte: SVG paramétrico | Sim: encaixe da tela |
| Montagem e acabamento | 6–10 | Não | Sim |
| Integração, teste de 48 h e correções | 4–8 | Em parte | Sim |
| **Total do MVP** | **48–77** |  |  |
| Editor de desenho (opcional) | 4–6 | Muito | Não |
| Editor de pixel art (opcional) | 6–10 | Muito | Não |

Esperas de calendário: corte a laser 1–3 dias, cura da pintura 24–48 h, teste contínuo 48 h. \[HIPÓTESE\]

A IA corta tempo justamente onde você já é rápida: código. Ela não encurta entrega, cura de tinta, teste de 48 h nem medição de corrente. Por isso o caminho crítico é físico.

O que pode estourar o prazo: tela atrasada, backlight reprovado, serviço de corte fechado no fim de semana e pintura que precisa ser refeita.

### Plano de 7 dias (16 a 23/12)

| Dia | Software | Físico | Portão para seguir |
| --- | --- | --- | --- |
| Qua 16/12 | Gravar o sistema no Pi 3B; criar o projeto Supabase e o esquema | Comprar tela, fonte, RTC, testador e cartão; pedir cotações de corte | Entrega da tela confirmada até 18/12 |
| Qui 17/12 | Player no Pi usando qualquer TV ou monitor HDMI; sync v1 | Desenhar a caixa a partir do desenho mecânico oficial e enviar para corte | Player com 50 imagens em kiosk; arquivo de corte enviado |
| Sex 18/12 | Ajustes de rotação e transições | Tela chega: experimento 1 | Backlight apagado e medido; senão, plano B |
| Sáb 19/12 | Web app: login, upload com recorte, ocultar | Mockup de papelão; iniciar o experimento 2 dentro dele | Upload chega ao Pi pela sincronização |
| Dom 20/12 | Testes de queda de energia e de rede | Curadoria da galeria; experimento 3 | Nenhuma imagem quebrada em 10 quedas |
| Seg 21/12 | Correções do teste longo | Retirar peças, montar, lixar, primer e 1ª demão | A tela encaixa na moldura |
| Ter 22/12 | LEDs desativados, horários finais, backup do cartão | 2ª demão, cura, montagem final, teste no escuro | 24 h contínuas dentro da caixa sem falha |
| Qua 23/12 | Folga para bugs | Cartão de instruções e embalagem | Entrega |

### Alternativa de 10 a 14 dias (16 a 29/12)

| Fase | Período | Entregas |
| --- | --- | --- |
| Fundação | 16–18/12 | Compras, sistema, player, sync, experimento 1 |
| Caixa e app | 19–23/12 | Corte, mockup, web app mínimo, curadoria, experimentos 2 e 3 |
| Natal | 24–25/12 | Teste contínuo rodando sozinho |
| Qualidade | 26–27/12 | Acabamento com cura completa, editor de desenho, tela "Agora na galeria" |
| Endurecimento | 28/12 | Teste de 72 h concluído, backup, acesso remoto, RTC validado |
| Entrega | 29/12 | Folga e entrega |

### O que cortar primeiro se atrasar

1. Editor de pixel art: aceitar upload de PNG.
2. Editor de desenho: aceitar foto do papel.
3. Peso para novidades e transição de estreia: lançar com sorteio simples.
4. Polimento do web app. No dia da entrega basta subir conteúdo; o resto chega depois sem tocar no objeto.
5. Pintura: trocar por revestimento de tecido ou lâmina de madeira.

Nunca cortar: backlight realmente apagado à noite, cache offline atômico, recuperação após reboot, galeria inicial e fonte adequada.

## 8. Decisões pendentes, em ordem de prioridade

**Sete decisões travam a compra e precisam sair hoje.** Todas são \[DECISÃO SUA\]; a coluna de recomendação é só a minha posição.

| # | Decisão | Opções | Minha recomendação | Até |
| --- | --- | --- | --- | --- |
| 1 | Data real de entrega | 23/12 firme ou flexível | Se der, 29/12: a chance de entregar algo confiável sobe muito | 16/12/2026 |
| 2 | Tela | Touch Display 2 (DSI) ou HDMI 1024×600 | Touch Display 2 | 16/12/2026 |
| 3 | Abrir mão do "HDMI preferencialmente" | Sim ou não | Sim, pelo backlight controlado no sistema e por menos cabos | 16/12/2026 |
| 4 | Segunda tela como seguro | Comprar uma HDMI agora ou não | Não; o plano B é cortar a energia da tela com MOSFET ou relé | 16/12/2026 |
| 5 | Alimentação | Fonte oficial única ou duas fontes | Fonte oficial de 5,1 V e 2,5 A, um só cabo entrando na caixa | 16/12/2026 |
| 6 | RTC | Sim ou não | Sim, \~R$ 16 | 16/12/2026 |
| 7 | Backend | Supabase Free, Supabase Pro ou Firebase Blaze | Supabase Free | 16/12/2026 |
| 8 | Fabricação da caixa | Corte a laser em MDF, caixa pronta adaptada ou impressão 3D | Corte a laser em MDF | 17/12/2026 |
| 9 | Editores no MVP | Desenho, pixel art ou nenhum | Nenhum no dia da entrega | 18/12/2026 |
| 10 | Surpresa ou não | Afeta o Wi-Fi e a conta da segunda pessoa | Se for surpresa, configure Wi-Fi e conta na entrega | 19/12/2026 |
| 11 | Quem pode ocultar o quê | Cada pessoa só o seu, ou as duas tudo | Cada pessoa oculta o seu; quem tem o objeto no quarto oculta qualquer item | 19/12/2026 |
| 12 | Horários da noite | Fixos no código ou ajustáveis no app | Fixos na entrega, ajustáveis depois | 20/12/2026 |
| 13 | Acesso remoto | Tailscale com consentimento, ou nenhum | Tailscale, combinado abertamente com a pessoa | 22/12/2026 |

## 9. Próximos três experimentos práticos

Os três atacam o que nenhum modelo de IA consegue validar: luz real, resistência ao longo de horas e leitura a 2 m.

### Experimento 1: backlight realmente apagado

No dia em que a tela chegar (18/12), antes de cortar a caixa. Cerca de 2 h.

A fonte oficial tem cabo micro USB fixo, então o testador USB-A não entra entre ela e o Pi. Só para o teste, alimente o Pi por um carregador USB-A de 3 A, passando pelo testador e por um cabo micro USB curto e grosso. \[RECOMENDAÇÃO\]

1. Instalar o Raspberry Pi OS atual e ligar o Touch Display 2: fita DSI e fios no GPIO, 5 V no pino 2 e terra no pino 6 \[FATO\].
2. Girar para paisagem e exibir uma imagem branca em tela cheia.
3. Anotar a corrente com a tela ligada.
4. Rodar `wlr-randr` para descobrir o nome da saída, depois `wlr-randr --output <saída> --off`. Anotar a corrente.
5. Repetir pelo sysfs: listar `/sys/class/backlight/` e testar `bl_power` e `brightness` em 0.
6. Fotografar a tela no escuro total com o modo noturno do celular, nos dois estados.
7. Ligar e desligar 20 vezes por script. Deixar desligada por 8 h e religar.
8. Reiniciar o Pi durante o período desligado e ver se a tela volta apagada.

**Aprovado se:** a corrente cai na ordem de centenas de mA \[HIPÓTESE, pela referência da Waveshare\]; a foto no escuro não mostra brilho; 20 de 20 religamentos funcionam; o reboot noturno não acende a tela.

**Se falhar:** plano B da seção 6, com corte do 5 V por MOSFET ou relé, e repetir o teste.

### Experimento 2: player e sincronização por 48 h

De 19 a 21/12, dentro do mockup de papelão.

1. Carregar 60 imagens dos quatro tipos, já em 1280×720.
2. Trocar a cada 10 s para acelerar o desgaste.
3. Registrar a cada 10 min: `free -m`, `vcgencmd measure_temp` e `vcgencmd get_throttled`.
4. Desligar o Wi-Fi por 2 h no meio do teste.
5. Tirar o Pi da tomada 10 vezes, 5 delas durante downloads.
6. Adicionar e ocultar itens pelo web app durante o teste.

**Aprovado se:** nenhuma imagem quebrada ou parcial aparece; o player volta sozinho em até \~90 s após o boot \[meta sugerida\]; `get_throttled` fica em `0x0`; a temperatura fica abaixo de 75 °C; a memória não cresce sem parar.

**Se falhar:** reinício diário do Chromium, menos efeitos e revisão das flags. Em último caso, um player mais leve fora do navegador.

### Experimento 3: leitura a 2 m e ritmo

De 20 a 22/12, convivendo com o protótipo.

1. Montar o mockup de papelão em tamanho real, com a tela real, onde o objeto ficaria ou num lugar parecido.
2. Exibir um conjunto de teste: 10 fotos, 5 ilustrações, 5 bilhetes manuscritos fotografados e 5 pixel arts em fator inteiro.
3. Olhar de 2 m de dia, com luz de abajur e no escuro.
4. Testar intervalos de 1, 3 e 5 min, cada um por meio período.
5. Anotar reflexos de janela e de lâmpada.

**Aprovado se:** dá para reconhecer cada item a 2 m sem se aproximar; o bilhete de 3–4 linhas é legível; nenhum reflexo incomoda; você escolhe um intervalo com convicção.

**Se falhar:** regras de conteúdo mais rígidas (texto maior, fundos mais escuros), inclinar a tela alguns graus ou aumentar o intervalo.

## Fontes

Preços e estoques consultados em 16/12/2026; mudam com frequência.

**Raspberry Pi e Touch Display 2**

- [Touch Display 2 — documentação oficial](https://www.raspberrypi.com/documentation/accessories/touch-display-2.html): compatibilidade, dimensões, rotação, cabos, ligação no GPIO
- [Touch Display 2 — product brief](https://pip-assets.raspberrypi.com/categories/1083-raspberry-pi-touch-display-2/documents/RP-009106-MM-8-touch-display-2-product-brief.pdf): antirreflexo, 500 cd/m²
- [Touch Display 2 — página do produto](https://raspberrypi.com/products/touch-display-2): produção até 2030
- [Waveshare — wiki do Touch Display 2](https://www.waveshare.com/wiki/Raspberry_Pi_Touch_Display_2): brilho ajustável por software
- [Raspberry Pi 3 Model B — página do produto](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/): especificações, produção até 2028
- [The MagPi — especificações do Pi 3](https://magazine.raspberrypi.com/articles/raspberry-pi-3-specs-benchmarks): Wi-Fi só 2,4 GHz
- [Raspberry Pi — desempenho térmico](https://pip-assets.raspberrypi.com/categories/685-app-notes-guides-whitepapers/documents/RP-010139-WP-1-Use-case-specific%20thermal%20performance%20of%20Raspberry%20Pi%20SBCs.pdf): limite padrão de 80 °C
- [Raspberry Pi OS — documentação](https://www.raspberrypi.com/documentation/computers/os.html): versão atual baseada em Trixie
- [Raspberry Pi — anúncio do labwc](https://www.raspberrypi.com/news/a-new-release-of-raspberry-pi-os/): Wayland em todos os modelos
- [Waveshare — FAQ de tela DSI](https://docs.waveshare.com/4-DSI-TOUCH-A/FAQ) e [fórum DietPi](https://dietpi.com/forum/t/display-blanking-under-kms/19149): `wlr-randr --off` e limitação do `vcgencmd`

**Telas HDMI**

- [Waveshare 7inch HDMI LCD (C) — wiki](<https://waveshare.com/wiki/7inch_HDMI_LCD_(C)>): corrente com backlight ligado e desligado, pads de PWM
- [Waveshare — manual de PWM do backlight](https://files.waveshare.com/upload/5/56/PWM_control_backlight_manual.pdf)

**Lojas no Brasil**

- [RoboCore — Touch Display 2](https://www.robocore.net/acessorios-raspberry-pi/raspberry-pi-touch-display-2)
- [RoboCore — Display 7" HDMI 1024×600](https://www.robocore.net/acessorios-raspberry-pi/display-touch-7pol-hdmi)
- [RoboCore — Fonte oficial 12,5 W micro USB](https://www.robocore.net/acessorios-raspberry-pi/fonte-raspberry-pi-12_5w-micro-usb)
- [RoboCore — Fonte chaveada 5 V 3 A micro USB](https://www.robocore.net/acessorios-raspberry-pi/fonte-chaveada-5v-3a)
- [RoboCore — categoria Raspberry Pi](https://www.robocore.net/raspberry-pi): RTC, dissipador, localização
- [Smart Kits — Display 7" HDMI SK3977](https://www.smartkits.com.br/display-lcd-7-hdmi-touchscreen-1024x600-para-raspberry-pi)
- [Usinainfo — Waveshare 7inch HDMI LCD (H)](https://www.usinainfo.com.br/display-arduino/display-7-hdmi-lcd-ips-touch-screen-1024x600-para-raspberry-pi-waveshare-8778.html)
- [Usinainfo — Testador USB 3 A](https://www.usinainfo.com.br/testadores-e-medidores-diversos/testador-usb-com-amperimetro-voltimetro-e-conexao-180-6275.html)

**Backend**

- [Supabase — pausa de projetos Free](https://supabase.com/docs/guides/platform/free-project-pausing)
- [Supabase — preços](https://supabase.com/pricing)
- [Firebase — mudanças no Cloud Storage](https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024)
