# Temporary — Prototype snapshot → engineering on `case` (dual schema)

**Lab steps only.** Not a runbook product. Cutover **done 2026-12-09** — keep this note while database `case_proto` (prototype spare) is still useful for LLM A/B; delete when that spare is gone.

**Related:** issue [03](../projects/scored-eol-cause-list/issues/03-bring-the-lookup-foundation-onto-develop-from-prototype.md) · design [03-06](../projects/scored-eol-cause-list/design/03-06-mock-open-spikes-icing-rusting-new-dates-design.md) · naming [03-07](../projects/scored-eol-cause-list/design/03-07-eng-packet-bound-seed-naming.md)  
**Code:** `case` repo `docker/mysql/docker-compose.yml` · engineering migrations `services/case-api/src/main/resources/db/migration/`

**Goal**

| Database | Role |
|---|---|
| `case_proto` | Frozen prototype seed (A/B spare). Name is the database id; role = prototype. |
| `case` | Engineering E0 after wipe + Flyway (default app URL) |

**Assumptions — confirmed 2026-12-09 (live check)**

| # | Assumption | Status |
|---|---|---|
| 1 | Compose `docker/mysql/docker-compose.yml` → container `case-mysql`, port `3306` | **OK** — Up 6 days, `0.0.0.0:3306` |
| 2 | Root `case-root` · app user `case-user` / `case` | **OK** — matches compose + `application.properties` |
| 3 | Prototype already in DB `case` (Flyway v9 prototype history) | **OK** — ranks 1…9 (`create spike try` … `spike status link…`) |
| 4 | Engineering branch + migrations V1…V8 on disk | **OK** — `feature/7-bring-the-lookup-foundation-onto-develop-from-prototype`; V1–V8 present |
| 5 | Host has `flyway` CLI | **OK** — Flyway OSS 11.20.3 at `/usr/local/bin/flyway` |
| 6 | Database `case_proto` does not exist yet | **OK** — only DB `case` (before cutover) |

Default app URL stays `jdbc:mysql://localhost:3306/case` after cutover.

---

## 0) Preconditions

```bash
cd /home/jonathan/Projects/case

# MySQL up
docker ps --filter name=case-mysql

# On engineering branch (the code you will migrate)
git branch --show-current
# expect: feature/7-bring-the-lookup-foundation-onto-develop-from-prototype
```

Stop `case-api` if it is running against `case` (avoid mid-dump writes).

---

## 1) Snapshot prototype: dump `case`

```bash
mkdir -p /tmp/case-lab
docker exec case-mysql mysqldump -uroot -pcase-root \
  --single-transaction --routines --triggers \
  case > /tmp/case-lab/case_proto_$(date +%Y%m%d).sql

# sanity: file non-empty
ls -lh /tmp/case-lab/case_proto_*.sql
```

---

## 2) Create `case_proto` and restore the dump

```bash
docker exec -i case-mysql mysql -uroot -pcase-root <<'SQL'
CREATE DATABASE IF NOT EXISTS case_proto;
GRANT ALL PRIVILEGES ON case_proto.* TO 'case-user'@'%';
FLUSH PRIVILEGES;
SQL

# restore — use the exact dump path from step 1 (example date)
DUMP=$(ls -1t /tmp/case-lab/case_proto_*.sql | head -1)
echo "Restoring: $DUMP"
docker exec -i case-mysql mysql -uroot -pcase-root case_proto < "$DUMP"
```

**Prove prototype spare**

```bash
docker exec case-mysql mysql -ucase-user -pcase case_proto -e "
SELECT installed_rank, version, description, success
FROM flyway_schema_history
ORDER BY installed_rank;
SELECT COUNT(*) AS open_spikes FROM spike WHERE status = 'open';
"
```

Expect prototype history (V9-style descriptions). Keep this database untouched after this step.

---

## 3) Wipe engineering target: recreate empty `case`

```bash
docker exec -i case-mysql mysql -uroot -pcase-root <<'SQL'
DROP DATABASE IF EXISTS `case`;
CREATE DATABASE `case`;
GRANT ALL PRIVILEGES ON `case`.* TO 'case-user'@'%';
FLUSH PRIVILEGES;
SQL
```

`case` is now empty. `case_proto` (prototype spare) is unchanged.

---

## 4) Flyway-migrate engineering into `case`

From repository root, engineering branch, migrations path as above:

```bash
flyway \
  -url='jdbc:mysql://127.0.0.1:3306/case?allowPublicKeyRetrieval=true&useSSL=false' \
  -user=case-user \
  -password=case \
  -locations=filesystem:/home/jonathan/Projects/case/services/case-api/src/main/resources/db/migration \
  migrate
```

Expect: Successfully applied **8** migrations · now at **v8**.

**Alternate:** start `case-api` once with default URL `jdbc:mysql://localhost:3306/case` (IntelliJ or CLI) — Spring Flyway will migrate on boot. Still run step 5 prove.

---

## 5) Prove engineering `case`

```bash
docker exec case-mysql mysql -ucase-user -pcase case -e "
SELECT installed_rank, version, description, success
FROM flyway_schema_history
ORDER BY installed_rank;

SELECT status, COUNT(*) c FROM spike GROUP BY status;

SELECT id, status, created_at, working_orders, description
FROM spike WHERE status = 'open'
ORDER BY created_at;

SELECT COUNT(*) AS nov_solved_case FROM solved_case
WHERE fixed_at >= '2026-11-24' AND fixed_at < '2026-11-27';
"
```

Expect (engineering design 03-06):

- Flyway **v8**
- `open` = **3** (11-24 icing, 11-25 rusting, 11-26 Pack A)
- `solved` = **16**
- Nov `solved_case` = **0**

Optional fail counts:

```bash
docker exec case-mysql mysql -ucase-user -pcase case -e "
SELECT s.created_at, COUNT(*) fails
FROM spike_failed_result sfr
JOIN spike s ON s.id = sfr.spike_id
WHERE s.status = 'open'
GROUP BY s.created_at
ORDER BY s.created_at;
"
```

Expect 90 / 16 / 15 (Pack A).

---

## 6) Run the app (engineering = default)

`application.properties` already points at `case` — no change for normal engineering work:

```text
spring.datasource.url=jdbc:mysql://localhost:3306/case
```

Start API / UI as you usually do. Smoke the open-spike score path.

---

## 7) A/B when LLM score looks wrong

Point the same binary at the prototype spare:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/case_proto
```

Or one-shot:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments=--spring.datasource.url=jdbc:mysql://localhost:3306/case_proto
```

Compare response. Switch URL back to `case` when done.

**Compare shape, not WO string equality** — engineering uses 03-07 packet-bound ids (`WO-BCM-*`, `BCM-EOL-*`). Prototype may still say icing/rust museum ids.

---

## 8) Cleanup later (when A/B is done)

```bash
docker exec case-mysql mysql -uroot -pcase-root -e "DROP DATABASE IF EXISTS case_proto;"
rm -f /tmp/case-lab/case_proto_*.sql
rm -f /home/jonathan/Projects/case-docs/notes/14-temporary-note-prototype-to-engineering-local-db-cutover.md
```

Do **not** drop `case` unless you intend to remigrate engineering.

---

## Failure notes

| Symptom | Fix |
|---|---|
| Flyway checksum / version conflict on `case` | You did not wipe; repeat step 3 |
| `Access denied` on `case_proto` | Re-run `GRANT` in step 2 |
| `RSA public key is not available` | Add `allowPublicKeyRetrieval=true&useSSL=false` to JDBC URL |
| Dump empty / restore empty | Confirm `case-mysql` was up and prototype had data before wipe |
| Accidentally wiped before dump | Restore from `/tmp/case-lab/case_proto_*.sql` into `case` or `case_proto` |

---

## Idiot-index reminder

- One MySQL · two databases · one URL switch.
- No second compose.
- Delete this note when `case_proto` (prototype spare) is dropped.
