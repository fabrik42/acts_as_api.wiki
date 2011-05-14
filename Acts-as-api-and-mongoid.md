# acts_as_api and Mongoid

Even though most examples in this wiki are based on `ActiveRecord`, `acts_as_api` comes also with support for the fantastic `Mongoid` gem.

Good thing: You don't need to configure anything special, it should just work out of the box.

Also, `acts_as_api` provides _exactly_ the same interface for `ActiveRecord` as well as for `Mongoid`.

This means you can reuse *all* examples on this wiki for MongoDB. :)

```ruby
class User
  include Mongoid::Document
  
  field :first_name, :type => String
  field :last_name, :type => String
  field :age, :type => Integer
  field :active, :type => Boolean

  acts_as_api

  api_accessible :name_only do |template|
    template.add :first_name
    template.add :last_name
  end

end
```