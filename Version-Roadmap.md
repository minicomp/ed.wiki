# Ed Version Roadmap

_A rough idea of where Ed is headed..._

## ✅ [1.0.3](https://github.com/minicomp/ed/releases/tag/v1.0.3)
* Small fixes, documentation, etc. that I catch while getting up to full speed on the codebase
* Whitespace normalization ([#8](https://github.com/minicomp/ed/pull/8))

## ✅ [1.1.0](https://github.com/minicomp/ed/releases/tag/v1.1.0)
* Modernization and simplification of `<head>` semantics and metadata
* Include `prefix` attributes for OpenGraph and Dublin Core metadata
* `<head>` metadata better organized in relation to the default theme

## ✅[1.2.0](https://github.com/minicomp/ed/releases/tag/v1.2.0)
* Semantic HTML rewrite, esp. sectioning semantics (non-semantic `<div>` elements will remain until 3.0 version)
* Correct idiosyncrasies/inconsistencies in templates, particularly classes (e.g., `.poetry` vs. `.poem`, `.byline` vs. `.citation`)
* Backward-compatible adjustments to CSS _only_ to prevent improved semantics from affecting visual presentation; nothing should look any different in `1.2.x`

## ✅[1.2.1](https://github.com/minicomp/ed/releases/tag/v1.2.1)
* Improvements to README and other supporting files
* Corrections to example Ed texts
* Improvements to the `gemspec` file

## ✅[1.3.0](https://github.com/minicomp/ed/releases/tag/v1.3.0)
* Clean up CSS formatting
* Apply more uniform comment styles and spacing
* Improve organization of styles
* Reduce style duplication/in-block overrides

## 1.4.x
* Non-destructively remove inline JavaScript
* Refactor JavaScript files to leverage event listeners, etc.

## 1.5.x
* Revisit CSS for accessibility and touch-screen friendliness (see for e.g., [this issue](https://github.com/minicomp/ed/issues/4))
* Improve keyboard accessibility for navigation (see [this pull request](https://github.com/minicomp/ed/pull/14))

## 2.0.x
* Rewrite as necessary to conform to [Jekyll 4 release](https://jekyllrb.com/news/2019/08/20/jekyll-4-0-0-released/)
* Go all in on Gem-based theme
* Facebook/analytics isolation
* Move inlined content, URLs, identifiers (e.g., Alex’s Facebook stuff) as parameters into `_config.yml` under an `ed` namespace?
* Add checks across all includes and layouts for presence of any namespaces parameters
* Rewrite and version (1.0, 2.0) documentation to steer users away from all of the directory copying, etc. Only need to do that when overriding an include, template, etc. that’s part of the gem-based theme
* Move to new `jekyll-theme-ed2` repo and Gem (in keeping with the convention for naming Jekyll themes as Gems; see [Themes documentation on Jekyll](https://jekyllrb.com/docs/themes/#creating-a-gem-based-theme)). A separate repo, away from `minicomp/ed`, is necessary to introduce the breaking changes in 2.x without messing up older sites.
* GitHub does not appear to respect [Bundler version specifiers](https://bundler.io/v1.5/gemfile.html) when building `remote_theme` sites. So the repo will likely be `jekyll-theme-ed2`, in anticipation of `jekyll-theme-ed3` (see below).
* Create a separate `ed-starter` orphan branch that contains only `_texts` (using `.keep`), `_config.yml`, and `Gemfile`; perhaps also 404, search, etc. GitHub pages will serve from that branch.
* Maintain https://minicomp.github.io/ed/ as the project page for Ed., but serve from an orphaned `gh-pages` branch detailing the project's current and past versions
* Accommodate advances to the project and also versioned URLs at something like `minicomp.github.io/ed/v1/`, `minicomp.github.io/ed/v2/`
* Clean up the `jekyll-theme-ed2` repo to remove all of that unnecessary content from the Gem; update the `.gemspec` file accordingly
* Unclear at the moment what to do with `optional` directory and its contents, or the place those have in the Ed project

## 2.1.x
* Progressive web app foundations
* Caching, offline

## 3.0.x
* Create new `jekyll-theme-ed3` repo and Gem (in keeping with the convention for naming Jekyll themes as Gems; see [Themes documentation on Jekyll](https://jekyllrb.com/docs/themes/#creating-a-gem-based-theme))
* Structural template rewrite
* Style sheet rewrite and new look > move away from the Poole/Lanyon theme
* Vanilla JavaScript (no more third-party dependencies)

