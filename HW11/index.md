### Налить данные в таблицу ticket
```sql
SELECT 'actor' as table_name, count(*) FROM actor
UNION ALL SELECT 'film', count(*) FROM film
UNION ALL SELECT 'hall', count(*) FROM hall
UNION ALL SELECT 'human', count(*) FROM human
UNION ALL SELECT 'session_', count(*) FROM session_
UNION ALL SELECT 'ticket', count(*) FROM ticket;
```
![alt text](image.png)

### Выполняем 4 запроса

1. Оператор >
```sql
EXPLAIN (ANALYZE, BUFFERS) 
SELECT * FROM ticket WHERE sale_date > '2023-12-20'
```
![alt text](image-1.png)
Без индекса: База данных выполнит Seq Scan (последовательное сканирование). Она прочитает все 300 000 строк, чтобы найти последние 1000. Время будет высоким, буферов прочитано много.

```sql
CREATE INDEX idx_ticket_sale_date_btree ON ticket USING btree (sale_date);
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM ticket WHERE sale_date > '2023-12-20';
```
![alt text](image-2.png)
С индексом B-Tree: Создаем CREATE INDEX idx_ticket_sale_date_btree ON ticket USING btree (sale_date);. Планировщик использует Index Scan. Он быстро найдет нужный диапазон и прочитает только нужные страницы.

С индексом Hash: Hash-индексы не поддерживают операторы сравнения > или <. Если попытаться создать CREATE INDEX idx_sale_date_hash ON ticket USING hash (sale_date);, планировщик его проигнорирует и снова сделает Seq Scan


2. Оператор =
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM ticket WHERE human_id = 16;
```
![alt text](image-3.png)
Без индекса: База данных выполнит Seq Scan (последовательное сканирование). Полный перебор таблицы.

```sql
CREATE INDEX idx_ticket_human_btree ON ticket USING btree (human_id);
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM ticket WHERE human_id = 16;
```
![alt text](image-4.png)
С индексом B-Tree: Создаем CREATE INDEX idx_ticket_sale_date_btree ON ticket USING btree (sale_date);. Планировщик использует Index Scan. Мгновенный поиск.

```sql
CREATE INDEX idx_ticket_human_hash ON ticket USING hash (human_id);
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM ticket WHERE human_id = 16;
```
![alt text](image-5.png)
С индексом Hash: Hash-индекс работает для = так же быстро, как и B-Tree. Чуть быстрее.


3. Оператор %like
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM human WHERE fio LIKE 'Клиент 2999%';
```
![alt text](image-6.png)
Без индекса: База данных выполнит Seq Scan (последовательное сканирование). Полный перебор таблицы.

```sql
CREATE INDEX idx_human_fio_btree ON human USING btree (fio);
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM human WHERE fio LIKE 'Клиент 2999%';
```
![alt text](image-7.png)
С индексом B-Tree: B-Tree хорошо справляется с поиском по префиксу, так как индекс отсортирован по алфавиту. Планировщик использует Index Scan. Мгновенный поиск.

С индексом Hash: Hash-индексы не поддерживают LIKE. Планировщик сделает Seq Scan.


4. Оператор like%
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM human WHERE fio LIKE 'Клиент %2999';
```
![alt text](image-8.png)
Без индекса: База данных выполнит Seq Scan (последовательное сканирование). Полный перебор таблицы.

```sql
CREATE INDEX idx_human_fio_btree ON human USING btree (fio);
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM human WHERE fio LIKE 'Клиент %2999';
```
![alt text](image-9.png)
С индексом B-Tree:  B-Tree не может искать по подстроке, так как он хранит данные в отсортированном виде. Если мы не знаем начало строки, индекс бесполезен. Тип сканирования: Seq Scan on human.
(Планировщик проигнорирует индекс)

С индексом Hash: Hash-индексы не поддерживают LIKE. Планировщик сделает Seq Scan.


#### Составной индекс

```sql
EXPLAIN (ANALYZE, BUFFERS) 
SELECT * FROM session_ WHERE film_id = 1500 AND date_time > '2023-06-01';
```
Без индекса: Seq Scan on session_ База проверяет film_id и date_time для каждой из 300 000 записей.
![alt text](image-10.png)

```sql
CREATE INDEX idx_session_film ON session_ (film_id);
CREATE INDEX idx_session_date ON session_ (date_time);

EXPLAIN (ANALYZE, BUFFERS) 
SELECT * FROM session_ WHERE film_id = 1500 AND date_time > '2023-06-01';
```
Создадим два отдельных индекса. Быстрее, чем Seq Scan, но базе нужно прочитать два индекса и найти пересечение битмапов.
![alt text](image-11.png)

```sql
CREATE INDEX idx_session_film_date ON session_ USING btree (film_id, date_time);

EXPLAIN (ANALYZE, BUFFERS) 
SELECT * FROM session_ WHERE film_id = 1500 AND date_time > '2023-06-01';
```
Правильный порядок: ставим film_id (равенство =) на первое место, а date_time (диапазон >) на второе.
База мгновенно прыгает в секцию индекса, где film_id = 1500, и внутри нее читает только те даты, которые больше 2023-06-01.
![alt text](image-12.png)

```sql
CREATE INDEX idx_session_wrong ON session_ USING btree (date_time, film_id);

EXPLAIN (ANALYZE, BUFFERS) 
SELECT * FROM session_ WHERE film_id = 1500 AND date_time > '2023-06-01';
```
Неправильный порядок: диапазон на первое место, а равенство — на второе.
Индекс работает, но неэффективно. База сначала находит ВСЕ сеансы после 1 июня 2023 года, а потом внутри этого огромного списка фильтрует по film_id = 1500. Индекс теряется.
![alt text](image-13.png)