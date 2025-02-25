# About these Notes
This is a living document for the migration to Blacklight 8 for TRLN shared code and local applications. All are encouraged to contribute to this document as you update the shared code and your local applications.

## Questions & Issues

If you encounter an issue or have a question not answered by this wiki, please post it in the `#trln_discovery_dev` Slack channel. Others will respond as they have bandwidth.

When reporting issues, it's helpful to share related public code, the last time it was working, and any other relevant details that might assist others in troubleshooting the issue.

# Blacklight 8 Branch

In the `trln_argon` repository, the [Blacklight 8](https://github.com/trln/trln_argon/tree/Blacklight-8) branch has been created, so all new related changes and fixes should be merged into this branch. When testing a local application, it should be pointed to the `Blacklight-8` branch.

# What's Different About Blacklight 8?

## Blacklight Community Resources on Blacklight 8
* [**Upgrading to Blacklight 8**](https://github.com/projectblacklight/blacklight/wiki/Upgrading-to-Blacklight-8) Blacklight wiki. See esp. [Upgrade Notes](https://github.com/projectblacklight/blacklight/wiki/Upgrading-to-Blacklight-8#upgrade-notes).
* The [Customizing Blacklight Tutorial Series](https://workshop.projectblacklight.org/) has an excellent walkthrough describing the basics of customizing a Blacklight 8 application, e.g., [Updating the home page](https://workshop.projectblacklight.org/v8.0.0.alpha/first_change/) (click the top-left hamburger icon to browse the navigation)

## Blacklight 8 Release Notes
* [v8.0.0](https://github.com/projectblacklight/blacklight/releases/tag/v8.0.0) (Mar 16, 2023)
* [v8.0.1](https://github.com/projectblacklight/blacklight/releases/tag/v8.0.1) (May 1, 2023)
* [v8.1.0](https://github.com/projectblacklight/blacklight/releases/tag/v8.1.0) (Nov 9, 2023)
* [v8.2.0](https://github.com/projectblacklight/blacklight/releases/tag/v8.2.0) (May 31, 2024)
* [v8.2.1](https://github.com/projectblacklight/blacklight/releases/tag/v8.2.1) (Jun 4, 2024)
* [v8.2.2](https://github.com/projectblacklight/blacklight/releases/tag/v8.2.2) (Jun 6, 2024)
* [v8.3.0](https://github.com/projectblacklight/blacklight/releases/tag/v8.3.0) (Jun 7, 2024)
* [v8.4.0](https://github.com/projectblacklight/blacklight/releases/tag/v8.4.0) (Sep 18, 2024)
* [v8.5.0](https://github.com/projectblacklight/blacklight/releases/tag/v8.5.0) (Oct 23, 2024)
* [v8.6.0](https://github.com/projectblacklight/blacklight/releases/tag/v8.6.0) (Oct 25, 2024)
* [v8.7.0](https://github.com/projectblacklight/blacklight/releases/tag/v8.7.0) (Dec 4, 2024)
* [More release notes](https://github.com/projectblacklight/blacklight/releases)

# Other Example TRLN Uses of Blacklight 8
* [Duke's Arclight app](https://archives.lib.duke.edu/) uses BL8. See [implementation notes](https://gitlab.oit.duke.edu/dul-its/dul-arclight/-/wikis/Notes-on-Upgrading-from-ArcLight-0.5-to-1.0), esp. parts about BL8 & Bootstrap 5. The BL8-based [arclight engine](https://github.com/projectblacklight/arclight) may provide a useful comparison point for the trln_argon engine.

# Major Areas to Explore

## Blacklight Plugins
* Per the [Upgrading to Blacklight 8 docs](https://github.com/projectblacklight/blacklight/wiki/Upgrading-to-Blacklight-8), not all plugins are currently compatible with BL8. TRLN Argon currently depends on three: 1) [blacklight_advanced_search](https://github.com/projectblacklight/blacklight_advanced_search/tree/main), 2) [blacklight_range_limit](https://github.com/projectblacklight/blacklight_range_limit), 3) [blacklight-hierarchy](https://github.com/sul-dlss/blacklight-hierarchy).
* [blacklight_advanced_search](https://github.com/projectblacklight/blacklight_advanced_search) might not be fully compatible. If that's true, is this the time to drop it and move to the native BL advanced search?

> **Resolution**: Continued using `blacklight_advanced_search` plugin, with local mods for Chosen.js facet select UI and disallowing Solr `POST` requests. Worked with BL community to create a `blacklight_range_limit` version (9) compatible with BL8; `trln_argon` uses it in a minimal fashion (without Javascript b/c the plugin no longer supports Sprockets for JS). The `blacklight-hierarchy` gem required no changes.

## Bootstrap 5
* [**Migrating to Bootstrap v5**](https://getbootstrap.com/docs/5.0/migration/) (official docs)
* There are _many, many breaking changes_ listed that will necessitate changes to most of our templates/partials, some components, several scripts/styles, and some helpers.
* Bootstrap 4 reached EOL in Jan 2023 and is no longer being maintained. It currently has at least one known security vulnerability. As of Sep 2024, [BL8 will no longer support BS4](https://github.com/projectblacklight/blacklight/commit/6c88903042d7ac0f8884f0a6fae1ff148f1ac76b).
* BS5 notably drops jQuery out-of-the-box

> **Resolution**: Removed all BS4 code in favor of BS5.

## jQuery
* We will need to decide whether TRLN Argon still depends on jQuery, esp. given that Bootstrap 5 does not
* If we are dropping jQuery, we need to rewrite all existing jQuery using ES6. We would also need to completely rewrite our Chosen-Rails fork as it depends on jQuery and is currently written in CoffeeScript.
  * Possible Chosen alternative https://github.com/Choices-js/Choices
* If we are retaining jQuery, we should revisit the version in use, and also ensure it is getting added appropriately as a dependency

> **Resolution**: Retained jQuery by explicitly adding `jquery-rails` gem `v4.6+`, which uses jquery `3.7+`.

## SCSS (DartSass?)
* The `sassc-rails` gem currently used by TRLN Argon has been unmaintained since 2019 and is deprecated. We have to drop it.
* It is possible that we may no longer need to support Sass. But if we do, we need a modern way to do it, e.g.:
* [DartSass-Rails](https://github.com/rails/dartsass-rails) (see https://guides.rubyonrails.org/asset_pipeline.html#dartsass-rails) which does not depend on Node.js
* [CSSBundlingRails](https://github.com/rails/cssbundling-rails) (see https://guides.rubyonrails.org/asset_pipeline.html#cssbundling-rails) depends on Node.js
* It seems there's some effort to phase out sprockets https://github.com/rails/rails/pull/52887

> **Resolution**: Replaced `sassc-rails` with `dartsass-sprockets` and did a bit of dependency wrangling to continue compatibility with ruby 3.0 for the institutions still stuck using it. It proved infeasible to use `dartsass-rails` given [its limitations](https://github.com/rails/dartsass-rails/issues/43) dealing with some `trln_argon` dependencies that still need sprockets-specific processing.

## JavaScript Packaging
* Rails support for JS tooling changes frequently. The Blacklight engine GitHub repo does not seem to have up-to-date info or recommendations here. 
* The [Rails Asset Pipeline docs](https://guides.rubyonrails.org/asset_pipeline.html) provide a solid overview.
* Out of the box, Rails steers implementers to use [ImportMaps](https://github.com/rails/importmap-rails) for managing JS and [Sprockets](https://github.com/rails/sprockets) for CSS.
* Just my two cents (Dean), but I like https://vite-ruby.netlify.app/guide/rails.html for asset management. It might be too much as we currently don't transpile any JS.

> **Resolution**: Kept Sprockets for handling JS in the asset pipeline for now rather than implementing `propshaft`, `vite`, `jsbundling-rails`, `importmap`, or other tooling. Note we created a proof-of-concept [proof-of-concept branch with a commit](https://github.com/trln/trln_argon/commit/9db1070683f70f3a019b255f6138cf44da1db91c) that demonstrates what would be needed to switch to `importmap`

## Code Style
* Rubocop has been valuable for consistent / clean code; need to update and ensure proper configuration
* Can/should we introduce more linting tools, e.g., [ERBLint](https://github.com/Shopify/erb_lint), [ESLint](https://github.com/eslint/eslint), etc.? 

> **Resolution**: Updated rubocop rules to validate against 3.x but did not add more automated linting like `eslint` in CI; devs are free to use such tools locally if desired but not required.

## Other Dependencies
* We need to ensure all TRLN Argon's dependencies are up to date
* E.g., we should no longer retain any code/tests accommodating Ruby < 3.0 or Rails < 7.1
* Note that some partners will need to remain on Ruby 3.0 until 2025, so we will need some workarounds for 3.0 compatibility

# What Has Changed in `trln_argon` in the Upgrade to Blacklight 8?

## Summary of dependency changes
* `blacklight` 7 -> 8
* `bootstrap` 4 -> 5
* `blacklight_range_limit` 7 -> 9
* replaced `sassc-rails` with `dartsass-sprockets`
* dropped trln fork of `chosen-rails`, instead vendored its compiled assets within `trln_argon`


## Summary of changes to Views/Components
* Blacklight's `app/views/catalog/_search_sidebar.html.erb` is deprecated and replaced by `app/components/blacklight/search/sidebar_component.html.erb`, which is now rendered by `app/views/catalog/index.html.erb`. To account for this, the following changes were made in `trln-argon` via [https://github.com/trln/trln_argon/pull/436](https://github.com/trln/trln_argon/pull/436):
  * Override `app/views/catalog/index.html.erb` to render custom `catalog/local_filter` partial above facets
  * Modify `app/views/catalog/_local_filter.html.erb` to include markup previously rendered by `app/views/catalog/_search_sidebar.html.erb`
  * Add deprecation note to `app/views/catalog/_search_sidebar.html.erb`
* The `app/views/catalog/_document_action.html.erb` partial is deprecated. Tools are now rendered via `ShowToolsComponent` and `ActionComponent`, and icons were added by overriding the label method in `ActionComponent`.
* The `app/views/catalog/_document.html.erb` and `app/views/catalog/_index.html.erb` partials are deprecated. Documents and metadata are now rendered via `TrlnArgon::DocumentIndexComponent` (on the "results" page) and `TrlnArgon::DocumentShowComponent` (on the "full record" page), and `app/views/catalog/_show_main_content.html.erb` has been changed to use the latter instead of rendering a series of partials. Use of tese components are set in the `controller_override.rb` with `config.[index|show].document_component = TrlnArgon::Document[Index|Show]Component`.

# Bootstrap 4 to 5 Updates to trln_argon

## Migration Guide

https://getbootstrap.com/docs/5.0/migration/

## PR: https://github.com/trln/trln_argon/pull/437

#### Note: If a change from the guide is not mentioned below it was either non-breaking or not found in our application as far as I can tell

## SASS Changes:

https://getbootstrap.com/docs/5.0/migration/#sass

- We needed to bump up the breakpoint one level. Previously bootstrap used the next breakpoint

See https://github.com/trln/trln_argon/pull/437/commits/90705c727121d5e1ccea0b2365ffff9a8019001a

## Grid Changes:

https://getbootstrap.com/docs/5.0/migration/#grid-updates

- Updated `.no-gutters` to `.g-0`

See https://github.com/trln/trln_argon/pull/437/commits/818bc8cad83838e022f3d6aff12549bd8cf262ed


## Form Changes:

https://getbootstrap.com/docs/5.0/migration/#forms

- .form-group removed. Updated to using `.mb-3` or `.mb-4` for spacing
- Updated `.custom-select` to `.form-select`
- `.input-group-append` was removed. Layout looks fine with the class removed
- `.form-text` no longer sets display, allowing you to create inline or block help text as you wish just by changing the HTML element. (We use form-text in bookmarking, but unable to check this as bookmarks don’t currently work.)
See https://github.com/trln/trln_argon/pull/437/commits/4ce59ecbde28576a2a34757fe55fab6533b07d1e


## Component Changes:

https://getbootstrap.com/docs/5.0/migration/#components

### Badges:

https://getbootstrap.com/docs/5.0/migration/#badges

- Updated `.badge-info` to `.bg-info`

See https://github.com/trln/trln_argon/pull/437/commits/4ce59ecbde28576a2a34757fe55fab6533b07d1e

- `.bg-info` removed entirely as we were overriding `.badge-info` to make the background gray, which is the default.

See https://github.com/trln/trln_argon/pull/437/commits/3e7ebec9cf2a19e59ce8474c2d9d8ef8d4da17cc

### Close Buttons:

https://getbootstrap.com/docs/5.0/migration/#close-button

- Updated `.close` to `.btn-close`
See https://github.com/trln/trln_argon/pull/437/commits/4ce59ecbde28576a2a34757fe55fab6533b07d1e

### Jumbotron:

https://getbootstrap.com/docs/5.0/migration/#jumbotron

Recreated jumbotrons in this commit https://github.com/trln/trln_argon/pull/437/commits/89a25b435031520faa97afe51ddb972919c1b360

### Utilities:

https://getbootstrap.com/docs/5.0/migration/#utilities

- Updated `.font-weight-bold` to `.fw-bold`
- Updated `.float-left` to `.float-start`
- Updated `.float-right` to `.float-end`

https://github.com/trln/trln_argon/pull/437/commits/74259142ecf07cd072aac22700b598ccdca1ae62

### Helpers:

https://getbootstrap.com/docs/5.0/migration/#helpers

- Updated `.sr-only` to `.visually-hidden`

See: https://github.com/trln/trln_argon/pull/437/commits/23d00fba2ba5802dcdd9f076869323a910c085d8

## JavaScript Changes:

Bootstrap data attributes are now namespaced to `data-bs-x`

Updated built in BS 5 data attributes here https://github.com/trln/trln_argon/pull/437/commits/cc5c4ff787f900370edcaeeeed0083440d30094a




