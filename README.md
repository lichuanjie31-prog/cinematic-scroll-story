# cinematic-scroll-story

**English** · [简体中文](README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/license-MIT-24292f?style=flat)](LICENSE)
![No build step](https://img.shields.io/badge/build%20step-none-24292f?style=flat)
![Dependencies: 0](https://img.shields.io/badge/dependencies-0-24292f?style=flat)

An **Agent Skill** plus a ready-to-run web template for **cinematic scroll-storytelling sites**: each scroll moves the camera into the next scene, a huge title assembles on screen, and a readout in the corner (time, depth, altitude, year) follows along. Pick any topic. Your AI assistant writes the content; the template does the effects.

> **In a hurry?** Tell your AI assistant: `Install this skill: https://github.com/lichuanjie31-prog/cinematic-scroll-story/tree/main`

**▶ Live demo, nothing to install:** [Desert](https://lichuanjie31-prog.github.io/cinematic-scroll-story/?theme=desert) · [Forest](https://lichuanjie31-prog.github.io/cinematic-scroll-story/?theme=forest) · [Deep sea](https://lichuanjie31-prog.github.io/cinematic-scroll-story/) · [Tea mountain (Chinese)](https://lichuanjie31-prog.github.io/cinematic-scroll-story/?theme=tea)

![Scrolling through the desert theme](docs/demo.webp)

<table>
  <tr>
    <td width="50%"><img src="docs/oasis.jpg" alt="Layered parallax chapter: a desert oasis" /></td>
    <td width="50%"><img src="docs/mural.jpg" alt="Quiet chapter: a ray of light on a cave mural" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/stars.jpg" alt="3D chapter: star trails over the caravan" /></td>
    <td width="50%"><img src="docs/wipe.jpg" alt="Cell-wipe transition between two chapters" /></td>
  </tr>
</table>

![Forest theme hero](docs/forest.jpg)

## Contents

- [Try it in two minutes](#try-it-in-two-minutes)
- [Install it for your AI assistant](#install-it-for-your-ai-assistant)
- [Make your first site](#make-your-first-site)
- [Edit it by hand](#edit-it-by-hand)
- [Three depth levels](#three-depth-levels)
- [Publish your site](#publish-your-site)
- [Common questions](#common-questions)

## Try it in two minutes

No programming needed.

1. Click the green **Code** button at the top of this page, then **Download ZIP**.
2. Unzip it.
3. Open the folder `assets/template` and double-click `index.html`.

You are now looking at the deep-sea demo. Scroll, or press the arrow keys.

**To see the desert and forest demos** you need a small local server, because browsers block images and video loaded straight from disk. Install [Python](https://www.python.org/downloads/) (on Windows, tick *Add Python to PATH*), open a terminal **inside** `assets/template`, and run:

```bash
python -m http.server 8000
```

On macOS or Linux, type `python3` instead of `python`. Keep the terminal open and visit:

| Address | Theme | What it shows |
|---|---|---|
| http://localhost:8000?theme=desert | Desert | three 3D camera shots and layered chapters |
| http://localhost:8000?theme=forest | Forest | a 3D hero and layered chapters |
| http://localhost:8000 | Deep sea | pure 2D, no image files |
| http://localhost:8000?theme=tea | Tea mountain (Chinese) | pure 2D with Chinese type |

Press `Ctrl + C` in the terminal to stop the server.

> **Tip:** on Windows, open the `assets/template` folder, type `cmd` in the address bar and press Enter to get a terminal in the right place.

## Install it for your AI assistant

A *skill* is a folder of instructions that an AI coding assistant reads before it works. Install this one and you can simply ask for a site.

### The easiest way: let your AI do it

Copy this sentence to Codex, Claude Code, DeepSeek or whatever model you use:

```text
Install this skill: https://github.com/lichuanjie31-prog/cinematic-scroll-story/tree/main
```

This works when the assistant can run commands and write files on your computer (Claude Code, Codex, Cursor and similar tools, including ones running DeepSeek or other models). A plain chat window cannot install anything; use the *chat-only model* steps below.

### Or install it yourself

With one command, if you have [Node.js](https://nodejs.org/):

```bash
npx skills add https://github.com/lichuanjie31-prog/cinematic-scroll-story
```

It asks which assistants to install into. Start a new session afterwards.

<details>
<summary><b>Claude Code (manual)</b></summary>

macOS / Linux:

```bash
git clone https://github.com/lichuanjie31-prog/cinematic-scroll-story.git ~/.claude/skills/cinematic-scroll-story
```

Windows (PowerShell):

```powershell
git clone https://github.com/lichuanjie31-prog/cinematic-scroll-story.git "$env:USERPROFILE\.claude\skills\cinematic-scroll-story"
```

No `git`? Download the ZIP, unzip it into the `skills` folder above and rename it to `cinematic-scroll-story`.

</details>

<details>
<summary><b>Codex (manual)</b></summary>

```bash
git clone https://github.com/lichuanjie31-prog/cinematic-scroll-story.git ~/.codex/skills/cinematic-scroll-story
```

On Windows (PowerShell) use `"$env:USERPROFILE\.codex\skills\cinematic-scroll-story"` as the target.

</details>

<details>
<summary><b>Cursor, or any agent that can read files</b></summary>

Put the folder inside your project, then start your request with:

> Read `cinematic-scroll-story/SKILL.md` first, then build a site about …

</details>

<details>
<summary><b>A chat-only model (no file access)</b></summary>

Open [PROMPT.md](PROMPT.md), fill in your topic, and paste it into the chat with the example file it names. The model returns a `theme.js`; save it over `assets/template/theme.js` and refresh the page.

</details>

## Make your first site

Tell your assistant what the site is about. A good request names the topic, the brand and the facts it may use:

> Use cinematic-scroll-story to make a site for my coffee roastery "Early Hour".
> Facts: we roast on Tuesdays, we buy from two farms in Yunnan, we ship within two days.
> English titles. 5 chapters.

More ideas:

| You want | Say | The corner readout follows |
|---|---|---|
| A tea brand | "a tea mountain, from dawn picking to the evening cup" | time of day |
| An ocean charity | "a dive from the surface to the seafloor" | depth |
| A space project | "from the launch pad to orbit" | altitude |
| A museum | "our town, 1900 to today" | year |

The assistant copies the template, writes your chapters and checks the page. If it can generate images or run Blender, ask it to go further (see below).

## Edit it by hand

Everything you see comes from one file, `assets/template/theme.js`. Open it in any text editor, change the words, save, and refresh the browser.

```js
window.THEME = {
  brand: 'Early Hour',              // top-left name
  accent: '#ffd27a',                // title color
  hud: { format: 'time' },          // corner readout
  chapters: [
    {
      title: ['Roasted', 'Tuesday'], // one line per item, keep each under 11 letters
      body: 'One short paragraph.',
      layout: 'hero',                // hero | left | center | right | stack
      hud: '06:30',
      transition: 'cells',           // cells | occlude | fade | sand | rise | dive
      scene: { kind: 'landscape', colors: ['#2b2c3c', '#c98f55', '#3a1d0a'] }
    }
    // add 3 to 5 more chapters here
  ]
};
```

Every field is explained in [references/design-spec.md](references/design-spec.md). If the page goes blank, a comma or quote is usually missing; press `F12` and read the *Console* tab.

## Three depth levels

Chapters can use different levels in the same site.

| Level | You need | What you get | Guide |
|---|---|---|---|
| **2D** | nothing | animated scenes drawn by code | edit `theme.js` |
| **2.5D** | any AI image generator | background, middle and foreground layers that move at different speeds | [asset-prompts.md](references/asset-prompts.md) |
| **3D** | [Blender](https://www.blender.org/) and [ffmpeg](https://ffmpeg.org/) | a real camera move, driven by scrolling | [blender-3d.md](references/blender-3d.md) |

3D chapters are pre-rendered video, so visitors cannot look around. 2.5D moves flat layers.

## Publish your site

The template is plain HTML, CSS and JavaScript. Upload the **contents of `assets/template`** to GitHub Pages, Netlify, Vercel, Cloudflare Pages or any web host.

Before you upload: save your theme as `theme.js`, and delete the demo folders in `img/` and `themes/` that you do not use. The desert and forest media are large (about 35 MB together).

## Common questions

**Do I need to know how to code?**
No. With an AI assistant you describe what you want. By hand, you only edit text in `theme.js`.

**Is it free? Can I use it for client work?**
Yes. The code is under the MIT license. Make sure you have the right to use any images, video and text you add.

**The desert or forest page is black or has no pictures.**
You opened the file directly. Start the local server as described in [Try it in two minutes](#try-it-in-two-minutes).

**`python` is not recognised.**
Try `py -m http.server 8000` on Windows or `python3` on macOS, or reinstall Python with *Add to PATH* ticked.

**My changes do not show up.**
Force a refresh: `Ctrl + F5` on Windows, `Cmd + Shift + R` on macOS.

**Does it work on phones?**
Yes, with touch scrolling. A portrait screen crops the sides of each scene, so check yours. Visitors who turn on *reduce motion* get a normal scrolling page. Safari and physical phones have had little testing so far; please [report problems](https://github.com/lichuanjie31-prog/cinematic-scroll-story/issues).

**Can I write it in another language?**
Yes. Set `lang` in the theme. Chinese has its own title spacing (see the tea demo).

## What is in the folder

| Path | Purpose |
|---|---|
| `SKILL.md` | instructions the AI reads |
| `PROMPT.md` | the version for chat-only models |
| `assets/template/` | the website itself, with four demo themes |
| `references/` | design values, image prompts, Blender guide |
| `scripts/` | Blender scripts that render the demo camera shots |
| `docs/` | screenshots for this page |

## Credits

Layout and pacing were inspired by the [ibiCash website](https://www.ibi.cash/) ([CSS Design Awards entry](https://www.cssdesignawards.com/sites/ibicash/47424/); credits: Glenn Catteeuw, darkroom.engineering, Paul Guilhem Repaux, Kurt Drubbel, Romain Rope). All code and demo copy here were written independently. No code, assets or text from that site are included, and this project is not affiliated with its team. Please do not use this template to impersonate anyone's brand.

The forest and desert images and the camel cutouts were made with OpenAI image generation; the camera shots were rendered in Blender with `scripts/`. Demo brands and copy are fictional. The layering workflow draws on `nano-banana-parallax` from [google-gemini/demolab](https://github.com/google-gemini/demolab) (Apache-2.0, no code included). Fonts: Inter Tight and IBM Plex Mono from Google Fonts (OFL).

## License

[MIT](LICENSE)
