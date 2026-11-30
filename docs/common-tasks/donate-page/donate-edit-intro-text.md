# Donate page: Change the intro text

The page **https://openms.de/donate/** (footer → **SUPPORT** → **Donate**) starts with a small word above the title and an intro sentence. These are in `config.yaml`.

**You will change:** one or two lines in `config.yaml`  ·  **Time:** about 5 minutes  ·  **Skills needed:** none

**On the website**

![The top of the Donate page with the small word and the intro numbered](../../common-tasks-screenshot-images/donate/1-intro-on-site.png)

![The tax note in the donate card, numbered 3](../../common-tasks-screenshot-images/donate/3-tax-note-on-site.png)

**In `config.yaml`**

![The donatePage lines in config.yaml with matching numbers](../../common-tasks-screenshot-images/donate/2-config.png)

The numbers match: the part marked **1** on the website is the line marked **1** in the file.

## What you will change

| Part of the page | Line in `donatePage` |
|---|---|
| The small word above the title | `eyebrow` |
| The intro sentence | `subtitle` |
| The tax note | `taxNote` |
| Donation block, left: the small word above the title ("Donate") | `formEyebrow` |
| Donation block, left: the title ("Free to use. Not free to make.") | `formTitle` |
| Donation block, left: the text (the same words as the Zeffy form). The first paragraph is shown a little larger. | `formBody` |
| Donate card, right: the title ("Make a gift") | `cardTitle` |
| Donate card: an optional short line under the title (empty now; leave it empty to keep the card no taller than the text next to it) | `cardText` |
| Donate card: the button that opens the Zeffy pop-up ("Donate") | `buttonText` |
| Donate card: the short points with a tick (one line each, starting with `- `) | `cardPoints` |
| Donate card: the line at the bottom about the sponsorship program | `sponsorNote` |

The tax note (`taxNote`) is shown in the donate card, under the points.

`formBody` can have several paragraphs: leave **one empty line** between them, and start each line with the same spaces as the others. A link is written `[words](/page/)`. If you change the text on the Zeffy form, change it here too, so the two stay the same.

Keep the `cardPoints` short (a few words each): they sit in a narrow card. On a computer the card is as tall as the text next to it; if you add a lot to the card, it becomes taller than the text.

The other words (the big title at the top and "Where your gift goes" with its three boxes) are part of the design (`layouts/partials/donate-main.html`). To change them, ask the web team ([Who to ask](../../workflow/who-to-ask.md)).

For the donation form itself, see [Connect the Donate page to Zeffy](donate-connect-zeffy.md).

## Step by step

1. Open **https://github.com/OpenMS/OpenMS-website/blob/main/config.yaml** and click the **pencil icon**. ([Need help?](../../getting-started/edit-via-github.md#step-1--open-the-file))
2. Click inside the text box, press **Ctrl + F** (Windows) or **Cmd + F** (Mac) and search for `donatePage:`.
3. Change **only the words after the colon**. Keep the quotes and the spaces at the start of each line. See [Spaces matter](../../getting-started/edit-via-github.md#spaces-matter-in-configyaml).
4. Save and send for review: [How to make a change, steps 3 to 6](../../getting-started/edit-via-github.md#step-3--save-commit-changes).
5. Open the **Deploy Preview** and check **/donate/**.

## Related guides

- [Which files are behind this page](../../reference/file-locations.md#everything-in-the-navbar-and-the-footer-where-is-each-page)
- Back to the [list of all tasks](../README.md)
