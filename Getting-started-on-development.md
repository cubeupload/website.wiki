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

All the necessary code can be found in this repo. After cloning the repo, run `composer update` to pull in all the necessary prerequisites.