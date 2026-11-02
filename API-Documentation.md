# API Documentation

The Kotlin API reference is generated from the KDoc comments in the source with
[Dokka](https://kotl.in/dokka) and published automatically on every push to `main`.

**Browse it here:** https://cmput-301-turing.github.io/turing/

## Generating it locally

```
./gradlew :app:dokkaGenerate
```

Then open `app/build/dokka/html/index.html` in a browser.

## Writing docs

- Add a KDoc comment (`/** ... */`) above any class, function or property.
- Package and module descriptions live in `app/Module.md`.
- Use `[ClassName]` inside a comment to link to another documented symbol.
