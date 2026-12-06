# NYCU E3 Helper

[繁體中文](README.md) · English

Bring NYCU E3 assignments, courses, announcements, messages and materials together in one sidebar.

[Chrome Web Store](https://chromewebstore.google.com/detail/nycu-e3-helper/cmagonljljocpkfojkabhiedjafamoef) · [E3](https://e3p.nycu.edu.tw/) · [Changelog (Chinese)](CHANGELOG.md)

This guide describes the source in this repository. The store release may not include the latest changes.

Coursework includes assignments, exams and reports. Scan course schedules/announcements or read syllabus files, then confirm suggestions before adding. Presentation and submission milestones remain separate. See [report behavior and validation](docs/features/coursework-reports.md).

## Features

- A resizable sidebar with a draggable floating button, with a light theme by default and optional dark or follow-the-system themes.
- Assignment countdowns, submission status and custom assignments.
- Course lists, membership statistics, membership changes and grades.
- Course announcements and system messages, with filters, read status and full previews.
- A daily AI digest of today's announcements and messages, with source links.
- Chinese–English translation with Google Translate and AI summaries with Gemini or OpenAI.
- Material scanning and individual or ZIP downloads.
- Notifications, unread badges and background synchronization.
- Traditional Chinese and English interface languages.

## Installation

Install from the [Chrome Web Store](https://chromewebstore.google.com/detail/nycu-e3-helper/cmagonljljocpkfojkabhiedjafamoef), or load it yourself in Chrome, Edge or Brave:

1. Download `nycu-e3-helper-<version>.zip` from the [latest release](https://github.com/Yoyo1112/portal_e3_helper/releases/latest) and unzip it. The zip contains only the browser extension, without the Safari projects, tests or docs. Alternatively, clone this repository.
2. Open `chrome://extensions/`, `edge://extensions/` or `brave://extensions/`.
3. Enable **Developer mode**, select **Load unpacked**, and choose the folder containing `manifest.json`.
4. Open an E3 webpage and click the floating **E3 Helper** button.

After updating the source, reload the extension and refresh open webpages. Fresh installs automatically load the sidebar on https://e3.nycu.edu.tw/, https://e3p.nycu.edu.tw/ https://timetable.nycu.edu.tw/ and https://portal.nycu.edu.tw/ without changing browser site access settings; other websites and tabs do not load the sidebar unless you opt into the all-websites floating button.

## Getting started and language

1. Sign in to [E3](https://e3p.nycu.edu.tw/).
2. Open the sidebar and click **Sync** to load assignments and courses.
3. Use **Assignments**, **Courses**, **Downloads**, **Announcements**, **Alerts** and **Help** to navigate. The tabs wrap onto additional rows when the sidebar is narrow, keeping every label visible.

The initial interface language follows your browser: Chinese uses Traditional Chinese; other languages use English. To change it, open **More (⋯) → Settings → Interface language**, select **English** or **繁體中文**, and click **Save settings**. Saving a new language refreshes the current page. Refresh other open pages manually.

Your language choice is stored locally. Course names, assignment names and original announcement/message content keep their source text. New AI summaries and daily digests use the selected interface language. Previously saved notifications and release notes may retain the language in which they were created.

Appearance is light by default. To change it, open **More (⋯) → Settings → Appearance → Theme**, choose **Dark** or **Follow system**, and click **Save settings**; the change applies immediately, including on the notification settings page. Announcement and message previews stay on a light background in the dark theme so their original colors remain readable.

## Daily use

### Assignments

Click a card to open its assignment page. Use **Mark as submitted** to change the status, or **Submitted** to mark it as pending again. Use **Add assignment**, **Edit** and **Delete** to manage custom assignments.

Deadlines use your local time zone. Countdowns are red below one hour, amber below 24 hours, use the normal color otherwise, and turn gray after the deadline. Submitted assignments disappear after their deadline. Deleted E3 assignments can reappear after syncing.

### Announcements and messages

Open **Announcements** to load data, or click **Reload**. Filter by type and read status. A red dot indicates an unread item. **View content** opens a preview with read-status controls and **Open full page**.

Use **Chinese → English**, **English → Chinese**, **AI summary** or **Show original** in the preview. Translation uses Google Translate and requires no AI API key.

### Today's digest

Load announcements and messages, then click **Generate digest** at the top of the Announcements tab. Enable AI summaries and select Gemini or OpenAI and save its API key and model in Settings first.

The digest uses today's local date and up to 40 recent items, regardless of filters. It summarizes titles, courses, senders and timestamps, rather than reading each item's full body. Open the source links for full instructions and deadlines. Retry if generation fails.

### Courses and downloads

Sync courses, select a course in **Courses**, and open **Statistics** or **Grades**. Loading data requires an active E3 login.

In **Downloads**, use **Scan this page** on an E3 page, or **Select courses** to scan selected courses. Select the files, then choose **Download separately** or **Download ZIP**. Documents, videos and archives are supported. For large files, use smaller batches or download from the source page.

### Notifications and synchronization

**Alerts** collects assignment, grading, announcement, membership and version notifications. Assignments due within 24 hours also contribute to reminders.

Background sync runs every 60 minutes for assignments, courses and membership checks, and every 30 minutes for announcements and messages. The open sidebar also checks for stale assignment/course data. Manual **Sync** updates assignments and courses; use **Reload** in Announcements for announcements and messages.

The helper displays its sidebar on the two E3 hosts, timetable and portal by default. E3 data collection stays on E3. Scheduled announcement and message synchronization only uses existing E3 tabs and skips when none are open. Manual loading may briefly create an inactive E3 tab and close it afterward. Scanning the current page requires opening the relevant E3 page.

## AI settings and privacy

New to API keys? Follow the [API key setup tutorial](docs/features/ai-api-setup.md#english) for Gemini's free tier and OpenAI's optional input/output sharing incentive, including eligibility, costs and privacy.

Open **More → Settings**, enable AI summaries, choose Gemini or OpenAI, enter its API key, choose a model and click **Save settings**. **Test connection** checks the connection. Account access, pricing and quotas depend on your provider account.

Course data, read status, settings and API keys are stored locally in your browser. Translation sends content to Google Translate. Individual summaries send the item body to the selected Gemini or OpenAI provider; daily digests send today's titles, courses, senders and timestamps to that provider. OpenAI summary requests use the Responses API with `store: false`. The extension uses your existing E3 login and does not ask for your E3 password.

Gemini models are discovered at runtime, filtered for content-generation support and cached locally. If discovery fails, use the last-known list or enter a model ID manually. Switching providers retains both sets of saved keys and models.

## Troubleshooting

- **Sync or loading fails:** sign in to E3 again, check your connection and retry.
- **AI summary fails:** check that summaries are enabled and your API key is saved; test the connection in Settings.
- **Translation fails:** check your connection and retry. Translation does not require an AI key.
- **The interface is outdated after an update:** reload the extension, then refresh open webpages.
- **ZIP download fails:** retry with fewer files or use individual downloads.
- **Need to report a problem:** use **More → View logs** or **More → Report an issue**. Review logs for personal information before sharing.

## Development

`content.js` implements the sidebar and E3 interaction. `background.js` handles downloads, background synchronization and API calls. `i18n.js` contains the shared interface catalog, language preference and static-template translation. `_locales/` supplies localized extension descriptions.

Translations apply to source-authored text before dynamic values are interpolated, preserving course names, URLs and original content. Keep E3 scraping selectors and parsing rules separate from translated UI text.

Run the localization checks with:

```bash
node --test tests/i18n.test.cjs
node --check i18n.js
node --check content.js
node --check background.js
```

Build the Chrome Web Store package with:

```bash
python3 scripts/package-extension.py
```

Every push to `main` now validates and rebuilds the ZIP in GitHub Actions. Pushing a `v*` version tag attaches the package to its GitHub release.

This writes `dist/nycu-e3-helper-<version>.zip` containing only the extension itself (`manifest.json`, the scripts, the notification settings page, `_locales/` and the icon), without docs, tests, scripts or the Safari projects. It stops and names the file if the manifest, the service worker or the settings page references something that is not packaged. The file list is shared with `scripts/sync-safari.py`.

To publish a version, update the version in `manifest.json` and `CHANGELOG.md`, merge to `main`, build the package, then attach it to a GitHub release so users can download it directly:

```bash
gh release create v<version> dist/nycu-e3-helper-<version>.zip --target main --title "v<version>"
```

Optional browser smoke test (requires Playwright and a browser):

```bash
node tests/ui-smoke.cjs
```

Set `CHROME_PATH` to use an existing Chrome executable, or `PLAYWRIGHT_PATH` to use a Playwright installation outside this project. The smoke test uses local fixtures and does not contact E3 or an AI service.

## Notifications and reminders

Open **More → Settings → Configure notifications and reminders**, or open the extension options. Toggle desktop notifications, select immediate or daily delivery, and choose deadline reminders from dropdown menus. Presets range from 30 minutes to one week; add multiple reminders or remove all to disable deadline alerts. The default is one day and one hour. Submitted, deleted, changed and expired deadlines are skipped.

Changes require **Save settings**. A summary and save status appear below the form. **Test notification** checks desktop delivery. Safari uses its native macOS bridge for desktop notifications and requests system authorization when saving enabled settings or testing. Browsers without either notification service keep sidebar alerts available.

The first announcement/message snapshot is a baseline. Daily mode delivers pending events separately at the next selected local time, skipping expired deadline reminders. Processing runs every minute while the browser is open; sleep may delay notifications. New events depend on E3 sync and login. Settings are stored locally. The queue holds up to 200 events and retains the last 2,000 processed IDs for deduplication.

### Floating button on all websites (Chrome 96+)

Off by default. Go to More → Settings → Open website display settings, then enable “Show the floating button on all websites” on the extension options page. This switch saves immediately and requests optional HTTP/HTTPS site access when first enabled. Declining access leaves it off. Google and other ordinary websites can then show the sidebar with cached assignments and due-date countdowns, without automatically opening E3. Updating assignments still requires E3 login and sync. Other sites receive only a CSS-isolated 46px launcher. Clicking creates an extension-origin iframe; coursework and API keys stay outside the host page DOM. Turning the option off destroys the launcher and private frame, stops future injection, and revokes broad optional host access; the default campus sites remain available. Chrome internal pages and the Chrome Web Store are restricted.


### Calendar export (3.0.2)
Use Add to Google Calendar or Download .ics on saved coursework and exam/report suggestions. Save the Google Calendar draft manually, or import the ICS file into Apple Calendar or Outlook. Changes do not sync automatically. Originally implemented upstream by NYCU-Chung. See [calendar export](docs/features/calendar-export.md).
