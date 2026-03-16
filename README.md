# single_file

Bundle any npm package or GitHub repo into a single `.js` file using esbuild.

## Usage

```bash
node single_file.js <package|github-url> [--minify] [--runtime=node|browser]
```

- `--minify` — minify the output
- `--runtime=node` — target Node 14+ (default)
- `--runtime=browser` — target ES2017

## Examples

```bash
node single_file.js xml2js
node single_file.js xml2js@0.6.2 --minify
node single_file.js https://github.com/Leonidas-from-XIV/node-xml2js --runtime=browser
```

Output is written to the current directory as `<package>_<version>[.min].js`.

esbuild is installed automatically if not found globally.
