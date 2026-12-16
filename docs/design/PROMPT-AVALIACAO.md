# Prompt — revisão independente do design Shared Art Gallery

Você está recebendo um pacote com o handoff de design de um produto físico + aplicativo. Faça uma avaliação independente e crítica de TODO o material: as sete telas exportadas, as fontes HTML e o documento HANDOFF.md.

**Não implemente, não escreva código de produção e não redesenhe as telas nesta rodada.** O objetivo é encontrar problemas, ambiguidades e riscos antes da implementação.

## Contexto
O produto é uma galeria de arte digital compartilhada entre exatamente duas pessoas: Marcelle e Rafa (Rafaella). O objeto físico exibe automaticamente uma coleção de fotos, ilustrações, desenhos livres, bilhetes manuscritos e pixel art. As duas pessoas contribuem por um app web mobile-friendly.

É uma experiência passiva, decorativa e autônoma — não é um aplicativo de mensagens. O dispositivo deve continuar exibindo conteúdo já sincronizado sem internet. À noite, o backlight LCD deve ser realmente desligado enquanto o Raspberry Pi pode continuar ligado. Não existe obrigação de contribuição diária.

## Regra de autoria — importante
Existem somente duas colaboradoras:
- Quando Marcelle está autenticada, seus itens aparecem como `por Marcelle` e os itens de Rafa como `por meu amor`.
- Quando Rafa está autenticada, seus itens aparecem como `por Rafa` e os itens de Marcelle como `por meu amor`.

`Meu amor` é um rótulo contextual para a outra pessoa, não é uma terceira pessoa, conta, perfil ou nome de usuário. O banco armazena apenas os nomes reais `Marcelle` e `Rafa`; a interface calcula o rótulo com base na pessoa autenticada.

## Escopo
1. UX e arquitetura de informação dos fluxos.
2. Consistência entre telas, estados e navegação.
3. Acessibilidade, legibilidade, hierarquia visual e uso mobile.
4. Fluxos de login, galeria, envio/crop e “Agora na galeria”.
5. Autoria, privacidade e permissões (inclusive quem pode ocultar itens de quem, questão em aberto).
6. Regras de exibição, proporção 16:9, tipos de conteúdo e playlist.
7. Relação entre UI, dispositivo físico, resolução, backlight e modo noturno.
8. Viabilidade técnica e riscos, distinguindo o que pode ser avaliado do que exige teste/pesquisa.
9. Casos extremos ausentes: estado vazio, upload interrompido, rede indisponível, arquivo inválido, sessão expirada, conteúdo oculto, sincronização parcial etc.
10. Contradições ou ambiguidades entre telas e HANDOFF.md.

## Instruções
- Cite a tela e o elemento/trecho que sustenta cada observação.
- Separe fatos observáveis, inferências e preferências pessoais.
- Não invente requisitos nem assuma decisões não documentadas.
- Não transforme sugestões suas em requisitos aprovados.
- Não amplie o produto com chat, notificações, inbox, voz, RFID/NFC, relógio, clima, dashboard, likes, comentários ou feed social.
- Não confunda `meu amor` com uma terceira colaboradora.
- Não trate as fontes HTML como código de produção.
- Não presuma que a Raspberry Pi Touch Display 2 atende ao requisito de backlight-off sem validar a interface de controle.
- Não recomende comprar componentes sem evidência suficiente.

## Formato
Comece com um parecer executivo curto: pronto para implementação, precisa de ajustes ou precisa de decisões prévias?

Depois entregue:
1. Achados por tela — problema, impacto, severidade, evidência e recomendação.
2. Achados transversais — consistência, acessibilidade, privacidade e arquitetura de informação.
3. Riscos técnicos — separar hipótese de fato verificado.
4. Questões em aberto — decisões que precisam da proprietária.
5. O que preservar — escolhas bem resolvidas.
6. Top 5 prioridades — ordem e justificativa.
7. Checklist de aceite pré-implementação — critérios verificáveis.

Não faça uma reformulação genérica. Faça uma revisão minuciosa, fundamentada nos arquivos fornecidos, inclusive apontando quando algo já está correto.
