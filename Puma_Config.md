# Web Server Puma Configuration

To configure Puma, is necesary to install the gem. First, the is specified in the Gemfile with the version, in this case the version used is 3.11

```Gemfile
gem 'puma', '~> 3.11'
```

Then the gem is installed

```bash
bundle install
```

With this, now configure the config in the file *BSAppBackend/config/puma.rb*

```ruby
# Puma Configuration
workers 2

threads 1, 6

directory "/home/user/BSAppBackend"

app_dir = File.expand_path("../..", __FILE__)
shared_dir = "#{app_dir}/shared"

rails_env = ENV['RAILS_ENV'] || "production"
environment rails_env

# Bind socket location
bind "unix://#{shared_dir}/sockets/puma1.sock"
bind "unix://#{shared_dir}/sockets/puma2.sock"

# Logs
stdout_redirect "#{shared_dir}/log/puma.stdout.log", "#{shared_dir}/log/puma.stderr.log", true

# Set master PID and state locations
pidfile "#{shared_dir}/pids/puma.pid"
state_path "#{shared_dir}/pids/puma.state"
activate_control_app

# Do on worker boot
on_worker_boot
  require 'active_record'
  ActiveRecord::Base.connection.disconnect! rescue ActiveRecord::ConnectionNotStablished
  ActiveRecord::Base.establish_connection(YAML.load_file("#{app_dir}/config/database.yml")[rails_env])
end
```

Then, if a puma service doesn't exist, it must be created, in this case it is created for systemd services.

Create file */etc/systemd/system/puma.service*

```Service
[Unit]
Description=Puma HTTP Server
After=network.target

[Service]
Type=simple

User=<user>

WorkingDirectory=/home/user/BSAppBackend

ExecStart=/home/user/.rbenv/bin/rbenv exec bundle exec puma -C /home/user/BSAppBackend/config/puma.rb

Restart=always

[Install]
WantedBy=multi-user.target
```

* In this case rbenv was used as ruby environment manager.