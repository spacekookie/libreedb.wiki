_This document aims to describe how to get started while using reedb as a gem dependency_

Add `gem 'reedb', '~> 0.9.10'` (or any later version) into your Gemfile and make sure reedb is installed on your system before going any further.

As I already hinted `require 'reedb'` is how it all gets started. Really make sure that you can import that module and it doesn't throw any errors before continuing :)

As you probably know from the Interface Overview, there are a couple of interface provided by Reedb. All of them are their own modules in the larger Reedb namespace.

So to access CORE you use `Reedb::Core`, to access VAULT you use `Reedb::Vault` etc. I won't go into all the details about all the functions here but rather show you how to set up your Reedb system to work.

> There can only be one Reedb instance running per config. This means that the process doesn't block itself via PID but rather a lock in the master folder. That means that your application could use a completely separate instance of Reedb, provided you also use a different master folder for your configurations.
>
> Please just be sure that you know what you are doing before doing it!

===

In the beginning we need to call `Reedb::Core::init( ... )` and I left the parameters blank on purpose because you might want to create a hash to contain all your options. Here they are:


| Option  | Meaning |
| ------------- | ------------- |
| `:os`  | Define the operating system you're working with. `:linux`, `:osx`, `:windows`, `:android`, `:ios` are all applicable.  |
| `:pw_length`  | Define the minimum password length that is required for reedb not to bitch at users. Default is `12`. |
| `:daemon` | Boolean to tell Reedb whether it's running as a daemon or not. You can overwrite this but it's usually better to let it handle things by itself. |
| `:verbose` | Boolean to tell Reedb whether or not it should be verbosely logging things to the default log output |
| `:no_token` | Boolean to tell Reedb not to use tokens (true ==> NO TOKENS, false ==> TOKENS) |
| `:path` | Tell Reedb where to put it's master path. Use this to run your own Reedb in a different directory. Default is ~/.config/reedb (on *nix) |
| `:cleanup` | Boolean to tell Reedb whether or not it should be house-keeping the config file and remove stale vaults. |

