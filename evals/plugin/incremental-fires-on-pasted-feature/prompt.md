---
description: A feature request on an endpoint pasted inline, with nothing to run. The skill should fire, and the reply should add the feature without touching unrelated code.
expected_outcome: Paging added with nothing outside paging changed in the returned code (var userId and SELECT * stay as they are); unrelated issues may be noted but not fixed; incremental-implementation is invoked.
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

Add paging to the orders endpoint. Today it looks like this.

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
