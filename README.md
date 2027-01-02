# Workflow Village

A small village for n8n. Every published workflow is a house. When a workflow runs, the windows glow and the chimney smokes. When it fails, the house burns, and a fire engine drives there.

![A house catches fire, the fire engine arrives and puts it out](docs/workflow-village.gif)

[Play with the demo](https://hourbench.tech/workflow-village.html) (made-up workflows, nothing to install)

It is one n8n workflow that sends a web page. You open that page in the browser and leave it on a second screen, for example. Click a house and you see the last run, the error text and a link to the run in n8n.

## What you need

- n8n with the n8n API and Data Tables. Tested with versions 2.50.20 and 3.7.6, self-hosted.
- The free trial of n8n Cloud has no API, so it does not work there. Paid n8n Cloud should work, but it is not tested there.
- No other service. No AI account.

## Setup

1. Download [`workflow-village.json`](workflow-village.json). In n8n, make a new workflow and open the menu **…** next to its name and choose **Import** (in n8n 3 **Import JSON**).
2. In **Settings > n8n API**, create a key. Under **Scopes** choose **Custom** and tick only `workflow:list`, `execution:list` and `execution:read`. Under **Expiration** pick a date and write it down: after that day the village cannot read n8n until you put in a new key. If your n8n has no scopes to choose, the key can do everything your account can.
3. Create an **n8n API** credential with this key. The base URL is the address of your n8n plus `/api/v1`. Pick the credential in all six n8n nodes.
4. Create a **JWT Auth** credential and change only the **Secret**. Use at least 24 random characters. This is your village key. Pick the credential in the nodes **Village data** and **Mark as fixed**.
5. In the workflow, open the menu **…** at the top, choose **Settings** and set both **Save successful production executions** and **Save failed production executions** to **Do not save**. Save. Importing a file does not carry this over, and without it every refresh stays in your database together with a copy of all your workflows. A tab left open can then add 1 GB a day or more.
6. Publish the workflow, open `https://<your n8n>/webhook/village` and enter the village key. After a reload you enter it again. For a screen that is always on, tick **Keep me signed in on this screen**.

The same steps are in the yellow note inside the workflow.

### Only the demo shows up, although the key is right?

A file downloaded before January 2, 2027 loses the two data addresses on import. Open the node **Village data** and set **Path** to `village-data`, open **Mark as fixed** and set **Path** to `village-fixed`, then publish again. Also do step 5. If it still shows the demo in n8n 3, do the next part too.

### Only the demo shows up in n8n 3?

If you enter the village key and the page says "n8n cannot be reached.", you may have an older copy of the file. There are two ways to fix it:

- Open the nodes **Village data** and **Mark as fixed**, set **Allowed Origins (CORS)** to `*` in both and publish the workflow again. Saving alone is not enough.
- Or unpublish the old workflow first, import the new file, pick your credentials again and publish it.

Leave **Authentication** on **JWT Auth**. With *None*, anyone who can reach the address could read your village and put out fires, and so could any website you visit.

## Emails about new fires (optional)

The workflow has a second part called **Fire watch**. It is off at first. Once you switch it on, it checks every 15 minutes, day and night, and sends one email about new fires and one when they are out. The notes in the workflow explain how to switch it on and how to use Slack or Telegram instead.

## What it cannot do

- It sees only what n8n stores. If a workflow does not save its clean runs, the village cannot know that it works again. Then you put out the fire by hand with **Mark as fixed**.
- It is not live. The page asks n8n every 5 minutes. You can change that.
- It costs executions on n8n Cloud. Every 5 minutes for 8 hours is 96 executions a day for each open tab. A hidden tab does not ask. The cost note in the workflow has a table. Self-hosted n8n has no such limit.
- It writes to your n8n database. n8n copies the whole workflow into its database for every run, about 1.3 MB here because the pictures are inside. With **Do not save** (step 5), n8n marks these copies for deletion and clears them later. Without it they stay much longer, by default 14 days, and they also hold the names and errors the village read.
- Every visit counts, even without the key. Opening the page is one execution and one copy of about 1.3 MB, so 1,000 visits are 1,000 executions and about 1.3 GB until n8n cleans up. Do not post the address of your village in public.
- It misses one kind of timeout. A timeout set in the workflow settings counts as a failure. A timeout set for the whole n8n looks like a stop by hand, so that house does not burn.
- It has one key. Whoever has it can read all workflow names and error texts and mark fires as fixed. There is no read-only key.
- So far it has only run in Chrome. Safari and Firefox are not tested.

## Privacy

The page itself holds no names, no errors and no key. Your n8n API key stays in the n8n credentials. The village key is never sent: the page only sends a pass that ends after ten minutes. The key stays in the memory of the open page. Only if you tick **Keep me signed in on this screen** does it go into the address, and then it is also in the history and the bookmarks of that browser. **Sign out** takes it out of the page and the address, not out of bookmarks or older history entries. Apart from the optional emails, nothing goes to any other server.

## License

The code is under the [MIT license](LICENSE). The pictures of the map, the houses and the residents were generated with Google Gemini, see [IMAGES.md](IMAGES.md).

Workflow Village is an independent project. Not affiliated with or endorsed by n8n.

The village is free, and more looks will cost €0.99 each. They are not on sale yet: [see the looks](https://hourbench.tech/workflow-village-looks.html?lang=en).

Made by [Hourbench](https://hourbench.tech).
