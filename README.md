# arsalanfakhraei.ca

Portfolio site of Arsalan Fakhraei. It is a static site with no build step: every file in this folder is served as it is by GitHub Pages.

- `index.html`: home page (introduction, highlights and links to each section)
- `work/index.html`: Work page (equity research, trading, ChartroomPro and the dot-com dashboard)
- `analytics/index.html`: Analytics page (data projects in SQL, Python, R and Tableau)
- `about/index.html`: About page (the robots-to-finance story)
- `contact/index.html`: Contact page
- `work/`: one page per project, including the trading page, the ChartroomPro page and the interactive dot-com dashboard
- `css/site.css`: all styles
- `assets/js/`: scroll animations (`site.js`), chart helpers (`charts.js`) and Plotly
- `assets/img/`, `assets/video/`: images and silent video clips, including `share-arsalan-fakhraei.jpg`, the image shown in link previews
- `assets/pdf/`: resume, Intact Financial pitch deck and the final issue of the daily report (November 6, 2026)
- `404.html`: page shown for addresses that do not exist
- `sitemap.xml`, `robots.txt`: for search engines
- `CNAME`: tells GitHub Pages the custom domain

The navigation bar is written out in each page, so a change to it has to be made in every HTML file.

To update the resume, replace `assets/pdf/Arsalan_Fakhraei_Resume.pdf` with the new file under the same name.

After changing `css/site.css`, raise the `?v=` number on the stylesheet link in each page so that browsers load the new version.
