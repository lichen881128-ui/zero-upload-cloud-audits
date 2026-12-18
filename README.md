# Zero-Upload Cloud, SQL & Ops Cost Audits

A curated collection of **read-only diagnostic SQL queries, AWS CLI snippets, and free no-sign-up browser-local audit tools** for engineers who want to spot cloud/warehouse waste in 30 seconds without granting third-party SaaS access to production credentials.

- **Full Interactive Directory (10 Live Tools)**: [https://audits.dkvv.click](https://audits.dkvv.click)

---

## Live Audit Tools (No Sign-Up Required)

### Cloud & Observability FinOps
| Tool | What It Audits Locally | Live Link |
|---|---|---|
| **CWLogAudit** | AWS CloudWatch Logs `describe-log-groups` JSON: Never-Expire storage black holes, compliance guardrails (`cloudtrail`/`audit`/`pci`/`hipaa`), Standard → IA 50% ingest candidates, Bash & Terraform patches | [cwlog.dkvv.click](https://cwlog.dkvv.click) |
| **DogLeak** | Datadog Usage CSVs: custom metric cardinality spikes (`Max/Avg`), non-prod spend, indexed vs. ingested log waste, Metrics Without Limits tickets | [ddaudit.dkvv.click](https://ddaudit.dkvv.click) |

### Data Warehouse & SQL Audits
| Tool | What It Audits Locally | Live Link |
|---|---|---|
| **PgIndexAudit** | PostgreSQL read-only catalog CSV: unused/prefix-redundant indexes (excluding PK/unique/FK/partitioned), `DROP INDEX CONCURRENTLY` + rollback `CREATE` comments | [pgaudit.dkvv.click](https://pgaudit.dkvv.click) |
| **SnowLeak** | Snowflake `QUERY_HISTORY` + `WAREHOUSE_METERING_HISTORY` CSV: idle warehouses, short-query oversizing, spill-to-remote, DDL & 7-day diff | [snowcheck.dkvv.click](https://snowcheck.dkvv.click) |
| **dbtRunCheck** | dbt `manifest.json` + `run_results.json`: true DAG critical path, runtime regressions, missing `unique`/`not_null` tests | [dbtdag.dkvv.click](https://dbtdag.dkvv.click) |
| **BQLeak** | Google BigQuery `INFORMATION_SCHEMA.JOBS_BY_PROJECT` & `TABLE_STORAGE` CSV: $6.25/TiB scan waste, Logical vs. Physical storage (incl. Time Travel & Fail-safe), DDL | [bqleak.dkvv.click](https://bqleak.dkvv.click) |

### Ops, Auth & E-Commerce Checks
| Tool | What It Audits Locally / Server-Side | Live Link |
|---|---|---|
| **SAMLPreflight** | SAML 2.0 Metadata XML & X.509 rollover check (local XML offline; optional public URL fetch & expiry watch) | [samlcheck.dkvv.click](https://samlcheck.dkvv.click) |
| **FlowWatchdog** | Two-signal delivery reconciliation & monthly client ledger for n8n/Make workflows *(server-side storage)* | [flowwatchdog.dkvv.click](https://flowwatchdog.dkvv.click) |
| **PayoutLedger** | TikTok Shop & Shopify settlement, cross-month refunds, chargebacks & sample ROI reconciler (BigInt cents) | [payoutcheck.dkvv.click](https://payoutcheck.dkvv.click) |
| **3PLAudit** | 3PL fulfillment & shipping invoice CSV contract-rate & duplicate-charge auditor | [3plcheck.dkvv.click](https://3plcheck.dkvv.click) |
| **GMC Preflight** | Google Merchant Center policy, shipping/return & footer consistency checker *(server-side fetch)* | [gmccheck.dkvv.click](https://gmccheck.dkvv.click) |

---

## Copy-Paste Read-Only Diagnostic Snippets

### 1. AWS CloudWatch Logs — Export Metadata Only (Zero Log Body Content)
```bash
aws logs describe-log-groups --output json > cw-log-groups.json
```
Drop `cw-log-groups.json` into [cwlog.dkvv.click](https://cwlog.dkvv.click) (works in DevTools Offline mode) to rank Never-Expire storage costs, protect compliance prefixes automatically, and generate dry-run `put-retention-policy` scripts + Terraform patches.

### 2. Snowflake — 10-Line Read-Only `QUERY_HISTORY` Export (Zero `QUERY_TEXT`)
```sql
SELECT
  SHA2(USER_NAME, 256) AS user_hash,
  WAREHOUSE_NAME,
  WAREHOUSE_SIZE,
  EXECUTION_STATUS,
  START_TIME,
  TOTAL_ELAPSED_TIME,
  EXECUTION_TIME,
  BYTES_SCANNED,
  BYTES_SPILLED_TO_LOCAL_STORAGE,
  BYTES_SPILLED_TO_REMOTE_STORAGE
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE START_TIME >= DATEADD('day', -7, CURRENT_TIMESTAMP());
```
Drop the exported CSV into [snowcheck.dkvv.click](https://snowcheck.dkvv.click) to audit idle/oversized warehouses and remote spill locally.

### 3. PostgreSQL — Read-Only Index Usage & `stats_reset` Guardrail
Drop the read-only `pg_stat_user_indexes` + `pg_index` CSV from [pgaudit.dkvv.click](https://pgaudit.dkvv.click) to identify zero-scan and left-prefix redundant B-tree indexes while automatically blocking drops if `stats_reset` is under 14 days old.

---

## Explicit Privacy & Boundary Note

- **Local-first CSV/JSON/XML auditors** (`CWLogAudit`, `DogLeak`, `PgIndexAudit`, `SnowLeak`, `dbtRunCheck`, `PayoutLedger`, `3PLAudit`, and local-XML mode in `SAMLPreflight`): raw files, SQL identifiers, metric names, and account IDs are parsed locally in a Web Worker and **never uploaded** (verifiable with DevTools Offline
- | **RDSLeak** | AWS RDS & Aurora read-only CLI JSON: Extended Support surcharges (PG 12/14 & MySQL 8.0), orphan manual snapshots (protecting cross-region copies & prod sources), gp2→gp3 & non-prod Multi-AZ | [rdsleak.dkvv.click](https://rdsleak.dkvv.click) |enabled). When online on non-sample runs, these pages send a minimal anonymous count/digest (zero raw file contents) for a 7-day validation scoreboard.
- **Server-side tools**: `FlowWatchdog` stores monitor receipts/ledgers server-side; `GMC Preflight` fetches public storefront URLs server-side; `SAMLPreflight` optional URL fetch and expiry watches use server-side storage.
- **Cost figures**: dollar savings estimates are illustrative calculations based on public list prices or user-editable contract rates, not confirmed vendor invoice reductions.
