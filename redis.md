## Installation

- `brew install redis`
- https://medium.com/@petehouston/install-and-config-redis-on-mac-os-x-via-homebrew-eb8df9a4f298#.jh2og1nel



### Some notes for redis in rails

````bash
$ rails c                 # Enter rails console
$ $redis.keys             # List all keys
$ $redis.hgetall('key')   # Get content of key
````