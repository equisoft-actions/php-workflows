# php-workflows
Github workflows for PHP

## OpenAPI configuration

The PHP application workflow accepts an optional `openapi-config` input: a JSON
array of `key=value` strings. Each entry is passed to the OpenAPI generator as a
separate `--config` option. The default is `[]`.

```yaml
with:
  openapi-paths: '["src"]'
  openapi-config: '["cleanup.enabled=false", "operationId.hash=false"]'
```

Available configuration keys depend on the installed `swagger-php` version.
The `openapi-paths` input is also a JSON array; each entry is passed as one path.
