


Exercício 3

Com `spark.sql.shuffle.partitions=200` (padrão), um job que processava ~13 KiB em shuffle passou a ter 200 tasks, mais da metade vazias. O custo de agendamento e desserialização (~15 ms/task) fez o tempo total de tasks ser ~40× maior que com 8 partições. O parâmetro deve acompanhar o volume de dados, ou ser delegado ao AQE.

Com 200 partições de shuffle e AQE desligado, uma agregação sobre ~15 MiB gerou 204 tasks e custou ~2 s, contra ~0,2 s com 8 partições. Com o AQE ligado, as 200 partições foram coalescidas para 1 task automaticamente, com desempenho equivalente ao ajuste manual. Em produção, mantenho o AQE ligado e uso `shuffle.partitions` como limite superior, não como valor exato.


Exercício 4

Verifiquei no plano de execução que o Catalyst empurra filtros para a leitura (`PushedFilters`) e lê apenas as colunas necessárias (`ReadSchema`) em Parquet; que a posição do filtro em relação a um inner join não altera o plano; e que UDFs Python bloqueiam o pushdown e fragmentam o codegen. Por isso, uso funções nativas nas transformações do pipeline.
