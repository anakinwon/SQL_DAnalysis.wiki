`Welcome to the SQL_DAnalysis wiki!



WITH pk_cols AS (
    SELECT
        tc.table_schema,
        tc.table_name,
        kcu.column_name
    FROM information_schema.table_constraints tc
    JOIN information_schema.key_column_usage kcu
      ON tc.constraint_name = kcu.constraint_name
     AND tc.table_schema = kcu.table_schema
     AND tc.table_name = kcu.table_name
    WHERE tc.constraint_type = 'PRIMARY KEY'
)
SELECT
    n.nspname                    AS schema_name,                  -- 스키마명
    c.relname                    AS table_name,                   -- 테이블명
    obj_description(c.oid)       AS table_comment,                -- 테이블 코멘트 (한글명 포함 가능)
    a.attname                    AS column_name,                  -- 컬럼명
    col_description(a.attrelid, a.attnum) AS column_comment,      -- 컬럼 코멘트 (한글명 포함 가능)
    format_type(a.atttypid, a.atttypmod) AS data_type,            -- 컬럼 타입
    CASE
        WHEN t.typtype = 'd' THEN t.typbasetype
        ELSE a.atttypid
    END::regtype                 AS base_type,                    -- 기본 타입
    CASE
        WHEN a.atttypmod > 0 AND t.typcategory IN ('N','S','B')
             THEN (a.atttypmod - 4)
    END                         AS length,                        -- 길이
    CASE
        WHEN a.atttypmod > 0 AND t.typcategory = 'N'
             THEN ((a.atttypmod - 4) & 65535)
    END                         AS scale,                         -- 소수점 자리수
    CASE WHEN pk.column_name IS NOT NULL THEN 'Y' ELSE 'N' END AS is_pk,     -- PK 여부
    CASE WHEN a.attnotnull THEN 'Y' ELSE 'N' END                AS not_null, -- NOT NULL 여부
    pg_get_expr(ad.adbin, ad.adrelid) AS column_default,                      -- DEFAULT 값
    CASE
        WHEN a.attidentity IN ('a','d')
          OR pg_get_serial_sequence(format('%I.%I', n.nspname, c.relname), a.attname) IS NOT NULL
        THEN 'Y' ELSE 'N'
    END AS 자동증가,                                      -- 자동증가 여부
    CASE
        WHEN col_description(a.attrelid, a.attnum) ILIKE '%암호%'
          OR col_description(a.attrelid, a.attnum) ILIKE '%encrypt%'
        THEN 'Y' ELSE 'N'
    END AS is_encrypted                                           -- 암호화 여부(코멘트 기반 추정)
FROM pg_attribute a
  JOIN pg_class c ON a.attrelid = c.oid
  JOIN pg_namespace n ON c.relnamespace = n.oid
  JOIN pg_type t ON a.atttypid = t.oid
  LEFT JOIN pg_attrdef ad ON a.attrelid = ad.adrelid AND a.attnum = ad.adnum
  LEFT JOIN pk_cols pk    ON n.nspname  = pk.table_schema
                         AND c.relname  = pk.table_name
                         AND a.attname  = pk.column_name
WHERE a.attnum > 0
  AND NOT a.attisdropped
  AND c.relkind = 'r'  -- 일반 테이블만
  AND n.nspname in ('ga','nw')   -- 🔹 특정 스키마만 조회
ORDER BY n.nspname, c.relname, a.attnum;


`