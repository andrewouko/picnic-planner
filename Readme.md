# Picnic planner

Should we have the picnic on Saturday or Sunday? Give it a city, and it checks the weekend forecast and answers in one line.

```bash
npm install
cp .env.example .env            # add a free Visual Crossing key
npm run serve Nairobi
```

The rule is simple: below 10°C, stay home. If both days are warm enough, pick the warmer one.

Written in TypeScript with no web framework, using Node's own `https`. The tests use a saved Nairobi forecast, so they need no key: `npm test`.

**Known limits:** it only looks at temperature, so it will happily send you out in warm rain. Run it on a Sunday and "Saturday" means next Saturday.
