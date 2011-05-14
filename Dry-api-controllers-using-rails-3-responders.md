# DRY Api Controllers using Rails 3 Responders

You can dry up your actions by setting the controller's responder to the `ActsAsApi::Responder` class.
 
With this in place, you can use the built-in `respond_with` method.

You can do this on a per-controller basis, or, you can create a parent class for your controllers to inherit from, as seen here.

Note that the `:api_template` parameter is where you specify which template you'd like to render, and is required on all `respond_with` calls.

```ruby
class ApiController < ApplicationController
  self.responder = ActsAsApi::Responder
  respond_to :json, :xml
end

class UsersController < ApiController

  def index
    @users = User.all
    respond_with @users, :api_template => :name_only, :root => :users
  end

  # You're free to add additional options to the `respond_with` call, e.g., specifying a HTTP Location header.
  def show
    @users = User.find(params[:id])
    respond_with @user, :api_template => :name_only, :location => user_path(@user)
  end
end
```

Author: [johnreilly](https://github.com/johnreilly)