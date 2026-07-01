<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Moto Morini X-Cape 1000 — Campaña Expectativa</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Bebas+Neue&family=Montserrat:wght@200;300;400;700;900&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --nero: #080808;
    --rosso: #C8102E;
    --oro: #B8973A;
    --bianco: #F0EDE8;
    --grigio: #1A1A1A;
    --grigio-mid: #2E2E2E;
  }

  body {
    background: #0a0a0a;
    font-family: 'Montserrat', sans-serif;
    color: var(--bianco);
    overflow-x: hidden;
  }

  /* ── HEADER NAV ── */
  .studio-nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 48px;
    background: linear-gradient(to bottom, rgba(8,8,8,0.95), transparent);
  }
  .studio-nav .brand {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 13px;
    letter-spacing: 4px;
    color: var(--oro);
    opacity: 0.8;
  }
  .studio-nav .label {
    font-size: 10px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: rgba(240,237,232,0.4);
  }

  /* ── HERO INTRO ── */
  .hero-intro {
    height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
    background: var(--nero);
  }
  .hero-intro::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 60% 50% at 50% 60%, rgba(200,16,46,0.08) 0%, transparent 70%);
  }
  .noise-overlay {
    position: absolute;
    inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.035'/%3E%3C/svg%3E");
    opacity: 0.4;
    pointer-events: none;
  }
  .hero-year {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(120px, 20vw, 280px);
    color: rgba(184,151,58,0.06);
    position: absolute;
    bottom: -20px;
    left: 50%;
    transform: translateX(-50%);
    white-space: nowrap;
    letter-spacing: -5px;
    pointer-events: none;
  }
  .hero-content {
    text-align: center;
    position: relative;
    z-index: 2;
    animation: fadeUp 1.2s ease both;
  }
  .hero-eagle {
    width: 90px;
    margin: 0 auto 32px;
    opacity: 0;
    animation: fadeUp 1s 0.3s ease both;
  }
  .hero-eagle svg { width: 100%; }
  .hero-tagline {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(14px, 1.8vw, 20px);
    font-style: italic;
    letter-spacing: 6px;
    color: var(--oro);
    text-transform: uppercase;
    margin-bottom: 20px;
    opacity: 0;
    animation: fadeUp 1s 0.5s ease both;
  }
  .hero-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(52px, 8vw, 110px);
    line-height: 0.9;
    letter-spacing: 2px;
    color: var(--bianco);
    opacity: 0;
    animation: fadeUp 1s 0.7s ease both;
  }
  .hero-title span { color: var(--rosso); }
  .hero-sub {
    margin-top: 28px;
    font-size: 11px;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: rgba(240,237,232,0.35);
    opacity: 0;
    animation: fadeUp 1s 1s ease both;
  }
  .scroll-hint {
    position: absolute;
    bottom: 40px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    opacity: 0;
    animation: fadeUp 1s 1.4s ease both;
  }
  .scroll-hint span { font-size: 9px; letter-spacing: 4px; color: rgba(240,237,232,0.3); }
  .scroll-line {
    width: 1px; height: 50px;
    background: linear-gradient(to bottom, var(--oro), transparent);
    animation: pulse 2s infinite;
  }

  /* ── SECTION LABEL ── */
  .section-label {
    text-align: center;
    padding: 80px 0 16px;
  }
  .section-label p {
    font-size: 9px;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--oro);
  }
  .section-label h2 {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(28px, 4vw, 48px);
    letter-spacing: 3px;
    color: rgba(240,237,232,0.08);
    margin-top: 4px;
  }

  /* ── PIECES GRID ── */
  .pieces-section {
    padding: 20px 40px 80px;
    max-width: 1400px;
    margin: 0 auto;
  }

  /* ── PIEZA 1: APERTURA NEGRO ── */
  .pieza {
    margin-bottom: 60px;
    position: relative;
  }
  .pieza-tag {
    font-size: 9px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--oro);
    margin-bottom: 12px;
    padding-left: 4px;
    display: flex;
    align-items: center;
    gap: 12px;
  }
  .pieza-tag::before {
    content: '';
    display: block;
    width: 24px; height: 1px;
    background: var(--rosso);
  }

  .card-apertura {
    aspect-ratio: 16/9;
    background: #050505;
    position: relative;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    border: 1px solid rgba(184,151,58,0.08);
  }
  .card-apertura::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 40% 40% at 50% 50%, rgba(200,16,46,0.05) 0%, transparent 70%);
  }
  .apertura-lines {
    position: absolute;
    inset: 0;
    background-image: 
      repeating-linear-gradient(0deg, transparent, transparent 59px, rgba(184,151,58,0.03) 60px),
      repeating-linear-gradient(90deg, transparent, transparent 59px, rgba(184,151,58,0.03) 60px);
  }
  .apertura-content {
    text-align: center;
    position: relative;
    z-index: 2;
  }
  .apertura-eagle {
    margin: 0 auto 32px;
    width: 80px;
    opacity: 0.9;
  }
  .apertura-copy {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(18px, 2.5vw, 32px);
    font-weight: 300;
    font-style: italic;
    line-height: 1.7;
    color: rgba(240,237,232,0.75);
    letter-spacing: 1px;
  }
  .apertura-copy strong {
    display: block;
    font-family: 'Bebas Neue', sans-serif;
    font-style: normal;
    font-size: clamp(28px, 4vw, 54px);
    color: var(--bianco);
    letter-spacing: 4px;
    margin-top: 8px;
    font-weight: 400;
  }
  .apertura-dot {
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--rosso);
    margin: 24px auto 0;
    box-shadow: 0 0 16px rgba(200,16,46,0.6);
  }

  /* ── PIEZA 2: HERITAGE REEL ── */
  .card-heritage {
    aspect-ratio: 9/16;
    max-height: 680px;
    background: var(--grigio);
    position: relative;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    padding: 48px 40px;
    border: 1px solid rgba(184,151,58,0.08);
  }
  .heritage-bg {
    position: absolute;
    inset: 0;
    background: 
      linear-gradient(to top, rgba(8,8,8,0.95) 0%, rgba(8,8,8,0.4) 40%, transparent 70%),
      linear-gradient(135deg, #1a1008 0%, #0d0d0d 50%, #0a0505 100%);
  }
  .heritage-year-big {
    position: absolute;
    top: 30px; right: -10px;
    font-family: 'Bebas Neue', sans-serif;
    font-size: 180px;
    color: rgba(184,151,58,0.05);
    line-height: 1;
    letter-spacing: -4px;
  }
  .heritage-line {
    width: 40px; height: 2px;
    background: var(--rosso);
    margin-bottom: 20px;
  }
  .heritage-label {
    font-size: 9px;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--oro);
    margin-bottom: 12px;
  }
  .heritage-copy {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(22px, 3vw, 36px);
    font-weight: 300;
    line-height: 1.35;
    color: var(--bianco);
  }
  .heritage-copy em {
    color: var(--oro);
    font-style: italic;
  }
  .heritage-sub {
    margin-top: 20px;
    font-size: 10px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: rgba(240,237,232,0.3);
  }
  .heritage-flag {
    display: flex;
    gap: 3px;
    margin-bottom: 20px;
  }
  .flag-bar {
    height: 2px;
    flex: 1;
    border-radius: 2px;
  }

  /* ── DOS COLUMNAS ── */
  .two-col {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
  }

  /* ── PIEZA 3: CLOSE-UP TÉCNICO ── */
  .card-tecnico {
    aspect-ratio: 1/1;
    background: #080808;
    position: relative;
    overflow: hidden;
    display: flex;
    align-items: flex-end;
    padding: 32px;
    border: 1px solid rgba(184,151,58,0.08);
  }
  .tecnico-circle {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    width: 260px; height: 260px;
    border-radius: 50%;
    border: 1px solid rgba(200,16,46,0.12);
    box-shadow: inset 0 0 60px rgba(200,16,46,0.05), 0 0 80px rgba(200,16,46,0.04);
  }
  .tecnico-circle-2 {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    width: 180px; height: 180px;
    border-radius: 50%;
    border: 1px solid rgba(184,151,58,0.08);
  }
  .tecnico-icon {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    text-align: center;
  }
  .tecnico-icon .icon-label {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 60px;
    color: rgba(200,16,46,0.15);
    letter-spacing: 2px;
    line-height: 1;
  }
  .tecnico-icon .icon-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 11px;
    letter-spacing: 6px;
    color: var(--oro);
    text-transform: uppercase;
    margin-top: 4px;
  }
  .tecnico-content { position: relative; z-index: 2; }
  .tecnico-brand {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(28px, 3vw, 42px);
    color: var(--bianco);
    letter-spacing: 3px;
    line-height: 1;
  }
  .tecnico-copy {
    font-size: 10px;
    letter-spacing: 3px;
    color: rgba(240,237,232,0.35);
    text-transform: uppercase;
    margin-top: 6px;
  }
  .tecnico-copy span { color: var(--rosso); }

  /* ── PIEZA 4: TERRITORIO ── */
  .card-territorio {
    aspect-ratio: 1/1;
    background: #0a0a0a;
    position: relative;
    overflow: hidden;
    display: flex;
    align-items: flex-end;
    padding: 32px;
    border: 1px solid rgba(184,151,58,0.08);
  }
  .territorio-mountain {
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(8,8,8,0.9) 0%, rgba(8,8,8,0.2) 50%, rgba(8,8,8,0.7) 100%);
  }
  .territorio-road {
    position: absolute;
    bottom: 0; left: 50%;
    transform: translateX(-50%);
    width: 4px;
    height: 50%;
    background: linear-gradient(to top, rgba(184,151,58,0.4), transparent);
  }
  .territorio-dots {
    position: absolute;
    inset: 0;
    background-image: radial-gradient(circle, rgba(184,151,58,0.06) 1px, transparent 1px);
    background-size: 28px 28px;
  }
  /* Stylized mountain SVG */
  .territorio-svg {
    position: absolute;
    bottom: 30%;
    left: 50%;
    transform: translateX(-50%);
    width: 80%;
    opacity: 0.08;
  }
  .territorio-content {
    position: relative;
    z-index: 2;
  }
  .territorio-eyebrow {
    font-size: 9px;
    letter-spacing: 5px;
    color: var(--oro);
    text-transform: uppercase;
    margin-bottom: 10px;
  }
  .territorio-copy {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(20px, 2.5vw, 30px);
    font-weight: 300;
    line-height: 1.3;
    color: var(--bianco);
    font-style: italic;
  }
  .territorio-copy strong {
    font-style: normal;
    color: var(--rosso);
    font-family: 'Bebas Neue', sans-serif;
    font-size: 1.4em;
    letter-spacing: 2px;
    display: block;
    line-height: 1;
  }

  /* ── PIEZA 5: REEL COTOPAXI ── */
  .card-cotopaxi {
    aspect-ratio: 9/16;
    max-height: 680px;
    background: #0d0d0d;
    position: relative;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 40px 36px;
    border: 1px solid rgba(184,151,58,0.08);
  }
  .cotopaxi-gradient {
    position: absolute;
    inset: 0;
    background: 
      linear-gradient(to top, rgba(8,8,8,1) 0%, rgba(8,8,8,0.5) 35%, rgba(8,8,8,0.1) 60%, rgba(8,8,8,0.7) 100%);
  }
  /* Stylized landscape */
  .cotopaxi-scene {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: flex-end;
  }
  .cotopaxi-mountain-shape {
    position: absolute;
    bottom: 30%;
    left: 50%;
    transform: translateX(-50%);
  }
  .rider-shadow {
    position: absolute;
    bottom: 20%;
    left: 50%;
    transform: translateX(-50%);
    width: 60px;
    opacity: 0.6;
  }
  .cotopaxi-top { position: relative; z-index: 2; }
  .cotopaxi-logo-small {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .cotopaxi-logo-small span {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 13px;
    letter-spacing: 3px;
    color: var(--oro);
  }
  .cotopaxi-bottom { position: relative; z-index: 2; }
  .cotopaxi-years {
    font-size: 10px;
    letter-spacing: 4px;
    color: rgba(184,151,58,0.6);
    text-transform: uppercase;
    margin-bottom: 12px;
  }
  .cotopaxi-headline {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(38px, 5vw, 58px);
    line-height: 0.95;
    letter-spacing: 2px;
    color: var(--bianco);
  }
  .cotopaxi-headline span { color: var(--rosso); display: block; }
  .cotopaxi-sub {
    margin-top: 16px;
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(14px, 1.8vw, 20px);
    font-style: italic;
    color: rgba(240,237,232,0.55);
    line-height: 1.5;
  }
  .cotopaxi-pronto {
    margin-top: 28px;
    display: inline-block;
    border: 1px solid rgba(200,16,46,0.5);
    padding: 8px 20px;
    font-size: 10px;
    letter-spacing: 5px;
    text-transform: uppercase;
    color: var(--rosso);
  }

  /* ── PIEZA 6: CIERRE REVEAL ── */
  .card-reveal {
    aspect-ratio: 16/9;
    background: var(--nero);
    position: relative;
    overflow: hidden;
    display: flex;
    align-items: center;
    border: 1px solid rgba(184,151,58,0.08);
  }
  .reveal-left {
    flex: 1;
    padding: 60px 48px;
    position: relative;
    z-index: 2;
    border-right: 1px solid rgba(184,151,58,0.08);
  }
  .reveal-right {
    flex: 1;
    padding: 60px 48px;
    position: relative;
    z-index: 2;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    height: 100%;
  }
  .reveal-bg {
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 80% 60% at 70% 50%, rgba(200,16,46,0.06) 0%, transparent 60%);
  }
  .reveal-number {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(80px, 12vw, 160px);
    line-height: 1;
    color: rgba(200,16,46,0.08);
    position: absolute;
    right: -10px; top: 50%;
    transform: translateY(-50%);
    letter-spacing: -4px;
    pointer-events: none;
  }
  .reveal-eyebrow {
    font-size: 9px;
    letter-spacing: 5px;
    color: var(--oro);
    text-transform: uppercase;
    margin-bottom: 20px;
  }
  .reveal-headline {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(36px, 4.5vw, 64px);
    line-height: 0.95;
    color: var(--bianco);
    letter-spacing: 2px;
  }
  .reveal-headline .red { color: var(--rosso); }
  .reveal-body {
    margin-top: 20px;
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(14px, 1.5vw, 20px);
    font-style: italic;
    color: rgba(240,237,232,0.5);
    line-height: 1.6;
    max-width: 320px;
  }
  .reveal-date-label {
    font-size: 9px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: rgba(240,237,232,0.3);
    margin-bottom: 8px;
  }
  .reveal-date {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(24px, 3vw, 40px);
    color: var(--oro);
    letter-spacing: 4px;
  }
  .reveal-cta {
    margin-top: 28px;
    display: inline-flex;
    align-items: center;
    gap: 12px;
    font-size: 9px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--bianco);
    border-bottom: 1px solid rgba(200,16,46,0.4);
    padding-bottom: 4px;
  }
  .reveal-cta::after {
    content: '→';
    color: var(--rosso);
  }
  .reveal-hashtags {
    position: absolute;
    bottom: 24px; right: 24px;
    font-size: 9px;
    letter-spacing: 2px;
    color: rgba(240,237,232,0.15);
    text-align: right;
    line-height: 1.8;
  }

  /* ── CAPTION BLOCK ── */
  .caption-block {
    margin-top: 12px;
    display: flex;
    align-items: flex-start;
    gap: 20px;
    padding: 16px 20px;
    border-left: 2px solid var(--rosso);
    background: rgba(200,16,46,0.04);
  }
  .caption-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 32px;
    color: rgba(200,16,46,0.3);
    line-height: 1;
    min-width: 28px;
  }
  .caption-text { flex: 1; }
  .caption-title {
    font-size: 11px;
    letter-spacing: 3px;
    text-transform: uppercase;
    color: var(--oro);
    margin-bottom: 4px;
  }
  .caption-desc {
    font-family: 'Cormorant Garamond', serif;
    font-size: 15px;
    font-style: italic;
    color: rgba(240,237,232,0.5);
    line-height: 1.5;
  }

  /* ── STRATEGY STRIP ── */
  .strategy-strip {
    margin: 80px 40px;
    padding: 48px;
    border: 1px solid rgba(184,151,58,0.12);
    background: rgba(184,151,58,0.02);
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 32px;
  }
  .strategy-item {}
  .strategy-num {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 48px;
    color: rgba(200,16,46,0.2);
    line-height: 1;
    margin-bottom: 8px;
  }
  .strategy-label {
    font-size: 9px;
    letter-spacing: 4px;
    text-transform: uppercase;
    color: var(--oro);
    margin-bottom: 8px;
  }
  .strategy-desc {
    font-family: 'Cormorant Garamond', serif;
    font-size: 15px;
    font-style: italic;
    color: rgba(240,237,232,0.45);
    line-height: 1.5;
  }
  .strategy-divider {
    width: 1px;
    background: rgba(184,151,58,0.1);
    align-self: stretch;
  }

  /* ── FOOTER ── */
  .footer-strip {
    padding: 40px 48px;
    border-top: 1px solid rgba(184,151,58,0.08);
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .footer-brand {
    font-family: 'Bebas Neue', sans-serif;
    font-size: 11px;
    letter-spacing: 4px;
    color: var(--oro);
    opacity: 0.5;
  }
  .footer-copy {
    font-size: 9px;
    letter-spacing: 3px;
    color: rgba(240,237,232,0.15);
    text-transform: uppercase;
  }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes pulse {
    0%, 100% { opacity: 0.4; }
    50% { opacity: 1; }
  }

  /* ── RESPONSIVE ── */
  @media (max-width: 768px) {
    .two-col { grid-template-columns: 1fr; }
    .strategy-strip { grid-template-columns: 1fr 1fr; }
    .card-reveal { flex-direction: column; aspect-ratio: auto; }
    .reveal-right { border-left: none; border-top: 1px solid rgba(184,151,58,0.08); }
    .studio-nav { padding: 16px 24px; }
    .pieces-section { padding: 20px 20px 60px; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav class="studio-nav">
  <span class="brand">MOTO MORINI</span>
  <span class="label">Propuesta Campaña · Expectativa 2026</span>
</nav>

<!-- HERO -->
<section class="hero-intro">
  <div class="noise-overlay"></div>
  <div class="hero-year">1000</div>

  <div class="hero-content">
    <!-- Eagle SVG -->
    <div class="hero-eagle">
      <svg viewBox="0 0 120 80" fill="none" xmlns="http://www.w3.org/2000/svg">
        <!-- Wings -->
        <path d="M60 30 L10 15 L20 35 L5 40 L25 42 L15 55 L35 45 L30 60 L50 48 L55 58 L60 40Z" fill="#B8973A" opacity="0.9"/>
        <path d="M60 30 L110 15 L100 35 L115 40 L95 42 L105 55 L85 45 L90 60 L70 48 L65 58 L60 40Z" fill="#B8973A" opacity="0.9"/>
        <!-- M lettermark -->
        <text x="60" y="38" font-family="Bebas Neue, sans-serif" font-size="22" fill="#C8102E" text-anchor="middle" font-weight="bold">M</text>
      </svg>
    </div>

    <p class="hero-tagline">X-Cape 1000 · Campaña Expectativa</p>
    <h1 class="hero-title">Nacida<br>para <span>pocos.</span><br>Llegó para ti.</h1>
    <p class="hero-sub">Concepto creativo · Etapa 1 · 2 semanas</p>
  </div>

  <div class="scroll-hint">
    <span>Ver piezas</span>
    <div class="scroll-line"></div>
  </div>
</section>


<!-- PIEZAS -->
<div class="pieces-section">

  <!-- PIEZA 1 -->
  <div class="section-label">
    <p>Semana 01 · Día 1</p>
    <h2>APERTURA</h2>
  </div>

  <div class="pieza">
    <div class="pieza-tag">Post de apertura · Feed Instagram / Facebook</div>
    <div class="card-apertura">
      <div class="apertura-lines"></div>
      <div class="apertura-content">
        <!-- Mini eagle -->
        <div class="apertura-eagle">
          <svg viewBox="0 0 120 80" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M60 30 L10 15 L20 35 L5 40 L25 42 L15 55 L35 45 L30 60 L50 48 L55 58 L60 40Z" fill="#B8973A" opacity="0.7"/>
            <path d="M60 30 L110 15 L100 35 L115 40 L95 42 L105 55 L85 45 L90 60 L70 48 L65 58 L60 40Z" fill="#B8973A" opacity="0.7"/>
            <text x="60" y="38" font-family="Arial" font-size="22" fill="#C8102E" text-anchor="middle" font-weight="bold">M</text>
          </svg>
        </div>
        <div class="apertura-copy">
          Hay motos que se compran.<br>
          Y hay motos que se <em>eligen.</em>
          <strong>ALGO VIENE.</strong>
        </div>
        <div class="apertura-dot"></div>
      </div>
    </div>
    <div class="caption-block">
      <div class="caption-num">01</div>
      <div class="caption-text">
        <div class="caption-title">Post de apertura — Pura expectativa</div>
        <div class="caption-desc">Negro absoluto. Solo el águila en dorado. Sin mostrar la moto, sin revelar el modelo. El copy habla a quien ya sabe — y despierta a quien aún no.</div>
      </div>
    </div>
  </div>

  <!-- PIEZA 2 + 3 -->
  <div class="section-label">
    <p>Semana 01 · Días 3 & 5</p>
    <h2>HERENCIA + TÉCNICA</h2>
  </div>

  <div class="pieza">
    <div class="two-col">

      <!-- Heritage Reel -->
      <div>
        <div class="pieza-tag">Reel vertical · Herencia italiana</div>
        <div class="card-heritage">
          <div class="heritage-bg"></div>
          <div class="heritage-year-big">1937</div>
          <div style="position:relative;z-index:2;">
            <div class="heritage-flag">
              <div class="flag-bar" style="background:#009246;"></div>
              <div class="flag-bar" style="background:#F0EDE8;"></div>
              <div class="flag-bar" style="background:#CE2B37;"></div>
            </div>
            <div class="heritage-label">Bologna, Italia · 1937</div>
            <div class="heritage-line"></div>
            <div class="heritage-copy">
              Un hombre decidió<br>
              que la ingeniería<br>
              podía ser <em>perfecta.</em>
              <br><br>
              Ochenta años después,<br>
              esa decisión tiene<br>
              <em>mil centímetros cúbicos.</em>
            </div>
            <div class="heritage-sub">Muy pronto · #MotoMorini</div>
          </div>
        </div>
        <div class="caption-block">
          <div class="caption-num">02</div>
          <div class="caption-text">
            <div class="caption-title">Reel Heritage — Día 3</div>
            <div class="caption-desc">La historia como gancho. El número 1937 como peso visual. Voz en off pausada, casi cinematográfica. Sin mostrar la moto.</div>
          </div>
        </div>
      </div>

      <!-- Técnico Post -->
      <div>
        <div class="pieza-tag">Post cuadrado · Close-up técnico</div>
        <div class="card-tecnico">
          <div class="tecnico-circle"></div>
          <div class="tecnico-circle-2"></div>
          <div class="tecnico-icon">
            <div class="icon-label">BREMBO</div>
            <div class="icon-name">Freni · Italia</div>
          </div>
          <div class="tecnico-content">
            <div class="tecnico-brand">BREMBO</div>
            <div class="tecnico-copy">No negocia. <span>Tampoco nosotros.</span></div>
          </div>
        </div>
        <div class="caption-block">
          <div class="caption-num">03</div>
          <div class="caption-text">
            <div class="caption-title">Post técnico — Día 5</div>
            <div class="caption-desc">Close-up de componentes premium con luz dramática. Serie replicable: Brembo, Kayaba, TFT. Cada pieza habla de obsesión por la calidad.</div>
          </div>
        </div>
      </div>

    </div>
  </div>

  <!-- PIEZA 4 -->
  <div class="section-label">
    <p>Semana 02 · Día 8</p>
    <h2>EL TERRITORIO</h2>
  </div>

  <div class="pieza">
    <div class="two-col">

      <!-- Territorio -->
      <div>
        <div class="pieza-tag">Post cuadrado · Territorio Ecuador</div>
        <div class="card-territorio">
          <div class="territorio-mountain"></div>
          <div class="territorio-dots"></div>
          <div class="territorio-road"></div>
          <!-- Stylized mountain -->
          <svg class="territorio-svg" viewBox="0 0 300 120" fill="none">
            <path d="M0 120 L80 40 L120 70 L150 20 L180 60 L220 30 L300 120Z" fill="rgba(240,237,232,1)"/>
            <path d="M130 20 L150 0 L170 20Z" fill="white"/>
          </svg>
          <div class="territorio-content">
            <div class="territorio-eyebrow">Ecuador · Rutas que esperan</div>
            <div class="territorio-copy">
              Hay rutas que piden<br>
              una moto que<br>
              las merezca.
              <strong>ELLA VIENE.</strong>
            </div>
          </div>
        </div>
        <div class="caption-block">
          <div class="caption-num">04</div>
          <div class="caption-text">
            <div class="caption-title">Post territorio — Día 10</div>
            <div class="caption-desc">El Cotopaxi, Quilotoa, Papallacta. Ecuador como escenario digno. La moto aún no aparece — pero su sombra ya está en la ruta.</div>
          </div>
        </div>
      </div>

      <!-- Cotopaxi Reel -->
      <div>
        <div class="pieza-tag">Reel vertical · El rider de espaldas</div>
        <div class="card-cotopaxi">
          <div class="cotopaxi-gradient"></div>

          <!-- Stylized scene -->
          <svg style="position:absolute;inset:0;width:100%;height:100%;opacity:0.12;" viewBox="0 0 360 640" preserveAspectRatio="xMidYMid slice">
            <path d="M0 640 L80 300 L130 380 L180 200 L230 340 L280 260 L360 640Z" fill="#B8973A"/>
            <path d="M150 200 L180 120 L210 200Z" fill="white" opacity="0.8"/>
            <!-- Road -->
            <path d="M180 640 L160 400 L170 350 L180 320 L190 350 L200 400 Z" fill="#B8973A" opacity="0.4"/>
          </svg>

          <!-- Rider silhouette -->
          <svg style="position:absolute;bottom:28%;left:50%;transform:translateX(-50%);width:50px;opacity:0.5;" viewBox="0 0 60 80">
            <ellipse cx="30" cy="10" rx="8" ry="8" fill="#F0EDE8"/>
            <path d="M22 18 L15 50 L20 50 L25 35 L30 50 L35 35 L40 50 L45 50 L38 18Z" fill="#F0EDE8"/>
            <path d="M15 50 L8 70 L14 70 L20 55Z" fill="#F0EDE8"/>
            <path d="M45 50 L52 70 L46 70 L40 55Z" fill="#F0EDE8"/>
          </svg>

          <div class="cotopaxi-top">
            <div class="cotopaxi-logo-small">
              <svg width="28" height="20" viewBox="0 0 120 80">
                <path d="M60 30 L10 15 L20 35 L5 40 L25 42 L15 55 L35 45 L30 60 L50 48 L55 58 L60 40Z" fill="#B8973A" opacity="0.8"/>
                <path d="M60 30 L110 15 L100 35 L115 40 L95 42 L105 55 L85 45 L90 60 L70 48 L65 58 L60 40Z" fill="#B8973A" opacity="0.8"/>
                <text x="60" y="38" font-family="Arial" font-size="22" fill="#C8102E" text-anchor="middle" font-weight="bold">M</text>
              </svg>
              <span>MOTO MORINI</span>
            </div>
          </div>

          <div class="cotopaxi-bottom">
            <div class="cotopaxi-years">Bologna 1937 · Ecuador 2026</div>
            <div class="cotopaxi-headline">
              Nació en Italia.
              <span>Creció</span>
              en el mundo.
            </div>
            <div class="cotopaxi-sub">
              Setenta años de historia.<br>
              Tu próxima aventura.
            </div>
            <div class="cotopaxi-pronto">Muy pronto</div>
          </div>
        </div>
        <div class="caption-block">
          <div class="caption-num">05</div>
          <div class="caption-text">
            <div class="caption-title">Reel Cotopaxi — Día 8</div>
            <div class="caption-desc">Rider de espaldas. Silueta de adventure contra el volcán. El sonido del motor enciende antes del logo. La pieza más emocional de la campaña.</div>
          </div>
        </div>
      </div>

    </div>
  </div>

  <!-- PIEZA 6: CIERRE -->
  <div class="section-label">
    <p>Semana 02 · Día 14</p>
    <h2>CIERRE EXPECTATIVA</h2>
  </div>

  <div class="pieza">
    <div class="pieza-tag">Post horizontal · Reveal de fecha</div>
    <div class="card-reveal">
      <div class="reveal-bg"></div>
      <div class="reveal-number">1000</div>

      <div class="reveal-left">
        <div class="reveal-eyebrow">Moto Morini · X-Cape Series</div>
        <div class="reveal-headline">
          La espera<br>
          <span class="red">terminó.</span><br>
          La historia<br>
          empieza.
        </div>
        <div class="reveal-body">
          Setenta años de ingeniería italiana. Mil centímetros cúbicos de carácter. Ecuador, prepárate.
        </div>
      </div>

      <div class="reveal-right">
        <div>
          <div class="reveal-date-label">Fecha de lanzamiento</div>
          <div class="reveal-date">JULIO · 2026</div>
          <div class="reveal-cta">Regístrate · WhatsApp</div>
        </div>

        <div class="reveal-hashtags">
          #MotoMorini<br>
          #XCape1000<br>
          #NacidaParaPocos<br>
          #RideFreedom
        </div>
      </div>
    </div>
    <div class="caption-block">
      <div class="caption-num">06</div>
      <div class="caption-text">
        <div class="caption-title">Cierre de expectativa — Día 14</div>
        <div class="caption-desc">Reveal de fecha con call to action a WhatsApp. El "1000" aparece como fantasma detrás — primer guiño explícito al modelo. La entrada a la Etapa 2.</div>
      </div>
    </div>
  </div>

</div>

<!-- STRATEGY STRIP -->
<div class="strategy-strip">
  <div class="strategy-item">
    <div class="strategy-num">01</div>
    <div class="strategy-label">Concepto central</div>
    <div class="strategy-desc">No es para todos. Es para quien elige. Exclusividad sin arrogancia.</div>
  </div>
  <div class="strategy-item">
    <div class="strategy-num">02</div>
    <div class="strategy-label">Tono de voz</div>
    <div class="strategy-desc">Europeo, pausado, cinematográfico. Cormorant + Bebas: elegancia con carácter.</div>
  </div>
  <div class="strategy-item">
    <div class="strategy-num">03</div>
    <div class="strategy-label">Paleta</div>
    <div class="strategy-desc">Negro absoluto. Rojo Morini. Oro italiano. Blanco nieve andino. Sin colores de relleno.</div>
  </div>
  <div class="strategy-item">
    <div class="strategy-num">04</div>
    <div class="strategy-label">Regla de oro</div>
    <div class="strategy-desc">El precio nunca es protagonista. Primero deseo. Luego condiciones. Siempre.</div>
  </div>
</div>

<!-- FOOTER -->
<div class="footer-strip">
  <span class="footer-brand">MOTO MORINI · RIDE FREEDOM</span>
  <span class="footer-copy">Propuesta creativa · Campaña Expectativa X-Cape 1000 · 2026</span>
</div>

</body>
</html>
