# Respostas da atividade

## Parte 1 — Primeira transação

**1. Entendendo uma transação**

a) Sim. Na mesma conexão, o SELECT mostra a alteração feita pela própria transação.

b) Não. A alteração ainda não foi confirmada com COMMIT. Ela pode ser desfeita.

c) Se a conexão for encerrada antes do COMMIT, o MySQL desfaz a transação que ainda estiver aberta.

**2. Confirmando uma operação**

O COMMIT confirma a transação e torna definitiva a alteração. Depois dele, uma nova consulta mostra a cidade atualizada, inclusive em outras sessões.

## Parte 2 — ROLLBACK

**3. Desfazendo uma alteração**

a) O valor anterior é a cidade que estava cadastrada para o aluno antes do UPDATE. Esse valor deve ser anotado na consulta inicial.

b) Antes do ROLLBACK, na mesma sessão, aparece Fortaleza.

c) Depois do ROLLBACK, aparece novamente a cidade original.

d) O ROLLBACK cancela as alterações ainda não confirmadas na transação e restaura os valores anteriores.

## Parte 3 — Unidade lógica de trabalho

**4. Uma operação envolvendo vários comandos**

As duas alterações precisam representar uma única operação: registrar o valor pago e mudar a situação da mensalidade. Se apenas uma delas fosse concluída, os dados poderiam ficar inconsistentes. Por isso, as duas ficam na mesma transação e são confirmadas juntas pelo COMMIT.

**5. Simulando um erro**

O ROLLBACK desfaz o UPDATE realizado antes da falha. Assim, o valor pago da mensalidade não fica alterado pela metade. Ele é importante para manter a operação íntegra quando alguma etapa não pode ser concluída.

## Parte 4 — Propriedades ACID

**6. Relacionando teoria e prática**

| Propriedade | Significado | Exemplo observado |
|---|---|---|
| Atomicidade | A transação acontece por inteiro ou não acontece. | O ROLLBACK desfaz a alteração feita antes da falha. |
| Consistência | A transação mantém os dados de acordo com as regras e restrições do banco. | O pagamento e a situação da mensalidade são atualizados juntos. |
| Isolamento | Transações simultâneas não devem enxergar alterações não confirmadas de outras transações em leituras comuns. | A Sessão B não vê a alteração ainda não confirmada da Sessão A. |
| Durabilidade | Depois do COMMIT, a alteração fica persistida. | A cidade atualizada continua aparecendo depois da confirmação. |

A propriedade mais diretamente relacionada à execução completa da transação ou ao desfazimento de tudo é a **Atomicidade**.

## Parte 5 — Duas sessões simultâneas

**7. Alteração ainda não confirmada**

a) Sim. A Sessão A visualiza a própria alteração.

b) Não. Enquanto a Sessão A não confirmar, a Sessão B continua vendo a última versão confirmada do registro.

c) Isso demonstra o isolamento entre as transações e evita que uma sessão leia, em uma leitura consistente comum, uma alteração ainda não confirmada por outra.

Depois do COMMIT na Sessão A, uma nova consulta na Sessão B passa a mostrar Sobral.

## Parte 6 — Bloqueios

**8. Duas transações alterando o mesmo registro**

a) Não. A atualização da Sessão B fica aguardando.

b) A Sessão B espera a Sessão A terminar a transação e liberar o bloqueio do registro.

c) O SGBD controla o acesso ao registro para evitar que duas transações modifiquem o mesmo dado ao mesmo tempo e causem resultados inconsistentes.

Quando a Sessão A executa COMMIT, o bloqueio é liberado. A atualização da Sessão B pode continuar; depois, ela deve ser finalizada com COMMIT. Nesse roteiro, a última cidade gravada será Iguatu.

## Parte 7 — ROLLBACK e bloqueios

**9. Liberando um bloqueio sem confirmar**

Sim. Tanto COMMIT quanto ROLLBACK encerram a transação e liberam os bloqueios mantidos por ela.

A diferença é que COMMIT confirma as alterações, enquanto ROLLBACK desfaz as alterações ainda não confirmadas. No experimento, o ROLLBACK da Sessão A libera o registro sem gravar a cidade temporária.

## Parte 8 — Níveis de isolamento

**10. Descobrindo o nível atual**

O comando `SELECT @@transaction_isolation;` mostra o nível de isolamento configurado para a sessão.

- **READ UNCOMMITTED:** permite leituras de alterações ainda não confirmadas, podendo ocorrer leitura suja.
- **READ COMMITTED:** cada leitura consistente enxerga os dados que estavam confirmados no início daquela leitura.
- **REPEATABLE READ:** leituras consistentes da mesma transação mantêm a mesma visão dos dados.
- **SERIALIZABLE:** aplica um controle mais rigoroso para que as transações se comportem de forma equivalente a uma execução serial, podendo aumentar esperas e bloqueios.

**11. READ COMMITTED**

Não. O resultado pode mudar entre as duas consultas. A primeira consulta da Sessão A mostra o valor anterior. Depois que a Sessão B altera a cidade para Canindé e executa COMMIT, a segunda consulta da Sessão A pode mostrar Canindé, porque READ COMMITTED cria uma nova visão consistente para cada leitura.

## Parte 9 — REPEATABLE READ

**12. Repetindo o experimento**

a) Não. Depois que a primeira leitura consistente estabelece a visão da transação, a Sessão A continua vendo a versão anterior, mesmo que a Sessão B confirme uma alteração.

b) Em READ COMMITTED, uma nova leitura pode mostrar a alteração já confirmada por outra sessão. Em REPEATABLE READ, as leituras consistentes da mesma transação mantêm a mesma visão até o encerramento da transação.

## Parte 10 — MVCC

**13. Investigando o comportamento**

a) O SGBD mantém versões dos registros e cada transação consulta a versão que corresponde à sua visão dos dados, conforme o nível de isolamento.

b) MVCC significa *Multi-Version Concurrency Control*, ou controle de concorrência por múltiplas versões.

c) As versões permitem que leituras consistentes aconteçam enquanto outras transações fazem alterações, reduzindo conflitos entre leitura e escrita.

d) Não. MVCC não elimina todos os bloqueios. Operações de escrita, atualizações concorrentes e outros tipos de acesso ainda podem precisar de bloqueios.

## Parte 11 — Deadlock

**14. Criando um deadlock controlado**

a) A Sessão A aguarda o bloqueio do registro do aluno 2, que está sendo mantido pela Sessão B.

b) A Sessão B aguarda o bloqueio do registro do aluno 1, que está sendo mantido pela Sessão A.

c) Cada transação depende de um recurso que está preso pela outra. Isso forma um ciclo de espera.

d) O InnoDB detecta o deadlock e escolhe uma das transações como vítima, desfazendo-a para liberar os recursos e permitir que a outra prossiga.

e) Sim. A transação escolhida como vítima sofre rollback automático pelo InnoDB. A sessão que não foi escolhida pode continuar e ser finalizada.

## Parte 12 — Investigando o deadlock

**15. Informações do InnoDB**

O comando `SHOW ENGINE INNODB STATUS;` apresenta informações do mecanismo InnoDB. Na seção LATEST DETECTED DEADLOCK, é possível identificar as transações envolvidas, os comandos executados, os bloqueios mantidos e aguardados e a transação escolhida como vítima.

A transação vítima é desfeita para quebrar o ciclo de espera. Os detalhes exatos devem ser descritos de acordo com a saída apresentada pelo próprio MySQL durante o teste.

## Parte 13 — Evitando deadlocks

**16. Mudando a estratégia**

Sim. Fazer as transações acessarem os registros na mesma ordem reduz a possibilidade de cada uma manter um bloqueio que a outra precisa. Isso diminui a chance de formar um ciclo de espera, embora não garanta que deadlocks nunca aconteçam.

## Parte 14 — Diagnóstico

**17. Identifique o problema**

- **Cenário A:** bloqueio.
- **Cenário B:** isolamento e MVCC.
- **Cenário C:** deadlock.
- **Cenário D:** atomicidade e ROLLBACK.

Os cenários acontecem em um ambiente de concorrência, no qual várias transações podem acessar os mesmos dados.

## Parte 15 — Desafio: você é o DBA

**18. Problema de concorrência em um sistema real**

a) Pode ocorrer uma condição de corrida: dois processos consultam as duas últimas vagas quase ao mesmo tempo e ambos tentam matricular um aluno, ultrapassando a quantidade disponível.

b) Porque os dois processos podem ler o mesmo número de vagas antes de qualquer um atualizar o registro. A consulta e a inserção separadas não garantem, sozinhas, que a vaga continue disponível.

c) As operações devem ficar em uma transação para que a reserva da vaga e a inclusão da matrícula sejam tratadas como uma unidade.

d) O COMMIT deve ser executado quando a reserva da vaga e a inclusão da matrícula forem concluídas corretamente.

e) O ROLLBACK deve ser executado quando não houver vaga ou quando alguma etapa apresentar erro, desfazendo as alterações feitas naquela transação.

f) O SGBD coordena o acesso simultâneo, aplica bloqueios e mantém as regras de consistência. Uma forma de reduzir a disputa é fazer uma atualização condicional, diminuindo a quantidade de vagas somente quando o valor ainda for maior que zero, e verificar se uma linha foi afetada antes de inserir a matrícula.

**19. Transações longas**

Uma transação aberta por muito tempo pode manter bloqueios ativos, fazendo outras sessões aguardarem para acessar os mesmos registros. Também pode aumentar o consumo de recursos e manter versões antigas dos dados por mais tempo no InnoDB. Isso prejudica a concorrência e pode aumentar a possibilidade de conflitos e deadlocks. O ideal é executar apenas as operações necessárias dentro da transação e finalizá-la assim que possível.

## Parte 16 — Questão final

**20. Análise integrada**

As transações agrupam operações relacionadas para que sejam tratadas como uma única unidade. As propriedades ACID ajudam a garantir que essas operações mantenham a consistência dos dados: a atomicidade evita que uma operação fique pela metade, a consistência preserva as regras do banco, o isolamento controla a interação entre transações simultâneas e a durabilidade mantém as alterações confirmadas.

Os níveis de isolamento definem quais versões dos dados cada transação pode visualizar. O MVCC ajuda a fornecer leituras consistentes por meio de múltiplas versões, enquanto os bloqueios coordenam operações que tentam modificar os mesmos registros. Quando tudo termina corretamente, o COMMIT confirma as alterações. Se ocorrer um erro, o ROLLBACK desfaz o que ainda não foi confirmado. Se duas transações ficarem esperando recursos uma da outra, o mecanismo de detecção de deadlock identifica o ciclo e escolhe uma transação para desfazer. Assim, esses recursos trabalham juntos para evitar inconsistências mesmo com vários usuários acessando o banco ao mesmo tempo.
