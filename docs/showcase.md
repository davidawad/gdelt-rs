# Showcase

Every image is real program output, generated offline with no network and no keys. Test data is invented and keeps the real upstream layout.

```sh
docs/showcase/make-screenshots.sh           # both stages
docs/showcase/make-screenshots.sh --text    # run the commands (needs cargo)
docs/showcase/make-screenshots.sh --render  # SVG and PNG (needs rsvg-convert, from librsvg)
```

## A timeline decoded from an invented response

```sh
cargo run -q --example showcase
```

![A timeline decoded from an invented response](showcase/showcase.png)

## An article list decoded from an invented response

```sh
cargo run -q --example showcase_articles
```

![An article list decoded from an invented response](showcase/showcase_articles.png)
