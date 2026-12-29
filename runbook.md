# Thursday rollout

**Window** — Thursday, 14 January 2027, 02:00–02:30 UTC

## Export worker upgrade

- **01:55** — Priya posts the maintenance notice.
- **02:00** — Sam pauses the workers. Leave the queue open.
- **02:10** — Deploy the new build and run a sample export.
- **02:25** — Check the CSV headers and resume processing.

If the sample fails, roll back to the previous build before draining the queue. Post an update once the backlog clears.
