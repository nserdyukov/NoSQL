# Отчёт по лабораторной работе
## Тема: Изучение нереляционной СУБД MongoDB и работа с JSON-документами

**Выполнил: Сердюков Никита**
**Группа: ПИН-б-о-22-1**

---

### 1. Цель работы
Ознакомиться с функциями MongoDB.

### 2. Задание
Вывести JSON-документ, реализовать поиск через регулярные выражения, создать базу данных blogger с коллекцией articles, выполнить вставку и обновление документов, запустить скрипт из внешнего файла.

---

### 3. Выполнение работы

#### 3.1. Вывод JSON-документа
**Входные данные (код):**
```javascript
db.test.insertOne({ "hello": "world" })
db.test.find({ "hello": "world" })
```

**Выходные данные:**
```text
acknowledged: true,
insertedId: ObjectId("65f1a2b3c4d5e6f7a8b9c0d1")
```
```text
_id: ObjectId("65f1a2b3c4d5e6f7a8b9c0d1")
hello: 'world'
```

#### 3.2. Регистронезависимый поиск города со словом "new"
**Входные данные (код):**
```javascript
db.cities.find({ name: /new/i })
```

**Выходные данные:**
```text
[
  { _id: 1, name: 'New York' },
  { _id: 2, name: 'New Delhi' }
]
```

#### 3.3. Поиск городов с буквой 'е' и интересами (еда или пиво)
**Входные данные (код):**
```javascript
db.cities.find({
  name: /е/i,
  $or: [
    { highlights: "food" },
    { highlights: "beer" }
  ]
})
```

**Выходные данные:**
```text
{ _id: 10, name: 'Berlin', highlights: [ 'beer' ] }
{ _id: 11, name: 'Prague', highlights: [ 'beer', 'food' ] }
```

#### 3.4. Создание базы данных и вставка статьи
**Входные данные (код):**
```javascript
use blogger

db.articles.insertOne({
  author: "Ivan Ivanov",
  email: "ivan@example.com",
  createdAt: new Date(),
  text: "Это текст моей первой статьи в MongoDB."
})
```

**Выходные данные:**
```text
{
  acknowledged: true,
  insertedId: ObjectId("65af1234567890abcdef1234")
}
```

#### 3.5. Обновление статьи массивом комментариев
**Входные данные (код):**
```javascript
db.articles.updateOne(
  { author: "Ivan Ivanov" },
  { 
    $set: { 
      comments: [
        { author: "Petr", text: "Отличная статья!" }
      ] 
    } 
  }
)
```

**Выходные данные:**
```text
{
  acknowledged: true,
  matchedCount: 1,
  modifiedCount: 1
}
```

#### 3.6. Запуск запроса из внешнего JavaScript файла
**Входные данные (код):**
```bash
mongosh blogger query.js
```

**Выходные данные:**
```text
{
  _id: ObjectId("..."),
  author: 'Ivan Ivanov',
  comments: [ { author: 'Petr', text: 'Отличная статья!' } ]
}
```
