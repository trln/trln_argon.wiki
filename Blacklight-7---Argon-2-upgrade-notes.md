# About these Notes
This is a living document for the migration to Blacklight 7 for TRLN shared code and local applications. All are encouraged to contribute to this document as you update your local applications.

## Questions & Issues
If you run into an issue or have a question not answered by this wiki, please Slack the trln_discovery_dev channel. There is a lot of work to update local applications, but others will answer questions as they have bandwidth.

For reporting issues, it is helpful to share related public code, when it was last working, and other relevant details that might help others troubleshoot the issue.

# Argon 2 Branch
TRLN shared Argon code was updated to Blacklight 7. All local apps should be point to the branch `argon-2`.

[https://github.com/trln/trln_argon/tree/argon-2](https://github.com/trln/trln_argon/tree/argon-2)

## What changed from Argon 1?
Summary of version changes that local apps should at least match:
* Rails 6.1
* Ruby 2.6 or 2.7 (Ruby 3 is something people could use, but we won't be able to provide assistance for Ruby 3 at this time)
* Bootstrap 4 (https://getbootstrap.com/docs/4.0/migration/)
* Blacklight 7.24.0 (in Gemfile: `~> 7.24.0`) (7.25 is a bit of a moving target right now so the team decided to pin to 7.24 so local development could proceed; we will need to revisit updating to 7.25 or 8 later)
  * https://github.com/projectblacklight/blacklight/wiki/Update-to-Blacklight-7.0.1
  * https://github.com/projectblacklight/blacklight/wiki/Configuration---Results-View

# This is a to-do list

* After upgrading the Rails gem version, do the following _in order_:
  1. run `bundle exec rails active_storage:install`
  2. run `bundle exec rails app:update` -- this starts an interactive process allowing you to edit various configuration 
     files, view diffs, and so forth.  If you have local configuration, it's kind of dangerous to type 'Y', so use `d` and `n` a lot.  If you do overwrite a file and it breaks or you lose some customisations, `git checkout -- [path to file]` is your friend.
* note Rails 6 demands that all the stuff needed to support `ActiveStorage`, which we are not using, be installed, and some of that involves database tables and hence migrations.  So you'll need to run `bundle exec rails db:migrate` and you should probably add `config.active_storage.service = :local` to `config/application.rb` (or to individual environment files, but we're _globally_ not using it so ...).  This may still break, because it will create a migration to create a table that already exists, so you can add `if_not_exists:true` to the failing migration and we'll have inconsistent tables that we're not using.  Adjust tables manually if you have the time.  (_this advice will need to be updated for production_)

* (for development only) enabled better_errors console on error pages in development by ensuring the following is in
  `config/environments/development.rb` : 
```ruby 
  require 'socket'  
  local_ip = IPSocket.getaddress(Socket.gethostname)
  BetterErrors::Middleware.allow_ip! local_ip if defined? BetterErrors && Rails.env == :development
```
   something like this might already be present with a hard-coded IP
* need `require 'blacklight'` at the top of `config/initializers/blacklight_configuration.rb` 
* layouts have changed -- `Blacklight::Controller` has added `#determine_layout` method (which must be configured, as it's installed by the generator) to dynamically determine the layout for any given request; this should go in your `ApplicationController`
* various JS/CSS changes as noted under `app/assets`
   - `bootstrap-sprockets` should not be used (even though we are using Bootstrap and sprockets ...)
   - any references to Blacklight CSS will probably need to be retooled (see below); one example is that `blacklight/core` is no longer a JS asset, so should be removed.

* *Advanced Search* has changed a bit, currently we are exploring how to serve the advanced search page from `/advanced` and `/advanced_trln` as it was in the Argon 1.x series but for now it's moved to `/catalog/advanced` and `/trln/advanced`.  Some internal application links ("Edit Search", for example) may be broken right now for this reason.  If we are unable to move things back to the old URLs, you may have to tweak your Apache configurations to redirect `/advanced` and `/trln_advanced` to the slashy versions.  This note will be struck out should we get this resolved in the application.

## Zeitwerk Mode

* read and understand https://guides.rubyonrails.org/classic_to_zeitwerk_howto.html --especially if classes are not being found when you think they probably should be.
* one thing Zeitwerk (responsible for loading application pieces) does is enforce certain assumptions about class names in certain files, e.g. `app/services/my_nifty_service.rb` had better define a class named `MyNiftyService` and not `MYNiftyService` or Zeitwerk will prevent startup.  It will also aggressively preload controllers -- even ones you may not be using -- so it will find various errors if classes have moved or been removed, that otherwise wouldn't be showing up. _*this only happens in production mode*_ so be sure to set `RAILS_ENV` to `production` while testing to catch these things.


* changes to controller methods:
    - if you are using bare `fetch` to fetch documents, that should be `search_service.fetch`
* changes to models
    - `Blacklight::Utils` is gone in BL 7 (User model)
    - remove `:trackable` from devise (User model)

* various partial/template changes
   - `blacklight.suggest_index_path` will fail, use `suggest_index_catalog_path` instead (look at `bundle exec rails routes` for this kind of thing)
   - if you have overrides for displaying the field groups on the full record page (subjects, other details etc.) these are now rendered via viewcomponents.
   - anything referencing `ajax_modal` partial should use `blacklight_modal` (or the dashed version if in JS/CSS)

*  diff for NC State application controller for layouts and removed methods:
```ruby
class ApplicationController < ActionController::Base
   # Adds a few additional behaviors into the application controller
   include Blacklight::Controller
-  layout 'blacklight'
+  layout :determine_layout if respond_to? :layout
+  # layout 'blacklight'
 
   protect_from_forgery with: :exception
-  skip_after_action :discard_flash_if_xhr
   helper TrlnArgon::Engine.helpers
``` 

* We will probably need to start overriding some templates that are now hosted with [ViewComponents](https://viewcomponent.org) (ongoing)
  * sample PR for `trln_argon` outlining the process: https://github.com/trln/trln_argon/pull/318

* deployment will have to respect Rails 6' security measure where the hostname must be specified (https://blog.saeloun.com/2019/10/31/rails-6-adds-guard-against-dns-rebinding-attacks.html) -- even for dev, NC State will need to add `catalog-local.lib.ncsu.edu` or similar to enable pulling in shared headers via CORS (NC State only; y'all can probably use `localhost`).  In production, will have to pull hostname(s) from environment
* investigate vendoring for JS and CSS (so we can use importmaps in rails 7 or just keep using sprockets) -- not required!
* there are a lot of deprecation warnings generated via https://github.com/cbeer/deprecation and there's not much we can do about a lot of them (some are thrown by code in Blacklight) so we should look into globally silencing deprecation warnings in production, at least.
  ** for that, add 

`Deprecation.default_deprecation_behavior = :silence`

to 

`config/environments/production.rb` 

in your app.

## JS/Assets

Blacklight's JavaScript is using reasonably new ES6 syntax that is actually probably supported in most of the browsers you are supporting, but you may be using compressors/minifiers (such as `uglifier`), especially when precompiling assets for production, that aren't fully up to date on all this stuff.  Unfortunately [uglifier doesn't support 'optional chaining', a feature from 2020](https://github.com/lautis/uglifier/issues/174) and so you should probably investigate some other compressor/compiler, such as https://github.com/ahorek/terser-ruby as recommended by the Rails project itself: https://github.com/rails/sprockets/pull/713

Or something else -- just warning you uglifier won't work any more.  If you want to use terser, find the line in your Gemile that says something like `gem 'uglifier', '~> something'` and replace it with `gem 'terser', '~> 1.0'` and you should be good to go. Note that, like `uglifier`, `terser` is a wrapper around a JavaScript library and so needs an `execjs` compatible runtime (such as `nodejs`) installed to run.  You would typically only use `uglifier` or `terser` when running `assets:precompile` as part of a production deploy.

JavaScript generation has changed a bit; see https://github.com/projectblacklight/blacklight/wiki/Using-Sprockets-to-compile-javascript-assets#customization-options (one-time)

Since every application needs to have a copy of `blacklight/blacklight.js` that does not include the "stock" version of `autocomplete.js`,
we need to generate the equivalent for ourselves (in BL 7, `blacklight.js` is precompiled with this included).  You need to make two changes
to your application:

1. allow searching for JS assets under `app/javascript` (which is where BL keeps this code now)
2. Create a `blacklight/blacklight.js` that does not include their `autocomplete.js`

The above two adjustments can be applied in your application by running

    $ bundle exec rails trln_argon:regenerate_blacklight_js

### Popper 

This may or may not be necessary, depending on your application, but if you see warnings in the JS console similar to `Bootstrap dropdowns require Popper', add 

`//= require popper` 

near the top of your `/app/assets/javascripts/application.js`

## CSS/SCSS

* you may have been relying on Bootstrap-specific class names for some styling, e.g. `.hidden` from BS is gone, replaced by `.d-none` -- see the upgrade guide at the top for more.
* variables that used to be defined in `app/views/stylesheets/trln_argon_variables_defaults.scss` have changed ([v1.3.29](https://github.com/trln/trln_argon/blob/v1.3.29/app/assets/stylesheets/trln_argon/trln_argon_variables_defaults.scss) vs. [current argon-2 branch](https://github.com/trln/trln_argon/blob/argon-2/app/assets/stylesheets/trln_argon/trln_argon_variables_defaults.scss)); if you have local SCSS stylesheets that reference them, your assets may not compile or you will not be overriding them correctly.

* search(?) breadcrumbs have changed classes -- `.filterName` is now `.filter-name` -- there are probably more examples of these (camel case =&gt; dashed), need to scan CSS rules


* many `col-md-*` classes have changed, usually for the better, but sometimes prompted by changes in BL 7 -- whenever we see spacing issues this is a potential culprit
