# Before and after patterns

## Guards first, happy path last
- Before: load the entity with a null fallback, then nest `if` blocks for "found" and "pending" before changing the status.
- After: the service method is transactional; load the entity or throw a not-found `BaseException`; throw a not-pending `BaseException` if the status is wrong; then change the status as the last line.

## Enum behavior instead of if/else chains
- Before: a chain comparing a type string to "GOLD", "SILVER" and so on, assigning a rate in each branch.
- After: an enum `Tier` whose constants (GOLD, SILVER, BASIC) each hold a `BigDecimal` discount rate, read through one accessor.

## Named predicate instead of long condition
- Before: one `if` joining status, date and hidden-flag checks with `&&`.
- After: a private method named for the meaning, such as `isPendingAndOverdue`, taking the entity and today's date.

## Parameter object instead of many parameters
- Before: a search method with name, status, from, to, page and size parameters.
- After: a search method taking a `SearchRequest` and a `Pageable`.

## Do not swallow exceptions
- Before: a try block around a send call with an empty catch for `Exception`.
- After: catch the specific `IOException` and rethrow a `BaseException` with the send-failed code, keeping the cause.

## Test name and ticket tag
- Put the ticket in `@DisplayName` (for example "PROJ-123") and name the method `approve_whenAlreadyApproved_throwsBaseException`.
