# Eventflo Event Manager (no login)

A complete events management system that runs entirely in the browser. No account, database or setup needed.


## Supplier Management update (EventFlo Supplier Section Update)
- The Supplier tab has three columns:
  - **Categories**, each showing its status: **Assigned** (green with a check), **Pending** (light purple with an empty circle), or **N/A** (grey).
  - **The selected category**: its status, **Add Supplier**, **Mark as N/A** (or **Mark as Pending**), and the assigned supplier cards with Edit and Remove.
  - **Supplier Details**: name, contact person, phone, email and notes, plus the PJFlo job number when one is set.
- **Add Supplier** lets you pick someone from your supplier list (with search), or add a new supplier (name, contact person, phone, email, notes). A new supplier with the same name in the same category reuses the existing record instead of creating a duplicate. A supplier can't be assigned to the same category twice.
- Status is worked out automatically:
  - at least one assigned supplier means **Assigned**;
  - otherwise, if marked N/A, it shows **N/A**;
  - otherwise it is **Pending**.
  - Removing the last supplier returns a category to Pending. Assigning a supplier to an N/A category clears the N/A.
- Assignments, notes and N/A marks are saved on each event, so one event never changes another. Removing a supplier from an event keeps them in the supplier list.
- On tablets the details move under the middle column. On phones the categories show as a two-column grid above the panels.

## What's new in the 11 December update (2KE feedback)

**Communication Schedule: real email**
- Emails can now really be sent through an email provider (Resend or Brevo) set up in Netlify. See **Email delivery setup** below.
- **Test mode** (the default) sends nothing. Messages are recorded as **Test mode (not sent)** and never count as sent or delivered.
- **Live** mode sends real email. Statuses are honest:
  - **Sent**: the provider accepted the email.
  - **Delivered** or **Bounced**: confirmed by the provider's own delivery reports. Use **Refresh delivery status**; it also checks automatically when you open the tab.
  - **Failed**: includes the reason, for example "No email provider is configured…". If the provider isn't set up, nothing is reported as sent.
- **Send test email** (in each message's editor, and in Administration → Email delivery) really sends the message so you can check the inbox.
- Scheduling, editing, pausing and audience selection work as before.
- The made-up "Opened" and "Clicked" figures were removed.

**Contacts: categories**
- Categories come from your data. An uploaded Excel or CSV file keeps its own category values, including new ones like "Delegate".
- A contact with no category is **Uncategorised**. Nobody is assumed to be a Customer or a Speaker.
- Filters list every category actually in use.
- Contacts that were already saved keep their current category. If someone (for example Tony Acciarito) is wrongly marked as a Speaker, either:
  - change them in Contacts → Edit, or
  - re-upload the original file with its category column mapped. Matching contacts are then updated.

**Cost Tracker (initial version)**
- Overall Budget, Approved Budget, Total Estimated Costs, Total Actual Costs and Remaining Budget (approved budget, or overall if there isn't one, minus actual costs).
- Each expense has a category, description, linked supplier, estimated and actual cost, approval status (Pending, Approved or Not approved) and notes.
- Includes a by-category summary and cost notes.
- Categories are the Supplier categories plus Accommodation and Other.
- Everything is saved on the event itself.

**Guests | Attendees: removing guests**
- Remove one guest from their guest record (**Remove from event**).
- Remove several: tick them in the table, then **Remove from event**.
- **Remove uploaded list**: pick the file and only the guests added by that upload are removed. Uploads made before this update are grouped by upload time.
- Every removal asks first and says how many guests it affects. Contact records are kept, and other events are not touched.

**Registration / RSVP form**
- Fixed: the public registration link didn't save guests for events with several sessions or plus-ones. The "Your attendance" section was missing, so the form could never be submitted. Phone and desktop now use the same registration process, and the guest appears in Guests | Attendees straight away.
- Fixed: **Submit** in the RSVP form preview now saves a real guest through the same registration process, labelled **Test**, so you can check the whole flow. Remove test guests afterwards.
- Guest forms keep what the guest typed if the page refreshes in the background. Error messages scroll into view on phones.
- **Check in** is now **Event check-in (attendance)**, with an explanation on screen:
  - it records who actually attended, with the date and time;
  - it is not hotel check-in;
  - accepting an RSVP never counts as attending.

**RSVP confirmation page** (EventFlo Contact Clarification document)
- The heading is now "Thank you. Your RSVP has been confirmed." The sentence "We look forward to hosting you." was removed, including from events saved earlier.
- Two separate contact cards replace the old "Contact" and "Questions?" lines:
  - **Event Organizer**: the event's own contact (name, phone and email). Set it on the event's **Edit** page under **Event contact**. Existing events start with the company's support contact.
  - **Event Support**: the admin contact (name and email). Set it in **Administration → Event Support contact**. Until you set one, the event's RSVP coordinator is shown.
- The QR code, Add to calendar, Update my RSVP and Cancel attendance work as before.

**Suppliers**
- New categories: **Restaurant**, **Transfer** and **Production**.
- Each category has a short description, so Production (printing, artwork production, signage) and Promotional (branded merchandise and giveaways) are clearly separate.

### Email delivery setup
1. Create an account with **Resend** (resend.com) or **Brevo** (brevo.com). Verify the sender you'll send from: Resend asks you to verify a domain, Brevo can verify a single sender address. Then create an API key.
2. In Netlify, open the site → **Site configuration → Environment variables** and add:
   - `RESEND_API_KEY` (or `BREVO_API_KEY`)
   - `EMAIL_FROM`, for example `Eventflo <events@yourdomain.com>`, using the verified sender
   - **No-login version only:** `EMAIL_ACCESS_CODE`, a private code of your choice. Enter the same code in Eventflo under Administration → Email delivery. It's stored in that browser only, and stops strangers from using your site to send email.
3. Redeploy. The email function (`netlify/functions/email.mjs`) is only deployed from **Git or the Netlify CLI**. A drag-and-drop deploy uploads the web page only.
4. In Eventflo, go to **Administration → Email delivery** and:
   - select **Check connection**;
   - select **Send test email**;
   - once the test arrives, switch to **Live**.

In the with-login version, only administrators and event managers can send. Confirmations triggered by guests are queued and sent from any open staff session within about 20 seconds. If nobody has Eventflo open, they wait until someone does.

### Known limitation: no-login version
The no-login version keeps all data in the browser it is used in. A guest who opens an RSVP or registration link on their own phone or computer can't see that data, so their response can't reach your guest list. Use the with-login version (Netlify Database) for real guest links on other devices. The no-login version is fine for trying the forms on the same computer, including the phone view.

## What's new in the 9 December update

**Overview (new home page)**
- New "Overview" page: four counts (Completed, Active, Draft, Total) that open the filtered events list, Events per Company with company logo and event count, Recent Events, a "View all events" link and a "+ Create Event" button. The workflow subheading has been removed.
- Companies can now have a logo (Clients → edit company → Logo).

**Navigation and layout**
- Sidebar order: Overview, Events, RSVP Management, Survey Management, Clients, Reports, Administration. Contacts opens from each company on the Clients page.
- A back arrow appears on internally opened pages: event pages, event form, RSVP report, contacts and survey pages.
- Section subheadings have been removed. Row actions use small icon buttons with tooltips.

**Events**
- List or Calendar view. The calendar is a month grid with previous, next and today, and a "+N more" link on busy days.

**Clients**
- Add Client and Add Company buttons were removed from the page header. Client contacts are listed one per line under each company, each with an edit icon. Add a client with the + icon on the company row. Add a company from Administration → Companies and senders.

**Guests**
- Designation, Division and Country filters.
- A "Download CSV/Excel" button sits beside "Upload CSV/Excel". It downloads the guests currently shown. Excel output needs internet access, and the download falls back to CSV without it.
- New guest fields: Department, Division and Country (plus Mobile and Designation on Add guest).

**CSV/Excel import**
- Columns are matched automatically. If the file has no email column, a warning explains the problem and lets you upload a different file, instead of asking you to map Email.
- Mapping order: Title, Full name, First name, Last name, Email, Mobile, Organisation, Department, Division, Country, Job title, Guest category, Tags, Internal notes.
- "Surname" is now "Last name" and "Specialty or department" is now "Department". "Contact name" was removed from mapping.

**RSVP form**
- One field per line in the builder, the live form and the preview.
- The event card no longer overlaps the banner.
- The footer now reads "Questions? Contact {RSVP coordinator} at {email}", using the event's RSVP coordinator and falling back to the company sender.

**Suppliers**
- Three columns: categories, then that category's suppliers (on this event and in the supplier list), then the details form. Duplicate suppliers are detected.

**Communication Schedule**
- The schedule is a lined table with Edit and Send icons.
- The intro text and the footnote have been removed.
- The PAX value now sits closer to its label.
- Nothing is ever sent automatically by opening or editing a message.

**Survey Management (new)**
- The page has search, Company, Client and Event filters, Download Report and Create Survey.
- The table shows Survey Name, Event Name, Company, Client, Date Created, Total Guest, Responses, Response Rate, Status and Action.
- Workflow: Create → add questions → Preview (desktop and mobile) → Publish → collect responses → Results → Download.
  - There are 8 question types: single choice, multiple choice, dropdown, rating, yes/no, short text, long text and date.
  - Questions can be required, reordered, duplicated or removed.
  - Surveys can have start and end dates, and be open to anyone with the link or only to guests using their personal link.
- Publishing does not send any emails. Share the survey link yourself, or add `{{survey_link}}` to a message and send it from the Communication Schedule.
- Each personal guest link accepts one response.
- Editing a live survey that already has responses creates a new version. Earlier answers are kept.
- The report shows response counts, a chart or average per question, text answers and individual responses. CSV downloads are available per survey and for all filtered surveys.

Existing data is kept: nothing in this update deletes or rewrites existing clients, contacts, events, guests or messages.

## Earlier changes (Eventflo)

- Eventflo branding throughout: the original Eventflo logo and artwork from the design PDF, plum sidebar, purple header.
- **All events dashboard** with Active / Upcoming / Completed counts, search, company, client and status filters.
- **Create event / Event details** page with banner and logo uploads, notes, PAX, and RSVP details (closing date, RSVP coordinator).
- **Company → Client → Event**: companies (under Clients) now have their own client contacts.
- **Event page tabs**: Guests | Attendees, Registration/RSVP Form, Supplier, Communication Schedule, Cost Tracker. Status and activation, Check in, Advanced settings, Attendance report and Activity log are under **More**.
- **Registration/RSVP form builder**: standard template, add sections (Flights, Accommodation, Transfer, Disclaimer links), edit or remove fields, required and conditional questions, reorder, hero banner, background colour, introduction text, notification messages, mobile preview with test submission, Save Form and Generate link.
- **Suppliers**: eight categories, reusable supplier list, accounts details, link to a PJFlo job number.
- **RSVP Management** dashboard and per-event **RSVP report**, both with CSV downloads.
- Guests can upload a passport/ID or profile picture when those fields are on the form.

Existing data is kept. Events created before this update show the standard Eventflo template on their RSVP form until you edit and save it. Existing companies appear under Clients; add each company's client contacts there.

## Deploy to Netlify (about 2 minutes)

1. Go to https://app.netlify.com/drop (create a free Netlify account if asked).
2. Drag this whole **events-manager-no-login** folder onto the page. Keep the `assets` folder next to `index.html`.
3. Netlify gives you a live link such as `https://random-name.netlify.app`.
4. Optional: in Netlify, go to **Site configuration → Change site name** to choose a nicer address,
   or **Domain management → Add a domain** to use your own domain.

To update the site later: open the site in Netlify → **Deploys** → drag the folder onto the deploy area again.

## First use

Open the site and choose **Load demo workspace** to explore, or **Start an empty workspace**.
Use the name and avatar menu (top right) to switch between team members and see what each role can do.

## Important: where your data is stored

- Everything is saved **in the browser you use**: this computer, this browser, only.
- Other people opening the same link see their **own, separate** (empty) workspace.
- Guest RSVP links only work on this same device. Use this version for demos, training,
  or a single event-desk laptop, not for inviting real guests.
- Clearing browser data deletes the workspace. Use **Administration → Download backup** regularly;
  **Restore from backup** moves your data to another computer or into the login version.
- Email: test mode by default (nothing is sent). Live sending needs an email provider; see "Email delivery setup".

For a shared team workspace where guests RSVP from their own phones, use the **with-login** version.

## Updating an existing site

In Netlify, open your site → **Deploys**, and drag the updated folder onto the deploy area. Your browser data is kept, but take a backup first (**Administration → Download backup**).
