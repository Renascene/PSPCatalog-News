# PSPCatalog-News

Public news feed for the **Notification Center** in **RENASCENE Legacy: PSP**.

The application reads [`news.json`](news.json) from the `main` branch once at startup. No token or authentication is required; the repository must remain public.

## Format

```json
{
  "version": 1,
  "items": [
    {
      "id": "2026-12-30-first-news",
      "date": "2026-12-30",
      "title": "News title",
      "body": "News text.\n\nSecond paragraph."
    }
  ]
}
```

| Field | Purpose |
|---|---|
| `version` | Format version; currently `1`. |
| `items` | Array of news items. |
| `items[].id` | Unique, stable identifier. The app uses it to remember which items have been read. |
| `items[].date` | Date in `YYYY-MM-DD` format. Older dates are shown first. |
| `items[].title` | Title. Required. |
| `items[].body` | News text. Separate paragraphs with `\n\n`. |

## How to add a news item

1. Add a new object to the end of the `items` array with a **new, unique `id`**.
2. Set the date in `YYYY-MM-DD` format.
3. Commit the change to the `main` branch.

The application sorts items by date in ascending order (oldest first). Array order is used only to break ties for items with the same date.

> Changing the text of an existing item while keeping the same `id` will not make it count as new. Always use a new `id` for a new notification.

## Display and read state

The news window shows one item at a time. When it is opened, the oldest unread item is shown first. If all items are read, the latest item is shown.

The counter follows the same chronological order: the oldest item is `1 of N` and the latest is `N of N`. `Previous` moves to an older item and `Next` moves to a newer item.

The red dot on the bell disappears once all news items have been read. If the network is unavailable, the application shows the last saved copy of the feed.
