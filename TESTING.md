# Park Street Halloween · testing

From the repository root run

```sh
node tests/model.cjs
node --check app.js
node --check model.js
git diff --check
```

After changing records run `node scripts/bundle.mjs` first and review the generated diff. Repeat the relevant [browser checks](VALIDATION.md) under the Pages subpath.
