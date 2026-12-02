# Agente SDR de pré-atendimento (clínica odontológica)

Agente de IA no WhatsApp que recebe o paciente, qualifica o lead e o encaminha ao atendimento certo. Roda dentro da plataforma de atendimento do cliente, pela API oficial da Meta.

![Diagrama](diagrama.png)

## O que o agente faz

- Pausa a IA assim que um atendente humano assume a conversa e ignora mensagens duplicadas.
- Transcreve áudios e lê imagens. Junta as mensagens enviadas em sequência antes de responder.
- Mantém fila, estado e memória por conversa e valida a resposta antes de enviar.
- Extrai os dados do paciente, aplica a tag, direciona à fila certa e registra uma ficha interna para o atendente.

## Tecnologias

n8n, OpenAI, Redis, Supabase, API oficial da Meta e API da plataforma de atendimento.
