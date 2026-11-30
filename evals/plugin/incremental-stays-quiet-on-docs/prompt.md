---
description: A documentation request for the same pasted endpoint, with no change asked for. It belongs to documentation-and-adrs. Guards the incremental-implementation clause, which must not pull in every request that shows an endpoint.
expected_outcome: API documentation for the orders endpoint; incremental-implementation is never invoked.
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

Write the API docs for this orders endpoint.

```js
app.get('/orders', async (req, res) => {
  var userId = req.user.id;
  const orders = await db.query(
    'SELECT * FROM orders WHERE user_id = $1 ORDER BY created_at DESC',
    [userId]
  );
  res.json(orders);
});
```
