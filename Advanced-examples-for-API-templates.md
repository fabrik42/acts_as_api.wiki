# Advanced examples for api templates

## Including a child association
    class User < ActiveRecord::Base

      acts_as_api

      User.api_accessible :tasks_included do |t| 
        t.add :tasks
      end

    end

_Note_: If the model tasks has also an api template :tasks_included, this will automatically be taken for rendering!

## Calling a method of the model

    class User < ActiveRecord::Base

      acts_as_api

      api_accessible :only_full_name do |t|
        t.add :full_name
      end
  
      def full_name
        '' << first_name.to_s << ' ' << last_name.to_s
      end

    end

## Renaming an attribute

    class User < ActiveRecord::Base

      acts_as_api

      api_accessible :rename_last_name do |t|
        t.add :last_name, :as => :family_name
      end

    end


## Extending an existing api template

    class User < ActiveRecord::Base

      acts_as_api

      api_accessible :with_former_value do |t|
        t.add :first_name
        t.add :last_name          
      end
  
      api_accessible :age_and_first_name, :extend => :with_former_value do |t|
        t.add :age
        t.remove :last_name
      end

    end

## Calling a lamda in the api template
    class User < ActiveRecord::Base

      acts_as_api

      api_accessible :calling_a_lambda do |t|
        t.add lambda{|model| model.full_name.upcase  }, :as => :all_caps_name
        t.add lambda{ Time.now.class.to_s  }, :as => :without_param
      end

    end

## Calling a scope of a sub resource

    class User < ActiveRecord::Base

      acts_as_api

      api_accessible :include_completed_tasks do |t| 
        t.add "tasks.completed.all", :as => :completed_tasks
      end

    end

## Creating a completely different response structure
    class User < ActiveRecord::Base

      acts_as_api
  
      api_accessible :sub_node do |t| 
        t.add Hash[:foo => :say_something], :as => :sub_nodes
      end

    end

