<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:5A0F1E,100:B3122F&height=210&section=header&text=Samira%20Sindha&fontSize=60&fontColor=F4EDE1&fontAlignY=36&desc=Computer%20Science%20%7C%20Machine%20Learning%20%7C%20Full-Stack&descSize=18&descAlignY=58" width="100%" alt="header"/>
</p>

<p align="center">
  <a href="https://github.com/samirasindha">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=24&duration=3200&pause=900&color=5A0F1E&background=FFFFFF00&center=true&vCenter=true&width=760&lines=CS+student+based+in+Texas;I+build+ML+projects+end+to+end;Spoiler+Detector%3A+live+on+the+Chrome+Web+Store;Pagewise%3A+ask+your+PDFs%2C+get+the+exact+page;DreamFlix%3A+a+streaming+site+AI+agents+can+use;Hold+Please%3A+finds+a+book+I+can+borrow+tonight;Freeze+the+splits.+Test+once.+Report+honestly." alt="typing intro"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/samirasindha/"><img src="https://img.shields.io/badge/LinkedIn-5A0F1E?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://chromewebstore.google.com/detail/spoiler-detector/fnbjpdecfdhdjpdncffepfbdpcnpknej"><img src="https://img.shields.io/badge/Spoiler%20Detector-Chrome%20Web%20Store-B3122F?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Spoiler Detector on the Chrome Web Store"/></a>
</p>

---

## about

```python
samira = {
    "studying": "B.S. Computer Science",
    "based":    "Texas",
    "builds":   ["ML / NLP projects", "full-stack web apps", "browser extensions"],
    "stack":    ["Python", "PyTorch", "FastAPI", "React", "Postgres"],
    "also":     "runs social media for a family business",
    "rule":     "tune on dev, test once, write down every decision",
}
```

## projects

<table>
<tr>
<td width="50%" valign="top">

### [Spoiler Detector](https://github.com/samirasindha/spoiler-detector)
`status: done, live on the Chrome Web Store`

Reproduced an ACL 2019 spoiler-detection paper on 60,000 Goodreads reviews, then tested how well models catch spoilers in books they have never seen. A fine-tuned MiniLM held up best, and giving it the book's blurb improved how well it ranked spoilers within a review. It ships as a Chrome extension that blurs spoilers on Goodreads, with the model running entirely in the browser.

[**Install it from the Chrome Web Store**](https://chromewebstore.google.com/detail/spoiler-detector/fnbjpdecfdhdjpdncffepfbdpcnpknej)

![](https://img.shields.io/badge/paper%20baseline-reproduced-F3AEB8?style=flat-square&labelColor=5A0F1E)
![](https://img.shields.io/badge/runs-100%25%20in%20browser-F3AEB8?style=flat-square&labelColor=5A0F1E)
![](https://img.shields.io/badge/model-23%20MB%20int8-F3AEB8?style=flat-square&labelColor=5A0F1E)

`Python` `PyTorch` `Transformers` `ONNX` `transformers.js` `Chrome extension`

</td>
<td width="50%" valign="top">

### [Shade Triage](https://github.com/samirasindha/shade-triage)
`status: done`

Three classifiers for foundation shade complaints (depth, undertone, oxidizing), scored on hand-labeled reviews with bootstrap confidence intervals. A fine-tuned DeBERTa model beat a careful keyword baseline and a zero-shot model on depth and undertone.

![](https://img.shields.io/badge/hand--labeled-647%20reviews-F3AEB8?style=flat-square&labelColor=5A0F1E)
![](https://img.shields.io/badge/%22too%20warm%22%20recall-21%25%20to%2071%25-F3AEB8?style=flat-square&labelColor=5A0F1E)

`Python` `PyTorch` `Transformers` `DeBERTa-v3`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Pagewise](https://github.com/samirasindha/pagewise)
`status: built and evaluated, sign-in next`

A study app where students upload their course PDFs and ask questions. Every answer is cited to the exact page, and if no passage supports an answer it says "not found" instead of guessing. On a 34-question hand-labeled test, it cited the right page for all 24 answerable questions and refused all 10 unanswerable ones, including 6 on-topic trick questions.

![](https://img.shields.io/badge/correct%20page%20cited-24%2F24-F3AEB8?style=flat-square&labelColor=5A0F1E)
![](https://img.shields.io/badge/unanswerable%20refused-10%2F10-F3AEB8?style=flat-square&labelColor=5A0F1E)
![](https://img.shields.io/badge/per--student-data%20isolation-F3AEB8?style=flat-square&labelColor=5A0F1E)

`React` `FastAPI` `PostgreSQL` `pgvector` `Gemini API` `Supabase Auth` `Docker`

</td>
<td width="50%" valign="top">

### [DreamFlix](https://github.com/samirasindha/dreamflix)
`status: done, AI video generation next`

A streaming-style site where some shows are only ideas until someone asks for them. It has my own secure sign-in, search, video playback and watchlists, plus an MCP server so Claude can find titles and manage your list while the page updates live. Load testing found a deadlock that froze the API at 50 users, so I rewrote the backend to be fully async.

![](https://img.shields.io/badge/tests-51%20passing-F3AEB8?style=flat-square&labelColor=5A0F1E)
![](https://img.shields.io/badge/AI%20agents-MCP%20server-F3AEB8?style=flat-square&labelColor=5A0F1E)
[![CI](https://github.com/samirasindha/dreamflix/actions/workflows/ci.yml/badge.svg)](https://github.com/samirasindha/dreamflix/actions/workflows/ci.yml)

`Next.js` `TypeScript` `FastAPI` `PostgreSQL` `MCP` `Playwright` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Hold Please](https://github.com/samirasindha/hold-please-demo)
`status: done` &nbsp; [**live demo**](https://samirasindha.github.io/hold-please-demo/)

A personal library app that checks every book on my want-to-read list against Libby, cloudLibrary and local library shelves, then picks one I can actually borrow right now, by mood. Dewey, a pixel cat, runs the front desk, and the room follows the real time of day, from morning light to a night desk where he naps.

![](https://img.shields.io/badge/checks-4%20library%20systems-F3AEB8?style=flat-square&labelColor=5A0F1E)
![](https://img.shields.io/badge/tests-22%20passing-F3AEB8?style=flat-square&labelColor=5A0F1E)

`JavaScript` `Node.js` `SQLite` `Turso` `GitHub Actions`

</td>
<td width="50%" valign="top">

### TinyVoice Urdu
`status: in progress`

A small Urdu voice that runs in the browser and works out which word you mean. Urdu usually leaves out short vowels, so different words share a spelling (main and mein, kya and kiya), and the text-to-speech tools I tested read them all the same way. TinyVoice picks the right reading from the sentence before speaking.

`Python` `PyTorch` `eSpeak` `Piper` `WebAssembly`

</td>
</tr>
</table>

## stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,fastapi,react,nextjs,ts,vite,js,html,css,postgres,sqlite,nodejs,supabase,docker,git,github,githubactions,vscode&perline=19" alt="skills"/>
</p>

<p align="center"><sub>also: Hugging Face Transformers, ONNX, transformers.js, pgvector, Gemini API, MCP, Playwright, PyMuPDF, Whisper</sub></p>

---

<p align="center">
  Working on something in ML, NLP, or edtech? I'd love to hear about it.<br/><br/>
  <a href="https://www.linkedin.com/in/samirasindha/"><img src="https://img.shields.io/badge/Say%20hi%20on%20LinkedIn-B3122F?style=for-the-badge&logo=linkedin&logoColor=white" alt="Say hi on LinkedIn"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:B3122F,100:5A0F1E&height=110&section=footer" width="100%" alt="footer"/>
</p>
