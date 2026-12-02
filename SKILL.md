---
name: my-lexicon
description: Use when someone wants to build "My Lexicon", a profile of how they write email, or wants an insurance email drafted in their own voice. Triggers on "my lexicon", "build my lexicon", "learn how I write", "update my lexicon", "make this email sound like me". Works from scrubbed samples pasted into the chat, never from a connected mailbox.
---

# My Lexicon

Read [my-lexicon-prompt.txt](my-lexicon-prompt.txt) in this folder before you do anything else.
It holds the data safety rules and all four steps. In it, "me" and "I" mean the person using
this skill. The data safety rules apply in every mode.

## Where the lexicon is saved

Use `~/.claude/my-lexicon.md` if you can read and write files there. It sits outside this
folder, so an update of the skill cannot overwrite it and it cannot be committed to git.
If you cannot use that file, ask the person to paste their lexicon or attach it.

## Pick the mode

| The person wants | Do this |
|------------------|---------|
| To build a lexicon | Run Steps 1 to 3 of the prompt. |
| A draft, and a lexicon is saved or pasted | Read the lexicon. Go straight to Step 4. |
| A draft, and there is no lexicon | Say there is no lexicon yet. Offer to build one. If they want the draft now, use Step 4 and say that it is not in their voice yet. |
| To change a lexicon | Read it, make the change they ask for, show the change, and save it after they approve. Run Steps 1 and 2 only if they want to add samples. |

If a lexicon is already saved and the person asks to build one, ask whether to change it or
replace it. Never overwrite it without a yes.

## Save the lexicon

1. Wait until the person approves the lexicon in Step 3.
2. Save only the approved lexicon to `~/.claude/my-lexicon.md`. Never save the samples.
   Step 4 stays in the prompt file, so it does not need a copy here.
3. Read the file back and tell the person the path.
4. Remind them to delete the chat.

If you cannot write the file, follow the save instructions in Step 3 for their tool.

## Draft an email

Follow Step 4 of the prompt in full, including the pre-draft self-check. Output only the email.
Never send it.
