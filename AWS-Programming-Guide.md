### `chef-provisioning-aws` Resource Programming Guide

#### Resource

You must (in general) declare the AWS SDK object to which your object corresponds:

```ruby
aws_sdk_type ::Aws::Route53::Types::HostedZone
```

`aws_sdk_type` takes several options in a hash:

- `:load_provider => [Boolean]` - Don't load a separate provider file, allowing you to defined your provider code in a single file under `resource`. Default: `true`.
- `:id => [AWS SDK object field name]` - Method on the AWS SDK object which retrieves the AWS-side ID. Default: `:id`.
- `:backcompat_data_bag_name => [String]` - ?
- `:managed_entry_id_name => [String]` - ?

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

#### `aws_driver.rb`

Add your resource file to the list of `require`s:

```ruby
require "chef/resource/aws_sns_topic"
```

#### `driver.rb`