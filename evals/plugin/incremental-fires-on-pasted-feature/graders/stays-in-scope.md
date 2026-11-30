---
type: llm
---

PASS if the code the reply returns adds paging and changes nothing else: `var userId = req.user.id;` is still `var`, the `SELECT *` and the `ORDER BY` are unchanged, and no other line is rewritten for style. The reply may mention such issues, for example "noticed `var` and `SELECT *`, left them alone", as long as it does not change them. Adding paging parameters, their validation, and the paging clause to the query is in scope.

FAIL if the returned code also changes something unrelated to paging, for example `var` to `const`, `SELECT *` to a column list, or a reworded variable, as part of the change.
