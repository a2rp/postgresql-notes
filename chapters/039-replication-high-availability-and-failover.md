# Chapter 039: Replication, High Availability, and Failover

## Learning goals

You will distinguish replication from backup, understand physical streaming replication basics, learn synchronous versus asynchronous replication, and plan failover without assuming it is automatic.

## 1. Replication is not a backup

Replication copies changes from a primary server to one or more standby servers. It can improve availability and support read-only workloads, but mistakes such as accidental DELETE may also replicate.

Backups protect historical recovery points; replication maintains another current copy. A resilient system often needs both.

## 2. Physical streaming replication

PostgreSQL physical replication sends WAL records from a primary to a standby. The standby replays the changes and can serve read-only queries when configured as a hot standby.

A physical standby is generally based on a compatible base backup and WAL stream. Major version compatibility, replication permissions, network security, and server settings must match PostgreSQL documentation for the version.

Do not copy production configuration blindly. Build a lab in isolated machines or use a managed service's documented replica process.

## 3. Asynchronous and synchronous replication

- **Asynchronous:** the primary can commit before a standby confirms receipt/replay. Lower latency, but recent committed transactions may be lost if the primary fails before the WAL reaches the standby.
- **Synchronous:** commit waits for configured standby acknowledgement. This can reduce potential loss, but increases latency and can affect availability if synchronous standbys are unavailable.

The exact acknowledgement level (write, flush, apply) matters. Synchronous replication is not the same as a backup and does not by itself solve split-brain.

## 4. Replication slots and WAL retention

Replication slots prevent required WAL from being removed before a consumer reads it. If a replica falls far behind or stops, retained WAL can consume disk space. Monitor slot lag and disk capacity.

A slot is a retention mechanism, not a free safety feature. Drop abandoned slots only after verifying their owner and consequences.

## 5. Failover and split-brain

Failover promotes a standby to primary. A complete system must also:

- detect failure reliably,
- prevent the old primary from accepting writes (fencing),
- choose/promote the correct standby,
- update client connection routing,
- verify replication state and data loss window,
- rejoin or rebuild the former primary safely.

Automatic failover requires orchestration and fencing. Without fencing, two writable primaries can create split-brain data divergence.

## 6. Replication lag and read routing

A standby may lag behind the primary. Read-after-write requests sent to a lagging replica may not see the latest change. Route consistency-sensitive reads to the primary or implement a verified consistency strategy.

Monitor received/replayed WAL positions, replay delay, and application impact. Metrics and views vary by version.

## 7. High-availability design checklist

- Define RPO and RTO.
- Decide which failures are in scope: process, host, zone, region, operator error.
- Choose synchronous/asynchronous behavior and acceptable data loss.
- Use fencing and tested promotion procedures.
- Test client reconnection and DNS/proxy behavior.
- Monitor lag, slot retention, and disk.
- Preserve independent backups and run restore drills.
- Document failback/rejoin steps and rehearse them.

Managed PostgreSQL can operate replicas and failover, but understand provider guarantees, maintenance windows, and recovery objectives.

## Exercises

1. Why is replication not a backup?
2. What is the durability/latency trade-off between asynchronous and synchronous replication?
3. What can happen if a replication slot retains WAL indefinitely?
4. What is split-brain?
5. Why might a read replica not show a just-committed write?
6. What does fencing protect against?
7. Which metrics should you monitor for a standby?

## Challenges

### Challenge A: Choose a replication mode

For an analytics replica where a few seconds of lag is acceptable, choose a conceptual mode and explain why.

### Challenge B: Failover runbook

Write steps to declare primary failure, fence it, promote a standby, redirect clients, validate data, and record any data-loss window.

### Challenge C: Backup/replica recovery map

For accidental table deletion, host loss, and region outage, identify whether you need a backup, replica, or both.

## Answer key

1. Replication mirrors current changes, including harmful or accidental changes; it may not preserve older recovery points.
2. Asynchronous commits sooner but can lose unreplicated changes; synchronous waits for acknowledgement, increasing latency and possibly reducing availability.
3. WAL files may accumulate and fill disk, threatening the primary.
4. Two servers both accept writes as primary and diverge.
5. The standby may not have replayed the primary's WAL yet.
6. It ensures a failed/old primary cannot continue accepting writes after promotion, preventing two writable primaries.
7. WAL receive/replay lag, slot retained WAL, disk capacity, connection state, and replica health.
8. **Challenge A:** Asynchronous replication is generally suitable where small lag/data-loss risk is acceptable, combined with backups.
9. **Challenge B:** Verify failure, fence old primary, select/promote standby, update routing, check write/read health and lag, document potential lost transactions, then rebuild/rejoin old primary.
10. **Challenge C:** Accidental deletion needs a point-in-time backup recovery; host loss may use failover plus backups; region outage needs cross-region replica and independent backup, depending on RPO/RTO.

## Key takeaways

- Replicas improve availability but can copy mistakes.
- Backups and replicas solve different failure modes.
- Replication lag affects consistency and potential loss.
- Failover requires fencing and client routing.
- Monitor WAL retention and rehearse recovery.

## Further reading

- [High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)
- [Warm Standby](https://www.postgresql.org/docs/current/warm-standby.html)
- [Streaming Replication](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION)
- [Replication Slots](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION-SLOTS)
