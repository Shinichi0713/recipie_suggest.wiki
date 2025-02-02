## PostgreSQL
PostgreSQLでは、配列データ型をサポートしており、配列を直接テーブルに保存することができます。以下に、PostgreSQLで配列を扱うSQLの例を示します。

```
-- テーブルの作成
CREATE TABLE my_table (
    id SERIAL PRIMARY KEY,
    numbers INTEGER[]
);

-- データの挿入
INSERT INTO my_table (numbers) VALUES (ARRAY[1, 2, 3, 4, 5]);

-- 配列の要素を取得
SELECT numbers[1] FROM my_table WHERE id = 1;  -- 配列の最初の要素を取得

-- 配列全体を取得
SELECT numbers FROM my_table WHERE id = 1;

-- 配列の長さを取得
SELECT array_length(numbers, 1) FROM my_table WHERE id = 1;
```

## BigQuery
BigQueryでは、配列をサポートしており、配列を操作するための関数も提供されています。以下に、BigQueryで配列を扱うSQLの例を示します。

```
-- テーブルの作成
CREATE TABLE my_dataset.my_table (
    id INT64,
    numbers ARRAY<INT64>
);

-- データの挿入
INSERT INTO my_dataset.my_table (id, numbers) VALUES (1, [1, 2, 3, 4, 5]);

-- 配列の要素を取得
SELECT numbers[OFFSET(0)] FROM my_dataset.my_table WHERE id = 1;  -- 配列の最初の要素を取得

-- 配列全体を取得
SELECT numbers FROM my_dataset.my_table WHERE id = 1;

-- 配列の長さを取得
SELECT ARRAY_LENGTH(numbers) FROM my_dataset.my_table WHERE id = 1;
```
