# Configuration and Adapters

Use configuration to set fixture locations, cache locations, adapter behavior, and callback hooks.

## Basic Configuration

```ruby
FixtureKit.configure do |config|
  config.fixture_path = Rails.root.join("spec/fixture_kit").to_s
  config.cache_path = Rails.root.join("tmp/cache/fixture_kit").to_s

  config.adapter(FixtureKit::RSpecAdapter)
end
```

## Adapter Concept

Adapters isolate fixture generation inside framework-specific execution flow.

- `FixtureKit::RSpecAdapter` executes generation in an internal RSpec example.
- `FixtureKit::MinitestAdapter` executes generation in an internal `ActiveSupport::TestCase` test.

Custom adapters should subclass `FixtureKit::Adapter`.

## Canonical Signatures and Defaults

For exact method signatures, defaults, callback contracts, and errors, use the canonical in-repo reference:

- [`docs/reference.md`](https://github.com/Gusto/fixture_kit/blob/main/docs/reference.md)
