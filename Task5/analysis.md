|Ресурс|Описание|Тип связи|
|:-:|:-:|:-:|
|clients/{id}|Основная сущность - клиент|Главная сущность|
|clients/{id}/documents|Документы клиента|Один-ко-многим|
|clients/{id}/relatives|Родственники клиента|Один-ко-многим|

**Основные сущности graphql**
- Client: id, name, age (связи documents, relatives)
- Document: id, type, number, issueDate, expiryDate
- Relative: id, relationType, name, age

**Схема graphql**

schema {
  query: Query
}

type Query {
  client(id: ID!): Client
  clientDocuments(id: ID!): [Document]
  clientRelatives(id: ID!): [Relative]
}

type Client {
  id: ID!
  name: String
  age: Int

  documents: [Document]
  relatives: [Relative]
}

type Document {
  id: ID!
  type: String
  number: String
  issueDate: String
  expiryDate: String
}

type Relative {
  id: ID!
  relationType: String
  name: String
  age: Int
}

**Пример**

query {
  client(id: "123") {
    name
    documents {
      type
      number
    }
    relatives {
      name
      relationType
    }
  }
}

**Ответ**
{
  "data": {
    "client": {
      "name": "Иван Иванов",
      "documents": [
        { "type": "passport", "number": "123456" }
      ],
      "relatives": [
        { "name": "Мария Иванова", "relationType": "wife" }
      ]
    }
  }
}

**Покрытие существующих операций**

*Один вызов вместо трех:*

query GetClientFull($id: ID!) {
  client(id: $id) {
    id
    name
    age
    documents {
      id
      type
      number
      issueDate
      expiryDate
    }
    relatives {
      id
      relationType
      name
      age
    }
  }
}

*Через связь от клиента:*

query GetClientRelatives($id: ID!) {
  client(id: $id) {
    id
    relatives {
      id
      relationType
      name
      age
    }
  }
}

*Возвращение документов клиента:*

query GetClientDocuments($id: ID!) {
  client(id: $id) {
    id
    documents {
      id
      type
      number
      issueDate
      expiryDate
    }
  }
}

*Возвращение родственников:*

query GetClientRelatives($id: ID!) {
  client(id: $id) {
    id
    relatives {
      id
      relationType
      name
      age
    }
  }
}
