# Can a customer place an order after a restore?

Use this checklist for a timed recovery drill. Pick one real user journey, such as opening an existing order and placing another. Run it in an isolated environment with synthetic data. Adapt the checks to the service before starting the clock.

Copy this file into a **private** incident workspace. Keep the results and logs private. Never include credentials or personal data in this record.

## Define the pass criteria before the drill

| Field | Fill in before starting |
| --- | --- |
| Service and user journey | |
| Operator and independent observer | |
| Application build and schema version | |
| Backup set and recovery point to test | |
| Maximum acceptable downtime (RTO) | |
| Maximum acceptable data loss in time (RPO) | |
| Time zone for all timestamps | UTC |
| Evidence location and cleanup owner | |

## Prepare a safe target

- [ ] Use a disposable target with separate credentials and no route to production. Check the target identifier with the observer.
- [ ] Block outbound email, payment calls, webhooks and external queues. Use test doubles for dependencies the journey needs.
- [ ] Disable scheduled jobs and consumers until their destinations are verified. Confirm that the test cannot change production DNS or backups.
- [ ] Use a synthetic backup created through the normal backup procedure. Keep the source read-only. Verify the backup manifest and that the recovery role can access the required keys.
- [ ] Record one known order and its amount before the recovery point. Add a second order just after that point. Keep the expected IDs and timestamps outside the system being restored.
- [ ] Stop if isolation, authorization or the identity of the target is uncertain.

## Restore into the empty environment

- [ ] Record the simulated interruption time and start the clock. Include the time to find the backup, obtain access and prepare anything that would be missing in a real incident.
- [ ] Restore the database, files and required configuration to the agreed point. Record the backup identifier and last replayed transaction or timestamp.
- [ ] Check database integrity and the schema version. Pin a compatible application build and prevent unintended startup migrations.
- [ ] Start the service in isolation. Record when the health check first passes. Keep the clock running.

## Prove that the user journey works

- [ ] Sign in with a test account. Read the first order through the application and compare its ID, amount, currency and status with the expected values.
- [ ] Check the second order against the selected recovery point. For an exact restore to a point before it was written, it should be absent. Investigate any unexpected boundary.
- [ ] Check an attachment or other file referenced by a restored record. Confirm the application can open it.
- [ ] Create a fresh order with a test payment method. Reload it in a new session and verify its persisted total and unique ID.
- [ ] If the journey needs a worker, run one against a test queue and verify the outcome. Confirm that no real notification or charge occurred.
- [ ] Record when the full journey passes. If any required step fails, record a failed or incomplete drill.

## Decide whether recovery met the targets

| Observation | Result |
| --- | --- |
| Simulated interruption (T0) | |
| Latest verified consistent recovery point (P) | |
| First healthy response | |
| Full journey verified (T1) | |
| Time to usable service, T1 minus T0 | |
| Recovery point gap, T0 minus P | |
| RTO met / RPO met / journey passed | |
| Missing records and unresolved dependencies | |
| Overall result and limits of the rehearsal | |

Use a verified transaction boundary for P. A quiet period with no orders can make the latest order timestamp misleading. If P is unknown, record the gap as unknown. Report any preparation excluded from the timing.

**Worked example.** At 10:00 UTC a simulated outage starts. The last verified recovery point is 09:56. A health check passes at 10:09 and the checkout succeeds at 10:17. The gap is 4 minutes and the time to usable service is 17 minutes. With an RPO of 5 minutes and an RTO of 15 minutes, the data target passes and the time target fails by 2 minutes.

## Close the drill

- [ ] Record each failed check, its impact, a named owner and a retest date in the private record.
- [ ] Save redacted evidence. Remove the disposable resources and temporary access. Confirm the original backup is intact.
- [ ] Repeat after changes to backup formats, access policies, database schemas or critical dependencies.

A failed code release may have a shorter recovery path. See [how we separate code rollback from database recovery](https://www.polishift.com/case-studies/release-platform?utm_source=github&utm_medium=referral&utm_campaign=expert_article&utm_content=restore_checklist) for an example.

PoliShift · Version 1.0 · 22 December 2026.
