SiteTopo Field – web app files (SiteTopo 3D v3.21, 24 Dec 2026)
===============================================================

These files are the SiteTopo 3D program set up as a web app for the phone. Put them on GitHub Pages
(or any static web host) and open the link on the phone: it installs to the home screen, works with no
signal, and updates itself when you upload a newer copy. Only the program goes on the web – your site
records, photos and client details stay on the device until you upload or save a package.

Files (all of them go in the top level of the repository, keeping the icons folder):
  index.html            the program (opens in the Field screen on a phone, the full program on a computer)
  sw.js                 the offline helper (service worker) – keeps the app and saved maps on the phone
  manifest.webmanifest  name and icons for the home-screen app
  icons\                app icons
  README.txt            this file (instructions only – the app never reads it)

First upload (GitHub, in the browser)
  1. github.com › + (top right) › New repository › name: sitetopo-field › Public › Create repository.
  2. On the new repository page click "uploading an existing file" (or Add file › Upload files).
  3. Open this folder in File Explorer, select everything inside it (Ctrl+A – the files and the icons
     folder, not the folder itself) and drag them onto the GitHub page. Click "Commit changes".
  4. Settings › Pages › Build and deployment › Source: "Deploy from a branch", Branch: main, folder: / (root) › Save.
  5. After a minute or two the address shows at the top of the Pages screen:
       https://casa-vino.github.io/sitetopo-field/

Updating later (new version from Claude)
  - Repository › Add file › Upload files › drag in index.html and sw.js (and README.txt when it has changed)
    › Commit changes. Same names – they replace the old ones. manifest.webmanifest and icons rarely change.
  - Always upload index.html and sw.js together: sw.js carries the version the phone checks for.
  - Wait a minute or two, then open SiteTopo on the phone with signal: it offers "Update now"
    (or ⚙ › This device › Check for update). Records are kept.
  - Check: the build code at the foot of the Field screen changes with every release (v3.21 is 2026-12-24-b8d5eb);
    on the laptop the version shows at the foot of the left-hand panel ("SiteTopo 3D v3.21").

On the phone (Android, Chrome)
  - Open the address above, then ⋮ › "Add to Home screen" › Install. Open "SiteTopo" from the home screen.
  - The Z13 (Windows) is the laptop: it always opens the full program, and its Field button opens the Field screen.
    An Android tablet in Chrome's "Desktop site" mode would open the full program too – untick Desktop site, or open
    https://casa-vino.github.io/sitetopo-field/?mode=field
  - Two copies of SiteTopo on the Z13 keep separate settings and sites: SiteTopo3D.html opened from the X-Safe Folder,
    and the web address in the browser. Use the same one every time (SiteTopo3D.html), or the Drive settings and sites
    you expect will seem to have gone.
  - Allow location when asked, with "precise" location: Settings › Apps › Chrome › Permissions › Location ›
    "Use precise location" on (otherwise the app only gets about ±2 km). Outdoors expect about ±3–5 m.
  - ⚙ › This device › "Protect storage" so Android never clears the records. Do this on every device.
  - Before a site with poor signal: open the site while you have signal and tap "Save map for offline".
  - External GPS receiver: set its app as the phone's location source ("mock location" in Developer
    options); the accuracy chip at the top then shows the receiver's accuracy.

Getting the records to the laptop – Google Drive upload
  How it works: one Google script (yours, in script.google.com) receives uploads into the Drive folder SiteTopo3D.
  Its address – the "Web app URL", ending in /exec – is saved in the browser on EACH device, not in your Google
  account. So every phone is connected once, and again if its browser storage is cleared or a different
  browser is used (Chrome and Samsung Internet keep separate records).

  Where to find the script address (the Web app URL):
    - Laptop: SiteTopo 3D › Field › ⚙ › "Google Drive upload" – the Web app URL box.
    - script.google.com (the Google account that holds SiteTopo3D) › "SiteTopo Field upload" › Deploy ›
      Manage deployments › copy the Web app URL. Use Manage deployments, NOT New deployment – a new deployment
      makes a new address.

  Connect a phone (about 2 minutes):
    1. Laptop: Field › ⚙ › "Google Drive upload". Check the Web app URL box holds the address (paste it if empty).
    2. Click "Save & test": it says "The script answers – scan the code with the phone" and shows a QR code.
       If nothing happens, the box is empty – paste the address first.
    3. On the phone that holds the sites, open the CAMERA app and point it at the QR code (don't take a
       photo). Tap the link that pops up and open it in Chrome – the browser the sites were logged in.
    4. SiteTopo opens on the Field screen and connects itself: "Google Drive upload works".
    5. On that device: ⚙ › This device › "Protect storage".
    6. Check any time: ⚙ › "Google Drive upload" › Test.
    No laptop to hand: on the device, ⚙ › "Google Drive upload", paste the address › Save.

  First set-up ever (done once; only redo if the script project is gone):
    1. Laptop: script.google.com › New project. Delete what is there, paste the script ("Copy the script" on the
       Google Drive upload screen), name it "SiteTopo Field upload" › Save.
    2. Deploy › New deployment › type: Web app › Execute as: Me › Who has access: Anyone › Deploy.
    3. Authorise access (Google warns the app is unverified because you wrote it: Advanced › Go to SiteTopo Field
       upload › Allow), then copy the Web app URL and connect each device as above.
    4. Install Google Drive for desktop on the laptop; then Field › "Link the uploads folder…" → the Drive folder
       SiteTopo3D (uploads go there, one folder per site).
  Treat the script address like a password: anyone who has it can add files to SiteTopo3D. The jobs in
  SiteTopo3D › _To phone and _Laptop can only be read, or written, with the pickup key; nothing else in your Drive is
  touched or can be read through it.

  The phone and the laptop by themselves (v3.21, script version 3):
    - Laptop: every open job (an S number, not closed, changed in the last 60 days) is kept in Google Drive ›
      SiteTopo3D › _Laptop as its record (no photos) and sent again whenever it changes – when Field home opens,
      straight after New job, and every few minutes while SiteTopo is open. A job that closes moves to _Laptop › Old.
    - Phone: when SiteTopo opens on Field home with signal, new and changed jobs come in by themselves. The From the
      laptop card says what came in. Anything changed here and on the laptop, or removed on one side, waits there for
      Review (the usual list of differences).
    - Laptop: when Field home opens, new and updated uploads from the phone come in by themselves, merged with the
      corrections made on the laptop, and are filed in the job's 03 Field. Anything to decide waits for Review.
    - Never by themselves: a value changed on both devices, or a hole, DCP, sample or photo removed on one of them.
      Review shows the list of differences, as before. The laptop's report, lab results, desk check and Close the job
      always come from the laptop. Each merge first keeps the previous copy under Earlier versions.
    - Each phone or tablet uploads into its own folder – SiteTopo3D › S098 4 Two Way (Phone 7KQ) – so two devices on
      one job never replace each other's files; the laptop merges each in turn. The phone's ⚙ › Google Drive upload
      shows its name. (Sites uploaded before v3.21 keep their folder.)
    - A job that came from the laptop is not one more site to upload: Upload all counts it once it is changed on the
      phone.
    - The switches: laptop Field › ⚙ › Google Drive upload (Keep the open jobs on the phone; Bring in the phone's
      uploads by themselves); phone ⚙ › Google Drive upload (Take the laptop's open jobs by themselves).
    - Photos still travel only from the phone to the laptop. To send a job with its photos, use Send to phone (below).

  Jobs from the laptop to the phone by hand (v3.20) – Send to phone:
    - Laptop: Jobs (board) › the job's "Send to phone", or the site › "Send to phone" (next to Save package). The job
      goes into Google Drive › SiteTopo3D › _To phone.
    - Phone, with signal: Field home › "From the laptop" › Take it. The job opens on the phone; in Drive the file
      moves to _To phone › Taken (nothing is deleted). "Check again" looks for jobs sent since.
    - After the visit, upload from the phone as usual. The laptop merges the upload into its copy and keeps the
      corrections made on the laptop since the job was sent.
    - Taking a job needs the pickup key. It is written into the script and carried to the phone by the laptop's QR
      code; a phone connected before v3.20 says "scan the code on the laptop once more".

  Updating a script set up before v3.21 (once; the address stays the same):
    1. Laptop: Field › ⚙ › "Google Drive upload (phone ⇄ laptop)" › Copy the script.
    2. script.google.com › "SiteTopo Field upload" › select all the old code, paste over it › Save.
    3. Deploy › Manage deployments › ✎ (Edit) › Version: New version › Deploy. (Not New deployment – that makes a new
       address.)
    4. Laptop: Save & test – it should say "Script version 3". Then scan the QR code with the phone (and the tablet)
       again: it gives the phone the pickup key.
    Until then uploads from the phone work as before; nothing goes to the phone by itself.

  Uploading:
    - Phone: a site › "Upload to Google Drive", or "Upload all" on the site list. Each site goes record first
      (logs, DCP counts, positions – on Drive within seconds), then the photos (about 5 seconds each on 4G). Keep
      SiteTopo open until the bar finishes – the screen stays on. If you close it, the rest goes later by itself, and
      at the latest when you next open the app with signal. With no signal the files wait on the device.
    - Laptop: Field › "Uploads from the phone" lists new and updated sites, and sites still arriving › Import.
      Photos that arrive after the import show as "more photos arrived" › Add photos. Then "Show in SiteTopo 3D"
      or "Save to job folder…" (never overwrites a file – a second copy gets "(2)").
    - Without Google Drive: site › "Save package (.zip)" (to Downloads), copy it to the laptop and drop it on
      SiteTopo 3D.

  If the upload stops working:
    - Device lost its connection (no Drive button, or uploads fail): reconnect it from the laptop's QR code (above).
      If the sites still show on the device, the records are safe.
    - Z13: the Web app URL box on Field › ⚙ › "Google Drive upload" is empty: you are probably in the other copy of
      SiteTopo (the web address instead of SiteTopo3D.html, or the reverse). Open the usual copy; or paste the address
      from script.google.com › Manage deployments. Don't make a new script.
    - "Save & test" does nothing: the Web app URL box is empty.
    - The QR link opens SiteTopo but the sites are missing: it opened in a different browser – open the link in Chrome.
    - "The address did not answer like the SiteTopo upload script": wrong address or Google account, or the deployment
      was removed – copy the Web app URL again from Manage deployments.
    - Laptop "Uploads from the phone" says Chrome did not answer about the folder: Link the folder again, or Unlink ›
      Try again.

New in v3.21 – the phone and the laptop by themselves (24 Dec 2026)
  - The laptop keeps its open jobs on the phone, and brings the phone's uploads in by itself (above). The upload script
    needs the one-time update to version 3, and each phone a new scan of the laptop's code.
  - What the two sides last had in common is kept on each side, so a merge only asks about a value changed on both,
    or something removed on one. A removal is never carried over by itself any more: a newer copy (an upload, Open a
    site file, Take it) is merged rather than put in place wholesale, and Review always shows the list.
  - Each phone or tablet uploads into a Drive folder of its own (two devices on one job never replace each other's
    files), and the laptop keeps what came from each.

New in v3.20.1 (24 Dec 2026)
  - DCP: "Rods stuck – left in the ground" on the DCP screen. The record keeps it; the DCP tables, the site observations,
    the map file, the hole card, the GIS export, the report's DCP table and the geology commentary draft say so, and the
    job board notes it. Say what was left (cone and rods, cut off at ground level …) in the DCP note.
  - Merging the phone's upload when the laptop has no copy of what the phone started from (a job sent to the phone as a
    .zip, or one from before v2.5): a value only one side has – the Google Drive folder the phone records, a client
    typed on the laptop, a report begun on the laptop – is kept without asking. Only values changed on both sides are
    listed, and the note says why.

New in v3.20 – the job board and Send to phone (23 Dec 2026)
  - Laptop: Field home › Jobs (board) – every job in 01 Jobs with its stages (request, desk check, field, lab,
    report, Form 55, invoice, closed), the one next step, and what does not line up (no record on this computer, two
    records with one number, the folder's lot against the title's, a Form 55 missing from the archive or the
    register, a register row without a Site ID). Read from the job folders, the records, the Form 55 Archive and the
    projects register; looking writes nothing.
  - Send to phone through Google Drive (above). The upload script needs the one-time update to version 2.

New in v3.19.2 – a request that mentions a landslip (or landslide) report ticks "Landslip hazard assessment requested"
  in New job (untick it if it is wrong). The record keeps it, Site details.txt says so, and the pre-visit sheet adds a
  landslip assessment page: the bands and components on and within 200 m of the title, an identify point (MGA), the
  title and easements, what to ask the client for, the field checks, and what the Determination and the Landslip
  Hazard Code ask of the report. The site screen's Pre-visit sheet card has the same tick, for older sites.

New in v3.19.1 – an issued Form 55 is named with its site ID at the end (Form-55_010075_<date>_<suburb>_<address>_S079.docx),
  so the projects register's new Site ID column (AD) fills itself when the Run Check adds the certificate. Laptop only;
  nothing else changes.

New in v3.19 – job folders in X-Safe Folder\01 Jobs (New job makes 01 Client documents … 06 Issued inside;
  older folders are still found by their site ID), the Form 55 Archive in 00 Master registers, files saved straight
  into the job folder, and Close the job (the final-stage check that writes "Job closed.txt"). Samples: each job
  starts at A (the bag reads S079-A); a Drying tray field with the time it went in (Lab › Drying trays); bench
  sheets and photo boards print the name and tray; a cup from another tray is flagged.

New in v3.18.2 – the pre-visit sheet lists the coastal flag once (it appeared twice, in two wordings); no stray
  "null" under "Not measured yet." in Report › Coastal hazards before Measure is run.

New in v3.18.1 – easement types as the LIST holds them (Pole right, H.E.C., electricity and powerline easements
  flagged as power easements); the lot map legend sized to its labels. Checked against the live LIST.

New in v3.18 – desk check: easements, power lines, earlier jobs nearby (15 Dec 2026)
  - New job (Site details.txt) and the pre-visit sheet also look up:
      • LIST easements on and beside the title (type, share of the title, which part) – a wayleave / electricity
        easement is flagged with TasNetworks' rules (no buildings or habitable structures inside a transmission line
        easement; decks, verandas, excavation and fill need written permission – 1300 137 008). The LIST layer is not
        complete: the folio plan and the Schedule of Easements are the record;
      • transmission lines within 200 m (Geoscience Australia national map, positions approximate; flagged within 40 m);
      • TasNetworks high voltage as well as low voltage (v3.17 named only the LV line when there was one); an HV line
        on or within 6 m of the title, an LV line through it, or an underground cable across it is flagged;
      • earlier jobs within 300 m (site library and this device), with date, holes, DCPs and refusal depths.
  - Pre-visit lot map: easements hatched and labelled, transmission lines dashed violet; page 1 stays one A4 page.
  - Desk information only – no footing advice. Transmission lines, and easements without a data-folder copy, need a
    signal.

New in v3.17.1 – Pre-visit sheet (laptop; phone until the first test is logged)
  - Site screen › "Pre-visit sheet" card › "Make the pre-visit sheet" (also offered straight after "New job from the
    email"). Opens in a new tab to print / Save as PDF, and is saved as "S0xx - Pre-visit sheet.html" in the job folder.
  - Page 1: site details, FLAGS in red (title notations, landslide planning map, coastal bands), desk check (MRT geology,
    landslide map, coastal, mapped services with distance and direction, provisional wind class) and the lot context map.
  - Page 2: locality map, MRT geology map, a blank test plan (TH1–3, DCP1–3), on-site checklist and note lines.
  - Page 3 (when the landslide planning map has anything in view): how much of the title each band covers, the bands and
    their components over the orthophoto, and an on-site ground-movement checklist.
  - Desk information only – not part of the report, no footing advice. Services as mapped in the LIST: confirm with BYDA.

New in v3.17 – New job from the client's email (laptop, Chrome/Edge)
  - Home screen › "+ New job from the email…": paste the email (or just the address) and/or drop files – the email
    itself (Gmail › open it › ⋮ › "Download message" gives a .eml with every attachment), LIST title text or folio plan
    PDFs, house plans, pictures.
  - SiteTopo reads the address and lot, the client, the request date and, from a LIST "Result of search", the title,
    council, owners and Schedule 2 notations (landslip proclamation, sewerage/water restrictions, easements, covenants –
    flagged red). Check the details, then Create:
      • site ID: an existing "S0xx <address>" folder in the X-Safe Folder keeps its ID; otherwise the next free ID;
      • job folder "S0xx <address>, <suburb>" with "01 Client documents" and "Initial drafts";
      • the LIST parcel (by title, else by the address point with the same street number);
      • desk check (MRT geology, landslide map, coastal bands, services) and "S0xx - Site details.txt" in the job folder.
  - Needs the X-Safe Folder connected (asked once) and the data folder linked or a signal. On the phone the record is
    made without the folder.

New in v3.16 to v3.16.10 – Form 55 from the report, self-drafting commentary (9 Dec 2026)
  - Form 55 card (Report screen, foundation reports): fills your Form 55 template from the record (client, site, PID,
    title, site class, wind class). "Draft Form 55 (.docx)" any time (DRAFT, unsigned, blanks in red). "Issue Form 55 –
    signed…" saves Form-55_<no>_<date>_<Suburb>_<Address>.docx into X-Safe Folder\Form 55 Archive (never overwrites)
    and a copy in the job folder. Connect the X-Safe Folder once for the next certificate number from the register.
    Five-digit numbers are taken as six (10072 → 010072). Nothing about footings or inspections is added.
  - Geology commentary and classification commentary draft themselves when the Report screen opens, while they are still
    placeholders; unapproved until you approve them, never redrawn once edited or approved.
  - Clause and reason: a suggestion shows in red when blank; "Use the suggested clause and reason" fills it. Check the
    clause numbers against your copy of AS 2870-2011.
  - An isolated single DCP value below 100 kPa no longer makes the suggestion Class P; it is reported as not governing.
  - DCP field notes are tidied in the report captions (spelling, units, capitals); each change is listed as a Warn item.
  - Report layout matches the issued S074 report (new pages, centred determinations, class line in bold red).

New in v3.11 to v3.15 – new report figures (9 Dec 2026)
  - Locality (v3.11): the region with the site pinned and a local-area inset, after Core Site Information.
  - Placeholders print red and bold in the Word draft (v3.11.1).
  - Lot context (v3.12): title, neighbours, house numbers, services with callouts. Report › Figures › "Arrange
    callouts…" to drag the boxes (v3.13).
  - Then and now (v3.13): the recent orthophoto beside the earliest LIST historic aerial decade covering the title.
  - Section with nearby holes (v3.14): A–A′ down the fall of the ground with strip logs from this job and earlier jobs
    within 600 m. Report › Figures › section › "Choose the section line…".
  - 3D context (v3.15, trial): needs the site open in SiteTopo 3D with its surface built; 3D tab › "Use this view in the
    report" keeps a camera.
  - Figures need signal (or the data folder) – without it the draft shows a red [[figure not available]] placeholder.

New in v3.10.7 and v3.10.8 – wind classification suggested (interim: Monier guide)
  - Report › Job inputs › Wind › "Work out the wind class (Monier guide, interim)" fills region, terrain, shielding,
    topography, wind class and Vh,u with the reasons, leaning onerous near boundaries; checked against AS/NZS 1170.2:2011
    Section 4 (v3.10.8). Tick "I have checked the wind inputs" – the Readiness check warns until you do.
  - Trees and inland water are not counted – check the aerial.

Logging test holes (v1.6)
  - Hole › "+ Layer": one step at a time – Depth, Horizon, Colour (Munsell page: tap the chip, the name fills in),
    Texture, Structure, Moisture, Consistency (with "changes deeper to"), Extras, Class. A tap moves on by itself;
    the tabs along the top jump to any step. "Same as above" copies that step from the layer above.
  - 🎤 (top right) or "Say a layer": say it the way you write it – "0.23 to 0.32, A2, dark brown, 10YR 3/3, silty mud,
    weak structure, massive, very wet" – check what it understood, then Apply (or Apply + next layer). Chrome's
    microphone needs signal; the keyboard's microphone (Gboard) works without it once its offline English pack is
    downloaded (Gboard settings › Voice typing › Offline speech recognition).
  - Your own words ("Silty mud", "Sand rich phase", "Sandstone interval"…) become buttons and are understood by voice.
  - The description is written like the reports: "Very Dark Brown. 10YR 2/2. Sandy loam. Weak structure. Soft -> firm.
    Roots throughout." – change the wording on the Class step if needed.
  - Hold any button on the log screen (about half a second) to see what it means – key numbers (clay %, ribbon length,
    shear strength …), what to look for, how to test, and the source (Australian Soil and Land Survey Field Handbook,
    AS 1726:2017). Holding doesn't pick it. Hold one of your own words to write its definition for the team.
    Settings › Soil terms lists everything, with "Save as a training sheet" for printing.
  - Hole › "Copy table for Word" (or "Report table") gives the report's soil profile table; every hole is also in
    "<site> - soil profiles.html" in the package and on Google Drive.

Checks while you log (v2.1)
  - A new DCP asks which test hole it is at – the nearest one first (from the phone's position). The DCP screen and
    the site list say when a DCP is not linked, or is linked to a hole that isn't the nearest ("Link to TH2 (2.8 m)").
  - The hole screen flags an end-of-hole depth that doesn't match the bottom of the log, with one-tap fixes
    ("EOH = 1.4 m" or "Extend last layer to 1.6 m").
  - A hole or DCP recorded outside the lot you picked on the LIST is flagged ("Outside the lot boundary – 6 m away").

Paper log sheets (v2.1)
  - Print "Field log sheet v2 - soil description.pdf" (black squares in the four corners). Fill it in by hand as usual.
  - Site › Paper sheets › "📄 Scan a sheet": lay the sheet flat in even light, all four corner squares in the picture
    (or "From photos" for pictures already taken). The page is straightened and recognised (page 1, 2 or the DCP page),
    any way up. Ticked boxes and circled Y / N show green; orange means check it – tap a box to change it ("Zoom"
    makes them bigger).
  - Choose the hole the log rows are for (or "+ New test hole") and Save. Ticks fill only empty fields (site details,
    method, refusal, structure, moisture, consistency, origin); rows with writing become layers in order. The
    straightened sheet is kept as a photo of the hole. Each layer then shows its strip of the sheet above the picks
    (tap it to zoom), so the handwriting can be typed in beside it; each DCP shows its column of the DCP page.
  - Handwriting with Claude: "Package for Claude" makes "<site> - sheets for Claude.zip". Give it to Claude (Cowork)
    and ask: "Transcribe these SiteTopo field sheets into a SiteTopo transcription file." Open the file Claude returns
    with "Open a transcription…" (or "Open a site file…", or drop it on SiteTopo 3D): every change is listed – fill empty
    fields only, or use the sheet's values – and a copy of the site is kept under Earlier versions first.

On a computer (v2.3)
  - The same index.html is the full SiteTopo 3D on a computer. New in v2.3: the "Library" button – every logged site
    from one file (SiteTopo site library - all sites.json), shown on the map, switched on or off, opened in 3D with the
    sites around it. v2.2 added step 6 › Coastal hazards & tides.

New in v3.10.6 – Core Site Information filled in
  - Site size from the title, a "No building plans provided" tick, and Services from the LIST layers.

New in v3.10.5 – the MRT geology figure in foundation reports
  - Drawn by the report after the geology commentary (units over the orthophoto, title, test holes, legend).

New in v3.10.4 – "Draft from the record" for the geology commentary
  - Report › Text › GEOLOGY COMMENTARY: writes a first draft in the house pattern (lab soils, refusal, textures and
    bearing, field vs lab, MRT unit). Unapproved – read, edit, approve.

New in v3.10.3 – Mapped geology from the MRT layer
  - Report › Job inputs › "Look up from the MRT layer" fills Mapped geology (MRT 1:25 000) from the units on the title
    (data folder on the laptop, the MRT web service on the phone). The geology commentary stays yours to write.

New in v3.10.2 – "No Emerson testing on this job"
  - Report › Readiness check: tick it when no Emerson tests were done. The Emerson Blocks go; the report says dispersion
    was not assessed by laboratory testing.

New in v3.10.1 – a site with report text (S073) no longer shows "updated on the phone" after every import
  - The laptop keeps the file exactly as received to compare with the next upload. Import such a site once more with
    v3.10.1 and it reads "already here".

New in v3.10 – coastal hazards in the report
  - Site › Report: a "Coastal hazards" card. A foundation report is not ready until coastal hazards are checked – every
    report comments on them, if only with a one-line screening statement.
  - Coastal hazards screen: "Measure from the LIST layers" (laptop, data folder linked) measures the title and the test
    holes against the LIST coastal layers: erosion band and component, inundation bands, storm tide 2100, sea level rise,
    shoreline type. On the phone, pick the bands from LISTmap and measure on the laptop before issue.
  - The program works out the tier (screening / brief / full coastal hazard report), the Tasmanian Planning Scheme
    clauses that apply (C10 / C11, exemptions) and, for an Investigation Area, the band from the DPAC (2021) questions.
  - Full reports: setting text, the conclusions the codes require (approve each), and the risk table (likelihood A–E ×
    consequence 1–5). A band can be raised, never lowered below the mapped one.

New in v3.7.1 – corrected report text without losing approvals
  - Opening a corrected copy of a site (Replace or Merge) keeps your approval on every paragraph and table that did not
    change. Changed ones show "changed by the last update" in Report › Text, and the section list says how many.
  - Replace keeps photos that the file lists but does not carry, so a small file (record + new pictures) is enough.

New in v3.7 – the report from the record
  - Site screen › Report › Open the report ▸: choose landslip or foundation. "Make the report draft (.docx)" builds the
    Word draft from the record: standards list, soil profile summary, a hole sheet per hole (core photo, log, DCP,
    location), the laboratory section with CSIRO tables A–C, photo boards, your text and figures.
  - Readiness check: Block items stop issue (missing core photo or purpose, layers that do not join, a texture outside the
    field texture grades, text not approved…); Warn items to look at. Tap a hole in the list to go to it.
  - Each hole has "For the report": its purpose (chips) and its core photo, cropped and turned to the core.
  - Text: fixed template wording, plus your interpretation paragraphs and tables – edit, then Approve each.
  - v3.6.4 (texture): only the Australian field texture grades are offered; gravel goes under Extras.

New in v3.6.3 – laptop Field screen
  - The Field home screen draws at once. On the laptop the "Uploads from the phone" card checks the linked Google
    Drive folder in the background, with a time limit: if Chrome does not answer about the folder (it can stick on a
    Google Drive for desktop folder), the card says so and offers Link the folder again / Unlink / Try again.
  - "Open the Lab ▸" is also at the top of the Lab bench numbers card.

New in v3.6.2 – samples added after printing
  - Bench sheets now remember which sample was printed in which block (the photo boards already did), so a sample
    added later never shifts the sheets already printed.
  - Print bench sheets… / Print photo boards…: once sheets were printed, a tick box offers only the samples not on
    them, printed as the next sheet or board ("Sheet 8 of 8"); untick it to print the whole set again.

New in v3.6.1 – safer photo-board scans, clearer merge
  - Photograph the bars out of their moulds, lying on the board, so each slot's printed name shows in its picture.
  - If the board number cannot be read from its squares it has to be picked (it is no longer assumed to be board 1);
    a number read from faint squares is flagged. The review always says what the board's top right should read
    ("Board 3 of 6") and which samples its slots hold.
  - Slots with nothing on them are found and left alone: a part-filled board (trays re-used) can be photographed
    again later – only the slots with a bar or a dish get a new picture. Tap "slot n" to change it.
  - Merging a site file: each value is shown "On this device" and "In the file"; the buttons read "Keep everything on
    this device" and "Use everything in the file".

New in v3.6 – lab photo boards
  - Lab › Print shrinkage board… / Print Emerson board…: A4 boards printed with every sample's name on its slot –
    five linear-shrinkage bars a page (millimetre scale, curled / cracked / broken boxes), four Emerson dishes a page
    (class boxes 1–8). Lay the bars or dishes on the board, tick in pen, photograph it with Paper sheets › Scan a sheet.
  - The board number is read from the squares under the page code; each slot is cut out as its own picture and filed
    with its sample; the ticks set the bar's flags and the Emerson class (Lab table: new Emerson column).
  - Lab › Save photo plates: captioned A4 plates (PNG, 200 dpi) of the bars and the dishes for the report.
  - The layer editor says where Delete layer is (the last step, Class).

New in v3.5 – Tasmanian geology (MRT)
  - Building a site also loads the Mineral Resources Tasmania geology: 1:25 000 units where mapped, 1:250 000 in the
    gaps, and the 1:25 000 faults. Step 6 › Geology shows the unit on the lot, its age, units nearby and the nearest
    fault, with a geology sheet to preview or export.
  - Overlay › MRT geology colours the map, the 3D view and the 2D plan with the units and their codes (with a key).
    Click anywhere (What's here) for the unit's name, description and age.
  - Report figures now makes Fig 6 (Fig6_Geology.png, 1:5000) with its caption.
  - Offline: "Download geology data.bat" (or the full download) puts the geology in Data\GEOLOGY; it is also saved
    in each project.

New in v3.4 – the Lab
  - Lab bench sheet v2: one box per digit. "Print bench sheets…" prints it (A4, four samples a page). Write one digit
    per box in pen; grams to two decimals with the whole grams ending at the printed point (28.36 → _ 2 8 . 3 6).
  - Photograph it (Paper sheets › Scan a sheet / From photos – several at once is fine): the phone or laptop reads the
    digits itself, no internet and no Claude needed. Every number shows over its cell – green read, orange not clear
    (tap it to type it). Saving puts the numbers into the samples; numbers already typed are not replaced.
  - A site › "Open the Lab ▸": every sample's results, its flow curve and tins, the shrinkage bar (curled / cracked /
    broken, notes, photos of the tray), "Move these numbers to another sample…" for a tray labelled wrongly, the
    Casagrande chart, the lab tables for the report and "Fill a copy of Template_3…".
  - The bench grid: click a number to see its cell of the photo; Enter goes to the next number; "Keypad" for a tablet.

New in v3.3 (computer)
  - Lab bench numbers: a site › "Lab bench numbers" – type each sample's tins, blows and masses and the linear-
    shrinkage lengths; the results and what to check show as you type. "Fill a copy of Template_3…" writes every
    sample into a copy of the calc workbook (the template itself is not changed); "Copy for RAW DATA…" pastes one
    sample into a workbook already in use; "Print bench sheets…" prints A4 bench sheets with the sample names.
  - Photograph a filled-in bench sheet like a field sheet (Paper sheets › Scan a sheet / From photos): it is found
    by its corner squares, each block is linked to its sample, and the sample's bench grid shows its block of the
    photo. "Package for Claude" includes the bench sheets; Claude's transcription fills the numbers in for you to
    check.

New in v3.2
  - AR – the plan on the camera (Android phone with Chrome and "Google Play Services for AR"):
      1. Computer: open the project, place the drawing (step 1), Build surface (step 3), then step 4 › "AR pack for
         the phone…" and save the file into Google Drive › SiteTopo3D (it holds the site's address, lines, hole
         positions and surface heights – no client names, photos or logs).
      2. Phone: Field screen › "Open a site file…" (or the "AR – the plan on the camera" card › "Open an AR pack…")
         › choose the file. It is kept on the phone for next time.
      3. On site: tap AR › "Start AR (camera)". The overlay starts from GPS and the compass – a few metres out.
         Aim the cross at the ground where you can see a feature that is on the drawing (a fence corner, a boundary
         peg, a test hole, a drain bend), tap "Mark" and pick it from the list; do the same at a second feature 20 m
         or more away. Position and heading are then fixed to those features. Only existing features are offered –
         proposed works (swales, new lots) are shown but are not on the ground to mark yet.
      4. "Show" switches feature types, walls and names on or off. Display only – not for set-out.
    Phones without camera AR (and the computer: step 4 › "Preview AR here") show the same scene to walk round.
  - Drawings with layers (computer): a CAD drawing PDF with layers shows only its property features (boundaries,
    fences, drains and swales, dams, buildings, roads, service mains), and "Place automatically" lines it up with
    the LIST parcels – no corners to pick.
  - Keys fold away (tap "Key") and the site library closes once a site is opened, so the 3D view stays clear.
  - Uploads go into the site library too. Phone: "Upload to Google Drive" also adds the site to the library kept on
    the phone. Laptop: Uploads from the phone › Import (or Import all new) adds the sites to the library; the Library
    panel lists what was added since the file was saved – "Save library…" writes "SiteTopo site library - all
    sites.json" (keep it on your computer – never on GitHub: the repository is public), "Undo" takes the last add
    out again. A site that is in the library from its report is never changed; a phone site is replaced only by a
    newer record. The client's name and the photos are not put in the library.
  - Moisture on scanned sheets. The sheet has two sets of moisture boxes: sands and gravels D / M / W, clays and silts
    w<PL, w≈PL, w>PL, w≈LL (AS 1726). The app never takes the soil from the set ticked. When the layer already has a
    texture and the tick is in the other set (M on a silty clay, w<PL on a clayey sand), the box shows orange and
    the moisture is not filled in – tick the right box, or "Use the tick anyway". If the texture is typed later,
    the hole's log and the layer screen point it out. Settings › "Sheet scans – moisture of clays and silts": how the
    four boxes are written in the layer – as ticked (w<PL), the AS 1726 words (Moist, dry of plastic limit …), or
    your own (e.g. "Slightly moist" for the w<PL box). For a clay or silt the layer's Moisture step also offers
    w<PL, w≈PL, w>PL, w≈LL.
  - Lab checks (computer): "Lab results from the calc workbook…" also works the bench numbers in RAW DATA through
    again and lists what to check before the results go in the report – a tin far off the others, a wet mass below
    the dry mass or equal to the blow count, a moisture cell with a typed number, PL above LL, PL tins too far
    apart. A result with checks shows "⚠ n to check" on its sample.
  - Report tables (computer): site › "Copy lab tables" puts the Laboratory results and Linear shrinkage tables on
    the clipboard for Word; "Casagrande chart" draws every sample on one chart – Copy picture or Save picture.
  - Upload index.html and sw.js again (the other files are unchanged); the phone updates itself the next time the app
    is opened with signal.

New in v2.6
  - Landslide risk (computer): step 8 and the Risk tab – the AGS (2007c) risk assessment. One row per mechanism ×
    receptor × state (existing / construction / operation / with treatment); property rows use the likelihood ×
    consequence matrix, life rows R(LOL) = P(H) × P(S:H) × P(T:S) × V(D:T), summed per person against 10⁻⁵ per annum.
    Sensitivity check, editable matrix, Copy tables for Word and Export CSV. The tables are kept in the project file
    only – nothing about a job is in these web files.
  - v3.1: step 9 remembers job folders; area videos get a section along the street. Phone screens unchanged.
  - v3.0: area debrief videos (several neighbouring sites in one video). Phone screens unchanged.
  - v2.9: debrief videos read the job folder (photos, final report and Form 55 pages, lab results, lot boundary). Phone screens unchanged.
  - v2.8: step 9's story debrief (the red car and the hard-hat figure act out the visit). The phone screens are unchanged.
  - v2.7: step 9 Videos – debrief and quote videos with captions and narration scripts, the plan editor for design plans
    (transparent PNG, plan on aerial, georeferenced PNG) and a Scope, fee & timing Word document; a project file dropped
    on step 6 opens the project. The phone screens are unchanged.
  - v2.6.1: a life row with an empty or invalid box shows "incomplete" (the person's total and the state too) instead
    of being left out; matrix cells show their colours; risks print the same everywhere and a total over 10⁻⁵ never
    prints as 10⁻⁵; the CSV keeps every digit; number columns no longer wrap in Word.

New in v2.5
  - Corrections made on the laptop survive the phone's next upload: the update is merged, not replaced. Anything
    changed on one side only comes in by itself; a value changed on both is listed and you choose (the laptop's copy
    is ticked). The laptop keeps a copy under Earlier versions before every merge.
  - Soft ground: DCPs coloured by the share of soft readings, the mean blows over a depth window (0.6-1.4 m unless you
    change it) or the depth reached - on the map, in 3D, on the plan and on sections. Terrain lows (old channels) and
    flow paths as overlays (step 4).
  - Lab results: on the laptop, Field > site > "Lab results from the calc workbook..." reads LL, PL, PI, LS and the lab
    USCS class from the job's Template_3 workbook into the samples.
  - Upload index.html and sw.js again (the other files are unchanged); the phone updates itself the next time the app
    is opened with signal.

What's here (v2.4)
  - In the full program (map or 3D view), tap the ground: a card lists everything shown there – coastal bands, DEA
    shorelines with their years, shoreline change, services, the landslide planning map, the parcel, nearby holes and
    DCPs (tap one for its log), and the ground level, slope and coordinates.

Site library on the phone (v2.3.1)
  - Save "SiteTopo site library - all sites.json" to the phone (e.g. Downloads). On the Field screen tap "Site library"
    (or "Open a site file…") › Open file… › choose it. It is kept on the phone for next time, separate from your site
    records – it is never uploaded to Google Drive or anywhere else. Never put the library file in the GitHub
    repository: the repository is public.
  - The list: search (ID, address, suburb, firm, "class H2"…), filter own / other firms / phone records, the eye
    switches a site on or off. Tap a site to see it on the map; "Open" shows it with the logged sites within 400 m
    (the list closes so the map can be seen – the header's "Library" button brings it back). Tap a hole or DCP on
    the map for its log card; step 3 › Build surface, then "3D view", for the 3D picture.
  - Phone screens: the header buttons now scroll sideways, and the library and hole cards fill the map.

Your records are safe
  - Every tap is saved on the phone within half a second ("Saved on this phone 10:42:13" at the top).
  - With Google Drive connected, the site also backs itself up a minute after you stop (at least every 4 minutes while
    you work, and straight away when the app goes into the background).
  - Site › "Earlier versions…": copies kept on the phone (when opened, every few minutes, before anything is deleted);
    Restore brings one back. Settings › "Recover a deleted site" brings back a deleted site's logs.
