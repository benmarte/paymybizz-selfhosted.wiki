## Update Notifications

PayMyBizz checks for new releases once per day using the GitHub API. When a newer version is available:

- An **Update Available** button appears at the bottom of the sidebar (green, with a download icon).
- Clicking the button opens a notification with the exact command needed to update.
- The notification persists until you dismiss it. After dismissing, it reappears if a newer version is released.

The update command is always:

```bash
docker compose pull && docker compose up -d
```

## Current Version

The app version is displayed at the bottom of the sidebar (e.g. `v0.2.0`). This reflects the image version that was pulled from Docker Hub.

## Update Process

Updating PayMyBizz pulls the latest pre-built images — no code changes or rebuilds required.

### Step 1: Back Up Your Data

Always export your data before updating:

1. Go to **Settings > Data > Export All Data (ZIP)**
2. Save the backup file

Or use the Convex CLI:

```bash
npx convex export --env-file .env
```

### Step 2: Pull and Restart

```bash
docker compose pull && docker compose up -d
```

This pulls the latest pre-built images from Docker Hub and restarts all services. The `convex-init` container re-runs automatically, pushing updated schema and functions to the backend.

## Schema Migrations

Convex schema changes are backwards-compatible. When the init container pushes updated functions:

- New tables are created automatically
- New fields on existing tables use optional types or defaults
- Existing data is preserved

No manual migration scripts are needed.

## Rollback

If an update causes issues:

### Step 1: Revert the Code

```bash
git checkout <previous-commit-hash>
```

### Step 2: Rebuild

```bash
docker compose up -d --build
```

### Step 3: Restore Data (if needed)

If the update modified data in an incompatible way, restore from your backup:

1. Go to **Settings > Data > Import Data**
2. Select your backup ZIP file
3. Choose **Clear & Replace**

## Automatic Function Deployment

The `convex-init` container runs on every startup and pushes the latest Convex functions. You do not need to manually deploy functions after an update.

In development mode (`docker-compose.dev.yml`), the `convex-push` service watches for file changes and pushes functions automatically during development.

## Checking the Current Version

The app version is shown at the bottom of the sidebar. To check the running image versions from the terminal:

```bash
docker compose images
```
