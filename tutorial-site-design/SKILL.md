---
name: tutorial-site-design
description: >
  Design educational tutorial websites and learning platforms. Covers the 
  "轩辕的编程宇宙" (xuanyuancode.com) design patterns — 5-step problem-driven 
  teaching methodology, neo-brutalist visual system, multi-modal content 
  delivery, route-map visualization, question-driven titling, and information 
  architecture for different content types (theory courses, source-code deep 
  dives, tool showcases). Trigger this when the user asks to design or build 
  a tutorial website, course platform, learning path, or educational content 
  site.
---

# Tutorial Site Design Patterns

Captured from studying xuanyuancode.com — a Chinese tech education site by 轩辕之风
(former Baidu/Qi-An-Xin/360 engineer, 50W+ followers).

## Design Philosophy

Two layers:
1. **Visual layer**: Neo-brutalist style (thick borders, offset shadows, bold type)
2. **Teaching layer**: Problem-driven methodology (the real soul of the site)

The visual style is replaceable; the teaching architecture is the key insight.

---

## §1 Teaching Methodology: 5-Step Problem-Driven Loop

Every lesson follows this cycle:

```
提出问题 → 最小方案 → 发现不足 → 迭代改进 → 总结
(Ask Question → Minimal Solution → Find Flaws → Iterate → Summarize)
```

### How it works:
| Step | Action | Example (gradient descent lesson) |
|------|--------|-----------------------------------|
| 01 提出问题 | Start with a concrete, relatable question | "Blindfolded on a hill, how do you walk to the lowest point?" |
| 02 最小方案 | Give the simplest possible solution | Naive step-by-step descent |
| 03 发现不足 | Discover where it falls short | Gets stuck in local minima, step size unknown |
| 04 迭代改进 | Improve the solution | Introduce momentum, adaptive learning rates |
| 05 总结 | Look back — you just "invented" the textbook concept | "This is Gradient Descent" |

### Core belief:
> "学习，不是背诵那些技术名词——而是亲历那个技术是怎么被逼出来的过程。"
> "Learning is not memorizing technical terms — it's experiencing how that technology was forced into existence."

### When to use this method:
- Teaching complex technical concepts (ML, networking, OS, compilers)
- Any topic with a clear evolution history (A was invented to solve B's problem)
- Topics where traditional textbooks dump definitions first

### When NOT to use:
- Pure API reference / HOWTO guides
- Simple "install and configure" tutorials
- Topics with no clear progression chain

---

## §2 Question-Driven Titling

Every lesson title is paired with a **question that creates curiosity**:

| Bad (traditional) | Good (question-driven) |
|-------------------|------------------------|
| "向量基础" | "计算机只认识数字，它怎么知道「猫」和「老虎」更像？" |
| "梯度下降算法" | "蒙着眼睛站在山坡上，怎么走到山谷最低点？" |
| "Softmax函数" | "一组任意大小的分数，怎么变成加起来等于1的概率？" |
| "残差连接" | "96层Transformer——梯度怎么从第96层传回第1层不消失？" |
| "MoE架构" | "GPT-4有1.8万亿参数——推理每次只用一小部分，怎么做到的？" |

### Rules for good questions:
1. Use everyday language, no jargon in the question itself
2. Create a relatable scenario (blindfold, walking, comparing)
3. Hint at a paradox or counter-intuitive result
4. Phrase as "how" not "what" — implies you'll learn the mechanism
5. Answerable by the end of the lesson

---

## §3 Information Architecture by Content Type

### Type A: Theory Course (e.g., AI LLM, 30 lessons)
```
Course Landing Page
├── Hero: course name + subtitle + 2 CTAs ("Start Lesson 1" / "Browse Map")
├── Methodology Block: the 5-step loop visualized
├── Quote: the teaching philosophy
├── Route Map: visual dependency graph (all lessons as dots on tracks)
└── Expanded List: every lesson row = number + title + question + views + CTA
```

**Route Map pattern**:
- Each "volume" is a horizontal track
- Each lesson is a clickable dot on the track
- Dots are numbered, connected by a line
- First dot labeled "起点" (START), last dot labeled "终点" (END)
- The track shows dependency order, not just a list

### Type B: Source Code Deep Dive (e.g., Claude Code, 50+ articles)
```
Course Landing Page
├── Hero: title + key stats (files, tools, commands, features)
├── Tab/Section Grid: 3-column card layout
│   ├── Card 1: "Usage" (4 articles)
│   ├── Card 2: "Quick Start" (4 articles)
│   ├── Card 3: "Architecture" (3 articles)
│   ├── Card 4: "Core Mechanisms" (8 articles)
│   ├── Card 5: "Tools" (25 articles)
│   ├── Card 6: "Extensions" (5 articles)
│   └── Card 7: "Deep Dive" (4 articles)
└── Each card: dark header + article list with dot + title + view count
```

### Type C: Tool Showcase (e.g., EasyTshark, Code Panorama)
```
Tools Page
├── Hero: title + subtitle
└── Grid of large cards:
    ├── Image (full-width top)
    ├── Badge tags
    ├── Title
    ├── Description
    └── CTA button
```

### Type D: Mixed Homepage
```
Homepage (scrolling sections)
├── Hero: personal brand + social links + tag pills + dual CTAs
├── Stats Bar: 3 metrics (articles, students, followers)
├── Courses Grid: 3-column cards with images
├── Latest Articles: date + category + title + views
├── Videos Grid: thumbnails with play count overlay
├── Featured Projects: large cards with "🔥" badges
└── More Content: book + community + WeChat group
```

---

## §4 Visual Design System (Neo-Brutalist)

### Color Palette
| Token | Hex | Usage |
|-------|-----|-------|
| Ink (dark) | `#1C1C1C` | Text, dark backgrounds, borders |
| Gold | `#FAC94A` | Accent, buttons, badges, active nav |
| Warm Yellow | `#F4D35E` | Hero section backgrounds |
| Cream | `#F5EDDB` | Page background |
| Dark Cream | `#EDE3C4` | Alternate section bg |
| White | `#FFFFFF` | Cards, content areas |

### Component Language (Tailwind)
```css
/* Every card */
.card {
  border: 2px solid #1C1C1C;
  border-radius: 1rem;          /* rounded-2xl */
  box-shadow: 2px 2px 0 #1C1C1C;
  background: white;
}

/* Card hover */
.card:hover {
  transform: translateY(-2px);
  box-shadow: 4px 4px 0 #1C1C1C;
}

/* CTA button (gold) */
.btn-primary {
  background: #FAC94A;
  border: 2px solid #1C1C1C;
  border-radius: 9999px;        /* rounded-full */
  box-shadow: 2px 2px 0 #1C1C1C;
  font-weight: 900;
  color: #1C1C1C;
}

/* CTA button (dark) */
.btn-dark {
  background: #1C1C1C;
  border: 2px solid #1C1C1C;
  border-radius: 9999px;
  box-shadow: 3px 3px 0 rgba(0,0,0,0.25);
  color: white;
}

/* Badge - free */
.badge-free {
  background: #6EE7B7;          /* emerald-300 */
  border: 2px solid #1C1C1C;
  border-radius: 9999px;
  color: #1C1C1C;
}

/* Badge - premium */
.badge-premium {
  background: #1C1C1C;
  border: 2px solid #1C1C1C;
  border-radius: 9999px;
  color: #FAC94A;
}

/* Section tag */
.section-kicker {
  background: #FAC94A;
  border: 2px solid #1C1C1C;
  border-radius: 9999px;
  box-shadow: 2px 2px 0 #1C1C1C;
  font-weight: 900;
}

/* Navigation - active */
.nav-active {
  color: #FAC94A;
  /* underline indicator: absolute positioned bar below */
}
```

### Typography
- **Brand/Headings**: AlimamaShuHeiTi (or any bold display Chinese font)
- **Body**: System font stack
- **Weights**: `font-black` (900) for headings, `font-bold` (700) for CTAs
- **Sizing**: Large headings (`text-4xl` ~ `text-5xl`), small body (`text-sm`)

### Key visual rules:
1. Every interactive element gets `border-2 border-[#1C1C1C]`
2. Shadows are always solid offset (no blur), creating paper-cutout depth
3. Hover states lift the element + deepen shadow
4. Card images get gradient overlay + `group-hover:scale-105`
5. Reading counts use a small eye icon + monospace number

---

## §5 Multi-Modal Content Delivery

For the same knowledge base, offer multiple modes:

| Mode | Best for | UX Pattern |
|------|----------|------------|
| Interactive | First-time learners, zero-basics | Game-like levels, instant feedback, progress tracking |
| Text/Article | Review, reference, deep reading | Traditional chapters, table of contents, search |
| Video | Visual explanations, animations | YouTube/Bilibili embeds with SVGs |

On the site, AI Programming Basics (`/ai-programming`) exists in both interactive and text modes — same content, different delivery.

---

## §6 Social Proof Patterns

Embedded naturally in every component:

| Location | Pattern | Example |
|----------|---------|---------|
| Homepage Hero | Stats bar (3 metrics) | "500+ 原创文章 / 2000+ 学员 / 50W+ 粉丝" |
| Course Hero | Data cards | "1900+ Source Files / 50+ Tools / 95+ Commands" |
| Lesson list rows | Reading count with eye icon | "957 次阅读" |
| Course cards | Student count | "1200 学员" |
| Article cards | Views + date | "476 阅读 · 2026-05-06" |
| Video cards | Play count overlay | "85.6W" on thumbnail |

---

## §7 SEO & Structured Data

Every page includes JSON-LD structured data:
- Homepage: `WebSite` with `potentialAction`
- Course pages: `CollectionPage` with `hasPart: Course[]`
- Each course: `@type: Course` with name, description, provider, url

---

## §8 Content Strategy Rules

1. **Free vs Paid distinction**: Always visually clear (green/black badges, gift/star icons)
2. **"More coming" placeholder**: Dashed-border card at the end of grids — sets expectation
3. **Dual CTAs in heroes**: Primary (dark, "Start learning") + Secondary (white, "Browse map")
4. **No dead ends**: Every card leads somewhere (a course, an article, a tool)
5. **Progressive disclosure**: Homepage → Hub page → Course page → Lesson page, each layer reveals more detail

---

## Reference

Source site: https://www.xuanyuancode.com
Creator: 轩辕之风 (former Baidu/Qi-An-Xin/360 senior engineer)
Tech stack: Next.js (SSR), Tailwind CSS, Lucide icons, AlimamaShuHeiTi font

### Comparable Projects
See `references/comparable-projects.md` for a GitHub audit of adjacent tools (Nextra, Docusaurus, developer-roadmap, freeCodeCamp, etc.) and gap analysis. Key finding: no direct competitor combines teaching methodology + IA + visual system into one reusable design framework.

### Demo
See `demos/vllm-t4-course.html` for a complete worked example — a vLLM GPU tuning article transformed into a 3-volume, 9-lesson course page using all patterns from this skill.
