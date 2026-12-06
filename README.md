<div align="center">
  <img src="https://peisar.suseejs.org/peisar.svg" width="128" height="128" alt="Peisar" />
  <h1>Peisar Utils</h1>
  <p>Native Node.js utilities for Peisar SSG</p>
</div>

## Install

```sh
npm install peisar-utils
```

## Usage

The package provides helpers for Markdown front matter, YAML and TOML parsing,
ignore rules, and debounced filesystem watching.

```js
const { splitMatter, toml, yaml } = require("peisar-utils");

const { frontMatter, body } = splitMatter(`---
title: Hello
---
Page content`);

const metadata = yaml.yamlParser(frontMatter.slice(4, -3));
const config = toml.parseToml('site = { title = "Peisar" }');

console.log(metadata.title, body, config.site.title);
```

## API

### Markdown front matter

`splitMatter(source)` returns an object with `frontMatter` and `body` fields.
`frontMatter` contains the opening and closing `---` delimiters, or is `null`
when the source does not begin with a valid front matter block. In that case,
`body` contains the original source.

### YAML

- `yaml.yamlParser(source)` parses YAML into a JavaScript value.
- `yaml.loadYaml(filePath)` reads and parses a YAML file. Relative paths are
  resolved from the process's current working directory.

### TOML

- `toml.parseToml(source)` parses TOML synchronously.
- `toml.parseTomlAsync(source)` parses TOML asynchronously.

Both functions return nested JavaScript objects and arrays. TOML datetime
values are returned as ISO-8601 strings.

```js
const settings = toml.parseToml(`
title = "Peisar"
ports = [3000, 3001]

[server]
enabled = true
`);

console.log(settings.server.enabled); // true
```

### Ignore rules

Create `new ignore.IgnoreMatcher(patterns)` with glob-like patterns. Blank lines
and lines starting with `#` are skipped. Prefix a pattern with `!` to re-include
a match; the last matching pattern determines the result.

- `matcher.isIgnored(path)` checks a path.
- `matcher.filterIgnored(paths)` returns paths that are not ignored.

```js
const matcher = new ignore.IgnoreMatcher(["dist", "*.tmp", "!keep.tmp"]);

matcher.isIgnored("dist/output.js"); // true
matcher.isIgnored("keep.tmp"); // false
```

### Filesystem watcher

`new watch.FsWatcher(callback, options?)` creates a debounced watcher.
`options` may include `debounceMs` (defaults to `100`) and `ignore` (glob
patterns excluded from events). The callback receives events with `kind`
(`"create"`, `"modify"`, or `"remove"`) and `path` fields.

- `watch(targets, recursive?)` starts watching a path or an array of paths.
  Watching is recursive by default.
- `unwatch(targets)` stops watching a path or an array of paths.
- `close()` stops the watcher and releases its callback.

```js
const watcher = new watch.FsWatcher((event) => {
  console.log(event.kind, event.path);
}, { debounceMs: 150, ignore: ["node_modules/**"] });

watcher.watch("./content");
// Call watcher.close() when the watcher is no longer needed.
```

## License

Apache-2.0
