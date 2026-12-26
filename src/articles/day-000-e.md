=====
title: Is Online PDF Editor Safe for Confidential Documents
description: Is it safe to edit confidential PDFs on a website? What gets uploaded, what can go wrong, and safer offline options for private files.
topic: compare
date: 2026-10-18
modified: 2026-12-15
faq: Is an online PDF editor safe for contracts? || It depends on the provider's retention, encryption and policies; uploading always adds a third party. For highly confidential files an offline editor avoids the risk.
faq: What should I check on an online tool? || Retention period, encryption, where files are stored, whether files are used for training, and who can access them.
faq: What is the safest alternative? || Edit locally with an offline tool such as Gold PDF so the file never leaves your computer.
---
An online PDF editor can be safe for low-risk documents, but for confidential files it adds risk, because your document is uploaded to someone else's server. For contracts, IDs, medical or financial papers, an offline editor such as Gold PDF avoids that exposure entirely.

## What happens when you upload
Your file travels to a server, is processed, and may be stored for a period. Even with good security, you rely on the provider's policies, staff access, backups and legal requests.

## Questions to ask any online tool
1. How long are files kept, and can I delete them?
2. Is the file encrypted in transit and at rest?
3. Where is it stored (country)?
4. Is it used for analytics or AI training?
5. Does the free plan watermark or limit the output?

## How the risk adds up: where a copy of your file can end up
Uploading is not one event but several. Each stage below is a place where a copy of your document can exist, and each is controlled by someone other than you.

| Stage | What happens | Who controls it |
|---|---|---|
| In transit | The file travels over the network, normally encrypted | You, your network and the provider |
| Processing | The server opens, converts and edits the file | The provider |
| Temporary storage | The edited file waits for you to download it | The provider |
| Backups and logs | Copies and file names may be kept for recovery or diagnostics | The provider |
| Support and staff access | Some staff may be able to open files to fix problems | The provider |
| Legal requests | A provider may be required to hand over data it holds | The provider and the law |

A good provider handles each stage carefully, and many deletion promises are honest. The point is that you cannot verify them. With an offline editor there is only one copy, on your disk, and the table collapses to a single row that you control.

## A simple way to decide
Ask what would happen if a stranger read the document. If the answer is "nothing much", such as a public flyer or a menu, an online tool is a reasonable convenience. If the answer is "someone could be harmed, embarrassed or sued", such as a signed contract, a passport scan, a payslip, a medical letter or a bank statement, do the work offline.

- **Low risk:** public documents, drafts with nothing personal, files you would happily post on a notice board.
- **Medium risk:** internal business papers. Check retention and training policies, redact first and use an offline tool if in doubt.
- **High risk:** identity documents, health, legal, financial and anything covered by a confidentiality agreement or privacy law. Keep these off upload sites.

## Common worries, answered plainly
**"The site says files are deleted after an hour."** That may be true, but you cannot confirm it, and the file existed on their server for that hour. Backups and logs are not always covered by the promise.

**"The connection is encrypted, so it is safe."** Encryption protects the file while it travels. It does not stop the provider, or anyone who gets into the provider's systems, from reading it once it arrives.

**"I will just delete my account afterwards."** Deleting an account does not always delete the files, and it cannot recall copies already made.

**"I redacted the sensitive part online."** If the redaction happened on their server, the unredacted file was uploaded first. Redact on your own computer, then upload the clean copy if you must. The offline method is in [how to redact text in a PDF on a laptop offline](/articles/how-to-redact-text-in-a-pdf-on-a-laptop-offline/).

## What to do if you already uploaded something sensitive
Do not panic, but act in order. Delete the file from the service if it offers that option and note when you did. Change any passwords that were visible in the document. If it held an account number, tell your bank that the number may have been exposed and watch for unusual activity. If it held someone else's data, such as a client's, follow your organisation's rules about reporting it. Then switch to an offline workflow for the next file so it does not happen again.

## A worked example: an HR letter that has to be shared
Imagine you need to send a signed employment letter to a mortgage broker. It contains your salary, your ID number, your home address and your employer's bank details, and the broker only needs the salary and the job title. A free web editor looks like the quick way to black out the rest.

Here is what that really involves, and what the offline route looks like instead.

| Step | Online editor | Offline editor on your PC |
|---|---|---|
| Open the file | The whole letter is uploaded first | The file is opened from your own disk |
| Mark the ID and bank details | Done on a remote server, or in your browser after the upload | Done on your computer |
| Save the result | You download a new file; the upload may remain on the service for a period you did not choose | You save a new file next to the original |
| Where copies exist | Your computer, the service, possibly its backups and logs | Your computer only |
| What you must trust | The provider's retention, security and staff | Your own machine |

The first column is not automatically unsafe. Many providers are careful and delete files quickly. The point is that you cannot see how they do it, and the letter held everything an identity thief wants before you even got to the redaction step.

With an offline editor the sequence is short. Open the letter in Gold PDF, press **R** and mark the ID number, address and bank details, then **Ctrl+S** to save a copy with a new name. Close and reopen that copy, search for a digit from the ID number with Ctrl+F, and try copying across a bar into Notepad. If nothing comes out, send the clean copy and keep the original in your own records.

### A quick rule of thumb for deciding
Ask what would happen if the file turned up somewhere you did not intend. A flyer or a menu: nothing. A signed contract, a payslip or a medical letter: possible fraud, embarrassment or a breach of someone else's trust. The higher the cost, the more reason to use a tool that never receives the file in the first place. Convenience matters for ordinary documents, but it is a poor reason to upload anything with an ID number in it.

## Offline is safer, but check that it really is offline
Claiming that a tool works offline is easy; confirming it takes two minutes. Before you trust any editor with a confidential file, test it yourself.

1. Disconnect from the network: turn off Wi-Fi or unplug the cable.
2. Open the confidential file in the editor.
3. Do the job you need: edit a line, redact a number, run OCR, save a copy.
4. Reopen the saved file and check the result.

If every step works with the network off, the file cannot have been sent anywhere during that work. If a feature stops working, the tool depends on a server for it, and you should assume that feature uploads your document.

| Feature | Works with the network off in Gold PDF? | Notes |
|---|---|---|
| Edit text (E) | Yes | Done on your device |
| Redact (R) | Yes | The page is rebuilt on save, so the covered text is removed |
| OCR (Ctrl+Shift+O) | Yes | English and Hebrew are bundled |
| Signatures, forms, password protection | Yes | AES-256 passwords are applied locally |
| Gold AI | No | Needs internet and your own key; it sends the document text to the provider you choose, only when you press Run |

The last row is the honest exception. An AI assistant has to send text somewhere, so keep that feature for documents you are comfortable sharing with that provider, and leave it alone for the confidential ones.

### Protect the copy on your own computer too
Keeping a file local removes the upload risk, not every risk. A confidential PDF can still leak from your own machine, so a few cheap habits are worth adding:

- **Work on a copy** and keep the original in a folder only you can reach.
- **Name files sensibly and clean up.** Delete the draft versions you no longer need once the final copy is saved.
- **Password protect before you email.** A file sent without a password can be read by anyone who sees the message.
- **Use a screen lock** and keep your system updated, so a lost or shared laptop is not an open door.
- **Share through a channel you trust** and tell the recipient what to do with the file afterwards.

None of this is complicated, and it moves the control back to you. The point of choosing an offline editor is not that the internet is dangerous. It is that the fewer places a confidential document exists, the fewer places it can be lost.

## Safer habits
- Use offline tools for confidential files.
- Redact before uploading anywhere.
- Remove metadata: [how to remove metadata from a PDF](/articles/how-to-remove-metadata-from-a-pdf-before-sharing/).
- Password protect when you email: [how to password protect a PDF](/articles/how-to-password-protect-a-pdf-for-free/).

## Offline option
Gold PDF edits, redacts and recognises text on your PC. Only its optional AI assistant sends the document text to the provider you choose, and only when you press Run.

> **Common mistakes**
> - Uploading first, redacting later.
> - Assuming "secure" on a website means "private".
=====
title: Best Free PDF Redaction Tool for Windows
description: What makes a good free PDF redaction tool: real content removal, metadata cleaning, OCR and offline use — and how Gold PDF measures up.
topic: compare
date: 2026-10-18
modified: 2026-12-26
faq: What makes a redaction tool trustworthy? || It must remove the underlying text and image data, clear metadata and let you verify the saved file.
faq: Is Gold PDF's redaction real? || Redacted pages are rebuilt on save so the original content is not in the file; verify by searching the saved PDF.
faq: Can it redact scans? || Yes, run OCR first so words can be found and redacted.
---
The best free PDF redaction tool for Windows is one that truly removes the covered content, clears metadata and runs offline. Gold PDF does this: redacted pages are rebuilt on save, metadata is cleared, and everything happens on your PC at no cost.

## Checklist for any redaction tool
| Requirement | Why |
|---|---|
| Removes underlying text | Boxes alone leak |
| Handles scans (OCR) | Images hide words too |
| Clears metadata | Names hide in properties |
| Works offline | No upload of secrets |
| Lets you verify | Trust, but test |

## Gold PDF's method
Draw Redact boxes (R), save, and each affected page is rebuilt as a high-resolution image with an invisible text layer for the rest; orphaned objects and metadata are removed. Test it with [how to check if a PDF redaction is secure](/articles/how-to-check-if-a-pdf-redaction-is-secure/).

## How to test a redaction tool before you trust it
A product page saying "secure redaction" tells you little. A ten-minute test on a dummy file tells you a lot, and you can run it on any free tool you are considering.

1. **Make a test PDF.** Type a short page in a word processor with a made-up name, a fake account number and a sentence you will keep, then export it as a PDF.
2. **Redact two items.** Cover the name and the account number with the tool's redaction feature and save under a new filename.
3. **Search the saved file.** Open it and press Ctrl+F for the name. A real redaction finds nothing.
4. **Copy and paste.** Select the area around the black bar, copy, and paste into Notepad. Nothing from under the bar should appear.
5. **Check the kept text.** Search for a word from the sentence you kept. If the tool is good, it is still found, so the page stays usable.
6. **Look at the properties.** Open the document properties and check that the title, author and subject do not repeat what you removed.

If a tool fails step 3 or 4, it is drawing boxes, not redacting.

## Redaction vs other "hide" features
Many free editors offer something that looks like redaction. Only one of these approaches actually removes content.

| Feature | What it does | Content still in file? |
|---|---|---|
| Black rectangle or highlight | Draws a shape on top | Yes |
| Whiteout | Covers with a white box | Yes |
| Printing to PDF | Flattens some layers, keeps text in many cases | Often yes |
| Redact and rebuild on save | Rewrites the page without the covered content | No |

In Gold PDF, plain Whiteout only covers, which is useful for tidying a layout but not for hiding secrets. Redact (R) is the tool to use when content must leave the file. The difference is explained further in [what is the difference between redacting and whiteout](/articles/what-is-the-difference-between-redacting-and-whiteout/).

## Redacting a scanned document
Scans are where many free tools fall short. A scan is an image, so a word search finds nothing until the page has been recognised, and you cannot redact what you cannot find. In Gold PDF, run **Recognize text** (Ctrl+Shift+O) first; English and Hebrew are bundled and recognition runs on your PC. Then search for each name or number, draw Redact boxes over every hit, and save. The page is rebuilt with the bars burned into the image, so the pixels under them are gone, not just covered. Step-by-step instructions are in [how to redact a scanned PDF document](/articles/how-to-redact-a-scanned-pdf-document/).

## Who a free offline tool suits
A free desktop tool fits people who redact occasionally and care about privacy: a tenant sending bank statements, a small business sharing a contract, an HR team removing a salary before forwarding a letter. Because nothing is uploaded, it also suits files that should never touch a third-party server. Teams that redact thousands of pages a week, need audit logs, or must follow a specific court or agency workflow may need dedicated case software instead.

## Types of free redaction options on Windows
"Free" covers several very different kinds of tool. Before choosing, it helps to know which kind you are looking at, because each has a different risk profile.

| Type of tool | Where the file goes | Typical catch | Good for |
|---|---|---|---|
| Free desktop editor with true redaction | Stays on your PC | Fewer workflow features than paid case software | Occasional private redaction |
| Free tier of a paid desktop editor | Stays on your PC | Redaction often locked behind a subscription; some add watermarks | Trying a paid product |
| Online redaction website | Uploaded to a server | You cannot verify deletion of your copy; daily limits | Non-sensitive files only |
| Drawing tools in a viewer | Stays on your PC | Only covers content; text remains underneath | Visual mark-up, not secrets |
| Print to PDF after covering | Stays on your PC | Text often survives the print; metadata may remain | Not recommended for redaction |

The first row is the one that combines no cost, no upload and real removal. Gold PDF sits there. If you are weighing the online option, read [is an online PDF editor safe for confidential documents](/articles/is-online-pdf-editor-safe-for-confidential-documents/) first.

## A worked example: redacting a bank statement on Windows
A tenant is asked to send three months of bank statements to a letting agent, who only needs to see the name, the salary deposits and the balance. Everything else, including the full account number and the list of purchases, should go.

1. They open the first statement in Gold PDF and press **Ctrl+F** for the account number. The statement was downloaded from online banking, so the text is real and the search finds it on every page. (Had it been a scan, they would run Ctrl+Shift+O first.)
2. They press **R** and draw Redact boxes over the account number on each page, leaving the last four digits visible so the agent can match it.
3. They draw a wider Redact box over the block of purchase lines, keeping the salary lines and the closing balance.
4. They save under a new name with Ctrl+Shift+S. The affected pages are rebuilt, and orphaned objects and metadata are removed.
5. They reopen the saved copy and search for the full account number and for a shop name from the purchases. Both searches find nothing. A search for the word "salary" still works, so the kept text is intact.
6. They repeat for the other two months and send only the redacted copies.

The whole job takes a few minutes per file, and the original statements never leave the computer.

## Questions to ask before you trust any free tool
- **Does it say what happens to the covered text?** Look for words like "removed" or "deleted", not just "hidden" or "blacked out".
- **Does it handle images and scans,** or only typed text?
- **Does it clear document properties** such as title and author?
- **Does it require an upload or an account?** Either is a reason to stop and think for sensitive files.
- **Can you verify the result yourself** with search and copy, without trusting a status message?

A tool that answers all five well is worth keeping. One that cannot answer the first should not be used for anything that matters.

## Planning what to redact in a longer document
A good tool cannot remove what you never marked. In a file of more than a few pages, missed items are a bigger practical risk than the redaction itself, so decide what has to go before you draw the first box.

Read the document once without redacting and write down every kind of detail that identifies someone or reveals something private. Then think about the other forms each one takes. The same information rarely appears in only one way:

| Item | Other forms to search for |
|---|---|
| Full name | Surname alone, first name alone, initials, email address |
| Phone number | With and without spaces, dashes or country code |
| Account number | Grouped digits, last four digits, payment references |
| Address | Street name alone, postcode, city in a signature block |
| Date of birth | Numeric and written-out formats, age |
| Company name | Short name, logo, web domain |

Search for each form with **Ctrl+F** and work through every hit. Then page through the file by eye, because search cannot find handwriting, logos, stamps or faces, and recognition can misread a poor scan. Headers, footers, attachments copied into the pages and signature blocks are the places most often skipped.

## Keeping the original and the redacted copy apart
Redaction is meant to be permanent, so the unredacted file is the only place the removed content still exists. Protect yourself from two opposite mistakes: losing the original, and sending it by accident.

1. Make a copy before you start and work only on that copy.
2. Name the files so they cannot be confused, such as "statement-ORIGINAL-private.pdf" and "statement-redacted.pdf".
3. Keep them in different folders, and attach files to email only from the folder that holds redacted copies.
4. If the recipient needs only some pages, extract that page range first. Pages you do not send cannot leak.
5. Open the attachment in your draft email before you press send, and confirm it is the redacted one.

For a file that stays sensitive even after redaction, add an AES-256 password and pass it on by phone or message. That limits who can open the copy, but it is no replacement for removing what the reader should not see.

## A five-minute check before sending
Do this on the saved file, not on the copy still open with your edits:

- Close it, reopen it and scroll through every page at normal size.
- Search again for two or three of the most sensitive items.
- Try to select text around one of the black bars.
- Read the document properties.
- Ask whether the visible context gives the answer away, such as a short gap next to a job title that only one person holds.

The last point is one no software can handle for you. A perfectly removed name is still obvious if the sentence around it describes the person.

## Limits
Rebuilt pages are images with a text layer, so file sizes can grow. It does not provide court-specific templates, redaction logs or batch automation, and it has no iPhone version yet.

> **Common mistakes**
> - Picking a tool because it has a "redact" button without testing.
> - Not redacting the metadata.
> - Using Whiteout or a black shape where real redaction is needed.
> - Forgetting to run OCR on a scan, so some occurrences are never found.
> - Sending the file before searching the saved copy for the removed words.
=====
title: How to Edit a PDF Using AI
description: Edit a PDF with AI by describing the change. Gold PDF proposes line-by-line edits with your own API key and applies only what you approve.
topic: ai
date: 2026-10-18
modified: 2026-12-23
faq: Can AI edit a PDF? || Yes. Gold AI reads the document's text lines, proposes changes from your instruction and lets you approve each one before applying.
faq: Which AI providers work? || Google Gemini, Claude, OpenAI, OpenRouter, Groq, Mistral and others, using your own API key.
faq: Is my document uploaded? || Only the text lines and your instruction go to the provider you choose, and only when you press Run.
---
To edit a PDF using AI, connect your own API key in Gold PDF's **Gold AI** panel, type what you want changed — for example "change every date to April" — and press Run. Gold AI shows each proposed line, old and new; you tick the ones you want and apply.

## Quick steps
1. Open the PDF and click **Gold AI** (Ctrl+J).
2. Pick a provider and model, paste your API key, press **Test connection**.
3. Choose **Edit**, type the instruction and press **Run**.
4. Review the list of changes, untick any you do not want and press **Apply**.
5. Save.

## Good instructions
- "Change every date in March to April."
- "Fix spelling mistakes but do not change names."
- "Make the tone more formal."
- "Replace the company name Acme with Beta Ltd."

## How it works
Gold PDF sends the text lines of the open document and your instruction to the provider, asks for a small list of line edits, and applies approved edits like manual Edit text changes, so formatting stays consistent. Scanned pages need OCR first.

## When AI editing helps and when manual editing is better
AI is most useful when the same kind of change repeats across many lines, or when the change needs judgement about wording. For a single typo it is usually quicker to press **E**, click the line and fix it yourself.

| Job | Better with Gold AI | Better by hand (E) |
|---|---|---|
| Change one wrong word | | Yes, faster |
| Update every date or name across a long document | Yes | Possible, but slow |
| Fix spelling throughout | Yes, then review each line | For one or two mistakes |
| Make the tone more formal or simpler | Yes | Hard to do line by line |
| Change exact figures such as prices or totals | Only if you check every number | Yes, safer |
| Edit a scanned page | After OCR (Ctrl+Shift+O) | After OCR |

The rule of thumb: let AI propose, but stay the editor. Numbers, names and legal wording are where a wrong suggestion costs the most, so read those lines twice.

## Writing instructions that get good results
Gold AI works on lines of text, so instructions that describe a clear, repeatable change work best. A few tips:

- **Say what to leave alone.** "Fix grammar, but do not change names, numbers or headings" stops the model from touching things you did not mean.
- **Be specific about the target.** "Replace 2025 with 2026 in dates only" is safer than "update the year", which might change a reference number that happens to contain 2025.
- **One goal per run.** Run a spelling pass, review and apply it, then run a tone pass. Mixed instructions make the list of changes harder to review.
- **Keep line length in mind.** Each approved change is applied to its own line, the same way a manual Edit text change is, and paragraphs do not reflow. Ask for "similar length" wording if a line must still fit its space.

## A worked example: updating a price list for the new season
A small shop has a four-page PDF price list with "Spring 2026" in the header of each page and the same phrase in the introduction. They want it to say "Autumn 2026", and they want the introduction to sound a little friendlier, without any price changing.

1. They use Save as to create "price-list-autumn.pdf" and press Ctrl+J.
2. With a provider already connected, they choose **Edit** and type: "Replace Spring 2026 with Autumn 2026. Do not change any prices or product names."
3. Gold AI lists five proposed lines. Four are the headers and one is the introduction. They approve all five and press **Apply**.
4. They run a second instruction: "Make the introduction paragraph friendlier. Keep each line about the same length." Three lines come back; they untick one that changed a delivery promise and apply the other two.
5. They search with Ctrl+F for "Spring" to confirm nothing was missed, check the edited lines at 150% zoom and save.

Only the text lines and the two instructions went to the provider; the prices were never altered because every proposed change was visible before it was applied.

## How to review AI edits before and after you apply them
Reviewing is the part of AI editing that protects you, so give it a fixed routine. The list Gold AI shows is short enough to read, and each entry places the old line next to the new one.

| Check | What to look for | If it fails |
|---|---|---|
| Numbers | Prices, dates, quantities and reference codes that changed when they should not | Untick the line |
| Names | People, companies and product names respelled or "corrected" | Untick, then name them as off limits in the next run |
| Meaning | Words such as "may", "must" or "not" that were softened, added or dropped | Untick and edit by hand |
| Length | A new line much longer than the old one | Ask for shorter wording, or press E and trim it |
| Coverage | Places you expected to change that are missing from the list | Search with Ctrl+F and fix them yourself |

After applying, read the changed pages as a reader would, not only as a list of lines. A sentence can run across two or three lines, and a change to one of them may no longer join smoothly with the next. Zoom in on those spots and adjust them with Edit text.

Then search for the old wording. If you replaced a company name, search for the old name and for any short form of it. A name that is split across two lines, hyphenated at a line end or part of a picture such as a logo may be left behind. Pictures are not text lines, so Gold AI does not change wording inside them.

## Ready-made instructions for common PDF edits
A good instruction names the change, the place and the limits. These patterns cover the jobs people most often bring to an AI editor. Swap in your own words and keep the limits.

| Job | Instruction to type | What to check in the list |
|---|---|---|
| New contact person | "Replace Dana Reed with Sam Cole everywhere. Do not change email addresses." | Initials, short forms and greetings such as "Dear Dana" |
| New year in a policy | "Change 2026 to 2027 only where it is part of a date." | Reference numbers that contain 2026 |
| British to American spelling | "Use American spelling. Do not change names, quotations or addresses." | Company names and street names |
| Plainer wording | "Rewrite long sentences in plain English. Keep the meaning and a similar length." | Words such as "must", "may" and "not" |
| Consistent terms | "Always write 'customer' instead of 'client'." | Plurals, and capital letters at the start of a sentence |

Notice that each instruction asks for one thing. If you need three of these changes, make three runs and review three short lists. It feels slower, but a list with one kind of change can be checked at a glance, while a mixed list has to be read word by word.

### A second example: changing a name in a handbook
A small company has a staff handbook as a PDF, and the person handling holiday requests has changed. The editor saves a copy, opens Gold AI and types: "Replace Dana Reed with Sam Cole. Do not change anything else." The list shows the full name on several pages, and those lines are approved.

A search with Ctrl+F for "Dana" then finds two leftovers: a sentence that says "ask Dana before booking", and an email address. The first is fixed with a second short instruction. The email address is changed by hand with **E**, because it has to match a real mailbox and nobody should guess at it. The last step is a search for "Reed", which finds nothing, so the file is saved. The pattern to copy is simple: let AI handle the repeats, then use search to prove that nothing is left.

## What to do when the AI result is not right
A disappointing result usually has an ordinary cause, and rewording the instruction solves most of them.

| Problem | Likely cause | What to try |
|---|---|---|
| No changes are proposed for a page | The page is a scan with no text lines | Run OCR with Ctrl+Shift+O, then run the instruction again |
| Some matches are missing | The wording is split across two lines, or written differently | Search for each variation and edit it by hand |
| Too many lines are changed | The instruction was too broad | Untick everything, add "do not change" limits and run again |
| New text is too long for its space | The model was free to expand the wording | Ask for "the same length or shorter" |
| The provider returns an error | A wrong key, a usage limit or no connection | Press **Test connection** and check your account with the provider |

If two attempts do not give you what you want, stop and edit by hand. A short list of manual changes is often quicker than a third attempt, and [how to edit text in a PDF for free](/articles/how-to-edit-text-in-a-pdf-for-free/) shows the method. AI output can also differ between runs, so never assume that a second run will repeat the first one exactly. Review each list as if it were new.

## When not to use AI to edit a PDF
Some jobs are better kept away from AI altogether:

- **Hiding information.** Replacing a name with other words is not redaction. To remove sensitive content permanently, use the Redact tool (R) and save, which rebuilds the affected pages. See [redacting a PDF](/redact-pdf/).
- **Signed documents.** Changing the text of a document someone has already signed alters what they agreed to. Ask for a new version and a new signature.
- **Material you are not allowed to share.** If a contract, policy or employer rule forbids sending the text to an outside service, edit by hand. Manual editing, OCR and redaction in Gold PDF all work offline.
- **A single small fix.** Setting up a provider for one typo takes longer than pressing E.

Keep the original file under its own name whichever way you work. If a run produces something you do not like, you can close the edited copy and begin again from the untouched version, or press undo straight after applying.

## Privacy
Nothing is sent until you press Run, and only to the provider you configured. The rest of Gold PDF, including editing, OCR, redaction and passwords, works offline. If a document is highly confidential, redact first or skip AI, and check your provider's own terms on how it handles requests.

> **Common mistakes**
> - Accepting every change without reading it.
> - Asking for several different changes in one instruction.
> - Using AI on scanned pages without OCR.
> - Sending sensitive text to an unfamiliar provider.

Next: [how to use your own API key with a PDF editor](/articles/how-to-use-your-own-api-key-with-a-pdf-editor/).
=====
title: How to Use Your Own API Key With a PDF Editor
description: Bring your own AI key to a PDF editor: where to get it, how to connect it in Gold PDF, how to test it, and how your key is stored.
topic: ai
date: 2026-10-18
modified: 2026-12-13
faq: Where is my API key stored? || In a small JSON config file on your PC that you can open and edit from the Gold AI panel.
faq: Which providers are supported? || Google Gemini, Anthropic Claude, OpenAI, OpenRouter, Groq, Mistral, Cerebras, GitHub Models, Cohere, NVIDIA, Hugging Face, Cloudflare, Alibaba, Z.ai and SiliconFlow.
faq: Who pays for AI usage? || You do, directly with your provider; Gold PDF itself is free.
---
To use your own API key with a PDF editor, create a key with your AI provider, paste it into Gold PDF's **Gold AI** panel, choose a model and press **Test connection**. Your key stays in a local config file, and Gold PDF sends requests straight to the provider.

## Quick steps
1. Create an API key in your provider's console (many offer a free tier).
2. In Gold PDF press Ctrl+J to open Gold AI.
3. Choose the provider and model, paste the key (and account ID for Cloudflare).
4. Press **OK**, then **Test connection**. A green check with the response time means it works.
5. Use Edit or Ask on your document.

## Where the key lives
The panel saves the key to a small JSON file on your computer. **Open config file** lets you edit it by hand. Treat it like a password; do not share it.

## Cost and limits
You pay the provider by usage, or use their free tier if available. Rate limits depend on the provider. Pick a cheaper model for simple corrections.

## What gets sent
Only the document's text lines and your instruction, when you press Run. See [how to edit a PDF using AI](/articles/how-to-edit-a-pdf-using-ai/).

## Why bring your own key instead of a bundled AI
Some editors include AI features that run through the vendor's own servers and are billed inside a subscription. Bringing your own key reverses that arrangement. You choose the provider, you see the usage on your own account, and the editor itself stays free. It also means you can switch provider later without changing editor, which matters because models, prices and free tiers change often.

The trade-off is a few minutes of setup and the responsibility of looking after a key. If you only edit a PDF with AI once a year, the setup may not be worth it. If you do it weekly, it quickly becomes routine.

## Choosing a provider and a model
There is no single right choice, so decide by what you value.

| If you care most about | Look for | Notes |
|---|---|---|
| Paying nothing | A provider with a free tier | Free tiers usually have daily or per-minute limits, so large documents may need patience |
| Quality of the rewriting | A larger, more capable model | Costs more per request and can be slower |
| Speed on small fixes | A smaller, cheaper model | Fine for typos, dates and short wording changes |
| One account for many models | An aggregator such as OpenRouter | Lets you try several models with one key |

Free tiers, prices and model names change, so check the provider's own pricing page on the day you set up rather than trusting any list, including this one. A sensible habit is to begin with a cheap model, and move to a larger one only if the results are not good enough.

## Testing your key and fixing common errors
**Test connection** is the quickest check, and it is worth pressing every time you change the key, provider or model. When it fails, the message usually points at one of a few causes.

- **Invalid or unauthorised key.** The key was copied with a missing character, an extra space, or belongs to a different provider than the one selected. Paste it again from the provider's console.
- **Model not found.** The model name is mistyped or your account does not have access to it. Pick another model from the list.
- **Rate limit or quota exceeded.** You have used the free allowance for now. Wait a while, or switch to another model or provider.
- **Account ID error (Cloudflare).** That provider needs an account ID as well as a key; both must be filled in.
- **Network error.** The request could not reach the provider. Check your connection, or whether a company firewall blocks the address.

## Looking after your key
An API key works like a password that also spends money, so a few simple habits protect it.

1. Never paste it into a chat, email or shared document, and crop screenshots of the AI panel so the key is not visible.
2. Create a separate key for this purpose rather than reusing one from another project, so you can delete it without breaking anything else.
3. If a provider lets you set a monthly spending limit, set a low one.
4. If you think the key has leaked, delete it in the provider's console and create a new one. Then paste the new key into Gold AI.
5. On a shared computer, remember the config file is on that PC, so remove the key from the panel when you finish.

## What stays on your computer and what goes to the provider
Bringing your own key does not mean your whole PDF travels to an AI company. It helps to know exactly where each piece goes before you press Run.

| Item | Where it goes |
|---|---|
| The PDF file itself | Stays on your computer; it is not uploaded |
| Page images, scans and signatures | Stay on your computer |
| The document's text lines | Sent to your chosen provider when you press Run |
| Your instruction ("fix the dates", "summarise page 2") | Sent to your chosen provider with the text |
| Your API key | Stored in the local config file and sent to the provider to authorise the request |
| The answer or edited text | Comes back to Gold PDF, where you review it before saving |

Two practical points follow from this. First, if a document contains something the provider should not see at all, such as a client's medical details, do not run AI on it; redact those parts first with Redact (**R**), which rebuilds the affected pages when you save, or simply edit by hand. Second, what the provider does with the text it receives is governed by that provider's own terms, not by Gold PDF. Read their data-use policy, and if they offer a setting that keeps your requests out of model training, consider turning it on.

## A worked example: first-time setup in ten minutes
A freelance translator wants to use AI to tidy up dates and number formats in a 20-page PDF, but does not want a subscription. Here is how the setup goes.

1. They sign in to a provider's developer console that offers a free tier and create a new key named "Gold PDF", so they can recognise and delete it later.
2. They copy the key once, straight from the console, without pasting it anywhere else on the way.
3. In Gold PDF they press **Ctrl+J**, choose that provider in the Gold AI panel, pick a smaller model from the list, paste the key and press **OK**.
4. They press **Test connection**. The first attempt fails with an unauthorised error; the key was pasted with a trailing space. They paste it again and get a green check with the response time.
5. They open the PDF, type the instruction "change every date to the format 13 December 2026" and press Run. They read through the result, correct one date the model misread, and save under a new name.
6. In the provider's console they set a low monthly spending limit, in case the free allowance ever runs out without them noticing.

The whole process took about ten minutes, most of it in the provider's console. The next document takes seconds, because the key is already saved.

## When to switch provider or model
A key is not a lifetime commitment. It is worth changing when the free allowance keeps running out mid-document, when answers are consistently weaker than you need, or when a provider changes its prices or terms in a way you do not like. Because the key lives in Gold AI rather than inside the editor, switching is a matter of creating a key with another provider, choosing it in the panel and pressing **Test connection** again. Delete the old key in the old provider's console afterwards, so an unused key is not left active.

> **Common mistakes**
> - Pasting the key into the wrong provider.
> - Sharing screenshots that show the key.
> - Forgetting that usage is billed by the provider.
