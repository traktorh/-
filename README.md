# https://ibb.co/s9sspwck cсылка н асайт
:root {
  /* Palette */
  --color-bg: #fffdf9;
  --color-surface: #fff;
  --color-ink: #1a1008;
  --color-muted: #78716c;
  --color-accent: #e11d48;
  --color-accent-dark: #9f1239;
  --color-accent-soft: rgba(225, 29, 72, 0.06);
  --color-accent-soft-hover: rgba(225, 29, 72, 0.15);
  --color-accent-2: #d97706;
  --color-border: #e8e0d5;
  --color-white: #fff;
  --color-white-45: rgba(255, 255, 255, 0.45);
  --color-white-40: rgba(255, 255, 255, 0.4);
  --color-white-12: rgba(255, 255, 255, 0.12);

  /* Gradients */
  --gradient-avatar: linear-gradient(135deg, var(--color-accent), var(--color-accent-dark));
  --gradient-hero: linear-gradient(135deg, #1a0510, #5a0f2e);
  --gradient-thumb-design: linear-gradient(135deg, #1a0010, #5a0040);
  --gradient-thumb-css: linear-gradient(135deg, #001a10, #004d30);
  --gradient-thumb-perf: linear-gradient(135deg, #1a1000, #4d3300);

  /* Typography */
  --font-sans: 'DM Sans', sans-serif;
  --font-serif: 'Fraunces', serif;

  /* Font sizes */
  --fs-2xs: 0.62rem;
  --fs-xs: 0.65rem;
  --fs-sm: 0.68rem;
  --fs-md: 0.72rem;
  --fs-base: 0.78rem;
  --fs-body-sm: 0.8rem;
  --fs-body: 0.82rem;
  --fs-lead: 0.95rem;
  --fs-icon: 1.2rem;
  --fs-brand: 1.4rem;
  --fs-h1: 1.7rem;
  --fs-hero: 2rem;
  --fs-drop-cap: 3.2em;

  /* Spacing */
  --space-2xs: 4px;
  --space-xs: 6px;
  --space-sm: 8px;
  --space-md: 10px;
  --space-base: 12px;
  --space-lg: 14px;
  --space-xl: 16px;
  --space-2xl: 20px;
  --space-3xl: 24px;
  --space-4xl: 28px;

  /* Radii */
  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 10px;
  --radius-xl: 16px;
  --radius-full: 50%;

  /* Component sizes & borders */
  --size-avatar: 32px;
  --size-thumb: 50px;
  --size-hero-h: 130px;
  --size-min-h: 500px;
  --border-w: 1px;
  --border-w-md: 2px;
  --border-w-lg: 3px;
}

*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  font-size: 16px;
}

body {
  font-family: var(--font-sans);
  background: var(--color-bg);
  color: var(--color-ink);
}

::selection {
  background: var(--color-accent);
  color: var(--color-white);
}

.head{
  display: flex;
  background-color: #e27b05;
  height: 50px;
}
.data{
  text-align: right;
}
.baner{
  display: flex;
  background-color: rgb(194, 9, 123);
  width: 300px;
  height: 70px;
  border-radius: 8px;
  
}




<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="base.css">
</head>
<body>
    <header >
        <section class="head">  
        <em><a href="">FlexMag</a></em>
        <p><time datetime="" class="data">JUNE 2025 ISSUE 47</time></p>
        </section>
        <nav>
            <ul>
                <li> <a href="#">DESIGN</a></li>
                <li> <a href="#">TECHNOLOGY</a></li>
                <li> <a href="#">CULTURE</a></li>
                <li> <a href="#">OPINION</a></li>
                <li> <a href="#">DATA</a></li>
            </ul>
        </nav>
    </header>
    <main>
        <article>

            <header>
                COVER STORY
                <em><h1>The FlexBox Layout</h1></em>
                <code><p>How a Single CSS property</p></code>
                
            </header>
            <address ><em style="font-size: 18px;">Sofia Reyes</em>
            <p style="font-size: 12px;">Senior Developer</p><time datetime="">June 12 2025</time>
            </address>
            <figure class="baner"><p>Flex</p><i>Good game bro</i></figure>
        </article >
    </main>
</body>
</html>
