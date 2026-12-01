# Iphrase guide

Version 2.1.1

Iphrase is a free Chrome extension. It checks British spelling, grammar and punctuation as you type, and can rephrase or rewrite your text. It uses DeepSeek for everything except spelling, so you need your own DeepSeek API key. DeepSeek charges your account for what you use.

## Before you start

You need:

- Google Chrome on a computer, version 111 or newer
- the Iphrase folder (if you were sent a zip file, unzip it first)
- a DeepSeek API key with credit on the account

### Getting a DeepSeek key

1. Go to https://platform.deepseek.com and sign up or log in.
2. Add credit on the "Top up" page.
3. Open "API keys" and create a new key.
4. Copy it straight away. DeepSeek only shows it once.

Keep the key to yourself. Anyone who has it can spend your credit.

## Installing

1. If you have a zip file, right-click it, choose "Extract All" and extract it.
2. Put the Iphrase folder somewhere it can stay, such as Documents. Chrome runs Iphrase from this folder, so don't move, rename or delete it afterwards.
3. Open Chrome, type chrome://extensions in the address bar and press Enter.
4. Switch on "Developer mode" at the top right. Leave it on.
5. Click "Load unpacked".
6. Choose the folder that has the file manifest.json in it, then click "Select Folder".
7. Iphrase appears in the list. Click the puzzle piece at the top right of Chrome and pin Iphrase, so the blue W stays in view.
8. The settings page opens on a new install. If it doesn't, click the blue W.
9. Paste your key into "DeepSeek API key". Wait for "Key saved" in green.
10. Refresh any pages you already had open.

You only paste the key once. It stays saved after you close Chrome or restart the computer.

## Using it

Click into a message box on a website and start typing. This works in places such as web email and WhatsApp Web.

### Red lines: spelling

A red line means a word isn't in the British dictionary. Click the word and pick the right spelling. You can also choose:

- "Add to dictionary" to keep the word for good
- "Ignore" to hide the line until you refresh the page

Spelling is checked on your own computer and doesn't need a key. Words in capitals, words with numbers in them, email addresses and web addresses are left alone.

### Yellow lines: grammar and punctuation

A yellow line means DeepSeek suggests a change to grammar, punctuation or sentence structure. It checks when you stop typing for a moment. If your sentence isn't finished, it waits a bit longer, and it won't finish the sentence for you.

Click the yellow line to see the old and new wording. Then:

- click the change to accept it
- "Fix all" accepts every yellow change in the box
- "Ignore" hides it until you refresh the page

Nothing changes until you click. Ctrl+Z undoes a change.

### The round button

In larger boxes a round button sits in the bottom right corner. On one-line boxes it only shows when something needs attention.

- A number shows how many problems it has found. Red means there's at least one spelling mistake, yellow means grammar only.
- A blue W means there's nothing to fix, or nothing found yet.
- A red "!" means something went wrong with the grammar check. Click it to see why.

If there are grammar changes, clicking the button lists them with "Fix all" at the top. The list shows the first 8 only, but "Fix all" applies every one. On a long message, check them one by one if figures or names matter.

"More options" opens the rewrite panel for everything in the box. If there's nothing yellow, the button opens the panel straight away.

### Rephrase and rewrite

Highlight some text in a message box. A small bar appears with "Improve", "Rephrase" and "More".

The panel gives you:

| Button | What it does |
| --- | --- |
| Improve it | Fixes mistakes and makes it clearer |
| Fix spelling and grammar | Corrects it with as few changes as possible |
| Make it professional | Polite wording for a client |
| Make it friendlier | Warmer wording |
| Make it shorter | Cuts it down and keeps the important facts |
| Rephrase three ways | Under "More ideas". Gives three versions |
| Make it empathetic | Under "More ideas". More considerate |
| Rewrite it | Under "More ideas". Clearer and better organised |
| Write in my style | Under "More ideas". Follows your style from settings |

You can also type your own instruction in "Tell it what to do" and press Enter, for example "make it a polite payment reminder".

When the result comes back you can edit it in the panel, then click "Insert" to put it in place of your text. "Retry" asks again and "Copy" copies it. Close the panel with the cross or the Esc key. Clicking elsewhere on the page also closes it, and the result is lost.

Each request can be up to 8,000 characters.

### Right-click

Highlight text on a web page, right-click and choose "Rephrase with Iphrase". If the text isn't in a box you can type in, you can copy the result but not insert it.

## Settings

Click the blue W at the top of Chrome.

| Setting | What it does |
| --- | --- |
| Red lines under spelling mistakes | Turns spelling checks on or off |
| Yellow lines for grammar, sentences and punctuation | Turns checking as you type on or off |
| DeepSeek API key | Where your key goes. Paste a new one to replace it |
| My style | How you like to write. Used by "Write in my style" |

The saved key shows as dots. It can't be read back from the settings page.

## Privacy

- Spelling stays on your computer.
- With yellow lines ticked, the text in the box you're typing in is sent to DeepSeek when you pause. That includes a quoted email in the same box. On a long message it may send only part of it at a time, but treat everything in the box as sent.
- When you use a rewrite button, the highlighted text, or everything in the box, is sent to DeepSeek.
- DeepSeek processes text in China. Don't send client or personal details unless you've checked you're allowed to.
- Your key is stored in Chrome on your computer. It isn't encrypted.

Untick the yellow lines if you don't want text sent as you type.

## Where it doesn't work

- Google Docs
- desktop programs, such as the Outlook or WhatsApp apps
- Chrome's own pages (addresses starting chrome://) and the Chrome Web Store
- password boxes, and boxes marked for emails, usernames or card details
- code editors

One-line boxes, such as search boxes and subject lines, can get red lines but no yellow lines. Yellow lines cover roughly the first 20,000 characters of a box, and there's no warning past that.

Iphrase uses AI and can get things wrong. Read every change before you send, especially names, prices and dates.

## Updating

1. Copy the new files into the same folder as before and replace the old ones.
2. Go to chrome://extensions.
3. Click the round arrow on the Iphrase card and check the version number.
4. Refresh your open pages.

Your key and settings stay. If you load the new version from a different folder, Chrome treats it as a new app and you'll have to paste your key again.

## Removing

Go to chrome://extensions and click "Remove" on Iphrase. This wipes your saved key, your added words and your settings. You can then delete the folder.

## If something's wrong

| What you see | What to do |
| --- | --- |
| "Manifest file is missing or unreadable" when loading | Pick the folder that has manifest.json in it |
| No lines at all | Refresh the page. Check Iphrase is switched on and the boxes in settings are ticked |
| "Iphrase was updated. Refresh this page." | Refresh the page |
| "No API key yet" | Click the blue W and paste your key |
| "Your API key was rejected. (401)" | Paste the key again, or make a new one |
| "Your DeepSeek account needs credit. (402)" | Top up on platform.deepseek.com |
| "Too many requests. Wait a moment. (429)" | Wait, then try again |
| "Could not reach DeepSeek" | Check your internet |
| "That is over 8000 characters" | Highlight a smaller part |
| "The text has changed since you highlighted it" | Use "Copy", or highlight it again |
| Red lines but no yellow lines | Check your key, the yellow tick box, and that it isn't a one-line box |
| Iphrase has stopped or shows an error on the extensions page | Check the folder hasn't been moved or renamed |

**EXPECT TO KEEP USING THIS TOO WITH $20 API FROM DEEPSEEK FOR ABOUT 1 YEAR 
Type a short message with yellow lines on and use one rewrite	12,000 to 25,000 messages
Press a rewrite button on a short paragraph	70,000 to 140,000
Full check of a long email (5,000 characters)	7,000 to 14,000**
