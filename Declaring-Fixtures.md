# Declaring Fixtures

Fixture declarations can be named (file-backed) or anonymous (inline block).

## Named Fixtures

Declare with a name:

```ruby
fixture "project_management"
```

FixtureKit loads `project_management.rb` from your configured `fixture_path`.

## Anonymous Fixtures

Declare inline in the test context:

```ruby
fixture do
  owner = User.create!(name: "Alice")
  project = Project.create!(name: "Roadmap", owner: owner)
  expose(owner: owner, project: project)
end
```

Anonymous fixtures are cached using a context-derived identifier path. See [Anonymous Fixtures and Identifiers](Anonymous-Fixtures-and-Identifiers).

## Nested Behavior

- Child contexts can override parent fixture declarations by declaring their own fixture.
- Override is framework-native:
- RSpec: nested example groups
- Minitest: subclasses of test classes

## expose

Within `FixtureKit.define` (or an anonymous declaration), use `expose` to define what tests can read:

```ruby
FixtureKit.define do
  account = Account.create!(name: "Acme")
  users = User.where(account: account).to_a

  expose(account: account, users: users)
end
```

Rules:
- Exposed names become repository reader methods.
- Duplicate exposed names raise `FixtureKit::DuplicateNameError`.

## Declaration Constraints

- Exactly one of name or block is required.
- Providing both raises `FixtureKit::InvalidFixtureDeclaration`.
- Providing neither raises `FixtureKit::InvalidFixtureDeclaration`.
- Declaring more than one fixture in the same context/class raises `FixtureKit::MultipleFixtures`.
