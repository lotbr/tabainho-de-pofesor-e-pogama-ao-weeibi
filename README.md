# Projeto 4 — Gestor de tarefas partilhado

Uma aplicação onde equipas, famílias ou turmas partilham listas de tarefas com prazos e
responsáveis, e cada membro recebe avisos por email.  
**Mecanismos centrais**: convites por email com token; notificações imediatas e resumos
periódicos com cron.

## Requisitos mínimos
- Um utilizador cria um grupo e convida membros por email. O convite tem um token de
uso único e validade de 7 dias; quem não tem conta regista-se a partir do link.
- Permissões: o dono do grupo gere membros; os membros criam, editam e concluem
tarefas.
- Cada tarefa tem título, descrição, prazo, responsável e estado.
- Email imediato ao responsável quando lhe é atribuída uma tarefa.
- Resumo diário por email, enviado por cron às 8h: tarefas que vencem nesse dia e
tarefas em atraso. Quem não tem nada pendente não recebe email.
Preferências de notificação por utilizador: imediatas, só resumo diário, ou nenhuma.

## Extensões
- Centro de notificações no site (tabela `notificacoes`, lidas e por ler, contador no menu).
- Comentários nas tarefas, com notificação aos outros participantes.
- Tarefas recorrentes (semanais, mensais), geradas automaticamente pelo cron.
- Histórico de alterações de cada tarefa (quem mudou o quê e quando).
