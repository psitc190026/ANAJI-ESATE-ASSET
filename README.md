# Church Manager

A web app for tracking church property: assets, borrowing, maintenance schedules, disposals,
a change history, audit reports, Excel import, user roles, light or dark mode, daily phone notifications,
a phone-first layout, printable QR code labels with scanning, a church member register with visitors, evangelism follow-up and analytics, and it works offline.
Hosted free on GitHub Pages, with data stored in Supabase.

## Files

| File | What it is |
|---|---|
| `index.html` | The app itself (Bootstrap 5, Lucide icons) |
| `logo.png` | Church logo, used in the app, browser tab and printed reports |
| `apple-touch-icon.png` | Home-screen icon for iPhones |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons for Android and computers |
| `manifest.webmanifest` | Lets phones and computers install the app |
| `sw.js` | Keeps the app on the device so it opens without internet, and shows notifications |
| `badge-96.png` | Small icon shown in the Android status bar for notifications |
| `config.js` | Your Supabase keys (church name and currency are now set in the app) |
| `setup.sql` | Full database setup for a brand-new install |
| `upgrade-users.sql` | Adds users, roles and settings to an existing install |
| `upgrade-quantity.sql` | Adds quantities, partial returns and splitting groups (run after `upgrade-users.sql`) |
| `upgrade-audit.sql` | Adds disposal records, the change history and repeating maintenance (run after `upgrade-quantity.sql`) |
| `upgrade-notifications.sql` | Adds phone notifications and the daily timer (run after `upgrade-audit.sql`) |
| `upgrade-permissions.sql` | Lets admins choose exactly what each person can do (run after `upgrade-notifications.sql`) |
| `upgrade-members.sql` | Adds the member register, visitors, evangelism, follow-ups and analytics (run after `upgrade-permissions.sql`) |
| `upgrade-reset.sql` | Lets admins clear data and start again (run after `upgrade-members.sql`) |
| `upgrade-review.sql` | Adds the yearly membership review and the "Not confirmed" status (run after `upgrade-reset.sql`) |
| `upgrade-notify-members.sql` | Adds the on/off switch for "children who have turned 13" notifications (run after `upgrade-reset.sql`) |
| `upgrade-messages-calls.sql` | Adds group messages, check-up calls and the birthday notification switch (run after `upgrade-review.sql`) |
| `upgrade-groups.sql` | Adds the list of Bible study groups (run after `upgrade-messages-calls.sql`) |
| `upgrade-access-ledger.sql` | Adds the Church Ledger and access by module (run after `upgrade-groups.sql`) |
| `upgrade-review-access.sql` | Lets invited people help with the membership review (run after `upgrade-access-ledger.sql`) |
| `upgrade-everything-for-youth.sql` | Youth Ministry: meetings, attendance, money with signing and monthly approval, and the reports. One file with every step it needs; safe to run again after an update |
| `upgrade-dup-check.sql` | Lets you mark people with the same name (e.g. twins) as different people |
| `supabase/functions/send-reminders/index.ts` | The small Supabase function that sends the notifications |
| `supabase/functions/send-sms/index.ts` | The small Supabase function that sends group SMS (only needed if you use SMS) |

---

## Upgrading an existing install

Do these in order. It takes about 5 minutes.

### 1. Run the upgrade in Supabase
Supabase → **SQL Editor → New query** → paste all of `upgrade-users.sql` → **Run**.
Everyone who can sign in today becomes an **Admin**, so nobody is locked out.

### 2. Change two sign-in settings
In Supabase go to **Authentication → Sign In / Providers**:
- Turn **on** "Allow new users to sign up".
  This is safe: the database only lets in email addresses an admin has invited.
- Under **Email**, turn **off** "Confirm email", then **Save**.
  Supabase's free email service only delivers to your own Supabase team, so
  confirmation emails would never reach new users.

### 3. Run the quantity upgrade
Supabase → **SQL Editor → New query** → paste all of `upgrade-quantity.sql` → **Run**.
Existing items become a quantity of 1, so nothing changes for them.
If you see a notice about asset tags that differ only by capital letters, fix those tags and run it again.

### 4. Run the records upgrade
Supabase → **SQL Editor → New query** → paste all of `upgrade-audit.sql` → **Run**.
Items you had already marked Disposed keep their status; edit them to add the disposal details.
The change history starts from the moment you run this.

### 5. Run the notifications upgrade
Supabase → **SQL Editor → New query** → paste all of `upgrade-notifications.sql` → **Run**.
If you see a notice about **pg_cron** or **pg_net**, go to **Database → Extensions**, switch both on, and run the file again.

### 6. Add the function that sends notifications
1. Supabase → **Edge Functions** → **Deploy a new function** → **Via Editor**.
2. Name it exactly **`send-reminders`**.
3. Delete the example code, paste in all of `supabase/functions/send-reminders/index.ts`, and click **Deploy**.
4. Open the function's **Details** (or **Settings**) and turn **off** "Verify JWT" / "Enforce JWT verification", then save.
   The function checks who is calling it by itself. It creates its own notification keys the first time it runs.

### 7. Run the permissions upgrade
Supabase → **SQL Editor → New query** → paste all of `upgrade-permissions.sql` → **Run**.
Editors and viewers keep exactly what they could do before.

### 8. Run the member register upgrade
Supabase → **SQL Editor → New query** → paste all of `upgrade-members.sql` → **Run**.
Admins get the new Members, Outreach and Analytics pages straight away. Nobody else can see member details
until an admin ticks it for them (Users → ⋯ → Change name or access).

### 9. Run the reset upgrade
Supabase → **SQL Editor → New query** → paste all of `upgrade-reset.sql` → **Run**.
This only adds the **Clear data** option to Settings; it doesn't delete anything.

### 9b. Run the member notifications upgrade, and update the function
1. Supabase → **SQL Editor → New query** → paste all of `upgrade-notify-members.sql` → **Run**.
2. Supabase → **Edge Functions → send-reminders → Code** → replace everything with the new
   `supabase/functions/send-reminders/index.ts` → **Deploy**. ("Verify JWT" stays off.)

### 9c. Run the membership review upgrade
Supabase → **SQL Editor → New query** → paste all of `upgrade-review.sql` → **Run**. It doesn't change anyone's status.
(If you ran `upgrade-reset.sql` again at any point, run `upgrade-review.sql` after it.)

### 9d. Run the messages and calls upgrade, and update the reminders function
1. Supabase → **SQL Editor → New query** → paste all of `upgrade-messages-calls.sql` → **Run**.
2. Supabase → **Edge Functions → send-reminders → Code** → replace everything with the new
   `supabase/functions/send-reminders/index.ts` → **Deploy** (this adds the morning birthday notification).
3. SMS is optional: see **Group messages → Setting up SMS** below. WhatsApp messages work without it.

### 9e. Run the Bible study groups upgrade
Supabase → **SQL Editor → New query** → paste all of `upgrade-groups.sql` → **Run**. The groups people already belong to
are added to the list automatically.

### 9f. Run the access and ledger upgrade, and update the reminders function
1. Supabase → **SQL Editor → New query** → paste all of `upgrade-access-ledger.sql` → **Run**. It adds the Church Ledger
   and the module-by-module access (see **Inviting people**). It converts everyone's existing access once:
   Editors and Viewers keep their asset access; people with member access keep it, and membership reports move to
   the new *Membership reports* box. **Anyone with Custom access and no asset boxes will no longer see the Assets side.**
2. Supabase → **Edge Functions → send-reminders → Code**: replace everything with `for-supabase/send-reminders-index.ts`
   → **Deploy**. Maintenance and loan reminders now go only to people who can see the assets.

### 10. Upload the new app files
GitHub repository → **Add file → Upload files** → upload `index.html`, `sw.js`, `manifest.webmanifest`,
`badge-96.png`, `icon-192.png`, `icon-512.png` and `icon-maskable-512.png`. Keep your own `config.js`.

### 11. Switch on the daily reminders
Open the app as an admin → **More → Settings → Daily reminders**. All three checks should be green.
Choose the time (for example 07:00), leave "Send daily reminders" on, and tap **Save**.

Skipped a step? The app tells you which `.sql` file still needs to be run.

---

## Inviting people

1. Open **Users** in the menu (admins only) and click **Invite someone**.
2. Enter their email and name, and choose their **access** (see below). Then click **Invite**.
3. Send them the message the app prepares, by WhatsApp, email or copy and paste.
   It explains how to create their account, lists exactly what they'll be able to do,
   and tells them how to install the app and turn on reminders.
4. They open the link, tap **Create account**, use that exact email, and choose a password.

**Access** is either **Admin** (everything, plus users, church details and daily reminders) or **Chosen access**.
With chosen access you switch on the **modules** the person needs and tick the **features** inside each one.
A module that's switched off doesn't appear for them at all, not even to look at. Each module has
**View only** and **Everything** buttons to tick a set of boxes in one go.

| Module | Features you can tick |
|---|---|
| **Assets** | see the assets · add and edit items · lend and record returns · maintenance · disposals · delete items · import from Excel · QR labels · lists · asset reports |
| **Membership** | *Register:* see the whole register · register new members · edit and delete any member. *Visitors and outreach:* see all visitors · record visitors and people reached · manage outreach and follow-up. *More:* Bible study groups · check-up calls · messages · membership reports · help with the membership review |
| **Church Ledger** | read the ledger · add and edit entries (and new activity types) |
| **Across the modules** | analytics · change history (only for the modules they have) |

Some boxes need others, and the app ticks them for you: for example *Edit and delete any member* also ticks
*See the whole register*, and *Lend items* also ticks *See the assets*.

Examples:
- **Someone who only registers members** (an usher at a registration table): Membership → tick only *Register new members*.
  They see and can correct only the members they registered. Also tick *See the whole register* if they should see everyone (read only).
- **Visitor desk:** Membership → tick only *Record visitors and people reached*. They see only the visitors they recorded,
  unless you also tick *See all visitors and people reached*.
- **Church secretary:** Membership → Everything, plus Church Ledger → Everything.
- **Store-room keeper:** Assets → *See the assets* + *Lend items and record returns*.
- **Auditor:** Assets → View only, plus *Asset reports* and *Change history*.

Each person can see what they're allowed to do under **Settings → My account**.
People invited before this change who were *Editor* or *Viewer* keep exactly the same asset access.

From the **⋯** menu next to each person you can change their name or access, set a temporary password
(if they forget theirs), turn off their access, or remove them.
There must always be at least one admin; the app won't let you remove the last one.

These rules are enforced by the database itself, not just hidden in the app.

## Workspaces: Assets, Membership and Ledger

The app has up to three sides, and a switch at the top of the menu (on a phone, tap the name under the church name at the top)
moves between them. Each side shows only what belongs to it:

| | **Assets** | **Membership** |
|---|---|---|
| Menu | Dashboard, Assets, Borrowing, Maintenance, Reports, Analytics, Lists, Activity | Dashboard, Members, Outreach, Reports, Analytics, Activity |
| Dashboard | items, value, loans, maintenance due | members, visitors, people reached, follow-ups due, birthdays, recent outreach |
| Reports and Analytics | asset reports and charts | member and outreach reports and charts |
| Phone tabs and + button | Assets, Loans, Service; scan, lend, log maintenance | Members, Outreach; add member, record someone reached, add visitor |

The **Ledger** side has its own dashboard (latest entries, last Sunday's attendance, the Sunday trend), the ledger,
a ledger report and ledger analytics.

Users and Settings appear on every side. The app remembers which side you used last on each phone or computer.
People see only the sides they've been given; with just one, there's no switch and they go straight to it.

## Members (the church register)

**Members** holds adults and children, with the same details as the membership Google Form:
registration category, bio data, parenting and dedication (children), residential address, church information
(Holy Ghost and water baptism, conversion, joining, communicant), and occupation and education. It adds:
**ministry** (Children's, Youth, Women's, Men's), **Bible study / home cell group**, **membership status**
(Active, Inactive, Moved away, Transferred, Deceased) and a **photo**.

- **All / Adults / Children** tabs, search, and filters: **title** (all officers, i.e. elders, deacons and deaconesses
  together, or just one title such as Elder), ministry, member type, gender (men or women), home cell, status, and
  milestones such as *not water baptised*, *children not dedicated* or *birthday this month*, **age group**
  (children 0–12, teens 13–19, youth, adults, seniors 60+, a custom range such as 40 to 60, or *no date of birth*) and **birth month**.
- **Clear all filters:** as soon as any filter or search is on, a *Filtered by* line appears under the filters showing
  each one (for example *Officers*, *Men*). Tap a filter's **×** to remove just that one, or **Clear all filters** to
  start again. The same line is on Assets, Outreach and the Gallery.
- **Export only these people:** filter the list (for example *Title: Deacon*), then tap **Export these N** under it.
  The Member register report opens with only those people, ready for Excel or PDF. **Show all members** there brings everyone back.
- Long lists are split into pages: *Showing 1 to 10 of 240 members*, with a **10 / 25 / 50 / 100 per page** choice
  (remembered on that device) and page buttons. On a phone it shows **Page 1 of 24** with back and next arrows.
  The same applies to assets, loans, outreach lists and reports. Printing a report prints every row, not just the page.
- Open anyone to see their details. The top shows their photo, name, age and badges, with **Call**, **WhatsApp**
  (a birthday greeting on their birthday) and **Edit**; *Delete* is under the **⋯** button. Their details are in tabs:
  **Overview**, **Personal**, **Church life**, **Family** (children), **Address**, **Work & school**, and **Journey**
  (for people who came through outreach). Visitors and people reached have **Overview**, **Journey** and **Follow-ups**.
- **Add member** is a step-by-step form: *Registration → Bio data → Parenting (children only) → Residential →
  Church life → Work & notes*. **Next** checks the required fields on that step before moving on, and you can tap any
  step number to jump back. When editing someone, **Save changes** is available on every step.
- **Birthdays this week** show on the Membership dashboard (and in the Gallery), so the Members page stays uncluttered.
- When someone moves or passes away, change their **membership status** instead of deleting them, so your records stay complete.
- Ministry is suggested from age and gender: under 13 Children's, then Youth up to the age set in
  **Settings → Church details** (35 to start with), then Women's or Men's.

### Members that need checking
The app checks every member record and flags details that are missing or look wrong, whether they were typed in or imported from Excel:
- **Date of birth:** missing, in the future, an impossible age, only an estimate, or a "child" who is 18+ (or an "adult" under 13)
- **Phone number:** missing for an adult, missing the 0 at the start (Excel often drops it), wrong number of digits, or letters in it
- **Name** missing or containing numbers · **Gender** not recorded · **Email** not valid
- **Other dates** (baptism, joining, conversion, dedication) in the future or before the person was born
- **Possible duplicates:** same name and the same date of birth or phone

A yellow **"members need checking"** box appears on the Membership dashboard and the Members page, with a count for each kind.
Tap **Review them** (or one of the counts) to list just those members, with what's wrong under each name. Open a member and tap
**Correct now**: the form opens on the right page with the field highlighted. The flag only disappears once the detail is corrected.
After an Excel import, the app takes you straight to any new records that need checking. The **Data checks** filter on the Members
page does the same at any time. People see flags only on records they're allowed to edit.

### Bible study groups
**Membership → Bible study groups** holds the list of groups (home cells).

- **New group:** give it a name (for example the area), and if you like a leader, meeting day, time and place.
- Open a group to see its members. **Add people** shows everyone who isn't in a group yet (switch to *Everyone* to move
  someone from another group), with a search box: tick the people and tap **Add**. **Remove** takes someone out of the group.
- **Edit group** renames it (everyone in it moves with it) or changes the leader and meeting details. **Delete group** leaves
  its people without a group; they stay in the register.
- When registering or editing a member, **Bible study group** is a drop-down of these groups.
- The page shows how many active members aren't in any group yet; **See them** opens that list (the Members filter
  *Not in a group*). From a group you can also **Message** its members or **Export** them.
- Clearing the member register keeps the group names, so you don't have to set them up again.

### Membership review (who is still active?)
Admins find it under **Membership → Membership review**.

1. **Start a review** (for example *2027 Membership Review*) and announce it in church. Starting it changes nothing.
2. At the desk, type a name or phone number and tap **Confirm**. Confirming a parent offers to confirm their children too
   (children whose *parent's name* matches). The search clears itself, ready for the next person.
   Up to three admins can confirm at the same time on their own phones: each phone updates every few seconds, and
   the same person can't be confirmed twice. Choose **How** (in person, phone call, home visit, home cell leader) if it's not in person.
3. Members who can't come but are still part of the church can be **Excused** (sick, travelling, away at school…) with a note.
4. The progress card shows how many are done, and **By home cell** shows which groups still need following up.
   Tap **Undo** if someone was confirmed by mistake. It works offline too: confirmations are sent when you're back online.
5. **Close the review** when you're done. Confirmed and excused members stay (or become) Active. Active members who weren't
   confirmed become **Not confirmed**. Members added after the review started are left alone.
6. A yellow notice then shows how many are **Not confirmed**. It stays until an admin deals with them: tap
   **They came** for anyone who turns up later (they become Active), or **Mark all inactive** when you're ready.

**Exporting:** on the review page (and in the *Not confirmed* list) tap **Export not yet confirmed** or **Export the full list**.
It opens the *Membership review* report, where you can switch between Everyone, Not confirmed, Confirmed and Excused, then download Excel or PDF.

Each review is kept under **Past reviews** with its numbers. Admins are reminded on the dashboard when the next review is due:
set how often in **Settings → Church details → Membership review** (every 6 months, every year, every 2 years, or no reminder).

### Children who have turned 13
When a child in the register turns 13, a notice appears on the Membership dashboard, the Members page and the Gallery:
*"2 children have turned 13. Update their details and move them to the Youth Ministry."* Tap **Review** to see them with
their baptism status. **Update details** opens their record on the Church life step, with registration already set to
Adult and ministry to Youth Ministry; check the details and save. **Move** (or **Move all**) just changes the ministry
and registration category. Their parent and dedication details are kept. The notice goes away once they've been moved.
You can also find them any time with the milestone filter *Children aged 13 or over*.

### Gallery
**Gallery** (under Membership) shows every active member as a photo, or their initials if there's no photo yet.
Tap anyone to open their details. Search by name or home cell, show adults or children, one ministry, or only the
people **without a photo** (handy for catching up on photos). At the top, **Birthday celebrants** shows birthdays in the
next 7 days or all of this month, with their age and a WhatsApp greeting button; today's celebrants are highlighted.
Members with no exact date of birth can't appear there; the page tells you how many.

### Bringing in your Google Form responses
1. Open the form's response sheet in Google Sheets → **File → Download → Microsoft Excel (.xlsx)**.
2. In the app: **Members → Import from Excel** → choose the file.
3. Every row is checked. Dates written in different ways (12/04/1985, 3rd March 2001, 1985, "about 60 years") are understood;
   anything the app can't read is kept in that person's notes, so nothing is lost. Typos in the form's answers
   (e.g. "Seperated", "Liberian") are corrected.
4. People already in the register are skipped. So you can download the sheet again later and import it to bring in
   only the new responses.

If an import ever stops part-way (for example *"300 people were saved before the import stopped"*), just import the
same file again: the people already saved are skipped and the rest are added.

New members can also be added straight in the app with **Add member**. *All members (backup)* in the import window
downloads the whole register in the same columns.

## Church Ledger

The ledger replaces the notebook where each service and programme is written down.
Open the **Ledger** side and tap **New entry** (or the **+** button on a phone). Each entry has:

- **Date** and **Activity**: Sunday morning service, Communion Sunday, Tuesday or Wednesday service, naming ceremony, and so on.
  Choose **＋ Add a new type…** at the bottom of the list to add your own (for example *Annual offering climax*);
  it's kept for next time. **Activity types** lets you rename or remove types. Renaming also renames past entries;
  a type that's in use can't be deleted.
- **Title or occasion** (optional), **Sermon by / speaker**, **Officiating minister**, **Theme**, **Scriptures** (one per line) and **Notes**.
- **Name given**, shown for naming ceremonies.
- **Attendance:** Pastors, Elders, Deacons (Dc), Deaconesses (Dns), Brothers and Sisters, which the app adds up as **Adults**,
  then **Children** and the **Total**. If you only have a head count, leave the breakdown empty and type the total.
- **Took the Lord's Supper**, shown for communion services.

Search and filter by activity, year and month; tap an entry to see it in full, edit it, delete it, or **Copy** it to start
the next one with the same activity and minister. **Export** (or **Reports → Church ledger**) downloads the filtered entries
to Excel or PDF. **Analytics** on the Ledger side shows average Sunday attendance by month, how often each activity happened,
who attends, communion participation and who preached.

Entries can be recorded offline; they're sent when you're back online. Deleting an entry or changing the activity types needs a connection.
Admins can clear the ledger under **Settings → Clear data** (the activity types are kept).

## Check-up calls
**Membership → Check-up calls** keeps track of who has been called and how they are.

- Choose the period: **this week**, **this month**, **the last 3 months** or **this year**. The card shows how many were
  reached, tried but not reached, and not called yet, with a bar, and **Calls made, by caller**.
- Tabs: **Not called** (longest since their last call first), **Not reached**, **Reached**, **Need follow-up** and **Everyone**.
  Search, or narrow to a home cell, ministry or title (children are left out unless you switch them on).
- Tap **Call** to phone them: when you come back to the app, the **How did it go?** box is waiting. Choose *Reached*,
  *No answer*, *Switched off*, *Wrong number* or *Call back later*, add a note (how they are, prayer requests) and tick
  **Needs a visit or follow-up** if someone should go and see them. **Log** records a call made from another phone.
- Every member's details have a **Calls** tab with their call history, and a **Log call** button.
- **Message the not reached** sends them an SMS or WhatsApp ("we tried to call you…"). **Export not called** opens the
  *Check-up calls* report (Excel or PDF), where you can switch between Everyone, Not called, Not reached, Reached and Need follow-up.
- It works offline: calls are saved on the phone and sent when it's back online.

## Group messages (SMS and WhatsApp)
**Membership → Messages** (for admins, or anyone given *Send messages to groups*).

1. Choose who it's for: all active members, adults, officers, men, women, youth, birthdays today, people not confirmed
   in the review, people we tried to call but didn't reach, this year's visitors, a ministry or a home cell.
   For any other group, filter the **Members** list (title, age group, birth month…) and tap **Message these N** under it.
   *Not confirmed* lists and the *Check-up calls* page have message buttons too.
2. Write the message or start from a template (service reminder, birthday, we miss you, we tried to call, membership review,
   thanks for visiting). **+ First name** greets each person by name. You see a preview, the number of characters,
   how many SMS each message takes and roughly how many credits it will use.
3. Send it:
   - **SMS** (once set up): sent from the app in one go, under your church's sender name. Use **Send a test** to your own
     phone first. People without a usable mobile number are listed so you know who was missed, and a family sharing
     one phone gets just one SMS.
   - **WhatsApp** (always available, free): the app opens WhatsApp with the message ready for each person in turn.
     Tap send in WhatsApp, come back, and the next person is ready. You can skip anyone or stop at any time.

Every message is kept under **Sent messages**: who sent it, to which group, how many got it, and any failures.
Tap one to see the details or **send it again to the same people**.

### Setting up SMS (admins, once)
SMS in Ghana goes through a provider that charges a few pesewas per message. The app works with **Arkesel**, **mNotify** or **Hubtel**.
1. Open an account with one of them, buy some SMS credit, and register a **sender name** (up to 11 letters, for example
   *COP Anaji*). Approval of the sender name can take a day or two.
2. Copy your API key from the provider's website (for Hubtel: the Client ID and Client Secret).
3. Supabase → **Edge Functions → Deploy a new function**, name it exactly `send-sms`, paste all of
   `supabase/functions/send-sms/index.ts`, and **Deploy**. Leave **Verify JWT** switched **on** for this one.
4. Supabase → **Edge Functions → Secrets** → add:
   - `SMS_PROVIDER` = `arkesel`, `mnotify` or `hubtel`
   - `SMS_API_KEY` = your API key (Arkesel or mNotify), **or** `HUBTEL_CLIENT_ID` and `HUBTEL_CLIENT_SECRET` (Hubtel)
5. In the app: **Settings → Church details → SMS sender name**, type the exact sender name you registered, and save.
6. Open **Messages**: it should say *SMS is set up*. Send a test to your own phone before messaging a whole group.

The API key stays in Supabase and never reaches the phones. If the provider rejects a message (for example, not enough
credit), the app shows its reason and records it under **Sent messages**. Arkesel is the one tested most closely here;
whichever you choose, send a test first.

## Outreach (evangelism, visitors and follow-up)

- **Events:** create one for each outreach (market evangelism, crusade, door-to-door…) with its date and place.
- **People reached:** on a phone, tap **+ → Record someone reached**: name, phone, area, how they responded
  (accepted Christ, wants a visit…), and who will follow up. After saving, **Record the next person** keeps you going.
  This works **without internet** in the field; it's sent when you're back online.
- **Visitors:** first-time visitors to church, with who invited them.
- **Follow-up:** everyone who needs a call or visit, *due now* first. **Log follow-up** records what happened and sets the next date.
- **The journey:** a person reached → **Came to church** (visitor) → **Make member** (moves them into the register
  with their full details). Their first contact, first visit and membership dates are kept, so you can see where members came from.

## Analytics

For admins (or anyone given *See analytics*). Choose a year to see: active members, new members (compared with last year),
people reached, visitors and follow-ups due; members by ministry; age and gender; member types; spiritual milestones
(water baptism, Holy Ghost baptism, communicants, children dedicated); home cells; occupations; month-by-month reached,
visitors and new members; the journey from outreach to membership; each outreach event's results; membership status
(including *Not confirmed*); the latest membership review and which home cells are least confirmed; how complete the register is
(photos, dates of birth, phone numbers, home cells, occupations); birthdays by month; level of education; and marital status.
Hover or tap a bar for its number; **Show the numbers** under a chart gives the table.

## Reports

**Reports** has six asset reports: the asset register, assets by ministry and by location, borrowing history,
disposals and write-offs, and maintenance costs.

- **Filter rows:** type a name, place, status or date to keep only the matching rows.
- **Columns:** tap **Columns** and untick the ones you don't need (for example Serial number or Purchase date).
  Your choice is remembered on that phone or computer, separately for each report. **Reset** brings them all back.
- **Excel:** downloads exactly the rows and columns you see, with a total row, money formatted, and filter buttons on the headings.
- **PDF:** a ready-to-share A4 report with the church logo, the report name, who made it and when, summary boxes
  (rows, total items, total value), the table with totals, page numbers, and lines for "Prepared by" and
  "Checked and approved by" signatures. Wide reports turn sideways (landscape) automatically.
- **Print:** prints the table as it is on screen.

**Filter members** (on the Member register report) narrows the list by any detail taken at registration: occupation
(for example only traders), education, marital status, title, gender, adult or child, age group, ministry, member type,
home cell, status, water baptism, Holy Ghost baptism, communicant, child dedicated, area, hometown and school or organisation.
Each choice shows how many people match. You can combine them (for example *female traders in Anaji North*), and the
Excel and PDF downloads contain only those people, with the filters written at the top of the PDF. The count box on the PDF
is named after what you exported, for example **Traders**, **Female elders**, **Boys** or **Not confirmed members**, instead of "Rows".

People with access to the register also see **Member register**, **Birthdays**, **Visitors**, **People reached** and
**Outreach summary** here, with the same column choice, Excel and PDF.

## Identical items (chairs, tables, cups)

When you add an item with a **Quantity** above 1, choose how to record it:

| Choose | For | What you get |
|---|---|---|
| **One group record** | Identical, everyday items: 100 chairs, 20 tables, cups | One record with a count. Lend any number at a time. |
| **Separate records** | Valuable items: 5 laptops, 4 wireless microphones | One record each, named "Laptop 1", "Laptop 2"… with numbered tags (COP-AEC-0010, 0011…) and their own serial numbers |

- **Cost** is the cost of one item; the app multiplies it by the quantity for the total value.
- **Lending:** choose how many. The app (and the database) won't let you lend more than are available,
  or lend something that is under repair, lost or disposed.
- **Returns:** say how many came back. For the rest, choose "still with the borrower" (they stay on loan)
  or "lost" (removed from the count, with a note). A single item can be marked as returned damaged or not returned.
- **Split group:** when some of a group are broken, moved to another room, or given away, open the item and use
  **Split group**. They become their own record with their own status and location.

## Maintenance

Three tabs:
- **Next services:** everything due, overdue first, with a quick **Log done** button.
- **Schedules:** repeating tasks, e.g. "Oil and filter change, every 3 months" or "Fire extinguisher check, every year".
  When the work is logged against a schedule, the next due date is set automatically
  (31 August + 3 months = 30 November, so month ends are handled). Pause a schedule to stop reminders for a while.
- **History:** every service, with the total spent.

You can also set a one-off "next service due" date when logging work that isn't on a schedule.

## Disposals and write-offs

Setting an item to **Disposed** asks for the date, **how** (sold, donated, scrapped, stolen, returned to supplier, other),
the **reason**, and **who approved it**, plus the amount received if it was sold. All three are required by the database,
so nobody can skip them. Items marked **Lost** get the date automatically, and the reason and approval are optional.

To dispose of only some of a group (e.g. 5 of 100 chairs), open the item and use **Split group** with the status Disposed.
**Reports → Disposals and write-offs** lists them all for the auditors.

## Activity (change history)

Every change is recorded automatically: who did it, when, and what changed (e.g. "Quantity: 100 → 95").
- Open **Activity** in the menu to see everything, search it, filter by type, or download it to Excel.
- Open any item and expand **Change history** to see just that item.
- Entries are written by the database itself and can't be edited or deleted by anyone, including admins.
- Viewers (e.g. auditors) can see it too. Changes to users are visible to admins only.

## Working offline

After the app has been opened once with internet on a phone or computer, it keeps working without internet:
- It opens and shows the data saved the last time it was online. A yellow banner says you're offline.
- You can still **add and edit items, lend, record returns and log maintenance**, and on the Membership side
  **add or edit members, record people reached, visitors and follow-ups, and create outreach events**. These are kept on the device
  and sent automatically when the connection comes back (or tap **Send now**).
- Things that need the internet are greyed out: photos, importing, splitting, deleting, schedules, users,
  church settings and the change history. If the connection drops just as you save a record with a photo, the record
  is still kept and the app tells you to add the photo again when you're back online.
- If a change made offline can't be saved when it's sent (for example, someone else lent the last chairs
  in the meantime), a red banner lets you review it.
- **Sign out** clears the saved data from the device. If there are unsent changes, the app warns you first.

Offline works on the real GitHub Pages link (https), not when opening `index.html` straight from your computer.

## Notifications

Once a day, at the time an admin chooses, each phone that has notifications turned on gets **one short summary**,
only when something needs attention, for example:

> **3 things need attention (1 overdue)**
> • Generator: Oil change, due tomorrow
> • 20 × Plastic chairs from Youth ministry, 1 day overdue
> • Mixer servicing, due in 14 days

People who can see the member register also hear about **children who have turned 13**, so they can be moved to the
Youth Ministry:

> **2 children have turned 13**
> • Kofi Owusu turns 13 today: move to the Youth Ministry
> • Ama Mensah turned 13 on 13 November: move to the Youth Ministry

This comes on their 13th birthday, then once a week until they've been moved (tapping it opens Members, where the
**Review** button is). Users who can only see assets never get these.

**Birthdays today:** each morning, people who can see the register also get a separate notification, for example
*🎂 2 birthdays today: Ama Mensah (36), Kofi Owusu (41)*. Tapping it opens the app with a **Birthdays today** list, each
person with a **WhatsApp** greeting ready to send and a **Call** button (and, for those who can send messages, **Send one
greeting to all**). The same list opens from **Send greetings** on the dashboard's birthday card.

Tapping it opens the right page in the app. To avoid nagging, an item is mentioned on the early-warning day
(the "maintenance reminder" days set in Settings), the day before, the day itself, then 1, 3 and 7 days late, and weekly after that.

**Each person turns it on for their own phone:** **More → Settings → Notifications → Turn on notifications for this device**,
then tap **Allow**. They can switch maintenance, loans, children who have turned 13 and birthdays today on or off, and **Send a test**.

- **Android:** works in Chrome. Installing the app first ("Install app" in Settings or the browser menu) is recommended.
- **iPhone / iPad:** add the app to the Home Screen first (Safari → Share → **Add to Home Screen**), open it from the new icon,
  then turn notifications on. This is an Apple rule (iOS 16.4 or later).
- Admins can tap **Send today's reminders now** to try it straight away. The last run and how many devices it reached are shown there.

## QR code labels

Every item can have a small sticker with a QR code, its name, its asset tag and the church name.
No database changes are needed for this: just upload the new `index.html` and `sw.js`.

**Printing labels**
1. **Assets → Print labels** (or open one item → **Print label**).
2. Tick the items you want. Search helps when the list is long.
3. Choose the **label sheet**. The label size is printed on the packet:
   - A4 sticker sheet, 24 labels (70 × 37 mm), the common one sold in Ghana (default)
   - Avery L7160 / L7159 / L7163 / L7651
   - Plain A4 paper with cut lines, to cut out and stick on with clear tape
4. **Copies**: e.g. 2 labels per item (one on the item, one on its box).
   **Start at label**: if a sheet is half used, start at the first empty label (e.g. 13) so no stickers are wasted.
5. Tap **Print**. In the print window, set **Scale 100%** (or "Actual size") and **Margins: None**.

Print one page on **plain paper first** and hold it against a sticker sheet to check it lines up.

If some items have no asset tag, the app offers **Give them tags**: it numbers them for you (e.g. COP-AEC-0005, 0006…),
skipping numbers already used. The QR code works without a tag, but a printed number helps when no phone is handy.

**Scanning a label**
- In the app: tap the **scan** button (top bar on phones, or Assets → **Scan**, or the **+** button → Scan a label),
  point the camera at the label, and the item opens. You can also type the asset tag if the camera can't read it.
- With the phone's normal camera app: the QR code is a link to the item. It opens the app at that item (after signing in).
- Scanning works offline too, using the data saved on the phone.

Tip: stick labels where they won't be scratched or washed (under a chair seat, the back of a speaker),
and don't cover them with shiny tape that reflects light.

## The assistant
Open **Assistant** in the menu. Type a question or describe what to add, or tap the picture button to attach a photo
(for example a page of the service notebook or a handwritten list of new members). Examples:
- "Add a new member: Kwame Mensah, born 3 May 1990, phone 0244123456, Men's Ministry"
- "Record this service from the photo" (with a photo of the notebook page)
- "Add 50 plastic chairs and 2 speakers to the main auditorium"
- "Who has a birthday this week?" · "List the phone numbers of the elders" · "Average Sunday attendance last month?"

It fills in each new record as a card. **Nothing is saved until you tap Save** on the card (or **Check in the form** to review
and change it first). It can only see and add what that person's access allows. Answers come from your records; check
anything important. The conversation is kept on that device until you tap **New chat**.

### Setting up the assistant (admin, once)
The assistant works with any one of three AI services. **Mistral is free, needs no card and can read photos**, so start there.

1. **Get a free key** (pick one):
   - **Mistral** (recommended): go to https://console.mistral.ai, sign up, verify your phone number, choose the free plan,
     then **API Keys → Create new key**. Copy it.
   - **Groq**: https://console.groq.com → **API Keys → Create API Key**. Free and very fast, but it can't read photos.
   - **Google Gemini**: https://aistudio.google.com → **Get API key**. If the project shows **Restricted**, Google requires billing.
2. **Privacy:** free plans may let the company use what you send to improve its AI. Members' names, birthdays and phone numbers
   go to the service when you ask about them. In the service's settings, switch off any option that shares your data for
   training, or use a paid plan if your assembly prefers.
3. Supabase → **Edge Functions → Deploy a new function → Via editor**. Name it exactly **assistant**, paste
   `for-supabase/assistant-index.ts`, and **Deploy** (leave "Verify JWT" on). If it already exists, open it → **Code**, paste, **Deploy**.
4. Supabase → **Edge Functions → Secrets**: add **one** of `MISTRAL_API_KEY`, `GROQ_API_KEY` or `GEMINI_API_KEY` with your key.
   Optional: `AI_MODEL` to use a different model of that service.
5. In the app, tap **Refresh**, open **Assistant** and ask something, e.g. "How many members do we have?"

## Refreshing the app
Tap the **refresh** button (two curved arrows) at the top of the screen on a phone, or next to your name at the bottom of the menu on a computer. It:
- sends any changes saved on this device while you were offline,
- fetches the latest records from everyone else, and
- loads a new version of the app if one has been published (the page reloads by itself).

The app also refreshes by itself when you come back to it after a couple of minutes away.

## Seeing your password as you type

Every password box (sign in, create account, setting a new password, and **Settings → Change password**) has an
**eye** button on the right. Tap it to show what you've typed, and again to hide it.

## Leaving the app
On a phone, the **back button** first closes whatever is open (a window, a menu), then returns to the dashboard. Pressing
back on the dashboard asks **Exit the app?** so you don't leave by accident. If changes made offline are still waiting
to be sent, it says so (they're kept on the phone and sent next time you open the app online).

## Using it on a phone

- **Bottom tabs** for Home and Assets, then Members and Outreach for people who use them (otherwise Loans and Service); **More** opens everything else.
- The round **+** button opens quick actions: add an item, lend, record a return, log maintenance, new schedule, import.
- Lists become easy-to-tap cards. **Filter** on the Assets page opens the filters only when you need them.
- In long forms, **Save** and **Cancel** stay visible at the bottom of the screen.
- Overdue loans have **Call** and **WhatsApp** buttons. WhatsApp opens with a polite reminder already written.
  Numbers starting with 0 get the country code from your currency (GHS → +233).
- Phone photos are made smaller (sharp, about 1600 px) before uploading, so they upload quickly on mobile data.
- When you come back to the app after a few minutes, it refreshes by itself.

## Clearing data and starting again (admins only)

**Settings → Clear data and start again** removes records for everyone, for example after testing,
or to start a fresh register. You choose what to clear:
- **Assets, loans and maintenance** (with their photos), and optionally **the lists** (categories, locations, ministries)
- **Members, visitors and outreach** (with their photos)
- **The change history**

Users and their access, church details, daily reminders and notification settings are always kept, so nobody is locked out.
Download the Excel copies offered in the window first, then type **DELETE** to confirm. The database itself checks that
only an admin can do this, and keeps one entry in the change history saying who cleared the data and when.
**It cannot be undone.**

## Settings page

- **Appearance:** Light, Dark, or Match device. Saved per device.
  The moon or sun button at the bottom of the menu switches quickly.
- **My account:** your name and changing your password.
- **Church details** (admins): church name, assembly, currency, and how many days ahead
  maintenance reminders start. These apply for everyone.

---

## Brand-new install

1. Supabase → **SQL Editor** → run `setup.sql`.
2. Make the sign-in changes in step 2 above.
3. Copy your **Project URL** (Project Settings → Data API) and **anon public** or **publishable** key
   (Project Settings → API Keys) into `config.js`. Never use the `service_role` or `secret` key.
4. Upload `index.html`, `config.js`, `sw.js`, `manifest.webmanifest` and all the `.png` files to a GitHub repository,
   then turn on **Settings → Pages** (branch **main**, folder **/ (root)**).
5. In Supabase, set **Authentication → URL Configuration → Site URL** to your GitHub Pages link.
6. Open the app, tap **Create account**, and sign up. The first person to sign up becomes the admin.

## Tips
- **Adding many items at once:** Assets → **Import from Excel**. Download the template, fill it in,
  and upload it. Every row is checked before anything is saved.
- **On a phone:** open the link and use "Add to Home Screen" (or "Install app") so it opens like an app, even offline.
- **Keep history:** instead of deleting an item you no longer have, set its status to "Disposed".
- **Asset tags:** give each item a number (e.g. `COP-AEC-0001`) and stick a QR label on it (see QR code labels above).
- **Is the key in config.js safe to publish?** Yes. It only lets the app talk to Supabase, and
  the database refuses everything unless the person signed in has been invited.
