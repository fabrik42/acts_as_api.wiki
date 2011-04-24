# Examples of the default response formats

acts_as_api provides support for xml, json and json-p by out of the box. 

Given we have a defined the following api template for a model called +User+:

```ruby
class User < ActiveRecord::Base

  acts_as_api

  api_accessible :name_only do |template|
    template.add :first_name
    template.add :last_name
  end

end
```

Note: To learn how to generate this responses in your Controller have a look at [[http://fabrik42.github.com/acts_as_api/]] to get started.

## XML Responses

Show, e.g. +/user/1.xml+

```xml
<?xml version="1.0" encoding="UTF-8"?>
<user>
  <first-name>Luke</first-name>
  <last-name>Skywalker</last-name>
</user>
```

