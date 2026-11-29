# 🍃 MongoDB — Estudos Full Stack | Codi Academy

Repositório dedicado aos meus estudos de MongoDB durante o curso Full Stack da Codi Academy.

Aqui estão documentados os conceitos fundamentais, instalação, configuração do ambiente, comandos do MongoDB Shell (mongosh), criação de bancos de dados, coleções, documentos e operações CRUD.

O objetivo é aprender na prática como armazenar, consultar, atualizar e excluir dados utilizando MongoDB.

---

# 📚 SUMÁRIO

1. [O que é MongoDB?](#-o-que-é-mongodb)
2. [SQL x NoSQL](#-sql-x-nosql)
3. [Entendendo a estrutura do MongoDB](#-entendendo-a-estrutura-do-mongodb)
4. [Cluster, Database, Collection e Document](#-cluster-database-collection-e-document)
5. [Ferramentas do MongoDB](#-ferramentas-do-mongodb)
6. [Instalação e configuração](#-instalação-e-configuração)
7. [Conectando ao MongoDB](#-conectando-ao-mongodb)
8. [Primeiros comandos](#-primeiros-comandos)
9. [Criando bancos e coleções](#-criando-bancos-e-coleções)
10. [Inserindo documentos](#-inserindo-documentos)
11. [Consultando dados](#-consultando-dados)
12. [Atualizando documentos](#-atualizando-documentos)
13. [Excluindo documentos](#-excluindo-documentos)
14. [Tipos de dados](#-tipos-de-dados)
15. [Entendendo o campo \_id e ObjectId](#-entendendo-o-campo-_id-e-objectid)
16. [Comandos para o dia a dia](#-comandos-para-o-dia-a-dia)
17. [Exercícios práticos](#-exercícios-práticos)
18. [Erros comuns](#-erros-comuns)

---

# 🍃 O QUE É MONGODB?

MongoDB é um banco de dados NoSQL orientado a documentos.

Diferentemente dos bancos relacionais tradicionais, que organizam informações em tabelas e linhas, o MongoDB armazena os dados em documentos no formato BSON.

BSON significa Binary JSON. É um formato binário semelhante ao JSON, que também permite armazenar tipos de dados específicos, como datas e ObjectId.

### Exemplo de documento MongoDB:

```json
{
    "nome": "Enzzo",
    "idade": 26,
    "curso": "Full Stack",
    "cidade": "Juiz de Fora"
}
```

Cada documento representa um registro com informações organizadas em campos e valores.

### Onde o MongoDB é utilizado?

- Aplicações web.
- Aplicativos mobile.
- Sistemas de gerenciamento.
- Plataformas SaaS.
- APIs com Node.js.
- Sistemas de usuários e autenticação.
- Aplicações que trabalham com grandes volumes de dados.

---

# 🔄 SQL x NoSQL

Existem diferentes maneiras de organizar informações em bancos de dados.

| SQL                           | NoSQL                   |
| ----------------------------- | ----------------------- |
| Organizado em tabelas         | Organizado em coleções  |
| Registros em linhas           | Registros em documentos |
| Colunas                       | Campos                  |
| Estrutura geralmente definida | Estrutura flexível      |
| Exemplo: MySQL                | Exemplo: MongoDB        |

### Exemplo SQL

| id  | nome  | idade |
| --- | ----- | ----- |
| 1   | Enzzo | 26    |
| 2   | Ana   | 22    |

### Exemplo MongoDB

```json
[
    {
        "nome": "Enzzo",
        "idade": 26
    },
    {
        "nome": "Ana",
        "idade": 22
    }
]
```

No MongoDB, documentos de uma mesma coleção podem ter campos diferentes, embora seja importante manter uma estrutura organizada na aplicação.

---

# 🧠 ENTENDENDO A ESTRUTURA DO MONGODB

Antes de começar a utilizar os comandos, é importante entender como as informações são organizadas.

A hierarquia básica é:

```text
CLUSTER / DEPLOYMENT
       |
       |
   DATABASE
       |
       |
   COLLECTION
       |
       |
   DOCUMENT
       |
       |
     FIELDS
```

Vamos entender cada parte.

## 1. Cluster / Deployment

É a infraestrutura ou ambiente onde o banco de dados está hospedado.

Um cluster pode ser composto por um ou vários servidores, dependendo da arquitetura.

Exemplos:

- MongoDB Atlas: cluster hospedado na nuvem.
- MongoDB local: servidor instalado no próprio computador.

No meu computador, utilizo um servidor MongoDB local.

## 2. Database (Banco de dados)

É um espaço que organiza diferentes coleções.

Exemplo:

```text
codi_academy
```

Dentro desse banco podemos ter:

```text
codi_academy
    |
    |--- alunos
    |
    |--- cursos
    |
    |--- professores
    |
    |--- matriculas
```

Cada coleção guarda documentos relacionados a determinado assunto.

## 3. Collection (Coleção)

É um agrupamento de documentos.

É semelhante a uma tabela em bancos SQL, mas possui maior flexibilidade de estrutura.

Exemplos:

```text
alunos
cursos
professores
produtos
clientes
```

Uma coleção chamada `alunos` pode armazenar vários documentos de alunos.

## 4. Document (Documento)

É o registro individual armazenado dentro de uma coleção.

Exemplo:

```json
{
    "nome": "Enzzo",
    "idade": 26,
    "curso": "Full Stack"
}
```

Cada documento pode possuir diferentes informações.

## 5. Fields (Campos)

São as propriedades que existem dentro de um documento.

No exemplo:

```json
{
    "nome": "Enzzo",
    "idade": 26,
    "curso": "Full Stack"
}
```

Temos três campos:

- nome
- idade
- curso

Cada campo possui um valor.

### Resumo das diferenças

| Conceito   | Significado                  | Exemplo        |
| ---------- | ---------------------------- | -------------- |
| Cluster    | Infraestrutura do banco      | MongoDB Atlas  |
| Server     | Processo que executa o banco | mongod         |
| Database   | Banco de dados               | codi_academy   |
| Collection | Agrupamento de documentos    | alunos         |
| Document   | Registro individual          | Dados do Enzzo |
| Field      | Campo de informação          | nome           |
| Value      | Valor do campo               | "Enzzo"        |

**Importante:** Cluster não é sinônimo de Database. Um cluster pode hospedar diversos bancos de dados, e cada banco pode possuir diversas coleções.

---

# 🛠️ FERRAMENTAS DO MONGODB

O MongoDB possui ferramentas diferentes, cada uma com uma finalidade.

## MongoDB Server

É o servidor responsável por armazenar e gerenciar os dados.

Seu executável principal é:

```text
mongod
```

No meu computador, está instalado em:

```text
C:\Program Files\MongoDB\Server\9.0\bin\mongod.exe
```

## MongoDB Shell (mongosh)

É o terminal interativo utilizado para executar comandos no banco.

Exemplo:

```powershell
mongosh
```

Através dele podemos criar bancos, inserir documentos, consultar informações e muito mais.

## MongoDB Compass

É a interface gráfica do MongoDB.

Permite visualizar:

- Bancos de dados.
- Coleções.
- Documentos.
- Campos.
- Índices.
- Consultas.

O Compass facilita a visualização das informações sem precisar executar todos os comandos pelo terminal.

---

# 💻 INSTALAÇÃO E CONFIGURAÇÃO

Para trabalhar com MongoDB no Windows, precisamos conhecer três componentes:

1. MongoDB Server.
2. MongoDB Shell.
3. MongoDB Compass.

Eles possuem funções diferentes e podem ser instalados separadamente.

## 1. MongoDB Community Server

Download oficial:

https://www.mongodb.com/try/download/community

Selecione:

- Platform: Windows.
- Package: MSI.
- Version: versão estável disponível.

Durante a instalação, configure o MongoDB como serviço do Windows.

O serviço permite que o banco seja iniciado automaticamente.

## 2. MongoDB Shell (mongosh)

O Shell precisa ser instalado separadamente quando não estiver incluído na instalação do servidor.

Download oficial:

https://www.mongodb.com/try/download/shell

Selecione:

- Platform: Windows x64 (10+).
- Package: MSI.
- Version: versão estável disponível.

Depois da instalação, feche e abra novamente o terminal.

Teste:

```powershell
mongosh --version
```

Resultado esperado:

```text
2.14.3
```

A versão pode ser diferente dependendo da instalação.

Documentação oficial:

https://www.mongodb.com/docs/mongodb-shell/install/

## 3. MongoDB Compass

Download oficial:

https://www.mongodb.com/try/download/compass

É o aplicativo visual para administrar os bancos.

## 4. Verificando a instalação

No PowerShell:

```powershell
where.exe mongod
```

Localiza o executável do servidor no PATH.

```powershell
where.exe mongosh
```

Localiza o executável do Shell no PATH.

```powershell
mongosh --version
```

Mostra a versão do MongoDB Shell.

---

# 🔌 CONECTANDO AO MONGODB

Depois de instalar os componentes, precisamos conectar ao servidor.

## 1. Verificar se o serviço está funcionando

No PowerShell:

```powershell
Get-Service MongoDB
```

Se aparecer:

```text
Status: Running
```

Significa que o serviço está em execução.

Para iniciar o serviço, caso esteja parado, abra o PowerShell como administrador e execute:

```powershell
net start MongoDB
```

Não é necessário iniciar novamente se ele já estiver rodando.

## 2. Entrar no MongoDB Shell

No PowerShell:

```powershell
mongosh
```

Ou utilizando o endereço local:

```powershell
mongosh "mongodb://127.0.0.1:27017"
```

Endereço padrão do MongoDB local:

```text
mongodb://127.0.0.1:27017
```

## 3. Identificando que estamos conectados

Quando a conexão funcionar, aparecerá algo semelhante a:

```text
Using MongoDB: 9.0.8
Using Mongosh: 2.14.3

test>
```

O prompt `test>` indica que estamos dentro do MongoDB Shell, utilizando o banco `test`.

---

# ⚠️ POWERSHELL X MONGOSH

Uma diferença muito importante durante as aulas!

Existem dois ambientes diferentes.

## PowerShell

É o terminal do Windows.

É nele que executamos:

```powershell
mongosh --version
```

```powershell
mongosh
```

## MongoDB Shell

É o ambiente interativo do banco de dados.

Quando aparece:

```text
test>
```

ou:

```text
codi_academy>
```

Significa que já estamos dentro do MongoDB.

Nesse ambiente executamos:

```javascript
show dbs
```

```javascript
show collections
```

```javascript
db.alunos.find()
```

### Erro comum

Não execute:

```javascript
mongosh --version
```

dentro do MongoDB Shell.

Isso pode gerar:

```text
ReferenceError: mongosh is not defined
```

O comando `mongosh` serve para abrir o Shell pelo PowerShell. Não é um comando interno para executar depois que já estamos conectados.

---

# 🧪 PRIMEIROS COMANDOS

Agora vamos conhecer os principais comandos.

## 1. Listar bancos de dados

```javascript
show dbs
```

Mostra os bancos de dados que possuem dados armazenados.

Exemplo:

```text
admin
config
local
test
```

## 2. Selecionar um banco

```javascript
use codi_academy
```

Seleciona o banco chamado `codi_academy`.

Se ele não existir, será criado quando receber sua primeira gravação.

## 3. Descobrir o banco atual

```javascript
db
```

Mostra o nome do banco selecionado.

## 4. Listar coleções

```javascript
show collections
```

Mostra as coleções existentes no banco atual.

## 5. Ver informações do banco

```javascript
db.stats()
```

Exibe estatísticas do banco selecionado.

## 6. Limpar o terminal

```javascript
cls
```

Limpa a tela do terminal em ambientes Windows compatíveis.

---

# 🏗️ CRIANDO BANCOS E COLEÇÕES

## Criando um banco

```javascript
use codi_academy
```

Esse comando seleciona o banco.

Importante: o MongoDB não precisa criar fisicamente o banco imediatamente. Ele passa a aparecer em `show dbs` após receber dados.

## Criando uma coleção manualmente

```javascript
db.createCollection('alunos')
```

Cria uma coleção chamada `alunos`.

Resultado esperado:

```javascript
{
    ok: 1
}
```

## Criando outra coleção

```javascript
db.createCollection('cursos')
```

Agora temos duas coleções:

```text
codi_academy
    |
    |--- alunos
    |
    |--- cursos
```

## Criando uma coleção automaticamente

Também podemos criar uma coleção simplesmente inserindo um documento:

```javascript
db.professores.insertOne({
    nome: 'Carlos'
})
```

Se a coleção `professores` não existir, o MongoDB poderá criá-la automaticamente durante a inserção.

---

# 📥 INSERINDO DOCUMENTOS

Inserir documentos significa armazenar registros dentro de uma coleção.

## 1. Inserindo um aluno

```javascript
db.alunos.insertOne({
    nome: 'Leonel'
})
```

O comando `insertOne()` insere um único documento.

## 2. Inserindo um aluno com mais informações

```javascript
db.alunos.insertOne({
    nome: 'Ana Silva',
    idade: 22,
    curso: 'Full-Stack',
    cidade: 'Juiz de Fora'
})
```

Agora temos mais campos dentro do documento.

## 3. Inserindo vários documentos

```javascript
db.alunos.insertMany([
    {
        nome: 'Enzzo',
        idade: 26,
        curso: 'Full Stack'
    },
    {
        nome: 'Leonel',
        idade: 25,
        curso: 'Full Stack'
    },
    {
        nome: 'Ana',
        idade: 22,
        curso: 'Data Science'
    }
])
```

O método `insertMany()` permite inserir vários documentos de uma vez.

## 4. Inserindo cursos

```javascript
db.cursos.insertOne({
    curso: 'Full-Stack',
    duracao: '12 meses',
    modalidade: 'online',
    instituicao: 'Codi Academy'
})
```

Outro exemplo:

```javascript
db.cursos.insertOne({
    curso: 'Data Science',
    duracao: '6 meses',
    modalidade: 'online',
    instituicao: 'Codi Academy'
})
```

---

# 🔍 CONSULTANDO DADOS

Consultar significa buscar informações armazenadas no banco.

## 1. Consultar todos os alunos

```javascript
db.alunos.find()
```

Retorna todos os documentos da coleção `alunos`.

## 2. Consultar um único aluno

```javascript
db.alunos.findOne()
```

Retorna um documento que corresponda à consulta.

## 3. Consultar por nome

```javascript
db.alunos.find({
    nome: 'Leonel'
})
```

Retorna documentos cujo campo `nome` seja igual a `Leonel`.

## 4. Consultar por idade

```javascript
db.alunos.find({
    idade: 22
})
```

Busca alunos com idade igual a 22.

## 5. Consultar por cidade

```javascript
db.alunos.find({
    cidade: 'Juiz de Fora'
})
```

## 6. Consultar usando mais de uma condição

```javascript
db.alunos.find({
    cidade: 'Juiz de Fora',
    idade: 22
})
```

Quando colocamos várias condições no mesmo filtro, o MongoDB utiliza AND entre elas.

## 7. Contar documentos

```javascript
db.alunos.countDocuments()
```

Retorna a quantidade de documentos da coleção.

Também podemos contar documentos com um filtro:

```javascript
db.alunos.countDocuments({
    curso: 'Full Stack'
})
```

## 8. Ordenar resultados

```javascript
db.alunos.find().sort({
    nome: 1
})
```

Ordena pelo nome em ordem crescente.

```javascript
db.alunos.find().sort({
    nome: -1
})
```

Ordena em ordem decrescente.

## 9. Limitar resultados

```javascript
db.alunos.find().limit(2)
```

Retorna no máximo dois documentos.

## 10. Pular resultados

```javascript
db.alunos.find().skip(2)
```

Ignora os dois primeiros documentos.

Muito utilizado em paginação.

---

# ✏️ ATUALIZANDO DOCUMENTOS

Para alterar informações utilizamos `updateOne()` ou `updateMany()`.

## 1. Atualizar um aluno

```javascript
db.alunos.updateOne(
    { nome: 'Leonel' },
    {
        $set: {
            idade: 26
        }
    }
)
```

Explicação:

- `updateOne()`: atualiza um documento.
- `{ nome: "Leonel" }`: localiza o documento.
- `$set`: define ou altera um campo.
- `idade: 26`: novo valor.

## 2. Atualizar o curso de um aluno

```javascript
db.alunos.updateOne(
    { nome: 'Enzzo' },
    {
        $set: {
            curso: 'Desenvolvimento Full Stack'
        }
    }
)
```

## 3. Atualizar vários documentos

```javascript
db.alunos.updateMany(
    { curso: 'Full Stack' },
    {
        $set: {
            ativo: true
        }
    }
)
```

Atualiza todos os documentos que correspondem ao filtro.

## 4. Incrementar um número

```javascript
db.alunos.updateOne(
    { nome: 'Enzzo' },
    {
        $inc: {
            idade: 1
        }
    }
)
```

O operador `$inc` incrementa o valor numérico.

---

# 🗑️ EXCLUINDO DOCUMENTOS

## 1. Excluir um documento

```javascript
db.alunos.deleteOne({
    nome: 'Leonel'
})
```

Remove o primeiro documento que corresponder ao filtro.

## 2. Excluir vários documentos

```javascript
db.alunos.deleteMany({
    cidade: 'Juiz de Fora'
})
```

Remove todos os documentos que correspondem à condição.

## 3. Excluir todos os documentos de uma coleção

```javascript
db.alunos.deleteMany({})
```

Atenção: remove todos os documentos da coleção, mas mantém a coleção.

## 4. Excluir uma coleção inteira

```javascript
db.alunos.drop()
```

Remove a coleção e seus documentos.

## 5. Excluir um banco inteiro

```javascript
db.dropDatabase()
```

Remove o banco de dados atualmente selecionado.

**Cuidado:** esses comandos são destrutivos. Utilize apenas em exercícios ou ambientes nos quais você possa perder os dados.

---

# 🧩 TIPOS DE DADOS

O MongoDB permite armazenar diferentes tipos de informações.

| Tipo     | Exemplo                      |
| -------- | ---------------------------- |
| String   | `"Enzzo"`                    |
| Number   | `26`                         |
| Boolean  | `true`                       |
| Array    | `["React", "Node"]`          |
| Object   | `{ cidade: "Juiz de Fora" }` |
| Date     | `new Date()`                 |
| Null     | `null`                       |
| ObjectId | `ObjectId()`                 |

### Exemplo completo:

```javascript
db.alunos.insertOne({
    nome: 'Enzzo',
    idade: 26,
    ativo: true,
    cidade: 'Juiz de Fora',
    tecnologias: ['JavaScript', 'React', 'Node.js'],
    endereco: {
        estado: 'Minas Gerais',
        pais: 'Brasil'
    },
    cadastro: new Date(),
    observacao: null
})
```

Esse documento demonstra como armazenar informações de diferentes tipos.

---

# 🆔 ENTENDENDO O CAMPO \_id E ObjectId

Todo documento MongoDB possui um identificador único chamado `_id`.

Exemplo:

```javascript
{
  _id: ObjectId("6b0bc4346c36e1a74797ccc5"),
  nome: "Leonel"
}
```

O MongoDB cria automaticamente o campo `_id` quando ele não é informado na inserção.

### O que é ObjectId?

É um tipo de identificador utilizado pelo MongoDB.

Ele permite identificar individualmente cada documento.

### Consultando pelo ID

```javascript
db.alunos.findOne({
    _id: ObjectId('6b0bc4346c36e1a74797ccc5')
})
```

O valor precisa corresponder ao ID real do documento.

---

# 📌 COMANDOS PARA O DIA A DIA

| Comando                 | Função                     |
| ----------------------- | -------------------------- |
| `show dbs`              | Lista bancos               |
| `use nomeBanco`         | Seleciona um banco         |
| `db`                    | Mostra o banco atual       |
| `show collections`      | Lista coleções             |
| `db.createCollection()` | Cria coleção               |
| `insertOne()`           | Insere um documento        |
| `insertMany()`          | Insere vários documentos   |
| `find()`                | Consulta documentos        |
| `findOne()`             | Consulta um documento      |
| `countDocuments()`      | Conta documentos           |
| `updateOne()`           | Atualiza um documento      |
| `updateMany()`          | Atualiza vários documentos |
| `deleteOne()`           | Exclui um documento        |
| `deleteMany()`          | Exclui vários documentos   |
| `drop()`                | Exclui uma coleção         |
| `dropDatabase()`        | Exclui o banco atual       |
| `db.stats()`            | Exibe estatísticas         |
| `exit`                  | Sai do MongoDB Shell       |

---

# 🧪 EXERCÍCIOS PRÁTICOS

## Exercício 1 — Criar um banco de dados

```javascript
use codi_academy
```

Objetivo: selecionar o banco utilizado durante as aulas.

## Exercício 2 — Criar coleções

```javascript
db.createCollection('alunos')
db.createCollection('cursos')
db.createCollection('professores')
```

Objetivo: organizar as informações por categoria.

## Exercício 3 — Inserir alunos

```javascript
db.alunos.insertMany([
    {
        nome: 'Enzzo',
        idade: 26,
        curso: 'Full Stack',
        cidade: 'Juiz de Fora'
    },
    {
        nome: 'Leonel',
        idade: 25,
        curso: 'Full Stack',
        cidade: 'Juiz de Fora'
    },
    {
        nome: 'Ana Silva',
        idade: 22,
        curso: 'Data Science',
        cidade: 'São Paulo'
    }
])
```

## Exercício 4 — Consultar alunos

```javascript
db.alunos.find()
```

Objetivo: visualizar todos os registros.

## Exercício 5 — Buscar um aluno específico

```javascript
db.alunos.find({
    nome: 'Enzzo'
})
```

Objetivo: localizar um documento por nome.

## Exercício 6 — Atualizar um aluno

```javascript
db.alunos.updateOne(
    { nome: 'Enzzo' },
    {
        $set: {
            curso: 'Full Stack Developer'
        }
    }
)
```

Objetivo: alterar uma informação existente.

## Exercício 7 — Excluir um aluno

```javascript
db.alunos.deleteOne({
    nome: 'Leonel'
})
```

Objetivo: remover um registro específico.

---

# ⚠️ ERROS COMUNS E SOLUÇÕES

## Erro 1 — mongosh não é reconhecido

Mensagem:

```text
mongosh não é reconhecido como comando
```

Possível motivo:

O MongoDB Shell não está instalado ou não foi adicionado ao PATH.

Solução:

- Instalar o MongoDB Shell.
- Reiniciar o terminal.
- Executar `mongosh --version`.

## Erro 2 — ReferenceError: mongosh is not defined

Motivo:

Você está tentando executar `mongosh` dentro do próprio MongoDB Shell.

Solução:

Saia com:

```javascript
exit
```

Depois execute no PowerShell:

```powershell
mongosh
```

## Erro 3 — SyntaxError: Missing semicolon

Pode acontecer ao digitar comandos do PowerShell dentro do MongoDB Shell ou utilizar sintaxe incorreta.

Confira se você está no ambiente correto.

## Erro 4 — Não aparece o banco em show dbs

Motivo:

O banco pode ter sido selecionado com `use`, mas ainda não recebeu nenhum dado.

Solução:

Insira um documento:

```javascript
db.alunos.insertOne({
    nome: 'Enzzo'
})
```

Depois:

```javascript
show dbs
```

## Erro 5 — collections is not defined

Motivo:

O comando foi digitado incorretamente.

Solução:

```javascript
show collections
```

## Erro 6 — db.alunos.find mostra uma função

Motivo:

Foi digitado:

```javascript
db.alunos.find
```

Esse comando referencia a função, mas não a executa.

Solução:

```javascript
db.alunos.find()
```

Os parênteses executam a função.

---

# 📊 MEU AMBIENTE DE DESENVOLVIMENTO

Configuração utilizada durante as aulas:

| Ferramenta          | Versão / Informação |
| ------------------- | ------------------- |
| Sistema operacional | Windows             |
| Terminal            | Windows PowerShell  |
| MongoDB Server      | 9.0.8               |
| MongoDB Shell       | 2.14.3              |
| MongoDB Compass     | Instalado           |
| Endereço local      | 127.0.0.1:27017     |
| Curso               | Full Stack          |
| Instituição         | Codi Academy        |

### Banco de estudos

```text
codi_academy
```

### Coleções criadas

```text
alunos
cursos
```

### Exemplos de documentos estudados

Aluno:

```json
{
    "nome": "Leonel"
}
```

Aluna:

```json
{
    "nome": "Ana Silva",
    "idade": 22,
    "curso": "Full-Stack",
    "cidade": "Juiz de Fora"
}
```

Curso:

```json
{
    "curso": "Data Science",
    "duracao": "6 meses",
    "modalidade": "online",
    "instituicao": "codi academy"
}
```

---

# 🎯 OBJETIVO DOS ESTUDOS

Desenvolver conhecimento prático em bancos de dados NoSQL, compreendendo a estrutura do MongoDB e aprendendo a manipular informações por meio de comandos.

Próximas etapas de aprendizado:

- Consultas avançadas.
- Operadores de comparação.
- Filtros e ordenação.
- Arrays e documentos aninhados.
- Índices.
- Relacionamento entre documentos.
- Node.js com MongoDB.
- Mongoose.
- Integração com APIs.

---

# 🔗 DOCUMENTAÇÃO OFICIAL

- MongoDB: https://www.mongodb.com/
- MongoDB Community Server: https://www.mongodb.com/try/download/community
- MongoDB Shell: https://www.mongodb.com/try/download/shell
- MongoDB Compass: https://www.mongodb.com/try/download/compass
- MongoDB Manual: https://www.mongodb.com/docs/manual/
- MongoDB Shell Documentation: https://www.mongodb.com/docs/mongodb-shell/

---

**Estudos em andamento — Full Stack | Codi Academy**

Aprender. Praticar. Construir. Evoluir. 🚀
