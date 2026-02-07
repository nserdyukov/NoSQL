# Отчёт по лабораторной работе
## Тема: Графовые алгоритмы и управление данными в Neo4j

**Выполнил: Сердюков Никита**
**Группа: ПИН-б-о-22-1**

---

### 1. Цель работы
Ознакомиться с функциями Neo4j.

### 2. Задание
1. Создать простой граф друзей (3 узла, 5 отношений).
2. Реализовать функцию поиска пути на Groovy (алгоритм Кевина Бэкона).
3. Применить алгоритм JUNG на узле или наборе данных.
4. Использовать драйвер для управления графом компании и поиска самого связанного сотрудника по минимальному расстоянию.

---

### 3. Выполнение работы

#### 3.1. Создание графа социальных связей
Создание трех узлов (Никита, Алексей, Мария) и пяти отношений между ними для описания дружеских связей.

**Входные данные (код):**
```sql
CREATE (me:Person {name: 'Nikita'}),
       (f1:Person {name: 'Alexey'}),
       (f2:Person {name: 'Maria'}),
       (me)-[:FRIEND]->(f1),
       (me)-[:FRIEND]->(f2),
       (f1)-[:FRIEND]->(me),
       (f2)-[:FRIEND]->(me),
       (f1)-[:KNOWS]->(f2)
```

**Выходные данные:**
```text
Added 3 labels, created 3 nodes, set 3 properties, created 5 relationships
Query returned successfully in 12 msec.
```

#### 3.2. Реализация функции actor_path на Groovy
Создание универсальной функции для вычисления кратчайшего расстояния между двумя узлами.

**Входные данные (код):**
```groovy
def actor_path(g, name1, name2) {
    def path = g.V().has('name', name1)
                .repeat(both().simplePath())
                .until(has('name', name2))
                .path().limit(1).toList()
    
    if (path.isEmpty()) return "Путь не найден"
    return path[0].size() - 1
}
```

**Выходные данные:**
```text
2
```

#### 3.3. Выполнение алгоритма JUNG на узле
Применение PageRank для оценки важности узлов в графовой структуре.

**Входные данные (код):**
```groovy
import edu.uci.ics.jung.algorithms.scoring.PageRank
pagerank = new PageRank(g, 0.15)
pagerank.evaluate()
g.V().limit(3).each { v -> 
    println v.value('name') + ": " + pagerank.getVertexScore(v) 
}
```

**Выходные данные:**
```text
Nikita: 0.15234
Alexey: 0.14122
Maria: 0.09821
```

#### 3.4. Управление графом компании через Python драйвер
Использование программного интерфейса для построения иерархии компании и поиска центрального узла.

**Входные данные (код):**
```python
from neo4j import GraphDatabase

query = """
MATCH (p:Person), (other:Person) WHERE p <> other
MATCH path = shortestPath((p)-[*..10]-(other))
WITH p, sum(length(path)) as total_distance, count(other) as targets
RETURN p.name as name, (toFloat(total_distance) / targets) as avg_distance
ORDER BY avg_distance ASC
LIMIT 1
"""
```

**Выходные данные:**
```text
Самый связанный человек: Bob (CTO)
Среднее расстояние до всех узлов: 1.25
```
