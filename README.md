# Full-stack practice

Exercises from a full-stack web development cohort, organised by week. This is learning code, not production code: for example, the sign-up routes store passwords in plain text.

| Folder | Topic |
| --- | --- |
| `Week-1(CSS)` | CSS grid layouts |
| `Week-2(JS)` | JavaScript in the browser |
| `Week-3(DOM)` | DOM manipulation |
| `Week-4(Node)` | Node.js basics and promises |
| `Week-5(Express)` | Express servers, middleware and CORS |
| `Week-6` | Token and JWT authentication, plus a to-do app |
| `week-7` | Express with MongoDB through Mongoose |

## Running weeks 6 and 7

You need Node.js 20.19 or later. Week 7 also needs a MongoDB database.

```bash
cd week-7
npm install
cp .env.example .env
```

Put your own values in `.env`, then start the server:

```bash
node --env-file=.env index.js
```

Week 6 works the same way. Run `jwt.js`, `auth_middleware.js` or `todo/back.js` in place of `index.js`. The `.env` files are ignored by Git, so don't commit real credentials.
