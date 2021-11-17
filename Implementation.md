`HitCounter` is a Ruby implementation of the classic hit counter as a `Mongoid::Document` decorated with `.get`, `#image`, and `#increment` methods.

Counters can be created or retrieved via:

```ruby
hc = HitCounter.get('cnn.com')
```

They can also be initialized with a starting value via:

```ruby
hc = HitCounter.get('cnn.com', 100)
```

To increment a counter, call `#increment`:

```ruby
hc.increment
```

The count can be retrieved as an image with the specified style (integer) via:

```ruby
hc.image(style_number).to_blob
```

For more information, review the gem's [unit test](https://github.com/ivanoblomov/hit_counter/blob/master/spec/lib/hit_counter_spec.rb), which can also be run via:

```bash
bundle ex rspec -f d
```