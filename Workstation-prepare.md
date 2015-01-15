* Read about and install RVM
btw maintainer of RVM is big SUSE fan

https://rvm.io/

* `sudo zypper in git-core postgresql-devel` will install base packages we will need to work
* Register at https://github.com if not yet
* make a fork of that repository via github's web ui
* clone your fork to you local machine with which you will work while in training
* Change directory to your local repository and:
 * `rvm install ruby-2.1.5` < that will install project specific version of Ruby
 * `gem install bundler` < installs package manager for Ruby
 * `bundle install -j<jobs count>` will install all the required Ruby gems (packages) with concurrency specified via (jobs count)

in case of any issues - please ping me on IRC (artem)

* `bundle exec rspec`

should give you as result something like

```
2 examples, 0 failures
```




