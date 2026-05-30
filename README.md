# CodeAlpha_task1
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LENS — Image Gallery</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --cream: #f5f0e8;
  --warm-white: #faf8f4;
  --ink: #1a1612;
  --ink-light: #3d3730;
  --ink-dim: #8c8070;
  --gold: #c9a84c;
  --gold-light: #e8c97a;
  --terracotta: #c4622d;
  --sage: #5a7a5a;
  --dust: #b8a898;
  --shadow: rgba(26,22,18,0.12);
}

html { scroll-behavior: smooth; }

body {
  background: var(--cream);
  color: var(--ink);
  font-family: 'DM Sans', sans-serif;
  min-height: 100vh;
  overflow-x: hidden;
}

/* ── GRAIN OVERLAY ── */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 9999;
  opacity: 0.035;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  background-size: 200px 200px;
}

/* ── HEADER ── */
header {
  padding: 48px 60px 32px;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  border-bottom: 1px solid rgba(26,22,18,0.1);
  animation: fadeDown 0.8s ease both;
}

@keyframes fadeDown {
  from { opacity: 0; transform: translateY(-20px); }
  to   { opacity: 1; transform: translateY(0); }
}

.logo {
  font-family: 'Playfair Display', serif;
  font-size: 42px;
  font-weight: 700;
  letter-spacing: -1px;
  color: var(--ink);
  line-height: 1;
}

.logo span {
  color: var(--gold);
  font-style: italic;
}

.header-meta {
  text-align: right;
}

.header-tagline {
  font-size: 11px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: var(--ink-dim);
  font-weight: 400;
}

.count-badge {
  display: inline-block;
  margin-top: 6px;
  font-size: 11px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--gold);
  font-weight: 500;
}

/* ── FILTERS ── */
.filters-section {
  padding: 28px 60px;
  display: flex;
  align-items: center;
  gap: 32px;
  border-bottom: 1px solid rgba(26,22,18,0.07);
  animation: fadeDown 0.8s 0.1s ease both;
  flex-wrap: wrap;
}

.filters-label {
  font-size: 10px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: var(--ink-dim);
  font-weight: 500;
  flex-shrink: 0;
}

.filter-tabs {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

.filter-tab {
  padding: 7px 18px;
  border: 1px solid rgba(26,22,18,0.2);
  border-radius: 100px;
  background: transparent;
  font-family: 'DM Sans', sans-serif;
  font-size: 13px;
  font-weight: 400;
  color: var(--ink-light);
  cursor: pointer;
  transition: all 0.25s ease;
  letter-spacing: 0.3px;
}

.filter-tab:hover {
  border-color: var(--gold);
  color: var(--gold);
}

.filter-tab.active {
  background: var(--ink);
  border-color: var(--ink);
  color: var(--cream);
}

/* CSS image filters */
.css-filters {
  margin-left: auto;
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

.fx-btn {
  padding: 7px 14px;
  border: 1px solid rgba(26,22,18,0.15);
  border-radius: 6px;
  background: transparent;
  font-family: 'DM Sans', sans-serif;
  font-size: 11px;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: var(--ink-dim);
  cursor: pointer;
  transition: all 0.25s ease;
}

.fx-btn:hover { border-color: var(--terracotta); color: var(--terracotta); }
.fx-btn.active { background: var(--terracotta); border-color: var(--terracotta); color: #fff; }

/* ── GALLERY GRID ── */
.gallery-wrapper {
  padding: 40px 60px 60px;
}

.gallery {
  columns: 3;
  column-gap: 20px;
}

@media (max-width: 1100px) { .gallery { columns: 2; } }
@media (max-width: 680px)  {
  .gallery { columns: 1; }
  header, .filters-section, .gallery-wrapper { padding-left: 20px; padding-right: 20px; }
  .logo { font-size: 30px; }
  .css-filters { margin-left: 0; }
}

.gallery-item {
  break-inside: avoid;
  margin-bottom: 20px;
  position: relative;
  border-radius: 8px;
  overflow: hidden;
  cursor: pointer;
  animation: itemReveal 0.6s ease both;
  transform-origin: center bottom;
}

@keyframes itemReveal {
  from { opacity: 0; transform: scale(0.95) translateY(20px); }
  to   { opacity: 1; transform: scale(1)    translateY(0); }
}

.gallery-item.hidden {
  display: none;
}

.gallery-item img {
  width: 100%;
  display: block;
  transition: transform 0.6s cubic-bezier(0.25, 0.46, 0.45, 0.94);
}

/* Apply CSS visual filters */
.gallery.fx-bw    .gallery-item img { filter: grayscale(1) contrast(1.1); }
.gallery.fx-warm  .gallery-item img { filter: sepia(0.5) saturate(1.3) brightness(1.05); }
.gallery.fx-cool  .gallery-item img { filter: saturate(0.8) hue-rotate(15deg) brightness(1.05); }
.gallery.fx-vivid .gallery-item img { filter: saturate(1.6) contrast(1.1); }

/* Hover overlay */
.gallery-item::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(26,22,18,0.75) 0%, rgba(26,22,18,0.1) 50%, transparent 100%);
  opacity: 0;
  transition: opacity 0.4s ease;
}

.gallery-item:hover::after { opacity: 1; }

.gallery-item:hover img {
  transform: scale(1.06);
}

.item-info {
  position: absolute;
  bottom: 0; left: 0; right: 0;
  padding: 20px 18px 16px;
  z-index: 2;
  transform: translateY(8px);
  opacity: 0;
  transition: all 0.35s ease;
}

.gallery-item:hover .item-info {
  opacity: 1;
  transform: translateY(0);
}

.item-title {
  font-family: 'Playfair Display', serif;
  font-size: 15px;
  color: #fff;
  margin-bottom: 3px;
  font-style: italic;
}

.item-meta {
  font-size: 10px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: rgba(255,255,255,0.6);
}

.item-zoom {
  position: absolute;
  top: 14px; right: 14px;
  width: 36px; height: 36px;
  border-radius: 50%;
  background: rgba(255,255,255,0.15);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255,255,255,0.25);
  display: flex; align-items: center; justify-content: center;
  opacity: 0;
  transform: scale(0.7);
  transition: all 0.3s ease;
  z-index: 3;
  color: #fff;
  font-size: 14px;
}

.gallery-item:hover .item-zoom {
  opacity: 1;
  transform: scale(1);
}

/* ── LIGHTBOX ── */
.lightbox {
  position: fixed;
  inset: 0;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.35s ease;
}

.lightbox.open {
  opacity: 1;
  pointer-events: all;
}

.lb-backdrop {
  position: absolute;
  inset: 0;
  background: rgba(15, 12, 10, 0.93);
  backdrop-filter: blur(12px);
  cursor: zoom-out;
}

.lb-content {
  position: relative;
  z-index: 2;
  max-width: 88vw;
  max-height: 88vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  transform: scale(0.92);
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.lightbox.open .lb-content {
  transform: scale(1);
}

.lb-img-wrap {
  position: relative;
  border-radius: 6px;
  overflow: hidden;
  box-shadow: 0 40px 100px rgba(0,0,0,0.6), 0 0 0 1px rgba(255,255,255,0.06);
}

.lb-img-wrap img {
  display: block;
  max-width: 80vw;
  max-height: 72vh;
  object-fit: contain;
  transition: filter 0.3s ease;
}

/* Apply filter in lightbox too */
.gallery.fx-bw    ~ .lightbox .lb-img-wrap img,
body.fx-bw    .lb-img-wrap img { filter: grayscale(1) contrast(1.1); }
body.fx-warm  .lb-img-wrap img { filter: sepia(0.5) saturate(1.3) brightness(1.05); }
body.fx-cool  .lb-img-wrap img { filter: saturate(0.8) hue-rotate(15deg) brightness(1.05); }
body.fx-vivid .lb-img-wrap img { filter: saturate(1.6) contrast(1.1); }

.lb-caption {
  margin-top: 20px;
  text-align: center;
}

.lb-title {
  font-family: 'Playfair Display', serif;
  font-size: 20px;
  color: #fff;
  font-style: italic;
  margin-bottom: 4px;
}

.lb-sub {
  font-size: 11px;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: rgba(255,255,255,0.4);
}

/* Nav buttons */
.lb-nav {
  position: fixed;
  top: 50%;
  transform: translateY(-50%);
  z-index: 10;
  width: 52px; height: 52px;
  border-radius: 50%;
  border: 1px solid rgba(255,255,255,0.15);
  background: rgba(255,255,255,0.06);
  backdrop-filter: blur(10px);
  color: #fff;
  font-size: 20px;
  cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  transition: all 0.2s ease;
}

.lb-nav:hover {
  background: rgba(201,168,76,0.2);
  border-color: var(--gold);
  color: var(--gold);
}

.lb-prev { left: 24px; }
.lb-next { right: 24px; }

.lb-close {
  position: fixed;
  top: 24px; right: 28px;
  z-index: 10;
  width: 44px; height: 44px;
  border-radius: 50%;
  border: 1px solid rgba(255,255,255,0.15);
  background: rgba(255,255,255,0.06);
  color: #fff;
  font-size: 18px;
  cursor: pointer;
  display: flex; align-items: center; justify-content: center;
  transition: all 0.2s ease;
}

.lb-close:hover {
  background: rgba(196,98,45,0.25);
  border-color: var(--terracotta);
  color: var(--terracotta);
}

/* Counter */
.lb-counter {
  position: fixed;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 6px;
  z-index: 10;
}

.lb-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: rgba(255,255,255,0.25);
  transition: all 0.3s ease;
  cursor: pointer;
}

.lb-dot.active {
  background: var(--gold);
  width: 22px;
  border-radius: 3px;
}

/* ── EMPTY STATE ── */
.empty-state {
  text-align: center;
  padding: 80px 20px;
  display: none;
}

.empty-state.visible { display: block; }

.empty-state p {
  font-family: 'Playfair Display', serif;
  font-size: 22px;
  font-style: italic;
  color: var(--ink-dim);
}

/* ── FOOTER ── */
footer {
  text-align: center;
  padding: 28px;
  border-top: 1px solid rgba(26,22,18,0.08);
  font-size: 11px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--ink-dim);
}
</style>
</head>
<body>

<header>
  <div class="logo">L<span>E</span>NS</div>
  <div class="header-meta">
    <div class="header-tagline">Curated Visual Stories</div>
    <div class="count-badge" id="count-badge">24 Images</div>
  </div>
</header>

<div class="filters-section">
  <span class="filters-label">Category</span>
  <div class="filter-tabs" id="filter-tabs">
    <button class="filter-tab active" data-filter="all">All</button>
    <button class="filter-tab" data-filter="nature">Nature</button>
    <button class="filter-tab" data-filter="architecture">Architecture</button>
    <button class="filter-tab" data-filter="portrait">Portrait</button>
    <button class="filter-tab" data-filter="travel">Travel</button>
    <button class="filter-tab" data-filter="abstract">Abstract</button>
  </div>
  <div class="css-filters">
    <button class="fx-btn active" data-fx="none">Original</button>
    <button class="fx-btn" data-fx="bw">B&W</button>
    <button class="fx-btn" data-fx="warm">Warm</button>
    <button class="fx-btn" data-fx="cool">Cool</button>
    <button class="fx-btn" data-fx="vivid">Vivid</button>
  </div>
</div>

<div class="gallery-wrapper">
  <div class="gallery" id="gallery"></div>
  <div class="empty-state" id="empty-state">
    <p>No images found in this category.</p>
  </div>
</div>

<!-- LIGHTBOX -->
<div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-label="Image viewer">
  <div class="lb-backdrop" id="lb-backdrop"></div>
  <div class="lb-content">
    <div class="lb-img-wrap">
      <img id="lb-img" src="" alt="">
    </div>
    <div class="lb-caption">
      <div class="lb-title" id="lb-title"></div>
      <div class="lb-sub" id="lb-sub"></div>
    </div>
  </div>
  <button class="lb-nav lb-prev" id="lb-prev" aria-label="Previous image">&#8592;</button>
  <button class="lb-nav lb-next" id="lb-next" aria-label="Next image">&#8594;</button>
  <button class="lb-close" id="lb-close" aria-label="Close">&#10005;</button>
  <div class="lb-counter" id="lb-counter"></div>
</div>

<footer>
  &copy; 2026 LENS Gallery &nbsp;·&nbsp; Press ← → to navigate &nbsp;·&nbsp; ESC to close
</footer>

<script>
// ── DATA ──
const images = [
  // Nature
  { id:1,  src:'https://picsum.photos/seed/forest1/800/1100', cat:'nature',       title:'Ancient Forest',      meta:'Nature · Oregon' },
  { id:2,  src:'https://picsum.photos/seed/waterfall2/800/600', cat:'nature',     title:'Cascade Falls',       meta:'Nature · Iceland' },
  { id:3,  src:'https://picsum.photos/seed/mist3/700/900',    cat:'nature',       title:'Morning Mist',        meta:'Nature · Scotland' },
  { id:4,  src:'https://picsum.photos/seed/desert4/800/550',  cat:'nature',       title:'Desert Bloom',        meta:'Nature · Arizona' },

  // Architecture
  { id:5,  src:'https://picsum.photos/seed/arch1/750/1000',   cat:'architecture', title:'Brutalist Form',      meta:'Architecture · Berlin' },
  { id:6,  src:'https://picsum.photos/seed/arch2/800/600',    cat:'architecture', title:'Glass Cathedral',     meta:'Architecture · Tokyo' },
  { id:7,  src:'https://picsum.photos/seed/arch3/700/900',    cat:'architecture', title:'Spiral Staircase',    meta:'Architecture · Paris' },
  { id:8,  src:'https://picsum.photos/seed/arch4/800/550',    cat:'architecture', title:'Concrete Horizon',    meta:'Architecture · São Paulo' },

  // Portrait
  { id:9,  src:'https://picsum.photos/seed/port1/700/900',    cat:'portrait',     title:'Golden Hour',         meta:'Portrait · Morocco' },
  { id:10, src:'https://picsum.photos/seed/port2/800/1000',   cat:'portrait',     title:'Street Light',        meta:'Portrait · New York' },
  { id:11, src:'https://picsum.photos/seed/port3/750/900',    cat:'portrait',     title:'Quiet Moment',        meta:'Portrait · Kyoto' },
  { id:12, src:'https://picsum.photos/seed/port4/700/800',    cat:'portrait',     title:'Dusk',                meta:'Portrait · Cape Town' },

  // Travel
  { id:13, src:'https://picsum.photos/seed/trav1/800/600',    cat:'travel',       title:'Old City Walls',      meta:'Travel · Dubrovnik' },
  { id:14, src:'https://picsum.photos/seed/trav2/700/950',    cat:'travel',       title:'Temple at Dawn',      meta:'Travel · Bali' },
  { id:15, src:'https://picsum.photos/seed/trav3/800/650',    cat:'travel',       title:'Market Day',          meta:'Travel · Marrakech' },
  { id:16, src:'https://picsum.photos/seed/trav4/750/900',    cat:'travel',       title:'Frozen Lake',         meta:'Travel · Finland' },

  // Abstract
  { id:17, src:'https://picsum.photos/seed/abs1/800/800',     cat:'abstract',     title:'Light Refraction',    meta:'Abstract · Study I' },
  { id:18, src:'https://picsum.photos/seed/abs2/700/950',     cat:'abstract',     title:'Chromatic Drift',     meta:'Abstract · Study II' },
  { id:19, src:'https://picsum.photos/seed/abs3/800/600',     cat:'abstract',     title:'Texture No.7',        meta:'Abstract · Study III' },
  { id:20, src:'https://picsum.photos/seed/abs4/750/1000',    cat:'abstract',     title:'Liquid Form',         meta:'Abstract · Study IV' },
  { id:21, src:'https://picsum.photos/seed/abs5/800/700',     cat:'abstract',     title:'Shadow Play',         meta:'Abstract · Study V' },
  { id:22, src:'https://picsum.photos/seed/abs6/700/900',     cat:'abstract',     title:'Neon Residue',        meta:'Abstract · Study VI' },
  { id:23, src:'https://picsum.photos/seed/nat5/800/600',     cat:'nature',       title:'Storm Front',         meta:'Nature · Patagonia' },
  { id:24, src:'https://picsum.photos/seed/trav5/750/1050',   cat:'travel',       title:'Night Passage',       meta:'Travel · Lisbon' },
];

// ── STATE ──
let activeFilter = 'all';
let activeFx     = 'none';
let lbIndex      = 0;
let filteredImages = [...images];

// ── GALLERY RENDER ──
const gallery   = document.getElementById('gallery');
const emptyState = document.getElementById('empty-state');
const countBadge = document.getElementById('count-badge');

function renderGallery() {
  filteredImages = activeFilter === 'all'
    ? [...images]
    : images.filter(img => img.cat === activeFilter);

  gallery.innerHTML = '';
  emptyState.classList.toggle('visible', filteredImages.length === 0);
  countBadge.textContent = `${filteredImages.length} Image${filteredImages.length !== 1 ? 's' : ''}`;

  filteredImages.forEach((img, i) => {
    const item = document.createElement('div');
    item.className = 'gallery-item';
    item.style.animationDelay = `${i * 0.05}s`;
    item.innerHTML = `
      <img src="${img.src}" alt="${img.title}" loading="lazy">
      <div class="item-info">
        <div class="item-title">${img.title}</div>
        <div class="item-meta">${img.meta}</div>
      </div>
      <div class="item-zoom">⤢</div>
    `;
    item.addEventListener('click', () => openLightbox(i));
    gallery.appendChild(item);
  });
}

// ── FILTER TABS ──
document.getElementById('filter-tabs').addEventListener('click', e => {
  const btn = e.target.closest('.filter-tab');
  if (!btn) return;
  document.querySelectorAll('.filter-tab').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  activeFilter = btn.dataset.filter;
  renderGallery();
});

// ── CSS FILTERS ──
document.querySelectorAll('.fx-btn').forEach(btn => {
  btn.addEventListener('click', () => {
    document.querySelectorAll('.fx-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    activeFx = btn.dataset.fx;
    // Remove old fx classes
    gallery.classList.remove('fx-bw','fx-warm','fx-cool','fx-vivid');
    document.body.classList.remove('fx-bw','fx-warm','fx-cool','fx-vivid');
    if (activeFx !== 'none') {
      gallery.classList.add('fx-' + activeFx);
      document.body.classList.add('fx-' + activeFx);
    }
  });
});

// ── LIGHTBOX ──
const lightbox = document.getElementById('lightbox');
const lbImg    = document.getElementById('lb-img');
const lbTitle  = document.getElementById('lb-title');
const lbSub    = document.getElementById('lb-sub');
const lbCounter = document.getElementById('lb-counter');

function openLightbox(index) {
  lbIndex = index;
  updateLightbox();
  lightbox.classList.add('open');
  document.body.style.overflow = 'hidden';
}

function closeLightbox() {
  lightbox.classList.remove('open');
  document.body.style.overflow = '';
}

function updateLightbox() {
  const img = filteredImages[lbIndex];
  lbImg.src = img.src;
  lbImg.alt = img.title;
  lbTitle.textContent = img.title;
  lbSub.textContent   = img.meta;

  // Dots
  lbCounter.innerHTML = '';
  const maxDots = Math.min(filteredImages.length, 12);
  const start   = filteredImages.length > 12
    ? Math.max(0, Math.min(lbIndex - 5, filteredImages.length - 12))
    : 0;

  for (let i = start; i < start + maxDots; i++) {
    const dot = document.createElement('div');
    dot.className = 'lb-dot' + (i === lbIndex ? ' active' : '');
    dot.addEventListener('click', () => { lbIndex = i; updateLightbox(); });
    lbCounter.appendChild(dot);
  }
}

function prevImage() {
  lbIndex = (lbIndex - 1 + filteredImages.length) % filteredImages.length;
  updateLightbox();
}

function nextImage() {
  lbIndex = (lbIndex + 1) % filteredImages.length;
  updateLightbox();
}

document.getElementById('lb-prev').addEventListener('click', prevImage);
document.getElementById('lb-next').addEventListener('click', nextImage);
document.getElementById('lb-close').addEventListener('click', closeLightbox);
document.getElementById('lb-backdrop').addEventListener('click', closeLightbox);

// ── KEYBOARD ──
document.addEventListener('keydown', e => {
  if (!lightbox.classList.contains('open')) return;
  if (e.key === 'ArrowLeft')  prevImage();
  if (e.key === 'ArrowRight') nextImage();
  if (e.key === 'Escape')     closeLightbox();
});

// ── TOUCH SWIPE ──
let touchStartX = 0;
lightbox.addEventListener('touchstart', e => { touchStartX = e.changedTouches[0].clientX; });
lightbox.addEvent
