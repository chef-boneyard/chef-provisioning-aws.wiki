## `chef-provisioning-aws` Resource Programming Guide

#### Resource

You must(?) declare the AWS SDK object to which your object corresponds:

```ruby
aws_sdk_type ::Aws::Route53::Types::HostedZone, load_provider: false
```

(`load_provider: false` allows to put the resource and provider code in the same file under `resource/`.)

Your resource must have an `aws_object` method which returns your corresponding AWS SDK object.

One of your resource attributes must be marked as the `aws_id_attribute`:

```ruby
attribute :aws_route53_zone_id, kind_of: String, aws_id_attribute: true
```


#### Provider

Your provider will implement hook methods corresponding to actions. `chef-provisioning-aws` will dispatch to them as needed, and you can do whatever you like in them, but if you don't return the correct values, the errors will be tricky to track down.

- `create_aws_object` - Obviously, create the AWS object itself. *This method must return the actual AWS SDK object.*

- `update_aws_object`- Update the object if it already exists. Return value doesn't seem to matter.

- `destroy_aws_object` - Destroy the AWS object and delete any managed entry (i.e. data bag) item. Return value doesn't seem to matter.

### `driver.rb`