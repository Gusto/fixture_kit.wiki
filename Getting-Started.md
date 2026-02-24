# Getting Started

## 1. Install

Add FixtureKit in your test group:

```ruby
group :test do
  gem "fixture_kit"
end
```

## 2. Configure Your Test Framework

RSpec:

```ruby
# spec/rails_helper.rb
require "fixture_kit/rspec"

RSpec.configure do |config|
  config.use_transactional_fixtures = true
end
```

Minitest:

```ruby
# test/test_helper.rb
require "fixture_kit/minitest"

class ActiveSupport::TestCase
  self.use_transactional_tests = true
end
```

## 3. Define Your First Fixture

```ruby
# spec/fixture_kit/project_management.rb
FixtureKit.define do
  owner = User.create!(name: "Alice", email: "alice@example.com")
  project = Project.create!(name: "Roadmap", owner: owner)

  expose(owner: owner, project: project)
end
```

If you use Minitest conventions, place fixture files under `test/fixture_kit`.

## 4. Use the Fixture in a Test

RSpec example:

```ruby
RSpec.describe Project do
  fixture "project_management"

  it "belongs to the exposed owner" do
    expect(fixture.project.owner).to eq(fixture.owner)
  end
end
```

`fixture` returns a `Repository`. Exposed entries become methods (`fixture.owner`, `fixture.project`).

## Next

- Declaration patterns: [Declaring Fixtures](Declaring-Fixtures)
- Framework behavior: [Using Fixtures in RSpec](Using-Fixtures-in-RSpec), [Using Fixtures in Minitest](Using-Fixtures-in-Minitest)
- Full API signatures: [`docs/reference.md`](https://github.com/Gusto/fixture_kit/blob/main/docs/reference.md)
