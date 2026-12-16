# ADR-005: Raspberry Pi Touch Display 2 (DSI) como tela do MVP

- **Status:** DECIDED (owner, 2026-12-16). Validação de hardware pendente.
- **Data:** 2026-12-16
- **Substitui:** [ADR-002](ADR-002-raspberry-pi-first-mvp.md) na parte da tela. O Raspberry Pi 3B continua como plataforma.

## Contexto

O ADR-002 apontava para uma tela IPS HDMI de 6–7". O requisito crítico do produto é desligar o backlight de verdade à noite com o Pi ligado ([ADR-003](ADR-003-night-mode.md)). Nas telas HDMI disponíveis no Brasil em 16/12/2026, o controle de backlight é físico, exige solda ou não está documentado. A [revisão externa](../reviews/2026-12-16-validacao-independente-claude.md) recomendou o Touch Display 2, e o design já tinha sido feito em cima dele.

## Decisão

- Tela: **Raspberry Pi Touch Display 2, 7", DSI**, ligada ao Pi 3B pela fita DSI e alimentada pelo 5 V do GPIO.
- Orientação: paisagem, **1280 × 720** (o painel é nativo em retrato, 720 × 1280, e é girado por software).
- O touch não é usado: o produto continua passivo.
- O 6" fica descartado: a 2 m ele perde ~27% de área sem ganho que compense.

## Consequências

- A proporção 16:9 e a resolução 1280 × 720 passam a valer para a prévia do upload, as regras de exibição e o player.
- A caixa pode ser desenhada a partir do desenho mecânico oficial (área visível de 155,5 × 88 mm), antes de a tela chegar.
- Menos cabos dentro da caixa: sem cabo HDMI, sem adaptador, sem micro USB extra.
- Custa ~R$ 246 a mais que a HDMI genérica em estoque.
- Uma fonte só alimenta Pi e tela; precisa ser a fonte oficial de 5,1 V / 2,5 A.

## Alternativas consideradas

- **HDMI 7" 1024 × 600 genérica** (RoboCore): mais barata, mas o controle de backlight não é documentado.
- **Waveshare 7" HDMI (H)**: brilho pelo menu na tela; chegada prevista só em 04/01/2027.
- **Comprar uma HDMI como seguro**: rejeitado. O plano B é cortar o 5 V da tela por MOSFET ou relé.

## Validação ainda necessária

Nada aqui é resultado de teste. Validar no dia em que a tela chegar, antes de cortar a caixa (experimento 1 da revisão):

1. O backlight desliga de verdade (`wlr-randr --output <saída> --off` ou `/sys/class/backlight/`): queda de corrente no medidor USB e nenhum brilho numa foto no escuro.
2. 20 de 20 religamentos funcionam.
3. Um reboot no período noturno não acende a tela.
4. A rotação para paisagem não deixa o crossfade engasgando no Pi 3B.

Se o item 1 falhar: plano B da revisão (cortar o 5 V da tela por MOSFET ou relé comandado por GPIO), e este ADR é revisto.
