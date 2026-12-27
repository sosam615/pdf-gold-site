=====
title: How to OCR a PDF Offline Without Uploading
description: Run OCR on a PDF without uploading it to a website. Gold PDF recognises text on your own computer or Android phone, offline and free.
topic: ocr
date: 2026-10-18
modified: 2026-12-25
faq: Can OCR work without internet? || Yes. Gold PDF bundles English and Hebrew, and other languages work offline after a one-time model download.
faq: Why avoid online OCR for private documents? || Uploading sends your file to someone else's server; local OCR keeps it on your computer.
faq: Is offline OCR slower? || It depends on your computer; a typical page takes several seconds.
---
To OCR a PDF offline without uploading it, use an editor that runs recognition on your own computer. Gold PDF does: open the scan, press Ctrl+Shift+O and the text is recognised locally, with English and Hebrew working fully offline.

## Quick steps
1. Open the PDF in Gold PDF with Ctrl+O.
2. Press **Ctrl+Shift+O** and wait until every page is recognised.
3. Press Ctrl+F and search for a word on the page to confirm it worked.
4. Save a new copy with Ctrl+Shift+S, keeping the original scan.

## Why offline matters
Contracts, medical letters, tax forms and IDs are exactly the files people scan. Online OCR sites require an upload, and you rarely know how long the file is kept. Local OCR avoids that exposure entirely.

## Offline details
- English and Hebrew models ship with the app.
- Other languages download a model once from a public package host; after that they work offline.
- Nothing from your document is sent during OCR.

## Speed and quality
Speed depends on page size and your CPU. For best accuracy, use 300 dpi scans. Review numbers after recognition.

## How to tell whether a tool really works offline
Some tools say "offline" but still send pages away for the hard work. A simple test is to turn off Wi-Fi or unplug the network cable, open a scan and run recognition. If it finishes and the text is searchable, the work happened on your computer. If it stalls, shows an error or asks you to sign in, something depended on a server. Gold PDF passes this test for English and Hebrew because both models are bundled with the app. Other languages need a one-time model download, and only that download uses the internet; your documents are never part of it.

## Steps for a clean result
Good recognition starts before you press the shortcut.

1. **Check the scan quality.** Zoom to 100% and read a line of small text. If you can barely read it, the software will struggle too. Rescan at 300 dpi where you can.
2. **Straighten and crop first.** A page photographed at an angle, with a shadow across it, gives worse results than a flat scan.
3. **Choose the right language.** Recognising Hebrew text with an English setting produces nonsense. Match the setting to the page, especially for mixed documents.
4. **Run OCR with Ctrl+Shift+O.** Wait for the progress to finish before you save.
5. **Test the output.** Press **Ctrl+F**, search for a name or number you can see on the page, and confirm that it is found. Then select a paragraph and paste it into Notepad to read what was recognised.
6. **Save a new copy.** Keep the original scan in case you need to run it again with other settings.

## What to expect from different documents
| Document | Typical result | What to check |
|---|---|---|
| Clean printed letter | Very good | Numbers and dates |
| Invoice or receipt | Good, tables may be uneven | Amounts, account and reference numbers |
| Photo of a page | Variable | Shadows, curved lines at the edge |
| Handwriting | Poor | Usually needs retyping |
| Old or faded print | Variable | Rescan at higher contrast |

OCR is a best-effort reading of pixels, not a guarantee. It is most likely to slip on similar-looking characters, such as zero and the letter O, or the digit one and a lowercase L. When a document matters, proofread names, amounts and identifiers against the image.

## Online OCR versus offline OCR at a glance
| Question | Online OCR site | Offline OCR in Gold PDF |
|---|---|---|
| Does the file leave your device? | Yes, it is uploaded | No, recognition runs locally |
| Works without internet? | No | Yes for English and Hebrew; other languages after a one-time model download |
| Account or sign-in needed? | Often | No |
| Page or file-size limits? | Common on free plans | No page limit |
| Who controls how long the file is kept? | The site operator | You |
| Speed | Depends on your connection and their queue | Depends on your computer |

Online tools can be convenient for a public flyer or a menu. The difference matters when the page holds something you would not post on a notice board.

## Offline OCR on a laptop, a Linux desktop or a phone
The same offline recognition is available on Windows, macOS, Linux and Android, so you can use whichever device holds the scan. On a laptop, this is useful when travelling: hotel and airport Wi-Fi is exactly where you should not be uploading a contract, and with Gold PDF you can switch the network off and still recognise the file. On Android, install the APK, open the PDF and run recognition on the phone itself; large scans take longer on a phone than on a desktop, so for a long document it can be faster to move the file to a computer. There is no iPhone version yet.

If you start from paper, Gold PDF can also scan to PDF: with a scanner on Windows and Linux, or with the camera on laptops and phones (on macOS, camera or image import only). Scanning and recognition then both happen on your own device, with no step that involves a website.

## A worked example: a medical letter on a train
A user receives a three-page hospital letter as a scanned PDF and needs to search it for a medication name and copy a paragraph into a message to their family doctor. They are on a train with patchy mobile data and do not want the letter on any website. They open it in Gold PDF on their laptop, switch Wi-Fi off, press Ctrl+Shift+O and wait less than a minute. Ctrl+F finds the medication on page two. They copy the paragraph, compare the dosage figures with the image and correct one digit that was read as a letter. They save a searchable copy with Ctrl+Shift+S and add a password before sending it, so the letter stays protected on the way. At no point did the document touch the internet.

## How to prepare offline OCR before you lose the connection
The only part of offline OCR that may need the internet is getting a language model. English and Hebrew are already inside Gold PDF. If you work with French, Arabic, Japanese or another language, prepare while you are still online:

1. Open any short scan in that language.
2. Choose the recognition language in the settings and press **Ctrl+Shift+O**. The model downloads once.
3. Search the result for a word you can see on the page.
4. Turn the network off and run recognition on a second scan. If it works, you are ready to travel.

Do this on every device you plan to use. A model downloaded on your laptop is not on your phone.

## What to do when offline OCR fails or gives poor text
Most problems have a simple cause, and none of the fixes requires a website:

| What you see | Likely cause | What to try |
|---|---|---|
| Recognition stops at the start with no network | The language model was never downloaded | Connect once, run that language, then disconnect again |
| The text is nonsense | The wrong language was chosen | Choose the language printed on the page and run it again |
| Some pages are fine and others are not | Pages are sideways, dark or blurred | Rotate or rescan those pages, then repeat |
| It is very slow | A long file with large page images | Close other programs, or extract the pages you need and recognise only those |
| Search finds nothing | You opened the original scan, not the saved copy | Open the copy you saved after recognition |

If one page matters more than the rest, work on it alone. Extract that page, recognise it and proofread it properly. That is faster than repeating a whole file to improve a single paragraph.

## A second example: a small office with a drawer of contracts
A two-person office has forty signed contracts as scans and wants to find them by client name. The contracts include bank details, so uploading them is not an option. They copy the scans to a working folder and leave the originals untouched.

They begin with three files, not forty. In Gold PDF they run recognition on each, search for the client's name and compare the amounts with the image. Two are fine. The third was scanned at an angle, so they scan it again from paper. Now they know what a good scan looks like in their office, and they work through the rest in small groups, saving each result with "searchable" at the end of its name.

At the end they open five random copies and search for a word from the last page of each, which confirms that recognition reached the end of the file. The originals go to a backup drive. The whole job was done without sending a single contract to an outside service.

## Privacy beyond the upload
Avoiding an upload removes the largest risk, but it is not the only one. Once the text is recognised it can be copied and searched, so a confidential file becomes easier to search by anyone who opens it. If you need to share a document, remove or hide the private parts first with a real redaction tool, not a black box, and consider adding a password. See [how to password protect a PDF for free](/articles/how-to-password-protect-a-pdf-for-free/) for the encryption step. Keep the working copy in a folder only you can open, and delete temporary exports you no longer need.

## What Gold PDF does and does not do here
Gold PDF is a free PDF editor for Windows, macOS, Linux and Android (no iPhone version yet) that works offline, needs no account and does not upload your document during recognition. It bundles English and Hebrew, and it adds an invisible text layer so the page keeps its look while becoming searchable. It does not read handwriting reliably, and it cannot fix a badly distorted photo, so check the result on any page where accuracy matters.

> **Common mistakes**
> - Using an online tool "just once" for a confidential page.
> - Forgetting the language setting for non-Latin scripts.
> - Assuming a tool is offline because it says so, without testing it with the network switched off.
> - Saving over the original scan, so recognition cannot be repeated with better settings.

See [how to OCR a scanned PDF for free](/articles/how-to-ocr-a-scanned-pdf-for-free/) and [is an online PDF editor safe for confidential documents](/articles/is-online-pdf-editor-safe-for-confidential-documents/).
=====
title: How to Fill Out a PDF Form for Free
description: Fill out a PDF form for free on Windows: text boxes, check boxes and drop-downs, then sign and save. Offline, no account, no need to print.
topic: forms
date: 2026-10-18
modified: 2026-12-17
faq: How do I know a PDF is fillable? || Gold PDF highlights the fields softly in blue when you open the file.
faq: What if the form is not fillable? || Use the Text tool (T) to type anywhere on the page.
faq: Are my entries saved in the file? || Yes. Values are saved as real form data when you save.
---
To fill out a PDF form for free, open it in Gold PDF. Fillable fields are highlighted automatically — click each one and type, tick boxes, choose from lists, add your signature and press Ctrl+S.

## Quick steps
1. Open the form (Ctrl+O).
2. Click a field and type; Tab moves on. Tick boxes and choose drop-down values.
3. Place your saved signature (Signatures button).
4. Save with Ctrl+S.

## Non-fillable forms
Some PDFs are just pictures of forms. Press **T** for the Text tool and click where text belongs; set the size in the ribbon. For checkmarks, type an "X" or use the Pen. For scans, run [Recognize text](/articles/how-to-ocr-a-scanned-pdf-for-free/) first if you also need to search.

## Different languages
Type in Hebrew, Arabic, Chinese, Japanese, Korean, Hindi, Thai and more — Gold PDF uses Windows fonts for the right script.

## A worked example: a rental application
Say a landlord sends a three-page rental application as a fillable PDF. Open it and the fields glow softly in blue. Click the first one, type your full name, and press Tab to move to the date of birth, then the address, and so on. Tick the "employed" box and pick your income range from the drop-down. On page two there is a line that is not a field, only a printed rule; press **T**, click above it and type the previous address, then set the size so it matches the other entries.

Before you save, scroll through every page once. Look for required fields you skipped, a box ticked by accident, and text that runs past the edge of a line. Then open the Signatures button, click your saved signature and click the signature line on page three. Finally use Save as, name the copy "application-filled.pdf", and keep the blank original in case you need to start again.

## A checklist before you send a filled form
| Check | Why it matters |
|---|---|
| Every required field has a value | Offices often reject incomplete forms |
| Names, dates and numbers match your ID | Small typos cause delays |
| Drop-downs show the right choice | A wrong default is easy to miss |
| Signature is on every signature line | Forms often have several |
| File saved under a new name | You keep a clean blank copy |
| Password added if the form holds sensitive data | Email is not private by default |

## Fillable versus non-fillable: how to tell
Open the form and look for the soft blue highlight. If clicking a field puts a cursor in it, the form is fillable and your entries are saved as real form data. If nothing is highlighted, the PDF is a flat page. In that case use the Text tool, zoom in so you can place the cursor accurately, and keep a consistent font size. A flat form that came from a scan may also benefit from [recognising the text](/articles/how-to-ocr-a-scanned-pdf-for-free/) so it is searchable afterwards.

If you handle many forms, remember that your answers are personal data. Save them in a folder only you can open, avoid editing on shared computers, and delete temporary copies when you are finished. Gold PDF works offline, so nothing you type is uploaded while you fill the form.

## How each kind of field behaves
Fillable forms are built from a small set of field types. Knowing what each one expects saves time and avoids entries that look right on screen but are wrong in the saved file.

| Field | How to fill it | Watch out for |
|---|---|---|
| Text box | Click and type; Tab moves to the next field | Long answers that run past the visible box |
| Multi-line text box | Click and type; the box holds several lines | Text that is cut off at the bottom when printed |
| Check box | Click once to tick, again to clear | Ticking a box by accident while scrolling |
| Radio buttons | Click one option in the group | Only one choice per group can be selected |
| Drop-down list | Click and pick a value | A default value that you never changed |
| Signature line | Place a saved signature from the Signatures button | Forms with several signature lines on different pages |

Tab order is set by whoever made the form, so it does not always follow the page from top to bottom. If Tab jumps somewhere unexpected, click the next field directly instead. On long forms, it helps to fill one page at a time and scroll back to the top of it before moving on.

## When your answer does not fit the box
Some forms leave very little room, especially for addresses, job titles and explanations. If your text runs past the edge of a field, try a shorter wording first: abbreviations such as "St." or "Apt." are normally accepted. If the answer really needs more space, check whether the form has a continuation section or an "additional information" page, and write "see attached" in the short field.

For flat forms, you have more control. With the Text tool (**T**) you choose where the text starts and how large it is, so you can reduce the size slightly for one long line. Keep the size the same across all your answers where you can; a page with three different sizes looks careless and is harder to read.

## A second example: a school permission form
A school sends a one-page trip permission form that was scanned from paper, so nothing is highlighted when you open it. Press **T**, click just after "Student name" and type the name. Set a size that matches the printed labels and keep using it for every answer. For the "Yes / No" choice about medication, type an "X" next to the right option, or draw a small tick with the Pen. Add the emergency phone number, then the date in the same format the form uses.

Before you sign, zoom to 150% and check that each answer sits on its line rather than across it. Then place your saved signature on the parent signature line and use Save as with a clear name, such as "trip-form-signed.pdf". If the school asks for the form by email, the file is ready to attach; if it holds medical details, consider a password and send it to the teacher separately.

## Saving, reopening and sending
After you save, close the form and open the saved copy once. Check that every answer is still there, that ticked boxes are still ticked, and that your signature appears in the right place. This takes a few seconds and catches the most common problem: closing without saving, or sending the blank original instead of the filled copy. When you attach the file to an email, attach the copy with the new name, not the one you downloaded.

## Filling forms on a laptop, a Mac or a phone
Gold PDF runs on Windows, macOS, Linux and Android, and the steps are the same on each: open the form, click a field, type, and save. There is no iPhone version yet. On an Android phone, tap a highlighted field to bring up the keyboard, and zoom in with two fingers before you tap small check boxes, because a fingertip covers more than one box on a dense page. Long answers are easier to type on a computer, so if a form has several pages of text fields, it is worth moving it to a laptop and only signing on the phone if that suits you.

If you start a form on one device and finish it on another, save it each time and copy the saved file, not the one still sitting in your downloads folder. Every device reads the same form data, so the answers travel with the file.

## Common problems and quick fixes
Most trouble with forms comes down to a handful of situations. This table lists the ones that come up most often and what to try first.

| Problem | Likely cause | What to try |
|---|---|---|
| Clicking a field does nothing | The PDF is a flat page or a scan, not a fillable form | Use the Text tool (**T**) and type where the answer belongs |
| Typed answers disappear after reopening | The file was closed without saving, or a different copy was opened | Save with Ctrl+S, then open the saved copy by name |
| Tab jumps to a field on another page | The form's tab order was set that way by its author | Click the next field directly |
| A field shows only part of your answer | The box is smaller than the text | Shorten the wording, or use an attachment page |
| Letters in your language look wrong | The field's font does not include that script | Try typing the answer with the Text tool instead |
| The recipient sees empty fields | They received the original download, not your filled copy | Attach the file you saved under a new name |

If a form behaves strangely in every tool you try, the problem may be the form itself. Ask the sender for a fresh copy or for a version that is not protected against changes.

## When the form must be printed after all
Some offices still want a paper copy. You can fill the form on screen first, so your answers are typed and easy to read, and then print it. Press **Ctrl+P** and choose a page range if only some pages need to go on paper, for example the signature page. Before printing, zoom out and check each page once more, because a printed form cannot be corrected without starting again. Keep the filled PDF as your record, so you can print another copy if the first one gets lost.

> **A tip for forms you fill every year**
> Tax forms, school forms and membership renewals often come back with the same questions. Save a copy of last year's filled form in a safe folder. Next time, open the new blank form next to the old one and copy your answers across, checking anything that may have changed, such as an address or a phone number.

## Keep your data safe
Forms contain personal data. Fill them offline, save to a safe place and password protect the file before emailing: [how to password protect a PDF for free](/articles/how-to-password-protect-a-pdf-for-free/).

> **Common mistakes**
> - Printing to paper to fill a form that is already fillable.
> - Forgetting to save before closing.
> - Emailing a filled form without protection.
> - Sending the blank download instead of the copy you filled and saved.

Overview: [Fill a PDF form](/fill-pdf-form/).
=====
title: How to Sign a PDF Without Printing
description: Sign a PDF on screen without printing or scanning: draw or import a signature, place it and save. Free on Windows with Gold PDF.
topic: forms
date: 2026-10-18
modified: 2026-12-16
faq: Can I sign a PDF without printing it? || Yes. Draw or import a signature image and place it on the page.
faq: Is that a legally binding signature? || Rules vary by country and document type; many agreements accept simple electronic signatures, but some need qualified signatures. Check the requirements.
faq: Can I reuse my signature? || Yes. Gold PDF saves signatures in a library for reuse.
---
To sign a PDF without printing, open it in Gold PDF, click **Signatures**, draw a new signature (or import an image), click the saved signature and then click the page where it should go. Resize it and save.

## Quick steps
1. Open the document.
2. Click **Signatures** in the ribbon.
3. Draw your signature on the pad, or import a PNG/JPG, and press Save signature.
4. Click the saved signature, then click the page at the signature line.
5. Drag to position, drag the corner to resize, then Ctrl+S.

## Tips for a clean signature
- Draw slowly with a mouse, or sign on white paper, photograph it and import the picture.
- Use a transparent PNG for the neatest result.
- Keep the signature the same size as typed text beside it.

## A worked example: signing a tenancy agreement
Say a landlord emails a four-page tenancy agreement as a PDF and asks you to return it signed by tonight. Open the file and use Save as to create "tenancy-signed.pdf", so the original stays clean. Scroll to page four, where there is a line labelled "Tenant". Click **Signatures**, choose your saved signature and click just above the line. Drag the signature until its baseline sits on the line, then drag the corner handle until it is about the same height as the typed name beside it.

Many agreements also ask for initials on each page. Save your initials as a separate small signature, then place them in the bottom corner of pages one to three. Finally add the date: press **T**, click next to the word "Date" and type it. Press Ctrl+S, reopen the saved file, and scroll through it once to confirm every signature line is filled and nothing overlaps printed text.

## Signing on a laptop, a tablet or a phone photo
You do not need a touch screen. With a mouse, draw slowly and redo it until it looks natural; the pad lets you clear and try again. If you prefer your real handwriting, sign a sheet of white paper with a dark pen, photograph it in good light, crop close to the ink and import the picture. A transparent PNG is neatest, because a photo with a grey or yellow background leaves a visible box on the page. Gold PDF itself runs on Windows, so do the final placing on your Windows computer.

## What to do before and after you sign
| Step | Why it matters |
|---|---|
| Read the whole document first | A signature is hard to take back once the file is sent |
| Fill in all fields before signing | Nobody can add text above your signature later by accident |
| Use Save as | You keep the unsigned original |
| Add a password if the file holds personal data | Email is not private by default |
| Send the final file, not a screenshot | The recipient needs the real PDF |

To lock the file after signing, see [how to password protect a PDF for free](/articles/how-to-password-protect-a-pdf-for-free/). A password stops strangers from opening the file, but it is not a certified digital signature and does not prove who signed. If your document is a form with fields, fill those first: [how to fill out a PDF form for free](/articles/how-to-fill-out-a-pdf-form-for-free/).

## Common questions about signing on screen
- **Can the other side tell it is an image?** Yes, a pasted signature is an image of your handwriting. That is normal for simple electronic signatures.
- **Can someone copy my signature from the file?** Anyone who receives a PDF can in principle extract an image from it. Only send signed files to people you trust, and keep a separate copy without the signature for your own records.
- **Should I use the same signature everywhere?** Keep one for formal documents and another, simpler one for everyday forms. Reusing them is easy: [how to save a signature for reuse in PDFs](/articles/how-to-save-a-signature-for-reuse-in-pdfs/).

## Signing a document that several people must sign
Contracts often need two or more signatures, and the order in which people sign matters more than most expect. A simple routine keeps everything tidy:

1. The person who prepares the document fills in every typed field first: names, dates, amounts and addresses.
2. The first signer saves a copy with "-signed-1" in the name, places their signature and any initials, and sends it on.
3. The next signer opens that file, not the original, adds their own signature and saves another copy with "-signed-2".
4. Everyone keeps the final copy, and the unsigned original stays in a folder for reference.

If two people sign separate copies of the same file, you end up with two different documents and a tedious job of merging them. Passing one file along the chain avoids that. Because a signature placed with Gold PDF is an image on the page, it is also worth agreeing in advance who is allowed to change text after the first signature. A page that is edited after signing makes it hard for anyone to say which version was agreed. If a typo turns up late, correct it before the first signature or start the chain again with a new file.

## Placing a signature so it looks professional
Small details make a signed page look finished rather than pasted:

| Detail | What to do |
|---|---|
| Size | Match the height of the typed name next to the line; a signature much larger than the text looks odd |
| Position | Let the bottom of the signature rest on the line, with a little ink allowed to cross it |
| Overlap | Keep the image off printed words; zoom to 200% to check the edges |
| Colour | Dark blue or black reads as ink; avoid bright colours on formal papers |
| Dates | Type the date with the Text tool (T) in the same font size as the page |
| Consistency | Use the same signature on every page that asks for one |

After placing it, zoom out to a normal reading size and look at the page as the recipient will. If anything looks crooked, drag it again; nothing is final until you save.

## Checking the file before you send it
Run through four quick checks on the saved copy, not on the version still open in the editor. Reopen it, scroll through every page, and confirm each signature line and initial box is filled. Search with Ctrl+F for "sign here" or "signature" in case a second line sits on a page you skipped. Look at the file name and size, because a signed contract named "final-final-3" invites mistakes. Finally, decide whether the file needs a password, as described above. Taking five minutes here is cheaper than asking a landlord, bank or employer to accept a corrected copy.

## About legality
A pasted signature image is a simple electronic signature. Many contracts accept it; some situations (notarised documents, certain government forms, some financial products) require a qualified or certified signature. Confirm what the recipient needs.

> **Common mistakes**
> - Signing outside the signature line.
> - Importing a photo with a coloured background.
> - Sending an unprotected signed contract.

## Signing a scanned or photographed document
Sometimes the document you receive is not a real PDF form but a photo or scan of a paper page. You can still sign it, with one extra decision to make. If you only need to place your signature on the line, you do not need text recognition at all: click your saved signature and click the signature line, exactly as on any other page. A scan is a picture, and a signature placed on top of it looks the same as on a born-digital file.

If you also need to type a date or a name beside the line, press **T** and click next to the word "Date". The Text tool adds new text on top of the page and does not depend on the page having a text layer. Zoom in first, because scanned pages are often slightly tilted, and a typed date that sits level on a tilted line looks careless. Rotate the page or nudge the text until it follows the printed baseline.

Run OCR (Ctrl+Shift+O) only when you need to search the page or copy words from it, for example to find every place that asks for a signature in a long scan. See [how to OCR a scanned PDF for free](/articles/how-to-ocr-a-scanned-pdf-for-free/) for the steps. OCR adds an invisible text layer and does not change how the page looks.

## What a placed signature is, and what it is not
It helps to be clear about what you are producing. A signature placed with Gold PDF is an image of your handwriting on the page. That is a simple electronic signature, and many everyday agreements accept it: rental forms, school permission slips, delivery notes, simple service agreements. It is not a certified digital signature, which uses a certificate to prove who signed and whether the file changed afterwards. Some documents, such as certain government filings, notarised papers or financial contracts, require a qualified signature, or a wet signature on paper. When in doubt, ask the person who sent you the document which kind they accept before you sign.

| Situation | Is an image signature usually enough? |
|---|---|
| Permission slip, delivery note, simple form | Often yes |
| Rental or service agreement between two people | Often yes, if both sides agree to sign electronically |
| Document that names a notary or a government office | Check the requirement first |
| Anything that says "original ink signature" | No, print and sign on paper |

Keeping a short record helps in any dispute: save the signed file, the email that carried it and the date you sent it. If the other side later asks which version you signed, you can show it. Nothing here replaces legal advice, and Gold PDF does not verify a signer's identity or lock the page against later changes; a password only controls who can open the file.

## A short checklist for the signer
1. Read every page before you sign, including the pages after the signature line.
2. Fill typed fields first, then place the signature, then initials, then the date.
3. Save as a new file name that shows it is signed.
4. Reopen the saved file and zoom through each page.
5. Send the signed copy, and keep your own unsigned copy and the sent copy together.

Next: [how to save a signature for reuse in PDFs](/articles/how-to-save-a-signature-for-reuse-in-pdfs/).
=====
title: How to Save a Signature for Reuse in PDFs
description: Save your signature once and reuse it in any PDF. Draw or import it, keep it in a library, and place it in seconds with Gold PDF.
topic: forms
date: 2026-10-18
modified: 2026-12-18
faq: Where is my saved signature stored? || In Gold PDF's local storage on your computer; it is not uploaded.
faq: Can I keep several signatures? || Yes. The library holds as many as you like, and each can be deleted.
faq: Can I import a signature from a photo? || Yes, import a PNG or JPG; a transparent PNG looks best.
---
To save a signature for reuse in PDFs, open **Signatures** in Gold PDF, draw it on the pad or import an image, and press **Save signature**. It stays in your library, and one click places it on any document.

## Quick steps
1. Click **Signatures**.
2. Draw on the pad (or **Import image**).
3. Press **Save signature**.
4. In any PDF, open Signatures and click the one you want, then click the page.

## Managing the library
Each saved signature appears as a card. Click the × to delete. You can keep a formal signature, initials and a company stamp.

## Privacy
Signatures are stored locally in the app and never uploaded. If you share the computer, delete signatures you do not want others to use.

## Good habits
- Keep a transparent PNG of your signature for the cleanest look.
- Keep initials as a separate entry.
- Combine with form filling: [how to fill out a PDF form for free](/articles/how-to-fill-out-a-pdf-form-for-free/).

## Drawn, imported or photographed: which signature to save
The way you create a signature decides how good it looks on the page. Each option has a place:

| Source | Best for | Watch out for |
|---|---|---|
| Drawn on the pad with a mouse or touchscreen | A quick signature when you have nothing else | A mouse gives a stiff line; a touchscreen or pen looks more natural |
| Transparent PNG | The cleanest result on any background | You need to prepare it once in an image editor |
| Photo of a signature on white paper (JPG) | Matching your real handwriting | A white box around the signature unless the background is removed |
| Initials as a separate entry | Pages that only need initialling | Easy to forget to create them |

## A worked example: preparing a signature from paper
Say you sign contracts rarely and want your real handwriting rather than a mouse drawing.

1. Sign a clean white sheet with a dark pen, in a size a little larger than you normally write.
2. Photograph it in even daylight, straight from above, or scan it at 300 dpi. Shadows and creases will show up as grey marks later.
3. Crop the picture tightly around the signature and, if you have an image editor, make the white background transparent and save as PNG.
4. In Gold PDF, click **Signatures**, choose **Import image**, select the file and press **Save signature**.
5. Open a test PDF, pick the signature from your library, click the page and check the result at 100% zoom. If you see a white rectangle, go back to step 3.

Do this once, and every later document takes seconds. The placement steps for a real document are in [how to sign a PDF without printing](/articles/how-to-sign-a-pdf-without-printing/).

## What a saved signature is, and is not
An image of your signature placed on a page is a visual mark. It shows who agreed, but it does not by itself prove anything about the document. Whether an image signature is accepted depends on the recipient, the type of document and the rules where you live, and some contracts require a certified digital signature or a witnessed one. When in doubt, ask the person who requested the signature what they accept. Gold PDF places your signature image; it does not issue certificates or act as a trust service.

## Where to place it and when to lock the file
Put the signature on the line provided and keep it inside the margins so that it is not cropped when the page is printed. When the document is final, save a copy, and consider [password protecting the PDF](/articles/how-to-password-protect-a-pdf-for-free/) before you send it. If the form also has fields to complete, fill them in first: see [how to fill out a PDF form for free](/articles/how-to-fill-out-a-pdf-form-for-free/).

## Cleaning up a signature image before you save it
Most disappointing results come from the image, not from the app. Spend two minutes on these checks before you press **Save signature**:

- **Contrast.** The ink should be clearly darker than the paper. A pale pen on grey paper leaves a faint, broken line once the background is removed.
- **Size.** A signature image around 600 to 1,000 pixels wide is plenty. Much smaller and the edges look soft when you enlarge it on the page; much larger gives you nothing extra.
- **Straightness.** If the photo was taken at an angle, the signature leans and the baseline looks tilted. Retake it from directly above.
- **Margins.** Crop close to the ink. A big empty border makes the signature look small when you place it, because the border counts as part of the image.
- **Background.** If you see a pale box around the signature when you test it on a page, the background is not transparent. Remove it in an image editor, or re-photograph it on bright white paper and increase the contrast.

## Using several signatures: formal, short and initials
Many people end up with three entries, and each one has a job:

| Entry | Typical use | Tip |
|---|---|---|
| Full signature | Contracts, tenancy agreements, forms for authorities | Keep it as large and clear as your real one |
| Short signature | Everyday forms, delivery notes | A faster, simpler version, if that is what you really use |
| Initials | Bottom of each page of a multi-page agreement | Save separately so you never enlarge a full signature by mistake |

Give the entries names you will recognise at a glance. When you are in a hurry, picking the wrong card means a re-do, and a signature placed on the wrong line has to be removed and replaced, which is easy to forget on a long document.

## Resizing and positioning a saved signature
After you click the page, the signature appears as an object you can move and resize. Drag a corner to make it larger or smaller, and keep the proportions so it does not look stretched. As a guide, a signature should be about as tall as two or three lines of body text, and it should sit on or just above the signature line, not across the printed name beneath it.

Zoom in to 150% for the final check. Make sure no stroke is cut off by the edge of the image, that it does not touch other text and that it still looks natural at 100%. Then save with a new name, so the unsigned file remains available.

## Keeping your signature safe
A saved signature is convenient, and for exactly that reason you should treat it carefully. Anyone who can open the app on your account can place it on a page. Do not leave the library on a shared or work computer, delete entries you no longer use, and never send the image of your signature on its own by email. If you ever suspect it has been copied, there is nothing to revoke: delete it from your library, and consider changing the way you sign important documents.

## Using the same signature on more than one device
Gold PDF runs on Windows, macOS, Linux and Android, and many people use it on a laptop and a phone. The signature library is stored locally on each device, so a signature saved on your laptop does not appear on your phone by itself. That is part of the privacy design: nothing is synced through a server.

The simplest way to have the same signature everywhere is to keep one clean master image:

1. Prepare a transparent PNG of your signature once, using the steps in the worked example above.
2. Keep that file somewhere private that you control, such as an encrypted folder or a password-protected archive.
3. On each device, open **Signatures**, choose **Import image**, select the file and press **Save signature**.
4. Test it on a blank page on each device, since screen sizes differ and the default placement size may look different.

If you only ever sign on a phone, drawing directly on the touchscreen with a finger or stylus often looks more natural than a mouse drawing on a laptop. In that case, draw it on the phone, save it there, and treat the phone as the device you sign on.

## A worked example: initialling and signing a twelve-page agreement
Long agreements are where a saved library saves the most time, and also where mistakes creep in. Here is a calm way through one:

1. Open the agreement and **Save as** a new copy straight away, for example with "signed" and the date in the name.
2. Fill in any form fields first: names, dates, addresses. Signatures go on last, so you are not moving fields around them.
3. Pick your **Initials** entry and place it in the same corner of every page that asks for it. Work through the pages in order, and keep the size consistent.
4. On the final page, switch to your **Full signature** entry, place it on the signature line and resize it to sit just above the printed name.
5. Scroll through all twelve pages at normal zoom and count the initials. A missed page is the most common reason an agreement comes back.
6. Save, and only then add a password if the recipient expects one.

| Check | Why it matters |
|---|---|
| Every page that asks for initials has them | Missing initials can delay or void the paperwork |
| Full signature on the last page, not initials | Easy to mix up when the cards look similar |
| Nothing covers printed text | A signature over a clause can make it unreadable |
| The unsigned original still exists | You may need a clean copy if something changes |

## When a stamp or typed name is better than a signature
Not every document needs your handwriting. Some businesses expect a company stamp, and some forms only ask for a typed name. A saved image of a stamp works the same way as a signature in the library, so you can keep a stamp entry next to your personal ones, and Gold PDF also has built-in stamps for marks such as approved or draft. A typed name is simply text added to the page. Use whichever the recipient asked for. If they did not say, a clear signature image on the right line is usually what people expect for an everyday form.

> **Common mistakes**
> - Saving a signature with a white box around it.
> - Leaving the library on a shared computer.
> - Photographing a signature in poor light, so shadows end up on the page.
> - Signing the working file and overwriting the unsigned original; use Save as.
=====
title: How to Password Protect a PDF for Free
description: Add a password to a PDF for free with AES-256 encryption on Windows. Offline, no upload, no account. Step by step with Gold PDF.
topic: security
date: 2026-10-18
modified: 2026-12-27
faq: What encryption does Gold PDF use? || AES-256 password encryption when you save a protected PDF.
faq: Can Gold PDF open a PDF if I forgot the password? || No. It opens protected files only when you enter the correct password.
faq: How do I remove the password? || Open the file, choose Password, click Remove password and save a new copy.
---
To password protect a PDF for free, open it in Gold PDF, click **Password** in the Protect tab, type a password and save. The saved file is encrypted with AES-256 and anyone opening it must enter the password.

## Quick steps
1. Open the PDF and finish your edits.
2. Choose **Protect → Password** and enter the password.
3. Press Save as. Keep your working copy unprotected if you wish.
4. Reopen the saved file to test the password prompt.

## Choosing a strong password
Use at least 12 characters, ideally a passphrase of several unrelated words. Do not reuse passwords from email or banking, and do not send the password in the same message as the file.

## What the password does and does not do
It encrypts the content so the file cannot be opened without the password. It does not hide the existence of the file, and it cannot protect against someone you gave the password to.

## A worked example: sending payslips to an accountant
Say you need to email three payslips to your accountant. The PDFs contain your salary, your tax number and your bank details, and email is not private by default: messages sit in several mailboxes and backups, and attachments are easy to forward by mistake.

1. Open the first payslip in Gold PDF.
2. Choose **Protect → Password** and type a passphrase, such as four unrelated words with a number between two of them.
3. Press Ctrl+Shift+S and save the protected copy as "payslip-august-protected.pdf". Your unprotected file stays in your own folder.
4. Repeat for the other two payslips with the same passphrase, so your accountant only needs one.
5. Close the files and open one protected copy again. Gold PDF should ask for the password before it shows anything. Type it to confirm it works.
6. Email the protected files. Then send the password by text message, or tell it to your accountant by phone.

If the accountant later sends a file back with questions, you will both need the same password to open it, so store it in a password manager rather than on a sticky note.

## What a password protects, and what it does not
A password is one layer of protection. It is useful, but it solves a specific problem, so it helps to know where it stops.

| Situation | Does a PDF password help? |
|---|---|
| The email is sent to the wrong person | Yes, if they do not also get the password |
| A laptop or USB stick with the file is lost | Yes, the file cannot be opened without the password |
| The recipient forwards the file and the password | No, anyone with both can open it |
| You want to hide part of the page from the recipient | No, use redaction instead |
| You need proof of who signed the document | No, a password is not a digital signature |
| The password is short or a common word | Only weakly, short passwords can be guessed |

If the recipient should not see certain details at all, a password is the wrong tool. Remove those details with the Redact tool before you protect the file: [how to redact a PDF so it cannot be undone](/articles/how-to-redact-a-pdf-so-it-cannot-be-undone/). Redaction removes content from the file; a password only controls who can open it.

## Opening, changing and removing a password
Gold PDF opens protected PDFs when you type the correct password, so you can edit, sign or fill a locked file and save it again. It cannot open a file if you do not know the password, and it does not try to guess or crack passwords.

To change a password, open the file with the old one, choose **Protect → Password**, remove the old password, set the new one and save a new copy. To remove protection completely, choose **Remove password** and save. Do this only on your own computer, and delete unprotected copies you no longer need.

All of this happens on your PC. Gold PDF works offline, so neither the file nor the password is sent to a server, which matters when the document is confidential. If you sign a document before sending it, sign first and add the password last: [how to sign a PDF without printing](/articles/how-to-sign-a-pdf-without-printing/).

## A passphrase checklist before you encrypt
The encryption is only as hard to get past as the password you choose. AES-256 protects the contents well, but someone who has the file can keep trying common words, names and dates. Length and unpredictability are what stop that.

| Type of password | Example pattern | Verdict |
|---|---|---|
| A name plus a year | A pet's name and a birth year | Avoid, easy to guess for anyone who knows you |
| A single dictionary word with a symbol | One word followed by "!" | Avoid, a very common pattern |
| The recipient's ID or phone number | Digits only | Weak, other people often know these |
| Four or five unrelated words | Random objects, separated by dashes | Good and easy to say aloud |
| A long random string from a password manager | 16 or more mixed characters | Strongest, but harder to dictate |

Do not copy any example from a website, including this one. Make your own. If you will read the password over the phone, unrelated words are far less error-prone than symbols and mixed capitals. Agree on whether spaces or dashes sit between the words, because the password must match exactly, including upper and lower case.

## If the recipient cannot open the protected PDF
A failed password prompt is usually something small. Work through these before sending the file again:

1. **Check capitals and keyboard language.** Caps Lock, or a keyboard still set to another language, changes what is typed without showing it.
2. **Watch for extra spaces.** A password pasted from a text message can pick up a space at the start or end. Typing it by hand avoids this.
3. **Update the viewer.** AES-256 is widely supported by current PDF readers, but a very old app may fail. Ask the recipient to try an up-to-date one.
4. **Confirm they have the right file.** An older copy with a different passphrase may still be sitting in their inbox. Include a date or version in the file name.
5. **Check the download.** A partly downloaded or damaged attachment can refuse to open. Send it again if the file size does not match yours.

If none of this works, open your own protected copy and type the password you sent. If it fails for you too, create a fresh protected copy from your unprotected original and test it before sending.

## Protecting several files at once
When a set of documents belongs together, such as a year of statements, you can merge them into one PDF first and protect the combined file. The recipient then types one password once, and nothing gets left behind. Keep the files separate if different people should see different documents, and give each person their own passphrase. See [how to merge two PDF files into one](/articles/how-to-merge-two-pdf-files-into-one/) for the first step. Check the merged page order before you encrypt, and name the file so it is clear what is inside without revealing private details, since a file name stays readable even when the contents are locked.

## When to add the password: the right order of steps
Encryption should be the last thing you do to a document. If you protect a file first and keep editing, you end up with several versions and no clear idea of which one is safe to send. This order works for most documents:

1. **Finish the content.** Correct typos, fill in the fields and delete pages the recipient does not need.
2. **Redact what must stay private.** The recipient will have the password, so anything left on the page is visible to them.
3. **Sign and date it.** Place your signature once the text is final.
4. **Remove metadata.** Author names and similar details are easy to forget, because they are not on the page.
5. **Set the password and save a new copy.** In Gold PDF the password takes effect when the file is saved. Choosing a password and closing without saving leaves the file on your disk unprotected.
6. **Test the copy.** Close it, open it again and check that the password prompt appears.

Step 5 causes the most trouble. Setting the password in the dialog does not change the file that is already in your folder, or a copy you attached to an email earlier. Attach the file only after you have saved and tested it.

## Three copies people forget to protect
A protected PDF is of little use if the same document sits unprotected somewhere else. After you encrypt a file, think about where else it exists:

- **The downloads folder.** If the document came by email or from a website, the original download is probably still there.
- **The sent folder.** An earlier draft you emailed without a password stays in your mailbox and in the recipient's. Adding a password now does not affect it.
- **Synced folders and backups.** A cloud folder may keep older versions of a file after you replace it. Check its version history if the document is sensitive.

You do not have to delete every copy. Keeping one unprotected original in a safe place is sensible, because a forgotten password cannot be recovered. The aim is to know where that original is, and to clear away the ones you do not need.

A clear naming habit helps. If you call the working file "lease.pdf" and the encrypted one "lease-protected.pdf", you can see at a glance which of them to attach.

## Is a password the right tool for this document?
Before you encrypt, ask what you are worried about. The answer often points to a different step, or to two steps together.

| Your worry | What to do |
|---|---|
| A stranger might open the attachment | Set a password and send it separately |
| The recipient should not see one figure or name | Redact it, then set a password if the rest is private |
| Someone might change the text | Keep your own dated copy, so you can compare the two |
| The file reveals who wrote it | Remove the metadata |
| The document is public anyway | Skip the password, since it only slows readers down |

For a file that many people need to read, a shared password soon stops being a secret. In that case, limit who receives the document in the first place.

## Sharing securely
Send the file and the password by different channels. For sensitive data also clear metadata first: [how to remove metadata from a PDF](/articles/how-to-remove-metadata-from-a-pdf-before-sharing/).

> **Common mistakes**
> - Writing the password in the email body.
> - Losing the only copy of the password.
> - Forgetting to test the protected file.
> - Using a password to hide details the recipient should never see, instead of redacting them.
> - Keeping old unprotected copies in a shared or synced folder.

Gold PDF is free, runs on Windows, macOS, Linux and Android, and encrypts protected files with AES-256. It does not recover forgotten passwords, so keep yours somewhere safe.

Overview: [Password protect a PDF](/password-protect-pdf/).
