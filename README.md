# OpenTofu remote-state bucket template

Creates one S3 bucket to hold the OpenTofu remote state for one git
repository. Vendor it into a repo as a subtree at `aws-tofu-backend/`:

```sh
git subtree add --prefix=aws-tofu-backend <template-repo-url> main
```

Then run the two-phase procedure below, and the repo has a dedicated,
hardened state bucket that is itself managed as code.

Requires OpenTofu >= 1.10 (uses S3-native locking via `use_lockfile`,
so no DynamoDB table is needed).

What the bucket gets:

- **Versioning** — every state write is recoverable; this is the safety
  net for a corrupted or accidentally deleted state file.
- **SSE-KMS encryption at rest** with a dedicated customer-managed KMS
  key per repo, automatic annual rotation enabled (~$1/month per key).
  Reading state requires `kms:Decrypt` on the key in addition to
  `s3:GetObject`, and key usage is logged in CloudTrail.
- **TLS-only access** enforced by bucket policy; **all public access
  blocked.**
- **Optional access logging** — set `access_log_bucket` to a central,
  org-level log bucket and every read/write of state is recorded. Create
  that log bucket (or account-wide CloudTrail S3 data events) once,
  outside this per-repo template.
- **`prevent_destroy`** on the buckets and the KMS keys — `tofu
  destroy` refuses to delete the state or the keys that decrypt it
  unless you deliberately remove the guards.
- **Lifecycle rule** expiring noncurrent state versions after 90 days
  (configurable) and removing the delete markers that lock files leave
  behind, so versioning doesn't accumulate cost forever.
- **Cross-region replica** — every write is replicated to a second
  bucket in `replica_region` (default `us-west-2`), so the state
  survives losing the primary region. See
  [Cross-region replica](#cross-region-replica).

## Bootstrap procedure

### Phase 1 — create the bucket with local state

```sh
tofu init
tofu apply -var repo_name=<repo-name>          # add -var region=... if not us-east-1
```

The `backend.tf` block is commented out at this point, so state lands in
a local `terraform.tfstate`. The bucket is named
`<repo_name>-tfstate-<account_id>` unless you override `bucket_name`,
and its replica is `<bucket name>-replica` in `replica_region` unless you
override `replica_bucket_name`. If `region` is `us-west-2`, set
`replica_region` to some other region.

### Phase 2 — migrate the state into the bucket it just created

```sh
tofu output state_bucket                        # bucket name
tofu output state_kms_key_arn                   # KMS key ARN
```

Uncomment the `terraform { backend "s3" { ... } }` block in `backend.tf`,
fill in the bucket name and KMS key ARN (and region if changed), then:

```sh
tofu init -migrate-state
rm terraform.tfstate terraform.tfstate.backup   # local copy is now redundant
```

Commit everything. The bootstrap config's own state now lives at
`bootstrap/terraform.tfstate` inside the bucket it manages.

### Phase 3 — point the repo's real configuration at the bucket

```sh
tofu output backend_config
```

Paste that block into the repo's main root module and `tofu init`. Use a
distinct `key` per root module (the bootstrap state uses
`bootstrap/terraform.tfstate`; the main config uses `terraform.tfstate`
by default). One bucket per repo, many keys, is fine — the rule this
template enforces is no bucket shared *across* repos.

## Pulling upstream updates

```sh
git subtree pull --prefix=aws-tofu-backend <template-repo-url> main
```

Do not use `--squash`: upstream commits should land individually in the
consuming repo's history so every change is visible, not collapsed into
one opaque sync commit.

Customize by editing these files in place — that includes the required
edits (uncommenting `backend.tf`) and any repo-specific hardening (extra
policy statements, longer retention, tags). Local edits and upstream
changes three-way merge on pull; a conflict means upstream changed
something you customized, which is exactly when you should be looking at
it. Resolve by reading the upstream change and re-applying your
customization on top. A clean merge is still worth a skim: `git log` the
new commits after pulling.

To call this directory as a module from a larger configuration instead
of applying it on its own, delete the two `provider` blocks in
`versions.tf` and pass both providers in:

```hcl
module "state" {
  source    = "./aws-tofu-backend"
  repo_name = "<repo-name>"

  providers = {
    aws         = aws
    aws.replica = aws.replica # must be a different region from aws
  }
}
```

## Cross-region replica

The replica is hardened like the source bucket: versioning, its own
customer-managed KMS key in the replica region, TLS-only, public access
blocked, `prevent_destroy`, and the same lifecycle rule. Delete markers
are replicated too, so the replica tracks the source, including lock
files being removed on unlock. The added cost is a second KMS key
(~$1/month) plus storage and transfer for a few KB per state write.

- **Enabling on an existing bucket:** S3 replication only covers objects
  written after it's turned on. The current state reaches the replica on
  its next write. To backfill right away, run an S3 Batch Replication
  job on the bucket.
- **Recovering from a regional outage:** point the backend block at
  `tofu output replica_bucket`, `replica_bucket_region`, and
  `replica_kms_key_arn`, then run `tofu init -reconfigure`. Nothing
  replicates back, so copy the state to the primary bucket once it's
  reachable again before switching back.
- **Compliance scanners** that require every bucket to be replicated
  (Vanta's "S3 backup configured for redundancy across regions" test,
  for example) flag the replica too. Pass the scanner's suppression tag
  through `replica_tags`, e.g.
  `replica_tags = { VantaNoAlert = "Cross-region replica of <bucket>" }`.
  Vanta's tag takes the bucket out of scope for *every* Vanta test, not
  just that one.

## Access notes

- Any principal that runs `tofu plan`/`apply` against this backend needs
  `kms:Decrypt` and `kms:GenerateDataKey` on the state key, in addition
  to the usual S3 permissions on the bucket.
- `kms_key_id` in the backend block is not optional decoration: with
  `encrypt = true` alone, the backend requests SSE-S3 per object, which
  overrides the bucket's default KMS encryption. Setting `kms_key_id` is
  what makes the state objects KMS-encrypted.
- The principal that applies *this* template also creates the
  replication role and hands it to S3, so it needs `iam:CreateRole`,
  `iam:PutRolePolicy`, and `iam:PassRole` on
  `<repo_name>-tfstate-replication`. Principals that only run plan/apply
  against the backend never touch the replica.

## Why OpenTofu code instead of `aws s3api` commands?

A state bucket is not one CLI call — it's a bucket plus versioning,
encryption, public-access block, TLS policy, and lifecycle rules. As a
shell script that's a pile of imperative calls that are hard to make
idempotent and impossible to diff against reality. As OpenTofu code it's
declarative, reviewable, and `tofu plan` detects drift (someone disabling
versioning in the console shows up as a diff). Since every repo stamps
its own bucket from this template, the buckets stay uniform, and
hardening improvements to the template can be rolled out with a plan and
apply per repo rather than by hand.

## Why migrate the state into the bucket it created?

The alternative is leaving the bootstrap state local (or committing it to
git). That's worse on every axis that matters:

- A local state file lives on one laptop; when that laptop is gone, so is
  the record that this config manages the bucket.
- Committed state means no locking, merge conflicts on a machine-written
  file, and a habit of putting state in git — state files in general can
  contain secrets, so the habit is dangerous even when this one doesn't.
- Migrated state gets everything the bucket exists to provide: locking,
  encryption, versioning, durability.

The circularity ("the state describing the bucket lives in the bucket")
sounds alarming but has small, well-mitigated failure modes:

- **`tofu destroy` could delete the bucket out from under its own
  state.** Blocked by `prevent_destroy`; you must edit the code to even
  attempt it.
- **If the state object is lost, the config no longer knows about the
  bucket.** Versioning makes loss unlikely, and recovery is trivial
  anyway: this config is about twenty resources on two buckets, and
  `tofu import` rebuilds the state in minutes. This is the key point —
  the blast radius of the circular dependency is one small, easily
  re-imported config, which is a good trade for never having stray local
  state.

This is the standard bootstrap pattern; `tofu init -migrate-state`
exists precisely for it.
