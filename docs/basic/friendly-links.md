---
title: 友链
icon: material/hand-heart
tags:
  - 友链
  - 网站导航
hide:
  - feedback
  - tags
comments: true
---

<style>
  /* 卡片网格容器：与首页卡片网格保持相同间距 */
  .friend-links-block-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr));
    gap: 10px;
    margin: 1.25em 0 0;
    width: 100%;
    box-sizing: border-box;
  }

  /* 卡片主体 */
  .friend-card-block {
    display: flex;
    align-items: center;
    min-width: 0;
    padding: 16px;
    border: 1px solid var(--md-default-fg-color--lightest);
    border-radius: 12px;
    background-color: var(--md-default-bg-color);
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04);
    text-decoration: none !important;
    transition: transform 0.4s ease-out, border-color 0.25s ease, box-shadow 0.25s ease;
  }

  .friend-card-block:hover {
    transform: translateY(-2px) scale(1.01);
    border-color: var(--md-primary-fg-color);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  }

  /* 暗色模式适配 */
  [data-md-color-scheme="slate"] .friend-card-block:hover {
    border-color: var(--md-primary-fg-color--dark);
  }

  /* 头像 */
  .friend-card-block .ava {
    width: 64px;
    height: 64px;
    border-radius: 50%;
    margin-right: 16px;
    object-fit: cover;
    flex-shrink: 0;
    background-color: var(--md-default-fg-color--lighter);
    box-shadow: 0 2px 6px rgba(0,0,0,0.1);
    transition: transform 0.4s ease;
  }

  .friend-card-block:hover .ava {
    transform: rotate(8deg) scale(1.1);
  }

  /* 文本区域 */
  .block-content {
    display: flex;
    flex-direction: column;
    justify-content: center;
    min-width: 0;
    flex: 1;
  }

  /* 标题 */
  .block-content .title {
    font-size: 16px;
    font-weight: 600;
    color: var(--md-primary-fg-color);
    margin-bottom: 6px;
    line-height: 1.3;
    word-wrap: break-word;
    transition: color 0.2s;
  }

  .friend-card-block:hover .title {
    color: var(--md-accent-fg-color);
    text-decoration: underline;
  }

  /* 描述：限制两行 */
  .block-content .desc {
    font-size: 14px;
    color: var(--md-default-fg-color--light);
    line-height: 1.6;
    margin: 0;
    overflow: hidden;
    text-overflow: ellipsis;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
  }

  /* 中小屏：保留自动分列，仅适度收紧卡片留白 */
  @media screen and (max-width: 768px) {
    .friend-links-block-grid {
      gap: 0.6rem;
      margin-top: 1em;
    }

    .friend-card-block {
      padding: 14px 16px;
      border-radius: 8px;
    }

    .friend-card-block .ava {
      width: 56px;
      height: 56px;
      margin-right: 14px;
    }

    .block-content .title {
      margin-bottom: 4px;
    }

    .block-content .desc {
      line-height: 1.5;
    }
  }

  /* 小屏手机：进一步压缩间距，避免视觉过空 */
  @media screen and (max-width: 480px) {
    .friend-card-block {
      padding: 13px 14px;
    }

    .friend-card-block .ava {
      width: 52px;
      height: 52px;
      margin-right: 12px;
    }
  }
</style>

# 友情链接

## 朋友们

- [x] [查看如何加入友链](../basic/friendly-links-guide)
- [x] **定期** 回访，来踩一脚。

<!-- 友链头像用于跳转外站，使用 off-glb 排除灯箱处理，避免在卡片链接内嵌套链接。 -->
<div class="friend-links-block-grid">

  <a class="friend-card-block" href="https://wcowin.work/" target="_blank" rel="noopener">
    <img class="ava off-glb" src="https://s1.imagehub.cc/images/2025/12/06/28380affd86b014a6dcaf082fcc97064.png" loading="lazy" alt="Wcowin头像" />
    <div class="block-content">
      <div class="title">Wcowin's Blog</div>
      <div class="desc">循此苦旅，以达星辰</div>
    </div>
  </a>

  <a class="friend-card-block" href="https://hongjun.vip/" target="_blank" rel="noopener">
    <img class="ava off-glb" src="https://hongjun.vip/assets/avatar.png" loading="lazy" alt="极简主义" />
    <div class="block-content">
      <div class="title">极简主义</div>
      <div class="desc">文档即产品</div>
    </div>
  </a>

  <a class="friend-card-block" href="https://blog.mxdyeah.com" target="_blank" rel="noopener">
    <img class="ava off-glb" src="https://res.mxdyeah.com/favicon.webp" loading="lazy" alt="mxd's Blog" />
    <div class="block-content">
      <div class="title">mxd's Blog</div>
      <div class="desc">以技术为翼，以生活为魂。Empowered by technology, inspired by life.</div>
    </div>
  </a>

  <a class="friend-card-block" href="https://blog.alexma.top" target="_blank" rel="noopener">
    <img class="ava off-glb" src="https://imgproxy.alexma.top/XXKGpBkD10-GDrWn5b8asJspKs16xZz2AUxQE9VY4pI/rs:fit:512:512/f:webp/q:80/plain/s3://blog-pics/avatar.webp" loading="lazy" alt="AlexMa's Blog" />
    <div class="block-content">
      <div class="title">AlexMa's Blog</div>
      <div class="desc">Create things with love.</div>
    </div>
  </a>

  <a class="friend-card-block" href="https://www.b23.kim" target="_blank" rel="noopener">
    <img class="ava off-glb" src="https://cdn.009420.xyz/b23kim.jpg" loading="lazy" alt="b23.kim" />
    <div class="block-content">
      <div class="title">b23.kim</div>
      <div class="desc">记住「 黑客是客，博客也是客 」by 请输入内容404</div>
    </div>
  </a>

  <a class="friend-card-block" href="https://blog.imikufans.com" target="_blank" rel="noopener">
    <img class="ava off-glb" src="https://blog.imikufans.com/api/v3/objects/avatar/t8jpf1qw2ospuub7o8.png" loading="lazy" alt="Syskuku's Blog" />
    <div class="block-content">
      <div class="title">春雪(Syskuku's Blog)</div>
      <div class="desc">雪落有声，思绪成文。</div>
    </div>
  </a>

  <a class="friend-card-block" href="https://blog.sfkm.me" target="_blank" rel="noopener">
    <img class="ava off-glb" src="https://blog.sfkm.me/avatar.png" loading="lazy" alt="Snowykami 的空间站" />
    <div class="block-content">
      <div class="title">Snowykami 的空间站</div>
      <div class="desc">写东西和记录的地方</div>
    </div>
  </a>

  <a class="friend-card-block" href="http://rainzt.cn" target="_blank" rel="noopener">
    <img class="ava off-glb" src="https://rainzt.cn/zzty.png" loading="lazy" alt="朝朝听雨" />
    <div class="block-content">
      <div class="title">朝朝听雨</div>
      <div class="desc">物物而不物于物，念念而不念于念</div>
    </div>
  </a>

  <a class="friend-card-block" href="https://liwanr.com" target="_blank" rel="noopener">
    <img class="ava off-glb" src="https://liwanr.com/assets/avatar.webp" loading="lazy" alt="liWanr" />
    <div class="block-content">
      <div class="title">liWanr</div>
      <div class="desc">Every nobody is Somebody.</div>
    </div>
  </a>

  <a class="friend-card-block" href="https://shenwy.com" target="_blank" rel="noopener">
    <img class="ava off-glb" src="https://shenwy.com/assets/logo.png" loading="lazy" alt="维燕的数字花园" />
    <div class="block-content">
      <div class="title">维燕的数字花园</div>
      <div class="desc">BioIT 爱好者，沉淀生活，记录点滴。</div>
    </div>
  </a>

</div>
