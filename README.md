# Farrah Tutors: K–12 Mathematics Assessment

A baseline and transition assessment that runs in the browser. Tutors get a full report they can download as a PDF.

## Put it online with GitHub Pages

1. Sign in to GitHub and create a new **public** repository, for example `maths-assessment`.
2. Choose **Add file > Upload files**, drag in `index.html` and `README.md`, then **Commit changes**.
3. Go to **Settings > Pages**. Under **Branch** choose `main` and `/ (root)`, then **Save**.
4. After a minute or two the assessment is live at `https://YOUR-USERNAME.github.io/maths-assessment/`.

| Page | Address |
| --- | --- |
| Students | `https://YOUR-USERNAME.github.io/maths-assessment/` |
| Tutors | the same address with `#tutor` at the end, or the **Tutor area** button |

## How tutors get the report

**Straight away, with no setup.** When a student finishes, they tap **Send by WhatsApp**, **Send by email** or **Copy report link**. The tutor opens the link, sees the full report and taps **Download PDF report**.

**Automatic, with a Google Sheet (about 10 minutes to set up).** Every attempt is saved to your Sheet and listed in the Tutor area behind a PIN, with nothing for the student to send. Students who start but do not finish are listed as **Not finished**. Finished reports can also be emailed to you as a PDF.

1. Create a new Google Sheet, then open **Extensions > Apps Script**.
2. Delete what is there and paste in all of `google-sheet-script/Code.gs`.
3. Set `TUTOR_PIN` and, if you want emails, `TUTOR_EMAIL`. Save.
4. Choose the `setup` function at the top, press **Run**, and approve the permissions.
5. **Deploy > New deployment > Web app**. Execute as **Me**; who has access **Anyone**. Deploy and copy the URL ending in `/exec`.
6. In `index.html`, find `const SUBMIT_URL='';` near the top of the page body and paste the URL between the quotes. Upload the file to GitHub again.

If you change the script later, use **Deploy > Manage deployments > Edit > New version**, so the URL stays the same.

## Privacy

- Set the PIN in Google Apps Script only. Anything uploaded to a public GitHub repository can be read by anyone.
- A report link contains the student's name, answers and results. Anyone who has the link can open the report, including the student, so share it only with the tutor and family.
- All tutors share one PIN and can see every student in the list.
- Marking happens in the browser, so a technically skilled student could find the answers. Use this to plan teaching, not as a supervised exam.
- If the questions in `index.html` are ever changed, download any older reports you need first: old report links will not open in the new version.
