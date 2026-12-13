# NanoCron — Zero-Dependency Node.js Cron Parser & Job Scheduler

A deterministic 5-field UTC cron expression parser, next-trigger calculator, and tick-driven job scheduler in pure Node.js supporting wildcards, step intervals, ranges, and comma-separated lists.

## Architecture & Modules
- **Cron Parser & Scheduler (`cron.js`)**: `CronExpression` field validator (`minute`, `hour`, `dayOfMonth`, `month`, `dayOfWeek`), `nextRun()` minute-horizon solver, and `NanoScheduler` tick dispatcher.
- **Automated Regression Suite (`cron.test.js`)**: `node:test` verification covering weekend rollover calculations, step/range combinations, and invalid field rejection.
