# Ready to go
An animated, mobile-friendly packing checklist. No family names, dates, sheet IDs, account details, or private task data are included. Preview mode is browser-local and never syncs.

## Publish the static interface
Put these files in a new GitHub repository and enable Pages from the main branch root. Serve via HTTPS. Do not copy private checklist contents into the repository.

## Enable the shared checklist
In a Google Cloud project, enable Sheets API and Google Picker API. Configure a web OAuth client with the Pages origin (origin only, not the repository path), configure the consent screen and add the two Google accounts as test users if in Testing. Request only drive.file. Create a browser API key restricted to the Pages site and the Picker API. Write the OAuth client ID, project number, and browser-restricted Picker API key into config.json. Never include an OAuth client secret. Both editors use Connect Google Sheet and grant access to the already-shared Sheet through Picker. The file stays restricted by Drive permissions.

The Sheet must have a Checklist tab with headers Done, Item, Section, Quantity or notes in B8:E8 and data starting at B9. Edits write individual fields; adding appends rows. Use Refresh after edits on another device. Don't rearrange rows in Sheets while actively editing in the browser. OAuth tokens are held in memory only. Do not use any of the demo entries for live data, and do not send a Pages link as the shared checklist until sign-in, readback, and write-through have been tested for both editors.