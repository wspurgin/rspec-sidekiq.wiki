gems:

 gem list |grep rspec   

 `rspec-core (3.5.4)`
 `rspec-expectations (3.5.0)`
 `rspec-mocks (3.5.0)`
 `rspec-rails (3.5.2)`
 `rspec-sidekiq (3.0.1)`
 `rspec-support (3.5.0)`

Gemfile  : 

 `group :test do `
  `gem 'rails-controller-testing','1.0.1'`
  `gem 'factory_girl_rails','4.8.0'`
  `gem "rspec-rails",'~> 3.5.1'  # rspec-rails will install gems it depended `
  `gem 'rspec-sidekiq'`
 `end`

broadcast_worker_spec.rb :

   `require 'rails_helper'`
   `describe BroadcastWorker do`
        `#nothing `
   `end`

rspec test:
bundle exec rspec spec/workers/broadcast_worker_spec.rb  

> NameError: uninitialized constant RSpec::Sidekiq
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core.rb:179:in `block in const_missing'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core.rb:179:in `fetch'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core.rb:179:in `const_missing'
>   /home/zhaoxwei/railsprograms/finance/spec/spec_helper.rb:122:in `block in <top (required)>'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core.rb:98:in `configure'
>   /home/zhaoxwei/railsprograms/finance/spec/spec_helper.rb:23:in `<top (required)>'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/configuration.rb:1394:in `require'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/configuration.rb:1394:in `block in requires='
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/configuration.rb:1394:in `each'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/configuration.rb:1394:in `requires='
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/configuration_options.rb:112:in `block in process_options_into'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/configuration_options.rb:111:in `each'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/configuration_options.rb:111:in `process_options_into'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/configuration_options.rb:21:in `configure'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/runner.rb:99:in `setup'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/runner.rb:86:in `run'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/runner.rb:71:in `run'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/lib/rspec/core/runner.rb:45:in `invoke'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/gems/rspec-core-3.5.4/exe/rspec:4:in `<top (required)>'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/bin/rspec:23:in `load'
>   /home/zhaoxwei/.rvm/gems/ruby-2.3.1@finance/bin/rspec:23:in `<top (required)>'

Thanks!