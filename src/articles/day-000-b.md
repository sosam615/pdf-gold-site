=====
title: How to Remove Metadata From a PDF Before Sharing
description: PDFs carry hidden author, title and software details. Learn how to remove PDF metadata before you share a file, free on Windows with Gold PDF.
topic: redaction
date: 2026-10-18
modified: 2026-12-28
faq: What metadata does a PDF contain? || Common fields are title, author, subject, keywords, creator application, producer and creation or modification dates, plus optional XMP data.
faq: Does removing metadata change how the PDF looks? || No. It only clears the hidden information fields.
faq: Is metadata removed when I redact? || In Gold PDF, saving a document with redactions also clears metadata automatically.
---
To remove metadata from a PDF, clear its hidden title, author, subject, keywords and XMP fields before sharing. In Gold PDF, open the file, choose **Protect → Remove metadata** and save; the document looks identical but the hidden details are gone.

## Quick steps
1. Open the PDF in Gold PDF.
2. Open the **Protect** tab and click **Remove metadata**.
3. Save with Ctrl+Shift+S as a new file.
4. Reopen it and check the document properties.

## Why metadata matters
A PDF often remembers who wrote it, what software made it, and when. A contract exported from a word processor may carry an employee's name, an internal project title or a previous file name. When privacy or negotiation matters, clear it.

| Field | Can reveal |
|---|---|
| Author | Person's or company's name |
| Title | Internal project names |
| Creator / Producer | Software and version |
| Dates | When the document was created or changed |
| XMP | Extended or older descriptive data |

## What it does not change
Metadata removal does not edit visible text. If a name appears on the page, redact it. See [how to redact a PDF so it cannot be undone](/articles/how-to-redact-a-pdf-so-it-cannot-be-undone/).

## Where else a PDF hides information
The fields in the table above are only the start. A PDF can carry more than one copy of the same details, and clearing one place does not clear the others.

| Place | Example of what it holds | How to check |
|---|---|---|
| Document properties | Title, author, subject, keywords | Open the file's properties and read each field |
| XMP metadata | A second, extended copy of title, author and software | Cleared together with the fields above by **Remove metadata** |
| Comments and sticky notes | Reviewer names and internal remarks | Scroll the pages with comments visible |
| Bookmarks | Section titles with project or client names | Open the bookmarks panel |
| Form fields | Pre-filled names, addresses, dates | Click through the fields on each page |
| File name | "Acme-salary-review-final.pdf" | Look at it before you attach it |

Metadata is invisible when you read the page, which is exactly why people forget it. Someone who receives your file can open its properties in any viewer and see the author's name and the program that produced the document.

## A worked example: sending a quote to a new client
Imagine you wrote a quote in a word processor at work, saved it as a PDF and now want to send it to a client who is comparing suppliers. The file's title is still "Quote draft v3 - lowest we can go", and the author field holds your colleague's full name.

1. Open the PDF in Gold PDF and press **Ctrl+Shift+S** to save a copy named "Quote-2026-114.pdf". Your working file stays untouched.
2. Open the **Protect** tab and click **Remove metadata**.
3. Scroll through the pages and look for comments or sticky notes. Delete any that are internal, such as "check margin with Dan".
4. Save the copy with Ctrl+S.
5. Close the file and reopen it. Open the document properties. The title and author should be empty.
6. Check the file name once more. The new name carries only the quote number.

The page looks identical before and after. The difference is what a curious recipient finds when they look behind it.

## Metadata is not the same as redaction
Clearing metadata and redacting are two separate jobs, and a safe share often needs both.

- **Remove metadata** clears the hidden information fields. It does not touch what is written on the pages.
- **Redact** (**R**) removes text and images you mark on the page, and Gold PDF also clears metadata when it saves a file with redactions.
- **Edit text** (**E**) changes visible wording, such as replacing a name, but it does not clear metadata by itself.

If your file has visible secrets as well as hidden ones, redact first and read [how to check if a PDF redaction is secure](/articles/how-to-check-if-a-pdf-redaction-is-secure/) before you send it.

## What to look for in common documents
Different kinds of files tend to leak different details. The table below lists what is worth a second look before each type of document leaves your hands.

| Document | Hidden detail that often slips through | What to do |
|---|---|---|
| Contract or offer | A title such as "draft - do not send" and the drafter's name | Remove metadata, delete internal comments |
| CV or job application | An old file name or the name of a previous employer's template | Remove metadata, rename the file |
| Quote or price list | An internal title that hints at margins or a floor price | Remove metadata, check the bookmarks |
| Report for a client | Reviewer names in comments and a working project code name | Remove metadata, delete comments, check bookmarks |
| Scanned letter | The scanner or app name in the producer field | Usually harmless, but clear it if you prefer |
| Filled form | Earlier answers saved in fields you did not fill this time | Click through every field before you save |

Not every field is sensitive. The program that produced a file rarely matters to anyone. Names, internal titles and dates are the fields that cause trouble, because they can show who worked on a document, what it was really called and how long it sat in a drawer before it was sent.

## Make it part of a sharing routine
Metadata is easy to forget because nothing on the page reminds you of it. A short routine that you follow every time is more reliable than remembering to check when a file feels important.

1. **Finish the content first.** Edit, redact and sign before you clear metadata. Some programs add details again when they save, so clearing at the end catches everything.
2. **Save a sharing copy.** Use Ctrl+Shift+S and give the copy a neutral name, such as a reference number. Keep your working file for yourself.
3. **Clear the hidden fields.** Open the **Protect** tab, click **Remove metadata** and save.
4. **Look behind the page.** Check comments, bookmarks and form fields, as listed in the table above. The wider checklist is in [how to remove hidden data from a PDF](/articles/how-to-remove-hidden-data-from-a-pdf/).
5. **Reopen and read the properties.** Close the copy, open it again and look at the document properties. Empty title and author fields mean the step worked.
6. **Send only the checked copy.** Attach the file you just reopened, not a different version from your downloads folder.

The routine takes a minute or two. It matters most for files that go outside your organisation, such as offers to clients, documents for a court or a public office, and anything you post online.

## When metadata is useful to keep
Clearing metadata is not always the right choice. Inside a team, an accurate title and author help people find files in search and tell versions apart. Some archives and publishing systems read the title field to label a document, so an empty title can make a file harder to find later. Organisations that file documents for records may also have their own rules about what has to stay.

A practical middle way is to keep your internal files as they are and clear metadata only on the copies you send out. If you want a helpful title on a shared file, set a neutral one in your word processor before you export, such as "Quote 2026-114", so the title describes the document rather than its history.

## What stays in the file after you remove metadata
Removing metadata is a narrow job, and it helps to know where it stops. In Gold PDF it empties the title, author, subject and keywords, deletes the document's XMP block, and replaces the names of the creating programs with "Gold PDF". Some other details are outside its reach.

| Detail | Removed? | What to do about it |
|---|---|---|
| Title, author, subject, keywords | Yes | Reopen the saved copy and check the properties |
| Document-level XMP | Yes | Nothing more is needed |
| Name of the original software | Replaced | The file now names Gold PDF instead |
| Creation and modification dates | Do not count on it | Check the dates in another viewer if they matter |
| Text, headers and footers | No | Edit or redact them on the page |
| Comments and bookmarks | No | Review them separately |
| File name and folder dates | No | Rename the copy before you send it |

Dates deserve a moment of thought. A creation date can show that a "new" proposal was written a year ago. If that would be a problem, look at the dates in the finished copy before it leaves your computer. One practical answer is to export a fresh PDF from the source document, then clear the metadata on that.

## How to edit metadata instead of deleting it
Sometimes you want to correct a field, not empty it. A report may carry the title of the template it was built from, or the author field may name a colleague who left. Replacing the text is better than leaving a blank when the file will be published, because some viewers and search engines show the title to readers.

1. Open a copy of the PDF in Gold PDF and open the document properties.
2. Change the title to something a stranger would understand, such as "Visitor Parking Guide 2026".
3. Put the organisation in the author field, or leave it empty.
4. Remove keywords that were meant for internal use.
5. Save, reopen the file and read the fields again.

If the old values are sensitive, use **Remove metadata** and save first, then add the new title. That way the separate XMP copy is cleared as well, and an old title does not survive there while the visible field looks correct.

## A second example: publishing a report on a website
A small charity wants to post its annual report. The layout came from a volunteer, whose full name is in the author field, and the title still says "Template 2023 copy 2".

The office manager saves a copy, removes the metadata and saves again. Then she opens the document properties, types "Annual Report 2026" as the title and enters the charity's name as the author. She checks the bookmarks, finds one called "Budget - ask Tom" and goes back to the source document to fix it before exporting again. That means repeating the metadata step on the new export, which takes a minute.

Finally, she opens the finished copy in a different PDF viewer and reads the properties there. A second program is a useful check, because it may show fields that the first one does not list. Only then does she upload the file. Once a document is public, other people may already have downloaded it, so a later correction cannot call the first version back.

## Good sharing habits
- Remove metadata, then send the saved copy — never the original.
- Remove hidden comments and form data you do not need.
- Password protect when emailing: [how to password protect a PDF for free](/articles/how-to-password-protect-a-pdf-for-free/).

> **Common mistakes**
> - Assuming "Print to PDF" removes everything.
> - Clearing metadata but leaving a name in the page footer.
> - Forgetting that file names themselves can leak information.
=====
title: How to Edit Text in a PDF for Free
description: Edit the words already inside a PDF for free on Windows: click a line, retype it, save. Offline, no account and no watermark with Gold PDF.
topic: editing
date: 2026-10-18
modified: 2026-12-08
faq: Can I edit existing text in a PDF for free? || Yes. In Gold PDF choose Edit text, click a line and type the new words; it matches size and colour.
faq: Will the layout change? || The new text is placed in the same position with the same size and colour. Much longer text may need manual adjustment.
faq: Can I edit a scanned PDF? || Yes, after running Recognize text (OCR).
---
To edit text in a PDF for free, open it in Gold PDF, press E for **Edit text**, click the line you want to change and retype it. Save with Ctrl+S. Gold PDF keeps the size and colour, and the old words are removed from the saved file.

## Quick steps
1. Open the PDF (drag it onto the window).
2. Press **E**. Dotted boxes appear around each line of text.
3. Click a line, type the new text and press Enter.
4. Save with Ctrl+S, or Save as to keep the original.

## What you can and cannot change
- You can change words, numbers, dates and names line by line.
- Lines are edited as whole lines, so retype the full line.
- Rotated text is not editable; rotate the page back first.
- Scanned pages need OCR first. See [how to OCR a scanned PDF for free](/articles/how-to-ocr-a-scanned-pdf-for-free/).

## How it works
Gold PDF reads the text of each page, covers the old line with the page's own background colour, and places your new text at the same position, size and colour. On save, edited pages are rebuilt so the old words cannot be recovered, and the page remains searchable.

## Which tool to use for which change
Not every change to a PDF is a text edit. Picking the right tool first saves time and keeps the page tidy.

| What you want to do | Tool | Notes |
|---|---|---|
| Fix a typo, date, name or number already on the page | Edit text (E) | Retype the whole line |
| Add a sentence where there was none | Text tool (T) | Place it anywhere, choose size and colour |
| Remove confidential text for good | Redact (R) | The page is rebuilt without it on save |
| Hide a stray mark on a printout copy | Whiteout | Only covers; not for anything sensitive |
| Change a scanned page | OCR (Ctrl+Shift+O), then E | English and Hebrew are bundled |
| Change wording across many pages | Gold AI | Uses your own API key |

The most common confusion is between editing and removing. If the goal is that nobody can ever read the old words, use Redact, explained in [how to redact a PDF so it cannot be undone](/articles/how-to-redact-a-pdf-so-it-cannot-be-undone/).

## Keeping edits neat
Edit text works line by line, which suits short corrections best. A few habits keep the result looking as if it was always there:

- **Keep the length similar.** A replacement of roughly the same number of characters fits the gap. If the new wording is much longer, split it: shorten this line and add the rest with the Text tool on an empty line below.
- **Retype the whole line.** Because the line is replaced as a unit, type every word on it, not only the one that changed. Read it back once before pressing Enter.
- **Zoom in.** At 150% or more you can see whether the new line sits on the same baseline as its neighbours.
- **Check paragraphs.** PDFs do not reflow text like a word processor. If you add words to one line, the next line will not move down by itself.
- **Look at numbers in tables.** A total in a table is often a separate line from its label. Edit it on its own, then check that any other figure that depends on it still adds up.

## A worked example: correcting a CV
Say you exported your CV to PDF, sent it to a friend for a check, and the original Word file is on another computer. Two things need fixing: a phone number with a wrong digit and a job title that should read "Senior Analyst".

1. Open the PDF in Gold PDF and use Save as (Ctrl+Shift+S) to make "cv-updated.pdf".
2. Press **E**. Dotted boxes appear around each line.
3. Click the line with the phone number, retype the full line with the correct digit and press Enter.
4. Click the job title line, type "Senior Analyst" and the dates exactly as they were, and press Enter.
5. Zoom in and compare both lines with the surrounding text.
6. Press Ctrl+S. Reopen the file and press Ctrl+F for the old phone number. There are no results, because the old line is gone from the saved page.

That last check matters if you are sending the file to several employers: you do not want an older number still sitting in the text layer.

## When a line will not edit the way you expect
Most surprises come from how the PDF was made, not from anything you did. This table covers the usual ones.

| What you see | Likely reason | What to try |
|---|---|---|
| No dotted boxes appear after pressing E | The page is a picture, such as a scan or photo | Run Recognize text (Ctrl+Shift+O), then press E again |
| A word you can see has no box around it | It is part of a logo, image or drawing | Treat it as a picture: cover it and add new text, or ask for the source file |
| One sentence is split into several boxes | The file stores it as separate pieces | Edit each piece, keeping the spacing in mind |
| The new letters look slightly different | The original font is unusual | Compare with the lines around it at high zoom |
| The line cannot be edited on a sideways page | Rotated text is not editable | Turn the page upright first |

If you need to rewrite several paragraphs, move sections around or change the whole design, a PDF editor is the wrong place to do it. Find the word processor or design file that produced the PDF, make the changes there and export again. Line-by-line editing is meant for corrections.

## Another example: updating an event notice
A club secretary has a one-page PDF notice for the annual meeting. The venue has changed, the start time has moved from 18:00 to 19:00, and nobody can find the file it was made from.

1. Open the notice and press **Ctrl+Shift+S** to save "meeting-notice-updated.pdf".
2. Press **Ctrl+F** and search for the old venue name. It appears twice, in the heading area and in the directions.
3. Press **E**, click the first line that names the old venue and retype it in full with the new one. Repeat for the second.
4. Search for "18:00" and change that line to 19:00.
5. Read the whole page once. A line saying "doors open at 17:30" no longer makes sense, so it becomes 18:30.
6. Save, reopen the file and search again for the old venue and time.

Step 5 is the one people skip. Search finds the words you thought of, while reading the page finds the ones you did not, such as a door time, a parking hint or a map caption that still points to the old address.

## Check the result before you send it
A short check takes a minute and catches most problems:

- **Reopen the saved copy.** Judge the file you will send, not the one still on screen.
- **Search for the old wording.** Any match is either a line you missed or a place where the same words appear on purpose.
- **Zoom in on each changed line.** Look for overlap with neighbouring text, table borders and pictures.
- **View it on a second device** if the document matters, since a phone screen makes spacing problems easy to notice in a different way.
- **Mind signed documents.** Changing a file after it was signed can invalidate a digital signature, and altering an agreed document without the other side knowing is not acceptable. Send a new version and have it signed again.

For smaller, specific jobs there are separate guides: [how to correct a typo in a PDF](/articles/how-to-correct-a-typo-in-a-pdf/), [how to change a date in a PDF](/articles/how-to-change-a-date-in-a-pdf/) and [how to undo changes in a PDF editor](/articles/how-to-undo-changes-in-a-pdf-editor/).

## Other ways to change a PDF
- Add new text anywhere with the Text tool (T).
- Highlight, draw, add images and signatures from the Annotate tab.
- Use Gold AI to propose changes across a whole document: [how to edit a PDF using AI](/articles/how-to-edit-a-pdf-using-ai/).

> **Common mistakes**
> - Editing a scan without running OCR.
> - Making the new text much longer than the old so it overlaps nearby lines.
> - Overwriting the original instead of using Save as.

Quick overview: [Edit text in a PDF](/edit-pdf-text/).
=====
title: How to Change a Price in a PDF
description: Change a price, number or total in a PDF without breaking the layout. Step-by-step for free on Windows, plus a note on honest use.
topic: editing
date: 2026-10-18
modified: 2026-12-24
faq: How do I change a number in a PDF? || Use Edit text: click the line containing the number and retype it.
faq: Can I change a price in a scanned invoice? || Yes, run Recognize text first and then edit the recognised line.
faq: Is it okay to edit a PDF invoice? || Only edit documents you own or are authorised to change, and keep the original. Altering documents to deceive is illegal in many places.
---
To change a price in a PDF, open it in Gold PDF, press E, click the line with the price and type the new amount. The new number takes the same size and colour as the old one, and the saved PDF contains the updated value.

## Quick steps
1. Open the PDF in Gold PDF.
2. Press **E** and click the line that contains the price.
3. Retype the whole line, for example "Design fee: $5,200.00".
4. Check totals that depend on it, and edit those lines too.
5. Save a copy with Ctrl+Shift+S.

## Keep related numbers consistent
A price usually appears in several places: line items, subtotal, tax and total. Search with Ctrl+F for the old amount to find every occurrence, then change each one so the document adds up.

## Scanned invoices
If the invoice is an image, press **Recognize text** (Ctrl+Shift+O) first. Gold PDF reads the lines, and you can edit them like normal text. Check each recognised number — OCR can misread digits on poor scans.

The digits most often confused on a weak scan are easy to predict, so check these first:

| Printed | Sometimes read as | How to spot it |
|---|---|---|
| 0 | O or D | A letter inside a number, e.g. "1,2O0" |
| 1 | l or I | A thin vertical stroke that searches as a letter |
| 5 | S | "$S00" instead of "$500" |
| 8 | B or 3 | Totals that no longer add up |
| , and . | swapped or dropped | "1.200,00" vs "1,200.00", or a missing separator |

A quick way to catch these is to add up the recognised line items on a calculator and compare the result with the recognised total. If they differ, one of the digits was misread.

## Keep the layout intact
The new price takes the font size and colour of the old one, but its length can still change the line. A few habits keep the page tidy:

- **Keep the format.** If the document writes "1,250.00", write "1,980.00", not "1980". Matching separators and decimals keeps columns aligned.
- **Watch right-aligned columns.** Prices in a table are often aligned on the right edge. If the new amount has more digits than the old one, check that it does not run into the column border or the next cell.
- **Retype the whole line.** Clicking a line and retyping all of it, including the label, gives cleaner results than trying to change one digit in the middle.
- **Zoom in before saving.** At 200% you can see whether a digit sits slightly higher or lower than its neighbours.
- **Check currency symbols.** Symbols such as €, £ or ₪ should come out the same way they went in; if one looks different, retype it.

## Prices that appear in more than one form
Some documents carry the same amount in different shapes. A quote might say "$12,000.00" in the table and "twelve thousand dollars" in the terms, or show a monthly figure that is a twelfth of the yearly one. Ctrl+F only finds exact text, so search for each version separately: the number with and without separators, the words, and any derived amounts such as tax, deposit or instalments. Read the page once more from top to bottom before saving; a total that is right in the table but wrong in a sentence is the most common leftover.

## A short example
A designer sent a client a quote for $4,800 and then agreed to add a second round of revisions for $400. Instead of rebuilding the quote in a word processor, they open the PDF in Gold PDF and save a copy named "Quote v2.pdf". They press **E**, click the "Revisions" line and retype it as "Revisions (2 rounds): $1,200.00". Ctrl+F for "4,800" finds the subtotal and the total in the summary box, and a search for "1,200" finds the 25% deposit line, which needs to become $1,300. The subtotal and total become "$5,200.00". After saving, they reopen the file, add the line items on a calculator, and the numbers match.

## What happens to the old price in the file
Changing what you see and removing what was there are two different things. With secure saving switched on, which is the default in Gold PDF, every page that contains an edited line is rebuilt when you save, so the old amount is removed rather than hidden. The rest of the text on that page stays searchable.

If secure saving has been turned off in Settings, the edited line is only covered, and the old price may still be found by search or copy and paste. The same applies if you use plain Whiteout and type a new number on top. A client who copies that line into an email could see the earlier figure, which is awkward in a negotiation. The safe order is simple: use **Edit text** (**E**), leave secure saving on, and test the saved file as described below.

Remember that a PDF can repeat the price outside the visible page. The file name ("Quote 4800.pdf") and the document title are two common places. Rename the copy, and see [how to remove metadata from a PDF before sharing](/articles/how-to-remove-metadata-from-a-pdf-before-sharing/) if the title or other properties need clearing.

## Recalculate before you type
PDF editors treat a price as text. Nothing on the page updates by itself, so do the arithmetic first and write down every new figure. This is a quote in which one item changes from $1,500 to $1,750 and the tax is 10%:

| Line | Old figure | New figure | How to get it |
|---|---|---|---|
| Installation | $1,500.00 | $1,750.00 | The agreed change |
| Other items | $2,500.00 | $2,500.00 | Not affected |
| Subtotal | $4,000.00 | $4,250.00 | Add the items |
| Tax (10%) | $400.00 | $425.00 | Subtotal × 0.10 |
| Total | $4,400.00 | $4,675.00 | Subtotal + tax |
| Deposit (50%) | $2,200.00 | $2,337.50 | Total × 0.50 |

One changed item produced five new figures. Tick each row off as you edit it. If a deposit has already been paid, do not change that line; leave it as paid and adjust the balance due instead.

## Raising every price in a price list
A price list or menu is a different job from a quote, because twenty or thirty numbers change at once and there is no total to warn you about a mistake. Work from a written list instead of calculating as you type.

Make a small table in a spreadsheet with the item, the old price, the exact new price and the rounded price you will print. For a 6% increase it might start like this:

| Item | Old price | Old × 1.06 | Printed price |
|---|---|---|---|
| Haircut | $35.00 | $37.10 | $37.00 |
| Color | $80.00 | $84.80 | $85.00 |
| Blow-dry | $22.00 | $23.32 | $23.50 |
| Treatment | $45.00 | $47.70 | $48.00 |

Decide on the rounding rule before you start, for example to the nearest half dollar, and use it for every row. Then edit the PDF one column at a time, from top to bottom, and tick off each row in the spreadsheet. When you reach the end, read the new prices aloud from the PDF while you look at the spreadsheet. Two rows that were swapped are easy to miss on screen and easy to hear.

If most of the document changes, or if items are being added and removed as well, go back to the original word processor or design file and export a new PDF. Editing the PDF is quickest when the layout stays the same and only the numbers move.

## Showing a discount next to the old price
Sometimes the old price should stay visible, because the customer is meant to see the saving. In that case do not edit the number. Draw a line through it with the strikethrough tool, then press **T** and type the new price beside it, in the same size.

Check three things before you send it:

- **There is room.** If the column is too narrow for two prices, put the new one directly below the old one.
- **The total uses the new price.** The struck-out figure is only for show and must not be added up.
- **The end date is there.** If the offer is limited, type the last day next to the price, so an old copy of the file does not cause an argument later.

This is the opposite of removing a price. A struck-out number is still in the file, and anyone can search for it or copy it. Use it only when you are happy for the reader to know the earlier figure.

## Prices in another currency or number format
Changing the currency means more than swapping the symbol. Countries write the same amount in different ways, and a separator in the wrong place can turn one thousand into one.

| Style | Example |
|---|---|
| Comma for thousands, point for decimals | 1,250.00 |
| Point for thousands, comma for decimals | 1.250,00 |
| Space for thousands, comma for decimals | 1 250,00 |

Follow the style that the document already uses. If you are preparing a version for a customer abroad, change every amount on the page to one style, including amounts inside sentences. Add the three-letter code, such as USD, CAD or EUR, at least once near the total, because the $ sign is used by several countries. If you converted the amount, write the exchange rate and its date in a short note, so both sides can see how you reached the figure.

## Check the saved copy
Close the file, open the saved copy again and go through these tests before you send it:

1. Press Ctrl+F and search for each old figure. Every result should be one you meant to keep.
2. Search for each new figure and confirm that it appears where you expect.
3. Copy the edited lines into Notepad. You should see only the new amounts.
4. Add up the items on a calculator and compare the result with the total.
5. Look at the price column at 200% for digits that are out of line.
6. If the file is a revised version, check that the date and version number say so.

If your document is an invoice with several columns, [how to edit a PDF invoice without changing layout](/articles/how-to-edit-a-pdf-invoice-without-changing-layout/) covers alignment in more detail. When the validity date moves along with the price, follow [how to change a date in a PDF](/articles/how-to-change-a-date-in-a-pdf/).

## Use this responsibly
Correcting your own quote or fixing a typo is normal. Changing someone else's invoice to mislead is fraud in many places. Keep the original file, and use Save as for the edited copy.

> **Common mistakes**
> - Changing the price but not the total.
> - Editing a low-resolution scan without checking recognised digits.
> - Replacing the original file.

Related: [how to edit text in a PDF for free](/articles/how-to-edit-text-in-a-pdf-for-free/).
=====
title: How to Edit a PDF Without A
description: Edit a PDF without A: change text, add notes, redact, OCR and sign — free on Windows, offline, with Gold PDF as an alternative.
topic: editing
date: 2026-10-18
modified: 2026-12-20
faq: Can I edit a PDF without A? || Yes. Several editors do it; Gold PDF is a free Windows option that edits text, redacts, runs OCR and signs.
faq: Do I need a subscription? || Not for Gold PDF, which is free with no account or watermark.
faq: What can free editors usually not do? || Many free editors lack real text editing, true redaction or offline OCR; check each feature before choosing.
---
You can edit a PDF without A by using another editor. Gold PDF is a free Windows editor that changes the text inside a PDF, redacts, recognises scanned text, fills forms and signs — offline, with no account or watermark.

## What most people need
| Task | How in Gold PDF |
|---|---|
| Change a word or number | Edit text (E) |
| Add a note | Text tool (T) |
| Hide a secret | Redact (R) |
| Read a scan | Recognize text (Ctrl+Shift+O) |
| Sign | Signatures button |
| Reorder pages | Drag thumbnails |

## Quick steps
1. Install Gold PDF and open your PDF.
2. Use the ribbon tabs, or press Ctrl+K to search any command.
3. Save with Ctrl+S; use Save as to keep the original.

## Choosing an alternative
Check these before you commit: Does it edit existing text or only add text? Does it add a watermark? Does it upload your files? Is the redaction real? Is it priced per month? For a comparison, see [best free A alternative for Windows](/articles/best-free-a-alternative-for-windows/).

## Honest limits of Gold PDF
It runs on Windows, macOS, Linux and Android (there is no iPhone version yet), and is not a prepress or accessibility-tagging suite.

## Three common jobs, step by step
Most people who go looking for an alternative have one specific job in mind. Here is how the three most common ones work in Gold PDF.

**1. Fix a typo or change a figure.** Open the file and press **E** for Edit text. Click the word or number, type the replacement and click away. Press **Ctrl+S**, or use Save as to keep the original untouched. Edit text works on pages that have a real text layer; if the page is a scan, run Recognize text (**Ctrl+Shift+O**) first. For a worked example with amounts, see [how to change a price in a PDF](/articles/how-to-change-a-price-in-a-pdf/).

**2. Hide something before sending.** Press **R**, drag a box over the name, number or paragraph, and save. The affected pages are rebuilt without the removed content. Then reopen the copy and test it: search for the hidden word with **Ctrl+F** and copy across the bar into Notepad. The reasons are explained in [how to redact a PDF so it cannot be undone](/articles/how-to-redact-a-pdf-so-it-cannot-be-undone/).

**3. Sign and return a form.** Open the form, click each fillable field (they are highlighted in blue), type your answers and place a saved signature from the Signatures button. Save, and password protect the file if it holds personal data.

## Moving your everyday workflow to a new editor
Switching editors goes more smoothly when you try the new one on real tasks before you depend on it. You do not need to remove anything first. Pick two or three documents you handle often, make copies of them, and run your usual jobs on the copies. A few minutes of testing tells you more than any feature list.

Start with the shortcuts you will use most. In Gold PDF, **Ctrl+O** opens a file, **E** edits existing text, **T** adds new text, **H** highlights, **P** draws with the pen, **R** marks an area for redaction, and **Ctrl+S** saves. If you forget where something lives, press **Ctrl+K** and type the name of the command.

### A short test plan for your own files
| Test | What to try | What a good result looks like |
|---|---|---|
| Text editing | Change one word in a typed document | The new word sits on the same line and reads naturally beside its neighbours |
| Scanned page | Run Recognize text, then search for a word you can see | Search finds it, and key names and numbers are read correctly |
| Form | Fill a few fields, save and reopen | Your entries are still there |
| Pages | Reorder, rotate or delete a page in a copy | The page count and order are what you expect |
| Redaction | Redact a test word and save | Searching and copying no longer return the word |
| Signature | Place a saved signature and save | It looks sharp and sits on the line |

Open each saved result a second time, and if the file is going to someone else, view it in another PDF viewer too. That catches layout surprises while they are still easy to fix.

### Files that need extra care
Some documents are harder in any editor. A page made from a scan has no real text until it is recognised, and the recognised words should be checked against the picture. English and Hebrew recognition data come bundled with Gold PDF. A document that uses an unusual font may not look exactly the same after an edit, so compare the changed line with the lines around it. A file protected with a password needs that password before you can work on it; only edit documents you are allowed to change.

Some work may also call for a specialised tool. If your job involves preparing files for commercial printing or adding accessibility tags, Gold PDF is not built for that, and it is better to know before you move your workflow over.

### Page jobs without a subscription
Many people only need to tidy up pages. In Gold PDF you can drag thumbnails into a new order, rotate or delete pages, extract pages and merge in another PDF. Step-by-step guides cover [how to reorder pages in a PDF](/articles/how-to-reorder-pages-in-a-pdf/) and [how to merge two PDF files into one](/articles/how-to-merge-two-pdf-files-into-one/). Do the page work first, save, and then add text and signatures, so they land on pages that are already in their final order.

## Questions to ask about any free editor
"Free" can mean very different things. Before you rely on a tool for real work, run through this list and test the answers on a sample file rather than trusting the description.

| Question | Why it matters |
|---|---|
| Does it change the text already in the file? | Some tools only let you lay new text on top, which looks edited but leaves the old words underneath. |
| Is the free version limited by pages, files or days? | Trial limits often appear only when you try to save. |
| Does it stamp a watermark on the saved file? | Check the output, not the preview. |
| Does it upload your document? | Matters for contracts, IDs and medical papers. |
| Is the redaction real? | Search and copy across the bar in the saved copy. |
| Does it need an account? | Some require sign-up even for basic saving. |
| Which systems does it run on? | Gold PDF runs on Windows, macOS, Linux and Android, with no iPhone version yet. |

## Offline versus online editors
A browser-based editor is quick for a one-off, but your file travels to a server you do not control. An installed editor such as Gold PDF opens the file from your disk and saves it back there, with no connection needed, which is the safer pattern for anything confidential. The tradeoff is that you must install it. Whichever route you pick, keep the original, work on a copy and open the saved result once before you send it. More on the privacy side in [is an online PDF editor safe for confidential documents](/articles/is-online-pdf-editor-safe-for-confidential-documents/).

## Which kind of change are you making?
"Editing a PDF" covers several different jobs, and picking the right tool for each one avoids most frustration. Decide which of these you need before you click anything.

| You want to | Use | What happens to the page |
|---|---|---|
| Correct words that are already there | Edit text (E) | The existing line is changed |
| Write something in an empty space | Text tool (T) | New text is added on top of the page |
| Point something out to a colleague | Highlight or a sticky note | The original wording stays as it was |
| Complete a form | Click the blue fields | Answers are stored in the form fields |
| Cover a stain or a stray mark | Whiteout | The mark is covered, not removed |
| Remove private information | Redact (R) | The page is rebuilt without it |

The last two rows look alike on screen, but they are not the same. Whiteout is cosmetic, so never use it for a name, a salary or an ID number. If forms are your main reason for needing an editor, there is a separate guide on [how to fill a PDF form without A](/articles/how-to-fill-a-pdf-form-without-a/).

## A worked example: updating a one-page price list
A small bakery has its price list as a PDF, and the original document is lost. Two prices have changed, one product is gone and the phone number is new.

The owner opens the file and uses Save as to create "prices-january.pdf". They press **E**, click the first price and change 4.50 to 4.80, then do the same with the second price. Both new numbers have the same number of digits as the old ones, so the column still lines up.

For the discontinued product, they click its line with Edit text and delete the words. This leaves a gap, because a PDF does not pull the lines below it upwards as a word processor would. The owner fills the gap by typing a new product there. The phone number at the bottom is changed in the same way.

Finally they save, reopen the file and print one copy. The whole job stays inside one program, and the old price list is still there if a customer asks about it.

## When editing the PDF is the wrong approach
Sometimes the best advice is not to edit the PDF at all. Consider another route in these cases:

- **You have the original document.** If the Word file or spreadsheet still exists, change it there and export a new PDF. The text will flow properly and the layout will stay even.
- **You need to rewrite whole paragraphs.** PDF pages have fixed positions. Replacing a word is easy, but adding five sentences in the middle of a full page is not.
- **The document is already signed.** Changing a signed agreement can make it invalid or cause a dispute. Ask the other side for a new version or write an amendment.
- **The file belongs to someone else.** Add comments and let the owner make the changes, so there is only one official version.

For small corrections to a file whose source is gone, editing the PDF directly is usually the quickest way.

> **Common mistakes**
> - Picking an online editor for confidential files.
> - Assuming "free" means no watermark.
> - Not testing redaction before sending.
=====
title: How to OCR a Scanned PDF for Free
description: Make a scanned PDF readable: run OCR for free on Windows, offline. English and Hebrew built in, more languages on demand. Step by step.
topic: ocr
date: 2026-10-18
modified: 2027-01-01
faq: What is OCR? || Optical character recognition turns pictures of text into real, searchable text.
faq: Does Gold PDF OCR work offline? || English and Hebrew work fully offline. Other languages download a small model the first time.
faq: Why is my OCR inaccurate? || Low resolution, skewed pages and handwriting reduce accuracy; use clear 300 dpi scans.
---
To OCR a scanned PDF for free, open it in Gold PDF and press **Recognize text** (Ctrl+Shift+O). The text is recognised on your computer, saved as an invisible layer, and the PDF becomes searchable and editable.

## Quick steps
1. Open the scanned PDF. Gold PDF tells you a page has no text layer.
2. Press **Ctrl+Shift+O** or choose Edit → Recognize text.
3. Wait for the progress bar; each page is processed locally.
4. Save the PDF. It is now searchable.

## Languages
English and Hebrew are bundled and work offline. For other languages, Gold PDF downloads a small language model the first time you use it and then remembers it. Choose the OCR language in Settings, or leave it on Auto, which follows your interface language.

## Getting better results
- Scan at 300 dpi, upright, with good contrast.
- Remove shadows and skew before scanning.
- Check numbers and names after recognition.
- Fix errors with Edit text (E).

## After OCR
Search inside the scan with Ctrl+F, edit lines, or redact sensitive items. See [how to make a scanned PDF searchable](/articles/how-to-make-a-scanned-pdf-searchable/) and [OCR a PDF](/ocr-pdf/).

## What OCR actually does to your file
A scanned PDF is a stack of pictures. Each page is an image of paper, so the file contains no letters at all, only pixels. OCR looks at those pixels, decides which shapes are characters, and writes the result as text positioned over the original image. The picture stays exactly as it was, and the recognised text sits invisibly on top. That is why a recognised page looks identical but now responds to search, selection and copying.

Because the picture is untouched, OCR cannot make a page sharper or fix a crooked scan. It can only read what is there. Errors usually come from the scan, not from the software, which is why preparing the page matters more than any setting.

## Before and after: what changes
| | Before OCR | After OCR |
|---|---|---|
| Search with Ctrl+F | Finds nothing | Finds recognised words |
| Select and copy text | Not possible | Possible, with any errors included |
| Edit a line | Not available as text | Fix lines with Edit text (E) |
| Redact by searching | You must find items by eye | You can search for names and numbers first |
| Appearance | The scanned picture | The same picture |
| File size | Unchanged | Usually a little larger |

## A worked example
Imagine a three-page scanned lease. You open it and Gold PDF reports that the pages have no text layer. You press **Ctrl+Shift+O**, wait while each page is processed on your own computer, and save. Now you press **Ctrl+F** and type the tenant's surname: three hits appear, one on each page. On page two the monthly amount was read as "1,2O0" with a letter O instead of a zero, so you check that figure against the picture and correct it with Edit text. The whole job takes a few minutes and nothing left your PC.

## Choosing a language and settings
Recognition works best when the language matches the page. If a document mixes English and Hebrew, run it with the language that covers most of the text and then proof-read the other parts closely. Leaving the setting on Auto follows your interface language, which is convenient but is not always the language of the paper in front of you, so change it when the results look strange. Other languages need a small one-time download of a language model; after that they are remembered.

## What to check after recognition
- **Digits and letters that look alike:** zero and the letter O, one and lowercase L, five and S.
- **Names and addresses:** unusual spellings are read less reliably than common words.
- **Tables:** columns can be read in the wrong order, so compare totals with the image.
- **Stamps, signatures and handwriting:** these are often missed or garbled and may need to be typed by hand.
- **Headers, footers and margins:** small print is easy to skip and easy to misread.

Treat recognised text as a helpful draft that you verify, particularly for numbers, dates and legal wording. OCR does not guarantee accuracy, and Gold PDF does not promise it either; it gives you a text layer that you can correct.

## When OCR skips a page or finds little text
If some pages stay unsearchable after a run, the cause is usually one of these:

| What you see | Likely reason | What to do |
|---|---|---|
| A message that every page already has text | The file has a text layer, so there is nothing to recognise | Press Ctrl+F and search. If the words are there, you can skip OCR |
| One page was left out | That page already has some text, such as a typed page number or stamp, or it is rotated in the file | Check its rotation first. A page that holds both a scan and a little typed text is treated as having text |
| A sideways page was not read | Gold PDF recognises pages only when their rotation is set to 0° | Turn the page back to 0°. If the scan itself then lies sideways, rescan it upright |
| Only a few lines came back | Faint print, shadows or a coloured background | Rescan with more contrast, or type the missing lines |
| The letters look like nonsense | The OCR language does not match the page | Change the language in Settings, reopen the original and run it again |

Reopening the original matters in the last case. Once a page has a recognised text layer and you have saved it, the program sees a page with text and leaves it alone on the next run.

## A second example: a stack of old receipts
A freelancer scans twelve paper receipts into one PDF, one receipt per page, and wants to find them by shop name at tax time.

1. They open the PDF and save a copy named "receipts-2026-searchable.pdf", so the plain scan stays as it was.
2. They press **Ctrl+Shift+O** and wait for all twelve pages. A message reports how many lines were recognised and on how many pages.
3. They press **Ctrl+F** and search for three shop names they can see on the pages. Two are found. The third is in a decorative logo that was not read.
4. They go to that receipt, press **T** and type the shop name in small letters in the empty margin. Now it can be found as well.
5. They compare each total with the picture. One "8" was read as "3", so they note the right amount from the image.
6. They press **Ctrl+S**, close the file, open it again and repeat one search to be sure that the text was saved.

The margin note in step 4 is visible on the page, so keep it short and clear of the receipt. Thermal paper fades, so it also helps to scan receipts soon after you get them.

## Scan settings worth getting right
A few choices at the scanner make more difference than anything you can do later:

- **Resolution:** 300 dpi suits normal print. For very small print, 400 dpi can help. Going much higher mainly makes the file bigger.
- **Colour mode:** greyscale is a good default. Pure black and white can break thin letters or fill them in.
- **Straightness:** put the paper against the edge of the glass. Even a slight tilt can split a line in two.
- **Both sides:** thin paper can show print from the back. A dark sheet behind the page reduces it.
- **Page order:** check the order before recognition, so that you do not have to fix it afterwards.

If you are working from paper that contains private details, remember that OCR makes those details easier to search and copy. Redact them before you share the file, following [how to redact a scanned PDF document](/articles/how-to-redact-a-scanned-pdf-document/). To change words on the recognised page, see [how to edit text in a scanned PDF](/articles/how-to-edit-text-in-a-scanned-pdf/).

## How to check the text layer in five minutes
A finished progress bar tells you the recognition ran, not that it read everything correctly. A short spot check shows how far you can trust the result, and it is much quicker than proof-reading every line.

1. Pick three pages: the first, one from the middle and the one with the smallest print.
2. On each, select a full paragraph, copy it and paste it into a plain text editor.
3. Read the pasted text against the page. Garbled words, missing lines and mixed columns show up far more clearly here than on the scan.
4. Search with **Ctrl+F** for one number you can see, such as an invoice total or a case reference.
5. Search for one unusual name, since common words are the easiest to read and prove the least.

| Result of the spot check | What it suggests | Next step |
|---|---|---|
| A stray letter here and there | Normal for a decent scan | Correct the items that matter |
| The same character wrong again and again | Thin or broken print | Check every figure, or rescan at a higher resolution |
| Lines from two columns run together | The layout confused the reading order | Copy one column at a time and compare |
| Most words are wrong | Wrong language or a poor image | Fix the cause and run OCR again on the original |

Decide how careful to be by what the text is for. If you only want to find a document again, a few mistakes hardly matter, because you can search for another word. If you plan to quote a clause, copy an account number or paste figures into a spreadsheet, check each of those against the picture. The image is the record of what the paper said; the text layer is only a reading of it.

## Keep the plain scan as well
Before a long job, save the searchable version under a new name, for example by adding "-searchable" to the file name. You then have the untouched scan to return to if you picked the wrong language or want to try a better setting. It also helps to note which copy you have proof-read. Two files that look the same on screen can differ completely in their hidden text, and the file name is the easiest way to tell them apart months later. If you send the searchable copy to someone else, remember that they can search and copy everything the OCR found, including details you may not have noticed in a faint corner of the page. For pages that came from a phone camera rather than a scanner, [how to OCR a photographed document page](/articles/how-to-ocr-a-photographed-document-page/) covers lighting and framing.

> **Common mistakes**
> - Expecting perfect results from blurry photos.
> - Forgetting to save after OCR.
> - Choosing the wrong OCR language.
=====
title: How to Make a Scanned PDF Searchable
description: Turn a scanned PDF into a searchable document with OCR. Free on Windows, offline, with a clear step-by-step and quality tips.
topic: ocr
date: 2026-10-18
modified: 2026-12-03
faq: Why can't I search my scanned PDF? || A scan is a picture without a text layer; searching needs OCR to add one.
faq: Does making it searchable change the look? || No. The recognised text is invisible and sits under the image.
faq: How do I know if a PDF is scanned? || Try selecting text or pressing Ctrl+F; if nothing is found, it is probably an image.
---
To make a scanned PDF searchable, run OCR on it. In Gold PDF press **Ctrl+Shift+O** (Recognize text), wait for the pages to process and save. The look stays the same, but you can now search, copy and edit the text.

## Quick steps
1. Open the scanned PDF in Gold PDF.
2. Press Ctrl+Shift+O.
3. Save the file.
4. Press Ctrl+F and search for a word to test.

## Why scans are not searchable
A scanner or phone camera makes a picture. Computers see pixels, not letters. OCR reads the pixels, finds letters and places an invisible text layer over the image at the right positions, so search and selection work.

## Check the result
Search for several words you can see on the page. If some are missed, the scan may be too small, too dark or tilted. Rescan at 300 dpi or crop and straighten the image first.

## How to tell whether a PDF is already searchable
Not every PDF that looks like a scan is one. Many files are born digital and already hold real text. Before you run anything, try three quick tests:

1. Press **Ctrl+F** and search for a word you can see on the page.
2. Try to drag-select a sentence. Real text highlights in lines; a scan highlights nothing or selects the whole page as one block.
3. Zoom to 400%. Real text stays sharp, while a scan turns into blocks of pixels.

A mixed file is common. A contract may have typed pages followed by a scanned, signed final page, so check the last pages and attachments as well as the first.

## Getting a better result from OCR
Recognition quality depends mostly on the image, not on the program. These habits make the biggest difference:

| Problem | What it does to the result | What to do |
|---|---|---|
| Low resolution (under about 200 dpi) | Letters merge; wrong characters | Rescan at 300 dpi |
| Tilted page | Lines are read in the wrong order | Straighten the scan first |
| Shadows from a phone camera | Dark patches hide letters | Rescan in even light, flat on a table |
| Faint or coloured background | Text and paper blend together | Rescan in black and white or greyscale |
| Handwriting | Often not recognised reliably | Retype important parts with Edit text |
| Several languages on one page | Wrong letters for the other language | Check the result and fix by hand |

English and Hebrew work offline in Gold PDF. If your pages are in another language, a small model may need to download the first time, so read the OCR article linked below for the details.

## Worked example: a signed lease
Imagine a tenant has a 12-page lease that was printed, signed and scanned. They need to find every mention of the deposit. Pressing **Ctrl+F** finds nothing, which confirms the file is only images. They press **Ctrl+Shift+O**, wait while the pages are processed, and save under a new name. Searching for "deposit" now jumps between pages and highlights each hit. The pages look the same as before, because the recognised text is an invisible layer under the picture.

Then they spot-check. On page 7 a number in a table was read as a letter, so one search misses it. They fix it with Edit text, save again, and search for a few more words as a final test. This small check matters because OCR is good but not perfect, and a missed word is invisible until you look for it.

## Scanning habits that save time later
Most OCR problems are decided at the scanner, not afterwards. A few minutes of preparation gives you a file that recognises well the first time.

- **Choose 300 dpi.** It is the usual balance between accuracy and file size. Going far above it makes the file heavy without much gain, and going far below it blurs small print.
- **Use greyscale or black and white for text pages.** Colour is only worth keeping for photos, stamps or coloured signatures.
- **Lay the page flat.** Curved pages near a book spine are read poorly. Press the page down or scan one sheet at a time.
- **Scan both sides when a sheet is printed on both.** A blank-looking back can still have a stamp or a note.
- **Keep one document per file.** A single scan of twelve unrelated pages is hard to search and harder to share.

If you only have a phone, hold it directly above the page, not at an angle, and switch off flash if it makes a bright patch. Gold PDF can also scan from a camera on laptops and phones and from scanners on Windows and Linux; on macOS use the camera or import images.

## Checking a long document without reading every page
After OCR on a long file, you do not need to proofread everything to learn how good the result is. Sample it instead.

1. Pick three pages: one from the start, one from the middle and one near the end, ideally including a table.
2. Search for two words you can see on each page. If both are found, that page is probably good.
3. Search for a number that matters, such as an amount, a date or a reference. Numbers are where OCR slips most, because a zero can look like the letter O.
4. Select a paragraph and paste it into Notepad to see what was really recognised. Odd symbols or broken words show where the scan was weak.

If the sample fails, do not repair page by page straight away. Go back and rescan the weak pages, and then run recognition again on the replacement pages only. It is usually faster than correcting dozens of single words.

## Searchable, editable and copyable are different things
People often use these words as if they meant the same, so it helps to separate them.

| Goal | What you need | How in Gold PDF |
|---|---|---|
| Find a word | An invisible text layer | Ctrl+Shift+O, then Ctrl+F |
| Copy a paragraph into another program | The same text layer, reasonably accurate | Select the text and copy, then check it |
| Change the wording on the page | A text layer plus a place to draw the new text | Press **E** and edit the recognised line |
| Hide a name for good | Real removal, not a cover | Press **R**, then save |

OCR makes the first two possible. Editing and redaction are separate steps that build on it, and neither one is automatic. Recognised lines are best-effort, so check any edit by looking at the page afterwards.

## What OCR does not do
OCR does not turn a picture into a clean typed document. It does not fix a crooked or blurry scan, it cannot reliably read handwriting, and it does not understand layout the way a person does, so complicated tables may come out with cells in a strange order. It also does not make the document smaller; the original images stay in the file. These limits are normal for OCR in any program, and knowing them helps you decide when a page is better retyped than recognised.

## When searchable is not enough
A searchable PDF still shows the original image on screen, so the invisible layer can differ slightly from what you see. For reading and searching this rarely matters. For legal or financial work, treat the text layer as a helper and keep the visual page as the record.

If you plan to share the file, remember that the text layer also exposes every word to anyone who opens it. Names and numbers in a scan that nobody could search before can now be found instantly. Redact them first or after, and test the saved copy, as in [how to redact a scanned PDF document](/articles/how-to-redact-a-scanned-pdf-document/).

## What you can do next
- Search with highlighted results in the left panel.
- Edit recognised lines with Edit text.
- Redact sensitive lines before sharing: [how to redact a PDF so it cannot be undone](/articles/how-to-redact-a-pdf-so-it-cannot-be-undone/).

> **Common mistakes**
> - Running OCR on already-searchable pages.
> - Scanning in low resolution to save space.
> - Not saving after OCR.

Related: [how to OCR a scanned PDF for free](/articles/how-to-ocr-a-scanned-pdf-for-free/).
