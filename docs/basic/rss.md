---
title: RSS 订阅
description: 订阅 Suffine Hub 的最新文章和修订，按日期和标签浏览站点动态。
hide:
  - navigation
  - toc
  - footer
  - feedback
---

<style>
.md-content__button, #rss [hidden], .no-js #rss-controls { display: none; }

#rss {
  --line: var(--md-default-fg-color--lightest);
  --muted: color-mix(in srgb, var(--md-default-fg-color) 72%, var(--md-default-bg-color));
  --accent: var(--md-typeset-a-color);
  max-width: 51rem;
  margin: 0 auto;
  padding: 0 1rem;
  font-size: .75rem;
  color: var(--muted);
}

#rss .rss-toggle, #rss :is(.rss-footer, .rss-feedback, .rss-links) button {
  font: inherit;
  color: inherit;
  cursor: pointer;
  min-height: 1.9rem;
  padding: 0 .45rem;
}

#rss button:not(.md-nav__link) svg {
  display: block;
  width: .88rem;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.8;
  stroke-linecap: round;
}

#rss :is(button, a):focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

/* 左侧阅读选项与右侧信息流各自对齐。 */
#rss-reader {
  --rss-scrollbar-width: 10px;
  display: grid;
  grid-template-columns: clamp(9.6rem, 22%, 11rem) minmax(0, 1fr);
  gap: 4.5%;
}

/* 沿用 Zensical 博文侧栏的署名、分组和导航样式。
   RSS 侧栏位于正文网格内，由页面控制列宽、吸顶和折叠。 */
#rss .rss-sidebar {
  --rss-sticky-top: 4rem;
  position: sticky;
  top: var(--rss-sticky-top);
  align-self: start;
  width: auto;
  height: auto;
  max-height: calc(100dvh - max(var(--rss-sticky-top), var(--rss-reader-top, 0px)) - 1rem);
  /* 随页面滚动即时调整高度，取消 .md-nav 的折叠动画。 */
  transition: none;
  overflow-y: auto;
  padding: 0;
  color: var(--md-default-fg-color);
  letter-spacing: normal;
}

/* 从两栏间距借出滚动条的位置，避免滚动条出现时标签重新换行。 */
@media screen and (min-width: 769px) {
  #rss .rss-sidebar {
    margin-inline-end: calc(-1 * var(--rss-scrollbar-width));
    scrollbar-gutter: stable;
  }
}

/* 侧栏与展开的标签列表共用滚动条样式。 */
#rss :is(.rss-sidebar, #rss-tag-list) {
  scrollbar-width: thin;
  scrollbar-color: var(--md-default-fg-color--lighter) transparent;
}

@supports selector(::-webkit-scrollbar) {
  #rss :is(.rss-sidebar, #rss-tag-list) {
    scrollbar-width: auto;
    scrollbar-color: auto;
  }
  #rss :is(.rss-sidebar, #rss-tag-list)::-webkit-scrollbar {
    width: var(--rss-scrollbar-width);
  }
  /* 透明边框保留拖动区域，滑块本身宽 4px。 */
  #rss :is(.rss-sidebar, #rss-tag-list)::-webkit-scrollbar-thumb {
    border: 3px solid transparent;
    border-radius: 10px;
    background: var(--md-default-fg-color--lighter) padding-box;
  }
  #rss :is(.rss-sidebar, #rss-tag-list)::-webkit-scrollbar-thumb:hover {
    background-color: var(--md-accent-fg-color);
  }
}

#rss .md-post__authors {
  /* 单作者不需要主题在平板断点下的多作者网格。 */
  display: flex;
  margin: 0 0 1.15rem;
  padding: 0;
  border: 0;
}

#rss .rss-profile { color: inherit; }
#rss .rss-profile:hover strong { color: var(--md-accent-fg-color); }

#rss .md-post__meta { margin-inline: 0; }
#rss .md-post__meta + .md-post__meta {
  padding-top: .85rem;
  margin-top: .85rem;
  border-top: .05rem solid var(--line);
}
#rss .md-post__title { display: block; padding-inline: 0; margin-bottom: .4rem; }
#rss .md-nav__list { display: grid; gap: .2rem; padding: 0; margin: 0; }
#rss .md-nav__link {
  padding: .35rem .6rem;
  align-items: center;
  color: inherit;
  font: inherit;
  cursor: pointer;
  text-align: start;
}

/* 与主导航的悬浮和选中状态保持一致。 */
#rss .rss-sidebar button {
  background: transparent;
  cursor: pointer;
  transition: color .25s, background-color .25s, border-color .25s;
}
#rss .rss-sidebar button:is(:hover, :focus-visible) {
  background: var(--line);
}
#rss .rss-sidebar button:is([aria-pressed="true"], .rss-toggle[aria-expanded="true"]),
#rss:has(.rss-links:popover-open) .rss-subscribe {
  color: var(--md-accent-fg-color);
  background: var(--md-accent-fg-color--transparent);
}
#rss .md-nav__link svg { stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
#rss .md-nav__link[aria-pressed="true"] { font-weight: 500; }
#rss .md-nav__link[aria-pressed="true"] svg { opacity: 1; }
#rss .md-nav__list.rss-views {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: .2rem;
}
#rss .rss-views .md-nav__link {
  justify-content: center;
  gap: .22rem;
  padding-inline: .14rem;
  white-space: nowrap;
}

.rss-tag-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: .45rem;
}
#rss .rss-tag-heading .md-post__title { margin: 0; }
#rss-tag-more {
  padding: .2rem .35rem;
  font-size: .6rem;
  color: var(--muted);
  border-radius: .3rem;
}
#rss-tag-list {
  display: flex;
  flex-wrap: wrap;
  gap: .32rem;
  max-height: 12rem;
  overflow-y: auto;
}
/* 首屏按标签区的可用宽度估算行数。标签生成后由内容自然撑开。 */
#rss-tag-filter:has(#rss-tag-list:empty) {
  visibility: hidden;
  container-type: inline-size;
}
#rss-tag-list:empty {
  --rows: 5;
  --row-height: calc(.64rem * 1.4 + .44rem + 2px);
  height: calc(var(--rows) * (var(--row-height) + .32rem) - .32rem);
}
@container (width < 10rem) {
  #rss-tag-list:empty { --rows: 6; }
}
#rss-tag-list button {
  padding: .22rem .32rem;
  border: 1px solid color-mix(in srgb, currentColor 16%, transparent);
  border-radius: .3rem;
  font-size: .64rem;
  line-height: 1.4;
  color: inherit;
  text-align: left;
  overflow-wrap: anywhere;
}
#rss-tag-list button:is(:hover, :focus-visible, [aria-pressed="true"]) {
  border-color: color-mix(in srgb, var(--md-accent-fg-color) 55%, transparent);
}
#rss #rss-tag-more:is(:hover, :focus-visible) { color: var(--md-accent-fg-color); }
#rss-tag-list span { margin-left: .22rem; opacity: .62; }
#rss-tag-list button:focus-visible { outline-offset: -2px; }

#rss .rss-toggle, .no-js #rss .rss-toggle { display: none; }
.rss-toggle, .rss-footer {
  display: flex;
  align-items: center;
  gap: .5rem;
}

.rss-footer button {
  border: 1px solid var(--line);
  border-radius: .35rem;
  transition: border-color .2s;
}
#rss .rss-footer button:is(:hover, :focus-visible) {
  border-color: var(--md-accent-fg-color);
}

.rss-subscribe { anchor-name: --subscribe; }
#rss .rss-subscribe { width: 100%; margin: .85rem 0 0; }
#rss .rss-subscribe svg { color: #dc741f; opacity: 1; }
.rss-links {
  position: fixed;
  inset: 0;
  margin: auto;
  width: min(11rem, 94vw);
  font-size: .7rem;
  height: fit-content;
  padding: .3rem;
  border: 1px solid var(--line);
  border-radius: .45rem;
  background: var(--md-default-bg-color);
  color: var(--muted);
  box-shadow: 0 .25rem 1rem #0001;
}

@supports (position-anchor: --subscribe) {
  .rss-links {
    position-anchor: --subscribe;
    inset: calc(anchor(bottom) + .3rem) auto auto anchor(left);
    position-try-fallbacks: flip-block, flip-inline;
    margin: 0;
  }
}

@media (min-width: 769px) {
  .rss-links { width: anchor-size(width, 11rem); }
}

.rss-links > div {
  display: flex;
  gap: .15rem;
}
.rss-links > div + div { margin-top: .15rem; }
#rss .rss-links :is(a, button:not([hidden])) {
  display: flex;
  align-items: center;
  border-radius: .35rem;
  min-height: 2rem;
  transition: color .2s, background-color .2s;
}
#rss .rss-links a {
  flex: 1;
  gap: .5rem;
  padding: .3rem;
  color: var(--md-default-fg-color);
}
.rss-links a svg {
  width: 1.3em;
  fill: none;
  stroke: currentColor;
  stroke-width: 2;
  stroke-linecap: round;
  stroke-linejoin: round;
  opacity: .6;
}
#rss .rss-links :is(a, button):is(:hover, :focus-visible) {
  color: var(--md-accent-fg-color);
  background: var(--md-accent-fg-color--transparent);
}

/* 在按钮内显示反馈，避免主题工具提示被原生 popover 遮挡。 */
#rss .rss-links button {
  justify-content: center;
  width: 2.6rem;
  padding: 0;
  font-size: .65rem;
}
#rss .rss-links button:is(:hover, :focus-visible, [data-copied]) svg { display: none; }
.rss-links button:is(:hover, :focus-visible)::after { content: "复制"; }
.rss-links button[data-copied]::after { content: "已复制"; }

/* 摘要按天分组。 */
.rss-date {
  display: flex;
  align-items: center;
  gap: .8rem;
  font-size: .72rem;
  font-variant-numeric: tabular-nums;
}

.rss-date::after {
  content: "";
  flex: 1;
  border-top: 1px solid var(--line);
}

.rss-day + .rss-day { margin-top: .9rem; }
#rss .rss-entry {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: .22rem .75rem;
  color: var(--md-default-fg-color);
  padding: .7rem 0;
  overflow-wrap: anywhere;
}

.rss-title { margin-right: auto; font-size: .86rem; font-weight: 600; }
.rss-entry:is(:hover, :focus-visible) .rss-title { color: var(--accent); }

/* 空间不足时，标签整体移到标题下一行，再按单个标签换行。 */
.rss-tags {
  display: flex;
  flex-wrap: wrap;
  gap: .1rem .55rem;
  font-size: .66rem;
  color: var(--muted);
}
.rss-tag::before { content: "#"; margin-right: .08rem; opacity: .65; }

.rss-summary {
  flex-basis: 100%;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  overflow: hidden;
  line-height: 1.7;
  color: var(--muted);
}

/* 年份和文章共用日期列与时间轴，连线在首尾圆点处收束。 */
#rss-items[data-view="list"] {
  --timeline-color: color-mix(in srgb, var(--md-default-fg-color) 4%, transparent);
  container-type: inline-size;
  font-variant-numeric: tabular-nums;
}
[data-md-color-scheme="slate"] #rss-items[data-view="list"] {
  --timeline-color: color-mix(in srgb, var(--md-default-fg-color) 12%, transparent);
}
.rss-year { --date-width: 2.3rem; --axis-width: 2.45rem; }
.rss-year + .rss-year { margin-top: .5rem; }
#rss .rss-year :is(.rss-year-heading, .rss-entry) {
  position: relative;
  display: grid;
  grid-template-columns: var(--date-width) var(--axis-width) minmax(0, 1fr) fit-content(32%);
  align-items: center;
  gap: 0;
  padding: .38rem .5rem;
  border-radius: .4rem;
  transition: background-color .18s, color .18s;
}
.rss-year :is(.rss-year-heading, .rss-entry)::before {
  content: "";
  grid-area: 1 / 2;
  justify-self: center;
  width: .23rem;
  height: .23rem;
  border-radius: 1rem;
  background: var(--accent);
  z-index: 1;
  transition: height .2s ease;
}
.rss-year :is(.rss-year-heading, .rss-entry)::after {
  content: "";
  position: absolute;
  grid-column: 2 / 3;
  left: calc(50% - .5px);
  inset-block: 0;
  border-left: 1px solid var(--timeline-color);
}
/* 连线在节点旁留空，让圆环内外直接透出当前行的底色。 */
.rss-year .rss-year-heading::after { top: calc(50% + .42rem); transition: opacity .2s; }
.rss-year .rss-entry::after {
  --gap: .27rem;
  mask: linear-gradient(black calc(50% - var(--gap)), transparent 0 calc(50% + var(--gap)), black 0);
}
.rss-year .rss-entry:is(:hover, :focus-visible)::after { --gap: .62rem; }
.rss-year .rss-entry:last-child::after { bottom: calc(50% + var(--gap)); mask: none; }
.rss-year .rss-year-heading::before {
  width: .51rem;
  height: .51rem;
  background: transparent;
  border: .1rem solid var(--accent);
}
.rss-year-heading {
  width: 100%;
  cursor: pointer;
  text-align: left;
  font: inherit;
  line-height: 1.3rem;
  color: var(--muted);
}
.rss-year-number { font-size: .74rem; font-weight: 500; letter-spacing: .06em; }
.rss-count { display: flex; align-items: center; gap: .32rem; font-size: .68rem; }
/* 圆环和箭头共用字面中心，旋转不改变箭头的垂直位置。 */
.rss-year-heading::before, .rss-count::after { translate: 0 -.5px; }
.rss-count::after {
  content: "";
  width: .7rem;
  height: .7rem;
  background-color: currentColor;
  mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Cpath d='M3.5 5.75 8 10.25l4.5-4.5' fill='none' stroke='black' stroke-width='1.75' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E") center / contain no-repeat;
  transition: transform .2s ease;
}
.rss-year-heading[aria-expanded="false"] .rss-count::after { transform: rotate(-90deg); }
.rss-year-heading[aria-expanded="false"]::after { opacity: 0; }
.rss-year-panel {
  display: grid;
  grid-template-rows: 1fr;
  transition: grid-template-rows .26s ease, opacity .2s;
}
.rss-year-panel[inert] { grid-template-rows: 0fr; opacity: 0; }
.rss-year-rows { overflow: hidden; }
#rss .rss-year .rss-entry:focus-visible { outline-offset: -2px; }
.rss-month-day { font-size: .69rem; color: var(--muted); white-space: nowrap; }
.rss-year .rss-title {
  font-size: .82rem;
  font-weight: 400;
  text-wrap: balance;
  transition: transform .2s, color .18s;
}
.rss-year .rss-tags { justify-content: flex-end; padding-left: .65rem; }
.rss-year :is(.rss-year-heading, .rss-entry):is(:hover, :focus-visible) {
  background-color: color-mix(in srgb, var(--accent) 7%, transparent);
}
.rss-year-heading:is(:hover, :focus-visible) { color: var(--accent); }
.rss-year .rss-entry:is(:hover, :focus-visible)::before {
  height: .96rem;
}
.rss-year .rss-entry:is(:hover, :focus-visible) .rss-title { transform: translateX(.2rem); }

@container (max-width: 26rem) {
  .rss-year { --axis-width: 1.9rem; }
  #rss .rss-year :is(.rss-year-heading, .rss-entry) {
    grid-template-columns: var(--date-width) var(--axis-width) minmax(0, 1fr);
  }
  .rss-year .rss-entry::before, .rss-month-day { grid-row: 1 / 3; }
  .rss-year .rss-tags { grid-column: 3; justify-content: flex-start; padding: .1rem 0 0; }
}

#rss-items[data-view="grid"] {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
  gap: .85rem;
  padding-block: .25rem;
}

#rss [data-view="grid"] .rss-entry {
  flex-flow: column nowrap;
  align-items: stretch;
  gap: .52rem;
  padding: .95rem 1rem .72rem;
  border: 1px solid var(--line);
  border-radius: 12px;
  background: var(--md-default-bg-color);
  box-shadow: 0 1px 2px rgb(0 0 0 / 4%);
  transition: border-color .25s ease, box-shadow .25s ease, transform .25s ease;
}
[data-view="grid"] .rss-title {
  margin: 0;
  font-size: .86rem;
  line-height: 1.55;
  transition: color .2s;
}
[data-view="grid"] .rss-summary {
  flex-basis: auto;
  -webkit-line-clamp: 3;
  font-size: .72rem;
  line-height: 1.75;
}
.rss-card-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: .5rem;
  margin-top: auto;
  padding-top: .6rem;
  border-top: 1px solid var(--line);
}
.rss-card-meta .rss-tags { gap: .18rem .42rem; color: var(--accent); font-size: .63rem; }
.rss-age {
  display: flex;
  align-items: center;
  gap: .24rem;
  white-space: nowrap;
  font-size: .63rem;
  color: var(--muted);
}
.rss-age::before {
  content: "";
  width: .66rem;
  height: .66rem;
  background-color: currentColor;
  mask: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='black' stroke-width='2' stroke-linecap='round'%3E%3Ccircle cx='12' cy='12' r='9'/%3E%3Cpath d='M12 7v5l3 2'/%3E%3C/svg%3E") center / contain no-repeat;
}
#rss [data-view="grid"] .rss-entry:is(:hover, :focus-visible) {
  transform: translateY(-2px);
  border-color: var(--md-primary-fg-color);
  box-shadow: 0 6px 20px -6px rgb(0 0 0 / 15%);
}
[data-md-color-scheme="slate"] #rss [data-view="grid"] .rss-entry:is(:hover, :focus-visible) {
  border-color: var(--md-primary-fg-color--dark);
}

@media (prefers-reduced-motion: reduce) {
  #rss #rss-items *, #rss #rss-items *::before, #rss #rss-items *::after { transition: none; }
  #rss #rss-items .rss-entry, #rss #rss-items .rss-title { transform: none; }
}
.rss-footer { justify-content: center; gap: .8rem; margin-top: 1.4rem; }
/* 首次读取时保留正文空间，切换时提示不参与列表布局。 */
.rss-content:has(#rss-items:empty) { min-height: calc(100svh - 4rem); }
.rss-feedback {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: .4rem;
  padding: .45rem .7rem;
}
#rss .rss-feedback button { color: var(--md-accent-fg-color); white-space: nowrap; }
.rss-content:has(.rss-entry) .rss-feedback {
  position: fixed;
  z-index: 4;
  bottom: 1.5rem;
  left: 50%;
  transform: translateX(-50%);
  width: max-content;
  max-width: 94vw;
  background: var(--md-default-bg-color);
  border: 1px solid var(--line);
  border-radius: .4rem;
  box-shadow: var(--md-shadow-z1);
}

@media screen and (max-width: 768px) {
  #rss { padding: 0; }
  #rss-reader { display: block; }
  #rss .rss-sidebar {
    position: static;
    max-height: none;
    overflow: visible;
    display: grid;
    grid-template-columns: 1fr auto;
    align-items: center;
    margin-bottom: .9rem;
  }
  #rss .rss-toggle {
    display: flex;
    justify-self: start;
    border-radius: .4rem;
    font-size: .82rem;
    color: var(--md-default-fg-color);
    font-weight: 600;
  }
  #rss .rss-toggle span {
    max-width: 47vw;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  #rss-controls { grid-column: 1 / -1; }
  .rss-toggle[aria-expanded="false"] + #rss-controls { display: none; }
  #rss .md-post__authors { margin: .8rem 0 1.2rem; }
  #rss .rss-subscribe { grid-area: 1 / 2; width: auto; margin: 0; }
  #rss .md-post__meta + .md-post__meta { padding-top: .75rem; margin-top: .75rem; }
  #rss .md-nav__list { display: flex; flex-flow: row wrap; gap: .2rem; }
  #rss .md-nav__link { padding-inline: .4rem; min-height: 1.8rem; }
  #rss-tag-list button { min-height: 1.7rem; }
  #rss-tag-list:empty { --rows: 3; --row-height: 1.7rem; }
  @container (width < 16rem) {
    #rss-tag-list:empty { --rows: 4; }
  }
  @container (width >= 21.5rem) {
    #rss-tag-list:empty { --rows: 2; }
  }
  @supports (position-anchor: --subscribe) {
    .rss-links { inset: calc(anchor(bottom) + .3rem) anchor(right) auto auto; }
  }
  .rss-day + .rss-day { margin-top: .75rem; }
  #rss .rss-entry { padding: .62rem 0; gap: .25rem .6rem; }
  #rss .rss-title { font-size: .83rem; }
}
</style>

<div id="rss">
  <h1 class="md-visually-hidden">RSS 订阅</h1>
  <section id="rss-reader" aria-label="站点动态">
    <aside class="rss-sidebar md-sidebar md-sidebar--post md-nav" aria-label="信息流选项">
      <button class="rss-toggle" aria-expanded="false" aria-controls="rss-controls">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 7h3m6 0h9M3 17h9m6 0h3"/><circle cx="9" cy="7" r="3"/><circle cx="15" cy="17" r="3"/></svg>
        <span>最近更新</span>
      </button>
      <div id="rss-controls">
        <div class="md-post__authors md-typeset">
          <a class="md-profile md-post__profile rss-profile" href="https://github.com/weigo6" aria-label="访问 luwei 的 GitHub 主页">
            <span class="md-author md-author--long">
              <img class="off-glb" src="../images/aqua-stars.png" alt="" loading="lazy">
            </span>
            <span class="md-profile__description"><strong>luwei</strong><br>Lover of life</span>
          </a>
        </div>
        <div class="md-post__meta">
          <div class="md-post__title" id="rss-source-title">信息流</div>
          <div class="md-nav__list" role="group" aria-labelledby="rss-source-title">
            <button class="md-nav__link" aria-pressed="true" data-feed="updated">
              <svg class="lucide" viewBox="0 0 24 24" aria-hidden="true"><path id="rss-icon-updated" d="M3 5v5h5M3 10a9 9 0 1 1 1 7M12 7v5l3 2"/></svg>最近更新
            </button>
            <button class="md-nav__link" aria-pressed="false" data-feed="created">
              <svg class="lucide" viewBox="0 0 24 24" aria-hidden="true"><path id="rss-icon-created" d="M14 3H6a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9l-6-6Zm0 0v6h6M9 14h6m-3-3v6"/></svg>最新发布
            </button>
          </div>
        </div>
        <div class="md-post__meta" id="rss-tag-filter">
          <div class="rss-tag-heading">
            <span class="md-post__title" id="rss-tag-title">标签</span>
            <button id="rss-tag-more" aria-expanded="false" aria-controls="rss-tag-list">展开全部</button>
          </div>
          <div id="rss-tag-list" class="md-sidebar__scrollwrap" role="group" aria-labelledby="rss-tag-title"></div>
        </div>
        <div class="md-post__meta">
          <div class="md-post__title" id="rss-view-title">显示方式</div>
          <div class="md-nav__list rss-views" role="group" aria-labelledby="rss-view-title">
            <button class="md-nav__link" aria-pressed="true" data-view="summary">
              <svg class="lucide" viewBox="0 0 24 24" aria-hidden="true"><path d="M4 4h16M4 9h10M4 15h16M4 20h10"/></svg>摘要
            </button>
            <button class="md-nav__link" aria-pressed="false" data-view="list">
              <svg class="lucide" viewBox="0 0 24 24" aria-hidden="true"><path d="M8 5h13M8 12h13M8 19h13M3 5h.5M3 12h.5M3 19h.5"/></svg>列表
            </button>
            <button class="md-nav__link" aria-pressed="false" data-view="grid">
              <svg class="lucide" viewBox="0 0 24 24" aria-hidden="true"><rect x="3" y="3" width="7" height="7" rx="1"/><rect x="14" y="3" width="7" height="7" rx="1"/><rect x="3" y="14" width="7" height="7" rx="1"/><rect x="14" y="14" width="7" height="7" rx="1"/></svg>网格
            </button>
          </div>
        </div>
      </div>
      <button class="md-nav__link rss-subscribe" popovertarget="rss-subscriptions">
        <svg class="lucide" viewBox="0 0 24 24" aria-hidden="true">
          <circle cx="5" cy="19" r="1.3" fill="currentColor"/>
          <path d="M4 11a9 9 0 0 1 9 9M4 4a16 16 0 0 1 16 16"/>
        </svg>
        订阅 RSS
      </button>
    </aside>
    <div id="rss-subscriptions" class="rss-links" popover>
      <div>
        <a id="rss-updated" href="../feed_rss_updated.xml" aria-label="全部更新，订阅新文章和后续修订">
          <svg viewBox="0 0 24 24" aria-hidden="true"><use href="#rss-icon-updated"/></svg>全部更新
        </a>
        <button hidden aria-label="复制全部更新订阅链接">
          <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="8" y="8" width="13" height="13" rx="2"/><path d="M15 5V4a1 1 0 0 0-1-1H5a2 2 0 0 0-2 2v9a1 1 0 0 0 1 1h1"/></svg>
        </button>
      </div>
      <div>
        <a id="rss-created" href="../feed_rss_created.xml" aria-label="仅新文章，订阅新发布的文章">
          <svg viewBox="0 0 24 24" aria-hidden="true"><use href="#rss-icon-created"/></svg>仅新文章
        </a>
        <button hidden aria-label="复制新文章订阅链接">
          <svg viewBox="0 0 24 24" aria-hidden="true"><rect x="8" y="8" width="13" height="13" rx="2"/><path d="M15 5V4a1 1 0 0 0-1-1H5a2 2 0 0 0-2 2v9a1 1 0 0 0 1 1h1"/></svg>
        </button>
      </div>
      <span class="rss-notice md-visually-hidden" role="status"></span>
    </div>
    <div class="rss-content">
      <noscript>请启用 JavaScript 浏览站点动态，或点击「订阅」获取 RSS 链接。</noscript>
      <div class="rss-feedback" hidden>
        <span role="status"></span>
        <button hidden>重新加载</button>
        <button hidden aria-label="关闭提示">×</button>
      </div>
      <div id="rss-items" data-view="summary"></div>
      <div class="rss-footer">
        <span role="status"></span>
        <button hidden>加载更多</button>
      </div>
    </div>
  </section>
</div>

<script type="module">
(() => {
  const reader = document.querySelector("#rss-reader")
  const sidebar = reader.querySelector(".rss-sidebar")
  const items = reader.querySelector("#rss-items")
  const tagFilter = reader.querySelector("#rss-tag-filter")
  const tagList = reader.querySelector("#rss-tag-list")
  const tagMore = reader.querySelector("#rss-tag-more")
  const toggle = reader.querySelector(".rss-toggle")
  const currentFeed = () => reader.querySelector('[data-feed][aria-pressed="true"]')
  const status = reader.querySelector('.rss-footer [role="status"]')
  const more = reader.querySelector(".rss-footer button")
  const feedback = reader.querySelector(".rss-feedback")
  const message = feedback.querySelector('[role="status"]')
  const [retry, dismiss] = feedback.querySelectorAll("button")
  dismiss.onclick = clearFeedback
  const notice = document.querySelector(".rss-notice")
  const root = new URL(".", document.querySelector(".rss-links a").href)
  const canonical = document.querySelector('link[rel="canonical"]')?.href || location.href
  const fallbackTags = {
    "college-study": "课程学习",
    "tech-dev": "技术开发",
    sci: "学科小记",
    blog: "博客",
    basic: "站务"
  }
  // 按站点时区取得 YYYY-MM-DD，兼作分组键和 <time> 的日期值。
  const dateFormat = new Intl.DateTimeFormat("sv-SE", { timeZone: "Asia/Shanghai" })
  const pageSize = 12
  const tagLimit = 8
  const collapsedYears = new Set()
  const feeds = new Map()
  let displayedFeed
  let selectedTag = ""
  let limit = pageSize
  let entries = []
  let request

  // 复用 Zensical 的视口事件。吸顶前，导航栏和正文上边距也占用可视高度。
  const twoColumns = matchMedia("(min-width: 769px)")
  function syncSidebarHeight() {
    if (!twoColumns.matches) return
    const top = Math.max(0, reader.getBoundingClientRect().top) + "px"
    if (sidebar.style.getPropertyValue("--rss-reader-top") === top) return

    // 从正文滚回页首时，已滚到底的侧栏仍保持「订阅 RSS」可见。
    const atEnd = sidebar.scrollTop > 0 &&
      sidebar.scrollHeight - sidebar.clientHeight - sidebar.scrollTop <= 1
    sidebar.style.setProperty("--rss-reader-top", top)
    if (atEnd) sidebar.scrollTop = sidebar.scrollHeight
  }
  if (window.viewport$) window.viewport$.subscribe(syncSidebarHeight)
  else {
    syncSidebarHeight()
    window.addEventListener("scroll", syncSidebarHeight, { passive: true })
    window.addEventListener("resize", syncSidebarHeight)
  }

  // 本地预览也复制正式站点的订阅地址。
  document.querySelectorAll(".rss-links button").forEach(button => {
    let noticeTimer
    const link = button.previousElementSibling
    const url = new URL(link.getAttribute("href"), canonical)
    button.hidden = false
    button.onclick = async () => {
      try {
        await navigator.clipboard.writeText(url.href)
        button.dataset.copied = ""
        const message = `已复制「${link.textContent.trim()}」订阅链接`
        notice.textContent = message
        clearTimeout(noticeTimer)
        noticeTimer = setTimeout(() => {
          delete button.dataset.copied
          if (notice.textContent === message) notice.textContent = ""
        }, 2000)
      } catch {
        window.prompt("请手动复制订阅链接", url.href)
      }
    }
  })

  // RSS 描述可能是纯文本，也可能是带标题和公式的 HTML。只提取正文文本。
  function excerpt(description) {
    const template = document.createElement("template")
    template.innerHTML = description
    const content = template.content
    content.querySelectorAll("h1,h2,h3,h4,h5,h6,script,style,pre,.arithmatex").forEach(node => node.remove())
    return content.textContent.replace(/\s+/g, " ").trim()
  }

  function parseFeed(feed, source) {
    const base = new URL(feed.home_page_url)
    const dateKey = source === "updated" ? "date_modified" : "date_published"
    const result = []
    for (const item of feed.items) {
      const time = Date.parse(item[dateKey])
      if (!item.title || !Number.isFinite(time) || !item.url) continue
      const url = new URL(item.url, base)
      if (url.origin !== base.origin || !url.pathname.startsWith(base.pathname)) continue
      const path = url.pathname.slice(base.pathname.length)
      const href = new URL("./" + path, root)
      const tags = Array.isArray(item.tags)
        ? item.tags.filter(tag => typeof tag === "string").map(tag => tag.trim()).filter(Boolean)
        : []
      // 仅在没有有效标签时，从文章路径取得一个可筛选的备用标签。
      if (!tags.length) tags.push(fallbackTags[path.split("/")[0]] || "其他")
      result.push({ title: item.title, time, day: dateFormat.format(time), href, tags: [...new Set(tags)], summary: excerpt(item.content_html || "") })
    }
    return result.sort((a, b) => b.time - a.time)
  }

  function element(tag, className, text = "") {
    const node = document.createElement(tag)
    node.className = className
    node.textContent = text
    return node
  }

  // 数量按当前信息流的全部文章统计，不受分页和已选标签影响。
  function updateTags() {
    const counts = new Map()
    for (const entry of entries) {
      for (const tag of entry.tags) counts.set(tag, (counts.get(tag) || 0) + 1)
    }
    if (!counts.has(selectedTag)) selectedTag = ""
    const sorted = [...counts].sort(([a, x], [b, y]) => y - x || a.localeCompare(b, "zh-CN"))
    tagList.replaceChildren()
    for (const [tag, count] of sorted) {
      const button = element("button", "rss-tag-option", tag)
      button.value = tag
      button.append(element("span", "", `(${count})`))
      button.onclick = () => {
        selectedTag = selectedTag === tag ? "" : tag
        collapsedYears.clear()
        updateTagState()
        showStart()
        limit = pageSize
        render()
      }
      tagList.append(button)
    }
    tagFilter.hidden = !counts.size
    tagMore.hidden = counts.size <= tagLimit
    updateTagState()
  }

  function updateTagState() {
    const expanded = tagMore.getAttribute("aria-expanded") === "true"
    tagMore.textContent = expanded ? "收起" : `展开全部 (${tagList.childElementCount})`
    Array.from(tagList.children).forEach((button, index) => {
      const active = button.value === selectedTag
      button.setAttribute("aria-pressed", String(active))
      button.hidden = !expanded && index >= tagLimit && !active
    })
  }

  tagMore.onclick = () => {
    tagMore.setAttribute("aria-expanded", String(tagMore.getAttribute("aria-expanded") !== "true"))
    updateTagState()
    tagList.scrollTop = 0
  }

  function updateToggle() {
    const label = currentFeed().textContent.trim()
    toggle.querySelector("span").textContent = selectedTag ? label + " · " + selectedTag : label
  }

  // 以站点的日历日期计算整月，月底发布的文章在次月末也算满一个月。
  function relativeDate(day, today) {
    const [year, month, date] = day.split("-").map(Number)
    const [y, m, d] = today.split("-").map(Number)
    const lastDay = new Date(Date.UTC(y, m, 0)).getUTCDate()
    const months = (y - year) * 12 + m - month - Number(d < Math.min(date, lastDay))
    if (months > 0) return `${months} 个月前`
    const days = (Date.parse(today) - Date.parse(day)) / 86400000
    return days > 0 ? `${days} 天前` : "今天"
  }

  function renderEntry(entry, view, today) {
    const article = element("a", "rss-entry")
    article.href = entry.href
    const labels = element("span", "rss-tags")
    for (const tag of entry.tags) labels.append(element("span", "rss-tag", tag))
    if (view === "list") {
      const date = element("time", "rss-month-day", entry.day.slice(5))
      date.dateTime = entry.day
      article.append(date, element("span", "rss-title", entry.title), labels)
    } else {
      article.append(element("strong", "rss-title", entry.title))
      if (view === "summary") article.append(labels)
      if (entry.summary) article.append(element("span", "rss-summary", entry.summary))
      if (view === "grid") {
        const meta = element("span", "rss-card-meta")
        const age = element("time", "rss-age", relativeDate(entry.day, today))
        age.dateTime = age.title = entry.day
        meta.append(labels, age)
        article.append(meta)
      }
    }
    return article
  }

  function renderYear(year, count, updateFooter) {
    const section = element("div", "rss-year")
    const heading = element("button", "rss-year-heading")
    heading.append(element("span", "rss-year-number", year), element("span", "rss-count", `${count} 篇文章`))
    const panel = element("div", "rss-year-panel")
    panel.id = `rss-year-${year}`
    heading.setAttribute("aria-controls", panel.id)
    function setExpanded(expanded) {
      heading.setAttribute("aria-expanded", String(expanded))
      panel.inert = !expanded
    }
    setExpanded(!collapsedYears.has(year))
    heading.onclick = () => {
      if (collapsedYears.has(year)) collapsedYears.delete(year)
      else collapsedYears.add(year)
      setExpanded(!collapsedYears.has(year))
      updateFooter()
    }
    const rows = element("div", "rss-year-rows")
    panel.append(rows)
    section.append(heading, panel)
    return { section, rows }
  }

  function render() {
    updateToggle()
    const matches = selectedTag ? entries.filter(entry => entry.tags.includes(selectedTag)) : entries
    const view = items.dataset.view
    const today = dateFormat.format(Date.now())
    const yearCounts = new Map()
    if (view === "list") {
      for (const { day } of matches) {
        const year = day.slice(0, 4)
        yearCounts.set(year, (yearCounts.get(year) || 0) + 1)
      }
    }
    // 翻页从未折叠的年份开始，避免整页新文章都藏在收起的分组中。
    function nextPageStart() {
      let start = limit
      while (view === "list" && start < matches.length && collapsedYears.has(matches[start].day.slice(0, 4))) start++
      return start
    }
    function updateFooter() {
      const folded = view === "list" && collapsedYears.size > 0
      const loaded = Math.min(limit, matches.length)
      status.textContent = matches.length ? `${folded ? "已加载" : "已显示"} ${loaded} / ${matches.length} 篇` : "暂无文章"
      more.hidden = nextPageStart() >= matches.length
    }
    const fragment = document.createDocumentFragment()
    let group = fragment
    let previousKey
    for (const entry of matches.slice(0, limit)) {
      const { day } = entry
      if (view === "summary" && day !== previousKey) {
        previousKey = day
        group = element("div", "rss-day")
        const date = element("time", "rss-date", day)
        date.dateTime = day
        group.append(date)
        fragment.append(group)
      } else if (view === "list" && day.slice(0, 4) !== previousKey) {
        const year = day.slice(0, 4)
        previousKey = year
        const { section, rows } = renderYear(year, yearCounts.get(year), updateFooter)
        group = rows
        fragment.append(section)
      }
      group.append(renderEntry(entry, view, today))
    }
    items.replaceChildren(fragment)
    updateFooter()
    more.onclick = () => {
      limit = nextPageStart() + pageSize
      render()
    }
  }

  async function fetchFeed(source, signal) {
    const response = await fetch(new URL(`feed_json_${source}.json`, root), { signal })
    if (!response.ok) throw new Error(response.status)
    return parseFeed(await response.json(), source)
  }

  // 同一页内复用解析结果。点击正在预取的信息流时，直接等待同一个请求。
  function getFeed(source) {
    if (feeds.has(source)) return feeds.get(source)
    const controller = new AbortController()
    const feed = { source, controller, promise: fetchFeed(source, controller.signal) }
    feeds.set(source, feed)
    feed.promise.catch(() => {
      if (feeds.get(source) === feed) feeds.delete(source)
    })
    return feed
  }

  function select(button) {
    if (button.getAttribute("aria-pressed") === "true") return
    button.parentElement.querySelector('[aria-pressed="true"]').setAttribute("aria-pressed", "false")
    button.setAttribute("aria-pressed", "true")
  }

  function clearFeedback() {
    message.textContent = ""
    retry.hidden = true
    dismiss.hidden = true
    feedback.hidden = true
  }

  async function load(button) {
    if (request) {
      request.controller.abort()
      feeds.delete(request.source)
      request = null
    }
    clearFeedback()
    select(button)
    updateToggle()
    items.setAttribute("aria-busy", String(button !== displayedFeed))
    if (button === displayedFeed) return

    const feed = getFeed(button.dataset.feed)
    request = feed
    const timer = setTimeout(() => {
      if (request !== feed) return
      feedback.hidden = false
      message.textContent = "正在读取 RSS…"
    }, 200)
    let result
    try {
      result = await feed.promise
      if (request !== feed) return
    } catch {
      if (request !== feed) return
      if (displayedFeed) {
        select(displayedFeed)
        updateToggle()
      }
      feedback.hidden = false
      message.textContent = `暂时无法读取「${button.textContent.trim()}」。`
      retry.hidden = false
      dismiss.hidden = !displayedFeed
      retry.onclick = () => load(button)
      return
    } finally {
      clearTimeout(timer)
      if (request === feed) {
        request = null
        items.setAttribute("aria-busy", "false")
      }
    }

    // 数据就绪后再一起提交列表、标签和分页，等待期间旧内容仍可阅读。
    if (displayedFeed) showStart()
    displayedFeed = button
    entries = result
    collapsedYears.clear()
    limit = pageSize
    clearFeedback()
    updateTags()
    render()
  }

  toggle.onclick = () => {
    toggle.setAttribute("aria-expanded", String(toggle.getAttribute("aria-expanded") !== "true"))
  }

  // 侧栏在滚动时仍然可用，切换信息流或筛选后从第一篇开始阅读。
  function showStart() {
    if (reader.getBoundingClientRect().top < 0) window.scrollTo(0, 0)
  }

  reader.querySelectorAll("button[data-feed], button[data-view]").forEach(button => {
    button.onclick = () => {
      if (button.getAttribute("aria-pressed") === "true") return
      if (button.dataset.view) {
        select(button)
        items.dataset.view = button.dataset.view
        if (displayedFeed) render()
      } else {
        load(button)
      }
    }
  })
  load(currentFeed()).then(() => {
    if (!displayedFeed || !window.requestIdleCallback || navigator.connection?.saveData) return
    window.requestIdleCallback(() => {
      if (request || feeds.size > 1) return
      const other = reader.querySelector('[data-feed][aria-pressed="false"]')
      getFeed(other.dataset.feed)
    })
  })
})()
</script>
