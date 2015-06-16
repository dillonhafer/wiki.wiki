## Deploying Rails apps to bluehost

If this is running along side wordpress, make sure the wordpress .htaccess file in ~/public_html has this:
```
RewriteEngine On
RewriteBase /
RewriteCond %{REQUEST_URI} !^/(foldername|foldername/.*)$
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
```
Line 3 is the difference

After that you need to change your production.rb file to include this:
```
#!ruby
config.action_controller.relative_url_root = "/foldername"
```

The above instructions are only needed if being installed sidewards to wordpress. Also you will need to change the deploy script to create the sym link adding "/foldername"

### 1. Use this base capistrano recipe (use capistrano to deploy, replace 'pipeline' with your desired name)  

```
#!ruby
require 'bundler/capistrano'

set :application, "pipeline"

default_run_options[:pty] = true
ssh_options[:forward_agent] = true

role :app, "66.147.244.65"
role :web, "66.147.244.65"
role :db, "66.147.244.65", :primary => true

set :deploy_to, "/home8/pipelio9/rails_apps/pipeline_cms"
set :deploy_via, :remote_cache
set :use_sudo, false

set :scm, :git
set :repository, "ssh://boondoc4@redmine.boondockstaging.com/home8/boondoc4/www/git/pipeline_cms.git"
set :branch, "master"

set :user, "pipelio9"

after "deploy:update_code" do
  #run "ln -s #{shared_path}/database.yml #{release_path}/config/database.yml"
  run "rm -rf /home8/pipelio9/public_html/pipeline_cms"
  run "ln -s #{release_path}/public /home8/pipelio9/public_html/pipeline_cms"
  #run "cd #{release_path} ; RAILS_ENV=production bundle exec rake assets:precompile --trace"
end

namespace :deploy do
  task :start, :roles => :app do
    restart
  end
  
  task :restart, :roles => :app do
    run "touch #{File.join(current_path, "tmp", "restart.txt")}"
  end
end
```

### 2. Put this in #{Rails.root}/public/.htaccess

```
Options -MultiViews
  PassengerResolveSymlinksInDocumentRoot on
  #Set this to whatever environment you'll be running in
  RailsEnv production
  RackBaseURI /
  SetEnv GEM_HOME /home8/pipelio9/ruby/gems
```

### 3. Use this inside ~/.bashrc

```
export HPATH=$HOME
export GEM_HOME=$HPATH/ruby/gems
export GEM_PATH=$GEM_HOME:/usr/lib64/ruby/gems/1.8
export GEM_CACHE=$GEM_HOME/cache
export PATH=$PATH:$HPATH/ruby/gems/bin
export PATH=$PATH:$HPATH/ruby/gems  
```

## NOTE: The first time you deploy to bluehost, ruby will throw an error because blue host uses an ancient version of Ruby :(

```
** [out :: 66.147.244.65] Invalid gemspec in [/home8/pipelio9/rails_apps/pipeline_cms/shared/bundle/ruby/1.8/specifications/mail-2.4.4.gemspec]: invalid date format in specification: "2012-03-14 00:00:00.000000000Z"
```

### This is how you fix it:

### 1. nano rails_apps/pipeline_cms/shared/bundle/ruby/1.8/specifications/mail-2.4.4.gemspec

### 2. Change line 9 from

```
s.date = %q{2012-03-14 00:00:00.000000000Z}
``` 
to
```
s.date = %q{2012-03-14}
``` 
Do that to all of the gems that throw the error when running `cap deploy`