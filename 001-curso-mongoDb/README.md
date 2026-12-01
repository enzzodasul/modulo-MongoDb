# ⚡ 22. Comandos essenciais — consulta rápida

Esta seção funciona como uma cola para consultar os principais comandos durante as aulas.

## Bancos e coleções

| Comando                         | Função              |
| ------------------------------- | ------------------- |
| `show dbs`                      | Listar bancos       |
| `use nomeBanco`                 | Selecionar banco    |
| `db`                            | Mostrar banco atual |
| `show collections`              | Listar coleções     |
| `db.createCollection("alunos")` | Criar coleção       |
| `db.alunos.drop()`              | Excluir coleção     |
| `db.dropDatabase()`             | Excluir banco atual |

## Inserção e pesquisa

| Comando            | Função                    |
| ------------------ | ------------------------- |
| `insertOne()`      | Inserir um documento      |
| `insertMany()`     | Inserir vários documentos |
| `find()`           | Pesquisar documentos      |
| `findOne()`        | Pesquisar um documento    |
| `countDocuments()` | Contar documentos         |

## Atualização e exclusão

| Comando        | Função                         |
| -------------- | ------------------------------ |
| `updateOne()`  | Atualizar um documento         |
| `updateMany()` | Atualizar vários documentos    |
| `$set`         | Alterar ou adicionar campo     |
| `$inc`         | Incrementar ou diminuir número |
| `$unset`       | Remover campo                  |
| `deleteOne()`  | Excluir um documento           |
| `deleteMany()` | Excluir vários documentos      |

## Operadores de comparação

| Operador | Significado         |
| -------- | ------------------- |
| `$gt`    | Maior que           |
| `$lt`    | Menor que           |
| `$gte`   | Maior ou igual      |
| `$lte`   | Menor ou igual      |
| `$eq`    | Igual               |
| `$ne`    | Diferente           |
| `$in`    | Dentro de uma lista |
| `$nin`   | Fora de uma lista   |

## Operadores lógicos

| Operador | Significado      |
| -------- | ---------------- |
| `$and`   | E                |
| `$or`    | OU               |
| `$not`   | NÃO              |
| `$nor`   | Nenhuma condição |

## Outros operadores

| Operador  | Significado                     |
| --------- | ------------------------------- |
| `$exists` | Verificar existência de campo   |
| `$regex`  | Pesquisa por expressão regular  |
| `$all`    | Verificar elementos de um array |
| `$size`   | Verificar tamanho de um array   |
| `$push`   | Adicionar elemento ao array     |
| `$pull`   | Remover elemento do array       |

## Ordenação e paginação

| Comando               | Função                     |
| --------------------- | -------------------------- |
| `sort({ idade: 1 })`  | Ordem crescente            |
| `sort({ idade: -1 })` | Ordem decrescente          |
| `limit(5)`            | Limitar a cinco resultados |
| `skip(5)`             | Pular cinco resultados     |

---
