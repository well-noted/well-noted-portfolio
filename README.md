# Thomas E. Tuoti: AI Portfolio

A portfolio of AI tools, analysis, and content standards, published as a single-file TiddlyWiki.

**Live site: [well-noted.github.io/well-noted-portfolio](https://well-noted.github.io/well-noted-portfolio/)**

The site is itself an example of a knowledge base. It is one HTML file in which each section is a view of the same wiki, so navigation switches views without reloading the page.

## What the portfolio covers

The work is presented in registers matched to the audience for each piece.

| Section | Register | What it shows |
| --- | --- | --- |
| **Systems** | Technical | WikiSage, an open-source plugin that connects OpenAI, Anthropic, Gemini, and local models to a TiddlyWiki, and Logos, a desktop environment for agent-based modeling (tested on Windows, Mac, and Linux). Also in the workshop: NoteStreams (my package name for all of my TiddlyWiki plugins), BatchWise, and SleepWell. |
| **ABM Research** | Research | Four agent-based models built on published studies (the Dust Bowl in Morton County, Kansas; Corded Ware lineages in Bohemia; the 1941 and 2021 heatwave fires in British Columbia; and PAT-4-T, a game theory model of cooperation between households), each with a repository and a project page, and MASTOC-LLM, a branch of generative agent-based modeling in which language models play the agents. |
| **Institutional** | Academic | An analysis and presentation package built for the directors of ASU's College of Global Futures from a recorded AI panel, including how provisional results were labeled and how claims and attributions were checked. Also PuppetStudio, the open-source tool that produced the animated clips. No panel content is reproduced on the site. |
| **Media** | Playful, same quality gates | Two music videos made with AI tools, and the workflow and standards behind them. |
| **Governance** | Editorial standards | The review rubric used to decide whether AI-generated work is good enough to share: factual and contextual rigor, structural integrity, institutional tone, and fixing problems upstream in the system. |
| **About** | | What the portfolio is, how navigation works, and a short note on LLM wikis with a "More info" link to a longer page (reachable only from that link) on why TiddlyWiki suits the pattern. |

## Related repositories

- [WikiSage](https://github.com/well-noted/WikiSage): AI companion plugin for TiddlyWiki
- [Logos](https://github.com/well-noted/Logos): agent-based modeling environment compatible with NetLogo
- [BatchWise](https://github.com/well-noted/BatchWise): meal-prep planner for Android with an optional agent-facing server
- [SleepWell](https://github.com/well-noted/SleepWell): ad-free sleep timer for Android
- [PuppetStudio](https://github.com/well-noted/PuppetStudio): captioned, animated clips from recorded conversations
- [MASTOC-LLM](https://github.com/well-noted/MASTOC-LLM): LLM agents in an agent-based commons model
- [dust-bowl-abm](https://github.com/well-noted/dust-bowl-abm) ([page](https://well-noted.github.io/dust-bowl-abm/)), [corded-ware-abm](https://github.com/well-noted/corded-ware-abm) ([page](https://well-noted.github.io/corded-ware-abm/)), and [heatwave-fires-abm](https://github.com/well-noted/heatwave-fires-abm) ([page](https://well-noted.github.io/heatwave-fires-abm/)): agent-based models on real places
- [pat-4-t-abm](https://github.com/well-noted/pat-4-t-abm) ([page](https://well-noted.github.io/pat-4-t-abm/)): a game theory model of cooperation between households

Videos are on [YouTube @well-noted](https://www.youtube.com/@well-noted).

## PDF version

Open the site's "Print or PDF" link (or add `#print` to the address) and print to PDF from a browser. The print layout is six Letter pages, one section per page, and is always light, whichever theme the screen is using.

## How it is built

The site is a TiddlyWiki 5.3.8 edition with a custom page template, stylesheet, and a small startup module that keeps the address bar in step with the current view and handles the light and dark toggle (which follows the system setting until you choose, and remembers your choice). Content is plain wikitext in `site/tiddlers/`, and the built file is `docs/index.html`, which GitHub Pages serves from the `/docs` folder.

To build it locally you need Node.js:

    npm install
    npm run dev      # live preview at http://localhost:8080
    npm run build    # writes docs/index.html

## License and credits

Copyright 2026 Thomas E. Tuoti. Built with [TiddlyWiki](https://tiddlywiki.com), which is open source under its own license.
