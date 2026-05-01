## Quick start

```ruby
require 'json_logic'

rule = { "+" => [1, 2, 3] }

JsonLogic.apply(rule)
# => 6.0
```

With data:

```ruby
require 'json_logic'

rule = { "var" => "user.age" }
data = { "user" => { "age" => 42 } }

JsonLogic.apply(rule, data)
# => 42
```
