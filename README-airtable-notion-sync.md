# Airtable to Notion Fellowship 2026 Sync

This workflow syncs a fixed list of Fellowship 2026 Airtable records into a Notion profile data source for Close The Gap. It is intentionally dry-run by default.

## 1. Create an Airtable personal access token

1. Open Airtable developer settings: https://airtable.com/create/tokens
2. Create a personal access token.
3. Add scopes for reading records, for example `data.records:read`.
4. Grant access to the Airtable base you are syncing.
5. Put the token in `.env` as `AIRTABLE_TOKEN`.

## 2. Create and share a Notion integration

1. Create an internal integration at https://www.notion.so/profile/integrations.
2. Copy the integration secret into `.env` as `NOTION_TOKEN`.
3. Open the Notion profile database that contains the Meet the Mentor/Fellow pages.
4. Use the database page's sharing or connections menu to add the integration.
5. Ensure the integration has read and write access.

## 3. Find the Notion data source ID

Notion API version `2025-09-03` uses data sources under databases. In Notion, open the database settings menu, choose **Manage data sources**, open the data source menu, and copy the data source ID.

Put that value in `.env` as `NOTION_DATA_SOURCE_ID`.

Helpful Notion references:

- Data sources: https://developers.notion.com/reference/data-source
- Query a data source: https://developers.notion.com/reference/query-a-data-source
- Creating pages from templates: https://developers.notion.com/guides/data-apis/creating-pages-from-templates

## 4. Fill `.env`

Copy the example file and fill in the secrets:

```bash
cp .env.example .env
```

Required values:

```bash
AIRTABLE_TOKEN=pat...
AIRTABLE_BASE_ID=appmru5GlWq5kQoRH
AIRTABLE_TABLE_ID=tblxSkU7U9K3j49nl
AIRTABLE_VIEW_ID=viwcxFdGZGxrtH1NG
EMAILS_TO_SYNC_FILE=emails_to_sync.txt

NOTION_TOKEN=secret_...
NOTION_DATA_SOURCE_ID=...
NOTION_VERSION=2025-09-03
```

The checked-in `.env.example` is configured for the Fellowship 2026 Fellow Airtable view. For the Fellowship 2026 Mentor view, use:

```bash
AIRTABLE_BASE_ID=appfJxAIU2Yr9ssmY
AIRTABLE_TABLE_ID=tblqanp9tfip8GdSC
AIRTABLE_VIEW_ID=viwieLdlQ7ZSPNTlf
AIRTABLE_EMAIL_FIELD=Email
DEFAULT_2026_TAG=2026 Mentor
INFER_TAG_FROM_AIRTABLE_ROLE=true
```

Target emails should not be committed. Use one of these options:

```bash
EMAILS_TO_SYNC=person.one@example.com,person.two@example.com
```

or:

```bash
cp emails_to_sync.example.txt emails_to_sync.txt
```

Then edit `emails_to_sync.txt`. That file is ignored by git.

Leave `DRY_RUN=true` until the preview table looks correct.

For the current CTG profile database, the tag field is `Group`, not `Tags`, and the photo field is `Photo`. The checked-in `.env.example` is mapped to the current Airtable/Notion field names, including LinkedIn, headshot attachments, Bio, Skills, Company, Education, and the long summer-location field.

`NOTION_LOCATION_PROP=Location` writes the gallery card location chip. The notebook normalizes comma-style Airtable values before writing to this select, for example `Austin, Texas` becomes `Austin - TX`. The exact Airtable location is also written to the rich-text summer-location property.

The notebook imports Airtable headshot URLs into Notion-hosted files when `IMPORT_EXTERNAL_PHOTOS_TO_NOTION=true`. This matters for the CTG gallery preview because older mentor cards use Notion-hosted `Photo` files; plain external Airtable URLs can leave the gallery card image blank.

## 5. Run the notebook locally

Install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/airtable_to_notion_fellowship_2026_sync.ipynb
```

Run the notebook from top to bottom. It will fetch the selected Airtable records, query Notion pages, build an email index, and show a preview before the sync cell.

## 6. Dry-run mode

Dry-run mode is enabled by default:

```bash
DRY_RUN=true
```

In dry-run mode, the notebook still reads Airtable and Notion and builds the exact planned properties, but it does not create or update Notion pages.

## 7. Run real writes

After reviewing the preview table, switch to real writes explicitly:

```bash
DRY_RUN=false
```

Restart the notebook kernel or rerun the configuration cell so the new value is loaded, then rerun the sync step.

## 8. If Airtable records are missing

Check these first:

- The personal access token has access to base `appfJxAIU2Yr9ssmY`.
- `AIRTABLE_BASE_ID`, `AIRTABLE_TABLE_ID`, and `AIRTABLE_VIEW_ID` match the source Airtable URL.
- `AIRTABLE_EMAIL_FIELD` exactly matches the Airtable field name.
- The record email matches one of the notebook emails after lowercasing and trimming spaces.
- The selected Airtable view does not filter the record out.

The notebook uses Airtable `filterByFormula` with `LOWER({configured email field}) = 'person@example.com'` clauses, chunked if needed.

## 9. If Notion pages are not found by email

Check these first:

- The integration is shared with the profile database.
- `NOTION_DATA_SOURCE_ID` is the data source ID, not the old database ID.
- `NOTION_EMAIL_PROP` exactly matches the Notion property name.
- The Email property is one of `email`, `rich_text`, or `title`.
- Emails in Notion do not include extra labels or multiple addresses in one field.
- The notebook's duplicate warning table does not show multiple pages for the same normalized email.

The notebook builds a local lowercase email index from queried Notion pages before deciding whether to create or update.

## 10. Use a Notion template for the Alejandro profile style

To match an existing Alejandro-style profile layout, create or identify a Notion data source template with that page structure. Copy the template page ID from its URL or use Notion's data source template list endpoint, then set:

```bash
NOTION_TEMPLATE_ID=your-template-page-id
```

When `NOTION_TEMPLATE_ID` is set, new pages are created with `template[type]=template_id` and the configured properties. The notebook does not send custom blocks in the same create request because Notion template creation does not allow `children` together with a template. Existing pages are updated in place and are not overwritten with the template.

## 11. GitHub publishing checklist

Before pushing this workflow to GitHub:

- Confirm `.env` is not tracked.
- Confirm `emails_to_sync.txt` is not tracked.
- Confirm the notebook has no saved cell outputs.
- Confirm no participant emails are hardcoded in the notebook.
- Keep `.env.example` filled with field names and IDs only, never tokens.
