This page will maintain a list of changes that need to be made to installations running M1 upon upgrade to M2. For example, moving data between tables or removing orphaned functions.

## Data Migration

## Orphan Functions
- [ ] `public.listTables(VARCHAR(63))` has been replaced with `public.listTables()`