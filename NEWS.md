# qnp 0.0.0.9012

* The documentation site is now built by the shared `altdoc-multiversion-docs.yml` workflow
  in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) instead of this package's own copy.
  One job builds the site with a token that can only read, and a second job deploys it.
  A pull request's preview is now removed when the pull request closes,
  the navbar shows the version beside the title,
  and a prerelease no longer gets a folder of its own on the site.

# qnp 0.0.0.9011

* The `/document` and `/style` comment commands now refuse to push when someone resets the branch while they run,
  and stop when the patch changes any file other than the ones that the command writes.

# qnp 0.0.0.9010

* The `/document` and `/style` comment commands no longer run a pull request's code with a token that can write.
  One job runs the code with a token that can only read, and a second job pushes the changed files.
  The commands refuse a pull request from a fork, since the workflow's token cannot push there,
  and stop when the branch changes while they run.

# qnp 0.0.0.9009

* The workflows now ask for only the permissions that they need.
  Apart from the Copilot setup, the checkout steps in this repository's own workflow files
  no longer store the job's token.
  A new check, `lint-workflows.yml`, fails a pull request that brings such a problem back.

# qnp 0.0.0.9008

* The workflows now name each action from outside the lab by its full commit,
  with the version in a comment, so an action's owner cannot change the code that they run.

# qnp 0.0.0.9007

* The documentation check (`R-check-docs.yml`) now calls the shared `check-extra.yml` workflow
  in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) instead of carrying its own copy.
  It checks the same files as before.

# qnp 0.0.0.9006

* The README links the decision to keep `{qnp}` separate from the notes sites (#14).

# qnp 0.0.0.9005

* `scale_colour_morrison()` and `scale_fill_morrison()` now accept 8 to 11 groups,
  using the `rcartocolor` `"Safe"` palette without its grey, with a warning that colour alone does not separate that many groups.
  All colours change at the switch from 7 to 8 groups.
  More than 11 groups is an error.
  The scales now pass `...` to `ggplot2::discrete_scale()` instead of to the `ggokabeito` scales,
  so `alpha` is no longer accepted (#13).
  The decision and the colorblind comparison behind it are in the
  [decision record](https://github.com/Morrison-Lab/qnp/blob/main/inst/decisions/0001-colour-palette.md).

# qnp 0.0.0.9004

* `scale_colour_morrison()` and `scale_fill_morrison()` now call the `ggokabeito` package's Okabe-Ito scales instead of using a typed-out vector of colours. The colours and their order do not change (#11).

# qnp 0.0.0.9003

* New `theme_morrison()`, `scale_colour_morrison()` and `scale_fill_morrison()`:
  a ggplot2 theme (from the rme notes, with the sites' page colours)
  and an Okabe-Ito colorblind-safe palette shared by the notes sites (#9).

* `R CMD check` no longer reports the `vignettes/macros/.claude` directory of the `macros` submodule as a hidden directory.

* The documentation check no longer fails when a newer `roxygen2` only rewrites
  the `Config/roxygen2/version` or `RoxygenNote` field in `DESCRIPTION`.
  It still fails on any other change to `DESCRIPTION`, `NAMESPACE`, or `man/`.

* Reset the version to 0.0.0.9000.
  The package template's inherited 1.0.2.x version was never a release of `{qnp}`.
* `interactive_plot()` now errors if `alt` is missing, empty, or not a single string,
  in every output format, so a figure cannot ship without alt text.
* Created `{qnp}` ("quarto-notes plots") from the
  [`Morrison-Lab/rpt`](https://github.com/Morrison-Lab/rpt) package template.
* Added `interactive_plot()`,
  which renders a `{ggplot2}` plot as an interactive `{plotly}` widget
  with a text alternative (`alt`) in HTML output,
  and returns the plot unchanged in other output formats.
