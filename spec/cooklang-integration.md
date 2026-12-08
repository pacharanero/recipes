# Cooklang integration idea

Status: deferred, recorded on 8 December 2026. This is a possible future side project, not an approved implementation plan or a requirement for the recipe site. The current Markdown format and quantity-scaling draft remain unchanged.

## Possible approach

Add opt-in support for [Cooklang](https://cooklang.org/docs/spec/) recipes alongside existing Markdown. A standalone build tool could use the existing [Cooklang Rust parser](https://github.com/cooklang/cooklang-rs) to generate readable Markdown and structured recipe data before Zensical runs. Converted recipes would have one editable Cooklang source, never two independently maintained versions.

Potential benefits include ingredient scaling, downloadable `.cook` files, timers and eventual shopping lists. No Cook Cloud subscription or server-side service should be required.

## Constraints if revisited

- Preserve existing page URLs, navigation, search, attribution and plain Markdown recipes; preserve heading anchors where practical.
- Keep generated recipe pages useful without JavaScript and readable on GitHub. Clearly mark generated Markdown and prevent overwriting handwritten files.
- Extend policy checks, indexes, preview watching and CI rather than bypassing them. Do not touch working brewery records or guides.
- Start with a cocktail, a multi-component dish and a preserve; review ingredient quantities and instructions manually before any wider conversion.
- Use an upstream parser and conformance tests. Test ranges, optional and repeated ingredients, fractional counts, fixed quantities, safe HTML and recipe-reference path containment.
- Reconcile Cooklang with the existing quantity-scaling draft before implementation. The draft's `{50 ml}` syntax is not Cooklang; avoid maintaining competing scaling systems for the same recipe. Review rounding and quantities repeated in instructions.

## Reusable integration

If the pilot proves useful, a reusable renderer/build tool with a thin Zensical adapter could be shared independently. A Python Markdown extension is another option for embedded recipe blocks, subject to compatibility testing.

As checked during the December 2026 discussion, Zensical does not execute arbitrary MkDocs plugins and its public Module API is still forthcoming. Recheck the [plugin documentation](https://zensical.org/docs/compatibility/mkdocs/plugins/) and [roadmap](https://zensical.org/roadmap/) before choosing an integration API. Keep the renderer independent so a future native module can wrap it without a rewrite.

No package publication, new repository, migration or implementation is authorised by this note. Revisit only if the maintainer chooses to pursue the side project.
