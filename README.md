# arsalanfakhraei.ca

Portfolio site of Arsalan Fakhraei. It is a static site with no build step: every file in this folder is served as it is by GitHub Pages.

- `index.html`: home page (introduction, selected work, analytics projects, about)
- `work/`: one page per project, including the ChartroomPro page and the interactive dot-com dashboard
- `css/site.css`: all styles
- `assets/js/`: scroll animations (`site.js`), chart helpers (`charts.js`) and Plotly
- `assets/img/`, `assets/video/`: images and silent video clips
- `assets/pdf/`: resume, Intact Financial pitch deck and the sample daily report
- `404.html`: page shown for addresses that do not exist
- `sitemap.xml`, `robots.txt`: for search engines
- `CNAME`: tells GitHub Pages the custom domain

To update the resume, replace `assets/pdf/Arsalan_Fakhraei_Resume.pdf` with the new file under the same name.

After changing `css/site.css`, raise the `?v=` number on the stylesheet link in each page so that browsers load the new version.
