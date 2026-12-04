# Surfly × NICE CXone: scripts, templates and demos

Ready-to-use files for adding Surfly co-browsing and video chat to NICE CXone (inContact).
Use them together with the [Surfly NICE implementation guides](https://help.surfly.com/en/nice-incontact-implementation-guides): the guides explain the setup step by step, this repository holds the files you import or copy.

## What is in here

| Folder | What it is | Who uses it |
|---|---|---|
| [`studio-script/`](studio-script/) | CXone Studio scripts, ready to import | Your CXone administrator |
| [`templates/`](templates/) | Minimal web page code to copy into your site | Your web developer |
| [`demo/`](demo/) | Working example pages, with full styling | Anyone who wants to see it running |

## Pick your flow

| You want to | Guide | Files |
|---|---|---|
| Co-browse during a phone call | [Studio implementation guide](https://help.surfly.com/en/nice-studio-implementation-guide) | [`studio-script/json/phone/on_call.json`](studio-script/json/phone/on_call.json) |
| Co-browse on an outbound call, started from a launch button | [Outbound phone calls](https://help.surfly.com/en/outbound-calls) | [`add_button.json`](studio-script/json/outbound/add_button.json), [`remove_button.json`](studio-script/json/outbound/remove_button.json) |
| Co-browse from a digital chat, agents on CXone Agent | [Digital First Omnichannel Chat, CXone Agent](https://help.surfly.com/en/digital-first-omnichannel-chat-cxone-agent) | [`templates/dfo/`](templates/dfo/index.html), [`studio-script/json/dfo/cxone/cxone-dfo.json`](studio-script/json/dfo/cxone/cxone-dfo.json) |
| Let visitors start co-browse from your own button | Same guide as above, agent side | [`templates/custom-button/`](templates/custom-button/index.html) |
| Video chat from a landing page or kiosk | [Videochat, kiosk flow](https://help.surfly.com/en/videochat-kiosk-flow) | [`templates/video/`](templates/video/index.html) |

## Studio scripts

1. Download the `.json` file for your flow.
2. Import it into CXone Studio.
3. Replace the values that belong to our demo environment with your own. The guide for your flow lists them. The usual ones:
   - **Set Security User**: select one of your own administrator users.
   - **Get Agents that are assigned to Skill**: select your own skill.
4. Save, then follow the guide for skills, points of contact and schedules.

## Web page templates

Each template is one short HTML file with only the code the integration needs, and no styling. Copy the `<head>` parts into your own page and replace every `YOUR_...` value.

| Placeholder | Where to find it |
|---|---|
| `YOUR_SURFLY_WIDGET_KEY` | Surfly dashboard → Settings → Integration. Use the Widget Key, not the REST API key |
| `YOUR_CXONE_BRAND_ID`, `YOUR_CXONE_CHAT_CHANNEL_ID` | Your existing CXone chat snippet. The channel ID starts with `chat_` |
| CXone loader URL (`web-modules-de-na1...`) | Your existing CXone chat snippet. It depends on your CXone region |
| Signaler URL (`YOUR_CLUSTER`, `YOUR_BUS_NO`, `YOUR_SCRIPT_ID`, `YOUR_SKILL_NO`, `YOUR_GUID`) | CXone → ACD → Contact Settings → Scripts → `Surfly_Signaler` → Spawn → select your skill → Show Shortcut. Copy the whole URL |

Notes per template:

- **`templates/dfo/`**: this replaces your standard CXone chat snippet. Do not load the chat a second time on the same page. A chat message that matches `trigger` starts the co-browse session, so choose a phrase that only your "start co-browse" quick response contains.
- **`templates/custom-button/`**: call `startSurflySession()` from any button or link on your page.
- **`templates/video/`**: needs the `Surfly_Signaler` and `IB_Video_WI` Studio scripts from the kiosk flow guide. Keep the element ids `start-button`, `waiting` and `cancel-button`, or change them in the script too.

## Demos

The pages in [`demo/`](demo/) are the same integrations with a full design, connected to a Surfly demo environment. Use them to see the expected behaviour. Start from `templates/` when building your own page: the keys and IDs inside `demo/` belong to Surfly and will not work for your account.

## Help

Questions or something not working: contact your Surfly representative or Surfly support.
