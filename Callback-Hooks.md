# Callback Hooks

FixtureKit supports four callback events around cache save and cache mount.

## Registering Callbacks

Callbacks receive a `FixtureKit::Cache` instance as the first argument, giving you access to `cache.identifier` (the String cache key) and `cache.path` (the full file path to the cache JSON).

```ruby
FixtureKit.configure do |config|
  config.on_cache_save do |cache|
    Rails.logger.info("saving #{cache.identifier}")
  end

  config.on_cache_saved do |cache, duration|
    Rails.logger.info("saved #{cache.identifier} (#{cache.path}) in #{duration.round(3)}s")
  end

  config.on_cache_mount do |cache|
    Rails.logger.info("mounting #{cache.identifier}")
  end

  config.on_cache_mounted do |cache, duration|
    Rails.logger.info("mounted #{cache.identifier} in #{duration.round(3)}s")
  end
end
```

## Behavior

- You can register multiple callbacks per event.
- Callbacks execute in registration order.
- `cache` is a `FixtureKit::Cache` instance with `identifier`, `path`, and other state.
- Duration values are elapsed seconds (`Float`) for post events.

## Event Semantics

- `on_cache_save`: before cache file is generated/written.
- `on_cache_saved`: after save, with duration.
- `on_cache_mount`: before cache replay begins.
- `on_cache_mounted`: after mount, with duration.

For canonical signatures, see [`docs/reference.md`](https://github.com/Gusto/fixture_kit/blob/main/docs/reference.md).
