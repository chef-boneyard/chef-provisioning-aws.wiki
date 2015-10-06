## `chef-provisioning-aws` Release Process

1. Sync up with `master` from Github.
1. Run `rake all_slow` to run all unit and integration specs.
1. If and only if the specs pass, run `rake release` to release the gem.