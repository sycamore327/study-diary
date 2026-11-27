# 我的学习日记

个人学习记录，纯静态网页，发布在 GitHub Pages：
https://sycamore327.github.io/study-diary/

## 怎么加一条新记录

打开 `index.html`，找到最下面的 `const entries = [`，在数组开头加一个对象：

```js
{
  date: "2026-11-28",          // 日期，YYYY-MM-DD
  title: "今天学了什么",        // 标题
  tags: ["Linux"],             // 标签，可写多个
  summary: "一句话总结。",      // 卡片顶部的摘要
  body: `
    <h3>小节标题</h3>
    <p>正文。</p>
    <pre><code>命令写在这里</code></pre>
  `
}
```

保存后刷新网页就能看到，按日期自动排序（新的在上面）。

## 发布

仓库已开启 GitHub Pages（main 分支根目录），推上去等一两分钟就会自动更新。
