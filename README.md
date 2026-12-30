# VLU Staff Tracker

A student-built prototype for university mobility staff to plan exchanges, record inbound and outbound student participation, and prepare stakeholder reports. The demo uses fictional data throughout and runs offline.

## Try the demo

[Download the shareable demo ZIP](VLU%20Staff%20Tracker%20-%20Shareable%20Demo.zip?raw=true), extract it, and open **VLU Staff Tracker Demo.html** in Chrome or Edge. The package includes a walkthrough, sample slides, and the editable Power BI project.

1. Go to **Programs → Mekong design studio** to see one row per student, including status and follow-up actions.
2. Under **Import & review**, load the fictional practice workbook or enter rows manually. Review and approve valid rows before they enter the register.
3. Go to **Mobility → Check In → Overview** for visa expiry and internship charts, PowerPoint and Excel exports, and the Power BI project download.

## What it covers

- Programme planning, rosters, timeline, tasks, agreements, and partner directory
- Excel and CSV import, manual entry, row validation, duplicate checks, and approval
- Visa tracking with 30-, 60-, and 90-day follow-up windows and reminder drafts
- Internship placements, matching, departments, and supervisors
- Stakeholder dashboards, editable PowerPoint exports, and Power BI data

## Power BI and reporting

Open **VLU Stakeholder.pbip** from the extracted demo package in Power BI Desktop on Windows and select **Home → Refresh**. Its **Visa Tracking** and **Internship Tracking** pages have independent filters and an embedded snapshot of 68 fictional visa records and 32 fictional internship placements.

The optional Python and SQLite workflow reads the tracker’s SQL input workbook and produces aggregate data for Power BI. The report logic, model, and export steps are documented in the [source package](VLU%20Staff%20Tracker%20Source.zip?raw=true).

## Source and limitations

[Download the complete source package](VLU%20Staff%20Tracker%20Source.zip?raw=true) for the HTML, CSS, JavaScript, Python, SQL, fixture workbook, and native Power BI project files. See `staff-tracker/README.md` after extraction for local build and reporting instructions.

The prototype was independently built using an existing mobility interface and a Check In mockup as workflow references. The design is for demonstration and review. It uses browser-local storage and simulated roles. Use the fictional fixtures for demos and testing.
