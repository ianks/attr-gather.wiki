You can customize how attr-gather will merge your results with configuration options.

## :deep_merge

```ruby
class EnhanceUserProfile
  include Attr::Gather::Workflow

  # prioritize later results
  aggregator :deep_merge, reverse: true

  # do not concat arrays, overwrite instead
  aggregator :deep_merge, array_strategy: :overwrite

  # do not merge the input into the final result
  aggregator :deep_merge, merge_input: false
 end
```

## custom

```ruby
class MyCustomAggregator < Attr::Gather::Aggregators::Base
  def call(input, execution_results)
    # ...
  end
end

class EnhanceUserProfile
  include Attr::Gather::Workflow

  aggregator MyCustomAggregator
end
```

