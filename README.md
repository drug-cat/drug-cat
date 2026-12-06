<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>drug-cat // Windows 98 Interactive README</title>
  <style>
    :root {
      --w98-desktop: #008080;
      --w98-surface: #c0c0c0;
      --w98-light: #dfdfdf;
      --w98-white: #ffffff;
      --w98-shadow: #808080;
      --w98-dark: #000000;
      --w98-navy: #000080;
      --w98-blue: #1084d0;
      --w98-mint: #2de2c5;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 20px 12px 48px;
      background-color: var(--w98-desktop);
      color: #000000;
      font-family: "Tahoma", "MS Sans Serif", "Geneva", sans-serif;
      font-size: 12px;
      line-height: 1.45;
      -webkit-font-smoothing: none;
    }

    /* Windows 98 3D Bevels */
    .w98-window, .w98-btn, .w98-tab-label {
      background-color: var(--w98-surface);
      box-shadow:
        inset 1px 1px 0 var(--w98-white),
        inset -1px -1px 0 var(--w98-dark),
        inset 2px 2px 0 var(--w98-light),
        inset -2px -2px 0 var(--w98-shadow);
    }

    .w98-sunken {
      background-color: var(--w98-white);
      box-shadow:
        inset 1px 1px 0 var(--w98-shadow),
        inset -1px -1px 0 var(--w98-white),
        inset 2px 2px 0 var(--w98-dark),
        inset -2px -2px 0 var(--w98-light);
    }

    .w98-terminal {
      background-color: #0d1117;
      color: #c9d1d9;
      font-family: "Fixedsys", "Consolas", "Courier New", monospace;
      box-shadow:
        inset 1px 1px 0 var(--w98-shadow),
        inset -1px -1px 0 var(--w98-white),
        inset 2px 2px 0 var(--w98-dark),
        inset -2px -2px 0 var(--w98-light);
    }

    .w98-shell {
      max-width: 920px;
      margin: 0 auto;
      padding: 3px;
    }

    /* Title Bar */
    .w98-titlebar {
      background: linear-gradient(90deg, var(--w98-navy) 0%, var(--w98-blue) 100%);
      color: var(--w98-white);
      padding: 3px 6px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-weight: bold;
      font-size: 12px;
      letter-spacing: 0.2px;
    }

    .w98-title-controls {
      display: flex;
      gap: 2px;
    }

    .w98-ctrl-btn {
      width: 16px;
      height: 14px;
      font-size: 10px;
      font-weight: bold;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      color: #000;
      text-decoration: none;
      cursor: pointer;
    }

    /* Menu Bar */
    .w98-menubar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 5px 8px;
      border-bottom: 1px solid var(--w98-shadow);
    }

    .w98-btn {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 3px 10px;
      color: #000000;
      text-decoration: none;
      font-size: 11px;
      font-weight: bold;
      cursor: pointer;
    }

    .w98-btn:active {
      box-shadow:
        inset 1px 1px 0 var(--w98-dark),
        inset -1px -1px 0 var(--w98-white),
        inset 2px 2px 0 var(--w98-shadow);
    }

    /* Hero Banner */
    .w98-hero {
      margin: 8px;
      padding: 14px;
      text-align: center;
    }

    .w98-ascii {
      font-family: "Courier New", monospace;
      font-size: 10px;
      line-height: 1.15;
      color: var(--w98-mint);
      margin: 0 0 10px;
      overflow-x: auto;
    }

    .w98-subtitle {
      font-family: "Courier New", monospace;
      font-size: 12px;
      font-weight: bold;
      color: #ffffff;
      margin-bottom: 6px;
    }

    .w98-typing {
      color: var(--w98-mint);
      font-family: "Courier New", monospace;
      font-size: 12px;
    }

    /* CSS-Only Interactive Win98 Tabs */
    .w98-tabs-wrap {
      margin: 8px;
    }

    .w98-tabs-wrap input[type="radio"] {
      display: none;
    }

    .w98-tab-strip {
      display: flex;
      flex-wrap: wrap;
      gap: 2px;
      padding-left: 4px;
    }

    .w98-tab-label {
      padding: 5px 12px;
      cursor: pointer;
      font-size: 11px;
      background-color: #b4b4b4;
      margin-bottom: -2px;
      position: relative;
      z-index: 1;
    }

    #tab-all:checked ~ .w98-tab-strip label[for="tab-all"],
    #tab-workbench:checked ~ .w98-tab-strip label[for="tab-workbench"],
    #tab-stack:checked ~ .w98-tab-strip label[for="tab-stack"],
    #tab-telemetry:checked ~ .w98-tab-strip label[for="tab-telemetry"] {
      background-color: var(--w98-surface);
      font-weight: bold;
      padding-bottom: 7px;
      z-index: 3;
    }

    .w98-tab-body {
      padding: 14px;
      position: relative;
      z-index: 2;
    }

    .w98-section {
      margin-bottom: 16px;
    }

    .w98-section:last-child {
      margin-bottom: 0;
    }

    #tab-workbench:checked ~ .w98-tab-body .sec-identity,
    #tab-workbench:checked ~ .w98-tab-body .sec-stack,
    #tab-workbench:checked ~ .w98-tab-body .sec-telemetry {
      display: none;
    }

    #tab-stack:checked ~ .w98-tab-body .sec-identity,
    #tab-stack:checked ~ .w98-tab-body .sec-workbench,
    #tab-stack:checked ~ .w98-tab-body .sec-telemetry {
      display: none;
    }

    #tab-telemetry:checked ~ .w98-tab-body .sec-identity,
    #tab-telemetry:checked ~ .w98-tab-body .sec-workbench,
    #tab-telemetry:checked ~ .w98-tab-body .sec-stack {
      display: none;
    }

    /* Groupbox */
    .w98-groupbox {
      border: 1px solid var(--w98-shadow);
      box-shadow: 1px 1px 0 var(--w98-white), inset 1px 1px 0 var(--w98-white);
      padding: 12px;
      position: relative;
      margin-top: 8px;
    }

    .w98-group-title {
      position: absolute;
      top: -8px;
      left: 10px;
      background: var(--w98-surface);
      padding: 0 6px;
      font-weight: bold;
      color: var(--w98-navy);
      font-size: 11px;
    }

    /* Grid layouts */
    .w98-grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 10px;
    }

    .w98-grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 8px;
    }

    .w98-card {
      padding: 10px;
      background: #ffffff;
      box-shadow:
        inset 1px 1px 0 var(--w98-shadow),
        inset -1px -1px 0 var(--w98-white),
        inset 2px 2px 0 var(--w98-dark);
    }

    .w98-card-head {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 6px;
    }

    .w98-link {
      font-weight: bold;
      font-size: 13px;
      color: var(--w98-navy);
      text-decoration: underline;
    }

    .w98-tag {
      font-family: "Courier New", monospace;
      font-size: 10px;
      color: #005a5a;
      font-weight: bold;
    }

    .w98-desc {
      margin: 0 0 8px;
      color: #111;
    }

    .w98-focus {
      font-size: 11px;
      color: #333;
      border-top: 1px dotted var(--w98-shadow);
      padding-top: 4px;
    }

    /* Language Meter */
    .w98-lang-row {
      display: grid;
      grid-template-columns: 105px 150px 1fr;
      align-items: center;
      gap: 10px;
      padding: 5px 8px;
      border-bottom: 1px solid #ececec;
    }

    .w98-lang-name {
      font-family: "Courier New", monospace;
      font-weight: bold;
    }

    .w98-meter {
      display: grid;
      grid-template-columns: repeat(10, 1fr);
      gap: 2px;
      padding: 2px;
      background: #dfdfdf;
      box-shadow: inset 1px 1px 0 #808080, inset -1px -1px 0 #ffffff;
    }

    .w98-seg {
      height: 11px;
      background: transparent;
    }

    .w98-seg-on {
      background: var(--w98-navy);
    }

    /* Domains */
    .w98-domain-box {
      padding: 8px 10px;
      background: #ffffff;
      box-shadow: inset 1px 1px 0 var(--w98-shadow), inset -1px -1px 0 var(--w98-white);
    }

    .w98-domain-title {
      font-weight: bold;
      color: var(--w98-navy);
      margin-bottom: 3px;
      font-family: "Courier New", monospace;
    }

    .w98-domain-line {
      font-size: 11px;
      color: #222;
    }

    /* Collapsible details */
    details.w98-details {
      margin-top: 10px;
      padding: 8px 10px;
      background: #dfdfdf;
      border: 1px solid var(--w98-shadow);
    }

    details.w98-details summary {
      cursor: pointer;
      font-weight: bold;
      color: var(--w98-navy);
    }

    /* Principles */
    .w98-principle-row {
      padding: 4px 0;
      border-bottom: 1px dotted #cccccc;
      font-family: "Courier New", monospace;
    }

    .w98-idx {
      font-weight: bold;
      color: var(--w98-navy);
    }

    /* Bottom Status & Taskbar */
    .w98-statusbar {
      display: flex;
      justify-content: space-between;
      padding: 4px 8px;
      margin: 0 8px 6px;
      font-size: 11px;
      background: var(--w98-surface);
      box-shadow: inset 1px 1px 0 var(--w98-shadow), inset -1px -1px 0 var(--w98-white);
    }

    @media (max-width: 640px) {
      .w98-lang-row {
        grid-template-columns: 1fr;
        gap: 4px;
      }
    }
  </style>
</head>
<body>
  <div class="w98-window w98-shell">
    <!-- Title Bar -->
    <div class="w98-titlebar">
      <span>drug-cat — Windows 98 System README</span>
      <div class="w98-title-controls">
        <span class="w98-btn w98-ctrl-btn">_</span>
        <span class="w98-btn w98-ctrl-btn">□</span>
        <span class="w98-btn w98-ctrl-btn">×</span>
      </div>
    </div>

    <!-- Navigation Bar -->
    <div class="w98-menubar">
      <div>
        <a href="https://github.com/drug-cat?tab=repositories" target="_blank" rel="noreferrer" class="w98-btn">REPOSITORIES</a>
        <a href="https://github.com/drug-cat?tab=repositories" target="_blank" rel="noreferrer" class="w98-btn">PROJECTS</a>
        <a href="https://github.com/drug-cat" target="_blank" rel="noreferrer" class="w98-btn">SOURCE CODE</a>
      </div>
      <span>HANDLE: <strong>drug-cat</strong></span>
    </div>

    <!-- Terminal Hero Banner -->
    <div class="w98-terminal w98-hero">
      <pre class="w98-ascii">     ██████╗ ██████╗ ██╗   ██╗ ██████╗       ██████╗ █████╗ ████████╗
     ██╔══██╗██╔══██╗██║   ██║██╔════╝      ██╔════╝██╔══██╗╚══██╔══╝
     ██║  ██║██████╔╝██║   ██║██║  ███╗     ██║     ███████║   ██║
     ██║  ██║██╔══██╗██║   ██║██║   ██║     ██║     ██╔══██║   ██║
     ██████╔╝██║  ██║╚██████╔╝╚██████╔╝     ╚██████╗██║  ██║   ██║
     ╚═════╝ ╚═╝  ╚═╝ ╚═════╝  ╚═════╝       ╚═════╝╚═╝  ╚═╝   ╚═╝</pre>
      <div class="w98-subtitle">LOW-LEVEL ENGINEERING // EMBEDDED SYSTEMS // BUILDING FROM ZERO</div>
      <div class="w98-typing">I work close to the machine. · Embedded systems. Assembly. Digital logic. · Less magic. More understanding.</div>
    </div>

    <!-- Interactive CSS Tabs -->
    <div class="w98-tabs-wrap">
      <input type="radio" name="w98-tab" id="tab-all" checked />
      <input type="radio" name="w98-tab" id="tab-workbench" />
      <input type="radio" name="w98-tab" id="tab-stack" />
      <input type="radio" name="w98-tab" id="tab-telemetry" />

      <div class="w98-tab-strip">
        <label for="tab-all" class="w98-tab-label">All Sections</label>
        <label for="tab-workbench" class="w98-tab-label">01 / The Workbench</label>
        <label for="tab-stack" class="w98-tab-label">02 &amp; 03 / Stack &amp; Domains</label>
        <label for="tab-telemetry" class="w98-tab-label">04–06 / Telemetry &amp; Principles</label>
      </div>

      <div class="w98-window w98-tab-body">
        <!-- IDENTITY -->
        <div class="w98-section sec-identity">
          <div class="w98-groupbox">
            <span class="w98-group-title">IDENTITY</span>
            <div class="w98-sunken" style="padding: 10px; margin-bottom: 10px; font-family: 'Courier New', monospace;">
              <div><strong>HANDLE :</strong> drug-cat</div>
              <div><strong>CORE   :</strong> Embedded Systems / Low-Level Software / Digital Design</div>
              <div><strong>MODE   :</strong> Design → Implement → Measure → Debug → Repeat</div>
              <div><strong>BIRTH  :</strong> 28 December 2008</div>
            </div>
            <p>I'm an embedded systems engineer drawn to the layers most people prefer to abstract away: registers, memory, instruction sets, timing, interfaces, and the boundary between software and hardware.</p>
            <p>I build more than applications. I work on programming languages, engineering tools, inventory software, and a game engine written in pure assembly. Some projects are public today; others are still being developed and will be released when they're ready to be inspected.</p>
            <div class="w98-sunken" style="padding: 8px 10px; background: #fffef0;">
              <strong>My rule:</strong> if I depend on a system, I want to understand what happens underneath it.
            </div>
          </div>
        </div>

        <!-- 01 / THE WORKBENCH -->
        <div class="w98-section sec-workbench">
          <div class="w98-groupbox">
            <span class="w98-group-title">01 / THE WORKBENCH</span>
            <div class="w98-grid-2">
          <div class="w98-card">
            <div class="w98-card-head">
              <a href="https://github.com/drug-cat/3dre" target="_blank" rel="noreferrer" class="w98-link">3dre</a>
              <span class="w98-tag">GAME ENGINE / X86-64 ASSEMBLY</span>
            </div>
            <p class="w98-desc">A 3D game-engine project built around the challenge of working at the machine level instead of hiding behind a high-level implementation language.</p>
            <div class="w98-focus"><strong>Focus:</strong> assembly · engine architecture · rendering internals</div>
          </div>
          <div class="w98-card">
            <div class="w98-card-head">
              <a href="https://github.com/drug-cat/QPLC" target="_blank" rel="noreferrer" class="w98-link">QPLC</a>
              <span class="w98-tag">LANGUAGE DESIGN / INDUSTRIAL AUTOMATION</span>
            </div>
            <p class="w98-desc">A high-level language project for expressing PLC control logic with a more structured programming experience.</p>
            <div class="w98-focus"><strong>Focus:</strong> language design · compiler/toolchain concepts · PLC workflows</div>
          </div>
          <div class="w98-card">
            <div class="w98-card-head">
              <a href="https://github.com/drug-cat/ASMFLOW" target="_blank" rel="noreferrer" class="w98-link">ASMFLOW</a>
              <span class="w98-tag">LOW-LEVEL COMPUTING</span>
            </div>
            <p class="w98-desc">An experimental computing project exploring low-level implementation and performance-oriented kernels.</p>
            <div class="w98-focus"><strong>Focus:</strong> assembly · systems programming · computation</div>
          </div>
          <div class="w98-card">
            <div class="w98-card-head">
              <a href="https://github.com/drug-cat/VoltGrid" target="_blank" rel="noreferrer" class="w98-link">VoltGrid</a>
              <span class="w98-tag">ENGINEERING SOFTWARE / INVENTORY</span>
            </div>
            <p class="w98-desc">An inventory-management project for organizing electronic components and engineering supplies.</p>
            <div class="w98-focus"><strong>Focus:</strong> practical tooling · component organization · engineering workflows</div>
          </div>
            </div>
            <details class="w98-details">
              <summary>More in development / not all work is public yet</summary>
              <p>I'm also developing and exploring projects in areas such as:</p>
              <ul>
                <li>A programming language and its tooling.</li>
                <li>An inventory-management application.</li>
                <li>A game engine written in pure assembly.</li>
                <li>Embedded hardware/software systems and other engineering tools.</li>
              </ul>
              <p style="font-size: 11px; color: #444;">This list describes project directions, not a claim that every item is finished or production-ready. Public repositories remain the source of truth for implementation and status.</p>
            </details>
          </div>
        </div>

        <!-- 02 / LANGUAGE STACK & 03 / ENGINEERING DOMAINS -->
        <div class="w98-section sec-stack">
          <div class="w98-groupbox" style="margin-bottom: 14px;">
            <span class="w98-group-title">02 / LANGUAGE STACK</span>
            <p style="margin-top: 0; font-style: italic; color: #333;">Listed in my current order of familiarity — not percentage scores.</p>
            <div class="w98-sunken">
          <div class="w98-lang-row">
            <div class="w98-lang-name">[ Python ]</div>
            <div class="w98-meter" aria-label="10 of 10"><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span></div>
            <div class="w98-lang-desc">tooling · automation · experiments</div>
          </div>
          <div class="w98-lang-row">
            <div class="w98-lang-name">[ C++ ]</div>
            <div class="w98-meter" aria-label="9 of 10"><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg "></span></div>
            <div class="w98-lang-desc">systems · performance-aware software</div>
          </div>
          <div class="w98-lang-row">
            <div class="w98-lang-name">[ Assembly ]</div>
            <div class="w98-meter" aria-label="8 of 10"><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg "></span><span class="w98-seg "></span></div>
            <div class="w98-lang-desc">machine-level programming · engine internals</div>
          </div>
          <div class="w98-lang-row">
            <div class="w98-lang-name">[ C ]</div>
            <div class="w98-meter" aria-label="7 of 10"><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg "></span><span class="w98-seg "></span><span class="w98-seg "></span></div>
            <div class="w98-lang-desc">embedded · low-level software</div>
          </div>
          <div class="w98-lang-row">
            <div class="w98-lang-name">[ Verilog ]</div>
            <div class="w98-meter" aria-label="6 of 10"><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg "></span><span class="w98-seg "></span><span class="w98-seg "></span><span class="w98-seg "></span></div>
            <div class="w98-lang-desc">digital logic · hardware description</div>
          </div>
          <div class="w98-lang-row">
            <div class="w98-lang-name">[ VHDL ]</div>
            <div class="w98-meter" aria-label="5 of 10"><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg w98-seg-on"></span><span class="w98-seg "></span><span class="w98-seg "></span><span class="w98-seg "></span><span class="w98-seg "></span><span class="w98-seg "></span></div>
            <div class="w98-lang-desc">digital design · hardware description</div>
          </div>
            </div>
            <p style="margin: 8px 0 0; font-size: 11px; font-weight: bold; color: #000080;">
              ALSO IMPORTANT: understanding the machine matters more than collecting languages.
            </p>
          </div>

          <div class="w98-groupbox">
            <span class="w98-group-title">03 / ENGINEERING DOMAINS</span>
            <div class="w98-grid-3">
          <div class="w98-domain-box">
            <div class="w98-domain-title">EMBEDDED SYSTEMS</div>
            <div class="w98-domain-line">MCU / peripherals</div>
            <div class="w98-domain-line">HW ↔ SW boundary</div>
          </div>
          <div class="w98-domain-box">
            <div class="w98-domain-title">MACHINE-LEVEL</div>
            <div class="w98-domain-line">ISA / memory</div>
            <div class="w98-domain-line">assembly / debug</div>
          </div>
          <div class="w98-domain-box">
            <div class="w98-domain-title">DIGITAL LOGIC</div>
            <div class="w98-domain-line">Verilog / VHDL</div>
            <div class="w98-domain-line">hardware thinking</div>
          </div>
          <div class="w98-domain-box">
            <div class="w98-domain-title">LANGUAGE DESIGN</div>
            <div class="w98-domain-line">syntax / tooling</div>
            <div class="w98-domain-line">compilers / DSLs</div>
          </div>
          <div class="w98-domain-box">
            <div class="w98-domain-title">GAME TECHNOLOGY</div>
            <div class="w98-domain-line">engine internals</div>
            <div class="w98-domain-line">build from zero</div>
          </div>
          <div class="w98-domain-box">
            <div class="w98-domain-title">ENGINEERING TOOLS</div>
            <div class="w98-domain-line">practical software</div>
            <div class="w98-domain-line">real workflows</div>
          </div>
            </div>
          </div>
        </div>

        <!-- 04 / LIVE TELEMETRY, 05 / OPERATING PRINCIPLES, 06 / TRANSMISSION LOG -->
        <div class="w98-section sec-telemetry">
          <div class="w98-groupbox" style="margin-bottom: 14px;">
            <span class="w98-group-title">04 / LIVE TELEMETRY</span>
            <div style="text-align: center; padding: 6px 0;">
              <img src="https://github-readme-stats.vercel.app/api?username=drug-cat&show_icons=true&hide_border=true&bg_color=0D1117&title_color=2DE2C5&icon_color=F7C873&text_color=C9D1D9" alt="GitHub stats" style="max-width: 100%; height: auto;" />
              <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=drug-cat&layout=compact&hide_border=true&bg_color=0D1117&title_color=2DE2C5&text_color=C9D1D9" alt="Most used languages" style="max-width: 100%; height: auto;" />
            </div>
            <div style="font-size: 11px; color: #444; text-align: center;">
              Third-party stats can be cached or temporarily unavailable. Repository language percentages are not a measure of skill.
            </div>
          </div>

          <div class="w98-grid-2">
            <div class="w98-groupbox">
              <span class="w98-group-title">05 / OPERATING PRINCIPLES</span>
              <div class="w98-sunken" style="padding: 8px 10px;">
          <div class="w98-principle-row"><span class="w98-idx">[01]</span> <span>Understand before abstracting.</span></div>
          <div class="w98-principle-row"><span class="w98-idx">[02]</span> <span>Measure before claiming performance.</span></div>
          <div class="w98-principle-row"><span class="w98-idx">[03]</span> <span>Debug the cause, not the symptom.</span></div>
          <div class="w98-principle-row"><span class="w98-idx">[04]</span> <span>Keep unfinished work clearly labeled.</span></div>
          <div class="w98-principle-row"><span class="w98-idx">[05]</span> <span>Build tools when existing tools are not enough.</span></div>
          <div class="w98-principle-row"><span class="w98-idx">[06]</span> <span>Prefer inspectable systems over black boxes.</span></div>
              </div>
            </div>

            <div class="w98-groupbox">
              <span class="w98-group-title">06 / TRANSMISSION LOG</span>
              <div class="w98-terminal" style="padding: 10px;">
                <div>&gt; scanning public repositories...</div>
                <div>&gt; identifying low-level experiments...</div>
                <div>&gt; more systems under construction</div>
                <div>&gt; release status: follow the repositories</div>
              </div>
              <div style="margin-top: 10px; text-align: right;">
                <a href="https://github.com/drug-cat?tab=repositories" target="_blank" rel="noreferrer" class="w98-btn">OPEN THE WORKBENCH ↗</a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Status Bar -->
    <div class="w98-statusbar">
      <span>DRUG-CAT — built close to the machine.</span>
      <span>Windows 98 UI · Ready</span>
    </div>
  </div>
</body>
</html>
