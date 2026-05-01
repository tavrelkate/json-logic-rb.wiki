Don’t expect JsonLogic to include every specialized operation. It’s intentionally small and not a programming language. It will never do everything.

Before you reach for a custom solution, see if you can express your logic using the [§Supported Operations (Built-in)](#supported-operations-built-in). Often, a simple change in perspective is all you need to get the job done with what's already there.

If that doesn't cut it, adding a custom operation is straightforward.  Keep it simple: start with a Proc or a Lambda.  If needed – promote it to a Class.


### Enable JsonLogic Semantics (optional)
Enable semantics to mirror JsonLogic’s comparison and truthiness in Ruby.

See [§JsonLogic Semantic](#jsonlogic-semantic) for details.


### Parameters

Operator function use a consistent call shape:

-   First parameter: **array of operator arguments** (you can destructure it).

-   Second parameter: current **data**.
```ruby
->((string, prefix), data) { string.to_s.start_with?(prefix.to_s) }
```

### Proc and Lambda

Pick the Operation type.

[Default Operation](#1-default-operations) mode passes values.

```ruby
JsonLogic.add_operation("starts_with") do |(string_value, prefix_value), _data|
  string_value.to_s.start_with?(prefix_value.to_s)
end
```
[Lazy Operation](#2-lazy-operations) mode passes raw rules (you evaluate them):

```ruby
JsonLogic.add_operation("starts_with", lazy: true) do |(string_rule, prefix_rule), data|
  string_value = JsonLogic.apply(string_rule, data)
  prefix_value = JsonLogic.apply(prefix_rule, data)
  string_value.to_s.start_with?(prefix_value.to_s)
end
```

See [§Laziness](#laziness) for details.

Use immediately:

```ruby
JsonLogic.apply({ "starts_with" => [ { "var" => "email" }, "admin@" ] })
```


### Class

Pick the Operation type. It has the same call shape.

[Default Operation](#1-default-operations)  – Inherit `JsonLogic::Operation`.

```ruby
class JsonLogic::Operations::StartsWith < JsonLogic::Operation
  def self.name = "starts_with"
  def call(string_value, prefix_value), _data) = string_value.to_s.start_with?(prefix_value.to_s)
end
```

[Lazy Operation](#2-lazy-operations)  – Inherit `JsonLogic::LazyOperation`.

Register explicitly:

```ruby
JsonLogic::Engine.default.registry.register(JsonLogic::Operations::StartsWith)
```

Now, Class is ready to use.

```ruby
JsonLogic.apply({ "starts_with" => [ { "var" => "email" }, "admin@" ] })
```
