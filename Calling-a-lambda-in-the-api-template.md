# Calling a lambda in the api template

Sometimes calling a method is just not easy enough or you need to get a special value at the moment when the model gets rendered.

In this case you can easily pass a lambda or a Proc to the api template that gets called when the model is rendered.

_Tip:_ The lambda block is always called with one parameter: The instance of the model that gets rendered.

```ruby
class User < ActiveRecord::Base

  acts_as_api

  api_accessible :calling_a_lambda do |t|
    t.add lambda{|model| model.full_name.upcase  }, :as => :all_caps_name
  end

end
```