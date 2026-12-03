# HW9. Хранимые процедуры, функции и процедурный PL/pgSQL

---

## 1. Процедуры (3 шт.) + запрос просмотра всех процедур

### 1.1. Процедура: завершение заказа на ремонт

Обновляет статус заказа на «Выполнен» по переданному идентификатору.

```sql
CREATE OR REPLACE PROCEDURE complete_repair_order(p_order_id INT)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE repair_order
    SET status = 'Выполнен'
    WHERE id = p_order_id;
END;
$$;

-- Пример вызова:
CALL complete_repair_order(1);
```

### 1.2. Процедура: назначение механика на заказ

Назначает механика на конкретный заказ и переводит заказ в статус «В работе».

```sql
CREATE OR REPLACE PROCEDURE assign_mechanic_to_order(
    p_order_id INT,
    p_mechanic_id INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE repair_order
    SET mechanic_id = p_mechanic_id,
        status = 'В работе'
    WHERE id = p_order_id;
END;
$$;

-- Пример вызова:
CALL assign_mechanic_to_order(2, 1);
```

### 1.3. Процедура: добавление запчасти в наряд-заказ

Добавляет позицию запчасти в заказ с фиксацией цены на момент добавления.

```sql
CREATE OR REPLACE PROCEDURE add_part_to_order(
    p_order_id INT,
    p_part_id INT,
    p_quantity INT,
    p_price NUMERIC(10, 2)
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO order_part (order_id, part_id, quantity, price_at_purchase)
    VALUES (p_order_id, p_part_id, p_quantity, p_price);
END;
$$;

-- Пример вызова:
CALL add_part_to_order(1, 1, 2, 1500.00);
```

### 1.4. Запрос для просмотра всех пользовательских процедур

```sql
SELECT 
    routine_name AS procedure_name,
    routine_type,
    data_type AS return_type
FROM information_schema.routines
WHERE specific_schema = 'public'
  AND routine_type = 'PROCEDURE'
ORDER BY routine_name;
```

---

## 2. Функции (3 шт.) + Функции с переменными (3 шт.) + запрос просмотра всех функций

### 2.1. Базовые функции (3 шт.)

#### 2.1.1. Функция: суммарная стоимость деталей по заказу

```sql
CREATE OR REPLACE FUNCTION get_order_total_parts_cost(p_order_id INT)
RETURNS NUMERIC(10, 2)
LANGUAGE sql
AS $$
    SELECT COALESCE(SUM(quantity * price_at_purchase), 0.00)
    FROM order_part
    WHERE order_id = p_order_id;
$$;

-- Пример вызова:
SELECT get_order_total_parts_cost(1);
```

#### 2.1.2. Функция: количество выполненных заказов механика

```sql
CREATE OR REPLACE FUNCTION get_mechanic_completed_orders_count(p_mechanic_id INT)
RETURNS BIGINT
LANGUAGE sql
AS $$
    SELECT COUNT(*)
    FROM repair_order
    WHERE mechanic_id = p_mechanic_id
      AND status = 'Выполнен';
$$;

-- Пример вызова:
SELECT get_mechanic_completed_orders_count(1);
```

#### 2.1.3. Функция: проверка, является ли клиент VIP

```sql
CREATE OR REPLACE FUNCTION is_client_vip(p_client_id INT)
RETURNS BOOLEAN
LANGUAGE sql
AS $$
    SELECT COALESCE((SELECT is_vip FROM client WHERE id = p_client_id), FALSE);
$$;

-- Пример вызова:
SELECT is_client_vip(1);
```

---

### 2.2. Функции с внутренними переменными (3 шт.)

#### 2.2.1. Функция: расчёт итоговой суммы заказа со скидкой для VIP

```sql
CREATE OR REPLACE FUNCTION calculate_order_final_price(p_order_id INT)
RETURNS NUMERIC(10, 2)
LANGUAGE plpgsql
AS $$
DECLARE
    v_parts_cost NUMERIC(10, 2) := 0.00;
    v_is_vip BOOLEAN := FALSE;
    v_discount NUMERIC(4, 2) := 0.00;
    v_final_cost NUMERIC(10, 2) := 0.00;
BEGIN
    SELECT COALESCE(SUM(op.quantity * op.price_at_purchase), 0.00)
    INTO v_parts_cost
    FROM order_part op
    WHERE op.order_id = p_order_id;

    SELECT cl.is_vip
    INTO v_is_vip
    FROM repair_order ro
    JOIN car c ON c.id = ro.car_id
    JOIN client cl ON cl.id = c.client_id
    WHERE ro.id = p_order_id;

    IF v_is_vip THEN
        v_discount := 0.10; -- скидка 10% для VIP
    END IF;

    v_final_cost := v_parts_cost * (1.00 - v_discount);
    RETURN ROUND(v_final_cost, 2);
END;
$$;

-- Пример вызова:
SELECT calculate_order_final_price(1);
```

#### 2.2.2. Функция: форматированная карточка механика

```sql
CREATE OR REPLACE FUNCTION get_mechanic_info_card(p_mechanic_id INT)
RETURNS TEXT
LANGUAGE plpgsql
AS $$
DECLARE
    v_name VARCHAR(100);
    v_experience INT;
    v_orders_count INT;
    v_result TEXT;
BEGIN
    SELECT name, experience_years
    INTO v_name, v_experience
    FROM mechanic
    WHERE id = p_mechanic_id;

    IF NOT FOUND THEN
        RETURN 'Механик не найден';
    END IF;

    SELECT COUNT(*)
    INTO v_orders_count
    FROM repair_order
    WHERE mechanic_id = p_mechanic_id;

    v_result := 'Механик: ' || v_name || 
                ' | Стаж: ' || v_experience || ' лет' || 
                ' | Всего заказов: ' || v_orders_count;
    RETURN v_result;
END;
$$;

-- Пример вызова:
SELECT get_mechanic_info_card(1);
```

#### 2.2.3. Функция: подсчёт возраста автомобиля по его ID

```sql
CREATE OR REPLACE FUNCTION get_car_age(p_car_id INT)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
    v_release_year INT;
    v_current_year INT;
    v_age INT;
BEGIN
    SELECT release_year INTO v_release_year
    FROM car
    WHERE id = p_car_id;

    IF v_release_year IS NULL THEN
        RETURN NULL;
    END IF;

    v_current_year := EXTRACT(YEAR FROM CURRENT_DATE);
    v_age := v_current_year - v_release_year;

    RETURN v_age;
END;
$$;

-- Пример вызова:
SELECT get_car_age(1);
```

---

### 2.3. Запрос для просмотра всех пользовательских функций

```sql
SELECT 
    routine_name AS function_name,
    routine_type,
    data_type AS return_type
FROM information_schema.routines
WHERE specific_schema = 'public'
  AND routine_type = 'FUNCTION'
ORDER BY routine_name;
```

---

## 3. Анонимный процедурный блок DO (1 шт.)

Выполняет служебный расчёт и выводит сводную статистику по сервису в консоль без сохранения функции.

```sql
DO $$
DECLARE
    v_clients_count INT;
    v_active_orders INT;
    v_completed_orders INT;
BEGIN
    SELECT COUNT(*) INTO v_clients_count FROM client;
    SELECT COUNT(*) INTO v_active_orders FROM repair_order WHERE status = 'В работе';
    SELECT COUNT(*) INTO v_completed_orders FROM repair_order WHERE status = 'Выполнен';

    RAISE NOTICE '=== Сводка автосервиса ===';
    RAISE NOTICE 'Всего клиентов: %', v_clients_count;
    RAISE NOTICE 'Заказов в работе: %', v_active_orders;
    RAISE NOTICE 'Завершённых заказов: %', v_completed_orders;
END;
$$;
```

---

## 4. Конструкция IF (1 шт.)

Функция категоризации механика по стажу с использованием ветвления `IF / ELSIF / ELSE`.

```sql
CREATE OR REPLACE FUNCTION categorize_mechanic_experience(p_mechanic_id INT)
RETURNS TEXT
LANGUAGE plpgsql
AS $$
DECLARE
    v_exp INT;
    v_grade TEXT;
BEGIN
    SELECT experience_years INTO v_exp
    FROM mechanic
    WHERE id = p_mechanic_id;

    IF v_exp IS NULL THEN
        v_grade := 'Неизвестно';
    ELSIF v_exp < 3 THEN
        v_grade := 'Младший механик (Junior)';
    ELSIF v_exp BETWEEN 3 AND 7 THEN
        v_grade := 'Механик (Middle)';
    ELSE
        v_grade := 'Старший мастер (Senior)';
    END IF;

    RETURN v_grade;
END;
$$;

-- Пример вызова:
SELECT id, name, experience_years, categorize_mechanic_experience(id) AS category
FROM mechanic;
```

---

## 5. Конструкция CASE (1 шт.)

Процедурный оператор `CASE` внутри блока функции для определения срока гарантии на ремонт по статусу.

```sql
CREATE OR REPLACE FUNCTION get_order_warranty_description(p_order_id INT)
RETURNS TEXT
LANGUAGE plpgsql
AS $$
DECLARE
    v_status VARCHAR(50);
    v_warranty TEXT;
BEGIN
    SELECT status INTO v_status
    FROM repair_order
    WHERE id = p_order_id;

    CASE v_status
        WHEN 'Выполнен' THEN
            v_warranty := 'Гарантия 12 месяцев активна';
        WHEN 'В работе' THEN
            v_warranty := 'Ремонт выполняется, гарантия не наступила';
        WHEN 'Принят' THEN
            v_warranty := 'Заказ ожидает мастера';
        WHEN 'Отменён' THEN
            v_warranty := 'Гарантия аннулирована';
        ELSE
            v_warranty := 'Статус заказа не определён';
    END CASE;

    RETURN v_warranty;
END;
$$;

-- Пример вызова:
SELECT id, status, get_order_warranty_description(id) AS warranty_status
FROM repair_order;
```

---

## 6. Цикл WHILE (1 шт.)

Пакетная генерация тестовых номеров заказов на ремонт через цикл `WHILE`.

```sql
CREATE OR REPLACE FUNCTION generate_demo_batch_orders(p_count INT, p_car_id INT)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
    v_counter INT := 1;
BEGIN
    WHILE v_counter <= p_count LOOP
        INSERT INTO repair_order (car_id, status, description, created_at)
        VALUES (p_car_id, 'Принят', 'Тестовый осмотр №' || v_counter, CURRENT_TIMESTAMP);
        
        v_counter := v_counter + 1;
    END LOOP;

    RETURN v_counter - 1;
END;
$$;

-- Пример вызова (создать 3 тестовых заказа для автомобиля 1):
SELECT generate_demo_batch_orders(3, 1);
```

---

## 7. Обработка исключений EXCEPTION (1 шт.)

Безопасное добавление клиента с перехватом ошибки дублирования уникального номера телефона (`unique_violation`).

```sql
CREATE OR REPLACE PROCEDURE register_client_safe(
    p_name VARCHAR(100),
    p_phone VARCHAR(20),
    p_address VARCHAR(200) DEFAULT NULL
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO client (name, phone, address, is_vip)
    VALUES (p_name, p_phone, p_address, FALSE);
    
    RAISE NOTICE 'Клиент % успешно зарегистрирован.', p_name;
EXCEPTION
    WHEN unique_violation THEN
        RAISE WARNING 'Ошибка: клиент с номером телефона % уже существует в базе!', p_phone;
    WHEN OTHERS THEN
        RAISE WARNING 'Произошла непредвиденная ошибка: %', SQLERRM;
END;
$$;

-- Пример вызова:
CALL register_client_safe('Тест Клиент', '+79990001122', 'г. Москва');
```

---

## 8. Генерация пользовательских ошибок RAISE (1 шт.)

Процедура с валидацией входных данных: выбрасывает исключение `RAISE EXCEPTION`, если механик не существует или его стаж отрицательный.

```sql
CREATE OR REPLACE PROCEDURE update_mechanic_experience(
    p_mechanic_id INT,
    p_new_experience INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    IF p_new_experience < 0 THEN
        RAISE EXCEPTION 'Некорректный стаж: % лет. Стаж не может быть отрицательным!', p_new_experience
            USING HINT = 'Укажите положительное целое число';
    END IF;

    IF NOT EXISTS (SELECT 1 FROM mechanic WHERE id = p_mechanic_id) THEN
        RAISE EXCEPTION 'Механик с идентификатором % не найден в системе!', p_mechanic_id
            USING ERRCODE = 'P0002';
    END IF;

    UPDATE mechanic
    SET experience_years = p_new_experience
    WHERE id = p_mechanic_id;

    RAISE NOTICE 'Стаж механика id=% успешно обновлён до % лет.', p_mechanic_id, p_new_experience;
END;
$$;

-- Пример успешного вызова:
CALL update_mechanic_experience(1, 6);

-- Пример вызова, вызывающего исключение:
-- CALL update_mechanic_experience(1, -2);
```