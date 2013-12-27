* [Sidekiq stops processing jobs when using `rspec-sidekiq`](#sidekiq-stops-processing-jobs-when-using-rspec-sidekiq)
* ["WARNING! Sidekiq will \*NOT\* process jobs in this environment" message](#warning-sidekiq-will-not-process-jobs-in-this-environment-message)
  * [What does this mean?](#what-does-this-mean)
  * [How do I disable it?](#how-do-i-disable-it)
  * [How do I disable the terminal colours?](#how-do-i-disable-the-terminal-colours)

### Sidekiq stops processing jobs when using `rspec-sidekiq`
`rspec-sidekiq` performs a `require "sidekiq/testing"` for you, meaning that Sidekiq jobs **will not** be pushed to Redis but instead to a `jobs` array to enable testing.

This is *not* a feature of `rspec-sidekiq` but of Sidekiq. See https://github.com/mperham/sidekiq/wiki/Testing for more information.

### "WARNING! Sidekiq will \*NOT\* process jobs in this environment" message
#### What does this mean?
This warning means that Sidekiq jobs will not be enqueued to Redis but instead to a `jobs` array so that testing can occur.

See [Sidekiq stops processing jobs when using `rspec-sidekiq`](#sidekiq-stops-processing-jobs-when-using-rspec-sidekiq) for more information.

#### How do I disable it?
Add the following configuration to your `spec_helper.rb` file...
```ruby
RSpec::Sidekiq.configure do |config|
  config.warn_when_jobs_not_processed_by_sidekiq = false
end
````

#### How do I disable the terminal colours?
Add the following configuration to your `spec_helper.rb` file...
```ruby
RSpec::Sidekiq.configure do |config|
  config.enable_terminal_colours = false
end
````