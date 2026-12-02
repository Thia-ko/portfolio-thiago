# Agente de triagem para venda de planos (clínica odontológica)

Frente de venda de planos de uma clínica. Usa a mesma base do agente SDR, com regras próprias para a triagem do lead e o encaminhamento ao setor comercial.

![Diagrama](diagrama.png)

## O que o agente faz

- Lembra o nome que o lead já informou, para não perguntar duas vezes.
- Confere e corrige a triagem antes de enviar a resposta.
- Aplica as tags de cidade e plano no atendimento e envia a imagem do plano uma única vez por conversa.
- Gera a ficha interna uma vez por conversa e transfere ao setor responsável.

## Tecnologias

n8n, OpenAI, Redis, Supabase, API oficial da Meta e API da plataforma de atendimento.
