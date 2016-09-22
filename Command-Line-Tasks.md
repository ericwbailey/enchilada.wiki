These are the different commands available to you to perform project-related tasks:

## NPM

- `npm run clean`: Removes everything in the `docs/` directory
- `npm run prebuild`: Silently runs the `clean` command
- `npm version patch`: Increments the patch number. Ex: `1.1.1` to `1.1.2`
- `npm version minor`: Increments the minor version number. Ex: `1.1.1` to `1.2.0`
- `npm version major`: Increments the major version number. Ex: `1.1.1` to `2.0.0`

### A note about caret ranges
If there is a caret flag (`^`) before the version number on a package, NPM will never install a version of that package that is higher than the first non-zero number. So for example, `^0.2.3` will allow installs of at least `0.2.3`, but not `0.3.0`.

## Gulp

- `gulp`:
- `gulp clean`:

