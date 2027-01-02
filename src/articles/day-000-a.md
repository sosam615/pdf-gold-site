=====
title: How to Redact a PDF So It Cannot Be Undone
description: A black box is not redaction. Learn how to redact a PDF so the hidden text is truly removed from the file, step by step, free on Windows.
topic: redaction
date: 2026-10-18
modified: 2026-12-29
faq: Is a black rectangle enough to redact a PDF? || No. A rectangle only sits on top of the text; anyone can select, copy or delete it. True redaction removes the text and image data underneath.
faq: How can I check my redaction worked? || Open the saved file, press Ctrl+F and search for the redacted word, then try selecting the area and pasting into a text editor. Nothing should appear.
faq: Does redaction change the rest of my PDF? || Only the pages with redactions are rebuilt. Other pages stay exactly as they were.
---
To redact a PDF so it cannot be undone, you must **remove** the text and image data under the black bar, not just draw a box over it. In Gold PDF, mark the area with the Redact tool and save: each redacted page is rebuilt without the original words and the file's metadata is cleared.

## Quick steps
1. Open the PDF in Gold PDF (drag it onto the window or press Ctrl+O).
2. Press **R** to choose Redact, then drag over every name, number or image you need to hide.
3. Review the black bars — press Ctrl+Z if you covered too much.
4. Press Ctrl+S (or Save as, to keep your original).
5. Reopen the saved file and search for a redacted word to confirm it is gone.

## Why a simple black box fails
A PDF stores text, images and drawings as separate layers. When you draw a rectangle, the original text is still in the file underneath. Selecting the area, copying it, or deleting the rectangle in another editor reveals the "hidden" words. Many real-world leaks happened exactly this way. Real redaction deletes the underlying content.

## What Gold PDF does when you save
- Rebuilds every page that contains a redaction as a sharp, high-resolution image with the black bars burned in.
- Adds back the remaining words as an invisible text layer so the page stays searchable.
- Removes orphaned objects and clears the document title, author and other metadata.
- Leaves untouched pages exactly as they were, including live form fields.

## Redacting a scanned PDF
A scan has no text layer, so first press **Recognize text** (Ctrl+Shift+O). Then redact. Because the page is rebuilt on save, the redacted pixels are gone as well.

## Redaction vs covering: what stays in the file
The difference between real redaction and a tool that only hides content is easiest to see side by side:

| Method | Looks hidden on screen | Text still copyable | Text still searchable | Can be undone by the recipient |
|---|---|---|---|---|
| Black rectangle or shape | Yes | Yes | Yes | Yes, delete the shape |
| Black highlighter | Yes | Yes | Yes | Yes, remove the highlight |
| Whiteout | Yes | Yes | Yes | Yes, delete the cover |
| Printing, scanning and re-saving | Yes | No | No, unless OCR is run | No, but quality drops and the whole file becomes an image |
| Redact tool with page rebuild on save | Yes | No | No (only for the redacted words) | No |

Printing and rescanning does remove the text, but it turns every page into a lower-quality picture, breaks form fields and makes the file larger. Rebuilding only the redacted pages keeps the rest of the document sharp and editable.

## A worked example: an employment letter
Say you need to send an employment letter to a landlord, but you want to hide your salary and your employee ID. The letter is three pages: a cover page, the letter itself, and a signed HR form.

1. Open the file and use **Save as** to create "letter-redacted.pdf". Your original stays untouched.
2. Press Ctrl+F and search for the salary figure. It appears twice on page 2 and once on page 3, in a table you might have missed.
3. Search for the employee ID. It also appears in the page footer on all three pages, in small print.
4. Press **R** and drag over each of the six occurrences. Zoom in so each box covers the whole number and nothing else.
5. Press Ctrl+S. Gold PDF rebuilds all three pages, because each has at least one redaction, and clears the document title and author.
6. Reopen the saved file. Search for the salary and the ID again: no results. Drag across a black bar and paste into Notepad: nothing comes back.

The footer copy is the one people usually forget. Searching, rather than relying on your eyes, is what catches it.

## Planning a redaction before you start
A few minutes of planning saves a second round of fixes:

- **List what must go.** Names, account numbers, addresses, signatures, photos, and anything a law, court or contract tells you to remove.
- **List the formats.** A phone number can be written with spaces, dashes or brackets; a date can be written several ways. Search each one.
- **Decide on partial redaction.** Some recipients accept the last four digits of an account number. Decide before you draw boxes so you do it consistently.
- **Think about context.** Removing a name does not help if a job title, address or email on the same page still points to the person.
- **Keep a log for legal work.** If you must explain later what you removed and why, write down the page and reason for each redaction as you go.

If you redact personal numbers often, see [how to black out a Social Security number in a PDF](/articles/how-to-black-out-a-social-security-number-in-a-pdf/) for a focused walkthrough.

> **Common mistakes**
> - Using a shape, highlighter or Whiteout tool instead of Redact. Whiteout only covers.
> - Forgetting that names also appear in the document title, headers, comments and metadata.
> - Saving over the only copy. Use Save as so you keep the unredacted original privately.

## Check before you share
Search the saved file for every sensitive word, try to copy the redacted area, and look at the file's properties. See [how to check if a PDF redaction is secure](/articles/how-to-check-if-a-pdf-redaction-is-secure/) for a full checklist, and [how to remove metadata from a PDF](/articles/how-to-remove-metadata-from-a-pdf-before-sharing/) for the hidden fields.

## Redaction for different kinds of documents
The same tool needs slightly different habits depending on what you are sending. These are the points that matter most for each common case:

| Document | What usually needs to go | Easy-to-miss spot |
|---|---|---|
| Rental or loan application | Account numbers, salary, employer name | Bank statement footers and page headers |
| Legal or court filing | Names of minors, addresses, ID numbers | A name that appears only in a signature block |
| Medical letter | Patient name, date of birth, record number | A reference number in the page margin |
| Business contract | Prices, bank details, internal project names | Annex tables and email addresses on the last page |
| Photographed or scanned form | Signatures, ID photos, handwritten notes | Text inside the picture that search cannot see |

## A repeatable routine for every file
A short routine is more reliable than careful reading, because tired eyes skip repeated items. Use the same five steps every time:

1. **Copy first.** Use Save as before you mark anything, and give the new file a name that ends in "redacted", so the original is never the file you send.
2. **Search before you mark.** Press Ctrl+F for each name, number and address. Note how many matches there are and on which pages, so you know when you are finished.
3. **Mark every match.** Press R and drag over each one. Zoom in so the bar covers the whole word and not half of it.
4. **Save and reopen.** Saving rebuilds the pages that have redactions. Close the file, open it again, and search for the same list.
5. **Compare the counts.** Each search should now return nothing. If one still finds a match, you missed an occurrence; go back to the copy, mark it, and save again.

## Common questions about what happens on save
**Will the file get bigger?** Pages that contain a redaction are rebuilt as images with a text layer, so those pages can be larger than the originals. Pages without redactions do not change, so a long document with only two redacted pages grows only by those two.

**Will the text on redacted pages still be searchable?** Yes, for everything you did not redact. The remaining words are added back as an invisible text layer, so you can still search and select them. The redacted words are not in that layer.

**Can I undo a redaction after saving?** Not in the saved file; that is the point. Before you save, Ctrl+Z removes a mark. After you save and close, the only way back is the original copy you kept, which is why Save as comes first.

**What if I realise later that I missed something?** Open your redacted copy, mark the missed item, and save again. The earlier redactions are already permanent in that copy. If you are not sure the earlier pass was complete, start again from the original and run the full routine.

## A final read-through
Tools remove what you mark, and tests confirm what is gone, but neither can tell you what should have been marked. Before you send the file, read it once from the first page to the last, as the recipient would. Look at headers, footers, small print, captions under images, and the last page, where a contact name or reference number often hides. A two-minute read-through catches the mistakes that no search can find, such as a nickname, a description that identifies someone without naming them, or a number written out in words.
## What to do if you already sent a badly redacted PDF
Sometimes the problem is found after the file has left your computer: someone replies that they can copy the text under a black bar. You cannot pull a file back out of another person's inbox, but you can limit how far it travels. Work in this order.

1. **Confirm it.** Open the exact file you sent, not your working copy. Drag across the covered area, copy, and paste into a text editor. Press Ctrl+F for the hidden word. Now you know what is really exposed.
2. **Stop new access.** If you shared a link, remove the link or replace the file behind it. If the file sits on a website, a shared drive or a ticket system, take it down there, and check for older versions that the system keeps.
3. **Ask for deletion.** Write to each recipient, say which file to delete, including copies in downloads and forwarded messages, and ask for a short confirmation. Do not repeat the sensitive detail in your message.
4. **Tell the right person.** In a company, inform whoever handles privacy or security. Laws such as the GDPR can set short deadlines for reporting a personal data breach, so do not wait until you have tidied everything up.
5. **Protect what was exposed.** If an account number, password or ID number leaked, the owner should be told so they can change it or watch for misuse.
6. **Redact again from the original.** Start from the unredacted source, use the Redact tool, save under a new name and run the checks above before you send anything.

A new name matters. If the corrected file is called the same as the bad one, people can easily open the old attachment and believe it is the fixed version. Something like "letter-redacted-v2.pdf" removes the doubt.

## A two-minute test from the recipient's side
Before any redacted file goes out, try to break it yourself, as a curious reader would.

| Test | What to do | What a safe file does |
|---|---|---|
| Search | Press Ctrl+F for each hidden word, and for part of it | Finds nothing |
| Copy all | Select all the text on the page and paste it into a text editor | The hidden words are missing |
| Click the bar | Try to select, move or delete a black bar | The bar is part of the page and does not move |
| Properties | Look at the title, author, subject and keywords | No names or internal project words |
| File name | Read the name you are about to attach | Contains no name, ID or case detail |
| Second app | Open the file in a different PDF viewer, such as a web browser | Gives the same results |

The file name is the step that no redaction tool can do for you. A perfectly redacted letter called "dismissal-J-Smith.pdf" still tells the reader who it is about. The same applies to the subject line and the text of the email that carries it.

If the file fails any test, do not patch the sent copy. Go back to the original, work out why the item was missed, and add that check to your routine for next time.

For a short overview of the tool, see [Redact a PDF](/redact-pdf/).
=====
title: Does Drawing a Black Box Redact a PDF
description: No — drawing a black box only covers text. Here is why boxes, highlights and whiteout fail, and what real PDF redaction does differently.
topic: redaction
date: 2026-10-18
modified: 2026-12-30
faq: Can you copy text from under a black box in a PDF? || Yes, if the box is just a drawing. The text beneath is still in the file, so it can be selected, copied or exposed by deleting the shape.
faq: Is highlighting text in black the same as redacting? || No. A black highlight is still a visual layer on top of the text.
faq: What does a real redaction tool do? || It deletes the covered text and image data from the file and clears related metadata, then saves.
---
No — drawing a black box does not redact a PDF. A box is a picture sitting on top of the words, and the words are still in the file. Real redaction removes the covered text and image data so that nothing can be selected, copied or recovered.

## What actually happens under the box
PDF files keep text and graphics as separate objects. A black rectangle is just another graphic. Open the file in a different program, delete the rectangle, or press Ctrl+A and copy, and the words appear. That is why "blacked out" documents have repeatedly exposed names, numbers and settlement amounts.

| Method | Hides it visually | Removes it from the file |
|---|---|---|
| Black rectangle or highlight | Yes | No |
| White box (Whiteout) | Yes | No |
| Editing the text to "XXXX" and saving normally | Yes | Not always |
| Real redaction (Gold PDF Redact) | Yes | Yes |

## How to redact properly in Gold PDF
1. Press **R** and drag over the information.
2. Save. Gold PDF rebuilds each redacted page without the original content and clears metadata.
3. Search the saved file for the word to confirm.

The full walkthrough is in [how to redact a PDF so it cannot be undone](/articles/how-to-redact-a-pdf-so-it-cannot-be-undone/).

## Whiteout still has a place
Use Whiteout and Edit text for corrections — like fixing a date — when the old value is not a secret. When it is a secret, use Redact. The difference matters: see [how to permanently remove text from a PDF](/articles/how-to-permanently-remove-text-from-a-pdf/).

## Four ways the text under a box comes back
It helps to know exactly how a "blacked out" PDF gives up its secrets, because each one is easy to try and none needs special skill:

1. **Select and copy.** Press Ctrl+A on the page, copy, and paste into Notepad. The text layer is pasted in full, including the words under the box, because the box is not part of the text.
2. **Search.** Press Ctrl+F and type a name you suspect is hidden. If the PDF viewer jumps to the black area, the word is still there.
3. **Delete the shape.** In almost any PDF editor, a drawn rectangle or annotation can be clicked and deleted, or hidden by turning off comments and markups when printing.
4. **Pull out the images.** On a scanned page, the original picture of the paper sits under the box untouched. Image extraction tools save it as a separate file, with no box at all.

None of these leaves a trace for the sender to notice. You find out only when someone tells you, which is why testing the saved file before you send it matters more than how careful the black bar looks.

## What about scanned pages?
Many people assume a scan is safe because "there is no text to copy." That is only half right. A scan is an image, so it often has no selectable words, but the image itself still holds the information. A black rectangle drawn on top changes nothing about that image. Worse, some scanners and earlier OCR runs add an invisible text layer to the page, so the words may be searchable after all, without any visible sign.

Real redaction on a scan has to rewrite the pixels. Gold PDF does this on save by rebuilding each redacted page as an image with the bars burned in, then adding the remaining words back as an invisible text layer that leaves out what you removed. The full process, including running OCR first so you can search the scan, is in [how to redact a scanned PDF document](/articles/how-to-redact-a-scanned-pdf-document/).

## A quick test you can run on any "redacted" PDF
If someone sends you a file and says it has been redacted, or you are about to send one yourself, these checks take under a minute:

| Test | How | A safe result |
|---|---|---|
| Copy test | Drag across the black bar, copy, paste into Notepad | Nothing from under the bar appears |
| Search test | Ctrl+F for a word you know was hidden | No match in the black area |
| Shape test | Click the black bar and press Delete | It cannot be selected as a separate object |
| Zoom test | Zoom to 400% on the edges of each bar | No partial letters visible around the edges |
| Properties test | Check the title, author and subject fields | No names or case details |

If any test fails, do not send the file. Go back to the original, redact with a real redaction tool, and test again. A longer version of this checklist is in [how to check if a PDF redaction is secure](/articles/how-to-check-if-a-pdf-redaction-is-secure/).

## Box, Whiteout or Redact: the same page three ways
A worked example makes the difference concrete. Imagine a one-page letter from a clinic that you need to forward to an employer. It shows the patient's name, date of birth, a diagnosis line and the clinic's address. The employer should see only the name and the dates of absence.

- **With a drawn black box.** The page looks right. But press Ctrl+A, copy and paste into Notepad, and the diagnosis line appears in full. The file still contains every word, and the box can be clicked and deleted in a few seconds.
- **With Whiteout.** The diagnosis disappears behind a white patch, and the page looks clean. Exactly the same tests reveal it, because Whiteout only covers. It is meant for tidy corrections, not for secrets.
- **With Redact (R).** You drag over the diagnosis line and the date of birth, then save. Gold PDF rebuilds the page on save, so the words under the bars are no longer in the file. Copy, search and delete tests find nothing, and the rest of the letter stays searchable.

The three versions can look almost identical when printed. The difference only shows when someone works with the file, which is what most people who receive a PDF eventually do.

## Other tools that look like redaction but are not
The black rectangle is the best-known trap, but several other features give the same false sense of safety:

| Feature | Why it seems safe | What is still in the file |
|---|---|---|
| Black or dark highlight | It turns the words solid black | The text, untouched under the highlight |
| Sticky note placed over a word | It covers the word on screen | The word, plus the note itself |
| Cropping a page | The cut-off area disappears from view | Often the whole page, hidden outside the crop box |
| Hiding a layer | The layer vanishes in your viewer | The layer, which another viewer can switch back on |
| Printing to PDF with the box on top | It feels like a fresh file | Usually still text under a shape, unless the page is turned into an image |
| Lowering the opacity of text to zero | Nothing visible | The full text, which copy and search still find |

Each of these changes how the page looks, not what the file holds. A real redaction tool changes what the file holds, then you test it.

## Why this mistake keeps happening
Most people learn to hide information on paper, where a marker really does destroy what is underneath. A PDF behaves more like a stack of transparent sheets: text on one, drawings on another, comments on a third. Covering one sheet with another hides nothing from someone who lifts the top sheet. Offices that switch from paper to PDF often keep the old habit, which is why the safest rule is to treat every black bar as suspicious until the saved file has passed the tests above.

The same habit causes a second, quieter leak. Even when the visible text is removed properly, a name can stay in the document title, the author field, a bookmark or an old comment. Gold PDF clears the document metadata when it saves a redaction, but bookmarks and comments you wrote yourself are worth a quick look. The checklist in [how to remove metadata from a PDF before sharing](/articles/how-to-remove-metadata-from-a-pdf-before-sharing/) covers these places.

## What to do if you already sent a file with black boxes
Finding out after sending is unpleasant, and it happens to careful people. You cannot pull a file back from someone's inbox, but acting quickly limits how far it travels.

1. **Confirm the problem.** Open the exact file you sent, copy the area around a black box and paste it into a text editor. Then you know what was exposed, instead of guessing.
2. **Remove access where you can.** If you shared a link, turn it off or replace the file behind it. If the file is on a website or a shared drive, take it down and check for older versions kept by the service.
3. **Ask the recipients to delete it.** Write plainly: the file sent at a given time was not properly redacted, please delete it and any copies, and confirm when done. Do not repeat the sensitive details in that message.
4. **Make a proper version.** Start from the original document, not from the boxed copy. Redact it, save it under a new name and test it before it goes anywhere.
5. **Tell whoever needs to know.** If the file held other people's personal information, your organisation or the law where you live may require a report within a short time. Ask the person responsible for privacy, or a lawyer, rather than deciding alone.
6. **Change what can be changed.** A leaked password or access code should be replaced. A date of birth cannot be, so warn the person affected to watch for suspicious messages.

## Fixing a file that only has black boxes
If the boxed copy is all you have, you can often still repair it. Do not add more boxes on top. Open the file, press **R** and drag over every place where a box sits, going slightly beyond its edges, so the text and image data underneath are included in the redaction. Then save under a new name.

Afterwards, run the copy, search and shape tests again on every page, not only the ones you remember boxing. Long documents are where one page gets missed. A simple way to stay organised is to write a short list before you start:

| What to list | Example | How to check it |
|---|---|---|
| Names | A witness or a child | Search each first and family name separately |
| Numbers | Account, identity or phone numbers | Search the last four digits |
| Places | A home address | Search the street name |
| Signatures and photos | A signed last page | Look at every page, because search cannot find pictures |

Working from a list turns "I think I got everything" into something you can actually verify. If a colleague can spare ten minutes, ask them to try to recover the information from your finished file. A second pair of eyes often notices the repeated name in a footer or the reference number in a page header that the author has stopped seeing.

## When a black box is still fine
A drawn box is not useless. It is a reasonable choice when nothing under it is secret: hiding a distracting background on a slide you are about to present, masking a layout guide, or covering a printing mark on a page you will print and shred. The rule is simple. If it matters whether someone can read what is underneath, the box is not enough.

> **Common mistakes**
> - Trusting how the page looks on screen instead of testing the saved file.
> - Redacting only the visible page while the name stays in the metadata or in a hidden comment.
> - Emailing the redacted file before searching it.
=====
title: How to Permanently Remove Text From a PDF
description: Deleting or covering text in a PDF often leaves it in the file. Learn how to remove text permanently so it cannot be recovered, free on Windows.
topic: redaction
date: 2026-10-18
modified: 2026-12-31
faq: Does deleting text in a PDF remove it for good? || Not always. Some editors only hide it, and an older copy of the text can remain in the file structure. Use a redaction or secure-save workflow and verify.
faq: How do I remove text from a scanned PDF? || Recognize the text first, then redact the lines you want removed; the page is rebuilt on save.
faq: Will other text on the page stay searchable? || Yes. Gold PDF restores the remaining words as an invisible text layer.
---
To remove text from a PDF permanently, redact it in an editor that rebuilds the page and clears leftovers when you save. In Gold PDF, use the Redact tool (R) for anything secret, or Edit text (E) to replace wording; both rebuild the page on save so the old words are not recoverable.

## Quick steps
1. Open the PDF in Gold PDF.
2. For secrets: press **R** and drag over the text. To replace a line: press **E**, click it and retype.
3. Press Ctrl+S. Edited and redacted pages are rebuilt.
4. Open the result, press Ctrl+F and search for the removed words.

## Why "delete" is not always final
- Some editors mark text as deleted but leave it in the file.
- Incremental saves can keep the previous version of an object.
- Covering text with a white or black shape leaves it intact underneath.
- Metadata and thumbnails can still mention the removed text.

## What a secure rebuild does
Gold PDF turns each affected page into a high-resolution image with your changes burned in, restores the other words as invisible text, and deletes unreferenced objects. The result is a normal PDF whose redacted lines no longer exist in the file. Pages you did not touch are unchanged.

## Trade-offs to know
- Rebuilt pages are images with a text layer, so file size can grow and tiny text is rendered at high resolution rather than as vector text.
- Complex pages with many form fields keep their live fields, but redacted fields are dropped.
- If you only need a cosmetic fix and nothing is secret, you can turn secure saving off in Settings.

## Which removal method fits the job
Not every change to a PDF needs the same tool. The right choice depends on whether the text is secret and whether you want something to appear in its place.

| What you want | Tool in Gold PDF | Is the old text gone after saving? |
|---|---|---|
| Hide a name, number or address for good | Redact (**R**) | Yes, the page is rebuilt with a solid bar |
| Replace wording, such as a date or a typo | Edit text (**E**) | Yes, the page is rebuilt with the new wording |
| Hide something only on screen, nothing secret | Whiteout | No, Whiteout only covers the text |
| Remove text from a scanned page | OCR (**Ctrl+Shift+O**) then Redact (**R**) | Yes, the image is rebuilt with the bar burned in |

The simple rule: if it would matter that someone could read the old text, use Redact or Edit text, never Whiteout or a shape. Whiteout is fine for tidying a layout when nothing underneath is private.

## A worked example: removing a home address from a letter
Say you have a two-page PDF letter with your home address in the letterhead and again in the signature block on page two, and you want to send it to someone who should not have your address.

1. Open the letter in Gold PDF and use **Save as** to create a copy named something like "letter-shared.pdf". The original stays untouched.
2. Press **Ctrl+F** and search for the street name, the house number and the postal code separately. You find the address on page one and page two, plus the postal code alone in a footer you had not noticed.
3. Press **R** and drag a box over each of the three places, a little larger than the text.
4. Press **Ctrl+S**. Gold PDF rebuilds both pages.
5. Close the file and reopen it. Search again for the street name, the number and the postal code. There are no results.
6. Drag across each black bar and paste into Notepad. Nothing comes back.
7. Open the document properties and check that the title and subject do not contain the address.

If you only wanted to change the address to a new one, you would use **E** instead: click the line, retype it, and save. The page is rebuilt the same way, so the old address does not survive under the new one.

## Places text survives outside the page
Removing text from the visible page is only part of the job. The same words can appear in other parts of the file:

- **Bookmarks.** A bookmark titled with a person's name or a project code.
- **Document properties.** The title, subject, author and keywords fields.
- **Comments and annotations.** Sticky notes and markup that quote the text you removed.
- **Attachments.** Files embedded inside the PDF, such as the original spreadsheet.
- **The file name.** A name like "Smith-salary-2026.pdf" says it all.

Check each of these before you share. The steps for properties and other hidden information are in [how to remove metadata from a PDF before sharing](/articles/how-to-remove-metadata-from-a-pdf-before-sharing/), and a full test routine is in [how to check if a PDF redaction is secure](/articles/how-to-check-if-a-pdf-redaction-is-secure/).

## Removing the same text in many places
A name or account number rarely appears only once. In a long report, a contract or an exported email thread, the same detail can show up in a heading, in the body, in a table and in a footer on every page. Missing one copy undoes the work on all the others.

Work through the file in a fixed order, so nothing depends on memory:

1. Write down every form of the text you want removed. For a person, that can be the full name, the surname alone, initials, an email address and a phone number. For an account, the full number and the last four digits.
2. Press **Ctrl+F** and search for each form in turn. Note the page of every hit before you start marking.
3. Go page by page, press **R** and mark each hit. Mark generously: a box slightly larger than the words also covers the tops and tails of letters.
4. Look at the pages with your own eyes as well. Search only finds real text, so a name inside a logo, a stamp or a photo of a document will not show up.
5. Press **Ctrl+S**, reopen the file and run every search again.

If the same detail appears on so many pages that marking each one is impractical, consider whether those pages are needed at all. Removing whole pages before redacting the rest is often faster and leaves less to check. The method is in [how to delete pages from a PDF for free](/articles/how-to-delete-pages-from-a-pdf-for-free/).

## Removing text from scanned and mixed pages
A scanned page is a picture of paper. The words on it are pixels, so there is no text to delete, and a search finds nothing until the page has been recognized. Many PDFs are mixed: typed pages from a word processor with a few scanned pages, such as a signed form, added at the end.

| Page type | How to tell | How to remove text for good |
|---|---|---|
| Typed (real text) | You can select single words with the mouse | Redact with **R**, or replace with **E**, then save |
| Scanned (image only) | Dragging selects nothing, or the whole page | Run OCR with **Ctrl+Shift+O**, then redact with **R** and save |
| Scanned with an OCR layer | You can select words, but the page looks like a photo | Redact with **R**; the image and the hidden text are both rebuilt on save |
| Handwriting or stamps | Search finds nothing even after OCR | Mark the area by eye with **R** and save |

OCR is what makes the scanned text findable, not what removes it. The removal itself happens when the redacted page is rebuilt on save. On a scanned page, that rebuild burns the bar into the image, so the covered words are no longer in the picture or in the text layer. For more on recognizing scans, see [how to OCR a scanned PDF for free](/articles/how-to-ocr-a-scanned-pdf-for-free/).

One honest limit: OCR can misread blurred or unusual text, so a search after OCR may still miss a copy of the word. On scanned pages, always look as well as search.

## Old copies that still hold the removed text
Removing text from one file does nothing to the other copies of it. A PDF that has been worked on for a week often exists in several places, and each one still contains the original wording.

| Where a copy may be | Why it is easy to miss | What to do |
|---|---|---|
| The original in your folder | Its name is almost the same as the cleaned file | Rename the clean file clearly and move the original elsewhere |
| Sent and received email | The attachment stays with the message | Send only the new file, in a new message rather than a reply that carries the old one |
| Cloud storage | Many services keep earlier versions of a file | Upload the clean copy as a new file, not as a new version of the old one |
| The source document | The word processor file still has the full text | Do not share it together with the PDF |
| Downloads folder and backups | Copies are made without you noticing | Search your computer for the file name |

Keep the original if you may need it, but store it apart from the file you intend to share. Mixing them up is one of the simplest ways to leak something you had carefully removed.

If the full version has already gone out, a cleaned copy will not call it back. Ask the recipient to delete the first file, replace any shared link, and treat the exposed detail as known. A password or an access code should be changed, not only removed from the document.

## Can the reader work out what you removed?
Text can be gone from the file and still be easy to guess. A black bar shows where something was and roughly how long it was. The sentence around it may do the rest.

Take this line: "The payment of [removed] was sent to our only supplier in Haifa." The amount is gone, but the supplier may be obvious to anyone who knows the company. Before you save, read each page as a stranger would and ask three questions:

1. **Does the sentence still point to the answer?** If so, redact a longer piece, or the whole sentence.
2. **Does another page give it away?** A total, a table row or an appendix can reveal a figure you hid on page one. If a table shows two parts and their sum, hiding one part achieves nothing.
3. **Does the length of the bar help?** When there are only two possible names, one short and one long, the size of the bar can be enough. Make the bars wider than the words, and similar in size.

This matters most for names in small groups, prices in a bid and anything that can be calculated. No editor can judge it for you, because the software sees words and not what your reader already knows.

For material that will be published rather than sent to one person, go a step further and follow [how to anonymize a PDF before publishing it](/articles/how-to-anonymize-a-pdf-before-publishing-it/). For contracts, where defined terms and schedules repeat the same details, see [how to redact a contract before sharing it](/articles/how-to-redact-a-contract-before-sharing-it/).

> **Common mistakes**
> - Using Whiteout for confidential data.
> - Forgetting to search the saved file.
> - Sharing the original instead of the redacted copy.
> - Searching only for the full phrase and missing parts of it, such as a postal code on its own.
> - Leaving the removed text in a bookmark, comment or the file name.

Related: [Does drawing a black box redact a PDF](/articles/does-drawing-a-black-box-redact-a-pdf/) and [how to remove metadata from a PDF](/articles/how-to-remove-metadata-from-a-pdf-before-sharing/).
=====
title: How to Redact a PDF for Free on Windows
description: Redact a PDF for free on Windows with a tool that truly removes the text. Offline, no account, no watermark — step by step with Gold PDF.
topic: redaction
date: 2026-10-18
modified: 2026-12-21
faq: Is there a free PDF redaction tool for Windows? || Yes. Gold PDF is free, works offline and removes redacted content from the file when you save.
faq: Do I need an account? || No account, no upload and no watermark.
faq: Can I redact without A? || Yes. Gold PDF covers the common redaction workflow without A.
---
You can redact a PDF for free on Windows with Gold PDF: install it, open the file, mark the sensitive parts with the Redact tool and save. It works offline, adds no watermark and removes the redacted content from the saved file.

## Quick steps
1. Download and run the Gold PDF installer (no admin rights needed).
2. Double-click your PDF.
3. Press **R**, drag over each sensitive item.
4. Save as a new file with Ctrl+Shift+S.
5. Verify by searching the saved PDF.

## What "free" should mean
Some tools are free but add a watermark, limit pages, or require you to upload the file to a website. Uploading a confidential document just to redact it defeats the purpose. A local, offline tool keeps the file on your computer. Gold PDF has no account, no page limit and no watermark.

## Tips for accurate redaction
- Zoom in before dragging so the box covers every character.
- Use Ctrl+F first to find every occurrence of a name, then redact each one.
- Check headers, footers and stamps on every page.
- For scans, run Recognize text before searching.

## What stays and what goes
Redacted words, their pixels and the document metadata are removed on save. The rest of the page stays searchable through an invisible text layer. Open the saved file's properties and search again to confirm.

## Free ways to hide text on Windows, compared
Windows users usually reach for whatever is already installed. Not all of those options remove the text, and the difference only shows up after the file has been sent.

| Method | Cost | Is the text removed? | File leaves your PC? |
|---|---|---|---|
| Black rectangle or highlight in a PDF viewer | Free | No, the text is still underneath | No |
| Print to PDF after covering the text | Free | Usually, but the whole document becomes flat images and loses searchable text | No |
| Online redaction website | Often free with limits | Depends on the site | Yes, the file is uploaded |
| Paid desktop editor with a redaction feature | Subscription or licence | Yes, when the redaction is applied | No |
| Gold PDF Redact tool (**R**) | Free | Yes, redacted pages are rebuilt on save | No |

Covering text and then printing to PDF can work as a last resort, but it turns every page into a picture, so nobody can search or copy the parts that were never secret, and it is easy to forget that a layer or comment survived. A shape or highlight on its own never removes anything; the reasons are in [does drawing a black box redact a PDF](/articles/does-drawing-a-black-box-redact-a-pdf/).

## A worked example: a payslip for a rental application
Say a letting agent asks for your latest payslip, and you want them to see your salary but not your tax reference, your home address or your bank account number.

1. Open the payslip in Gold PDF and press **Ctrl+Shift+S** to save a copy named "payslip-for-agent.pdf". The original stays private.
2. If the payslip came as a scan or a phone photo, press **Ctrl+Shift+O** to run OCR so its text can be searched.
3. Press **Ctrl+F** and search for the last four digits of the account number, the tax reference and your street name. Note each page with a hit.
4. Press **R** and drag a box over each item, slightly larger than the text. Leave the salary, the employer and the pay date visible.
5. Press **Ctrl+S**. Only the page you redacted is rebuilt.
6. Close and reopen the copy, then search again for each item. There should be no results.
7. Rename the file if its name contains your name or an employee number you do not want to share.

The same routine works for bank statements; the details for account numbers are in [how to redact bank account numbers in a PDF](/articles/how-to-redact-bank-account-numbers-in-a-pdf/).

## How long does free redaction take?
For a short document, most of the time goes into finding things, not marking them. Pressing **R** and dragging takes seconds per item. Searching for every form of a name, reading headers and footers, and testing the saved copy is what makes a redaction reliable, so budget time for that part, especially on long or scanned files. The test steps are in [how to check if a PDF redaction is secure](/articles/how-to-check-if-a-pdf-redaction-is-secure/).

## Redacting several files in one sitting
Sometimes the job is not one payslip but a folder of them: a set of invoices, a year of statements or a pile of scanned letters. A steady routine matters more than speed, because one missed page in one file is enough to leak a detail.

1. **Make a working folder.** Copy the files into a new folder called something like "to-send" and work only on those copies. The originals stay where they are.
2. **Write a list of what must go.** For example: the account number, the tax reference, the home address, a phone number. Use the same list for every file, so you do not decide again each time.
3. **Search every file for every item.** Press **Ctrl+F** in each document and look at each hit. Names and numbers can be written in more than one way, such as "12 34 56" and "123456", so search for part of the value as well.
4. **Mark, then save once per file.** Press **R**, drag over each item, and press **Ctrl+S** when the file is finished. Redaction rebuilds the marked pages on save, so saving after every box is not needed.
5. **Test each saved copy.** Reopen it and search for the items again. Zero results is the goal.
6. **Check the file name and properties.** A name such as "smith-john-statement.pdf" can reveal what the contents were meant to hide.

A table helps you keep track on a long batch:

| File | Items searched | Pages marked | Saved | Retested |
|---|---|---|---|---|
| statement-jan.pdf | account no., address | 1, 3 | yes | yes |
| statement-feb.pdf | account no., address | 1, 2, 4 | yes | no |

Anything with a "no" in the last column is not ready to send. Scanned files need one extra step first: run OCR with **Ctrl+Shift+O** so the text can be found by search. The OCR in Gold PDF bundles English and Hebrew; for other scripts, check the result by eye on every page instead of trusting the search.

## What to do when the numbers do not match
Sometimes the search finds fewer hits than you can see on the page. This usually means the text is part of an image, such as a logo, a stamp or a photographed signature, and not real text. The search cannot find it, but the reader can, so mark it by eye. It can also mean the characters are separated, for example by spaces or line breaks. Searching for just a short piece of the value will usually find them.

If a search finds a hit and you cannot see it, the text may be tiny, white or outside the visible page. Mark the page area anyway. After saving, the rebuilt page should no longer contain it, and the follow-up search will confirm that.

## Redacting on a work laptop or a shared Windows PC
Many people need to redact a file on a computer they do not fully control: an office laptop, a library PC or a family computer that several people use. A few habits keep the private version of the file from lingering where others can find it.

- **Install without admin rights.** The Gold PDF installer does not need administrator rights, so you can usually install it on a managed laptop without asking IT. If your workplace has rules about installing software, follow them first.
- **Work outside synced folders.** Folders that sync to a cloud drive upload every saved version, including the unredacted one. Copy the file to a local folder that does not sync, redact it there and move only the finished copy.
- **Watch the Downloads folder.** Email attachments often land in Downloads and stay there. Once the redacted copy is sent, delete the original download if you no longer need it, and empty the Recycle Bin.
- **Close the file when you finish.** On a shared PC, the next person could open the editor and see the last document. Close it and, if needed, sign out of Windows.
- **Do not print to test.** Printing an unredacted page on a shared printer leaves a paper copy in the tray. Test by searching the saved file instead.

## Which redaction job needs which Windows tool?
Not every privacy task on Windows is a redaction. Choosing the right tool first saves time and avoids a false sense of safety.

| Job | Right tool in Gold PDF | What it does |
|---|---|---|
| Hide a name, number or address on a page | Redact (**R**), then save | Removes the text and pixels under the box when the page is rebuilt |
| Tidy a small typo or blank out a printed label | Whiteout | Only covers what is underneath; nothing is removed |
| Stop strangers from opening the whole file | Password (AES-256) | Encrypts the file; anyone with the password sees everything |
| Find text on a scanned page before redacting | OCR (**Ctrl+Shift+O**) | Adds a searchable text layer so Ctrl+F can find each item |
| Send a smaller file after redacting | Reduce file size | Rebuilds pages as images with a searchable text layer; forms and links are not kept in that copy |

The most common error is reaching for Whiteout because it looks the same as a redaction box on screen. It is meant for cosmetic edits, not for secrets. If a detail must not be recoverable, use **R**. A password is a separate layer of protection: it decides who can open the file, while redaction decides what is left inside it. For sensitive documents you may want both, in that order.

## What Gold PDF does and does not do for redaction
Gold PDF is free and runs offline on Windows, macOS, Linux and Android; there is no iPhone version yet. Its Redact tool rebuilds the marked pages when you save, so the covered text and image pixels are gone from the saved copy, and it removes document metadata on save. It does not decide what is sensitive for you, does not find every form of a name by itself, and cannot remove text you did not mark. It also does not keep a legal log of what was redacted, so if you need a record for a court or an information request, write the list yourself as you work.

> **Common mistakes**
> - Redacting on the first page only.
> - Leaving the author name in the metadata.
> - Saving over the original.
> - Using a highlight or shape and assuming the text is gone.
> - Uploading a confidential file to a website just to redact it.
> - Testing the first file of a batch and assuming the rest are the same.

See also [how to redact a PDF so it cannot be undone](/articles/how-to-redact-a-pdf-so-it-cannot-be-undone/) and the overview page [Redact a PDF](/redact-pdf/).
=====
title: How to Check if a PDF Redaction Is Secure
description: Test whether a redacted PDF really hides the text: search, copy, inspect metadata and more. A simple checklist before you share a file.
topic: redaction
date: 2026-10-18
modified: 2027-01-02
faq: What is the fastest test for a redacted PDF? || Open the saved file, press Ctrl+F and search for a redacted word; then select the area, copy and paste it into a text editor.
faq: Can metadata reveal redacted names? || Yes. Title, author and comments can contain names, so clear them as part of redaction.
faq: Should I test the original or the saved copy? || Always test the saved copy you intend to share.
---
To check that a PDF redaction is secure, test the saved file: search for each redacted word, select and copy the covered area, and inspect the document properties and metadata. If nothing appears in any of these tests, the redaction removed the content.

## Five-minute checklist
1. **Search.** Press Ctrl+F and search for every redacted word and number. Zero results is the goal.
2. **Copy.** Press Ctrl+A, copy, paste into Notepad, and read it. Redacted text must be missing.
3. **Select the box.** Drag across the black bars; nothing should highlight underneath.
4. **Properties.** Check title, author and subject. Empty or neutral is best.
5. **Open in another viewer.** A second program should show the same thing.

## What the tests reveal
- A found word means the text is still in the file (a cover-only box).
- Pasted text with fragments means partial removal.
- A name in the title or author means metadata remained.

## How Gold PDF helps
Gold PDF rebuilds redacted pages, restores only non-redacted words as invisible text and clears metadata on save. You can reopen the saved file in the same window and run the tests immediately. For the process see [how to redact a PDF so it cannot be undone](/articles/how-to-redact-a-pdf-so-it-cannot-be-undone/).

> **Common mistakes**
> - Testing the file before saving.
> - Checking only the first page.
> - Ignoring images that contain text — recognise and redact those as well.

## Test results and what to do next
Each test answers a different question, so a pass on one does not prove the others. Use this table to read the results and decide on the fix.

| Test | What a pass looks like | What a fail means | Fix |
|---|---|---|---|
| Search (Ctrl+F) | No results for any redacted word | The text is still in the file | Redact it with R and save again |
| Copy and paste | Pasted text skips the redacted parts | A cover was used instead of a redaction | Remove the cover, redact the area, save |
| Select the bars | Nothing highlights under the bar | Text sits beneath a shape | Same as above |
| Zoom to 400% | No edge of a letter shows around the bar | The box was too small | Draw a slightly larger box over the same spot |
| Properties | Title, author, subject show nothing private | A name or number is in the metadata | Clear the fields and save a new copy |
| Second viewer | Same result as in your editor | The first program hid something the file still holds | Treat it as a failed redaction and redo it |

If any test fails, do not try to patch the file you were about to send. Go back to your original, redact again and save a fresh copy, then run every test on the new file from the beginning.

## A worked example
Imagine a four-page letter that names a customer, Jane Doe, and her account reference, 55-0193. You redact both on page one and save.

1. Reopen the saved file and search for **Doe**. One result appears, on page three, in a sentence you missed. The redaction on page one worked, but the document is not safe yet.
2. Search for **0193**, the last part of the reference. No results. Search for **55**, and step through the hits: they are amounts and dates, not the reference.
3. Press Ctrl+A, copy and paste into Notepad. Read the pasted text for **Jane** on its own, since a search for the surname would not catch a line that uses only her first name. It turns up in a greeting on page four.
4. Open the document properties. The title still reads "Letter to Jane Doe" because it was set when the letter was written.

After fixing all three problems, save a new copy and run the full checklist again. This is the usual pattern: the first pass removes the obvious items, and the tests find the rest.

## Words that are easy to miss
Search finds only the exact text you type, so build a short list of variants before you start testing:

- **Name forms:** first name alone, surname alone, initials, and possessives such as "Doe's".
- **Number formats:** with and without spaces or dashes, and the last four digits on their own.
- **Headers and footers:** a case number or name repeated on every page.
- **Scanned pages and images:** search sees nothing in a picture until you run OCR (Ctrl+Shift+O in Gold PDF), so test those pages after recognition, and read them by eye as well.
- **Comments and form fields:** a note or a filled field can hold the same name as the page text.

The [black box test](/articles/does-drawing-a-black-box-redact-a-pdf/) explains why covers fail these checks, and [how to redact a scanned PDF document](/articles/how-to-redact-a-scanned-pdf-document/) covers the extra steps for scans.

## Test every page, not only the pages you redacted
A common weakness is to test the page you worked on and stop. Private details travel through a document in more places than the paragraph where they first appear. Before you share the file, go through it in a fixed order so that nothing depends on your memory.

1. **Run the search tests first.** Search is quick and finds the easy leaks across all pages at once. Write down every hit and its page number.
2. **Read each page at normal size.** Look at headers, footers, page numbers, captions, tables and footnotes. A case number is often repeated in a footer that you never clicked on.
3. **Zoom in on every black bar.** At 400% you can see whether a letter edge, a descender or the top of a tall letter peeks out above or below the bar.
4. **Copy the whole document into a text editor.** Scroll through the pasted text and look for the names and numbers on your list. Fragments are a sign of partial removal.
5. **Check the properties and any comments.** Do this last, on the saved file, because saving is what clears the metadata.

A small log helps when a document is long. Write the page number, the item and the result for each check, and mark each line as pass or fail. A log of ten lines is enough for most letters, and it gives you something to show a colleague or a client if they ask how you verified the file.

## What a pass does not prove
A clean result tells you that the tests you ran found nothing. It does not prove that nothing is there. Keep these limits in mind:

- **Search only finds typed text.** A scanned page has no text until OCR runs, so a name in a photo of a letter will not appear in a search. Read those pages by eye.
- **Misspellings slip through.** If the original wrote "Jon" and you searched for "John", the search passes while the name stays in view. Look at the page as well as the search results.
- **Another person may recognise context.** Even with a name removed, an address, a job title and a date together can identify someone. Redaction removes the words you mark; it does not decide what is sensitive. For that decision, see [how to anonymize a PDF before publishing it](/articles/how-to-anonymize-a-pdf-before-publishing-it/).
- **Older copies exist.** If you emailed the unredacted version earlier, or kept it in a shared folder, testing the new file does not recall the old one.

## When to run the tests again
Treat the checks as part of the sending process, not as a one-off. Run the full list again whenever you save a new version, whenever someone else edits the file after you, and before you attach it to an email or upload it. A change made after your last test, even a small typo fix, can reopen a page, so the last version you test must be the exact file you send.

If you handle many files, keep a template of the checklist and your list of words to search for. Reusing the list stops you forgetting a variant, and the habit takes only a few minutes per document.

## How to check a redacted PDF that someone sent you
Sometimes you are on the receiving end: a colleague, a supplier or an office sends a redacted file and you have to decide whether it can be passed on. You do not have the original, so you cannot search for the hidden words by name. Test the structure instead.

1. **Work on a copy.** Leave the received file as it is, in case you need to show what arrived.
2. **Try to select across each bar.** Drag from the word before the bar to the word after it, copy, and paste into a text editor. Anything between the two words that you cannot see on the page is a leak.
3. **Search for patterns.** Look for "@", "+", a currency sign, or words such as "Mr", "Ms", "born" and "account". These often sit next to private details.
4. **Click the bar itself.** If it can be selected, moved or deleted like a shape, it is only a cover.
5. **Look at what the bar fails to hide.** A short bar after "Dear" and a matching name in the email subject can give the answer away without any technical fault.

If you find a leak, do not forward the file, and do not paste the exposed text into your reply. Tell the sender which page has the problem and ask for a new copy. They may also need to recall versions sent to other people.

## Where else a redacted PDF can keep the text
A page can pass the search test while the same detail sits somewhere that page search does not look. Check these places when the document matters.

| Place | How to look | What to do if something is there |
|---|---|---|
| Form fields | Click the boxes, including empty-looking ones | Clear the value, or redact the field area |
| Comments and sticky notes | Open each note and read it | Delete the note and save a new copy |
| Bookmarks | Read the bookmark list beside the page | Rename or remove entries that hold names |
| Links | Hover over links near the redacted text | Remove links with a name or email address |
| Attached files | Look for an attachments panel in your viewer | Remove them, or make a new PDF without them |
| The file name | Read it aloud | Rename it before sending |

The file name is the one people forget. A perfect redaction inside "Jane-Doe-medical-letter.pdf" has already failed.

## A quick rule for passing or failing a file
Mixed results tempt people to talk themselves into sending. A simple rule avoids that: one failure on any page fails the whole file. Fix it in the source copy, save under a new name and begin the tests again.

Before you send, answer three questions. Did you test the exact file you are attaching? Did you read every scanned page by eye? Would you be comfortable if the recipient ran the same tests? If any answer is no, the file is not ready. For very sensitive material, ask a second person to run the checklist without telling them where the redactions are. They read what is on the page, while you tend to see what you meant to put there.

Also read [does drawing a black box redact a PDF](/articles/does-drawing-a-black-box-redact-a-pdf/).
