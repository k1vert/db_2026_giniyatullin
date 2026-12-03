# ДЗ. Триггеры и Cron

## 1. Триггеры

### 1.1. Что хотим получить
Триггер с использованием `NEW` (BEFORE INSERT, FOR EACH ROW): автоматическая подстановка базовой цены из каталога `part_catalog`, если при добавлении запчасти в заказ (`order_part`) цена покупки не указана (`NULL`).

```sql
CREATE OR REPLACE FUNCTION trg_fn_set_part_price()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.price_at_purchase IS NULL THEN
        SELECT list_price
        INTO NEW.price_at_purchase
        FROM part_catalog
        WHERE id = NEW.part_id;
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_order_part_set_price
BEFORE INSERT ON order_part
FOR EACH ROW
EXECUTE FUNCTION trg_fn_set_part_price();
```

![Результат запроса 1.1](screenshots/1.1.png)

### 1.2. Что хотим получить
Триггер с использованием `NEW` (AFTER INSERT, FOR EACH ROW): логирование создания нового наряда-заказа в таблицу аудита с фиксацией сформированного идентификатора `NEW.id` и начального статуса.

```sql
CREATE TABLE IF NOT EXISTS repair_order_audit (
    id SERIAL PRIMARY KEY,
    order_id INT NOT NULL,
    action_type TEXT NOT NULL,
    new_status TEXT,
    logged_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION trg_fn_log_new_order()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO repair_order_audit (order_id, action_type, new_status)
    VALUES (NEW.id, 'INSERT', NEW.status);
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_repair_order_after_insert
AFTER INSERT ON repair_order
FOR EACH ROW
EXECUTE FUNCTION trg_fn_log_new_order();
```

![Результат запроса 1.2](screenshots/1.2.png)

### 1.3. Что хотим получить
Триггер с использованием `OLD` (BEFORE UPDATE, FOR EACH ROW): защита целостности данных — запрет изменения статуса заказа, если предыдущий статус был `'Выполнен'` (`OLD.status`).

```sql
CREATE OR REPLACE FUNCTION trg_fn_lock_finished_order()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    IF OLD.status = 'Выполнен' AND NEW.status IS DISTINCT FROM OLD.status THEN
        RAISE EXCEPTION 'Заказ #% уже выполнен и не может менять статус', OLD.id;
    END IF;
    RETURN NEW;
END;
$$;

CREATE TRIGGER trg_repair_order_lock_finished
BEFORE UPDATE ON repair_order
FOR EACH ROW
EXECUTE FUNCTION trg_fn_lock_finished_order();
```

![Результат запроса 1.3](screenshots/1.3.png)

### 1.4. Что хотим получить
Триггер с использованием `OLD` (AFTER DELETE, FOR EACH ROW): архивация удаляемой строки позиции запчасти `order_part` (`OLD`) в таблицу истории удалений.

```sql
CREATE TABLE IF NOT EXISTS deleted_order_parts_log (
    log_id SERIAL PRIMARY KEY,
    order_part_id INT NOT NULL,
    order_id INT NOT NULL,
    part_id INT NOT NULL,
    quantity INT NOT NULL,
    price_at_purchase NUMERIC(12, 2) NOT NULL,
    deleted_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION trg_fn_log_deleted_part()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO deleted_order_parts_log (
        order_part_id, order_id, part_id, quantity, price_at_purchase
    )
    VALUES (
        OLD.id, OLD.order_id, OLD.part_id, OLD.quantity, OLD.price_at_purchase
    );
    RETURN OLD;
END;
$$;

CREATE TRIGGER trg_order_part_after_delete
AFTER DELETE ON order_part
FOR EACH ROW
EXECUTE FUNCTION trg_fn_log_deleted_part();
```

![Результат запроса 1.4](screenshots/1.4.png)

### 1.5. Что хотим получить
Триггер уровня оператора (BEFORE DELETE, FOR EACH STATEMENT): фиксация факта попытки массового или точечного удаления записей из каталога деталей `part_catalog` (выполняется один раз на команду).

```sql
CREATE OR REPLACE FUNCTION trg_fn_check_catalog_delete_stmt()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    RAISE NOTICE 'Выполняется операция DELETE над таблицей part_catalog в %', NOW();
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_part_catalog_before_delete_stmt
BEFORE DELETE ON part_catalog
FOR EACH STATEMENT
EXECUTE FUNCTION trg_fn_check_catalog_delete_stmt();
```

![Результат запроса 1.5](screenshots/1.5.png)

### 1.6. Что хотим получить
Триггер уровня оператора (AFTER UPDATE, FOR EACH STATEMENT): журналирование факта модификации таблицы механиков `mechanic` на уровне инструкции с фиксацией операции через `TG_OP`.

```sql
CREATE TABLE IF NOT EXISTS statement_audit_log (
    id SERIAL PRIMARY KEY,
    table_name TEXT NOT NULL,
    event_name TEXT NOT NULL,
    executed_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION trg_fn_mechanic_update_stmt()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO statement_audit_log (table_name, event_name)
    VALUES ('mechanic', TG_OP);
    RETURN NULL;
END;
$$;

CREATE TRIGGER trg_mechanic_after_update_stmt
AFTER UPDATE ON mechanic
FOR EACH STATEMENT
EXECUTE FUNCTION trg_fn_mechanic_update_stmt();
```

![Результат запроса 1.6](screenshots/1.6.png)

---

## 2. Отображение списка триггеров

### 2.1. Что хотим получить
Полный список пользовательских триггеров в схеме `public` с указанием таблицы, тайминга срабатывания, события и уровня действия.

```sql
SELECT
    trigger_name,
    event_object_table AS table_name,
    action_timing,
    event_manipulation,
    action_orientation
FROM information_schema.triggers
WHERE trigger_schema = 'public'
ORDER BY event_object_table, trigger_name;
```

![Результат запроса 2.1](screenshots/2.1.png)

---

## 3. Кроны (`pg_cron`)

### 3.1. Что хотим получить
Крон 1: автоматический ежедневный запуск в 03:00 ночи для актуализации зависших заказов в сервисе.

```sql
SELECT cron.schedule(
    'daily_check_overdue_orders',
    '0 3 * * *',
    $$
    UPDATE repair_order
    SET status = 'В работе'
    WHERE status = 'Принят'
      AND created_at < NOW() - INTERVAL '7 days';
    $$
);
```

![Результат запроса 3.1](screenshots/3.1.png)

### 3.2. Что хотим получить
Крон 2: ежечасная очистка устаревших записей аудита на уровне операторов старше 30 дней.

```sql
SELECT cron.schedule(
    'hourly_cleanup_audit_log',
    '0 * * * *',
    $$
    DELETE FROM statement_audit_log
    WHERE executed_at < NOW() - INTERVAL '30 days';
    $$
);
```

![Результат запроса 3.2](screenshots/3.2.png)

### 3.3. Что хотим получить
Крон 3: еженедельный сбор статистики и обслуживание таблицы заказов по воскресеньям в 06:00 утра.

```sql
SELECT cron.schedule(
    'weekly_orders_maintenance',
    '0 6 * * 0',
    $$
    ANALYZE repair_order;
    $$
);
```

![Результат запроса 3.3](screenshots/3.3.png)

### 3.4. Что хотим получить
Запрос на просмотр всех зарегистрированных задач в `pg_cron`.

```sql
SELECT
    jobid,
    jobname,
    schedule,
    command,
    active
FROM cron.job
ORDER BY jobid;
```

![Результат запроса 3.4](screenshots/3.4.png)

### 3.5. Что хотим получить
Запрос на просмотр истории и статусов выполнения крон-задач.

```sql
SELECT
    j.jobname,
    d.runid,
    d.status,
    d.return_message,
    d.start_time,
    d.end_time
FROM cron.job_run_details d
LEFT JOIN cron.job j ON j.jobid = d.jobid
ORDER BY d.start_time DESC
LIMIT 20;
```

![Результат запроса 3.5](screenshots/3.5.png)
