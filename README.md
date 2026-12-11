# nerjik-problems

Open mathematical problem bank for [nerjik](https://nerjik.com) (`https://github.com/nkorgik/nerjik-problems`).

## Structure

All portable problem sets live under [`problems/`](./problems/), organized by mathematical area and topic:

```text
problems/
  linear-algebra/
    normed-vector-spaces.json
  number-theory/
    modular-arithmetic.json
  ...
```

See [`problems/README.md`](./problems/README.md) for the portable JSON schema and validation/sync commands.

## Contributing

1. Add or edit a `.json` file under `problems/<area>/<topic>.json`.
2. Make sure every problem has a unique `key`, clear LaTeX formatting, hints, a rigorous solution, and a 4-option verification quiz.
3. Open a pull request. By contributing, you agree that your contributions are licensed under **CC BY-NC-SA 4.0**.

## License

All problems and content in this repository are licensed under the **[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)](./LICENSE)**.

- **Attribution (BY):** Credit **nerjik** and link to `https://github.com/nkorgik/nerjik-problems`.
- **NonCommercial (NC):** Free to share and adapt for non-commercial educational and research use.
- **ShareAlike (SA):** Derivatives must be distributed under the same CC BY-NC-SA 4.0 license.
