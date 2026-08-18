[![Continuous Integration](https://github.com/dream11/kong-scalable-rate-limiter/actions/workflows/ci.yml/badge.svg)](https://github.com/dream11/kong-scalable-rate-limiter/actions/workflows/ci.yml)
![License](https://img.shields.io/badge/license-MIT-green.svg)

# Scalable Rate Limiter

## Overview

Scalable-rate-limiter is a plugin for [Kong](https://github.com/Mashape/kong) built on top of [Rate-limiting](https://docs.konghq.com/hub/kong-inc/rate-limiting/) plugin. It adds batch updates of rate-limiting counters and also adds support for clustered redis.

## Issues in the bundled Rate Limiting plugin

The `Rate Limiting` plugin bundled with `Kong` works fine upto a certain throughput, after which cassandra and redis policy become hard to scale. This is mainly due to the following problems:

**Problem 1**: At high throughputs, updating the rate-limiting counters on each request can increase the load on the database causing [Hot-Key](https://partners-intl.aliyun.com/help/doc-detail/67252.htm) problem.  
**Solution**: We created a new policy batch-redis which maintains a counter in local memory and updates the rate-limiting counters in DB in a batch. Hot keys are not an issue anymore as the number of requests to Redis go down by a factor of batch size.

**Problem 2**: When rate-limiting counters data grows, we cannot shard them with a redis-cluster since the plugin did not have support for redis-cluster.  
**Solution**: The [lua-resty-redis](https://github.com/openresty/lua-resty-redis) client does not support clustered-redis so we replaced it with [resty-redis-cluster](https://github.com/steve0511/resty-redis-cluster). We faced some issues during stress tests when one of the Redis shard in a cluster went down. To make it more fault tolerant, we made some tweaks to [resty-redis-cluster](https://github.com/steve0511/resty-redis-cluster) library and added the modified version to our plugin's code.

## Changes made

Major changes made to the plugin code:  

1. Added batch-redis policy
2. Added support for redis cluster
3. Made plugin fault tolerant by default i.e. requests will continue to be served if there is some problem with code or redis
4. Removed local, cluster (cassandra/postgres) policies

## How does it work?

The plugin uses fixed time windows to maintain rate-limiting counters (similar to the bundled Rate Limiting plugin)

### redis policy

The rate limiting counters are updated on each request. Recommended for low throughput API's.

### batch-redis policy

Instead of updating the global counter in redis after each request, the request counts are maintained at a (local) node level in the shared cache (amongst nginx workers) which is synchronized with the (global) redis counter whenever a batch is complete.
Consider this scenario:

    batch-size = 500, and throughput = 1 million RPM

Each nginx worker updates the local shared cache after serving a request. Once the local_counter % 500 == 0 , the global redis counter is incremented (by batch size). This global count which is a representative of total number of requests is then used to update the local cache as well. And this process is repeated until the API limit is reached or the time period expires.  
Batching reduces the effective writes made on global redis counter by a factor of `batch_size`. It therefore makes the rate limiting scalable and faster as network calls are avoided on each request.

## Installation

If you're using `luarocks` execute the following:

    luarocks install scalable-rate-limiter

You will also need to enable this plugin by adding it to the list of enabled plugins using `KONG_PLUGINS` environment variable or the `plugins` key in `kong.conf`

    export KONG_PLUGINS=scalable-rate-limiter

OR

    plugins=scalable-rate-limiter

### Parameters

| Parameter | Type | Default  | Required | description |
| --- | --- | --- | --- | --- |
| second | integer |  | false | Maximum number of requests allowed in 1 second |
| minute | integer | | false | Maximum number of requests allowed in 1 minute |
| hour | integer | | false | Maximum number of requests allowed in 1 hour |
| day | integer | | false | Maximum number of requests allowed in 1 day |
| limit_by | string | service | true | Property to limit the requests on (service / header) |
| header_name | string | | true (limit_by: header) | The header name by which to limit the requests if limit_by is selected as header |
| policy | string | redis | true | Update redis at each request (redis) or in batches (batch-redis)  |
| batch_size | integer | 10 | true (when policy: batch-redis) | Redis counters will be updated in batches of this size  |
| redis_host | string |  | true | Redis host |
| redis_port | integer | 6379 | true | Redis port |
| redis_password | string | | false | Redis password |
| redis_connect_timeout(ms) | integer | 200 | true | Redis connect timeout |
| redis_send_timeout(ms) | integer | 100 | true | Redis send timeout |
| redis_read_timeout(ms) | integer | 100 | true | Redis read timeout |
| redis_max_connection_attempts | integer | 2 | true | Total attempts to connect to a Redis node |
| redis_keepalive_timeout(ms) | integer | 60000 | true | Keepalive timeout for Redis connections |
| redis_max_redirection | integer | 2 | true | Number of times a keys is tried when MOVED or ASK response is received from redis server |
| redis_pool_size | integer | 4 | true | Pool size of redis connection pool |
| redis_backlog | integer | 1 | true | Size of redis connection pool backlog  queue|
| error_message | string | API rate limit exceeded | true | Error message sent when rate limit is exhausted |
| expose_usage | boolean | false | true | Expose the per-window usage of this request's rate-limit bucket on `kong.ctx.shared` for observer plugins (see below) |

## Observing bucket usage (`expose_usage`)

With `expose_usage: true`, the plugin publishes the current request's bucket
usage on the request context during the access phase, so other plugins
(metrics exporters, response-header decorators, ...) can consume it without
coupling to this plugin's internals:

```lua
kong.ctx.shared.ratelimit_usage = {
  limit_by = "service",  -- scope of the observed bucket: "service" or "header"
  windows = {
    -- one entry per configured period
    second = { limit = 100,  used = 42,   window_end_s = 1787000001 },
    minute = { limit = 3000, used = 1287, window_end_s = 1787000040 },
  },
}
```

Notes for consumers:

- `used` is the bucket count as read at decision time; the current request is
  not yet included (increments land in the log phase).
- `window_end_s` (epoch seconds) pins the reading to the window it was taken
  in. Use it as the window identity -- do not re-derive window boundaries
  later (e.g. in a log phase), or readings from requests that straddle a
  window boundary get attributed to the wrong window.
- With `limit_by: header` the exposed bucket belongs to *this request's*
  client -- ideal for per-request consumers (e.g. emitting `RateLimit-*`
  response headers for the caller). Consumers that aggregate per-client
  usage into metrics own the cardinality that implies; the `limit_by` field
  lets them filter to the scopes they want.
- This is a pure context write: no shared memory, storage, or network I/O is
  performed by the plugin, and nothing changes when no consumer reads it.

Example consumer (log phase of another plugin), tracking the peak usage per
window in a shared dict for a metrics exporter:

```lua
local exposed = kong.ctx.shared.ratelimit_usage
if exposed then
  for period, w in pairs(exposed.windows) do
    if w.limit and w.limit > 0 and w.used and w.window_end_s then
      local key = "peak|" .. period .. "|" .. w.window_end_s
      local seen = shm:get(key)
      if not seen or w.used > seen then
        shm:set(key, w.used, WINDOW_SECONDS[period] + grace)
      end
    end
  end
end
```

## Caveats

1. Batching introduces an error of upto `batch_size * (number of kong instances)` since the local count is used to check if request should be allowed or not and it can be outdated (in the worst case) by `batch_size * (number of kong instances)` giving the above error margin.  
This can be mitigated by reducing the batch size to the smallest possible value (which the database can support). In our tests we found this error margin to be too minuscule (<0.5%). This error margin can also be accounted for while deciding the rate limit (if rate limit is 100, set it to 99 accounting for upto 1% error).
2. This plugin only works with a [redis cluster](https://redis.io/topics/cluster-tutorial).

## Roadmap

1. Add support for sliding windows.
2. Add support for custom window size (eg. 2hrs, 3hrs, 10 minutes, 3 days)
