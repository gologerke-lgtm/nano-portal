# nano-load

Zero-dependency Node.js **HTTP API Load Tester & Live Web Benchmarker** with high-resolution latency percentiles (`min`, `avg`, `p50`, `p95`, `p99`, `max`), throughput (`req/s`), and status code breakdowns.

## CLI Usage

```bash
node src/cli.js --url http://localhost:4400/health --requests 500 --concurrency 25
```

## Interactive Web Dashboard

```bash
npm start
# Open http://localhost:4500
```

## Run Tests

```bash
npm test
```
