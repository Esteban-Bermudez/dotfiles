---
name: heroku-rails-console-readonly
description: Query a Heroku-hosted Rails app's production or staging database read-only, the way you would in a Rails console. Use when the user asks to look something up in prod or staging data, check a record, or investigate a customer issue in a Heroku app.
---

# Read-only Rails console on Heroku

Runs Ruby inside a Heroku app's Rails environment, with three locks that each
refuse writes on their own. You look and report; the user makes any change.

Needs `heroku` (logged in), `gh` (logged in), and `jq`.

## Steps

### 1. Name the repo

Use the repo the user named, as `owner/name`. If they named only the repo,
take the owner from the current folder's `git remote get-url origin`. If they
named none, use the current folder's repo:

```bash
gh repo view --json nameWithOwner -q .nameWithOwner
```

### 2. Find its Heroku apps

An app belongs to the repo when a commit Heroku deployed to it exists in the
repo. App and repo names are never assumed; this check is the source of truth.

```bash
bash -s -- <owner/name> <<'EOF'
check_app() {
  sha=$(heroku releases -a "$1" -n 50 --json 2>/dev/null | jq -r '[.[].description | capture("^Deploy (?<sha>[0-9a-f]{7,40})").sha][0] // empty')
  [ -n "$sha" ] && gh api "repos/$2/commits/$sha" --silent 2>/dev/null || return 0
  echo "$1 $(heroku apps:info -a "$1" --json 2>/dev/null | jq -r '.pipeline_coupling.stage // "no-pipeline"')"
}
export -f check_app
heroku apps --all --json 2>/dev/null | jq -r '.[].name' | xargs -P 10 -I{} bash -c 'check_app "$1" "$2"' _ {} "$1"
EOF
```

Each line is `<app> <stage>`. No lines means the repo is not deployed to any
Heroku app this user can see: say so and stop.

### 3. Confirm the app

Pick the app whose stage matches what the user asked for (production or
staging). Ask when they did not say, or when more than one app matches. Then
confirm in one line before running anything, e.g.
`public_app → paved (production). OK?`

Done when the user has confirmed one app.

### 4. Write the query into the guard

Write the script to a temp file, putting the query where marked. Print every
result with a `RESULT ` prefix so it can be filtered out of the boot noise.

```ruby
conn = ActiveRecord::Base.connection
case conn.adapter_name
when /postg/i
  conn.execute("SET SESSION CHARACTERISTICS AS TRANSACTION READ ONLY")
  db_read_only = conn.select_value("SHOW transaction_read_only") == "on"
when /mysql|trilogy/i
  conn.execute("SET SESSION TRANSACTION READ ONLY")
  db_read_only = conn.select_value("SELECT @@session.transaction_read_only").to_i == 1
else
  abort "GUARD unsupported adapter #{conn.adapter_name}"
end
abort "GUARD database is not read-only" unless db_read_only
puts "GUARD #{conn.adapter_name} read-only"

begin
  ActiveRecord::Base.transaction do
    ActiveRecord::Base.while_preventing_writes do
      # QUERY GOES HERE, e.g.
      # puts "RESULT #{Campaign.find(19537).attributes.slice('id', 'published_price').inspect}"
    end
    raise ActiveRecord::Rollback
  end
rescue => e
  puts "RESULT FAILED #{e.class}: #{e.message.lines.first}"
end
```

An exception that escapes `rails runner` is reported to the app's error
alerts and pages the team, so the `rescue` prints it instead.

The three locks:

1. **Database:** the session is switched to read-only and checked; the
   script aborts if the database did not switch.
2. **Rails:** `while_preventing_writes` raises `ActiveRecord::ReadOnlyError`
   on any insert, update, or delete, including raw SQL.
3. **Rollback:** everything runs in a transaction that is always rolled back.

### 5. Run it

```bash
heroku run --no-tty -a <app> -- rails runner - < /tmp/<name>.rb 2>&1 | grep -iE '^(GUARD|RESULT)|error'
```

Done when a `GUARD ... read-only` line printed, followed by the results. With
no `GUARD` line, nothing ran under the locks: show the error and stop. On
`RESULT FAILED`, fix the query and run it again; results printed before the
failure are still valid.

### 6. Report

Answer the user's question in plain words, citing the records you read.

## Rules

- The locks cover the database only. Call outside services read-only:
  Stripe `retrieve` and `list`, never `create`, `update`, or `delete`. Leave
  out mailers, `deliver_now`, `perform_now`, and job enqueues; those reach
  Redis, email, or APIs the locks do not cover.
- When the fix needs a write, hand the user the exact console commands to run
  themselves, using `heroku run rails console -a <app>`, and run nothing that
  changes data.
- Print only the fields the question needs. Leave secrets out of the output:
  config var values, tokens, and full database URLs.
- Keep each script short: it holds a transaction open while it runs.
- In a query that joins tables, name the table on shared columns such as
  `created_at` (`campaigns.created_at`).
