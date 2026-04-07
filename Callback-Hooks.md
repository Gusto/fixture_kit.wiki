# Callback Hooks

FixtureKit supports four callback events around cache save and cache mount.

## Registering Callbacks

Callbacks receive a `FixtureKit::Event` instance as the first argument, giving you access to `event.identifier` (the String cache key) and `event.path` (the file path where the fixture definition block was defined).

```ruby
FixtureKit.configure do |config|
  config.on_cache_save do |event|
    Rails.logger.info("saving #{event.identifier} (defined in #{event.path})")
  end

  config.on_cache_saved do |event, duration|
    Rails.logger.info("saved #{event.identifier} in #{duration.round(3)}s")
  end

  config.on_cache_mount do |event|
    Rails.logger.info("mounting #{event.identifier}")
  end

  config.on_cache_mounted do |event, duration|
    Rails.logger.info("mounted #{event.identifier} in #{duration.round(3)}s")
  end
end
```

## Behavior

- You can register multiple callbacks per event.
- Callbacks execute in registration order.
- `event` is a `FixtureKit::Event` instance with `identifier` and `path`.
- Duration values are elapsed seconds (`Float`) for post events.

## Event Semantics

- `on_cache_save`: before cache file is generated/written.
- `on_cache_saved`: after save, with duration.
- `on_cache_mount`: before cache replay begins.
- `on_cache_mounted`: after mount, with duration.

For canonical signatures, see [`docs/reference.md`](https://github.com/Gusto/fixture_kit/blob/main/docs/reference.md).
