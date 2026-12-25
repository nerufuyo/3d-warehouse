<img src=".github/banner.jpg" alt="3D Warehouse, a 3D model index with a Google Sheet as its database, drawn as racks with bays A2 to I3" width="100%">

# 3D Warehouse

Add a row to a spreadsheet and a 3D model shows up on the site. There is no other database and no admin panel. The site stores links only, never the model files.

Made by [mbahArip](https://github.com/mbahArip), who wrote every commit here. Next.js 13, TypeScript and Tailwind CSS.

## The sheet

Six tabs, first row for the column names. Each tab is a part of the site:

| Tab | Columns | Where it ends up |
| --- | --- | --- |
| `Contents` | ID, Name, PageKey, Brand, Format, Download, Image, Date, Uploader | The model cards. Put several formats in one cell, split by commas |
| `Meta.Pages` | Key, Name, Description, Image | The sources you can browse at `/3d`. A model joins one through its PageKey |
| `Meta.Contributors` | Name, Avatar | The About page |
| `Meta.Partners` | Name, Banner, Link | The footer |
| `Meta.WebSettings` | Key, Value | `siteName`, `siteDescription`, `titleTemplate`, `isMaintenance`, `globalPassword` |
| `Inquiry` | Name, Email, Subject, Message | Filled by the contact form, a few messages per visitor every 12 hours |

A row in `Contents` with an empty cell, or with a PageKey that isn't in `Meta.Pages`, is skipped.

## Walking through it

Home has a search box and the four newest models. From there you search everything or browse one source, page by page. Download sends you through a redirect page that waits 5 seconds. With `isMaintenance` on, visitors get a maintenance screen and contributors get in with the shared password.

## Opening your own

1. Make a Google service account and share the spreadsheet with its email
2. Put these in `.env.local`: `GOOGLE_SHEET_ID`, `GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_PRIVATE_KEY`
3. Optional: `NEXT_PUBLIC_VERCEL_URL` for Open Graph links, `NEXT_PUBLIC_GA_TRACKING_ID` for Analytics in production
4. `yarn`, then `yarn dev`

## Reading it from code

```
GET  /api/data/latest
GET  /api/data/search?keyword=&page=
GET  /api/data/[key]?keyword=&page=
GET  /api/pages  /api/partners  /api/contributors  /api/maintenance
POST /api/inquiry  /api/verify
```

Files in the index are for informational, non-commercial use only.
