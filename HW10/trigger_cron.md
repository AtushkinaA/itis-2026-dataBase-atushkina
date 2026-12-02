1. Триггер NEW

1.1 При обновлении строки в session_ ставим время проведения в текущее
```sql
CREATE OR REPLACE FUNCTION set_session_date_time() RETURNS trigger AS $$
BEGIN
	NEW.date_time := NOW();
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_update_sessions
BEFORE UPDATE ON session_
FOR EACH ROW
EXECUTE FUNCTION set_session_date_time();
```
Результат выполнения запроса:
## До
![alt text](<img/1.1 перед.png>)
## После обновления (UPDATE session_ SET hall_id = 2 WHERE session_id = 1;)
![alt text](<img/1.1 после.png>)


1.2 Проверка добавления фильма на отрицательный box_office
```sql
CREATE OR REPLACE FUNCTION set_box_office() RETURNS trigger AS $$
BEGIN
	IF NEW.box_office < 0 THEN
	RAISE EXCEPTION 'box_office can not be negative';
	END IF;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_into_films
BEFORE INSERT ON film
FOR EACH ROW
EXECUTE FUNCTION set_box_office();
```
Результат выполнения запроса:
![alt text](<img/1.2.png>)


2. Триггер OLD

2.1 Запрет на удаление билетов, купленных в 2025 и позднее
```sql
CREATE OR REPLACE FUNCTION prevent_delete_tickets() RETURNS trigger AS $$
BEGIN
	IF OLD.sale_date >= TIMESTAMP '2025-01-01 00:00:00' 
   AND OLD.sale_date <= NOW() THEN
	RAISE EXCEPTION 'Нельзя удалить билет №%', OLD.ticket_id;
	END IF;
RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_delete_ticket
BEFORE DELETE ON ticket
FOR EACH ROW
EXECUTE FUNCTION prevent_delete_tickets();
```
Результат выполнения запроса:
![alt text](<img/2.1.png>)

2.2 Выводим сообщение о смене номера зала
```sql
CREATE OR REPLACE FUNCTION notify_num_hall() RETURNS trigger AS $$
BEGIN
	IF NEW.num_hall != OLD.num_hall THEN
	RAISE NOTICE 'Номер зала был обновлён с % на %', OLD.num_hall, NEW.num_hall;
	END IF;
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_update_hall
BEFORE UPDATE ON hall
FOR EACH ROW
EXECUTE FUNCTION notify_num_hall();
```
Результат выполнения запроса:
![alt text](<img/2.2 до.png>)
![alt text](<img/2.2 после.png>)



3. Триггер BEFORE

3.1 Нормализация email у клиентов
```sql
CREATE OR REPLACE FUNCTION normalize_human()
RETURNS trigger AS $$
BEGIN
    IF NEW.email IS NOT NULL THEN
        NEW.email := LOWER(TRIM(NEW.email));
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_normalize_email
BEFORE INSERT OR UPDATE ON human
FOR EACH ROW
EXECUTE FUNCTION normalize_human();

```
Результат выполнения запроса:
![alt text](<img/3.1 до.png>)
После 
```sql 
update human set email = 'TGfdks@gmail.com' where human_id = 1; 
```
![alt text](<img/3.1 после.png>)


3.2 Проверка, что в почте есть @
```sql
CREATE OR REPLACE FUNCTION validate_email()
RETURNS trigger AS $$
BEGIN
    IF NEW.email NOT LIKE '%@%' THEN
        RAISE EXCEPTION 'Такой формат почты не подходит';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER human_normalize_email2
BEFORE INSERT OR UPDATE ON human
FOR EACH ROW
EXECUTE FUNCTION validate_email();

```
Результат выполнения запроса:
![alt text](<img/3.2.png>)



4. Триггер AFTER

4.1 Сообщение при добавлении билета
```sql
CREATE OR REPLACE FUNCTION notify_new_ticket()
RETURNS trigger AS $$
BEGIN
    RAISE NOTICE 'Продан билет № %, сеанс %', NEW.ticket_id, NEW.session_id;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_notify_new_ticket
AFTER INSERT ON ticket
FOR EACH ROW
EXECUTE FUNCTION notify_new_ticket();
```
Результат выполнения запроса:
![alt text](<img/4.1.png>)


4.2 Уведомление при удалении актера
```sql
CREATE OR REPLACE FUNCTION notify_deleted_actor()
RETURNS trigger AS $$
BEGIN
    RAISE NOTICE 'Актёр % удалён', OLD.fio;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_notify_deleted_actor
AFTER DELETE ON actor
FOR EACH ROW
EXECUTE FUNCTION notify_deleted_actor();

```
Результат выполнения запроса:
![alt text](<img/4.2.png>)


5. Триггер с Row level

5.1 Уведомления об изменении места в билете
```sql
CREATE OR REPLACE FUNCTION log_price_change()
RETURNS trigger AS $$
BEGIN
    RAISE NOTICE 'Было: %, стало: %', OLD.seat, NEW.seat;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_price_change
AFTER UPDATE ON ticket
FOR EACH ROW
EXECUTE FUNCTION log_price_change();

```
Результат выполнения запроса:
до
![alt text](<img/5.1 до.png>)
после
![alt text](<img/5.1 после.png>)

5.2 NOTICE при добавлении фильма
```sql
CREATE OR REPLACE FUNCTION say_new_film()
RETURNS trigger AS $$
BEGIN
    RAISE NOTICE 'Новый фильм: %', NEW.title;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_say_new_film
AFTER INSERT ON film
FOR EACH ROW
EXECUTE FUNCTION say_new_film();
```
Результат выполнения запроса:
![alt text](<img/5.2.png>)


6. Триггер с statement level

6.1 Уведомления о том, что таблица была тронута
```sql
CREATE OR REPLACE FUNCTION just_say_hi()
RETURNS trigger AS $$
BEGIN
    RAISE NOTICE 'Кто-то поработал с таблицей %', TG_TABLE_NAME;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_just_say_hi
AFTER INSERT OR UPDATE OR DELETE ON film
FOR EACH STATEMENT
EXECUTE FUNCTION just_say_hi();

```
Результат выполнения запроса:
![alt text](<img/6.1.png>)

6.2 Уведомление при удалении билета
```sql
CREATE OR REPLACE FUNCTION notify_ticket_delete()
RETURNS trigger AS $$
BEGIN
    RAISE NOTICE 'Кто-то удалил билеты из таблицы ticket';
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_notify_ticket_delete
AFTER DELETE ON ticket
FOR EACH STATEMENT
EXECUTE FUNCTION notify_ticket_delete();
```
Результат выполнения запроса:
![alt text](<img/6.2.png>)


# Отображение списка триггеров
```sql
SELECT
    event_object_schema AS schema_name,
    event_object_table  AS table_name,
    trigger_name,
    action_orientation AS trigger_level,
    event_manipulation                   
FROM information_schema.triggers
ORDER BY event_object_table, trigger_name;
```
Результат:
![alt text](<img/image.png>)


7. Кроны

7.1 Удаление просроченных сессий каждый месяц
```sql
SELECT cron.schedule(
  'delete_session',
  '0 4 * * 0',
  $$
  DELETE FROM session_ WHERE date_time < NOW() - INTERVAL '30 days';
  $$
);
```
Результат выполнения запроса:
schedule 1

7.2 Повышаем сборы хоррор фильмов в период хэллоуина 
```sql
SELECT cron.schedule(
  'halloween',
  '0 0 * * *',
  $$
  UPDATE film
  SET earnings = earnings + 100000
  WHERE genre = 'horror' AND CURRENT_DATE BETWEEN '2026-10-15' AND '2026-11-15'
  $$
);
```
Результат выполнения запроса:
schedule 2

7.3 Удаление события хэллоуина в конце периода
```sql
SELECT cron.schedule(
  'remove_season_halloween',
  '0 0 15 11 *',
  $$SELECT cron.unschedule('halloween')$$
);
```
Результат выполнения запроса:
schedule 3

## Запрос на просмотр выполнения кронов
```sql
SELECT * FROM cron.job;
```
![alt text](<img/cron.job.png>)

## Запрос на просмотр кронов
```sql
SELECT * FROM cron.job_run_details
ORDER BY start_time DESC
LIMIT 10;
```
![alt text](<img/крон.png>)