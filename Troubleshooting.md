# Troubleshooting

## Cache Missing

Error:

```text
FixtureKit::CacheMissingError
```

Meaning: cache file was not generated before mount.

Checks:
- Fixture was declared in that context/class.
- Framework entrypoint is required (`fixture_kit/rspec` or `fixture_kit/minitest`).
- Cache path is writable.

## Fixture Definition Not Found

Error:

```text
FixtureKit::FixtureDefinitionNotFound
```

Checks:
- File exists at `<fixture_path>/<name>.rb`.
- File returns `FixtureKit.define { ... }`.

## Multiple Fixture Declarations

Error:

```text
FixtureKit::MultipleFixtures
```

Meaning: same context/class declared `fixture` more than once.

Fix: keep one declaration per context/class; use nested scope/class override instead.

## Invalid Declaration

Error:

```text
FixtureKit::InvalidFixtureDeclaration
```

Checks:
- Provide exactly one of name or block.

## Runner Started Twice

Error:

```text
FixtureKit::RunnerAlreadyStartedError
```

Meaning: internal startup invoked more than once in same runner instance.

Fix: avoid manually calling `FixtureKit.runner.start` in tests that already use entrypoints.

## Verify Callback Wiring

Use temporary logging:

```ruby
FixtureKit.configure do |config|
  config.on_cache_save { |fixture| puts "save: #{fixture.identifier} (#{fixture.path})" }
  config.on_cache_saved { |fixture, duration| puts "saved: #{fixture.identifier} in #{duration}" }
  config.on_cache_mount { |fixture| puts "mount: #{fixture.identifier}" }
  config.on_cache_mounted { |fixture, duration| puts "mounted: #{fixture.identifier} in #{duration}" }
end
```
