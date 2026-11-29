# www.ihanus.eu

This is the personal website of Jouni Ihanus. It holds the academic portfolio, the posts, and the projects on
cyber situation awareness, national risk assessments and cyberattacks along service chains.

The project pages (`threat-scenarios/`, `risk-assessments/`, `*-chain/`, `value-chains/`, `situation-awareness/`,
`capability-challenges/`) are generated in a separate repository. Do not edit them by hand: the next export would
overwrite the changes.

## License

- **Content:** CC BY 4.0, unless otherwise noted. See `COPYRIGHT.md` and https://www.ihanus.eu/license/.
- **Code:** MIT (`LICENSE`).

The theme is based on [Academic Pages](https://github.com/academicpages/academicpages.github.io) by Stuart Geiger and
its maintainers. Academic Pages is based on the [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/),
© 2016 Michael Rose, released under the MIT License.

## Running locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

Alternatively, `docker compose up` serves the site at `localhost:4000`.
