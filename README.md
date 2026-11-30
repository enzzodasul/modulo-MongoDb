# 🍃 MongoDB — Curso Full Stack | Codi Academy

<p align="center">
  <img src="https://img.shields.io/badge/MongoDB-9.0.8-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB_Shell-2.14.3-00684A?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Em%20Aprendizado-blue?style=for-the-badge" />
</p>

Repositório dedicado aos estudos de **MongoDB** durante o curso Full Stack da Codi Academy.

Este material reúne conceitos, instalações, configurações, comandos, exemplos práticos e anotações para facilitar o aprendizado e servir como material de consulta durante o desenvolvimento de aplicações.

---

# 📚 Sumário

1. [O que é MongoDB?](#-1-o-que-é-mongodb)
2. [SQL x NoSQL](#-2-sql-x-nosql)
3. [Como funciona a estrutura do MongoDB](#-3-como-funciona-a-estrutura-do-mongodb)
4. [Ferramentas do MongoDB](#-4-ferramentas-do-mongodb)
5. [Instalação e configuração](#-5-instalação-e-configuração)
6. [Conectando ao MongoDB](#-6-conectando-ao-mongodb)
7. [Conhecendo o mongosh](#-7-conhecendo-o-mongosh)
8. [Criando e selecionando bancos](#-8-criando-e-selecionando-bancos)
9. [Criando coleções](#-9-criando-coleções)
10. [Documentos e tipos de dados](#-10-documentos-e-tipos-de-dados)
11. [Inserindo documentos](#-11-inserindo-documentos)
12. [Consultando documentos](#-12-consultando-documentos)
13. [Filtros e operadores de pesquisa](#-13-filtros-e-operadores-de-pesquisa)
14. [Operadores lógicos](#-14-operadores-lógicos)
15. [Filtros avançados](#-15-filtros-avançados)
16. [Ordenação e paginação](#-16-ordenação-e-paginação)
17. [Atualizando documentos](#-17-atualizando-documentos)
18. [Excluindo documentos](#-18-excluindo-documentos)
19. [Contando documentos](#-19-contando-documentos)
20. [Trabalhando com arrays](#-20-trabalhando-com-arrays)
21. [Trabalhando com ObjectId](#-21-trabalhando-com-objectid)
22. [Comandos essenciais — consulta rápida](#-22-comandos-essenciais--consulta-rápida)
23. [Exercícios práticos](#-23-exercícios-práticos)
24. [Erros comuns](#-24-erros-comuns)
25. [Próximos passos](#-25-próximos-passos)

---

# 🍃 1. O que é MongoDB?

MongoDB é um banco de dados NoSQL orientado a documentos.

Diferentemente dos bancos relacionais tradicionais, que organizam os dados em tabelas e linhas, o MongoDB armazena informações em documentos semelhantes a objetos JavaScript.

É bastante utilizado em aplicações modernas, APIs, sistemas web e aplicações Full Stack.

### Principais características

- Banco de dados NoSQL.
- Armazenamento orientado a documentos.
- Estrutura flexível.
- Trabalha com documentos BSON.
- Permite armazenar objetos e arrays.
- Possui suporte a consultas e filtros.
- Pode trabalhar com grandes volumes de dados.

### Exemplo de documento

```javascript
{
  nome: "Maraisa",
  idade: 25,
  ativo: true,
  curso: ["JavaScript", "Python"]
}
```

Esse documento representa um registro de uma pessoa dentro de uma coleção.

---

# 🔄 2. SQL x NoSQL

Existem diferentes formas de armazenar e organizar informações.

| SQL                           | NoSQL                |
| ----------------------------- | -------------------- |
| Banco relacional              | Banco não relacional |
| Tabelas                       | Coleções             |
| Linhas                        | Documentos           |
| Colunas                       | Campos               |
| Estrutura geralmente definida | Estrutura flexível   |
| Exemplo: MySQL                | Exemplo: MongoDB     |

### Exemplo SQL

| id  | nome    | idade |
| --- | ------- | ----- |
| 1   | Maraisa | 25    |
| 2   | Ana     | 22    |

### Exemplo MongoDB

```javascript
{
  nome: "Maraisa",
  idade: 25
}

{
  nome: "Ana",
  idade: 22
}
```

**Importante:** No MongoDB, documentos da mesma coleção podem possuir campos diferentes.

---

# 🏗️ 3. Como funciona a estrutura do MongoDB

A organização dos dados segue esta hierarquia:

```text
MongoDB Server
    |
    └── Database
          |
          └── Collection
                 |
                 └── Document
                        |
                        └── Fields
```

### Entendendo cada nível

| Estrutura  | Significado                                 |
| ---------- | ------------------------------------------- |
| Server     | Servidor responsável por executar o MongoDB |
| Database   | Banco de dados                              |
| Collection | Coleção que agrupa documentos               |
| Document   | Registro com informações                    |
| Fields     | Campos que armazenam os valores             |

### Exemplo prático

Imagine um sistema de uma escola:

```text
codi_academy
    |
    ├── alunos
    |     ├── Documento 1
    |     ├── Documento 2
    |     └── Documento 3
    |
    └── cursos
          ├── Documento 1
          └── Documento 2
```

O banco `codi_academy` possui duas coleções: `alunos` e `cursos`.

Cada coleção contém documentos com informações específicas.

---

# 🧰 4. Ferramentas do MongoDB

Durante os estudos, utilizamos três ferramentas principais.

### MongoDB Server

É o servidor que executa o banco de dados.

Seu executável é:

```powershell
mongod
```

### MongoDB Shell (mongosh)

É o terminal utilizado para interagir com o banco de dados por meio de comandos.

Seu executável é:

```powershell
mongosh
```

### MongoDB Compass

É uma interface gráfica que permite visualizar bancos, coleções e documentos sem precisar utilizar apenas o terminal.

---

# 💻 5. Instalação e configuração

### Downloads oficiais

| Ferramenta               | Link                                           |
| ------------------------ | ---------------------------------------------- |
| MongoDB Community Server | https://www.mongodb.com/try/download/community |
| MongoDB Shell            | https://www.mongodb.com/try/download/shell     |
| MongoDB Compass          | https://www.mongodb.com/try/download/compass   |

Documentação oficial:

https://www.mongodb.com/docs/

### Verificando a instalação

Abra o PowerShell e execute:

```powershell
mongosh --version
```

Para verificar o servidor:

```powershell
mongod --version
```

Se os comandos forem reconhecidos, as ferramentas estão disponíveis no terminal.

**Atenção:** `mongod` e `mongosh` são ferramentas diferentes. O servidor pode estar instalado e funcionando mesmo que o comando `mongosh` ainda não esteja disponível.

### Verificando o serviço no Windows

```powershell
Get-Service MongoDB
```

Se estiver funcionando, o resultado deverá apresentar:

```text
Status: Running
```

Para iniciar o serviço, caso esteja parado, abra o PowerShell como administrador e execute:

```powershell
Start-Service MongoDB
```

---

# 🔌 6. Conectando ao MongoDB

Com o servidor funcionando, abra o PowerShell e execute:

```powershell
mongosh "mongodb://127.0.0.1:27017"
```

Essa conexão utiliza o MongoDB instalado localmente.

### Entendendo o endereço

| Parte      | Significado               |
| ---------- | ------------------------- |
| mongodb:// | Protocolo de conexão      |
| 127.0.0.1  | Endereço local da máquina |
| 27017      | Porta padrão do MongoDB   |

Quando a conexão funciona, o terminal apresenta algo semelhante a:

```text
test>
```

Isso significa que você já está dentro do MongoDB Shell.

---

# ⌨️ 7. Conhecendo o mongosh

Existem dois ambientes diferentes:

### PowerShell

É o terminal do Windows.

Comandos executados nele:

```powershell
mongosh --version
```

```powershell
mongosh
```

### MongoDB Shell

É o ambiente de comandos do banco de dados.

Exemplo:

```javascript
show dbs
```

```javascript
db
```

```javascript
show collections
```

**Importante:** Depois que aparecer `test>` ou o nome de outro banco seguido de `>`, você já está dentro do mongosh.

Não execute `mongosh --version` novamente dentro dele.

### Sair do mongosh

```javascript
exit
```

---

# 🗄️ 8. Criando e selecionando bancos

### Listar bancos existentes

```javascript
show dbs
```

### Selecionar um banco

```javascript
use codi_academy
```

### Verificar o banco atual

```javascript
db
```

### Criar um banco

No MongoDB, o banco é efetivamente criado quando recebe os primeiros dados.

Exemplo:

```javascript
use codi_academy
```

Depois, insira um documento:

```javascript
db.alunos.insertOne({
    nome: 'Enzzo',
    curso: 'Full Stack'
})
```

Agora execute:

```javascript
show dbs
```

O banco deverá aparecer na listagem.

---

# 📂 9. Criando coleções

Uma coleção é um agrupamento de documentos.

### Listar coleções

```javascript
show collections
```

### Criar uma coleção

```javascript
db.createCollection('alunos')
```

### Criar outra coleção

```javascript
db.createCollection('cursos')
```

### Verificar as coleções

```javascript
show collections
```

**Observação:** O MongoDB também cria uma coleção automaticamente quando você insere um documento nela pela primeira vez.

---

# 🧩 10. Documentos e tipos de dados

No MongoDB, os documentos são armazenados no formato BSON, uma representação binária semelhante ao JSON.

### Exemplo de documento

```javascript
{
  "nome": "Maraisa", // String
  "idade": 25, // Number
  "ativo": false, // Boolean
  "curso": ["js", "python"], // Array
  "endereco": {
    "cidade": "Juiz de Fora",
    "estado": "MG"
  }, // Object
  "_id": ObjectId() // ObjectId
}
```

### Principais tipos de dados

| Tipo     | Significado              | Exemplo            |
| -------- | ------------------------ | ------------------ |
| String   | Texto                    | `"Maraisa"`        |
| Number   | Número                   | `25`               |
| Boolean  | Verdadeiro ou falso      | `true`             |
| Array    | Lista de valores         | `["js", "python"]` |
| Object   | Objeto com outros campos | `{ cidade: "JF" }` |
| ObjectId | Identificador único      | `ObjectId()`       |
| Date     | Data                     | `new Date()`       |
| Null     | Valor vazio              | `null`             |

### Entendendo os tipos

**String**

```javascript
nome: 'Maraisa'
```

**Number**

```javascript
idade: 25
```

**Boolean**

```javascript
ativo: false
```

**Array**

```javascript
curso: ['js', 'python']
```

**Object**

```javascript
endereco: {
  cidade: "Juiz de Fora",
  estado: "MG"
}
```

**ObjectId**

```javascript
_id: ObjectId()
```

### Importante sobre o identificador

O MongoDB cria automaticamente um campo `_id` quando inserimos um documento sem informar esse campo.

O `_id` identifica cada documento de maneira única.

O padrão é utilizar `_id`, e não `id`.

---

# ➕ 11. Inserindo documentos

### Inserir um documento

Utilizamos `insertOne()` para inserir um documento.

```javascript
db.alunos.insertOne({
    nome: 'Maraisa',
    idade: 25,
    ativo: true,
    curso: ['js', 'python']
})
```

### Inserir vários documentos

Utilizamos `insertMany()` para inserir vários documentos de uma vez.

```javascript
db.alunos.insertMany([
    {
        nome: 'Ana',
        idade: 22,
        ativo: true
    },
    {
        nome: 'Carlos',
        idade: 28,
        ativo: false
    },
    {
        nome: 'Leonel',
        idade: 30,
        ativo: true
    }
])
```

### Resultado

O MongoDB retorna informações sobre a operação, incluindo os identificadores dos documentos inseridos.

---

# 🔍 12. Consultando documentos

Para consultar informações utilizamos `find()`.

### Consultar todos os documentos

```javascript
db.alunos.find()
```

### Consultar um documento

```javascript
db.alunos.findOne()
```

### Pesquisar pelo nome

```javascript
db.alunos.find({
    nome: 'Maraisa'
})
```

### Pesquisar pela idade

```javascript
db.alunos.find({
    idade: 25
})
```

### Pesquisar por mais de um campo

```javascript
db.alunos.find({
    nome: 'Maraisa',
    idade: 25
})
```

Nesse exemplo, as duas condições precisam ser verdadeiras.

### Exibir apenas campos específicos

O segundo argumento do `find()` permite selecionar quais campos serão exibidos.

```javascript
db.alunos.find(
    {},
    {
        nome: 1,
        idade: 1
    }
)
```

Para ocultar o identificador:

```javascript
db.alunos.find(
    {},
    {
        nome: 1,
        idade: 1,
        _id: 0
    }
)
```

---

# 🎯 13. Filtros e operadores de pesquisa

Os filtros permitem pesquisar documentos de acordo com condições específicas.

A estrutura básica é:

```javascript
db.alunos.find({
    campo: {
        operador: valor
    }
})
```

Exemplo:

```javascript
db.alunos.find({
    idade: {
        $gt: 18
    }
})
```

Nesse caso, estamos procurando alunos com idade maior que 18.

## 13.1 Operadores de comparação

| Operador | Significado                  | Exemplo                            |
| -------- | ---------------------------- | ---------------------------------- |
| `$gt`    | Maior que                    | `{ idade: { $gt: 18 } }`           |
| `$lt`    | Menor que                    | `{ idade: { $lt: 18 } }`           |
| `$gte`   | Maior ou igual               | `{ idade: { $gte: 18 } }`          |
| `$lte`   | Menor ou igual               | `{ idade: { $lte: 18 } }`          |
| `$eq`    | Igual a                      | `{ idade: { $eq: 25 } }`           |
| `$ne`    | Diferente de                 | `{ idade: { $ne: 25 } }`           |
| `$in`    | Está dentro de uma lista     | `{ idade: { $in: [18, 20, 25] } }` |
| `$nin`   | Não está dentro de uma lista | `{ idade: { $nin: [18, 20] } }`    |

### `$gt` — Greater Than (maior que)

```javascript
db.alunos.find({
    idade: { $gt: 18 }
})
```

Retorna alunos com idade superior a 18 anos.

### `$lt` — Less Than (menor que)

```javascript
db.alunos.find({
    idade: { $lt: 18 }
})
```

Retorna alunos com idade inferior a 18 anos.

### `$gte` — Greater Than or Equal (maior ou igual)

```javascript
db.alunos.find({
    idade: { $gte: 18 }
})
```

Retorna alunos com idade igual ou superior a 18 anos.

### `$lte` — Less Than or Equal (menor ou igual)

```javascript
db.alunos.find({
    idade: { $lte: 25 }
})
```

Retorna alunos com idade igual ou inferior a 25 anos.

### `$eq` — Equal (igual)

```javascript
db.alunos.find({
    idade: { $eq: 25 }
})
```

Retorna alunos com idade exatamente igual a 25.

Também podemos escrever diretamente:

```javascript
db.alunos.find({
    idade: 25
})
```

### `$ne` — Not Equal (diferente)

```javascript
db.alunos.find({
    idade: { $ne: 25 }
})
```

Retorna documentos cuja idade seja diferente de 25.

### `$in` — Dentro de uma lista

```javascript
db.alunos.find({
    idade: { $in: [18, 20, 25] }
})
```

Retorna alunos com idade 18, 20 ou 25.

### `$nin` — Fora de uma lista

```javascript
db.alunos.find({
    idade: { $nin: [18, 20] }
})
```

Retorna alunos cuja idade não seja 18 nem 20.

---

# 🧠 14. Operadores lógicos

Os operadores lógicos permitem combinar diferentes condições de pesquisa.

| Operador | Significado                                    |
| -------- | ---------------------------------------------- |
| `$and`   | Todas as condições precisam ser verdadeiras    |
| `$or`    | Pelo menos uma condição precisa ser verdadeira |
| `$not`   | Inverte uma condição                           |
| `$nor`   | Nenhuma das condições pode ser verdadeira      |

### `$and` — E

Pesquisar alunos com idade maior que 18 e menor que 30:

```javascript
db.alunos.find({
    $and: [{ idade: { $gt: 18 } }, { idade: { $lt: 30 } }]
})
```

Também podemos simplificar quando usamos condições em campos diferentes:

```javascript
db.alunos.find({
    idade: { $gt: 18 },
    ativo: true
})
```

Nesse exemplo, o aluno precisa ter mais de 18 anos e estar ativo.

### `$or` — OU

Pesquisar alunos com idade 18 ou 25:

```javascript
db.alunos.find({
    $or: [{ idade: 18 }, { idade: 25 }]
})
```

Basta uma das condições ser verdadeira.

### `$not` — NÃO

Pesquisar alunos cuja idade não seja maior que 18:

```javascript
db.alunos.find({
    idade: {
        $not: { $gt: 18 }
    }
})
```

### `$nor` — Nenhuma das condições

Pesquisar alunos que não tenham idade 18 nem 25:

```javascript
db.alunos.find({
    $nor: [{ idade: 18 }, { idade: 25 }]
})
```

---

# 🔎 15. Filtros avançados

Além dos operadores de comparação e lógica, existem outros recursos úteis para pesquisas.

### `$exists` — Verificar se um campo existe

```javascript
db.alunos.find({
    idade: { $exists: true }
})
```

Retorna documentos que possuem o campo `idade`.

Para pesquisar documentos que não possuem esse campo:

```javascript
db.alunos.find({
    idade: { $exists: false }
})
```

### `$regex` — Pesquisar textos

Pesquisar nomes que começam com a letra A:

```javascript
db.alunos.find({
    nome: { $regex: '^A' }
})
```

Ignorar diferenças entre letras maiúsculas e minúsculas:

```javascript
db.alunos.find({
    nome: {
        $regex: '^a',
        $options: 'i'
    }
})
```

Outros exemplos:

```javascript
// Nome que contém "ana"
db.alunos.find({
    nome: { $regex: 'ana', $options: 'i' }
})

// Nome que termina com "a"
db.alunos.find({
    nome: { $regex: 'a$', $options: 'i' }
})
```

### Pesquisar dentro de objetos

Se um documento possui um endereço:

```javascript
{
  nome: "Maraisa",
  endereco: {
    cidade: "Juiz de Fora",
    estado: "MG"
  }
}
```

Podemos pesquisar pela cidade:

```javascript
db.alunos.find({
    'endereco.cidade': 'Juiz de Fora'
})
```

Observe que utilizamos aspas no campo `"endereco.cidade"`.

---

# ↕️ 16. Ordenação e paginação

### `sort()` — Ordenar resultados

Ordem crescente:

```javascript
db.alunos.find().sort({
    idade: 1
})
```

Ordem decrescente:

```javascript
db.alunos.find().sort({
    idade: -1
})
```

| Valor | Significado |
| ----- | ----------- |
| `1`   | Crescente   |
| `-1`  | Decrescente |

### `limit()` — Limitar resultados

Mostrar somente os primeiros cinco documentos:

```javascript
db.alunos.find().limit(5)
```

### `skip()` — Pular resultados

Pular os cinco primeiros documentos:

```javascript
db.alunos.find().skip(5)
```

### Combinar os comandos

Exemplo: mostrar cinco alunos, começando depois dos cinco primeiros, ordenados por idade:

```javascript
db.alunos.find().sort({ idade: 1 }).skip(5).limit(5)
```

Essa combinação é muito utilizada para criar paginação em aplicações.

---

# ✏️ 17. Atualizando documentos

Para atualizar informações utilizamos `updateOne()` e `updateMany()`.

### `updateOne()` — Atualizar um documento

```javascript
db.alunos.updateOne(
    { nome: 'Maraisa' },
    {
        $set: {
            idade: 26
        }
    }
)
```

O primeiro objeto identifica o documento.

O segundo informa o que será alterado.

### `updateMany()` — Atualizar vários documentos

```javascript
db.alunos.updateMany(
    { ativo: false },
    {
        $set: {
            ativo: true
        }
    }
)
```

Atualiza todos os documentos que correspondem ao filtro.

### `$set` — Alterar um valor

```javascript
db.alunos.updateOne(
    { nome: 'Maraisa' },
    {
        $set: {
            cidade: 'Juiz de Fora'
        }
    }
)
```

### `$inc` — Incrementar um número

```javascript
db.alunos.updateOne(
    { nome: 'Maraisa' },
    {
        $inc: {
            idade: 1
        }
    }
)
```

Aumenta a idade em 1.

Também podemos diminuir:

```javascript
db.alunos.updateOne(
    { nome: 'Maraisa' },
    {
        $inc: {
            idade: -1
        }
    }
)
```

### `$unset` — Remover um campo

```javascript
db.alunos.updateOne(
    { nome: 'Maraisa' },
    {
        $unset: {
            cidade: ''
        }
    }
)
```

Remove o campo `cidade` do documento.

---

# 🗑️ 18. Excluindo documentos

**Atenção:** Os comandos desta seção podem apagar dados permanentemente.

### `deleteOne()` — Excluir um documento

```javascript
db.alunos.deleteOne({
    nome: 'Maraisa'
})
```

Exclui um documento que corresponde ao filtro.

### `deleteMany()` — Excluir vários documentos

```javascript
db.alunos.deleteMany({
    ativo: false
})
```

Exclui todos os documentos que correspondem à condição.

### `drop()` — Excluir uma coleção

```javascript
db.alunos.drop()
```

Remove a coleção inteira e seus documentos.

### `dropDatabase()` — Excluir o banco atual

```javascript
db.dropDatabase()
```

Remove o banco de dados selecionado.

**Muito cuidado:** Antes de executar comandos de exclusão, confira o banco e o filtro utilizados.

---

# 🔢 19. Contando documentos

### `countDocuments()` — Contar todos os documentos

```javascript
db.alunos.countDocuments()
```

### Contar documentos com uma condição

```javascript
db.alunos.countDocuments({
    ativo: true
})
```

### Contar alunos maiores de idade

```javascript
db.alunos.countDocuments({
    idade: { $gte: 18 }
})
```

---

# 📋 20. Trabalhando com arrays

O MongoDB permite armazenar listas dentro dos documentos.

Exemplo:

```javascript
{
  nome: "Maraisa",
  cursos: ["JavaScript", "Python", "React"]
}
```

### Pesquisar um valor dentro do array

```javascript
db.alunos.find({
    cursos: 'Python'
})
```

Retorna documentos cujo array contém `Python`.

### `$all` — Verificar se contém todos os valores

```javascript
db.alunos.find({
    cursos: {
        $all: ['JavaScript', 'Python']
    }
})
```

### `$size` — Pesquisar pelo tamanho do array

```javascript
db.alunos.find({
    cursos: {
        $size: 3
    }
})
```

Retorna documentos com arrays que possuem exatamente três elementos.

### `$push` — Adicionar um elemento

```javascript
db.alunos.updateOne(
    { nome: 'Maraisa' },
    {
        $push: {
            cursos: 'Node.js'
        }
    }
)
```

### `$pull` — Remover um elemento

```javascript
db.alunos.updateOne(
    { nome: 'Maraisa' },
    {
        $pull: {
            cursos: 'Python'
        }
    }
)
```

---

# 🆔 21. Trabalhando com ObjectId

Todo documento possui um identificador chamado `_id`.

Exemplo:

```javascript
{
  _id: ObjectId("6b0bc4346c36e1a74797ccc5"),
  nome: "Leonel"
}
```

### Pesquisar pelo identificador

```javascript
db.alunos.find({
    _id: ObjectId('6b0bc4346c36e1a74797ccc5')
})
```

### Criar um ObjectId manualmente

```javascript
ObjectId()
```

### Verificar o tipo do identificador

```javascript
typeof ObjectId()
```

**Importante:** `ObjectId()` é uma função disponível no ambiente do mongosh. Ela não faz parte do JSON puro.

---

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

# 📝 23. Exercícios práticos

Utilize os exercícios abaixo para praticar os comandos aprendidos.

### Preparando os dados

Selecione o banco:

```javascript
use codi_academy
```

Crie a coleção:

```javascript
db.createCollection('alunos')
```

Insira os documentos:

```javascript
db.alunos.insertMany([
    {
        nome: 'Maraisa',
        idade: 25,
        ativo: true,
        cursos: ['JavaScript', 'Python'],
        endereco: {
            cidade: 'Juiz de Fora',
            estado: 'MG'
        }
    },
    {
        nome: 'Ana',
        idade: 22,
        ativo: true,
        cursos: ['React', 'HTML'],
        endereco: {
            cidade: 'Rio de Janeiro',
            estado: 'RJ'
        }
    },
    {
        nome: 'Carlos',
        idade: 17,
        ativo: false,
        cursos: ['Python'],
        endereco: {
            cidade: 'São Paulo',
            estado: 'SP'
        }
    },
    {
        nome: 'Leonel',
        idade: 30,
        ativo: true,
        cursos: ['Node.js', 'MongoDB'],
        endereco: {
            cidade: 'Juiz de Fora',
            estado: 'MG'
        }
    },
    {
        nome: 'Julia',
        idade: 19,
        ativo: false,
        cursos: ['JavaScript', 'React'],
        endereco: {
            cidade: 'Belo Horizonte',
            estado: 'MG'
        }
    }
])
```

### Exercícios

**Nível 1 — Básico**

1. Mostrar todos os alunos.
2. Pesquisar somente a aluna Maraisa.
3. Pesquisar alunos com idade igual a 22.
4. Pesquisar alunos ativos.
5. Contar quantos alunos existem.

**Nível 2 — Filtros**

6. Pesquisar alunos com idade maior que 18.
7. Pesquisar alunos com idade menor que 25.
8. Pesquisar alunos com idade maior ou igual a 20.
9. Pesquisar alunos com idade diferente de 17.
10. Pesquisar alunos com idade 17, 19 ou 22.

**Nível 3 — Operadores lógicos**

11. Pesquisar alunos ativos com idade maior que 18.
12. Pesquisar alunos com idade 17 ou 30.
13. Pesquisar alunos com idade entre 18 e 25.
14. Pesquisar alunos que não sejam ativos e tenham mais de 18 anos.

**Nível 4 — Pesquisa avançada**

15. Pesquisar alunos de Juiz de Fora.
16. Pesquisar nomes que começam com a letra A.
17. Pesquisar alunos que estudam JavaScript.
18. Pesquisar alunos que estudam JavaScript e React.
19. Ordenar os alunos por idade crescente.
20. Mostrar somente os três primeiros alunos.

**Nível 5 — Atualização e exclusão**

21. Alterar a idade da Maraisa para 26.
22. Adicionar o curso MongoDB à Maraisa.
23. Alterar todos os alunos inativos para ativos.
24. Remover o curso Python de um aluno.
25. Excluir um aluno específico.

### Gabarito de alguns exercícios

**Exercício 6:**

```javascript
db.alunos.find({
    idade: { $gt: 18 }
})
```

**Exercício 11:**

```javascript
db.alunos.find({
    ativo: true,
    idade: { $gt: 18 }
})
```

**Exercício 13:**

```javascript
db.alunos.find({
    idade: {
        $gte: 18,
        $lte: 25
    }
})
```

**Exercício 15:**

```javascript
db.alunos.find({
    'endereco.cidade': 'Juiz de Fora'
})
```

**Exercício 17:**

```javascript
db.alunos.find({
    cursos: 'JavaScript'
})
```

**Exercício 19:**

```javascript
db.alunos.find().sort({
    idade: 1
})
```

**Exercício 21:**

```javascript
db.alunos.updateOne(
    { nome: 'Maraisa' },
    {
        $set: {
            idade: 26
        }
    }
)
```

---

# ⚠️ 24. Erros comuns

### 1. Comando `mongosh` não reconhecido

Erro:

```text
mongosh is not recognized
```

Possível solução:

- Verificar se o MongoDB Shell está instalado.
- Verificar se o caminho de instalação está no PATH do Windows.
- Reiniciar o terminal após a instalação.

### 2. Erro ao conectar ao MongoDB

Verifique se o serviço está funcionando:

```powershell
Get-Service MongoDB
```

Se estiver parado, abra o PowerShell como administrador:

```powershell
Start-Service MongoDB
```

### 3. Banco não aparece em `show dbs`

O MongoDB só apresenta normalmente bancos que já possuem dados armazenados.

Insira um documento:

```javascript
db.alunos.insertOne({
    nome: 'Enzzo'
})
```

### 4. Erro de sintaxe

Exemplo incorreto:

```javascript
{
  "nome: "Maraisa",
  "idade": 25
}
```

Exemplo correto:

```javascript
{
  "nome": "Maraisa",
  "idade": 25
}
```

Verifique:

- Aspas abertas e fechadas.
- Vírgulas entre os campos.
- Chaves de abertura e fechamento.
- Parênteses dos comandos.

### 5. Esquecer os parênteses do find

Incorreto:

```javascript
db.alunos.find
```

Correto:

```javascript
db.alunos.find()
```

### 6. Digitar `collections` sozinho

Incorreto:

```javascript
collections
```

Correto:

```javascript
show collections
```

---

# 🚀 25. Próximos passos

Depois de dominar os conceitos e comandos básicos, os próximos assuntos importantes para continuar estudando MongoDB são:

- Modelagem de dados.
- Relacionamentos entre documentos.
- Referências e documentos incorporados.
- Aggregation Pipeline.
- Índices e desempenho.
- Validação de documentos.
- Integração com Node.js.
- Integração com Express.
- MongoDB Atlas.
- Integração com aplicações React.

---

# 📌 Ambiente de estudos

**Curso:** Full Stack — Codi Academy

**Banco de dados:** MongoDB Community Server

**Versão do servidor:** 9.0.8

**MongoDB Shell:** 2.14.3

**Interface gráfica:** MongoDB Compass

**Sistema operacional:** Windows

**Linguagem utilizada nos exemplos:** JavaScript (mongosh)

---

<p align="center">
  Desenvolvido durante os estudos de Full Stack na Codi Academy.
  <br />
  <strong>Aprender. Praticar. Construir. Evoluir.</strong>
</p>
