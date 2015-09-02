# `chef-provisioning-aws` Resource Programming Guide

### Resource

`aws_sdk_type`

Your resource must have an `aws_object` method which returns your corresponding AWS SDK object.


### Provider

Your provider will implement hook methods corresponding to actions. `chef-provisioning-aws` will dispatch to them as needed, and you can do whatever you like in them, but if you don't return the correct values, the errors will be tricky to track down.

- `create_aws_object` - Obviously, create the AWS object itself. *This method must return the actual AWS SDK object.*

- `update_aws_object`

- `destroy_aws_object`

### `driver.rb`