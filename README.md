# Transações e Controle de Concorrência no MySQL

Atividade prática da disciplina de Administração em Banco de Dados: Otimização e Segurança, do curso de Engenharia de Software e ADS.

Neste trabalho, organizei os comandos e as respostas para estudar como o MySQL controla transações e o acesso simultâneo aos dados.

## Conteúdo

- Transações com START TRANSACTION, COMMIT e ROLLBACK.
- Propriedades ACID.
- Acesso simultâneo em duas sessões.
- Bloqueios e níveis de isolamento.
- MVCC e deadlocks.
- Estratégias para reduzir conflitos.
- Controle de vagas em um sistema acadêmico.

## Arquivos

- `transacoes_concorrencia.sql`: comandos SQL separados por etapas.
- `respostas.md`: respostas das 20 questões da atividade.
- `evidencias/README.md`: organização dos registros dos experimentos.

## Como executar

1. Abra o MySQL Workbench e selecione o banco `escola_curso`.
2. Confira se os nomes das tabelas e colunas correspondem ao banco utilizado na atividade.
3. Execute a preparação das tabelas de laboratório no início do arquivo SQL.
4. Siga as etapas na ordem indicada.
5. Nos exercícios de concorrência, utilize duas conexões independentes, identificadas como Sessão A e Sessão B.

Os testes de bloqueio e deadlock dependem da execução coordenada das duas sessões. Os comandos desses testes estão identificados no arquivo SQL para facilitar o acompanhamento.
