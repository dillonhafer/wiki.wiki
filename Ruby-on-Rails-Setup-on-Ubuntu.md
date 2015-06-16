Passenger 3.0.9 is incompatible with Ruby 1.9.3 as of 11/11/2011. For the time being use Ruby 1.9.2 on production servers.

## Prerequisites

Install build tools.
```
sudo aptitude install build-essential
```

Install OpenSSL dev libraries.
```
sudo aptitude install libssl-dev
```

Install readline dev libraries for ruby compilation
```
sudo aptitude install libreadline-dev
```

XML library for nokogiri
```
sudo aptitude install libxslt-dev libxml2-dev
```

libyaml for ruby 1.9.3
```
sudo aptitude install libyaml-dev
```

## Ruby

Install Ruby 1.8 *or* 1.9. Canvas LMS requires Rails 2.3.x and Ruby 1.8.x. All other Ruby and Rails projects should use 1.9.x

### Ruby 1.8.x

Download Ruby source code 1.8.7 p358 (or the latest version of the 1.8 branch)
```
wget ftp://ftp.ruby-lang.org/pub/ruby/1.8/ruby-1.8.7-p358.tar.bz2
```

If 1.8 and 1.9 are to be installed side by side then consider installing to the user who needs 1.8.7's directory. (./configure --prefix=$HOME/.rubies/1.8.7-p358 and don't use sudo)

By default this will install in /usr/local/bin, /usr/local/lib
```
tar -xjvf ruby-1.8.7-p358.tar.bz2
cd ruby-1.8.7-p358/
./configure
make
make test
sudo make install
```

Install ruby gems 1.8.15 (or the latest version -- or if using redmine you may need to specifically install an old version like 1.5.2)
```
cd ~
wget http://production.cf.rubygems.org/rubygems/rubygems-1.8.15.tgz
tar -xzvf rubygems-1.8.15.tgz
cd rubygems-1.8.15/
sudo ruby setup.rb
```

### Ruby 1.9.x

Download Ruby source code 1.9.3 p194 (or the latest version of the 1.9.3 branch)
```
wget http://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p194.tar.bz2
```

By default this will install in /usr/local/bin, /usr/local/lib
```
tar -xjvf ruby-1.9.3-p194.tar.bz2 
cd ruby-1.9.3-p194/
./configure 
make
make test
sudo make install
```

Update Rubygems
```
sudo gem update --system
```

## Rails

Install rails
```
sudo gem install --no-rdoc --no-ri rails
```

Install native PostgreSQL-Ruby bindings (if using PostgreSQL)
```
sudo aptitude install libpq-dev
sudo gem install --no-rdoc --no-ri pg
```

## Production Server

## Apache 2.2 Configuration

Install apache2 and mod x-sendfile.
```
sudo aptitude install apache2 libapache2-mod-xsendfile
```

Install Passenger (mod_rails): http://www.modrails.com/install.html

Put passenger config in /etc/apache2/conf.d/passenger instead of apache2.conf

Include extra config for passenger.
```
PassengerMaxPoolSize 30
PassengerFriendlyErrorPages off

# Rails 3.1 prepared statements incompatible with faster spawn methods.
PassengerSpawnMethod conservative
```


Enable ssl for apache2 -- see http://www.debian-administration.org/articles/349
```
sudo a2enmod ssl
```

Ensure SSL crt file is in /etc/ssl/certs and key file is in /etc/ssl/private.

Enable expires module
```
sudo a2enmod expires
```

Disable default site.
```
a2dissite default
```
