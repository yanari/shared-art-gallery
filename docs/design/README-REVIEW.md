# Shared gallery — pacote de avaliação de design

Este pacote organiza o handoff visual e orienta avaliações independentes antes da implementação.

## Conteúdo
- `HANDOFF.md`: especificação original.
- `REVIEW_GUIDE.md`: contexto, invariantes e critérios de avaliação.
- `PROMPT-AVALIACAO.md`: prompt pronto para Claude, Gemini ou outro modelo.
- `screens/`: sete imagens exportadas das telas.
- `design/`: fontes HTML originais do design (não são código de produção).

## Regra de autoria
Existem exatamente duas colaboradoras: Marcelle e Rafa (Rafaella).
- Com Marcelle autenticada: itens de Marcelle aparecem como `por Marcelle`; itens de Rafa aparecem como `por meu amor`.
- Com Rafa autenticada: itens de Rafa aparecem como `por Rafa`; itens de Marcelle aparecem como `por meu amor`.

`meu amor` é apenas um rótulo contextual calculado na interface. Não é uma terceira pessoa, conta ou perfil e nunca deve ser persistido no banco. Armazenar somente os nomes reais `Marcelle` e `Rafa`.

## Fluxo de revisão
Enviar o mesmo material e prompt separadamente para cada modelo. Não mostrar a avaliação de um modelo ao outro. Não implementar nem redesenhar nesta etapa. Salvar as respostas em `docs/reviews/<modelo>-design-review.md` e comparar os achados antes de aprovar mudanças.
