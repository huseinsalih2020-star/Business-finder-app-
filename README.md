# Local Business Finder (v13)

Find local businesses, keep track of them as leads, and follow up by WhatsApp, phone or visit. The whole app is one file: `index.html`.

## Contents

- [Start](#start)
- [Find businesses](#find-businesses)
- [Work with leads](#work-with-leads)
- [WhatsApp](#whatsapp)
- [Daily work](#daily-work)
- [Export, backup and data](#export-backup-and-data)
- [Troubleshooting](#troubleshooting)
- [Credits and responsible use](#credits-and-responsible-use)

## Start

You need a modern browser and an internet connection. There is nothing to install.

**Quick way:** open `index.html` in your browser.

**Recommended (needed if the map says "Access blocked"):** with Python installed, open a terminal in the app's folder and run:

```
python -m http.server
```

Then open `http://localhost:8000`.

You can also upload `index.html` to any static web host.

## Find businesses

1. Choose **where**:
   - **By city name**, for example `Cairo, Egypt`
   - **Near me** (asks for location permission)
   - A preset: Shibin El Qanater / Kafr Shebeen, New Cairo, or Greater Cairo
   - **Current map view** (open the Map first)
2. Choose a **business type**. For other types use **Custom OSM filter**, for example `shop=pet` or `amenity=spa|cafe`.
3. Optionally add 10 km or 25 km around the area.
4. Click **Search**.

One search returns up to 5,000 results.

**Add one business:** type its name and click **Find & add**.

**Add by hand:** click **+ Add lead**. Tick **Pin at my current location** if you are standing there.

**Add Overture data (optional):** after a search the app shows a Windows command. It needs [uv](https://docs.astral.sh/uv/) installed. Run it, then load the downloaded `places.geojson` with **Add Overture GeoJSON**.

Duplicates are merged: same name or Facebook page within 150 m, or same phone within 50 m.

## Work with leads

**Statuses:** New, Contacted, Interested, Not interested, Do not contact.

**Open** a lead to:

- WhatsApp, call, get directions, or look it up on Google and Google Maps
- Edit its name, phone, email, website or address (edits stay after new searches)
- Set status, follow-up date, tags and notes
- Log a call and see the activity history

**Filters:** All leads, Hot (score 70+ with phone), Needs website, Follow-up due, In pipeline, My saved leads. You can also search by text, category, status and score.

**My saved leads** shows every lead you have worked on, from all searches.

**Score (0 to 100):**

| Has | Points |
|---|---|
| Phone | 35 |
| Email | 20 |
| Website | 15 |
| Facebook or Instagram | 10 |
| Opening hours | 10 |
| Address | 10 |

**Bulk actions:** tick rows to set a status, add a tag, or copy phones and emails.

**Map:** use Table, Map or Split. Click the map to show only leads around that point (5 km, or 10/25 km if you chose that area size). **Clear map pin** removes the filter.

## WhatsApp

The app **does not send messages by itself**. It opens WhatsApp with your text ready, and you press send. The lead is logged as contacted when WhatsApp opens.

1. Write your message in Template 1, 2 or 3. You can use `{name}`, `{category}` and `{address}`.
2. Check the **country code** (Egypt is `20`). It is filled in automatically after most searches.
3. Click **WhatsApp** on a lead, or **Start WA queue** to go through leads one by one.

**Limits:** 40 openings a day by default (you can change it), with 4 seconds between them.

**The queue skips:** "Do not contact" leads, repeated numbers, and landlines in Egypt, Saudi Arabia and the UAE. If you have not ticked any rows, it also skips "Not interested" leads and those messaged today.

## Daily work

**Today** shows due and overdue follow-ups, with WhatsApp, Call, Done and +3 days. It also counts your activity for today and the last 7 days.

**Add follow-ups to calendar** downloads an `.ics` file. Open it to add the reminders (9:00 on each date).

**Plan visit route:**

1. Tick the leads you want to visit.
2. Click **Plan visit route**. Stops are ordered nearest first by straight-line distance (up to 40).
3. Open each Google Maps link (4 stops each).
4. Click **Mark visited** as you go.

**Campaigns** save a set of results to reopen later (up to 12).

**Pipeline** shows how many leads are in each status.

## Export, backup and data

| Button | What you get |
|---|---|
| Excel / CSV | Spreadsheet of leads |
| vCard | Contacts to import into your phone |
| Backup JSON | Your leads, statuses, notes, edits, templates and campaigns |
| Restore JSON | Loads a backup |

Excel, CSV and vCard export the ticked rows. If none are ticked, they export the filtered list.

**Where your data lives:** only in this browser. There is no account and no app server. Searches and locations are sent to the map services listed below.

**Back up often.** Clearing browser data deletes your leads. To move to another device or a new copy of the app, use **Backup JSON**, then **Restore JSON**.

**Clear saved leads** deletes statuses, follow-ups, tags, notes, history and edits. It cannot be undone without a backup.

## Troubleshooting

| Problem | What to do |
|---|---|
| Map shows "Access blocked" | Run the app with `python -m http.server` (see [Start](#start)) |
| Search fails or times out | Choose a smaller area, or another Overpass server |
| City not found | Add the country name |
| No WhatsApp link | Check the country code and the phone number |
| "Location not available" | Allow location access for the page |
| Excel button does not work | Check your connection, or use CSV |
| Code text appears on the page | You are probably opening an old copy. The title badge should say v13 |

## Credits and responsible use

**Services used:** Overpass API (business data), Photon and Nominatim (place search), OpenStreetMap (map tiles), Leaflet (map), SheetJS (Excel).

**Data:** © OpenStreetMap contributors (ODbL). Imported places © Overture Maps Foundation. Keep these credits if you share the data.

**Be respectful:** follow local marketing and privacy laws and WhatsApp's rules, mark anyone who says no as **Do not contact**, and avoid bulk unsolicited messages, which can get your number restricted.
