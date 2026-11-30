<!-- ==================== PROFILE BANNER ==================== -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=220&section=header&text=Welcome%20to%20my%20GitHub&fontSize=38&fontColor=ffffff&fontAlignY=38&animation=fadeIn"/>
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=220&section=header&text=Welcome%20to%20my%20GitHub&fontSize=38&fontColor=ffffff&fontAlignY=38&animation=fadeIn"/>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=220&section=header&text=Welcome%20to%20my%20GitHub&fontSize=38&fontColor=ffffff&fontAlignY=38&animation=fadeIn" width="100%" alt="GitHub profile banner"/>
</picture>

<!-- ==================== INTRODUCTION ==================== -->
<h1 align="center">Hey there, I'm ARUN K 👋</h1>

<h3 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=EF93C4&center=true&vCenter=true&width=600&lines=Cloud+Computing+Enthusiast;Java+Developer;AWS+Learner;Passionate+about+Technology;Always+Learning+Something+New!" alt="Typing SVG"/>
</h3>

<p align="center">
  <img src="https://img.shields.io/github/followers/Arun-hub006?label=Followers&style=for-the-badge&color=EF93C4&labelColor=1a1b27" alt="Followers"/>
  <img src="https://img.shields.io/github/stars/Arun-hub006?label=Stars&style=for-the-badge&color=F8BBD0&labelColor=1a1b27" alt="Stars"/>
  <img src="https://komarev.com/ghpvc/?username=Arun-hub006&label=Profile+Views&color=FF69B4&style=for-the-badge" alt="Profile Views"/>
</p>

---

<!-- ==================== ABOUT ME ==================== -->
<h2 align="center">🌸 About Me</h2>

<table align="center" border="0">
<tr>
<td width="65%" valign="middle">

- 👨‍💻 Hi! I'm **ARUN K**, an aspiring developer.
- ☁️ Interested in **Cloud Computing and AWS**.
- 💻 Learning and building applications using **Java**.
- 🚀 Exploring cloud technologies and software development.
- 🌱 Always improving my programming and technical skills.
- 🎯 My goal is to build useful, scalable applications.
- ⚡ I believe in learning by building and experimenting.

</td>
<td width="35%" align="center" valign="middle">
  <img src="https://github-readme-stats.vercel.app/api?username=Arun-hub006&show_icons=true&hide_border=true&bg_color=0D1117&title_color=EF93C4&icon_color=FF69B4&text_color=FFFFFF" width="100%" alt="GitHub stats"/>
</td>
</tr>
</table>

---

<!-- ==================== TECH STACK ==================== -->
<h2 align="center">🛠️ Tech Stack & Tools</h2>

<p align="center">
  <b>Programming Languages</b>
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=java,c,python&theme=dark" alt="Programming languages"/>
</p>

<p align="center">
  <b>Cloud & Development</b>
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=aws,github,git,vscode,eclipse&theme=dark" alt="Cloud and development tools"/>
</p>

<p align="center">
  <b>Web Technologies & Database</b>
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=html,css,js,mysql&theme=dark" alt="Web and database technologies"/>
</p>

---

<!-- ==================== GITHUB STATISTICS ==================== -->
<h2 align="center">📊 GitHub Statistics</h2>

<p align="center">
  <img width="49%" src="https://github-readme-stats.vercel.app/api?username=Arun-hub006&show_icons=true&hide_border=true&bg_color=0D1117&title_color=EF93C4&icon_color=FF69B4&text_color=FFFFFF&ring_color=EF93C4" alt="GitHub Stats"/>
  <img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Arun-hub006&layout=compact&hide_border=true&bg_color=0D1117&title_color=EF93C4&text_color=FFFFFF" alt="Top Languages"/>
</p>

---

<!-- ==================== GITHUB STREAK ==================== -->
<h2 align="center">🔥 Contribution Streak</h2>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Arun-hub006&theme=transparent&hide_border=true&ring=EF93C4&fire=FF69B4&currStreakLabel=F8BBD0&sideLabels=EF93C4&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=AAAAAA" width="75%" alt="GitHub streak"/>
</p>

---

<!-- ==================== ACTIVITY GRAPH ==================== -->
<h2 align="center">📈 Contribution Activity</h2>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=Arun-hub006&bg_color=0D1117&color=F8BBD0&line=EF93C4&point=FF69B4&area=true&hide_border=true" width="100%" alt="GitHub activity graph"/>
</p>

---

<!-- ==================== CONTRIBUTION SNAKE ==================== -->
<h2 align="center">🐍 Contribution Snake</h2>

<p align="center">
  <img src="https://raw.githubusercontent.com/Arun-hub006/Arun-hub006/output/github-contribution-grid-snake.svg" alt="Contribution snake animation"/>
</p>

<!--
GITHUB ACTION SETUP:

1. Create a repository named Arun-hub006.
2. Go to Settings → Actions → General.
3. Enable read and write permissions for GitHub Actions.
4. Create the following workflow:

File: .github/workflows/snake.yml

name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - name: Generate Snake Animation
        uses: Platane/snk@v3
        with:
          github_user_name: Arun-hub006
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Push Snake Animation
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

5. Go to Actions and manually run Generate Contribution Snake.
6. Your output branch will contain the generated animation.
-->

---

<!-- ==================== CONNECT WITH ME ==================== -->
<h2 align="center">🌐 Connect With Me</h2>

<p align="center">
  <a href="https://www.linkedin.com/in/YOUR-LINKEDIN-USERNAME">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-EF93C4?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://x.com/YOUR-X-USERNAME">
    <img src="https://img.shields.io/badge/X-Follow-F8BBD0?style=for-the-badge&logo=x&logoColor=black" alt="X"/>
  </a>
  <a href="https://www.instagram.com/YOUR-INSTAGRAM-USERNAME">
    <img src="https://img.shields.io/badge/Instagram-Follow-FF69B4?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/>
  </a>
  <a href="https://www.tiktok.com/@YOUR-TIKTOK-USERNAME">
    <img src="https://img.shields.io/badge/TikTok-Follow-EF93C4?style=for-the-badge&logo=tiktok&logoColor=white" alt="TikTok"/>
  </a>
  <a href="https://www.youtube.com/@YOUR-YOUTUBE-CHANNEL">
    <img src="https://img.shields.io/badge/YouTube-Subscribe-FF69B4?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"/>
  </a>
  <a href="mailto:YOUR-EMAIL@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-F8BBD0?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

---

<!-- ==================== PROFILE VISITOR MESSAGE ==================== -->
<h3 align="center">💗 Thanks for Visiting My Profile!</h3>

<p align="center">
  <i>"Keep learning, keep building, and keep growing."</i>
</p>

<!-- ==================== FOOTER ==================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:EF93C4,50:F8BBD0,100:FF69B4&height=120&section=footer" width="100%" alt="Pink waving footer"/>
</p>

<p align="center">
  <b>Made with 💗 by ARUN K</b>
</p>
