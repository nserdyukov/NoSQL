# Отчёт по лабораторной работе
## Тема: Изучение системных каталогов и модификация таблиц в PostgreSQL

**Выполнил: Сердюков Никита**
**Группа: ПИН-б-о-22-1**

---

### 1. Цель работы
Ознакомиться с функциями PostgreSQL.

### 2. Задание
Получить представление о метаданных, написать запрос, который найдет название страны, где проходит мероприятие ‘Fight club’, изменить таблицу venues.

---

### 3. Выполнение работы

#### 3.1. Выбор созданных таблиц из pg_class
Для ознакомления со сведениями об объектах базы данных был произведен запрос к системному каталогу pg_class с фильтрацией по конкретным именам таблиц.

**Входные данные (код):**
```sql
SELECT relname, relkind, reltuples, relpages
FROM pg_class
WHERE relkind = 'r' AND relname IN ('countries', 'cities', 'venues', 'events');
```

**Выходные данные:**
```text
 relname   | relkind | reltuples | relpages 
-----------+---------+-----------+----------
 countries | r       |        -1 |        0
 cities    | r       |        -1 |        0
 venues    | r       |        -1 |        0
 events    | r       |        -1 |        0
(4 rows)
```

#### 3.2. Найти страну, где проходит мероприятие "Fight Club"
Для идентификации государства, в котором проводится событие "Fight Club", был написан поисковый запрос, объединяющий данные из четырех связанных таблиц.

**Входные данные (код):**
```sql
SELECT c.country_name
FROM events e
JOIN venues v ON e.venue_id = v.venue_id
JOIN cities ci ON v.postal_code = ci.postal_code AND v.country_code = ci.country_code
JOIN countries c ON ci.country_code = c.country_code
WHERE e.title = 'Fight Club';
```

**Выходные данные:**
```text
 country_name  
---------------
 United States
(1 row)
```

#### 3.3. Добавить колонку active в таблицу venues
С целью модификации текущей структуры базы данных была выполнена команда для внедрения дополнительного столбца active в таблицу площадок.

**Входные данные (код):**
```sql
ALTER TABLE venues
ADD COLUMN active BOOLEAN DEFAULT TRUE;
```

**Выходные данные:**
```text
ALTER TABLE

Query returned successfully in 43 msec.
```

---

### 4. Выводы
В процессе выполнения работы были изучены механизмы извлечения метаданных PostgreSQL. Успешно реализован алгоритм поиска информации о стране проведения мероприятия ‘Fight club’ через объединение таблиц, а также произведена программная модификация таблицы venues.
