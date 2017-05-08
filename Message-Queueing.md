# Things I learned
## Using Sidekiq server as consumer
I was able to successfully start a RabbitMQ connection and listen on a queue on the sidekiq server.

I put the following code in `sidekiq.rb` in the `Sidekiq.configure_server` block:

```ruby
Bunny.new.close
conn = Bunny.new
conn.start

ch = conn.create_channel
q = ch.queue("hello.world", auto_delete: true)
q.subscribe do |delivery_info, metadata, payload|
  puts "***** Received! #{payload}"
  SlackTechNotificationJob.perform_later("Hello from RabbitMQ! #{payload}")
end
```

** IS THIS OKAY TO DO???? **

If it is, then this might be a better alternative for now than Sneakers (https://github.com/jondot/sneakers/)

## Closing connections
After starting a connection in Rails console with:

```ruby
conn = Bunny.new
conn.start
```

If I tried to quit, the rails console would hang. My guess is because it has an open TCP connection still.

So instead, right before quitting, I did this:

```ruby
Bunny.new.close
```

This seemed to close the open connection even without the actual instance of the connection. So I'm thinking I might want to use this in the `puma.rb` initializer here:

```ruby
on_restart do
  # Close RabbitMQ connection
  Bunny.new.close
end
```