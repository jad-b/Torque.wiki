sqlx.DB was failing to delete records on timestamp. Turns out I had precision set to 0 on the postgres column, and Go was returning microsecond precision. Postgres, with annoying correctness, was not matching.

Postgres _does_ however automatically assume '0' for missing precision, so it allows you to pass as (un)precise a timestamp as you want, and can compare across more precise timestamp columns.

The _really_ annoying part is making sure clients are sending precise enough timestamps through the REST API.

Two paths to maintain necessary precision:

1. Clients send as much precision as they wish, server truncates appropriately. Always store as much precision as Postgresql allows - microseconds, or six decimal places. 

Pros:
* Avoids having to choose the best precision upfront. May not be the biggest deal; ALTER COLUMN exists for a reason.
* Avoids having to manage what level of precision.

Cons:
* Puts more computational burden on the server.
* Need to maintain the Timestamp Precision Constraint in two places - DB schema and the REST API's data validation.

2. Clients are responsible for sending the right amount of precision in their timestamps. If the timestamp is too (un)precise to match, then no record is found.

Pros:
* No server-side validation; everything just needs to be sent using micro-second precise timestamp format
* Will largely be alleviated once a `RANGE` query filter is implemented.
* DB Schema can still enforce whatever level of precision is desired.

Cons:
* May risk more frustrated clients - "Why isn't this returning something?". Needs good documentation and error messages.

