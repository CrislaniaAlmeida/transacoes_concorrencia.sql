# Evidências dos testes

Registros dos experimentos realizados no MySQL Workbench.

Para os testes com concorrência, identificar as conexões como:

- Sessão A
- Sessão B

Organizar as capturas por etapa:

- Primeira transação e confirmação com COMMIT.
- Desfazimento com ROLLBACK.
- Consultas realizadas nas duas sessões.
- Bloqueio de atualização do mesmo registro.
- Testes com READ COMMITTED e REPEATABLE READ.
- Mensagem de deadlock e consulta ao status do InnoDB.

