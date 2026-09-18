# 公众号排版组件库 —— 增长蓝橙（单色蓝版）

> 为「增长研习社」（主笔：李云龙）定制。**全文只有一个主题色：蓝**，
> 靠深浅两级顶替原来蓝橙分工的角色，不引入任何第二色相。
> 主题名沿用「增长蓝橙」（历史命名，不再准确反映配色，见文末说明），
> 内部文件名和仓库路径均不变，避免破坏既有引用。
> 适用：增长方法论、案例复盘、商业观点、数据驱动的深度分析。

**本主题的四条硬规则**（与其它主题不同，装配时别照搬通用流程）：

1. **不做「本文看点」导读卡**。头图 → 引言卡 → 直接进正文。
   不要在正文前插三列目录卡，也不要用任何其它形式的看点罗列。
2. **章节标题不配英文标签**。只有中文标题（可带编号），
   不要 THE PRICE / FIVE VALUES 这类英文小字。
3. **不做文首署名标签**。开头不出现「李云龙主笔」这类色底标签，
   署名只在文末出现一次（组件 14）。
4. **不做正文关键词下划线**。本主题没有「标记层」，正文不加任何下划线标记。
   这一条**显式覆盖 SKILL.md 第 3 条**（那里把「每段 1–3 处关键词下划线」
   定为核心特色、要求逐段落实）——用本主题时不执行那条，
   `theme-index.md` 的「正文下划线 CSS」列对本主题也不适用。

---

## 设计变量速查表

**只有一个主题色：蓝。** 用两级深浅顶替原来「蓝管结构、橙管强调」的分工：

| 变量 | 色值 | 角色 | 用途 |
|------|------|------|------|
| 中蓝（结构） | `#1B4F8A` | 结构层 | 二级标题、一级标题竖条、分割线、标准引用左边框、有序列表编号底、表格表头底 |
| 深蓝（强调 + 标题文字） | `#123A66` | 强调层 | 一级标题文字、重点加粗、金句引用左边框与文字、数据标注、警示条顶边与文字、无序列表圆点 |
| 正文色 | `#3F3F3F` | —— | 正文主文字（深灰，不用纯黑） |
| 次要文字 | `#8C8C8C` | —— | 图注、来源、辅助说明、文末署名 |
| 浅背景 | `#F7F8FA` | —— | 引用块、卡片、表格隔行 |
| 分割线灰 | `#E6E8EB` | —— | 细线、卡片描边、表格边框 |
| 背景 | `#FFFFFF` | —— | 文章主背景 |

**结构层用中蓝、强调层用深蓝**，这条分工是本版的核心：中蓝更亮更"轻"，
天然适合承担框架性的东西（标题竖条、分割线）；深蓝更沉更"重"，适合
承担需要抓住视线的内容（加粗重点、金句、数据）。深浅对比就是唯一的
层级手段，不能再指望第二个色相来区分。

**任何情况下不要引入红、绿、紫、黄、橙**——包括写代码时手滑抄回旧值。
如果发现某处色值不在上表里，就是错的。

**深蓝用量**：全文深蓝加粗控制在 5 处以内，一个章节内不超过 2 处。
没有橙色分流视觉焦点之后，深蓝更容易显得到处都是重点、等于没有重点，
这条上限比双色版更需要盯紧。

---

## 组件 1 全局容器

```html
<section style="max-width:677px;margin:0 auto;background:#FFFFFF;font-family:-apple-system,BlinkMacSystemFont,'PingFang SC','Hiragino Sans GB','Microsoft YaHei',sans-serif;color:#3F3F3F;line-height:1.75;letter-spacing:0.5px;overflow-x:hidden;">
  <!-- 全部内容 -->
</section>
```

## 组件 2 开头引言卡（题记）

头图之后第一个出现的内容块。

```html
<section style="margin:10px 10px 32px;background:#F7F8FA;border-radius:10px;padding:24px 22px 20px;overflow:hidden;">
  <p style="font-size:38px;color:#1B4F8A;font-weight:900;margin:0;line-height:0.6;">
    <span leaf="">“</span>
  </p>
  <p style="font-size:16px;font-weight:700;color:#123A66;margin:12px 0 4px;line-height:1.75;">
    <span leaf="">{题记前半}</span>
    <span style="color:#123A66;font-weight:800;"><span leaf="">{关键词1}</span></span>
    <span leaf="">{题记中段}</span>
    <span style="color:#123A66;font-weight:800;"><span leaf="">{关键词2}</span></span>
    <span leaf="">{题记后半}</span>
  </p>
</section>
```

题记完整照录，不省字。高亮恰好 2 处，用深蓝文字而非色底——底色块在深色模式下容易发脏。

**引言卡之后直接进正文，不插导读卡、不插署名标签。**

## 组件 3 章节分割线（蓝色渐变）

```html
<section style="padding:0 10px;">
  <section style="height:1px;background:linear-gradient(to right,transparent,#E6E8EB,#1B4F8A,#E6E8EB,transparent);margin:0;">
    <span leaf=""><br></span>
  </section>
</section>
```

## 组件 4 一级标题（章节标题，18px + 中蓝竖条，无英文标签）

`##` 映射到这里。18px，文字用**深蓝** `#123A66`，左侧 3px **中蓝**竖条。
标题文字和竖条刻意用不同深浅，这是整套系统里为数不多的"同一处出现两级蓝"
的地方，用来让标题模块本身有一点层次，不然容易和正文的深蓝加粗混在一起。
**不加英文小标签。**

```html
<section style="margin-top:48px;margin-bottom:24px;padding:0 10px;">
  <section style="border-left:3px solid #1B4F8A;padding-left:12px;">
    <h3 style="font-size:18px;font-weight:800;color:#123A66;margin:0;letter-spacing:0.5px;line-height:1.5;">
      <span leaf="">{章节标题}</span>
    </h3>
  </section>
</section>
```

**带编号的变体**（章节 4 个以上、需要序号感时用）：

```html
<section style="margin-top:48px;margin-bottom:24px;padding:0 10px;">
  <section style="border-left:3px solid #1B4F8A;padding-left:12px;">
    <h3 style="font-size:18px;font-weight:800;color:#123A66;margin:0;letter-spacing:0.5px;line-height:1.5;">
      <span style="color:#1B4F8A;"><span leaf="">01 </span></span>
      <span leaf="">{章节标题}</span>
    </h3>
  </section>
</section>
```

同一篇文章里只用一种变体，不混用。
没有第二色相之后，标题区只能靠深浅对比和 `margin-top:48px` 的留白撑住层级感，别压缩。

## 组件 4b 二级标题（小节标题，16px 中蓝加粗）

`###` 映射到这里。

```html
<section style="padding:0 10px;">
  <h4 style="font-size:16px;font-weight:700;color:#1B4F8A;margin:28px 0 14px;letter-spacing:0.5px;line-height:1.6;">
    <span leaf="">{小节标题}</span>
  </h4>
</section>
```

## 组件 5 正文段落

```html
<section style="padding:0 10px;">
  <p style="margin-bottom:20px;font-size:15px;line-height:1.8;text-align:justify;color:#3F3F3F;">
    <span leaf="">{正文}</span>
  </p>
</section>
```

连续多段时，外层 `<section style="padding:0 10px;">` 包住整组，不必每段一个。

## 组件 6 正文高亮样式

### 6a. 深蓝重点加粗（锚点层，全文 ≤ 5 处）

```html
<strong style="color:#123A66;"><span leaf="">{重点句}</span></strong>
```

不加底色。深蓝字本身在白底上已经够沉，加底色会显得笨重，深色模式下也容易糊。

### 6b. 数据标注（深蓝加粗，用于数字与指标）

```html
<span style="color:#123A66;font-weight:800;"><span leaf="">复购率提升 37%</span></span>
```

数字和单位一起包进去，别只标数字不标单位。
数据标注不计入 6a 的 5 处配额，但同一段里别超过 3 个，否则页面像仪表盘。
**和 6a 用的是同一个深蓝**——单色系统里，重点加粗和数据标注不再靠颜色区分，
靠内容类型本身区分（一个是论点句，一个是数字），这是接受的代价，不是疏漏。

### 6c. 中蓝概念标签（核心术语，每篇 2~4 个）

```html
<span style="background:#F7F8FA;color:#1B4F8A;padding:2px 6px;border-radius:3px;font-weight:700;border:1px solid #E6E8EB;"><span leaf="">{核心概念}</span></span>
```

### 6d. 行内代码

```html
<span style="background:#F7F8FA;color:#3F3F3F;padding:1px 5px;border-radius:3px;font-family:Menlo,Consolas,monospace;font-size:14px;border:1px solid #E6E8EB;"><span leaf="">{code}</span></span>
```

## 组件 7 引用块

### 7a. 标准引用（浅底 + 中蓝左条，信息性引用）

```html
<section style="background:#F7F8FA;border-left:3px solid #1B4F8A;border-radius:0 8px 8px 0;padding:16px 20px;margin:0 10px 24px;">
  <p style="font-size:15px;color:#3F3F3F;margin:0;line-height:1.8;text-align:justify;">
    <span leaf="">{引用内容}</span>
  </p>
</section>
```

### 7b. 金句引用（深蓝左条 + 深蓝文字，视觉焦点最强）

以前靠橙色和蓝色的色相对比来区分"金句"和"标准引用"；单色版靠深浅对比，
左边框从中蓝换成深蓝，文字也是深蓝，比 7a 明显更"重"。

```html
<section style="background:#F7F8FA;border-left:3px solid #123A66;border-radius:0 8px 8px 0;padding:18px 22px;margin:0 10px 24px;">
  <p style="font-size:16px;font-weight:700;color:#123A66;margin:0;line-height:1.8;">
    <span leaf="">{核心金句}</span>
  </p>
</section>
```

一篇文章里 7b 不超过 2 处，多了就不是金句了。

### 7c. 居中金句分隔（章节间过渡）

```html
<section style="padding:0 10px;">
  <p style="font-size:15px;margin:0 0 24px;text-align:center;color:#1B4F8A;font-weight:700;letter-spacing:1px;border-top:1px solid #E6E8EB;border-bottom:1px solid #E6E8EB;padding:14px 10px;">
    <span leaf="">{过渡金句}</span>
  </p>
</section>
```

## 组件 8 提示条

以前用蓝顶边表示"结论"、橙顶边表示"警示"，两种语气靠色相区分。
单色版同样靠深浅：结论条保持中蓝（信息性），警示条换成深蓝（更需要引起注意）。

### 8a. 中蓝提示条（重要结论）

```html
<section style="background:#F7F8FA;border:1px solid #E6E8EB;border-top:2px solid #1B4F8A;border-radius:0 0 8px 8px;padding:16px 20px;margin:0 10px 24px;">
  <p style="font-size:13px;color:#1B4F8A;font-weight:800;margin:0 0 8px;letter-spacing:1px;">
    <span leaf="">核心结论</span>
  </p>
  <p style="font-size:15px;color:#3F3F3F;margin:0;line-height:1.8;text-align:justify;">
    <span leaf="">{结论内容}</span>
  </p>
</section>
```

### 8b. 深蓝警示条（风险、踩坑）

```html
<section style="background:#F7F8FA;border:1px solid #E6E8EB;border-top:2px solid #123A66;border-radius:0 0 8px 8px;padding:16px 20px;margin:0 10px 24px;">
  <p style="font-size:13px;color:#123A66;font-weight:800;margin:0 0 8px;letter-spacing:1px;">
    <span leaf="">注意</span>
  </p>
  <p style="font-size:15px;color:#3F3F3F;margin:0;line-height:1.8;text-align:justify;">
    <span leaf="">{风险内容}</span>
  </p>
</section>
```

## 组件 9 列表

### 9a. 有序列表（中蓝方标编号）

```html
<section style="padding:0 10px;margin-bottom:24px;">
  <section style="display:flex;margin-bottom:14px;">
    <span style="display:inline-block;background:#1B4F8A;color:#FFFFFF;font-size:12px;font-weight:800;min-width:20px;height:20px;line-height:20px;text-align:center;border-radius:3px;margin-right:10px;"><span leaf="">1</span></span>
    <span style="flex:1;font-size:15px;color:#3F3F3F;line-height:1.7;"><span leaf="">{条目内容}</span></span>
  </section>
  <section style="display:flex;margin-bottom:14px;">
    <span style="display:inline-block;background:#1B4F8A;color:#FFFFFF;font-size:12px;font-weight:800;min-width:20px;height:20px;line-height:20px;text-align:center;border-radius:3px;margin-right:10px;"><span leaf="">2</span></span>
    <span style="flex:1;font-size:15px;color:#3F3F3F;line-height:1.7;"><span leaf="">{条目内容}</span></span>
  </section>
</section>
```

选项式列表（A / B / C）把编号文字换掉即可，样式不变。

### 9b. 无序要点（深蓝点前缀）

```html
<section style="padding:0 10px;margin-bottom:24px;">
  <section style="display:flex;margin-bottom:12px;">
    <span style="display:inline-block;width:6px;height:6px;background:#123A66;border-radius:50%;margin:9px 10px 0 0;"><span leaf=""><br></span></span>
    <span style="flex:1;font-size:15px;color:#3F3F3F;line-height:1.7;"><span leaf="">{要点内容}</span></span>
  </section>
</section>
```

### 9c. 时间线（增长阶段、案例演进）

```html
<section style="padding:0 10px;margin-bottom:24px;">
  <section style="border-left:2px solid #E6E8EB;padding-left:16px;margin-left:4px;">
    <section style="margin-bottom:18px;">
      <p style="font-size:13px;color:#123A66;font-weight:800;margin:0 0 4px;"><span leaf="">{时间/阶段}</span></p>
      <p style="font-size:15px;color:#3F3F3F;margin:0;line-height:1.7;text-align:justify;"><span leaf="">{事件描述}</span></p>
    </section>
  </section>
</section>
```

## 组件 10 数据卡片与表格

### 10a. 数据卡片（两列）

```html
<section style="padding:0 10px 24px;">
  <section style="display:flex;justify-content:space-between;">
    <section style="flex:1;background:#F7F8FA;border:1px solid #E6E8EB;border-radius:8px;padding:18px 14px;margin-right:10px;text-align:center;">
      <p style="font-size:24px;font-weight:800;color:#123A66;margin:0 0 6px;line-height:1.2;"><span leaf="">37%</span></p>
      <p style="font-size:13px;color:#8C8C8C;margin:0;"><span leaf="">{指标名}</span></p>
    </section>
    <section style="flex:1;background:#F7F8FA;border:1px solid #E6E8EB;border-radius:8px;padding:18px 14px;text-align:center;">
      <p style="font-size:24px;font-weight:800;color:#123A66;margin:0 0 6px;line-height:1.2;"><span leaf="">2.4x</span></p>
      <p style="font-size:13px;color:#8C8C8C;margin:0;"><span leaf="">{指标名}</span></p>
    </section>
  </section>
</section>
```

数据卡片只在原文没有把数字写进句子时用；原文已经写了的，用 6b 行内标注，别重复一遍。

### 10b. 表格（真实数据表）

```html
<section style="padding:0 10px 24px;overflow-x:auto;">
  <table style="width:100%;border-collapse:collapse;font-size:14px;">
    <tbody>
      <tr style="background:#1B4F8A;">
        <th style="padding:10px 12px;color:#FFFFFF;font-weight:700;text-align:left;border:1px solid #E6E8EB;"><span leaf="">{表头1}</span></th>
        <th style="padding:10px 12px;color:#FFFFFF;font-weight:700;text-align:left;border:1px solid #E6E8EB;"><span leaf="">{表头2}</span></th>
      </tr>
      <tr style="background:#FFFFFF;">
        <td style="padding:10px 12px;color:#3F3F3F;border:1px solid #E6E8EB;"><span leaf="">{内容}</span></td>
        <td style="padding:10px 12px;color:#3F3F3F;border:1px solid #E6E8EB;"><span leaf="">{内容}</span></td>
      </tr>
      <tr style="background:#F7F8FA;">
        <td style="padding:10px 12px;color:#3F3F3F;border:1px solid #E6E8EB;"><span leaf="">{内容}</span></td>
        <td style="padding:10px 12px;color:#3F3F3F;border:1px solid #E6E8EB;"><span leaf="">{内容}</span></td>
      </tr>
    </tbody>
  </table>
</section>
```

列宽按内容长度分配，480 宽下不横向溢出，内容一字不删。

## 组件 11 标签胶囊

```html
<section style="padding:0 10px 20px;">
  <span style="display:inline-block;background:#F7F8FA;color:#1B4F8A;font-size:12px;padding:3px 10px;border-radius:12px;margin-right:6px;border:1px solid #E6E8EB;"><span leaf="">{标签}</span></span>
  <span style="display:inline-block;background:#F7F8FA;color:#1B4F8A;font-size:12px;padding:3px 10px;border-radius:12px;margin-right:6px;border:1px solid #E6E8EB;"><span leaf="">{标签}</span></span>
</section>
```

## 组件 12 图片容器

```html
<section style="padding:6px;border:1px solid #E6E8EB;border-radius:10px;margin:10px 10px 24px;">
  <section style="margin:0;border-radius:6px;overflow:hidden;">
    <span leaf=""><img src="{图片地址}" style="max-width:100%;height:auto;display:block;margin:0 auto;"></span>
  </section>
</section>
```

配图注时，图注用 `#8C8C8C`、13px、居中。

## 组件 13 END 结尾分割线

```html
<section style="padding:0 10px;">
  <section style="text-align:center;margin:0 0 28px;">
    <section style="display:flex;align-items:center;justify-content:center;">
      <span style="height:1px;width:60px;background:linear-gradient(to right,transparent,#1B4F8A);margin-right:12px;"><span leaf=""><br></span></span>
      <span style="font-size:11px;color:#1B4F8A;letter-spacing:3px;font-weight:700;"><span leaf="">END</span></span>
      <span style="height:1px;width:60px;background:linear-gradient(to left,transparent,#1B4F8A);margin-left:12px;"><span leaf=""><br></span></span>
    </section>
  </section>
</section>
```

## 组件 14 尾部签名区

全文唯一的署名位置。

```html
<section style="padding:0 10px;">
  <p style="margin-bottom:20px;font-size:15px;line-height:1.8;text-align:center;color:#8C8C8C;letter-spacing:1px;">
    <span leaf="">—— 李云龙增长研习社</span>
  </p>
</section>
```

只这一句，居中，末尾。不加 CTA、不加作者简介、不加合作方式。

---

## 完整文章模板骨架

装配顺序固定：

```
组件 1  全局容器（包住全部）
├─ 组件 12 头图（封面，全文只出现一次）
├─ 组件 2  开头引言卡（完整题记 + 2 处深蓝关键词）
├─ 前言正文（组件 5）          ← 引言卡之后直接进正文
├─ 组件 4  一级标题（纯中文，无英文标签）
│   ├─ 组件 5  正文段落（不加下划线标记）
│   ├─ 组件 4b 二级标题（有 ### 时）
│   └─ 组件 7 / 8 / 9 / 10（按文章类型配方选）
├─ 组件 3  章节分割线
├─ 组件 4  一级标题
│   └─ ……
├─ 组件 13 END 分割线
└─ 组件 14 尾部签名区
```

**本主题没有目录环节，也没有文首署名**。其它主题的「本文看点」三列卡和
开头作者标签在这里都不适用；通用流程里「目录精选 3 个看点」的检查项，
用本主题时直接跳过。头图之后第一眼看到的就是题记。

## 视觉层级（2 层，靠深浅不靠色相）

| 层 | 手段 | 配额 |
|---|---|---|
| 锚点层 | 组件 6a 深蓝加粗 | 全文 ≤ 5 处 |
| 结构层 | 组件 4 / 4b 标题、组件 3 分割线、组件 7 引用块 | 按结构需要 |

数据标注（6b）独立于锚点层配额，但每段 ≤ 3 个。

**单色系统的风险点，比双色版更突出**：没有第二色相分流视觉焦点，
深蓝加粗一旦用多，读者会觉得"到处都是重点"，等于没有重点。
5 处上限在这个版本里是硬约束，不是建议——宁可少标，不要多标。
长段落仍然靠结构层补偿（引用块、二级标题切分、章节留白），
不要用加粗去凑数。

## 文章类型 → 组件组合配方

| 文章类型 | 核心组件 | 点缀组件（≤3 种） | 一级标题变体 |
|---------|---------|-----------------|-------------|
| 增长方法论 / 体系拆解 | 5 + 4b + 9a | 8a 中蓝结论条、7a 引用、10a 数据卡 | 带编号 |
| 案例复盘 | 5 + 9c 时间线 + 10a | 7b 金句、8b 警示条 | 带编号 |
| 商业观点 / 评论 | 5 + 7b + 7c | 7a 引用、6c 概念标签 | 4 章以上带编号，否则不带 |
| 数据驱动分析 | 5 + 10a + 10b 表格 | 8a 结论条、6b 数据标注 | 带编号 |
| 工具 / 清单盘点 | 5 + 9a + 11 标签 | 10a 数据卡、8b 警示条 | 带编号 |

## Markdown → 增长蓝橙（单色蓝版）映射规则

| Markdown | 组件 | 说明 |
|---------|------|------|
| `#` 一级标题 | 不进正文 | 走公众号标题栏 |
| `> 题记` | 组件 2 引言卡 | 完整照录，2 处深蓝关键词高亮 |
| `##` | 组件 4 一级标题 | 18px `#123A66` 文字 + 3px `#1B4F8A` 竖条，**不配英文标签** |
| `###` | 组件 4b 二级标题 | 16px `#1B4F8A` 加粗 |
| 普通段落 | 组件 5 | 纯文字，不加下划线 |
| `**加粗**` | 组件 6a | 深蓝加粗，全文 ≤ 5 处 |
| 含数字的指标 | 组件 6b | 深蓝加粗，数字带单位一起标 |
| `> 引用` | 组件 7a | 浅底 + 中蓝左条 |
| 金句 / 核心论点 | 组件 7b | 深蓝左条，≤ 2 处 |
| `1. 2. 3.` 有序列表 | 组件 9a | 中蓝方标编号 |
| `- ` 无序列表 | 组件 9b | 深蓝点前缀 |
| 表格 | 组件 10b | 中蓝表头，隔行 `#F7F8FA` |
| `` `代码` `` | 组件 6d | 行内代码 |
| `![]()` | 组件 12 | 图片容器 |
| `<u>文字</u>` / `++文字++` | 组件 6a | 原文自带的下划线标记，转成深蓝加粗，计入 5 处配额；超配额则按普通文字处理 |
| 文首作者信息 | 删除 | 不生成任何开头署名标签 |
| 文末署名 | 组件 14 | 统一成「—— 李云龙增长研习社」 |
| —— | —— | **不生成导读卡、不生成英文标签、不生成文首署名、不生成下划线、不引入第二色相** |

---

## 封面生成（配套 `make_cover.py`）

本版主题色改了，封面命令的 `--primary`/`--dark` 要跟着换，否则封面还是蓝橙双色，和正文对不上：

```bash
python3 make_cover.py --text 四字关键词 --out cover.png \
  --variant idea --layout row --font mashan --font-scale 1.85 \
  --primary '#1B4F8A' --dark '#123A66'
```

`make_cover.py` 的取色系统（`vals()`）只靠 `primary`/`dark` 做明暗混合生成
`tint1/2/3`、`deep`、`deeper`，不会自动引入第二色相——脚本里虽然定义了
色相旋转的 `ana1`/`ana2` 等变量，但七个内置模板（含 retail-shelf/tag/bag）
一个都没有引用它们，所以只换 `--primary`/`--dark` 就足够保证封面和正文
同样是单色蓝，不用改脚本本身。

`retail-*` 系列走 `--layout wide` 时同理，只换这两个参数：

```bash
python3 make_cover.py --text 四字关键词 --out cover.png \
  --variant retail-shelf --layout wide \
  --font mashan --font-scale 1.0 \
  --primary '#1B4F8A' --dark '#123A66'
```

---

## 深色模式说明（重要，别当成已解决）

微信深色模式不读开发者的媒体查询，它对正文做的是**自动反色重映射**：
背景变深，接近黑色的文字被提亮，而**显式写死的中间调颜色往往被原样保留**。
所以「适配」只能靠选色规避，做不到精确控制。本版的处理：

**已规避的坑**

- **正文用 `#3F3F3F`**：足够深，会被微信识别为「深色文字」并提亮，不会留在中间调发灰。
- **不用彩色底块装文字**：6a 重点加粗是纯深蓝字、不加底色。
  浅底色块在深色模式下会被压暗，而块内文字颜色被保留，就是「发脏」最常见的成因。
- **`#F7F8FA` 只用于弱区分**：引用块、卡片的可读性由左边框和文字本身承担，
  不依赖底色对比。底色被压暗后，块内 `#3F3F3F` 会跟着被提亮，仍然可读。

**单色版新增的风险，双色版没有**

- **中蓝 `#1B4F8A` 和深蓝 `#123A66` 在深色模式下的反色行为可能不一致**。
  两者亮度本就接近，微信的自动提亮算法如果对二者处理力度不同，深色模式下
  「结构层」和「强调层」的层级感可能被削平，看起来几乎一样深——这在双色版
  不存在，因为橙色和蓝色的反色轨迹天然分得开。**这是单色系统固有的代价，
  不是能靠选色完全规避的**，只能靠实测确认。
- **`#8C8C8C` 次要文字**：仍是全文最容易发脏的一处，只用在图注、来源、
  指标名、文末署名这类丢了也不影响理解的位置。

**必须实测**：每篇文章发布前，用手机开深色模式预览一次，这一版**重点看
标题竖条和金句引用是否还能和普通引用区分开**——这是单色版最脆弱的地方。

---

## 命名说明

主题内部标识（文件名 `theme-growth-blue-orange.md`、仓库路径、
`theme-index.md` 里的英文 slug）**沿用不变**，只改中文说明和实际配色。
这意味着"增长蓝橙"这个名字现在字面上不准确——文件名里的
"blue-orange"、以及历史对话里留下的双色版说明，都不再反映当前配色。
不重命名是为了不打断已有的仓库引用和历史记录；如果这种名实不符会
造成困扰，之后可以专门做一次改名（文件、索引、GitHub 路径一起动）。
