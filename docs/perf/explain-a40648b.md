# EXPLAIN (ANALYZE, BUFFERS) @ `a40648b`

Відтворення: `npm run explain` · PGlite (PostgreSQL 17) · 20 турнірів × 16 команд, половина матчів завершена · після `ANALYZE`

## L1 GET /tournaments/:id/standings — 1 SQL-запитів

```sql
SELECT (SELECT coalesce(json_agg(json_build_object('id', tm.id, 'name', tm.name)), '[]'::json) FROM tournament_entries e JOIN teams tm ON tm.id = e.team_id WHERE e.tournament_id = t.id) AS teams, (SELECT coalesce(json_agg(json_build_object( 'homeTeamId', m.home_team_id, 'awayTeamId', m.away_team_id, 'homeGoals', m.home_goals, 'awayGoals', m.away_goals)), '[]'::json) FROM matches m WHERE m.tournament_id = t.id AND m.status = 'finished') AS results FROM tournaments t WHERE t.id = $1
```
```
Seq Scan on tournaments t  (cost=0.00..55.90 rows=1 width=64) (actual time=0.496..0.502 rows=1.00 loops=1)
  Filter: (id = '66e58aee-9d67-47d0-828f-3f0f75c0a1bf'::uuid)
  Rows Removed by Filter: 19
  Buffers: shared hit=11
  SubPlan 1
    ->  Aggregate  (cost=14.33..14.34 rows=1 width=32) (actual time=0.291..0.294 rows=1.00 loops=1)
          Buffers: shared hit=6
          ->  Hash Join  (cost=7.20..14.25 rows=16 width=21) (actual time=0.074..0.261 rows=16.00 loops=1)
                Hash Cond: (tm.id = e.team_id)
                Buffers: shared hit=6
                ->  Seq Scan on teams tm  (cost=0.00..6.20 rows=320 width=21) (actual time=0.019..0.110 rows=320.00 loops=1)
                      Buffers: shared hit=3
                ->  Hash  (cost=7.00..7.00 rows=16 width=16) (actual time=0.040..0.041 rows=16.00 loops=1)
                      Buckets: 1024  Batches: 1  Memory Usage: 5kB
                      Buffers: shared hit=3
                      ->  Seq Scan on tournament_entries e  (cost=0.00..7.00 rows=16 width=16) (actual time=0.009..0.030 rows=16.00 loops=1)
                            Filter: (tournament_id = t.id)
                            Rows Removed by Filter: 304
                            Buffers: shared hit=3
  SubPlan 2
    ->  Aggregate  (cost=40.30..40.31 rows=1 width=32) (actual time=0.172..0.173 rows=1.00 loops=1)
          Buffers: shared hit=4
          ->  Bitmap Heap Scan on matches m  (cost=5.20..39.99 rows=60 width=36) (actual time=0.015..0.042 rows=60.00 loops=1)
                Recheck Cond: (tournament_id = t.id)
                Filter: (status = 'finished'::text)
                Rows Removed by Filter: 60
                Heap Blocks: exact=2
                Buffers: shared hit=4
                ->  Bitmap Index Scan on matches_tournament_idx  (cost=0.00..5.18 rows=120 width=0) (actual time=0.007..0.008 rows=123.00 loops=1)
                      Index Cond: (tournament_id = t.id)
                      Index Searches: 1
                      Buffers: shared hit=2
Planning:
  Buffers: shared hit=6
Planning Time: 0.220 ms
Execution Time: 0.586 ms
```

## L2 GET /tournaments/:id/matches — 3 SQL-запитів

```sql
SELECT id, name, status, starts_on::text AS starts_on, organizer_id FROM tournaments WHERE id = $1
```
```
Seq Scan on tournaments  (cost=0.00..1.25 rows=1 width=89) (actual time=0.006..0.008 rows=1.00 loops=1)
  Filter: (id = '66e58aee-9d67-47d0-828f-3f0f75c0a1bf'::uuid)
  Rows Removed by Filter: 19
  Buffers: shared hit=1
Planning Time: 0.029 ms
Execution Time: 0.017 ms
```

```sql
SELECT id, tournament_id, round, home_team_id, away_team_id, status, home_goals, away_goals FROM matches WHERE tournament_id = $1 ORDER BY round, id
```
```
Sort  (cost=43.85..44.15 rows=120 width=79) (actual time=0.275..0.303 rows=120.00 loops=1)
  Sort Key: round, id
  Sort Method: quicksort  Memory: 28kB
  Buffers: shared hit=4
  ->  Bitmap Heap Scan on matches  (cost=5.21..39.71 rows=120 width=79) (actual time=0.012..0.221 rows=120.00 loops=1)
        Recheck Cond: (tournament_id = '66e58aee-9d67-47d0-828f-3f0f75c0a1bf'::uuid)
        Heap Blocks: exact=2
        Buffers: shared hit=4
        ->  Bitmap Index Scan on matches_tournament_idx  (cost=0.00..5.18 rows=120 width=0) (actual time=0.007..0.007 rows=123.00 loops=1)
              Index Cond: (tournament_id = '66e58aee-9d67-47d0-828f-3f0f75c0a1bf'::uuid)
              Index Searches: 1
              Buffers: shared hit=2
Planning Time: 0.046 ms
Execution Time: 0.338 ms
```

```sql
SELECT id, name, city FROM teams WHERE id = ANY($1::uuid[])
```
```
Seq Scan on teams  (cost=0.04..7.84 rows=16 width=22) (actual time=0.007..0.033 rows=16.00 loops=1)
  Filter: (id = ANY ('{f30a5315-9a9a-4593-88ad-48407b59aa3f,a7e880a7-e438-4181-af2b-c49c656c6237,9282823a-fc04-43d9-b5bf-47a9917010e8,30a1bfaf-05c8-4ec1-b7c7-c839020ffd2a,54749ee2-bc93-49c1-81d1-ec8dbb95bd53,8f863aab-7222-4661-9a97-b9947c108e03,143c3f62-41d4-4a02-b7bf-fe3df890752f,6812e5c8-332b-4ff3-b6a6-956856b315ca,b0aa87d0-1d9a-4753-874e-91bcbdb585b2,5e6de960-79e4-4b61-b178-f95443ed8c14,2a6c4165-e792-4906-8b5c-ea6dcd8d5887,fd98b053-ea7d-44d2-a616-4a559695f8b3,9d96f81d-e978-4663-864f-c0f99b54bde7,992fae32-75d3-4d18-a0de-bd722e9784d9,db23c542-cb77-4aa7-9f16-8c5403cfd33f,721305ff-e961-4905-9ca4-a7282bbf4753}'::uuid[]))
  Rows Removed by Filter: 304
  Buffers: shared hit=3
Planning Time: 0.030 ms
Execution Time: 0.043 ms
```

## L3 GET /tournaments — 1 SQL-запитів

```sql
SELECT id, name, status, starts_on::text AS starts_on, organizer_id FROM tournaments ORDER BY starts_on DESC
```
```
Sort  (cost=1.73..1.78 rows=20 width=89) (actual time=0.026..0.031 rows=20.00 loops=1)
  Sort Key: ((starts_on)::text) DESC
  Sort Method: quicksort  Memory: 18kB
  Buffers: shared hit=1
  ->  Seq Scan on tournaments  (cost=0.00..1.30 rows=20 width=89) (actual time=0.005..0.013 rows=20.00 loops=1)
        Buffers: shared hit=1
Planning Time: 0.025 ms
Execution Time: 0.044 ms
```

## L4 PUT /matches/:id/result (повтор) — 4 SQL-запитів

```sql
SELECT id, tournament_id, round, home_team_id, away_team_id, status, home_goals, away_goals FROM matches WHERE id = $1
```
```
Index Scan using matches_pkey on matches  (cost=0.28..8.30 rows=1 width=79) (actual time=0.005..0.006 rows=1.00 loops=1)
  Index Cond: (id = '3e7c6bdb-447c-4c04-a73c-76938f8db6f8'::uuid)
  Index Searches: 1
  Buffers: shared hit=3
Planning Time: 0.027 ms
Execution Time: 0.015 ms
```

```sql
SELECT id, name, status, starts_on::text AS starts_on, organizer_id FROM tournaments WHERE id = $1
```
```
Seq Scan on tournaments  (cost=0.00..1.25 rows=1 width=89) (actual time=0.007..0.008 rows=1.00 loops=1)
  Filter: (id = '919b563a-238f-4331-92f4-ee522188a4d7'::uuid)
  Rows Removed by Filter: 19
  Buffers: shared hit=1
Planning Time: 0.025 ms
Execution Time: 0.015 ms
```

```sql
UPDATE matches SET status = 'finished', home_goals = $2, away_goals = $3 WHERE id = $1 AND status = 'scheduled' RETURNING id, tournament_id, round, home_team_id, away_team_id, status, home_goals, away_goals
```
```
Update on matches  (cost=0.28..8.30 rows=1 width=42) (actual time=0.008..0.009 rows=0.00 loops=1)
  Buffers: shared hit=3
  ->  Index Scan using matches_pkey on matches  (cost=0.28..8.30 rows=1 width=42) (actual time=0.006..0.007 rows=0.00 loops=1)
        Index Cond: (id = '3e7c6bdb-447c-4c04-a73c-76938f8db6f8'::uuid)
        Filter: (status = 'scheduled'::text)
        Rows Removed by Filter: 1
        Index Searches: 1
        Buffers: shared hit=3
Planning Time: 0.035 ms
Execution Time: 0.021 ms
```

```sql
SELECT id, tournament_id, round, home_team_id, away_team_id, status, home_goals, away_goals FROM matches WHERE id = $1
```
```
Index Scan using matches_pkey on matches  (cost=0.28..8.30 rows=1 width=79) (actual time=0.006..0.007 rows=1.00 loops=1)
  Index Cond: (id = '3e7c6bdb-447c-4c04-a73c-76938f8db6f8'::uuid)
  Index Searches: 1
  Buffers: shared hit=3
Planning Time: 0.029 ms
Execution Time: 0.014 ms
```
