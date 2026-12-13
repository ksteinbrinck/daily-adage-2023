# Daily Adage — Student Mobile Web App

A zero-backend, mobile-first Progressive Web App (PWA) that delivers one Keynote-exported JPG adage per day to your students' phones, advancing 7 days a week from your semester start date.

## Folder Structure

```text
daily-adage-app/
├── index.html        # Complete mobile web app (UI, color coding, filtering, downloads)
├── schedule.csv      # Your spreadsheet-editable daily schedule
├── manifest.json     # Enables "Add to Home Screen" on iOS & Android
├── README.md         # Setup & hosting instructions
└── cards/
    └── day-01.jpg    # Your uploaded Success card (add day-02.jpg, day-03.jpg, etc. here)
```

## 1. How to Add Your Keynote Cards
1. Export your slides from Keynote as **JPEG** (`File > Export To > Images... > JPEG`). Recommended slide size: **1080 × 1350 px** (4:5 portrait).
2. Drop the exported JPG files into the `cards/` folder (for example: `day-01.jpg`, `day-02.jpg`, `day-03.jpg`).
3. Open `schedule.csv` in **Apple Numbers, Microsoft Excel, or Google Sheets** (or any text editor) and add a row for each day:
   - **Day:** `1`, `2`, `3`, etc. (advances 7 days a week from your semester start date).
   - **Filename:** Exact name of the JPG inside the `cards/` folder (e.g., `day-02.jpg`).
   - **Category:** `Success`, `Process`, `Business`, `Collaboration`, or any new category name you want to add.
   - **Prompt:** Optional reflection question. Leave blank for no prompt.
4. Save `schedule.csv` as a standard `.csv` file.

## 2. How to Set Your Semester Start Date & Category Colors
Open `index.html` in any plain-text editor (like TextEdit, Notepad, or VS Code) and look near line 345 under `APP_CONFIG`:
- Change `semesterStartDate: "2026-01-12"` to the first day of your semester (`YYYY-MM-DD`).
- To customize or add category colors, edit `categoryColors` right below `semesterStartDate`. Any brand-new category you type into `schedule.csv` also gets an automatic color automatically.
- Tip: Set `previewAllDaysForTesting: true` while testing on your computer so you can flip through all days immediately, then switch it back to `false` before sharing with students.

## 3. How to Put It Online for Free (2 Minutes)
Because this app uses plain HTML and a CSV file, you do not need a server or database:
1. **Netlify Drop (Fastest):** Go to [app.netlify.com/drop](https://app.netlify.com/drop), drag and drop your `daily-adage-app` folder onto the page, and copy the live URL it generates.
2. **GitHub Pages (Free & Easy to Update):** Create a free repository on GitHub, upload the files, and enable **Settings > Pages > Deploy from main branch**. Whenever you add new Keynote JPGs or update `schedule.csv`, just upload the new files to the repository.

## 4. How Students Use It on Their Phones
1. Share the live link in D2L Brightspace or your syllabus.
2. On iPhone (Safari), students tap **Share > Add to Home Screen**. On Android (Chrome), students tap **Menu (⋮) > Add to Home screen**.
3. It installs an icon on their home screen and opens full-screen like a native app.
