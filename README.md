<div align="center">
  <img src="https://github.com/fastify/graphics/raw/HEAD/fastify-landscape-outlined.svg" width="650" height="auto"/>
</div>

<div align="center">

[![CI](https://github.com/fastify/fastify/workflows/ci/badge.svg)](https://github.com/fastify/fastify/actions/workflows/ci.yml)
[![Coverage Status](https://coveralls.io/repos/github/fastify/fastify/badge.svg?branch=master)](https://coveralls.io/github/fastify/fastify?branch=master)
[![js-standard-style](https://img.shields.io/badge/code%20style-standard-brightgreen.svg?style=flat)](http://standardjs.com/)
[![NPM version](https://img.shields.io/npm/v/fastify.svg?style=flat)](https://www.npmjs.com/package/fastify)
[![NPM downloads](https://img.shields.io/npm/dm/fastify.svg?style=flat)](https://www.npmjs.com/package/fastify) [![Discord](https://img.shields.io/discord/725613461949906985)](https://discord.gg/fastify)

</div>
<br />

# TL;DR

* [Fastify](https://github.com/fastify/fastify) is a fast and low overhead web framework for Node.js.
* This package shows how fast it is comparatively.
* For metrics (cold-start) see [metrics.md](./METRICS.md)

# Requirements

To be included in this list, the framework should captivate users' interest. We have identified the following minimal requirements:
- **Ensure active usage**: a minimum of 500 downloads per week
- **Maintain an active repository** with at least one event (comment, issue, PR) in the last month
- The framework must use the **Node.js** HTTP module

# Usage

Clone this repo. Then 

```
node ./benchmark [arguments (optional)]
```

#### Arguments

* `-h`: Help on how to use the tool.
* `compare`: Get comparative data for your benchmarks.

> You may also compare all test results, at once, in a single table; `benchmark compare -t`

> You can also extend the comparison table with percentage values based on fastest result; `benchmark compare -p`
# Benchmarks

* __Machine:__ linux x64 | 4 vCPUs | 15.6GB Mem
* __Node:__ `v20.20.2`
* __Run:__ Mon Dec 07 2026 05:54:37 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| bare                     | v20.20.2 | ✗      | 70898.4    | 13.59        | 12.64         |
| connect                  | 3.7.0    | ✗      | 69303.6    | 13.93        | 12.36         |
| polka                    | 0.5.2    | ✓      | 68955.2    | 14.00        | 12.30         |
| kita                     | 1.1.36   | ✓      | 68931.2    | 14.01        | 12.36         |
| rayo                     | 1.4.6    | ✓      | 68796.8    | 14.04        | 12.27         |
| fastify                  | 4.29.1   | ✓      | 68064.0    | 14.21        | 12.20         |
| server-base-router       | 7.1.32   | ✓      | 68000.0    | 14.22        | 12.13         |
| server-base              | 7.1.32   | ✗      | 66867.2    | 14.47        | 11.92         |
| connect-router           | 1.3.8    | ✓      | 65104.8    | 14.85        | 11.61         |
| hono                     | 4.13.23  | ✓      | 61386.4    | 15.79        | 10.07         |
| polkadot                 | 1.0.0    | ✗      | 57492.8    | 16.90        | 10.25         |
| koa                      | 2.16.4   | ✗      | 55869.6    | 17.40        | 9.96          |
| 0http                    | 3.5.3    | ✓      | 54391.2    | 17.89        | 9.70          |
| restana                  | 4.9.9    | ✓      | 53024.8    | 18.37        | 9.46          |
| take-five                | 2.0.0    | ✓      | 52766.4    | 18.46        | 18.97         |
| restify                  | 11.1.0   | ✓      | 52429.6    | 18.57        | 9.45          |
| h3                       | 1.15.11  | ✗      | 52331.2    | 18.62        | 9.33          |
| koa-isomorphic-router    | 1.0.1    | ✓      | 52177.6    | 18.66        | 9.30          |
| koa-router               | 12.0.1   | ✓      | 51720.8    | 18.85        | 9.22          |
| h3-router                | 1.15.11  | ✓      | 49063.2    | 19.88        | 8.75          |
| hapi                     | 21.4.14  | ✓      | 45286.4    | 21.57        | 8.08          |
| express                  | 4.22.3   | ✓      | 16397.8    | 60.45        | 2.92          |
| express-with-middlewares | 4.22.3   | ✓      | 15224.3    | 65.16        | 5.66          |
| fastify-big-json         | 4.29.1   | ✓      | 14402.8    | 68.89        | 165.72        |
| micro-route              | 2.5.0    | ✓      | N/A        | N/A          | N/A           |
| micro                    | 10.0.2   | ✗      | N/A        | N/A          | N/A           |
| microrouter              | 3.1.3    | ✓      | N/A        | N/A          | N/A           |
| trpc-router              | 10.45.4  | ✓      | N/A        | N/A          | N/A           |
