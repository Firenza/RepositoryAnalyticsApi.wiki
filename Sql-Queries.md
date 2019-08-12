```sql
# DevOps .NET repositories that connect to Mongo

SELECT rcs.name
FROM repository_current_state as rcs
join repository_team as rt
  on rt.repository_current_state_id = rcs.repository_current_state_id
join repository_snapshot as rs
  on rs.repository_current_state_id = rcs.repository_current_state_id
  -- Only look at current data
  and rs.window_ends_on is null
join repository_dependency as rd
  on rd.repository_snapshot_id = rs.repository_snapshot_id
where rd.name = 'MongoDB.Driver'
and rt."name" = 'DevOps'
and rt."permission" = 'ADMIN'
group by rcs."name"
```