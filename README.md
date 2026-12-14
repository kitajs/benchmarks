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
* __Run:__ Mon Dec 14 2026 12:15:19 GMT+0000 (Coordinated Universal Time)
* __Method:__ `autocannon -c 100 -d 40 -p 10 localhost:3000` (two rounds; one to warm-up, one to measure)

|                          | Version  | Router | Requests/s | Latency (ms) | Throughput/Mb |
| :--                      | --:      | --:    | :-:        | --:          | --:           |
| bare                     | v20.20.2 | ✗      | 44385.6    | 22.04        | 7.92          |
| fastify                  | 4.29.1   | ✓      | 43563.2    | 22.46        | 7.81          |
| polka                    | 0.5.2    | ✓      | 43413.6    | 22.53        | 7.74          |
| rayo                     | 1.4.6    | ✓      | 43333.6    | 22.57        | 7.73          |
| kita                     | 1.1.36   | ✓      | 43315.2    | 22.58        | 7.77          |
| connect                  | 3.7.0    | ✗      | 42858.4    | 22.82        | 7.64          |
| server-base-router       | 7.1.32   | ✓      | 42551.0    | 22.99        | 7.59          |
| server-base              | 7.1.32   | ✗      | 42514.2    | 23.01        | 7.58          |
| polkadot                 | 1.0.0    | ✗      | 42180.0    | 23.21        | 7.52          |
| 0http                    | 3.5.3    | ✓      | 40864.8    | 23.98        | 7.29          |
| connect-router           | 1.3.8    | ✓      | 40285.8    | 24.32        | 7.18          |
| h3                       | 1.15.11  | ✗      | 39684.0    | 24.70        | 7.08          |
| h3-router                | 1.15.11  | ✓      | 38848.0    | 25.24        | 6.93          |
| hono                     | 4.13.27  | ✓      | 37190.4    | 26.38        | 6.10          |
| restana                  | 4.9.9    | ✓      | 37007.8    | 26.52        | 6.60          |
| koa                      | 2.16.4   | ✗      | 34563.8    | 28.43        | 6.16          |
| take-five                | 2.0.0    | ✓      | 33365.0    | 29.46        | 12.00         |
| restify                  | 11.1.0   | ✓      | 33237.0    | 29.58        | 5.99          |
| koa-isomorphic-router    | 1.0.1    | ✓      | 32968.0    | 29.83        | 5.88          |
| koa-router               | 12.0.1   | ✓      | 31333.4    | 31.41        | 5.59          |
| hapi                     | 21.4.14  | ✓      | 30360.8    | 32.42        | 5.41          |
| fastify-big-json         | 4.29.1   | ✓      | 11193.0    | 88.75        | 128.78        |
| express                  | 4.22.3   | ✓      | 10827.4    | 91.78        | 1.93          |
| express-with-middlewares | 4.22.3   | ✓      | 9654.0     | 103.00       | 3.59          |
| micro-route              | 2.5.0    | ✓      | N/A        | N/A          | N/A           |
| micro                    | 10.0.2   | ✗      | N/A        | N/A          | N/A           |
| microrouter              | 3.1.3    | ✓      | N/A        | N/A          | N/A           |
| trpc-router              | 10.45.4  | ✓      | N/A        | N/A          | N/A           |
