# Task5 - Проектирование GraphQL API

## Анализ REST API

В исходном контракте есть 3 запроса:

- `GET /clients/{id}` - получить основную информацию о клиенте
- `GET /clients/{id}/documents` - получить документы клиента
- `GET /clients/{id}/relatives` - получить родственников клиента

Проблема такого подхода в том, что для одного сценария часто нужно несколько частей карточки клиента сразу. Из-за этого приходится делать несколько REST-запросов.

## GraphQL-схема

Схема находится в файле [schema.graphql](./schema.graphql).

В GraphQL я оставил один основной запрос:

- `client(id: ID!): Client`

У сущности `Client` есть поля:

- `id`
- `name`
- `age`
- `documents`
- `relatives`

Также есть отдельные сущности:

- `Document`
- `Relative`

## Какие операции покрывает GraphQL

Запрос `client(id: ID!)` покрывает все операции REST API.

Пример получения основной информации о клиенте:

```graphql
query {
  client(id: "123") {
    id
    name
    age
  }
}
```

Пример получения документов:

```graphql
query {
  client(id: "123") {
    documents {
      id
      type
      number
    }
  }
}
```

Пример получения данных в одном запросе:

```graphql
query {
  client(id: "123") {
    id
    name
    documents {
      id
      type
    }
    relatives {
      id
      relationType
      name
    }
  }
}
```
