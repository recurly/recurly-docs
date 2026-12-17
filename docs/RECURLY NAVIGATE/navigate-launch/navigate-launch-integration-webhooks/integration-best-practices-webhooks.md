---
title: 'Integration best practices: Webhooks'
deprecated: false
hidden: true
metadata:
  robots: index
---
<HTMLBlock>{`
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;500;600;700;800;900&display=swap">

<style>
/* HOST-THEME BACKGROUND OVERRIDE */
body { background: #ffffff !important; }

/* GLOBAL CSS IMMUNITY BLOCK */
.rc-guide h1 { border-bottom: none !important; padding-bottom: 0 !important; }
.rc-guide, .rc-guide * { font-family: "Figtree", "Helvetica Neue", Helvetica, arial, sans-serif !important; }
.rc-guide [class^="fa-"],
.rc-guide [class*=" fa-"] { font-family: "Font Awesome 6 Free" !important; }
.rc-guide .fa-brands,
.rc-guide [class*="fa-brands"] { font-family: "Font Awesome 6 Brands" !important; }

/* NAVIGATE MASTER ARMOR */
.rm-Markdown.markdown-body .rc-guide a:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a,
.rc-guide a:link,
.rc-guide a:visited,
.rc-guide a:active {
  color: #008CFF !important;
  text-decoration: none !important;
  text-decoration-line: none !important;
  text-decoration-color: transparent !important;
  text-underline-offset: unset !important;
  border-bottom: 0 !important;
}
.rc-guide a:hover {
  color: #0067BE !important;
  text-decoration: underline !important;
  text-decoration-color: #008CFF !important;
  text-underline-offset: 2px !important;
}

/* FONT AWESOME ICON HELPERS */
.rc-fa-announce { color: #0D0D0B; font-size: 1rem; flex-shrink: 0; }
.rc-fa-dark { color: #FFD706 !important; font-size: 1.3rem; display: block; margin-bottom: 10px; }
.rc-fa-light { color: #0D0D0B; font-size: 1.3rem; display: block; margin-bottom: 10px; }
.rc-fa-section { color: #0D0D0B; font-size: 1rem; }

html { scroll-behavior: smooth; scroll-padding-top: 80px; }
.rc-guide {
  --yellow:     #FFD706;
  --blue:       #008CFF;
  --blue-tint1: #D5EAFF;
  --blue-tint2: #96C8FF;
  --offblack:   #0D0D0B;
  --darkgray:   #32312D;
  --gray:       #807D75;
  --lightgray:  #D1CFC4;
  --brightgray: #F2F1EA;
  --offwhite:   #FCFBF7;
  --warning-fg: #FFD706;
  --warning-bg: #FFFECB;
  --error-fg:   #FF5126;
  --error-bg:   #FFEEE9;
  --success-fg: #5DC32E;
  --success-bg: #EFFAEA;
  --info-fg:    #008CFF;
  --info-bg:    #E5F3FF;
  --launch:     #FF5126;
  font-family: "Figtree", "Helvetica Neue", Helvetica, arial, sans-serif !important;
  color: #32312D !important;
  background: #ffffff;
}
.rc-guide * { box-sizing: border-box; }
.rc-guide code { background: var(--brightgray); color: var(--offblack); padding: 2px 6px; border-radius: 4px; font-size: .85em; font-family: monospace !important; }

/* TOP NAV + WRAP */
.rc-top-nav { padding: 20px 40px 16px; max-width: 1200px; margin: 0 auto; }
.rm-Markdown.markdown-body .rc-guide a.rc-back-link:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-back-link { color: #807D75 !important; font-weight: 700; font-size: .9rem; display: inline-flex; align-items: center; gap: 6px; transition: color .2s; border-bottom: 0 !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-back-link:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-back-link:hover { color: #008CFF !important; }
.rc-content-wrap { max-width: 1200px; margin: 0 auto; padding: 0 40px; }

/* INLINE LINKS */
.rm-Markdown.markdown-body .rc-guide a.rc-inline-link:not([class*="Button"]):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-inline-link { color: #008CFF !important; font-weight: 600; border-bottom: 0 !important; text-decoration: none !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-inline-link:not([class*="Button"]):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-inline-link:hover { color: #0067BE !important; text-decoration: underline !important; text-decoration-color: #008CFF !important; text-underline-offset: 2px !important; }

/* ANNOUNCEMENT BAR (hidden by default; add rc-active to show) */
.rc-announce-bar { display: none; background: #FFD706; color: #0D0D0B; align-items: center; justify-content: space-between; padding: 10px 20px; font-size: .88rem; font-weight: 600; border-radius: 10px; margin-bottom: 16px; gap: 12px; line-height: 1.4; }
.rc-announce-bar.rc-active { display: flex; }
.rc-announce-inner { display: flex; align-items: center; gap: 10px; flex: 1; flex-wrap: wrap; }
.rm-Markdown.markdown-body .rc-guide a.rc-announce-link:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-announce-link { color: #0D0D0B !important; font-weight: 800; white-space: nowrap; padding: 4px 12px; background: rgba(0,0,0,0.10); border-radius: 6px; transition: background 0.2s; border-bottom: 0 !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-announce-link:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-announce-link:hover { background: rgba(0,0,0,0.20); color: #0D0D0B !important; }

/* HERO */
.rc-hero { background: linear-gradient(rgba(13,13,11,0.82), rgba(13,13,11,0.82)), url('https://files.readme.io/7a74d62bff1d532ca5adc49ae3d1c7d39a9703386b62fa98835df5c47a5f84b1-Topo_for_Black_Background_2.png') no-repeat center center; background-color: var(--offblack); background-size: cover; color: #fff; padding: 48px 40px 44px; text-align: center; border-radius: 16px; margin-bottom: 0; }
.rc-lp-pillar-tag { display: inline-flex; align-items: center; gap: 7px; background: rgba(255,81,38,0.20); border: 1px solid rgba(255,81,38,0.45); color: #FF5126; font-size: .75rem; font-weight: 800; letter-spacing: 1px; text-transform: uppercase; padding: 6px 14px; border-radius: 20px; margin-bottom: 20px; }
.rc-lp-pillar-tag img { width: 13px; height: 13px; object-fit: contain; }
.rc-lp-hero-title { text-align: center; margin: 0 0 14px; }
.rc-lp-hero-title h1 { font-size: 2.4rem; font-weight: 800; line-height: 1.15; color: var(--offwhite); margin: 0; }
.rc-hero > p { font-size: 1rem; opacity: .85; max-width: 640px; margin: 0 auto; color: var(--lightgray); line-height: 1.6; }

/* NAVIGATION MENU */
details.rc-sticky-nav-wrap { position: relative; z-index: 1; background-color: #FF5126; box-shadow: 0 4px 12px rgba(0,0,0,0.08); margin: 24px 0 48px 0; border-radius: 12px; border: 1px solid rgba(0,0,0,0.08); overflow: hidden; }
details.rc-sticky-nav-wrap > summary { list-style: none; display: flex; align-items: center; padding: 15px 24px; cursor: pointer; user-select: none; }
details.rc-sticky-nav-wrap > summary::-webkit-details-marker { display: none; }
details.rc-sticky-nav-wrap > summary::marker { display: none; }
.rc-nav-toggle-label { display: inline-flex; align-items: center; gap: 8px; font-weight: 800; font-size: .88rem; letter-spacing: 0.6px; text-transform: uppercase; color: var(--offblack); }
.rc-nav-chevron { font-size: .72rem; color: var(--offblack); opacity: 0.55; line-height: 1; transition: transform 0.25s ease; }
details.rc-sticky-nav-wrap[open] .rc-nav-chevron { transform: rotate(180deg); }
.rc-nav-drawer { display: grid; grid-template-rows: 0fr; transition: grid-template-rows 0.3s ease; }
details.rc-sticky-nav-wrap[open] .rc-nav-drawer { grid-template-rows: 1fr; }
.rc-nav-drawer-inner { overflow: hidden; border-top: 1px solid rgba(0,0,0,0.10); }
.rc-nav-links { display: flex; flex-wrap: wrap; gap: 6px 4px; padding: 12px 20px 18px; }
.rm-Markdown.markdown-body .rc-guide a.rc-sticky-link:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-sticky-link { color: #0D0D0B !important; font-weight: 700; font-size: .83rem; letter-spacing: 0.4px; text-transform: uppercase; padding: 7px 14px; border-radius: 7px; transition: all .18s; white-space: nowrap; display: inline-flex; align-items: center; gap: 6px; border-bottom: 0 !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-sticky-link:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-sticky-link:hover { background: rgba(0,0,0,0.10); color: #0D0D0B !important; text-decoration: none !important; }
.rc-sticky-link img { width: 15px; height: 15px; object-fit: contain; }
.rc-step-badge { display: inline-flex; align-items: center; justify-content: center; width: 20px; height: 20px; border-radius: 50%; background: var(--offblack); color: var(--yellow); font-size: .65rem; font-weight: 800; flex-shrink: 0; line-height: 1; }
.rm-Markdown.markdown-body .rc-guide a.rc-sticky-link-active:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-sticky-link-active { font-weight: 800; color: #0D0D0B !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-sticky-link-active:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-sticky-link-active:hover { background: rgba(0,0,0,0.10); color: #0D0D0B !important; }

/* CONTENT SECTIONS */
.rc-lp-section { margin-bottom: 48px; }
.rc-lp-section h2 { font-size: 1.5rem; font-weight: 800; margin: 0 0 20px; color: var(--offblack); display: flex; align-items: center; gap: 12px; }
.rc-lp-section h2::after { content: ""; flex-grow: 1; height: 1px; background: var(--lightgray); }
.rc-lp-section p { font-size: .95rem; line-height: 1.65; color: var(--darkgray); margin: 0 0 16px; }

/* CALLOUTS */
.rc-callout { border-radius: 10px; padding: 16px 20px; margin: 20px 0; display: flex; gap: 14px; align-items: flex-start; }
.rc-callout + .rc-callout { margin-top: 12px; }
.rc-callout-icon { font-size: 1.1rem; line-height: 1.4; flex-shrink: 0; }
.rc-callout-body { flex: 1; }
.rc-callout-body > strong { font-size: .88rem; font-weight: 800; display: block; margin-bottom: 4px; }
.rc-callout-body p { font-size: .9rem; line-height: 1.55; margin: 0; color: var(--darkgray); }
.rc-callout-tip { background: var(--brightgray); border-left: 4px solid var(--offblack); }
.rc-callout-tip .rc-callout-body > strong { color: var(--offblack); }
.rc-callout-warning { background: rgba(255,215,6,0.12); border-left: 4px solid var(--yellow); }
.rc-callout-warning .rc-callout-body > strong { color: var(--darkgray); }
.rc-callout-caution { background: var(--warning-bg); border-left: 4px solid var(--warning-fg); }
.rc-callout-caution .rc-callout-body > strong { color: var(--darkgray); }

/* STEPS */
.rc-steps { display: flex; flex-direction: column; gap: 0; margin: 20px 0 0; }
.rc-step { display: grid; grid-template-columns: 40px 1fr; gap: 16px; align-items: flex-start; padding: 18px 0; border-bottom: 1px solid var(--brightgray); }
.rc-step:last-child { border-bottom: none; }
.rc-step-num { width: 36px; height: 36px; border-radius: 50%; background: var(--offblack); color: var(--yellow); display: flex; align-items: center; justify-content: center; font-size: .85rem; font-weight: 800; flex-shrink: 0; margin-top: 2px; }
.rc-step-num-q { width: 36px; height: 36px; border-radius: 50%; background: #FF5126; color: var(--offblack); display: flex; align-items: center; justify-content: center; font-size: .85rem; font-weight: 800; flex-shrink: 0; margin-top: 2px; }
.rc-step-content h4 { font-size: 1.02rem; font-weight: 800; color: var(--offblack); margin: 0 0 6px; line-height: 1.3; }
.rc-step-content p { font-size: .92rem; color: var(--gray); line-height: 1.6; margin: 0; }
.rc-step-content strong { color: var(--darkgray); }

/* CARD GRIDS */
.rc-card-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin: 0 0 32px; }
.rc-card-grid-3col { grid-template-columns: 1fr 1fr 1fr; }
.rc-feature-card { background: var(--offwhite); border: 1px solid var(--lightgray); border-radius: 12px; padding: 22px; display: flex; flex-direction: column; gap: 8px; transition: all .2s ease; }
.rc-feature-card:hover { border-color: #FF5126; box-shadow: 0 4px 16px rgba(255,81,38,0.15); transform: translateY(-2px); }
.rc-feature-icon { font-size: 1.4rem; line-height: 1; color: var(--offblack); }
.rc-feature-card h4 { font-size: .98rem; font-weight: 800; color: var(--offblack); margin: 0; }
.rc-feature-card p { font-size: .88rem; color: var(--gray); line-height: 1.55; margin: 0; flex-grow: 1; }
.rc-feature-tag { display: inline-block; margin-top: 4px; padding: 3px 10px; border-radius: 20px; font-size: .7rem; font-weight: 700; letter-spacing: .5px; background: var(--offblack); color: var(--yellow); width: fit-content; }

/* ACCENT CARDS */
.rc-accent-card { background: var(--offwhite); border: 1px solid var(--lightgray); border-radius: 12px; padding: 24px 28px; margin: 20px 0; }
.rc-accent-card.rc-accent-launch { border-left: 4px solid #FF5126; }
.rc-accent-card h4 { font-size: 1rem; font-weight: 800; color: var(--offblack); margin: 0 0 12px; }
.rc-accent-card p { font-size: .92rem; color: var(--darkgray); line-height: 1.65; margin: 0 0 10px; }
.rc-accent-card ul { font-size: .9rem; color: var(--gray); line-height: 1.75; padding-left: 20px; margin: 0; }
.rc-accent-card ul li { margin-bottom: 4px; }
.rc-accent-card ul li strong { color: var(--darkgray); }

/* STAT STRIP */
.rc-stat-strip { display: grid; grid-template-columns: repeat(3, 1fr); background: var(--offwhite); border: 1px solid var(--lightgray); border-radius: 12px; overflow: hidden; margin: 0 0 32px; }
.rc-stat-tile { padding: 24px 20px; text-align: center; }
.rc-stat-tile + .rc-stat-tile { border-left: 1px solid var(--lightgray); }
.rc-stat-tile-num { font-size: 2rem; font-weight: 800; color: #FF5126; line-height: 1; margin-bottom: 4px; }
.rc-stat-tile-label { font-size: .7rem; font-weight: 700; letter-spacing: .8px; text-transform: uppercase; color: var(--gray); margin-bottom: 10px; }
.rc-stat-tile-context { font-size: .8rem; color: var(--darkgray); line-height: 1.5; padding-top: 10px; border-top: 1px solid var(--brightgray); }

/* CHECKLIST (pure CSS) */
.rc-checklist { background: var(--offwhite); border: 1px solid var(--lightgray); border-radius: 12px; overflow: hidden; margin: 20px 0 32px; }
.rc-checklist-header { padding: 14px 22px; background: var(--offblack); display: flex; align-items: center; gap: 10px; }
.rc-checklist-header i { color: #FFD706 !important; font-size: 1rem; }
.rc-checklist-header h4 { font-size: .82rem; font-weight: 700; text-transform: uppercase; letter-spacing: .8px; color: #FFD706 !important; margin: 0; }
.rc-checklist-item { padding: 14px 22px; border-bottom: 1px solid var(--brightgray); display: flex; align-items: flex-start; gap: 14px; transition: background .15s; cursor: pointer; }
.rc-checklist-item:last-of-type { border-bottom: none; }
.rc-checklist-item:hover { background: var(--brightgray); }
.rc-checklist-item input[type="checkbox"] { position: absolute; opacity: 0; width: 0; height: 0; pointer-events: none; }
.rc-checkbox-box { width: 22px; height: 22px; border-radius: 6px; border: 2px solid var(--lightgray); flex-shrink: 0; background: #fff; display: flex; align-items: center; justify-content: center; transition: all .18s; margin-top: 1px; }
.rc-checklist-item input[type="checkbox"]:checked + .rc-checkbox-box { background: var(--offblack); border-color: var(--offblack); }
.rc-checklist-item input[type="checkbox"]:checked + .rc-checkbox-box::after { content: '✓'; color: var(--yellow); font-size: .75rem; font-weight: 800; line-height: 1; }
.rc-checklist-item input[type="checkbox"]:checked ~ .rc-checklist-text strong { text-decoration: line-through; color: var(--gray); }
.rc-checklist-item:has(input[type="checkbox"]:checked) { background: var(--success-bg); }
.rc-checklist-text { flex: 1; }
.rc-checklist-text strong { font-size: .9rem; font-weight: 700; color: var(--offblack); display: block; margin-bottom: 2px; transition: color .18s; }
.rc-checklist-text span { font-size: .82rem; color: var(--gray); line-height: 1.45; display: block; }
.rc-checklist-footer { padding: 10px 22px; background: var(--brightgray); border-top: 1px solid var(--lightgray); font-size: .78rem; color: var(--gray); font-weight: 600; }

/* FIELD REFERENCE TABLE */
.rc-field-table { width: 100%; border-collapse: separate !important; border-spacing: 0 !important; font-size: .88rem; margin: 16px 0 24px; border: 1px solid var(--lightgray); border-radius: 10px; overflow: hidden; }
.rc-field-table th { background: #0D0D0B !important; color: #FCFBF7 !important; font-weight: 700; text-align: left; padding: 10px 16px; border: 0 !important; }
.rc-field-table td { padding: 10px 16px; background: var(--offwhite) !important; color: #32312D !important; border: 0 !important; border-bottom: 1px solid var(--lightgray) !important; vertical-align: top; line-height: 1.5; }
.rc-field-table tr:last-child td { border-bottom: 0 !important; }
.rc-field-table td:first-child { font-weight: 700; color: #0D0D0B !important; width: 26%; }

/* TOC CARDS */
.rc-toc-list { display: flex; flex-direction: column; gap: 10px; margin: 0 0 32px; }
.rm-Markdown.markdown-body .rc-guide a.rc-toc-card:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-toc-card { display: grid; grid-template-columns: 44px 1fr 32px; align-items: center; gap: 16px; background: var(--offwhite); border: 1px solid #D1CFC4; border-bottom: 1px solid #D1CFC4 !important; border-radius: 12px; padding: 18px 22px; transition: all .2s ease; color: #0D0D0B !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-toc-card:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-toc-card:hover { border-color: #FF5126; border-bottom: 1px solid #FF5126 !important; box-shadow: 0 4px 14px rgba(255,81,38,0.12); transform: translateX(3px); text-decoration: none !important; }
.rc-toc-num { width: 36px; height: 36px; border-radius: 50%; background: var(--offblack); color: var(--yellow); display: flex; align-items: center; justify-content: center; font-size: .85rem; font-weight: 800; flex-shrink: 0; }
.rc-toc-body h4 { font-size: .98rem; font-weight: 800; color: #0D0D0B !important; margin: 0 0 4px; }
.rc-toc-body p { font-size: .88rem; color: #807D75 !important; line-height: 1.5; margin: 0; }
.rc-toc-arrow { font-size: 1.1rem; color: #D1CFC4 !important; text-align: right; transition: color .2s; }
.rc-guide a.rc-toc-card:hover .rc-toc-arrow { color: #FF5126 !important; }

/* QUIZ + REFLECTION */
.rc-quiz-card { background: var(--offwhite); border: 1px solid var(--lightgray); border-radius: 14px; overflow: hidden; padding: 22px 24px; margin: 20px 0; }
.rc-quiz-label { display: inline-block; background: var(--offblack); color: #FFD706 !important; font-size: .72rem; font-weight: 800; text-transform: uppercase; letter-spacing: .6px; padding: 3px 8px; border-radius: 5px; margin-bottom: 10px; }
.rc-quiz-q { font-size: 1rem; font-weight: 800; color: var(--offblack); margin: 0 0 16px; line-height: 1.45; }
.rc-quiz-options { display: flex; flex-direction: column; gap: 8px; margin-bottom: 16px; }
.rc-quiz-option { display: flex; align-items: center; gap: 10px; padding: 10px 14px; border-radius: 8px; border: 1px solid var(--lightgray); background: #fff; cursor: pointer; transition: all .18s; }
.rc-quiz-option input[type="radio"] { position: absolute; opacity: 0; width: 0; height: 0; pointer-events: none; }
.rc-radio-dot { width: 16px; height: 16px; border-radius: 50%; border: 2px solid var(--lightgray); flex-shrink: 0; background: #fff; transition: all .18s; }
.rc-quiz-option:has(input[type="radio"]:checked) .rc-radio-dot { background: var(--offblack); border-color: var(--offblack); }
.rc-option-text { font-size: .9rem; color: var(--darkgray); line-height: 1.4; }
.rc-quiz-option.rc-quiz-correct:has(input[type="radio"]:checked) { background: var(--success-bg); border-color: var(--success-fg); }
.rc-quiz-option:not(.rc-quiz-correct):has(input[type="radio"]:checked) { background: var(--error-bg); border-color: var(--error-fg); }
details.rc-quiz-reveal > summary::-webkit-details-marker { display: none; }
details.rc-quiz-reveal > summary::marker { display: none; }
details.rc-quiz-reveal > summary::before { content: "▶"; font-size: .58rem; display: inline-block; transition: transform .2s; margin-right: 6px; }
details.rc-quiz-reveal[open] > summary::before { transform: rotate(90deg); }
details.rc-quiz-reveal > summary { font-size: .82rem; font-weight: 700; color: var(--gray); cursor: pointer; user-select: none; display: inline-flex; align-items: center; list-style: none; }
.rc-quiz-answer { margin-top: 10px; background: var(--brightgray); border-radius: 8px; padding: 12px 16px; font-size: .88rem; color: var(--darkgray); line-height: 1.55; }
.rc-quiz-answer strong { color: var(--offblack); }
.rc-reflect-card { background: var(--offwhite); border: 1px solid var(--lightgray); border-left: 4px solid var(--yellow); border-radius: 14px; padding: 24px 28px; margin: 20px 0; }
.rc-reflect-label { display: inline-block; background: #FFD706; color: #0D0D0B !important; font-size: .72rem; font-weight: 800; text-transform: uppercase; letter-spacing: .6px; padding: 3px 10px; border-radius: 5px; margin-bottom: 12px; }
.rc-reflect-card h4 { font-size: 1rem; font-weight: 800; color: var(--offblack); margin: 0 0 10px; line-height: 1.4; }
.rc-reflect-card p { font-size: .9rem; color: var(--gray); line-height: 1.6; margin: 0; }

/* PATH NAVIGATION */
.rc-lp-nav { display: flex; align-items: center; justify-content: space-between; gap: 16px; margin: 40px 0 16px; flex-wrap: wrap; }
.rc-lp-nav-indicator { font-size: .8rem; font-weight: 600; color: #807D75; letter-spacing: .5px; white-space: nowrap !important; flex-shrink: 0; }
.rm-Markdown.markdown-body .rc-guide a.rc-btn-prev:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-btn-prev { background: transparent; color: #0D0D0B !important; text-decoration: none !important; padding: 13px 24px; border-radius: 10px; font-weight: 700; font-size: .9rem; display: inline-flex; align-items: center; gap: 8px; border: 2px solid #D1CFC4 !important; border-bottom: 2px solid #D1CFC4 !important; transition: all .2s; white-space: nowrap !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-btn-prev:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-btn-prev:hover { border: 2px solid #0D0D0B !important; border-bottom: 2px solid #0D0D0B !important; color: #0D0D0B !important; text-decoration: none !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-btn-path:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-btn-path { background: #FFD706; color: #0D0D0B !important; text-decoration: none !important; padding: 13px 28px; border-radius: 10px; font-weight: 800; font-size: .95rem; display: inline-flex; align-items: center; gap: 8px; transition: all .2s; border: 2px solid #FFD706 !important; border-bottom: 2px solid #FFD706 !important; white-space: nowrap !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-btn-path:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-btn-path:hover { background: transparent !important; color: #0D0D0B !important; border: 2px solid #FFD706 !important; border-bottom: 2px solid #FFD706 !important; text-decoration: none !important; }
.rc-btn-start { background: var(--brightgray); color: var(--gray); padding: 13px 24px; border-radius: 10px; font-weight: 700; font-size: .9rem; border: 2px solid var(--lightgray); cursor: default; display: inline-flex; align-items: center; white-space: nowrap !important; }
.rc-btn-complete { background: var(--brightgray); color: #0D0D0B !important; padding: 13px 24px; border-radius: 10px; font-weight: 700; font-size: .9rem; display: inline-flex; align-items: center; gap: 8px; border: 2px solid var(--yellow); cursor: default; user-select: none; white-space: nowrap !important; }

/* CONTINUE YOUR JOURNEY */
.rc-next-steps { margin: 40px 0 0; }
.rc-next-steps h3 { font-size: .78rem; font-weight: 700; text-transform: uppercase; letter-spacing: .9px; color: var(--gray); margin: 0 0 16px; display: flex; align-items: center; gap: 8px; }
.rc-next-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 14px; }
.rm-Markdown.markdown-body .rc-guide a.rc-next-card:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-next-card { background: var(--offwhite); border: 1px solid #D1CFC4; border-bottom: 1px solid #D1CFC4 !important; border-radius: 12px; padding: 20px; display: flex; flex-direction: column; gap: 8px; transition: all .2s ease; color: #0D0D0B !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-next-card:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-next-card:hover { border-color: #FF5126; border-bottom: 1px solid #FF5126 !important; box-shadow: 0 4px 16px rgba(255,81,38,0.15); transform: translateY(-2px); text-decoration: none !important; }
.rc-next-card-tag { font-size: .68rem; font-weight: 700; text-transform: uppercase; letter-spacing: .8px; color: #FF5126 !important; margin-bottom: 2px; }
.rc-next-card-icon { font-size: 1.3rem; line-height: 1; color: #0D0D0B !important; }
.rc-next-card h4 { font-size: .95rem; font-weight: 800; color: #0D0D0B !important; margin: 0; line-height: 1.3; }
.rc-next-card p { font-size: .85rem; color: #807D75 !important; line-height: 1.5; margin: 0; flex-grow: 1; }
.rc-next-card-arrow { font-size: .82rem; font-weight: 700; color: #008CFF !important; margin-top: 4px; }

/* RESOURCES */
.rc-resources { background: var(--brightgray); border-left: 4px solid #FF5126; border-radius: 10px; padding: 20px 24px; margin: 32px 0 0; }
.rc-resources h3 { font-size: .75rem; font-weight: 700; text-transform: uppercase; letter-spacing: .9px; color: var(--gray); margin: 0 0 12px; display: flex; align-items: center; gap: 8px; }
.rc-resource-links { display: flex; flex-wrap: wrap; gap: 4px 20px; }
.rm-Markdown.markdown-body .rc-guide a.rc-resource-link:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-resource-link { color: #807D75 !important; text-decoration: underline !important; text-underline-offset: 3px; text-decoration-color: #D1CFC4 !important; font-weight: 500; font-size: .88rem; transition: all .18s; display: inline-flex; align-items: center; gap: 6px; border-bottom: 0 !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-resource-link:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-resource-link:hover { color: #0D0D0B !important; text-decoration: underline !important; text-underline-offset: 3px; text-decoration-color: #FF5126 !important; }
.rc-resource-group { margin-bottom: 16px; }
.rc-resource-group:last-child { margin-bottom: 0; }
.rc-resource-group-label { font-size: .72rem; font-weight: 800; text-transform: uppercase; letter-spacing: .7px; color: var(--lightgray); margin: 0 0 6px; display: block; }

/* FOOTER */
.rc-footer-nav { border-top: 1px solid var(--lightgray); padding-top: 40px; margin-top: 48px; padding-bottom: 48px; }
.rc-footer-links { display: flex; flex-direction: column; gap: 16px; }
.rc-footer-section { display: flex; flex-wrap: wrap; align-items: center; gap: 8px 24px; }
.rc-footer-label { font-weight: 800; font-size: .75rem; text-transform: uppercase; letter-spacing: .8px; color: var(--darkgray); background: var(--brightgray); padding: 4px 10px; border-radius: 6px; margin-right: 4px; }
.rm-Markdown.markdown-body .rc-guide a.rc-footer-link:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
.rc-guide a.rc-footer-link { color: #807D75 !important; text-decoration: none !important; font-weight: 600; font-size: .88rem; transition: color .2s ease; display: inline-flex; align-items: center; gap: 6px; border-bottom: 0 !important; }
.rm-Markdown.markdown-body .rc-guide a.rc-footer-link:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn):hover,
.rc-guide a.rc-footer-link:hover { color: #008CFF !important; }
.rc-footer-link img { width: 14px; height: 14px; object-fit: contain; opacity: 0.5; transition: opacity .2s ease; }
.rc-footer-link:hover img { opacity: 1; }
.rc-footer-utility { display: flex; flex-wrap: wrap; gap: 24px; margin-top: 16px; padding-top: 24px; border-top: 1px solid var(--brightgray); }

/* RESPONSIVE */
@media(max-width:1300px) {
  .rc-lp-nav { justify-content: center !important; gap: 12px; }
  .rc-lp-nav-indicator { width: 100% !important; text-align: center; }
}
@media(max-width:768px){
  .rc-content-wrap { padding: 0 20px; }
  .rc-top-nav { padding: 16px 20px; }
  .rc-hero { padding: 36px 20px 36px; }
  .rc-lp-hero-title h1 { font-size: 1.8rem; }
  .rc-card-grid, .rc-card-grid.rc-card-grid-3col { grid-template-columns: 1fr; }
  .rc-stat-strip { grid-template-columns: 1fr; }
  .rc-stat-tile + .rc-stat-tile { border-left: 0; border-top: 1px solid var(--lightgray); }
  .rc-next-grid { grid-template-columns: 1fr; }
  .rc-lp-nav { flex-wrap: wrap; justify-content: center; }
  .rc-lp-nav-indicator { width: 100%; text-align: center; }
  .rm-Markdown.markdown-body .rc-guide a.rc-btn-prev:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
  .rc-guide a.rc-btn-prev,
  .rm-Markdown.markdown-body .rc-guide a.rc-btn-path:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
  .rc-guide a.rc-btn-path,
  .rc-btn-start,
  .rc-btn-complete { padding: 10px 16px !important; font-size: 0.82rem !important; }
  .rm-Markdown.markdown-body .rc-guide a.rc-toc-card:not([class*="Button"]):not(.rp-anchor):not(.rp-toc-pill):not(.rp-btn),
  .rc-guide a.rc-toc-card { grid-template-columns: 36px 1fr 24px; padding: 14px 16px; }
  .rc-field-table { font-size: .8rem; }
}
</style>

<div class="rc-guide">
  <div class="rc-top-nav">
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch" class="rc-back-link">← Back to Launch</a>
  </div>

  <div class="rc-content-wrap">

    <div class="rc-announce-bar">
      <div class="rc-announce-inner">
        <i class="fa-regular fa-calendar-days rc-fa-announce"></i>
        <strong>Upcoming:</strong> Join our CSMs for a live session.
        <a href="https://navigate.recurly.com/global-office-hours/" target="_blank" rel="noopener noreferrer" class="rc-announce-link">Register now →</a>
      </div>
    </div>

    <div class="rc-hero">
    <div class="rc-lp-pillar-tag">
      <img src="https://files.readme.io/b6c93b0c856b23bcb18d1c1f5106eb9c83d23d9b505dc37e5ce9ea0d8dcfe89b-Launch-icon-white.png" alt="Launch"> Launch · Integration best practices
    </div>
      <div class="rc-lp-hero-title"><h1>Webhooks</h1></div>
      <p>Reply fast, verify the sender and the facts, and keep your systems correct when webhooks repeat or arrive late.</p>
    </div>

<details class="rc-sticky-nav-wrap" open>
  <summary>
    <span class="rc-nav-toggle-label">Navigation Menu <i class="fa-solid fa-chevron-up rc-nav-chevron"></i></span>
  </summary>
  <div class="rc-nav-drawer"><div class="rc-nav-drawer-inner"><div class="rc-nav-links">
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-home" class="rc-sticky-link"><img src="https://files.readme.io/105d407afb9e682bd60fbc60587b3da1cfb3d09be95148d71529b20fb286aadf-Home_icon_2.png" alt=""> Navigate Home</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration" class="rc-sticky-link">Overview</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-webhooks" class="rc-sticky-link rc-sticky-link-active"><img src="https://files.readme.io/070e914d23dead09604d5f96b8769c88b8aae704ebd4505415e5854011030110-Black_Navigate_Home_Pin_1.png" alt=""> Webhooks</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-api" class="rc-sticky-link"><span class="rc-step-badge">2</span> API efficiency</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-purchases" class="rc-sticky-link"><span class="rc-step-badge">3</span> Purchases and changes</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-exports" class="rc-sticky-link"><span class="rc-step-badge">4</span> Automated Exports</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-recurly-js" class="rc-sticky-link"><span class="rc-step-badge">5</span> Recurly.js</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-wallet" class="rc-sticky-link"><span class="rc-step-badge">6</span> Subscriber Wallet</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-3ds" class="rc-sticky-link"><span class="rc-step-badge">7</span> 3D Secure</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-testing-lifecycle" class="rc-sticky-link"><span class="rc-step-badge">8</span> Testing: lifecycle</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-testing-systems" class="rc-sticky-link"><span class="rc-step-badge">9</span> Testing: systems</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-review" class="rc-sticky-link"><span class="rc-step-badge">10</span> Review &amp; resources</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration" class="rc-sticky-link"><img src="https://files.readme.io/8e6d7690e1683e5627378d61ec2a127d950fa23c8eeb18b7ef0c6511dc927d45-Return_icon.png" alt=""> Back to Path Start</a>
  </div></div></div>
</details>

<div class="rc-lp-section">
<p>Webhooks tell your system when something changes in Recurly. Treat each one as an alert, not as the source of truth, because Recurly can send the same webhook twice, late, or out of order.</p>
<p>Recurly's own guidance is that a webhook payload is lightweight: it carries the event type, the object context and identifiers. Your endpoint needs to reply fast and then confirm the facts through the API.</p>
</div>

<div class="rc-lp-section">
<h2><i class="fa-solid fa-list rc-fa-section"></i> Know what you can subscribe to</h2>
<p>Each endpoint subscribes only to the events it needs. Recurly groups notifications into these categories, and you can add up to <strong>10 endpoints per site</strong>.</p>
<div class="rc-accent-card rc-accent-launch">
  <h4>Notification categories</h4>
  <ul><li><strong>Customer and billing:</strong> account, subscription, prerenewal, usage and gift card</li><li><strong>Invoices and payments:</strong> invoice, charge invoice, credit invoice, payment and credit payment</li><li><strong>Recovery and catalog:</strong> dunning events, item and external subscription</li></ul>
</div>
<p>Split endpoints by job. For example, send billing events to your provisioning service and invoice events to your finance system, so a failure in one never delays the other.</p>
</div>

<div class="rc-lp-section">
<h2><i class="fa-solid fa-bell rc-fa-section"></i> Build your endpoint in seven moves</h2>
<div class="rc-steps">
  <div class="rc-step">
    <div class="rc-step-num">1</div>
    <div class="rc-step-content">
      <h4>Reply with a 2XX first</h4>
      <p>Send a 2XX response before you process the payload. Recurly counts a notification as delivered only when your endpoint replies with a 2XX within five seconds, so a slow reply creates retries and duplicates.</p>
    </div>
  </div>
  <div class="rc-step">
    <div class="rc-step-num">2</div>
    <div class="rc-step-content">
      <h4>Use port 80 or 443 and avoid redirects</h4>
      <p>Your endpoint must listen on port 80 or 443, and Recurly does not follow redirects. Point the endpoint at the final URL.</p>
    </div>
  </div>
  <div class="rc-step">
    <div class="rc-step-num">3</div>
    <div class="rc-step-content">
      <h4>Expect repeats and wrong order</h4>
      <p>Deduplicate with the <code>recurly-notification-id</code> header. A retry can deliver an older event after a newer one, so check current state before you act.</p>
    </div>
  </div>
  <div class="rc-step">
    <div class="rc-step-num">4</div>
    <div class="rc-step-content">
      <h4>Call the API before you act</h4>
      <p>Run a GET request for the resource and compare it with your record. For example, GET the invoice after a past due invoice webhook, then deprovision or email the customer.</p>
    </div>
  </div>
  <div class="rc-step">
    <div class="rc-step-num">5</div>
    <div class="rc-step-content">
      <h4>Use API responses for actions you start</h4>
      <p>When you create a subscription or purchase, act on the POST response. It returns the full object, so you never wait on a webhook to learn the outcome.</p>
    </div>
  </div>
  <div class="rc-step">
    <div class="rc-step-num">6</div>
    <div class="rc-step-content">
      <h4>Choose JSON</h4>
      <p>Set each endpoint to JSON or XML, not both. Recurly recommends JSON and signs only JSON payloads, so JSON is the only format where you can verify the sender.</p>
    </div>
  </div>
  <div class="rc-step">
    <div class="rc-step-num">7</div>
    <div class="rc-step-content">
      <h4>Verify the signature</h4>
      <p>Read the <code>recurly-signature</code> header, which holds a timestamp in milliseconds followed by one or more hex signatures. Build the message from the timestamp, a period, and the exact raw request body. Compute an HMAC-SHA256 with your endpoint secret key, then compare it to each signature with a constant-time comparison. Reject the request unless exactly one matches, and reject old timestamps to block replay attacks. Recurly client libraries include helpers for this.</p>
    </div>
  </div>
</div>
</div>

<div class="rc-callout rc-callout-caution">
  <div class="rc-callout-icon"><i class="fa-solid fa-triangle-exclamation"></i></div>
  <div class="rc-callout-body">
    <strong>Do not provision from webhooks</strong>
    <p>Provision accounts from the API response at signup or purchase. A delayed or missed webhook then never blocks a customer from getting access.</p>
  </div>
</div>

<div class="rc-lp-section">
<h2><i class="fa-solid fa-rotate rc-fa-section"></i> Plan for retries and outages</h2>
<div class="rc-stat-strip">
  <div class="rc-stat-tile">
    <div class="rc-stat-tile-num">5 sec</div>
    <div class="rc-stat-tile-label">Reply window</div>
    <div class="rc-stat-tile-context">Your endpoint needs a 2XX inside this window or the delivery counts as failed.</div>
  </div>
  <div class="rc-stat-tile">
    <div class="rc-stat-tile-num">10</div>
    <div class="rc-stat-tile-label">Automatic retries</div>
    <div class="rc-stat-tile-context">Recurly retries in creation order with growing delays, so a short outage heals itself.</div>
  </div>
  <div class="rc-stat-tile">
    <div class="rc-stat-tile-num">15 days</div>
    <div class="rc-stat-tile-label">Log retention</div>
    <div class="rc-stat-tile-context">Each notification stays in the console for 15 days with its status and error details.</div>
  </div>
</div>
<p>The wait before each retry is <code>10 + x * 2^(x + 5)</code> seconds, where x starts at 0. The first retry comes after 10 seconds, the fifth after about 35 minutes, and the tenth after about 41 hours. All ten attempts together cover roughly three days, so a weekend outage needs a manual retry.</p>
<div class="rc-callout rc-callout-tip">
  <div class="rc-callout-icon"><i class="fa-solid fa-lightbulb"></i></div>
  <div class="rc-callout-body">
    <strong>Recover after downtime</strong>
    <p>Fix your endpoint, then use <strong>Retry All</strong> on the Webhook Endpoints page in the Recurly admin console to resend failed and paused notifications. Manual retries count toward the ten-attempt limit, so retry after the fix, not before.</p>
  </div>
</div>
</div>

<div class="rc-lp-section">
<h2><i class="fa-solid fa-magnifying-glass rc-fa-section"></i> Troubleshoot with the notification log</h2>
<p>Open the endpoint's log in the admin console and filter by state: <strong>Pending</strong>, <strong>Delivered</strong>, <strong>Retrying</strong>, <strong>Failed</strong> or <strong>Paused</strong>. Each entry shows the delivery status and error details, so you can see whether Recurly sent the notification and what your endpoint answered before you search your own logs.</p>
<div class="rc-callout rc-callout-warning">
  <div class="rc-callout-icon"><i class="fa-solid fa-circle-info"></i></div>
  <div class="rc-callout-body">
    <strong>Deleting an endpoint clears its history</strong>
    <p>Deleting an endpoint removes its notifications from the console for the prior 15 days. Export what you need first, or edit the endpoint instead.</p>
  </div>
</div>
<div class="rc-callout rc-callout-warning">
  <div class="rc-callout-icon"><i class="fa-solid fa-circle-info"></i></div>
  <div class="rc-callout-body">
    <strong>Rotating a secret key</strong>
    <p>When you regenerate a key, the old and new keys both stay valid for 24 hours. During that window the header can hold more than one signature, so your verification code must accept a match against either key.</p>
  </div>
</div>
</div>

<div class="rc-lp-nav">
  <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration" class="rc-btn-prev">← Overview</a>
  <span class="rc-lp-nav-indicator">1 of 10</span>
  <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-api" class="rc-btn-path">Next: API efficiency →</a>
</div>

<div class="rc-resources">
  <h3><i class="fa-solid fa-book-open rc-fa-section"></i> Resources</h3>
  <div class="rc-resource-links">
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/overview-webhooks" target="_blank" rel="noopener noreferrer" class="rc-resource-link"><i class="fa-regular fa-file-lines"></i> Recurly Docs: Webhooks overview</a>
    <a href="https://docs.recurly.com/recurly-subscriptions/docs/best-practices" target="_blank" rel="noopener noreferrer" class="rc-resource-link"><i class="fa-regular fa-file-lines"></i> Recurly Docs: Webhook best practices</a>
    <a href="mailto:support@recurly.com" class="rc-resource-link"><i class="fa-solid fa-headset"></i> Contact Recurly Support</a>
  </div>
</div>

<div class="rc-footer-nav">
  <div class="rc-footer-links">
    <div class="rc-footer-section">
      <span class="rc-footer-label">Integration best practices</span>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration" class="rc-footer-link">Overview</a>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-webhooks" class="rc-footer-link">1. Webhooks</a>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-api" class="rc-footer-link">2. API efficiency</a>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-purchases" class="rc-footer-link">3. Purchases and changes</a>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-exports" class="rc-footer-link">4. Automated Exports</a>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-recurly-js" class="rc-footer-link">5. Recurly.js</a>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-wallet" class="rc-footer-link">6. Subscriber Wallet</a>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-3ds" class="rc-footer-link">7. 3D Secure</a>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-testing-lifecycle" class="rc-footer-link">8. Testing: lifecycle</a>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-testing-systems" class="rc-footer-link">9. Testing: systems</a>
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-launch-integration-review" class="rc-footer-link">10. Review &amp; resources</a>
    </div>
    <div class="rc-footer-utility">
      <a href="https://docs.recurly.com/recurly-subscriptions/docs/navigate-home" class="rc-footer-link"><img src="https://files.readme.io/105d407afb9e682bd60fbc60587b3da1cfb3d09be95148d71529b20fb286aadf-Home_icon_2.png" alt="Home"> Navigate Home</a>
      <a href="mailto:support@recurly.com" class="rc-footer-link">Contact Support</a>
    </div>
  </div>
</div>

  </div>
</div>
`}</HTMLBlock>
