<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="theme-color" content="#fbfaf6" />
  <meta name="color-scheme" content="light" />
  <title>{{ page.title | escape }}{% unless page.view == 'home' %} | Aayush Khadka{% endunless %}</title>
  <meta name="description" content="{{ page.description | default: page.excerpt | strip_html | strip_newlines | truncatewords: 35 | escape }}" />
  <style>
  :root {
    color-scheme: light;
    color-scheme: only light;
    --paper: #fbfaf6;
    --ink: #152f2a;
    --text: #354540;
    --quiet: #566660;
    --line: #d6ded7;
    --accent: #12604e;
    --on-accent: #ffffff;
    --contour: #afc7b9;
    --display: Georgia, "Times New Roman", serif;
    --radius: 16px;
  }
  html, body { padding: 0; margin: 0; }
  html, body, #ak-profile, #ak-profile .ak-sheet {
    background-color: #fbfaf6;
    color: #354540;
  }
  #ak-profile {
    min-height: 100vh;
    width: 100%;
    margin: 0;
    font: 400 17px/1.65 -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    text-align: left;
  }
  #ak-profile .ak-wrap { display: flex; flex-direction: column; min-height: 100vh; }
  #ak-profile main { flex: 1; min-width: 0; }
  #ak-profile *, #ak-profile *::before, #ak-profile *::after { box-sizing: border-box; }
  #ak-profile [hidden] { display: none !important; }
  #ak-profile .ak-sheet { overflow: hidden; overflow: clip; }
  #ak-profile .ak-wrap { width: min(88%, 990px); margin: auto; }
  #ak-profile :is(h1,h2,p,dl,dt,dd) { margin: 0; padding: 0; color: inherit; font: inherit; letter-spacing: normal; }
  #ak-profile a { color: var(--accent); text-decoration: none; font-weight: 550; font-size: inherit; }
  #ak-profile a:hover { text-decoration: underline; text-underline-offset: 4px; }
  #ak-profile a:focus-visible { outline: 3px solid var(--accent); outline-offset: 4px; }
  #ak-profile .ak-bar, #ak-profile .ak-foot {
    display: flex; align-items: center; justify-content: space-between; gap: 12px;
    min-height: 86px; font-size: 15px;
  }
  #ak-profile .ak-bar { border-bottom: 1px solid var(--line); min-height: 66px; }
  #ak-profile nav { display: flex; gap: clamp(16px, 3.4vw, 40px); align-items: center; }
  #ak-profile nav a, #ak-profile .ak-foot a { display: inline-flex; align-items: center; min-height: 44px; }
  #ak-profile .ak-bar nav { align-self: stretch; justify-content: flex-start; gap: 32px; }
  #ak-profile .ak-bar nav a { color: var(--text); font-weight: 500; align-self: stretch; justify-content: center; min-width: 44px; }
  #ak-profile .ak-bar nav a:hover { color: var(--accent); }
  #ak-profile .ak-bar nav [aria-current] {
    color: var(--accent); font-weight: 600; text-decoration: none;
    box-shadow: inset 0 -3px 0 var(--accent);
  }
  #ak-profile .ak-intro {
    display: grid;
    grid-template-columns: 61% 31%;
    grid-template-areas: "name photo" "intro photo" "links photo";
    grid-template-rows: 1fr auto 1fr;
    justify-content: space-between; align-items: center;
    padding: clamp(52px, 6.6vw, 78px) 0;
  }
  #ak-profile .ak-name { grid-area: name; align-self: end; }
  #ak-profile h1 {
    color: var(--ink); font: 400 clamp(38px, 7.2vw, 82px)/1.06 var(--display);
    letter-spacing: -.055em; margin-left: -.035em; text-wrap: balance;
  }
  #ak-profile .ak-name p { color: var(--accent); font-size: clamp(18px, 2vw, 23px); line-height: 1.35; font-weight: 550; margin-top: 12px; }
  #ak-profile .ak-lead {
    grid-area: intro; margin: 22px 0 28px; max-width: 47ch; text-wrap: pretty;
    font-size: clamp(17px, 1.9vw, 21px); line-height: 1.55;
  }
  #ak-profile .ak-links {
    grid-area: links; align-self: start; flex-wrap: wrap; gap: 4px clamp(18px, 2.6vw, 32px);
    font-size: clamp(14px, 1.48vw, 16px);
  }
  #ak-profile .ak-links span { margin-left: .25em; font: 1em/1 "Segoe UI Symbol", sans-serif; }
  #ak-profile .ak-cv {
    background: var(--accent); color: var(--on-accent); padding: 0 17px; border-radius: 7px; gap: 8px;
  }
  #ak-profile .ak-cv:hover { text-decoration: none; background: #0e4c3e; }
  #ak-profile .ak-photo { grid-area: photo; width: 100%; position: relative; isolation: isolate; }
  #ak-profile .ak-crop { overflow: hidden; position: relative; aspect-ratio: 1; border-radius: var(--radius); }
  #ak-profile .ak-crop img { display: block; width: 100%; height: 100%; object-fit: cover; object-position: center; }
  @supports not (aspect-ratio: 1) {
    #ak-profile .ak-crop { padding-top: 100%; }
    #ak-profile .ak-crop img { position: absolute; top: 0; left: 0; }
  }
  #ak-profile .ak-lines {
    position: absolute; width: 140%; max-width: none; height: auto; left: -23%; top: -14%; z-index: -1;
    color: var(--contour); overflow: visible; pointer-events: none;
  }
  #ak-profile .ak-row {
    display: grid; grid-template-columns: 28% 1fr; border-top: 1px solid var(--line);
    padding: clamp(32px, 4.2vw, 48px) 0; scroll-margin-top: 14px;
    font-size: clamp(16px, 1.65vw, 18px); text-wrap: pretty;
  }
  #ak-profile h2 { font: 400 clamp(27px, 3.25vw, 37px)/1.15 var(--display); letter-spacing: -.035em; color: var(--ink); }
  #ak-profile .ak-row p + p { margin-top: 16px; }
  #ak-profile dt { font-weight: 620; color: var(--ink); }
  #ak-profile dd + dt { margin-top: 24px; }
  #ak-profile .ak-focus { font-size: .92em; color: var(--quiet); margin-top: 4px; }
  #ak-profile .ak-foot { border-top: 1px solid var(--line); color: var(--quiet); font-size: 14px; }
  @media (max-width: 880px) {
    #ak-profile .ak-intro { grid-template-columns: 64% 30%; }
    #ak-profile .ak-links { column-gap: 16px; }
    #ak-profile .ak-cv { padding: 0 12px; }
    #ak-profile .ak-lead { margin: 16px 0 20px; }
  }
  @media (max-width: 730px) {
    #ak-profile .ak-intro {
      grid-template-columns: 68% 26%;
      grid-template-areas: "name photo" "intro intro" "links links";
      grid-template-rows: auto auto auto; padding: 38px 0 32px;
    }
    #ak-profile .ak-name { align-self: center; }
    #ak-profile .ak-name p { margin-top: 8px; font-size: clamp(16px, 3.3vw, 20px); }
    #ak-profile h1 { font-size: 8.1vw; }
    #ak-profile .ak-lead { max-width: 100%; margin: 24px 0 18px; font-size: 18px; }
    #ak-profile .ak-links { column-gap: clamp(16px, 4.5vw, 28px); }
    #ak-profile .ak-row { display: block; padding: 28px 0; }
    #ak-profile h2 { margin-bottom: 14px; font-size: 30px; }
    #ak-profile .ak-bar { min-height: 60px; font-size: 15px; }
    #ak-profile .ak-bar nav { gap: 24px; }
  }
  @media (max-width: 485px) {
    #ak-profile .ak-intro { grid-template-columns: 56% 36%; }
    #ak-profile h1 { font-size: 10.5vw; line-height: 1; }
    #ak-profile .ak-name p { font-size: clamp(14px, 3.8vw, 17px); text-wrap: balance; }
    #ak-profile .ak-lead { font-size: 17px; }
    #ak-profile .ak-links { display: grid; grid-template-columns: max-content max-content; column-gap: 8vw; justify-items: start; }
    #ak-profile .ak-cv { padding: 0; background: none; color: var(--accent); }
    #ak-profile .ak-cv:hover { background: none; text-decoration: underline; }
    #ak-profile .ak-cv svg { width: 15px; }
  }
  #ak-profile .ak-heading { padding: clamp(36px, 5.8vw, 68px) 0 clamp(30px, 4.8vw, 56px); }
  #ak-profile .ak-heading p { color: var(--quiet); font-size: clamp(17px, 2.1vw, 21px); margin-top: 10px; }
  #ak-profile .ak-empty { padding: 44px 0; color: var(--quiet); border-top: 1px solid var(--line); }
  #ak-profile .ak-entry { grid-template-columns: 24% 1fr; }
  #ak-profile .ak-meta { color: var(--quiet); font-size: .9em; line-height: 1.6; }
  #ak-profile .ak-entry .ak-meta { margin: 5px 0 12px; }
  #ak-profile .ak-topic { display: block; color: var(--accent); font-weight: 600; margin-top: 3px; }
  #ak-profile .ak-entry h2 { font-size: clamp(26px, 3vw, 34px); margin: 0 0 12px; }
  #ak-profile .ak-entry h2 a { color: var(--ink); font-weight: 400; }
  #ak-profile .ak-entry h2 a:hover { color: var(--accent); }
  #ak-profile .ak-entry h2 span { font: 400 .75em/1 "Segoe UI Symbol", sans-serif; color: var(--accent); }
  #ak-profile .ak-article {
    max-width: 710px; margin: auto; padding: clamp(24px, 4vw, 48px) 0;
    font-size: clamp(17px, 1.85vw, 19px); overflow-wrap: anywhere;
  }
  #ak-profile .ak-article h1 { font-size: clamp(36px, 5.1vw, 57px); letter-spacing: -.04em; line-height: 1.1; margin: 18px 0; }
  #ak-profile .ak-article header { border-bottom: 1px solid var(--line); padding-bottom: 28px; margin-bottom: 32px; }
  #ak-profile .ak-back { display: inline-flex; align-items: center; gap: 8px; min-height: 44px; font-size: 16px; }
  #ak-profile .ak-prose { line-height: 1.8; }
  #ak-profile .ak-prose :is(p, ul, ol, pre, blockquote, table, figure) { margin: 0 0 1.25em; }
  #ak-profile .ak-prose :is(h2,h3,h4) { margin: 1.45em 0 .5em; line-height: 1.25; color: var(--ink); }
  #ak-profile .ak-prose h2 { font-size: 1.65em; }
  #ak-profile .ak-prose a { text-decoration: underline; text-underline-offset: .15em; }
  #ak-profile .ak-prose :is(img, video) { max-width: 100%; height: auto; border-radius: 8px; }
  #ak-profile .ak-prose blockquote { padding-left: 1em; border-left: 3px solid var(--accent); color: var(--quiet); }
  #ak-profile .ak-prose pre { padding: 1em; border-radius: 8px; background: #eaf0eb; }
  #ak-profile .ak-prose code { font-size: .9em; }
  #ak-profile .ak-prose :is(pre,table) { display: block; max-width: 100%; overflow-x: auto; }
  #ak-profile .ak-prose :is(td,th) { padding: .5em; border-bottom: 1px solid var(--line); }
  #ak-profile .ak-prose hr { border: 0; border-top: 1px solid var(--line); margin-block: 2em; }
  @media (max-width: 730px) {
    #ak-profile .ak-topic { display: inline; margin-left: 16px; }
  }
  </style>
</head>
<body>
<div id="ak-profile">
  <div class="ak-sheet">
    <div class="ak-wrap" id="ak-top">
      <header class="ak-bar">
        <nav aria-label="Main">
          <a href="{{ '/' | relative_url }}"{% if page.view == 'home' %} aria-current="page"{% endif %}>Home</a>
          <a href="{{ '/blog/' | relative_url }}"{% if page.view == 'blog' %} aria-current="page"{% elsif page.collection == 'posts' %} aria-current="location"{% endif %}>Blog</a>
        </nav>
      </header>
      <main>
        {% if page.collection == 'posts' %}
        <article class="ak-article">
          <header>
            <a class="ak-back" href="{{ '/blog/' | relative_url }}"><span aria-hidden="true">←</span> All posts</a>
            <h1>{{ page.title | escape }}</h1>
            <p class="ak-meta">Aayush Khadka · <time datetime="{{ page.date | date: '%Y-%m-%d' }}">{{ page.date | date: "%B %-d, %Y" }}</time>{% if page.topic %} · {{ page.topic | escape }}{% endif %}</p>
          </header>
          <div class="ak-prose">
            {{ content }}
          </div>
          <a class="ak-back" href="{{ '/blog/' | relative_url }}"><span aria-hidden="true">←</span> All posts</a>
        </article>
        {% else %}
        {{ content }}
        {% endif %}
      </main>
      <footer class="ak-foot">
        <span>© Aayush Khadka</span>
        <a href="#ak-top">Back to top <span aria-hidden="true">↑</span></a>
      </footer>
    </div>
  </div>
</div>
</body>
</html>
