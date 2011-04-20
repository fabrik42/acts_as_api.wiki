# Renaming an attribute

```ruby
class User < ActiveRecord::Base

  acts_as_api

  api_accessible :public do |t|
    t.add :first_name
    t.add :last_name, :as => :family_name
  end

end
```

```javascript
{
  "user": {
    "first_name": "Luke",
    "family_name": "Skywalker"
  }
}
```