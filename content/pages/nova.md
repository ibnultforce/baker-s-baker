---
title: Nova
order: 50
description: A sample landing page layout with features, about, pricing and contact sections, ready for your own words and pictures.
metaTitle: Nova sample landing page | Baker's Baker
metaDescription: A sample landing page with a hero, services, about, pricing plans and a contact form. Placeholder content, ready to be replaced with your own.
---

<!-- Direction: clean light-blue landing page — a light, friendly layout of soft blue shapes, rounded cards and pill buttons, as the owner asked, with placeholder content to replace later -->
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@500;600;700&family=Heebo:wght@400;500;600&display=swap">
<style>
  .p-nova { font-family: 'Heebo', ui-sans-serif, system-ui, sans-serif; color: #585978; }
  .p-nova h1, .p-nova h2, .p-nova h3, .p-nova .p-nova-display { font-family: 'Fira Sans', ui-sans-serif, system-ui, sans-serif; }
  .p-nova section { scroll-margin-top: 6rem; }
  @media (prefers-reduced-motion: no-preference) {
    .p-nova .p-nova-sparkle { animation: p-nova-twinkle 3.2s ease-in-out infinite; transform-box: fill-box; transform-origin: center; }
    .p-nova .p-nova-sparkle-2 { animation-delay: 1.1s; }
    .p-nova .p-nova-sparkle-3 { animation-delay: 2.1s; }
  }
  @keyframes p-nova-twinkle {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.45; transform: scale(0.8); }
  }
</style>

<div class="p-nova">

<!-- 1. Hero -->
<section id="home" class="relative overflow-hidden bg-[#eef5ff]">
  <svg class="pointer-events-none absolute inset-y-0 right-0 h-full w-full md:w-[65%]" viewBox="0 0 800 700" preserveAspectRatio="none" aria-hidden="true" focusable="false">
    <path d="M220 0 C140 90 120 190 190 280 C260 370 160 450 210 560 C250 640 330 690 420 700 L800 700 L800 0 Z" fill="#dbe9fd"/>
    <path d="M330 0 C270 80 280 170 340 240 C400 310 320 420 380 520 C420 600 500 660 560 700 L800 700 L800 0 Z" fill="#c9ddfb" opacity="0.7"/>
  </svg>
  <div class="relative mx-auto grid max-w-7xl items-center gap-12 px-5 py-16 sm:px-8 md:grid-cols-2 md:py-24 lg:py-28">
    <div class="min-w-0">
      <p class="text-sm font-semibold uppercase tracking-[0.18em] text-[#1f6fd8]">Sample tagline</p>
      <h1 class="mt-4 text-4xl font-bold leading-[1.1] tracking-tight text-[#2b2d42] sm:text-5xl lg:text-6xl">
        <span class="block">Your Headline</span>
        <span class="block">Goes Here</span>
      </h1>
      <p class="mt-6 max-w-xl text-lg leading-relaxed text-[#585978]">This is sample text for the opening paragraph. Replace it with one or two sentences that say what you offer and who it is for.</p>
      <div class="mt-8 flex flex-wrap gap-3">
        <a href="#contact" class="inline-flex min-h-12 items-center gap-2 rounded-full bg-[#1f6fd8] px-7 py-3 text-base font-semibold text-white shadow-lg shadow-[#2f80ed]/25 transition-colors hover:bg-[#185cb8] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#1f6fd8]">
          Get Started
          <svg class="h-4 w-4" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7.5 4.5 13 10l-5.5 5.5"/></svg>
        </a>
      </div>
    </div>
    <div class="min-w-0">
      <svg class="mx-auto h-auto w-full max-w-xl" viewBox="0 0 520 420" role="img" aria-labelledby="nova-hero-title">
        <title id="nova-hero-title">Placeholder illustration of a person working at a desk with a computer monitor</title>
        <ellipse cx="270" cy="392" rx="220" ry="16" fill="#2f80ed" opacity="0.12"/>
        <!-- plant -->
        <rect x="64" y="318" width="44" height="58" rx="8" fill="#2f80ed"/>
        <path d="M86 318 C70 280 52 270 40 262 C64 262 80 280 86 300 C90 270 104 252 122 246 C110 268 98 292 86 318Z" fill="#7fb0f5"/>
        <path d="M86 318 C88 288 94 268 82 240 C100 258 102 290 86 318Z" fill="#5a9af0"/>
        <!-- desk -->
        <rect x="150" y="290" width="330" height="14" rx="6" fill="#2b2d42"/>
        <rect x="170" y="304" width="12" height="80" rx="4" fill="#3d4060"/>
        <rect x="448" y="304" width="12" height="80" rx="4" fill="#3d4060"/>
        <!-- monitor -->
        <rect x="290" y="158" width="170" height="114" rx="10" fill="#2f80ed"/>
        <rect x="300" y="168" width="150" height="94" rx="6" fill="#eaf2fe"/>
        <rect x="314" y="184" width="70" height="8" rx="4" fill="#2f80ed"/>
        <rect x="314" y="200" width="112" height="6" rx="3" fill="#a9c8f6"/>
        <rect x="314" y="212" width="96" height="6" rx="3" fill="#a9c8f6"/>
        <rect x="314" y="232" width="40" height="18" rx="9" fill="#2f80ed"/>
        <rect x="364" y="232" width="62" height="18" rx="9" fill="#c9ddfb"/>
        <rect x="366" y="272" width="18" height="18" fill="#3d4060"/>
        <rect x="346" y="286" width="58" height="6" rx="3" fill="#3d4060"/>
        <!-- keyboard and mug -->
        <rect x="262" y="282" width="70" height="8" rx="3" fill="#7fb0f5"/>
        <rect x="200" y="268" width="20" height="22" rx="4" fill="#ffffff" stroke="#2f80ed" stroke-width="3"/>
        <path d="M220 274 h6 a6 6 0 0 1 0 12 h-6" fill="none" stroke="#2f80ed" stroke-width="3"/>
        <!-- chair -->
        <rect x="118" y="214" width="20" height="110" rx="8" fill="#3d4060"/>
        <rect x="118" y="300" width="96" height="14" rx="6" fill="#3d4060"/>
        <rect x="160" y="314" width="8" height="54" fill="#3d4060"/>
        <rect x="134" y="366" width="60" height="7" rx="3" fill="#3d4060"/>
        <!-- person -->
        <path d="M184 300 L238 300 L244 376 L230 376 L224 316 L184 316Z" fill="#2b2d42"/>
        <rect x="226" y="372" width="30" height="10" rx="5" fill="#2b2d42"/>
        <path d="M140 300 C136 250 146 214 178 204 C202 198 222 214 226 244 L230 300 Z" fill="#2f80ed"/>
        <path d="M206 232 C230 250 252 268 272 280" fill="none" stroke="#2f80ed" stroke-width="16" stroke-linecap="round"/>
        <circle cx="276" cy="282" r="7" fill="#f2c7a5"/>
        <rect x="178" y="180" width="18" height="24" rx="6" fill="#f2c7a5"/>
        <circle cx="188" cy="164" r="26" fill="#f2c7a5"/>
        <path d="M162 162 C160 138 180 128 198 134 C214 138 220 152 214 160 C204 150 188 150 176 156 C172 164 168 170 162 168Z" fill="#2b2d42"/>
        <!-- sparkles -->
        <path class="p-nova-sparkle" d="M0 -14 L3.5 -3.5 L14 0 L3.5 3.5 L0 14 L-3.5 3.5 L-14 0 L-3.5 -3.5Z" transform="translate(110 96)" fill="#2f80ed"/>
        <path class="p-nova-sparkle p-nova-sparkle-2" d="M0 -10 L2.5 -2.5 L10 0 L2.5 2.5 L0 10 L-2.5 2.5 L-10 0 L-2.5 -2.5Z" transform="translate(470 110)" fill="#7fb0f5"/>
        <path class="p-nova-sparkle p-nova-sparkle-3" d="M0 -8 L2 -2 L8 0 L2 2 L0 8 L-2 2 L-8 0 L-2 -2Z" transform="translate(260 100)" fill="#2f80ed"/>
        <circle cx="430" cy="64" r="5" fill="#7fb0f5"/>
        <circle cx="64" cy="200" r="4" fill="#7fb0f5"/>
      </svg>
    </div>
  </div>
</section>

<!-- 2. Features -->
<section id="feature" class="bg-white">
  <div class="mx-auto max-w-7xl px-5 py-20 sm:px-8 md:py-24">
    <div class="mx-auto max-w-2xl text-center">
      <h2 class="text-3xl font-bold tracking-tight text-[#2b2d42] sm:text-4xl">Specializing In</h2>
      <p class="mt-4 text-lg leading-relaxed">Sample subtitle text. Say in one line what kinds of work you do best.</p>
    </div>
    <div class="mt-14 grid gap-7 sm:grid-cols-2 lg:grid-cols-3">

      <article class="rounded-2xl border-b-4 border-[#c9ddfb] bg-white px-7 pb-8 text-center shadow-[0_10px_30px_rgba(43,45,66,0.08)] transition duration-300 hover:shadow-[0_18px_40px_rgba(47,128,237,0.16)] motion-safe:hover:-translate-y-1.5">
        <div class="mx-auto flex h-14 w-28 items-end justify-center rounded-b-full bg-[#eaf2fe] pb-3">
          <svg class="h-7 w-7 text-[#2f80ed]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 20c4.4 0 8-3.1 8-7.5S16.4 4 12 4 4 7.6 4 12c0 2.5 2 3.5 3.5 3 1.3-.4 2.5.4 2.5 2 0 1.7.8 3 2 3Z"/><circle cx="8" cy="10" r="1.2"/><circle cx="12" cy="7.5" r="1.2"/><circle cx="16" cy="10" r="1.2"/></svg>
        </div>
        <h3 class="mt-6 text-xl font-semibold text-[#2b2d42]">Graphics Design</h3>
        <p class="mt-3 leading-relaxed">Sample description: one line about this service.</p>
      </article>

      <article class="rounded-2xl border-b-4 border-[#c9ddfb] bg-white px-7 pb-8 text-center shadow-[0_10px_30px_rgba(43,45,66,0.08)] transition duration-300 hover:shadow-[0_18px_40px_rgba(47,128,237,0.16)] motion-safe:hover:-translate-y-1.5">
        <div class="mx-auto flex h-14 w-28 items-end justify-center rounded-b-full bg-[#eaf2fe] pb-3">
          <svg class="h-7 w-7 text-[#2f80ed]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7 9V3h10v6"/><rect x="3" y="9" width="18" height="8" rx="2"/><path d="M7 14h10v7H7z"/></svg>
        </div>
        <h3 class="mt-6 text-xl font-semibold text-[#2b2d42]">Print Design</h3>
        <p class="mt-3 leading-relaxed">Sample description: one line about this service.</p>
      </article>

      <article class="rounded-2xl border-b-4 border-[#c9ddfb] bg-white px-7 pb-8 text-center shadow-[0_10px_30px_rgba(43,45,66,0.08)] transition duration-300 hover:shadow-[0_18px_40px_rgba(47,128,237,0.16)] motion-safe:hover:-translate-y-1.5">
        <div class="mx-auto flex h-14 w-28 items-end justify-center rounded-b-full bg-[#eaf2fe] pb-3">
          <svg class="h-7 w-7 text-[#2f80ed]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 20V10M10 20V4M16 20v-7M22 20H2"/></svg>
        </div>
        <h3 class="mt-6 text-xl font-semibold text-[#2b2d42]">Business Analysis</h3>
        <p class="mt-3 leading-relaxed">Sample description: one line about this service.</p>
      </article>

      <article class="rounded-2xl border-b-4 border-[#c9ddfb] bg-white px-7 pb-8 text-center shadow-[0_10px_30px_rgba(43,45,66,0.08)] transition duration-300 hover:shadow-[0_18px_40px_rgba(47,128,237,0.16)] motion-safe:hover:-translate-y-1.5">
        <div class="mx-auto flex h-14 w-28 items-end justify-center rounded-b-full bg-[#eaf2fe] pb-3">
          <svg class="h-7 w-7 text-[#2f80ed]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m8 8-4 4 4 4M16 8l4 4-4 4M13.5 5l-3 14"/></svg>
        </div>
        <h3 class="mt-6 text-xl font-semibold text-[#2b2d42]">Web Development</h3>
        <p class="mt-3 leading-relaxed">Sample description: one line about this service.</p>
      </article>

      <article class="rounded-2xl border-b-4 border-[#c9ddfb] bg-white px-7 pb-8 text-center shadow-[0_10px_30px_rgba(43,45,66,0.08)] transition duration-300 hover:shadow-[0_18px_40px_rgba(47,128,237,0.16)] motion-safe:hover:-translate-y-1.5">
        <div class="mx-auto flex h-14 w-28 items-end justify-center rounded-b-full bg-[#eaf2fe] pb-3">
          <svg class="h-7 w-7 text-[#2f80ed]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 3 4.5 6v5.5c0 4.6 3.2 8.2 7.5 9.5 4.3-1.3 7.5-4.9 7.5-9.5V6Z"/><path d="m9 12 2 2 4-4"/></svg>
        </div>
        <h3 class="mt-6 text-xl font-semibold text-[#2b2d42]">Best Security</h3>
        <p class="mt-3 leading-relaxed">Sample description: one line about this service.</p>
      </article>

      <article class="rounded-2xl border-b-4 border-[#c9ddfb] bg-white px-7 pb-8 text-center shadow-[0_10px_30px_rgba(43,45,66,0.08)] transition duration-300 hover:shadow-[0_18px_40px_rgba(47,128,237,0.16)] motion-safe:hover:-translate-y-1.5">
        <div class="mx-auto flex h-14 w-28 items-end justify-center rounded-b-full bg-[#eaf2fe] pb-3">
          <svg class="h-7 w-7 text-[#2f80ed]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="4" width="18" height="16" rx="2"/><path d="M3 9h18M7 6.5h.01M10 6.5h.01M8 13h8M8 16h5"/></svg>
        </div>
        <h3 class="mt-6 text-xl font-semibold text-[#2b2d42]">Web Design</h3>
        <p class="mt-3 leading-relaxed">Sample description: one line about this service.</p>
      </article>

    </div>
  </div>
</section>

<!-- 3. About -->
<section id="about" class="bg-[#f3f3f3]">
  <div class="mx-auto grid max-w-7xl items-center gap-12 px-5 py-20 sm:px-8 md:grid-cols-2 md:py-24 lg:gap-20">
    <div class="min-w-0">
      <h2 class="max-w-lg text-3xl font-bold leading-tight tracking-tight text-[#2b2d42] sm:text-4xl">The future of designing starts here</h2>
      <p class="mt-5 max-w-xl text-lg leading-relaxed">This is a sample paragraph. Use it to tell visitors a little about who you are, how you work and why they can rely on you.</p>
      <ul class="mt-7 space-y-4">
        <li class="flex items-start gap-3">
          <svg class="mt-0.5 h-6 w-6 shrink-0 text-[#2f80ed]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="m8.5 12 2.5 2.5 4.5-5"/></svg>
          <span class="text-base leading-relaxed text-[#2b2d42]">Sample checklist point number one</span>
        </li>
        <li class="flex items-start gap-3">
          <svg class="mt-0.5 h-6 w-6 shrink-0 text-[#2f80ed]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="m8.5 12 2.5 2.5 4.5-5"/></svg>
          <span class="text-base leading-relaxed text-[#2b2d42]">Sample checklist point number two</span>
        </li>
        <li class="flex items-start gap-3">
          <svg class="mt-0.5 h-6 w-6 shrink-0 text-[#2f80ed]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="m8.5 12 2.5 2.5 4.5-5"/></svg>
          <span class="text-base leading-relaxed text-[#2b2d42]">Sample checklist point number three</span>
        </li>
      </ul>
      <div class="mt-9 flex flex-wrap gap-3">
        <a href="#pricing" class="inline-flex min-h-12 items-center gap-2 rounded-full bg-[#1f6fd8] px-7 py-3 text-base font-semibold text-white shadow-lg shadow-[#2f80ed]/25 transition-colors hover:bg-[#185cb8] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#1f6fd8]">
          Learn More
          <svg class="h-4 w-4" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7.5 4.5 13 10l-5.5 5.5"/></svg>
        </a>
      </div>
    </div>
    <div class="min-w-0">
      <svg class="mx-auto h-auto w-full max-w-lg" viewBox="0 0 480 440" role="img" aria-labelledby="nova-about-title">
        <title id="nova-about-title">Placeholder illustration of two people working beside a large monitor and gears</title>
        <circle cx="240" cy="220" r="200" fill="#dbe9fd"/>
        <!-- gears -->
        <g fill="#2f80ed">
          <path d="M108 92h12l2 9 8 3 8-5 8 8-5 8 3 8 9 2v12l-9 2-3 8 5 8-8 8-8-5-8 3-2 9h-12l-2-9-8-3-8 5-8-8 5-8-3-8-9-2v-12l9-2 3-8-5-8 8-8 8 5 8-3Z"/>
        </g>
        <circle cx="114" cy="124" r="12" fill="#dbe9fd"/>
        <g fill="#7fb0f5">
          <path d="M392 70h9l1 6 6 2 5-4 6 6-4 5 2 6 6 1v9l-6 1-2 6 4 5-6 6-5-4-6 2-1 6h-9l-1-6-6-2-5 4-6-6 4-5-2-6-6-1v-9l6-1 2-6-4-5 6-6 5 4 6-2Z"/>
        </g>
        <circle cx="396" cy="94" r="8" fill="#dbe9fd"/>
        <!-- monitor -->
        <rect x="150" y="110" width="200" height="140" rx="12" fill="#2b2d42"/>
        <rect x="162" y="122" width="176" height="116" rx="6" fill="#ffffff"/>
        <rect x="176" y="138" width="80" height="10" rx="5" fill="#2f80ed"/>
        <rect x="176" y="158" width="148" height="6" rx="3" fill="#c9ddfb"/>
        <rect x="176" y="172" width="120" height="6" rx="3" fill="#c9ddfb"/>
        <rect x="176" y="194" width="62" height="30" rx="6" fill="#eaf2fe"/>
        <rect x="246" y="194" width="78" height="30" rx="6" fill="#2f80ed" opacity="0.85"/>
        <rect x="238" y="250" width="24" height="26" fill="#3d4060"/>
        <rect x="210" y="274" width="80" height="8" rx="4" fill="#3d4060"/>
        <!-- person left -->
        <rect x="96" y="322" width="14" height="70" rx="6" fill="#2b2d42"/>
        <rect x="118" y="322" width="14" height="70" rx="6" fill="#2b2d42"/>
        <path d="M86 330 C84 280 96 252 114 248 C134 252 144 280 142 330Z" fill="#2f80ed"/>
        <path d="M134 268 C150 262 162 250 172 236" fill="none" stroke="#2f80ed" stroke-width="13" stroke-linecap="round"/>
        <circle cx="174" cy="232" r="7" fill="#e7b48f"/>
        <circle cx="114" cy="224" r="22" fill="#e7b48f"/>
        <path d="M92 222 C90 200 108 192 124 198 C134 202 138 212 136 218 C126 210 112 210 100 214Z" fill="#2b2d42"/>
        <!-- person right -->
        <rect x="350" y="326" width="14" height="66" rx="6" fill="#3d4060"/>
        <rect x="372" y="326" width="14" height="66" rx="6" fill="#3d4060"/>
        <path d="M340 334 C338 286 348 258 368 254 C388 258 398 286 396 334Z" fill="#7fb0f5"/>
        <path d="M346 276 C330 268 320 258 312 244" fill="none" stroke="#7fb0f5" stroke-width="13" stroke-linecap="round"/>
        <circle cx="310" cy="240" r="7" fill="#f2c7a5"/>
        <circle cx="368" cy="230" r="22" fill="#f2c7a5"/>
        <path d="M346 232 C340 204 360 194 378 200 C394 206 396 222 392 240 C388 226 380 216 366 214 C356 216 350 224 346 232Z" fill="#2b2d42"/>
        <ellipse cx="240" cy="396" rx="170" ry="10" fill="#2f80ed" opacity="0.14"/>
      </svg>
    </div>
  </div>
</section>

<!-- 4. Pricing -->
<section id="pricing" class="bg-white">
  <div class="mx-auto max-w-7xl px-5 py-20 sm:px-8 md:py-24">
    <div class="mx-auto max-w-2xl text-center">
      <h2 class="text-3xl font-bold tracking-tight text-[#2b2d42] sm:text-4xl">Pricing Plan</h2>
      <p class="mt-4 text-lg leading-relaxed">Sample subtitle. All prices below are placeholders to show the layout.</p>
    </div>
    <div class="mt-14 grid items-stretch gap-7 sm:grid-cols-2 lg:grid-cols-4">

      <article class="flex flex-col rounded-2xl border-b-4 border-[#c9ddfb] bg-white p-8 shadow-[0_10px_30px_rgba(43,45,66,0.08)] transition duration-300 hover:shadow-[0_18px_40px_rgba(47,128,237,0.16)] motion-safe:hover:-translate-y-1.5">
        <h3 class="text-xl font-semibold text-[#2b2d42]">Basic</h3>
        <p class="p-nova-display mt-4 text-4xl font-bold text-[#2b2d42]">$29.00</p>
        <p class="mt-1 text-sm">per month · sample price</p>
        <ul class="mt-6 flex-1 space-y-3 border-t border-[#e6eaf2] pt-6 text-base">
          <li>Sample feature one</li>
          <li>Sample feature two</li>
          <li>Sample feature three</li>
        </ul>
        <a href="#contact" class="mt-8 inline-flex min-h-12 items-center justify-center gap-2 rounded-full bg-[#1f6fd8] px-6 py-3 font-semibold text-white transition-colors hover:bg-[#185cb8] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#1f6fd8]">
          Choose Plan
          <svg class="h-4 w-4" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7.5 4.5 13 10l-5.5 5.5"/></svg>
        </a>
      </article>

      <article class="flex flex-col rounded-2xl border-b-4 border-[#14509f] bg-[#1f6fd8] p-8 text-white shadow-[0_18px_40px_rgba(47,128,237,0.35)] transition duration-300 motion-safe:hover:-translate-y-1.5">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <h3 class="text-xl font-semibold text-white">Standard</h3>
          <span class="rounded-full bg-white/20 px-3 py-1 text-xs font-semibold uppercase tracking-wider text-white">Popular</span>
        </div>
        <p class="p-nova-display mt-4 text-4xl font-bold text-white">$89.00</p>
        <p class="mt-1 text-sm text-white/90">per month · sample price</p>
        <ul class="mt-6 flex-1 space-y-3 border-t border-white/25 pt-6 text-base text-white">
          <li>Sample feature one</li>
          <li>Sample feature two</li>
          <li>Sample feature three</li>
          <li>Sample feature four</li>
        </ul>
        <a href="#contact" class="mt-8 inline-flex min-h-12 items-center justify-center gap-2 rounded-full bg-white px-6 py-3 font-semibold text-[#1f6fd8] transition-colors hover:bg-[#eaf2fe] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-white">
          Choose Plan
          <svg class="h-4 w-4" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7.5 4.5 13 10l-5.5 5.5"/></svg>
        </a>
      </article>

      <article class="flex flex-col rounded-2xl border-b-4 border-[#c9ddfb] bg-white p-8 shadow-[0_10px_30px_rgba(43,45,66,0.08)] transition duration-300 hover:shadow-[0_18px_40px_rgba(47,128,237,0.16)] motion-safe:hover:-translate-y-1.5">
        <h3 class="text-xl font-semibold text-[#2b2d42]">Premium</h3>
        <p class="p-nova-display mt-4 text-4xl font-bold text-[#2b2d42]">$199.00</p>
        <p class="mt-1 text-sm">per month · sample price</p>
        <ul class="mt-6 flex-1 space-y-3 border-t border-[#e6eaf2] pt-6 text-base">
          <li>Sample feature one</li>
          <li>Sample feature two</li>
          <li>Sample feature three</li>
          <li>Sample feature four</li>
          <li>Sample feature five</li>
        </ul>
        <a href="#contact" class="mt-8 inline-flex min-h-12 items-center justify-center gap-2 rounded-full bg-[#1f6fd8] px-6 py-3 font-semibold text-white transition-colors hover:bg-[#185cb8] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#1f6fd8]">
          Choose Plan
          <svg class="h-4 w-4" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7.5 4.5 13 10l-5.5 5.5"/></svg>
        </a>
      </article>

      <article class="flex flex-col rounded-2xl border-b-4 border-[#c9ddfb] bg-white p-8 shadow-[0_10px_30px_rgba(43,45,66,0.08)] transition duration-300 hover:shadow-[0_18px_40px_rgba(47,128,237,0.16)] motion-safe:hover:-translate-y-1.5">
        <h3 class="text-xl font-semibold text-[#2b2d42]">Enterprise</h3>
        <p class="p-nova-display mt-4 text-4xl font-bold text-[#2b2d42]">Custom</p>
        <p class="mt-1 text-sm">priced to suit · sample text</p>
        <ul class="mt-6 flex-1 space-y-3 border-t border-[#e6eaf2] pt-6 text-base">
          <li>Everything in Premium</li>
          <li>Sample feature six</li>
          <li>Sample feature seven</li>
          <li>Sample feature eight</li>
        </ul>
        <a href="#contact" class="mt-8 inline-flex min-h-12 items-center justify-center gap-2 rounded-full bg-[#1f6fd8] px-6 py-3 font-semibold text-white transition-colors hover:bg-[#185cb8] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#1f6fd8]">
          Choose Plan
          <svg class="h-4 w-4" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7.5 4.5 13 10l-5.5 5.5"/></svg>
        </a>
      </article>

    </div>
  </div>
</section>

<!-- 5. Contact -->
<section id="contact" class="relative overflow-hidden bg-[#f3f3f3]">
  <div class="mx-auto grid max-w-7xl items-start gap-12 px-5 py-20 sm:px-8 md:py-24 lg:grid-cols-[0.85fr_1.15fr] lg:gap-16">
    <div class="min-w-0">
      <h2 class="text-3xl font-bold tracking-tight text-[#2b2d42] sm:text-4xl">Get in touch.</h2>
      <p class="mt-4 max-w-md text-lg leading-relaxed">Sample line: tell visitors how to reach you and how soon they can expect a reply.</p>
      <ul class="mt-8 space-y-5">
        <li class="flex items-start gap-4">
          <span class="flex h-11 w-11 shrink-0 items-center justify-center rounded-full bg-[#dbe9fd] text-[#2f80ed]">
            <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3.5 6.5 8.5 6.5 8.5-6.5"/></svg>
          </span>
          <div class="min-w-0">
            <p class="text-sm font-semibold uppercase tracking-wider text-[#2b2d42]">Email</p>
            <a href="mailto:{{# if site.contact.email }}{{ site.contact.email }}{{ else }}hello@example.com{{/ if }}" class="wrap-break-word text-base text-[#1f6fd8] underline-offset-4 hover:underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#1f6fd8]">{{# if site.contact.email }}{{ site.contact.email }}{{ else }}hello@example.com{{/ if }}</a>
          </div>
        </li>
        {{# if site.contact.phone }}
        <li class="flex items-start gap-4">
          <span class="flex h-11 w-11 shrink-0 items-center justify-center rounded-full bg-[#dbe9fd] text-[#2f80ed]">
            <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 4h4l2 5-2.5 1.5a11 11 0 0 0 5 5L15 13l5 2v4a2 2 0 0 1-2 2A16 16 0 0 1 3 6a2 2 0 0 1 2-2"/></svg>
          </span>
          <div class="min-w-0">
            <p class="text-sm font-semibold uppercase tracking-wider text-[#2b2d42]">Phone</p>
            <a href="tel:{{ site.contact.phone }}" class="wrap-break-word text-base text-[#1f6fd8] underline-offset-4 hover:underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#1f6fd8]">{{ site.contact.phone }}</a>
          </div>
        </li>
        {{/ if }}
        {{# if site.contact.address }}
        <li class="flex items-start gap-4">
          <span class="flex h-11 w-11 shrink-0 items-center justify-center rounded-full bg-[#dbe9fd] text-[#2f80ed]">
            <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 21s-7-6.2-7-11.5a7 7 0 0 1 14 0C19 14.8 12 21 12 21Z"/><circle cx="12" cy="9.5" r="2.5"/></svg>
          </span>
          <div class="min-w-0">
            <p class="text-sm font-semibold uppercase tracking-wider text-[#2b2d42]">Address</p>
            <p class="wrap-break-word text-base">{{ site.contact.address }}</p>
          </div>
        </li>
        {{/ if }}
      </ul>
    </div>
    <div class="min-w-0 rounded-3xl bg-white p-6 shadow-[0_14px_40px_rgba(43,45,66,0.10)] sm:p-10">
      <form action="mailto:{{# if site.contact.email }}{{ site.contact.email }}{{ else }}hello@example.com{{/ if }}" method="post" enctype="text/plain" class="grid gap-5 sm:grid-cols-2">
        <div class="min-w-0">
          <label for="nova-name" class="block text-sm font-semibold text-[#2b2d42]">Name</label>
          <input id="nova-name" name="name" type="text" autocomplete="name" required placeholder="Your name" class="mt-2 block min-h-12 w-full rounded-xl border border-[#d6deea] bg-[#f8fafd] px-4 py-3 text-base text-[#2b2d42] placeholder:text-[#7c7f99] focus:border-[#2f80ed] focus:outline-none focus:ring-4 focus:ring-[#2f80ed]/20">
        </div>
        <div class="min-w-0">
          <label for="nova-email" class="block text-sm font-semibold text-[#2b2d42]">Email</label>
          <input id="nova-email" name="email" type="email" autocomplete="email" required placeholder="you@example.com" class="mt-2 block min-h-12 w-full rounded-xl border border-[#d6deea] bg-[#f8fafd] px-4 py-3 text-base text-[#2b2d42] placeholder:text-[#7c7f99] focus:border-[#2f80ed] focus:outline-none focus:ring-4 focus:ring-[#2f80ed]/20">
        </div>
        <div class="min-w-0 sm:col-span-2">
          <label for="nova-message" class="block text-sm font-semibold text-[#2b2d42]">Message</label>
          <textarea id="nova-message" name="message" rows="5" required placeholder="Write your message here" class="mt-2 block w-full rounded-xl border border-[#d6deea] bg-[#f8fafd] px-4 py-3 text-base text-[#2b2d42] placeholder:text-[#7c7f99] focus:border-[#2f80ed] focus:outline-none focus:ring-4 focus:ring-[#2f80ed]/20"></textarea>
        </div>
        <div class="flex flex-wrap items-center gap-4 sm:col-span-2">
          <button type="submit" class="inline-flex min-h-12 cursor-pointer items-center gap-2 rounded-full bg-[#1f6fd8] px-8 py-3 text-base font-semibold text-white shadow-lg shadow-[#2f80ed]/25 transition-colors hover:bg-[#185cb8] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#1f6fd8]">
            Send
            <svg class="h-4 w-4" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7.5 4.5 13 10l-5.5 5.5"/></svg>
          </button>
          <p class="text-sm">This opens your email app with your message ready to send.</p>
        </div>
      </form>
    </div>
  </div>
</section>

</div>
