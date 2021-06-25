The Metadata section is not 'standard' JSON schema but the idea is to use this section to provide more detail about the context of Murmurations schemas.

So Creator name and url should be the name of the person / Org creating the schema and a url which someone could visit to find out more about you / your Org. e.g.

```
metadata": {
"creator": {
"name": "Murmurations Network",
"url": "https://murmurations.network/"
},
```

### File names and version numbers

The idea is to use [semver](https://semver.org/) for versions numbers and file names as per the format: major.minor.patch e.g. `my_schema-v1.1.1.json`
with only the major version changes introducing backwards-incompatible changes to the schema.

Breaking change would be anything that could cause data that was valid against the previous version to be invalid against the new version (eg. smaller max size, removed enum values, more restrictive regex pattern, new required fields).

Regarding minor and patches, our thought is that a minor change could be any non-breaking change that affects the data (or potential data) in any way (eg new non-required fields, additional enum values, etc.), and a patch would be a change to parts of the schema that don't change the data, such as rewording field descriptions (presuming the meaning of the field stays equivalent), schema annotations, re-ordering fields, or moving fields between the library and the schema itself (eg, moving a field definition out of the schema and into the library).

So, file names should also be updated accordingly:

The name should be the name of your schema, using underscores, appended with a hyphenated version number as per semver, e.g.
`my_schema-v1.1.1.json` or `solidarity_economy_schema-v1.1.1.json`

#### Is version enforced or otherwise used for anything?

It's not enforced, but the idea is to increment it every time you make a change to your schema. The point is to avoid making breaking changes within the same version number, so the safest way to do it is to increment it whenever a change is made. Even just changing the spelling of a data field is a breaking change.

Please ensure that the version number is incremented each time a schema or field is updated. This is especially important for fields in particular since multiple schemas will be relying on previous versions.

### Purpose and url

Purpose and url are more detail about the objective of your schema and a url which someone can visit to find out more detail about the specific schema e.g.

```
"schema": {
  "name": "test_schema-v1.0.0",
  "version": 1.0.0,
  "purpose": "A test schema to present profiles on the test map.",
  "url": "https://murmurations.network/schemas/test_schema"
}
```