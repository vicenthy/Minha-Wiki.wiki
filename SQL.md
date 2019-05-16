Anotações sobre SQL

## POSTGRESQL

### exemplo de update com join

```sql
update tabela1
set id = tabela1.row_number
from tabela2 where tabela2.id = tabela1.id
and tabela.id != 1

```
