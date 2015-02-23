Cucumber/RSpec

* Ensure feature files are in feature directory, not support
* Indent consistently
* Prefer more specific click_button or click_link to click_on
* Prefer rspec expect syntax over should syntax
* Separate out features correctly
* Go for simple descriptions of tests
* Stub out random behaviour
* Avoid testing if something responds to a method


Code

* Looking up winning combination can be done through nested hash --> go to classes for Rock, Paper, Scissor? (either way avoid case statements or lots of elsif)
* No need to initialize vars to nil or to empty hashes in other methods +++
* Remove anything that is not being used
* Use sessions or global in Sinatra but not both
* Minimize logic in the controller + 
* Avoid vacuous wrapper classes
* Avoid adding objects to session - prefer ids due to restricted session space
* Rescue specific errors, not general ones
* Avoid get_ prefix on ruby methods
* Use the simplest code possible
* Prefer to use the private keyword once
* Prefer to not raise exceptions except for exceptional behaviour
* font tags are evil
* Don't copy paste
* Avoid attr_accessor where possible, but use to shorten code where necessary
* Avoid vacuous assignments  `def initialize; @name = name`
* Lower case for symbols



HTML

* Prefer Semantic HTML
* Remove redundant components (e.g. forms when all you have is a link)
* Indent correctly ++
* Avoid br tags - prefer p or extend margin-bottom
* Prefer internal images
* Wrap a tags in p tags
* Prefer a layout

