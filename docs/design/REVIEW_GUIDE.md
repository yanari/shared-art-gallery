# Guia de avaliação independente — Shared Art Gallery

## Objetivo
Avaliar o handoff visual e funcional antes de transformar as telas em implementação. Esta é uma revisão, não uma autorização para mudar o produto.

## Contexto confirmado
- Galeria de arte digital compartilhada para duas pessoas: Marcelle e Rafa (Rafaella).
- O dispositivo físico exibe uma coleção visual rotativa: fotografias, ilustrações, desenhos livres, bilhetes manuscritos e pixel art.
- As contribuições são feitas por uma aplicação web mobile-friendly.
- O dispositivo é passivo, decorativo e autônomo; não é um mensageiro.
- Conteúdo sincronizado deve continuar disponível offline.
- O modo noturno precisa desligar de verdade o backlight; mostrar uma imagem preta não basta.
- Não existe obrigação de contribuição diária.

## Autoria e rótulo afetivo
Há somente duas contas/colaboradoras: Marcelle e Rafa.
- Marcelle autenticada: `por Marcelle` nos próprios itens; `por meu amor` nos itens de Rafa.
- Rafa autenticada: `por Rafa` nos próprios itens; `por meu amor` nos itens de Marcelle.
- `meu amor` é um rótulo de apresentação relativo à pessoa autenticada, nunca uma terceira pessoa, conta, perfil ou valor persistido.
- Armazenar apenas os nomes reais `Marcelle` e `Rafa`; calcular o rótulo na interface.

## O que avaliar
- Clareza da navegação e dos fluxos.
- Usabilidade em telas pequenas e acessibilidade.
- Coerência entre as sete telas e estados.
- Tratamento de erro, vazio, carregamento e conteúdo oculto.
- Segurança e privacidade para uma galeria privada de duas pessoas.
- Regras de autoria, tipos de conteúdo, recorte e exibição.
- Adequação do objeto físico e suas restrições.
- Riscos técnicos, dependências e critérios de aceitação.
- Ambiguidades e decisões que precisam ser tomadas antes da implementação.

## Restrições
Não transformar automaticamente sugestões do handoff em decisões aprovadas. Não assumir que existem três colaboradores. Não persistir `meu amor`. Não adicionar chat, inbox, notificações, alertas, voz, RFID/NFC, relógio, clima, dashboard, likes, comentários ou feed social. Não redesenhar nem implementar nesta rodada.

## Formato esperado da revisão
Para cada achado, informe:
1. Tela/trecho afetado.
2. Problema observado.
3. Impacto para a experiência.
4. Severidade (bloqueador, alto, médio, baixo).
5. Evidência concreta no material.
6. Recomendação.
7. Se é fato, inferência ou preferência.

Separe ao final: problemas objetivos; riscos técnicos a validar; preferências estéticas; perguntas em aberto; o que preservar; top 5 ajustes recomendados antes da implementação; checklist de aceite pré-implementação.
