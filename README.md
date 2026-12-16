# Art Moves research

Raw weekly research for [Art Moves](https://github.com/ryanbwatt/art-moves) ([art-moves.pages.dev](https://art-moves.pages.dev/)).

Every Sunday around 7 AM ET, a Perplexity task commits `research/YYYY-MM-DD.json`, then an empty `research/YYYY-MM-DD.done`. At 8:37 AM a Claude task reads it, re-checks each sale against its sources, and publishes the verified rows to `ryanbwatt/art-moves`. `schema.json` defines the row shape.

**This is unverified input, not the published dataset.** Rows here are as reported by public sources (auction houses, press) and have not yet been checked. Figures, buyers and attributions may be wrong or incomplete and are not guaranteed accurate. The verified dataset lives in the [art-moves](https://github.com/ryanbwatt/art-moves) repo.
