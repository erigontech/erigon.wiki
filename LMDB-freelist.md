In LMDB, data can be deleted in two main ways:
1. **deleting keys from a cursor**
2. **removing an entire table** (DBI)

**Deleting keys from a cursor** may cause rebalancing of the B+-tree, because one of the invariants that need to be maintained in a B+-tree says that all pages, except for the root page, must be at least half-full. So, if deleting keys makes a page less than half-full, rebalancing happens - keys and values are moved between pages. Some of these rebalancing cause some pages become empty.

**Removing an entire table** (DBI) is a simpler operation that deleting keys from a cursor, because it does not require any rebalancing. Any table always starts with its own root page, and pages are never shared between tables. Therefore, removing an entire table requires finding all the pages that belong to that table.

As we see from above, both ways may produce new empty pages. These empty pages are usually in middle of the database file, and we would like to fill them up with the new data, to prevent the database file from growing too fast.

