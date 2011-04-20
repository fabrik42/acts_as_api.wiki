# Calling a scoped sub resource

You can include scoped associations in your api response by passing the scope chain as a string.
Make sure you pass the `:as` option to name the result of the method chain correctly.

```ruby
class User < ActiveRecord::Base

  acts_as_api

  api_accessible :include_completed_tasks do |t| 
    t.add "tasks.completed.all", :as => :completed_tasks
  end

end
```

_Tip_: This does not only work with associations and their scopes but with all chainable methods.