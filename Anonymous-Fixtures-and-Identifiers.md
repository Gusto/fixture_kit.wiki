# Anonymous Fixtures and Identifiers

Anonymous fixtures are declarations made via `fixture do ... end` and cached under an anonymous namespace.

## Identifier Derivation

Cache identifiers come from fixture context scope and adapter normalization:

- RSpec adapter strips `RSpec::ExampleGroups::` from group class name and underscores it.
- Minitest adapter underscores the test class name.

FixtureKit prefixes non-string identifiers with `_anonymous/`.

## Resulting Cache Paths

Cache files are written as:

```text
<cache_path>/_anonymous/<adapter-normalized-identifier>.json
```

Examples:
- `MyFeatureTest` -> `_anonymous/my_feature_test.json`
- `RSpec::ExampleGroups::Foo::WithFixtureKit::Hello` -> `_anonymous/foo/with_fixture_kit/hello.json`

## Callback Identifiers

Callbacks receive this same identifier string (without `.json`).
