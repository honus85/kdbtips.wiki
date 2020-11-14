# SQL to KDB

*note the case sensivity in kdb of its commands i.e Select will not work
** note commit is not needed in kdb, it uses the assignment operator for the so called committing. i.e x upsert y will display a copy (dry run) of the operation whilst x: x upert y will actually commit

| SQL (x is table name)  | KDB/q long    | KDB/q short | Kdb/k | Notes |
|------------------------|---------------|-------------|-------|-------|
| `select * from x; `      | `select from x `| `x`           |       |       |
| `select count(*) from x` | `count x`       |             |       |       |
| `select c1 from x where y like '%xyz%' ` | ` select c1 from x where y like "*xyz*" `<br />  <code> select c1 from x where y =`xyz <code>           |             |       |If string is to be matched always use like keyword, note the double quotes. Equals operator will work for other types       | 
|                        |               |             |       |       | 
|                        |               |             |       |       | 
|                        |               |             |       |       | 