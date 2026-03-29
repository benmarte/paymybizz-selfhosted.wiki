## Installing the App

PayMyBizz is a Progressive Web App (PWA) that you can install directly from your browser. Once installed, it runs in its own window, appears in your taskbar or home screen, and supports offline use.

### Chrome / Edge (Desktop)

1. Open PayMyBizz in Chrome or Edge.
2. Look for the **install icon** in the address bar (a monitor with a down arrow).
3. Click it and select **Install**.
4. PayMyBizz opens in its own app window and is added to your taskbar or dock.

### Safari (iOS)

1. Open PayMyBizz in Safari on your iPhone or iPad.
2. Tap the **Share** button (square with an upward arrow).
3. Scroll down and tap **Add to Home Screen**.
4. Tap **Add** to confirm.
5. PayMyBizz appears as an icon on your home screen.

### Chrome (Android)

1. Open PayMyBizz in Chrome on your Android device.
2. A banner may appear at the bottom prompting you to install. Tap **Install**.
3. If no banner appears, tap the **three-dot menu** in the top-right corner and select **Install app** or **Add to Home Screen**.
4. PayMyBizz appears as an icon in your app drawer and home screen.

## Offline Capabilities

When you lose your internet connection, PayMyBizz continues to work. You can perform full CRUD (create, read, update, delete) operations on your data while offline:

- **Clients** — View, add, edit, and delete clients.
- **Invoices** — Browse invoices, create new ones, and update statuses.
- **Time Entries** — Start timers, add manual entries, and edit existing ones.
- **Expenses** — Log new expenses and update records.

Data is cached locally in **IndexedDB**, so your most recent records are always available even without a connection.

**Note:** Some features require an active connection, such as sending invoice emails, processing Stripe payments, and syncing with Google Calendar.

## Sync Queue

When you make changes while offline, PayMyBizz queues all mutations (creates, updates, deletes) and syncs them automatically when your connection is restored.

- An **offline banner** appears at the top of the screen when you are disconnected.
- The banner shows the number of pending changes waiting to sync.
- When connectivity returns, queued changes are sent to the server in order.
- The banner disappears once all changes are synced.

You do not need to take any action — the sync happens automatically in the background.

## Storage and Limits

PayMyBizz stores offline data using your browser's storage APIs:

- Storage is managed by the browser and typically allows **50 MB or more** of cached data.
- The service worker caches app assets (HTML, CSS, JavaScript) for instant loading.
- IndexedDB stores your business data (clients, invoices, time entries, expenses) for offline access.
- Browsers may reclaim storage under extreme disk pressure, but this is rare in normal use.

## Troubleshooting

### App is not loading or showing stale data

1. Close the PayMyBizz app window completely.
2. Reopen it from your home screen or taskbar.
3. If the issue persists, clear the app cache:
   - **Chrome:** Settings > Privacy > Clear browsing data > Cached images and files.
   - **Safari iOS:** Settings > Safari > Clear History and Website Data.

### Changes are not syncing

1. Verify your internet connection is active.
2. Check the offline banner — if it shows pending changes, wait for the sync to complete.
3. If sync appears stuck, close and reopen the app.

### Reinstalling the app

1. Uninstall the existing PWA from your device.
2. Open PayMyBizz in your browser.
3. Follow the installation steps above to reinstall.

### Service worker issues

If the app behaves unexpectedly after an update:

1. Open your browser's developer tools (**F12** or **Cmd+Option+I**).
2. Go to the **Application** tab.
3. Under **Service Workers**, click **Unregister**.
4. Refresh the page. The service worker will re-register automatically.
