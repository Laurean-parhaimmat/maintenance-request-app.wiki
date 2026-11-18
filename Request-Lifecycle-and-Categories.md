# Request Lifecycle and Categories

## Statuses

Maintenance requests use three statuses:

| Value | Meaning |
| --- | --- |
| `new` | A newly submitted maintenance request |
| `in progress` | The request is currently being handled |
| `resolved` | The maintenance issue has been resolved |

The normal request lifecycle is:

```text
new → in progress → resolved
```

Administrators are responsible for changing request statuses.

## Categories

A maintenance request can use one of the following categories:

| API value | Display category |
| --- | --- |
| `electricity` | Electricity |
| `water` | Water |
| `heating` | Heating |
| `doors_locks` | Doors and locks |
| `other` | Other |
