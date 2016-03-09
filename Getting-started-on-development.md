# Prerequisites

First off, see the installation docs for [Laravel](https://laravel.com/docs/5.2/installation). This will give you an idea of PHP versions and prerequisite libraries etc.

In addition, you'll also need...

### MySQL Database
* Primary relational data store (images, users etc)

### Redis _(at some point)_
* Metadata and statistics.
* Likely to be used as an image URL to image hash lookup later on for cache servers.

### Composer
* PHP dependency manager.

### Node
* Used to provide Gulp which is for Laravel Elixir, below.

### Laravel Elixir
* This ties gulp and Laravel together, allowing gulp assets to be referenced in Laravel's blade templates.


# Get some code

We split the service into three repositories:

* *Website* _The cubeupload.com frontend. All the looks and none of the brains._
* *Logic* _The "business logic". This repo contains classes used by both web and image server._
* *Image Server* _The [iu].cubeupload.com image server. Logs stats and caches popular images._

These can be found at:

cubeupload/website
cubeupload/logic
cubeupload/image-server

Both `website` and `image-server` use classes from `logic`. The `logic` repo can be found in the composer.json file for the other repos.

Run `composer update` to pull in all the necessary requirements.