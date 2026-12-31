<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F2A44,100:C8102E&height=210&section=header&text=Samira%20Sindha&fontSize=60&fontColor=FFFFFF&fontAlignY=36&desc=Computer%20Science%20%7C%20Machine%20Learning%20%7C%20Full-Stack&descSize=18&descAlignY=58" width="100%" alt="header"/>
</p>

<p align="center">
  <a href="https://github.com/samirasindha">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=24&duration=3200&pause=900&color=1F2A44&background=FFE45C00&center=true&vCenter=true&width=760&lines=CS+student+based+in+Texas;I+build+ML+projects+end+to+end;Spoiler+Detector%3A+blurs+spoilers+right+in+your+browser;Hold+Please%3A+finds+a+book+I+can+borrow+tonight;Pagewise%3A+ask+your+PDFs%2C+get+the+exact+page;Freeze+the+splits.+Test+once.+Report+honestly." alt="typing intro"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/samirasindha/"><img src="https://img.shields.io/badge/LinkedIn-1F2A44?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

---

## about

```python
samira = {
    "studying": "B.S. Computer Science",
    "based":    "Texas",
    "builds":   ["ML / NLP projects", "full-stack web apps", "small data pipelines"],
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
`status: done`

Reproduced an ACL 2019 spoiler-detection paper on 60,000 Goodreads reviews, then tested how well models catch spoilers in books they have never seen. A fine-tuned MiniLM held up best, and giving it the book's blurb improved how well it ranked spoilers within a review. It ships as a Chrome extension that blurs spoilers on Goodreads, with the model running entirely in the browser.

![](https://img.shields.io/badge/paper%20baseline-reproduced-FFE45C?style=flat-square&labelColor=1F2A44)
![](https://img.shields.io/badge/runs-100%25%20in%20browser-FFE45C?style=flat-square&labelColor=1F2A44)
![](https://img.shields.io/badge/model-23%20MB%20int8-FFE45C?style=flat-square&labelColor=1F2A44)

`Python` `PyTorch` `Transformers` `ONNX` `transformers.js` `Chrome extension`

</td>
<td width="50%" valign="top">

### Shade Triage
`status: done`

Three classifiers for foundation shade complaints (depth, undertone, oxidizing), scored on hand-labeled reviews with bootstrap confidence intervals. A fine-tuned DeBERTa model beat a careful keyword baseline and a zero-shot model on depth and undertone.

![](https://img.shields.io/badge/hand--labeled-647%20reviews-FFE45C?style=flat-square&labelColor=1F2A44)
![](https://img.shields.io/badge/%22too%20warm%22%20recall-21%25%20to%2071%25-FFE45C?style=flat-square&labelColor=1F2A44)

`Python` `PyTorch` `Transformers` `DeBERTa-v3`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Pagewise
`status: MVP built, evaluation in progress`

A study app where students upload their course PDFs and ask questions. Every answer is cited to the exact page, and if no passage supports an answer it says "not found" instead of guessing.

![](https://img.shields.io/badge/answers-cited%20to%20the%20page-FFE45C?style=flat-square&labelColor=1F2A44)
![](https://img.shields.io/badge/per--student-data%20isolation-FFE45C?style=flat-square&labelColor=1F2A44)

`React` `FastAPI` `PostgreSQL` `pgvector` `Gemini API` `Supabase Auth` `Docker`

</td>
<td width="50%" valign="top">

### DreamFlix
`status: in progress`

A streaming-style site where some shows are only ideas until someone asks AI to generate them. Browsing, search, video playback, watchlists and secure email sign-in already work, and the job system is built so one click can never pay for two videos.

![](https://img.shields.io/badge/tests-35%20passing-FFE45C?style=flat-square&labelColor=1F2A44)

`Next.js` `TypeScript` `FastAPI` `PostgreSQL` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Hold Please](https://github.com/samirasindha/hold-please-demo)
`status: done` &nbsp; [live demo](https://samirasindha.github.io/hold-please-demo/)

A personal library app that checks every book on my want-to-read list against Libby, cloudLibrary and local library shelves, then picks one I can actually borrow right now, by mood. Dewey, a pixel cat, runs the front desk, and the room follows the real time of day, from morning light to a night desk where he naps.

![](https://img.shields.io/badge/checks-4%20library%20systems-FFE45C?style=flat-square&labelColor=1F2A44)
![](https://img.shields.io/badge/tests-22%20passing-FFE45C?style=flat-square&labelColor=1F2A44)

`JavaScript` `Node.js` `SQLite` `Turso` `GitHub Actions`

</td>
<td width="50%" valign="top">

### Coming up
`status: planned`

**TinyVoice Urdu**, a small Urdu speech project.

</td>
</tr>
</table>

## stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,pytorch,fastapi,react,nextjs,ts,vite,js,html,css,postgres,sqlite,nodejs,supabase,docker,git,github,vscode&perline=14" alt="skills"/>
</p>

<p align="center"><sub>also: Hugging Face Transformers, ONNX, transformers.js, pgvector, Gemini API, PyMuPDF, Whisper</sub></p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=samirasindha&layout=compact&langs_count=6&hide=jupyter%20notebook&bg_color=FFFFFF&title_color=1F2A44&text_color=1F2A44&border_color=C8102E&card_width=380" alt="top languages"/>
</p>

---

<p align="center">
  Working on something in ML, NLP, or edtech? I'd love to hear about it.<br/><br/>
  <a href="https://www.linkedin.com/in/samirasindha/"><img src="https://img.shields.io/badge/Say%20hi%20on%20LinkedIn-C8102E?style=for-the-badge&logo=linkedin&logoColor=white" alt="Say hi on LinkedIn"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:C8102E,100:1F2A44&height=110&section=footer" width="100%" alt="footer"/>
</p>
