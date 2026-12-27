# Local match checks

Run pnpm test for engine, scorecard, API and UI tests. Start the API and Docker services before the following checks.

```powershell
node backend/tests/realtime/smoke.mjs
Get-Content tests/load/live.js -Raw | docker run --rm -i grafana/k6:1.4.2 run --quiet --no-usage-report -
```

The first command checks replay, HTTP history and five live deliveries per client. Each of the 50 clients must receive each delivery within one second of the server starting its broadcast. Keep this test on the server host so both timestamps use the same clock.

The Docker Desktop k6 scenario checks 50 concurrent sockets, ordered sequences and batting totals including extras. Its container clock may drift from the Windows host. Run both commands for coverage. Neither test measures public internet latency or rendering time.
