# Agente de pré-atendimento e agendamento (clínica)

Agente que atende fora do expediente da atendente e se integra ao sistema de gestão da clínica, o SaúdeViaNet.

![Diagrama](diagrama.png)

## O que o agente faz

- Só atua fora do horário da atendente e passa a conversa a um humano quando necessário.
- Consulta horários livres e marca a consulta no sistema da clínica.
- Na remarcação, busca o cadastro do paciente e confirma a identidade pelo telefone e pelo CPF.
- Extrai os dados do paciente e transfere a conversa ao setor responsável.

## Tecnologias

n8n, OpenAI, Redis, Supabase, SaúdeViaNet e API da plataforma de atendimento.
