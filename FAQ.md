### Sidekiq stops processing jobs when using `rspec-sidekiq`
`rspec-sidekiq` performs a `require "sidekiq/testing"` for you, meaning that Sidekiq jobs **will not** be pushed to Redis but instead to a `jobs` array to enable testing.

This is *not* a feature of `rspec-sidekiq` but of Sidekiq. See https://github.com/mperham/sidekiq/wiki/Testing for more information.

### How do I disable the "WARNING! Sidekiq will \*NOT\* process jobs in this environment" message?
Add the following configuration to your `spec_helper.rb` file...
```ruby
RSpec::Sidekiq.configure do |config|
  config.warn_when_jobs_not_processed_by_sidekiq = false
end
````