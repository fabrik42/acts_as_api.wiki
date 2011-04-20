# Creating a completely different response structure



## Going all nuts

no comment here...

```ruby
class User < ActiveRecord::Base

  acts_as_api

  api_accessible :nested_sub_node do |t| 
    t.add Hash[:foo, Hash[:bar, :last_name]], :as => :sub_nodes
  end

end
```

Would return something like this:

```js
{
  "sub_nodes": {
    "foo": {
      "bar": "Skywalker"
    }
  }
}
```
