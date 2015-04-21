## Preamble:

It may be handy to provide an article on popular projects utilizing io.js (and also support from hosting services, version managers, etc.) There's not enough content collected to warrant a new page, but as soon as this list gets longer, we could convert it to appear on the site.

## Hosting: ##

- **[Heroku](https://heroku.com)**, using `{engines: {"iojs": "1.0.1"}}`
- **[EvenNode](http://www.evennode.com)**, available through application settings

## CI: ##
- **[Codeship](https://codeship.com)** supported [through nvm](https://codeship.com/documentation/languages/nodejs/#iojs)

- **[Travis CI](https://travis-ci.com)**, supported [through nvm](http://docs.travis-ci.com/user/build-environment-updates/2015-02-03/#iojs_support)

```
language: node_js
node_js:
  - iojs
```


## Misc. ##

- **[semver.io](http://semver.io/)** via https://semver.io/iojs/versions

## Projects powered by io.js ##

- [Atom](https://github.com/atom) (the hackable editor) by GitHub uses [their own fork](https://github.com/atom/node) of io.js
- [NW.js](http://nwjs.io/) (previously known as "node-webkit") uses io.js