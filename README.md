#<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Deriv · Mobile Web App</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    :root {
      --red: #ff444f;
      --red-dark: #e0323d;
      --dark: #151922;
      --dark-2: #222731;
      --dark-pill: #2d3340;
      --teal: #00a79d;
      --green: #00a79d;
      --gray-bg: #f4f5f7;
      --gray-card: #eff1f4;
      --text: #181c25;
      --muted: #6e7681;
      --border: #e5e8ee;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: #d8dde6;
      color: var(--text);
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    /* PHONE CONTAINER */
    .app-shell {
      width: 100%;
      max-width: 430px;
      background: #ffffff;
      min-height: 100vh;
      position: relative;
      display: flex;
      flex-direction: column;
      box-shadow: 0 0 50px rgba(0,0,0,0.2);
      padding-bottom: 66px;
      overflow-x: hidden;
    }

    /* RED BROWSER TOP BAR */
    .browser-bar {
      background: var(--red);
      color: white;
      padding: 10px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      z-index: 80;
      font-size: 14px;
    }
    .browser-url {
      background: rgba(255,255,255,0.22);
      padding: 6px 16px;
      border-radius: 24px;
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 13px;
      font-weight: 500;
      flex: 1;
      margin: 0 12px;
      max-width: 250px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    /* PAGE SYSTEM */
    .page {
      display: none;
      flex-direction: column;
      flex: 1;
      animation: fadeIn 0.18s ease;
    }
    .page.active {
      display: flex;
    }
    @keyframes fadeIn {
      from { opacity: 0.7; transform: translateY(3px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* SHARED DARK HERO */
    .dark-hero {
      background: var(--dark);
      color: white;
      padding: 14px 16px 24px;
      border-bottom-left-radius: 26px;
      border-bottom-right-radius: 26px;
    }

    /* TOP ACTION ROW IN HERO */
    .hero-topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 18px;
      gap: 8px;
    }
    .circle-icon-btn {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: var(--dark-pill);
      color: white;
      border: none;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 15px;
      cursor: pointer;
      position: relative;
      flex-shrink: 0;
    }
    .avatar-ek {
      font-weight: 700;
      font-size: 13px;
      letter-spacing: 0.3px;
    }
    .ask-amy-pill {
      background: #202530;
      border: 1px solid #303746;
      padding: 7px 14px;
      border-radius: 24px;
      font-size: 13px;
      font-weight: 700;
      display: flex;
      align-items: center;
      gap: 6px;
      cursor: pointer;
      white-space: nowrap;
    }
    .ask-amy-pill .sparkle {
      color: #a78bfa;
      font-size: 14px;
    }
    .ask-amy-pill .text-amy {
      background: linear-gradient(90deg, #a78bfa, #f472b6, #fb923c);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .badge-red {
      position: absolute;
      top: -2px;
      right: -2px;
      background: var(--red);
      color: white;
      font-size: 10px;
      font-weight: 700;
      padding: 2px 5px;
      border-radius: 10px;
      line-height: 1;
    }

    /* REAL / DEMO PILL */
    .center-toggle-row {
      display: flex;
      justify-content: center;
      margin-bottom: 18px;
    }
    .toggle-pill {
      background: #222733;
      border-radius: 30px;
      padding: 4px;
      display: flex;
      width: 200px;
    }
    .toggle-opt {
      flex: 1;
      text-align: center;
      padding: 7px 0;
      font-size: 14px;
      font-weight: 600;
      color: #9aa3b2;
      border-radius: 24px;
      cursor: pointer;
      transition: 0.18s;
    }
    .toggle-opt.active {
      background: #474e5e;
      color: white;
      box-shadow: 0 2px 6px rgba(0,0,0,0.35);
    }

    /* BALANCE BLOCK */
    .bal-label {
      font-size: 13px;
      color: #9aa3b2;
      margin-bottom: 4px;
    }
    .bal-row {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 4px;
    }
    .bal-amount {
      font-size: 28px;
      font-weight: 800;
      letter-spacing: -0.5px;
    }
    .bal-refresh {
      color: #d0d7e2;
      font-size: 17px;
      cursor: pointer;
      transition: transform 0.4s;
    }
    .bal-refresh.spin {
      transform: rotate(360deg);
    }
    .bal-sub {
      font-size: 13px;
      color: #8c96a8;
      margin-bottom: 20px;
    }

    /* CIRCULAR HERO ACTIONS */
    .hero-actions {
      display: flex;
      justify-content: center;
      gap: 48px;
      margin-top: 6px;
    }
    .action-col {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
      cursor: pointer;
    }
    .action-circle {
      width: 56px;
      height: 56px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 21px;
      transition: transform 0.12s;
    }
    .action-circle:active {
      transform: scale(0.93);
    }
    .action-circle.red {
      background: var(--red);
      color: white;
    }
    .action-circle.outline {
      background: transparent;
      border: 1.8px solid rgba(255,255,255,0.65);
      color: white;
    }
    .action-col span {
      font-size: 13px;
      font-weight: 500;
      color: #e2e8f0;
    }

    /* SECTION & WHITE BODY */
    .white-body {
      padding: 20px 16px;
    }
    .section-heading {
      font-size: 20px;
      font-weight: 800;
      letter-spacing: -0.3px;
      margin-bottom: 14px;
      color: var(--text);
    }

    /* ONBOARDING DEPOSIT HERO */
    .deposit-promo {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 16px 0 22px;
      gap: 10px;
    }
    .deposit-promo h2 {
      font-size: 26px;
      font-weight: 800;
      line-height: 1.15;
      margin-bottom: 16px;
    }
    .progress-bars {
      display: flex;
      gap: 6px;
      margin-bottom: 18px;
    }
    .progress-bars span {
      height: 4px;
      border-radius: 2px;
      display: block;
    }
    .progress-bars .bar-1 {
      width: 44px;
      background: #10b981;
    }
    .progress-bars .bar-2 {
      width: 44px;
      background: #333945;
    }
    .deposit-now-btn {
      background: var(--red);
      color: white;
      border: none;
      padding: 12px 26px;
      border-radius: 28px;
      font-weight: 700;
      font-size: 16px;
      cursor: pointer;
    }
    /* Candle illustration */
    .candle-graphic {
      width: 150px;
      height: 130px;
      position: relative;
      flex-shrink: 0;
    }
    .candle-l-shape {
      position: absolute;
      bottom: 10px;
      left: 10px;
      width: 110px;
      height: 90px;
      border-left: 12px solid #d1d5db;
      border-bottom: 12px solid #d1d5db;
      border-bottom-left-radius: 12px;
      transform: skewY(18deg);
    }
    .red-candles {
      position: absolute;
      right: 12px;
      bottom: 28px;
      display: flex;
      align-items: flex-end;
      gap: 8px;
    }
    .red-candle {
      width: 14px;
      background: #ef4444;
      border-radius: 6px;
      position: relative;
      box-shadow: 0 4px 10px rgba(239,68,68,0.4);
    }
    .red-candle::before, .red-candle::after {
      content: '';
      position: absolute;
      left: 50%;
      transform: translateX(-50%);
      width: 3px;
      background: #ef4444;
    }
    .red-candle::before { top: -12px; height: 12px; }
    .red-candle::after { bottom: -12px; height: 12px; }

    /* WAYS TO DEPOSIT STRIP */
    .ways-strip {
      background: var(--gray-bg);
      padding: 14px 16px;
      display: flex;
      align-items: center;
      gap: 14px;
      overflow-x: auto;
      white-space: nowrap;
    }
    .ways-title {
      font-size: 16px;
      font-weight: 700;
    }
    .way-pill {
      background: #e9ecef;
      padding: 10px 18px;
      border-radius: 12px;
      font-size: 15px;
      font-weight: 700;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
      border-bottom: 3px solid #cbd5e1;
    }
    .way-pill .dusu {
      font-size: 11px;
      color: #7c3aed;
      font-weight: 700;
    }

    /* TRADING ACCOUNTS HORIZONTAL CARDS */
    .accounts-scroll {
      display: flex;
      gap: 12px;
      overflow-x: auto;
      padding-bottom: 6px;
    }
    .account-card {
      background: var(--gray-card);
      border-radius: 18px;
      padding: 16px;
      min-width: 162px;
      flex: 1;
      cursor: pointer;
      transition: 0.15s;
    }
    .account-card:active { transform: scale(0.98); }
    .account-icon-box {
      width: 42px;
      height: 42px;
      border-radius: 11px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      color: white;
      margin-bottom: 16px;
    }
    .icon-options {
      background: #ff444f;
      font-size: 18px;
    }
    .icon-mt5 {
      background: #1e3a8a;
      font-size: 13px;
      flex-direction: column;
      line-height: 1.1;
    }
    .icon-mt5 small { font-size: 8px; font-weight: 600; }
    .account-card h4 {
      font-size: 16px;
      font-weight: 600;
      margin-bottom: 10px;
      color: var(--text);
    }
    .account-card .stars {
      font-size: 17px;
      font-weight: 700;
      letter-spacing: 2px;
      color: #111827;
    }

    /* MOST TRADED MARKETS GRID */
    .markets-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }
    .market-card {
      background: var(--gray-bg);
      border-radius: 18px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      cursor: pointer;
    }
    .market-badges {
      display: flex;
      gap: 4px;
      margin-bottom: 8px;
    }
    .badge-num {
      background: #2f3644;
      color: white;
      font-size: 10px;
      font-weight: 800;
      padding: 2px 5px;
      border-radius: 4px;
    }
    .badge-1s {
      background: #ff444f;
      color: white;
      font-size: 10px;
      font-weight: 800;
      padding: 2px 5px;
      border-radius: 4px;
    }
    .mini-candles {
      display: flex;
      align-items: center;
      gap: 3px;
      height: 24px;
      margin-bottom: 10px;
    }
    .mini-candles i {
      width: 3px;
      background: #00a79d;
      border-radius: 2px;
      display: block;
    }
    .market-title {
      font-size: 14px;
      font-weight: 500;
      line-height: 1.25;
      color: #2c3340;
      margin-bottom: 8px;
    }
    .market-price {
      font-size: 20px;
      font-weight: 800;
      margin-bottom: 12px;
      letter-spacing: -0.3px;
    }
    .market-change {
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 13px;
      font-weight: 600;
      margin-top: auto;
    }
    .spark-svg {
      width: 42px;
      height: 18px;
    }
    .neg { color: #e11d48; }
    .pos { color: #00a79d; }
    .time-muted { color: #6e7681; font-weight: 400; }

    /* MT5 FEATURED DARK CARD */
    .featured-stack {
      margin-top: 22px;
      background: #e5e7eb;
      border-radius: 18px;
      padding: 12px 10px 10px;
      position: relative;
    }
    .featured-black-card {
      background: #11141b;
      border-radius: 14px;
      height: 72px;
      padding: 14px;
      color: white;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    /* EXCHANGE PAGE */
    .crypto-skeleton-card {
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 16px;
      margin-top: 10px;
      background: white;
    }
    .sk-pills {
      display: flex;
      gap: 10px;
      margin-bottom: 16px;
    }
    .sk-pill {
      width: 64px;
      height: 36px;
      border-radius: 20px;
      background: #f1f3f6;
      border: 1px solid #e2e6ec;
    }
    .sk-main-box {
      background: #f4f5f7;
      border-radius: 16px;
      padding: 14px;
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 12px;
    }
    .sk-square {
      width: 42px;
      height: 42px;
      border-radius: 10px;
      background: #e5e8ee;
    }
    .sk-lines {
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }
    .sk-line {
      height: 12px;
      background: #e2e6ec;
      border-radius: 6px;
      width: 75%;
    }
    .sk-line.short { width: 42%; }
    .sk-input-row {
      border: 1px solid #e2e6ec;
      border-radius: 14px;
      padding: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }
    .sk-input-bar {
      height: 12px;
      width: 70%;
      background: #eef0f4;
      border-radius: 6px;
    }
    .sk-btn-sq {
      width: 28px;
      height: 28px;
      border-radius: 8px;
      background: #eef0f4;
    }
    .sk-bottom-pills {
      display: flex;
      gap: 8px;
    }
    .sk-bottom-pills span {
      flex: 1;
      height: 32px;
      border-radius: 16px;
      background: #f4f5f7;
      border: 1px solid #e6e9ef;
    }

    /* PORTFOLIO PAGE */
    .portfolio-tabs {
      display: flex;
      gap: 18px;
      font-size: 15px;
      font-weight: 500;
      color: #9aa3b2;
      margin-bottom: 18px;
      overflow-x: auto;
    }
    .portfolio-tabs span {
      padding-bottom: 8px;
      cursor: pointer;
      white-space: nowrap;
    }
    .portfolio-tabs span.active {
      color: white;
      font-weight: 700;
      border-bottom: 2px solid var(--red);
    }
    .portfolio-list {
      padding: 0 16px 20px;
    }
    .portfolio-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 16px 0;
      border-bottom: 1px solid #eef0f4;
      cursor: pointer;
    }
    .portfolio-row-left {
      display: flex;
      align-items: center;
      gap: 14px;
    }
    .p-icon {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-weight: 800;
      font-size: 12px;
      flex-shrink: 0;
    }
    .p-icon.red { background: #ff444f; font-size: 17px; }
    .p-icon.mt5 { background: #1e3a8a; flex-direction: column; line-height: 1; }
    .p-icon.mt5 small { font-size: 7px; }
    .portfolio-row-title {
      font-size: 17px;
      font-weight: 500;
      color: var(--text);
    }
    .portfolio-row-val {
      font-size: 16px;
      font-weight: 700;
      color: var(--text);
    }
    .portfolio-row-val span {
      font-size: 13px;
      font-weight: 500;
      color: var(--muted);
      margin-left: 4px;
    }

    /* BOT BUILDER PAGE */
    .bot-topbar {
      background: white;
      padding: 12px 16px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    .db-badge {
      width: 38px;
      height: 38px;
      border-radius: 10px;
      background: var(--red);
      color: white;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 14px;
    }
    .bot-acct {
      flex: 1;
      margin-left: 10px;
    }
    .bot-acct .lbl {
      font-size: 12px;
      color: #00a79d;
      font-weight: 600;
    }
    .bot-acct .amt {
      font-size: 15px;
      font-weight: 800;
    }
    .deposit-red-btn {
      background: var(--red);
      color: white;
      border: none;
      padding: 9px 18px;
      border-radius: 24px;
      font-weight: 700;
      font-size: 14px;
      cursor: pointer;
    }
    .bot-workspace {
      background: #f4f5f7;
      flex: 1;
      padding: 14px 12px 20px;
    }
    .quick-strat-btn {
      background: var(--red);
      color: white;
      border: none;
      padding: 10px 18px;
      border-radius: 10px;
      font-weight: 700;
      font-size: 14px;
      margin-bottom: 14px;
      cursor: pointer;
    }
    .blue-block {
      background: #0e5e73;
      border-radius: 10px;
      color: white;
      overflow: hidden;
      margin-bottom: 14px;
    }
    .blue-block-head {
      padding: 10px 14px;
      font-size: 14px;
      font-weight: 600;
    }
    .blue-block-body {
      background: #f8fafc;
      margin: 0 6px 6px;
      border-radius: 6px;
      padding: 12px;
      color: var(--text);
      font-size: 13px;
    }
    .b-row {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }
    .b-lbl {
      min-width: 76px;
      color: #334155;
      font-weight: 500;
    }
    .b-select {
      background: white;
      border: 1px solid #cbd5e1;
      border-radius: 18px;
      padding: 4px 12px;
      font-weight: 600;
      font-size: 12px;
    }
    .yellow-ring {
      border: 2px solid #f59e0b;
      background: #fef3c7;
      padding: 2px;
      border-radius: 10px;
      display: inline-flex;
      align-items: center;
      gap: 4px;
    }
    .num-circle {
      width: 28px;
      height: 28px;
      border-radius: 50%;
      background: white;
      border: 1px solid #cbd5e1;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
    }
    .bot-run-bar {
      background: white;
      border-top: 1px solid var(--border);
      padding: 10px 12px;
      display: flex;
      gap: 12px;
      align-items: center;
      position: sticky;
      bottom: 0;
    }
    .run-btn {
      background: #40b59c;
      color: white;
      border: none;
      border-radius: 8px;
      padding: 12px 18px;
      font-weight: 700;
      font-size: 15px;
      display: flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
    }
    .run-btn.running { background: var(--red); }
    .run-status {
      flex: 1;
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px;
      text-align: center;
      font-size: 13px;
      font-weight: 600;
    }

    /* TRADE INTERACTIVE PAGE */
    .trade-top {
      background: var(--dark);
      color: white;
      padding: 14px 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .chart-box {
      background: var(--dark);
      padding: 0 12px 16px;
    }
    .chart-inner {
      background: #1d222c;
      border-radius: 16px;
      padding: 8px;
      border: 1px solid #2c3240;
    }
    canvas#liveChart {
      width: 100%;
      height: 210px;
      display: block;
    }
    .trade-form {
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }
    .stake-input-row {
      display: flex;
      gap: 10px;
    }
    .stake-field {
      flex: 1;
      background: var(--gray-bg);
      border-radius: 12px;
      padding: 10px 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .stake-field label {
      font-size: 12px;
      color: var(--muted);
    }
    .stake-field input {
      width: 70px;
      border: none;
      background: transparent;
      text-align: right;
      font-weight: 800;
      font-size: 16px;
      outline: none;
    }
    .rise-fall-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }
    .rf-btn {
      border: none;
      border-radius: 14px;
      padding: 15px;
      color: white;
      font-weight: 800;
      font-size: 16px;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
    }
    .rf-btn.rise { background: var(--teal); }
    .rf-btn.fall { background: var(--red); }
    .rf-btn small { font-size: 11px; font-weight: 500; opacity: 0.9; }

    /* BOTTOM NAVIGATION */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      width: 100%;
      max-width: 430px;
      background: white;
      border-top: 1px solid var(--border);
      display: flex;
      justify-content: space-around;
      padding: 6px 0 5px;
      z-index: 100;
    }
    .nav-btn {
      flex: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
      font-size: 11px;
      font-weight: 500;
      color: #2c3340;
      cursor: pointer;
      background: none;
      border: none;
      padding: 4px 0;
    }
    .nav-btn i {
      font-size: 19px;
    }
    .nav-btn .dxn-icon {
      width: 22px;
      height: 22px;
      border-radius: 5px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 9px;
      font-weight: 800;
    }
    .nav-btn.active {
      color: var(--red);
      font-weight: 700;
    }
    .nav-btn.active .dxn-icon {
      background: var(--red);
      color: white;
    }

    /* MODAL SHEET */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.55);
      z-index: 200;
      display: none;
      align-items: flex-end;
      justify-content: center;
    }
    .modal-overlay.open {
      display: flex;
    }
    .bottom-sheet {
      background: white;
      width: 100%;
      max-width: 430px;
      border-top-left-radius: 26px;
      border-top-right-radius: 26px;
      padding: 20px 18px 28px;
      animation: slideUp 0.22s ease;
    }
    @keyframes slideUp {
      from { transform: translateY(100%); }
      to { transform: translateY(0); }
    }
    .sheet-handle {
      width: 40px;
      height: 4px;
      background: #cbd5e1;
      border-radius: 4px;
      margin: 0 auto 16px;
    }
    .sheet-title {
      font-size: 19px;
      font-weight: 800;
      margin-bottom: 14px;
    }
    .method-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 16px;
    }
    .method-card {
      border: 1.5px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      font-weight: 700;
      font-size: 14px;
      display: flex;
      align-items: center;
      gap: 10px;
      cursor: pointer;
    }
    .method-card.selected {
      border-color: var(--red);
      background: #fff5f5;
    }
    .sheet-input {
      width: 100%;
      padding: 14px;
      border-radius: 12px;
      border: 1.5px solid var(--border);
      font-size: 16px;
      font-weight: 700;
      margin-bottom: 14px;
      outline: none;
    }
    .sheet-input:focus { border-color: var(--red); }
    .sheet-submit {
      width: 100%;
      padding: 15px;
      border-radius: 14px;
      border: none;
      background: var(--red);
      color: white;
      font-weight: 800;
      font-size: 16px;
      cursor: pointer;
    }
    .toast {
      position: fixed;
      bottom: 78px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: var(--dark);
      color: white;
      padding: 10px 20px;
      border-radius: 30px;
      font-size: 13px;
      font-weight: 600;
      opacity: 0;
      pointer-events: none;
      transition: 0.25s;
      z-index: 300;
    }
    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }
  </style>
</head>
<body>

<div class="app-shell">
  <!-- FAKE BROWSER BAR -->
  <div class="browser-bar">
    <i class="fas fa-home"></i>
    <div class="browser-url" id="browserUrl">
      <i class="fas fa-sliders-h" style="font-size:10px;"></i> home.deriv.com/dashboard
    </div>
    <i class="fas fa-plus" style="margin-right:12px;"></i>
    <i class="fas fa-ellipsis-v"></i>
  </div>

  <!-- ==================== 1. HOME PAGE ==================== -->
  <div class="page active" id="page-home">
    <div class="dark-hero">
      <div class="hero-topbar">
        <div style="display:flex; gap:8px;">
          <button class="circle-icon-btn avatar-ek" onclick="switchPage('portfolio')">EK</button>
          <button class="circle-icon-btn" onclick="showToast('Search markets...')"><i class="fas fa-search"></i></button>
        </div>
        <div class="ask-amy-pill" onclick="showToast('Ask Amy AI Assistant')">
          <span class="sparkle">✦</span> Ask <span class="text-amy">Amy</span>
        </div>
        <div style="display:flex; gap:8px;">
          <button class="circle-icon-btn" onclick="togglePrivacy()"><i class="fas fa-eye-slash" id="eyeIcon"></i></button>
          <button class="circle-icon-btn" onclick="showToast('10 new notifications')">
            <i class="fas fa-bell"></i>
            <span class="badge-red">10</span>
          </button>
        </div>
      </div>

      <!-- Make your first deposit onboarding banner -->
      <div class="deposit-promo" id="onboardingBanner">
        <div>
          <h2>Make your first<br>deposit</h2>
          <div class="progress-bars">
            <span class="bar-1"></span>
            <span class="bar-2"></span>
          </div>
          <button class="deposit-now-btn" onclick="openModal('deposit')">Deposit now</button>
        </div>
        <div class="candle-graphic">
          <div class="candle-l-shape"></div>
          <div class="red-candles">
            <div class="red-candle" style="height:52px;"></div>
            <div class="red-candle" style="height:64px;"></div>
            <div class="red-candle" style="height:46px;"></div>
          </div>
        </div>
      </div>

      <!-- Ways to deposit strip -->
      <div style="margin:0 -16px 12px; border-radius:14px; overflow:hidden;">
        <div class="ways-strip">
          <span class="ways-title">Ways to deposit</span>
          <div class="way-pill" onclick="openModal('deposit')">
            <span class="dusu">DusuPay</span> Mobile Money
          </div>
          <div class="way-pill" onclick="openModal('deposit')">
            <i class="fas fa-university"></i> Bank
          </div>
        </div>
      </div>

      <!-- My trading accounts -->
      <div style="padding: 6px 0 0;">
        <div class="section-heading" style="font-size:18px; margin-bottom:12px;">My trading accounts</div>
        <div class="accounts-scroll">
          <div class="account-card" onclick="switchPage('options')">
            <div class="account-icon-box icon-options"><i class="fas fa-arrow-up-right-dots"></i></div>
            <h4>Options</h4>
            <div class="stars">******</div>
          </div>
          <div class="account-card" onclick="switchPage('cfds')">
            <div class="account-icon-box icon-mt5">MT5<small>STD</small></div>
            <h4>CFDs | Standard</h4>
            <div class="stars">******</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== 2. CFDs PAGE ==================== -->
  <div class="page" id="page-cfds">
    <div class="dark-hero">
      <div class="hero-topbar">
        <button class="circle-icon-btn"><i class="fas fa-search"></i></button>
        <div class="toggle-pill">
          <div class="toggle-opt" onclick="setCfdsAccount('real', this)">Real</div>
          <div class="toggle-opt active" onclick="setCfdsAccount('demo', this)">Demo</div>
        </div>
        <button class="circle-icon-btn">
          <i class="fas fa-bell"></i>
          <span class="badge-red">10</span>
        </button>
      </div>

      <div class="bal-label">Total trading value</div>
      <div class="bal-row">
        <div class="bal-amount" id="cfdBalance">304.00 USD</div>
        <i class="fas fa-sync-alt bal-refresh" onclick="refreshCfd()"></i>
      </div>
      <div class="bal-sub">Updated just now</div>

      <div class="hero-actions" style="justify-content:center;">
        <div class="action-col" onclick="switchPage('trade')">
          <div class="action-circle red"><i class="fas fa-chart-line"></i></div>
          <span>Trade</span>
        </div>
      </div>
    </div>

    <div class="white-body">
      <div class="section-heading" style="font-size:19px;">My accounts</div>
      <div class="account-card" style="max-width:210px; background:#e9edf2; margin-bottom:22px;">
        <div class="account-icon-box icon-mt5">MT5<small>STD</small></div>
        <h4>CFDs | Standard</h4>
        <div style="font-size:18px; font-weight:800;">304.00 <span style="font-size:13px; color:#6e7681; font-weight:500;">USD</span></div>
      </div>

      <div class="section-heading" style="font-size:19px;">Featured</div>
      <div class="featured-stack">
        <div class="featured-black-card">
          <div>
            <div style="font-weight:700; font-size:15px;">Deriv MT5 Standard</div>
            <div style="font-size:12px; color:#9aa3b2;">Zero commission CFDs</div>
          </div>
          <button style="background:#ff444f; color:white; border:none; padding:7px 14px; border-radius:16px; font-weight:700; font-size:12px;" onclick="switchPage('trade')">Trade</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== 3. EXCHANGE PAGE ==================== -->
  <div class="page" id="page-exchange">
    <div class="dark-hero">
      <div class="hero-topbar">
        <button class="circle-icon-btn"><i class="fas fa-search"></i></button>
        <div class="ask-amy-pill">
          <span class="sparkle">✦</span> Ask <span class="text-amy">Amy</span>
        </div>
        <div style="display:flex; gap:8px;">
          <button class="circle-icon-btn"><i class="fas fa-eye-slash"></i></button>
          <button class="circle-icon-btn">
            <i class="fas fa-bell"></i>
            <span class="badge-red">10</span>
          </button>
        </div>
      </div>

      <div class="bal-label">Estimated total value &rsaquo;</div>
      <div class="bal-row" style="margin-bottom:18px;">
        <div class="bal-amount">******</div>
        <i class="fas fa-sync-alt bal-refresh"></i>
      </div>

      <div class="hero-actions">
        <div class="action-col" onclick="openModal('deposit')">
          <div class="action-circle red"><i class="fas fa-plus"></i></div>
          <span>Add funds</span>
        </div>
        <div class="action-col" onclick="openModal('transfer')">
          <div class="action-circle outline"><i class="fas fa-paper-plane"></i></div>
          <span>Send</span>
        </div>
      </div>
    </div>

    <div class="white-body">
      <div class="section-heading" style="font-size:22px;">Buy & sell crypto</div>
      <div class="crypto-skeleton-card">
        <div class="sk-pills">
          <div class="sk-pill"></div>
          <div class="sk-pill"></div>
        </div>
        <div class="sk-main-box">
          <div class="sk-square"></div>
          <div class="sk-lines">
            <div class="sk-line"></div>
            <div class="sk-line short"></div>
          </div>
        </div>
        <div class="sk-input-row">
          <div class="sk-input-bar"></div>
          <div class="sk-btn-sq"></div>
        </div>
        <div class="sk-bottom-pills">
          <span></span><span></span><span></span><span></span>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== 4. OPTIONS PAGE ==================== -->
  <div class="page" id="page-options">
    <div class="dark-hero">
      <div class="hero-topbar">
        <button class="circle-icon-btn"><i class="fas fa-search"></i></button>
        <div class="toggle-pill">
          <div class="toggle-opt" onclick="setOptionsAccount('real', this)">Real</div>
          <div class="toggle-opt active" onclick="setOptionsAccount('demo', this)">Demo</div>
        </div>
        <button class="circle-icon-btn">
          <i class="fas fa-bell"></i>
          <span class="badge-red">10</span>
        </button>
      </div>

      <div class="bal-label">Total trading value</div>
      <div class="bal-row">
        <div class="bal-amount" id="optionsBalance">9,446.17 USD</div>
        <i class="fas fa-sync-alt bal-refresh" onclick="refreshOptions()"></i>
      </div>
      <div class="bal-sub">Updated just now</div>

      <div class="hero-actions">
        <div class="action-col" onclick="switchPage('trade')">
          <div class="action-circle red"><i class="fas fa-chart-line"></i></div>
          <span>Trade</span>
        </div>
        <div class="action-col" onclick="resetDemoBalance()">
          <div class="action-circle outline"><i class="fas fa-sync-alt"></i></div>
          <span>Reset balance</span>
        </div>
      </div>
    </div>

    <div class="white-body">
      <div class="section-heading">Most traded markets</div>
      <div class="markets-grid">
        <!-- V100 -->
        <div class="market-card" onclick="switchPage('trade')">
          <div class="market-badges">
            <span class="badge-num">100</span>
            <span class="badge-1s">1s</span>
          </div>
          <div class="mini-candles">
            <i style="height:12px;"></i><i style="height:20px;"></i><i style="height:9px;"></i>
            <i style="height:16px;"></i><i style="height:22px;"></i><i style="height:14px;"></i>
          </div>
          <div class="market-title">Volatility 100 (1s)<br>Index</div>
          <div class="market-price">2,078.95</div>
          <div class="market-change">
            <svg class="spark-svg" viewBox="0 0 50 20">
              <polyline fill="none" stroke="#e11d48" stroke-width="2" points="2,4 14,8 24,15 36,12 46,18"/>
            </svg>
            <span class="neg">-0.64%</span>
            <span class="time-muted">(5m)</span>
          </div>
        </div>

        <!-- V10 -->
        <div class="market-card" onclick="switchPage('trade')">
          <div class="market-badges">
            <span class="badge-num">10</span>
            <span class="badge-1s">1s</span>
          </div>
          <div class="mini-candles">
            <i style="height:14px;"></i><i style="height:19px;"></i><i style="height:11px;"></i>
            <i style="height:21px;"></i><i style="height:13px;"></i><i style="height:17px;"></i>
          </div>
          <div class="market-title">Volatility 10 (1s)<br>Index</div>
          <div class="market-price">9,939.67</div>
          <div class="market-change">
            <svg class="spark-svg" viewBox="0 0 50 20">
              <polyline fill="none" stroke="#00a79d" stroke-width="2" points="2,15 12,11 22,14 32,6 44,4"/>
            </svg>
            <span class="pos">+0.02%</span>
            <span class="time-muted">(5m)</span>
          </div>
        </div>

        <!-- V50 -->
        <div class="market-card" onclick="switchPage('trade')">
          <div class="market-badges">
            <span class="badge-num">50</span>
            <span class="badge-1s">1s</span>
          </div>
          <div class="mini-candles">
            <i style="height:15px;"></i><i style="height:10px;"></i><i style="height:20px;"></i>
            <i style="height:14px;"></i><i style="height:18px;"></i><i style="height:11px;"></i>
          </div>
          <div class="market-title">Volatility 50 (1s)<br>Index</div>
          <div class="market-price">1,412.30</div>
          <div class="market-change">
            <svg class="spark-svg" viewBox="0 0 50 20">
              <polyline fill="none" stroke="#00a79d" stroke-width="2" points="2,16 14,12 26,10 38,8 46,3"/>
            </svg>
            <span class="pos">+0.41%</span>
            <span class="time-muted">(5m)</span>
          </div>
        </div>

        <!-- V25 -->
        <div class="market-card" onclick="switchPage('trade')">
          <div class="market-badges">
            <span class="badge-num">25</span>
            <span class="badge-1s">1s</span>
          </div>
          <div class="mini-candles">
            <i style="height:11px;"></i><i style="height:18px;"></i><i style="height:14px;"></i>
            <i style="height:21px;"></i><i style="height:12px;"></i><i style="height:19px;"></i>
          </div>
          <div class="market-title">Volatility 25 (1s)<br>Index</div>
          <div class="market-price">3,820.44</div>
          <div class="market-change">
            <svg class="spark-svg" viewBox="0 0 50 20">
              <polyline fill="none" stroke="#e11d48" stroke-width="2" points="2,5 14,10 26,13 38,15 46,17"/>
            </svg>
            <span class="neg">-0.18%</span>
            <span class="time-muted">(5m)</span>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== 5. PORTFOLIO PAGE ==================== -->
  <div class="page" id="page-portfolio">
    <div class="dark-hero">
      <div class="hero-topbar">
        <button class="circle-icon-btn"><i class="fas fa-search"></i></button>
        <div class="ask-amy-pill">
          <span class="sparkle">✦</span> Ask <span class="text-amy">Amy</span>
        </div>
        <div style="display:flex; gap:8px;">
          <button class="circle-icon-btn"><i class="fas fa-eye-slash"></i></button>
          <button class="circle-icon-btn">
            <i class="fas fa-bell"></i>
            <span class="badge-red">10</span>
          </button>
        </div>
      </div>

      <div class="portfolio-tabs">
        <span class="active">Overview</span>
        <span>Wallet</span>
        <span>Partners</span>
        <span>Trading</span>
        <span>P2P</span>
      </div>

      <div class="bal-label">Estimated total value</div>
      <div class="bal-row" style="margin-bottom:2px;">
        <div class="bal-amount">******</div>
        <i class="fas fa-sync-alt bal-refresh"></i>
      </div>
      <div class="bal-sub" style="margin-bottom:16px;">Updated just now</div>

      <div class="hero-actions" style="gap:34px;">
        <div class="action-col" onclick="openModal('deposit')">
          <div class="action-circle red"><i class="fas fa-plus"></i></div>
          <span>Deposit</span>
        </div>
        <div class="action-col" onclick="openModal('transfer')">
          <div class="action-circle outline"><i class="fas fa-exchange-alt"></i></div>
          <span>Transfer</span>
        </div>
        <div class="action-col" onclick="openModal('withdraw')">
          <div class="action-circle outline"><i class="fas fa-minus"></i></div>
          <span>Withdraw</span>
        </div>
      </div>
    </div>

    <div class="portfolio-list">
      <div class="section-heading" style="font-size:20px; margin-bottom:8px;">Trading</div>

      <div class="portfolio-row" onclick="switchPage('options')">
        <div class="portfolio-row-left">
          <div class="p-icon red"><i class="fas fa-arrow-up-right-dots"></i></div>
          <div class="portfolio-row-title">Options</div>
        </div>
        <div class="portfolio-row-val">****** <span>USD</span></div>
      </div>

      <div class="portfolio-row" onclick="switchPage('cfds')">
        <div class="portfolio-row-left">
          <div class="p-icon mt5">MT5<small>STD</small></div>
          <div class="portfolio-row-title">Standard</div>
        </div>
        <div class="portfolio-row-val">****** <span>USD</span></div>
      </div>

      <div class="portfolio-row" onclick="switchPage('exchange')">
        <div class="portfolio-row-left">
          <div class="p-icon" style="background:#ff444f; font-size:11px;">DXN</div>
          <div class="portfolio-row-title">Deriv Exchange</div>
        </div>
        <div class="portfolio-row-val">****** <span>USDT</span></div>
      </div>
    </div>
  </div>

  <!-- ==================== 6. BOT BUILDER PAGE ==================== -->
  <div class="page" id="page-bots">
    <div class="bot-topbar">
      <div class="db-badge">DB</div>
      <div class="bot-acct">
        <div class="lbl">Real account <i class="fas fa-chevron-down" style="font-size:10px;"></i></div>
        <div class="amt" id="botBalance">0.00 USD</div>
      </div>
      <button class="deposit-red-btn" onclick="openModal('deposit')">Deposit</button>
    </div>

    <div class="bot-workspace">
      <button class="quick-strat-btn">Quick strategy</button>
      <div class="blue-block">
        <div class="blue-block-head"><i class="fas fa-list"></i> 1. Trade parameters</div>
        <div class="blue-block-body">
          <div class="b-row">
            <span class="b-lbl">Market:</span>
            <div class="yellow-ring">
              <span class="b-select">Derived ▾</span>
              <span>&gt;</span>
              <span class="b-select">Continuous Indices ▾</span>
            </div>
          </div>
          <div class="b-row">
            <span class="b-lbl">Trade Type:</span>
            <span class="b-select">Up/Down ▾</span> &gt;
            <span class="b-select">Rise/Fall ▾</span>
          </div>
          <div class="b-row">
            <span class="b-lbl">Contract Type:</span>
            <span class="b-select">Both ▾</span>
          </div>
          <div class="b-row">
            <span class="b-lbl">Default Candle Interval:</span>
            <span class="b-select">1 minute ▾</span>
          </div>
          <div class="b-row">
            <span style="flex:1;">Restart buy/sell on error (disable for better performance):</span>
            <input type="checkbox">
          </div>
          <div class="b-row">
            <span style="flex:1;">Restart last trade on error (bot ignores the unsuccessful trade):</span>
            <input type="checkbox" checked>
          </div>
          <div style="background:#0e5e73; color:white; padding:7px 10px; border-radius:5px; margin:8px 0; font-weight:600;">Run once at start:</div>
          <div class="b-row"><span class="b-select" style="width:100%; justify-content:space-between;">Select variable ▾</span></div>
          <div style="background:#0e5e73; color:white; padding:7px 10px; border-radius:5px; margin:8px 0; font-weight:600;">Trade options:</div>
          <div class="b-row">
            <span class="b-lbl">Duration:</span>
            <span class="b-select">Ticks ▾</span>
            <span class="num-circle">1</span>
            <span>Stake: USD</span>
            <span class="num-circle">1</span>
          </div>
        </div>
      </div>
    </div>

    <div class="bot-run-bar">
      <button class="run-btn" id="runBotBtn"><i class="fas fa-play"></i> Run</button>
      <div class="run-status" id="runStatus">Bot is not running</div>
    </div>
  </div>

  <!-- ==================== 7. INTERACTIVE TRADE PAGE ==================== -->
  <div class="page" id="page-trade">
    <div class="trade-top">
      <div style="font-weight:700; font-size:15px;">
        <span style="display:inline-block; width:8px; height:8px; background:#22c55e; border-radius:50%; margin-right:6px;"></span>
        Volatility 100 (1s)
      </div>
      <div style="font-weight:800; font-size:16px; color:#00e676;" id="livePrice">2,078.95</div>
    </div>
    <div class="chart-box">
      <div class="chart-inner">
        <canvas id="liveChart"></canvas>
      </div>
    </div>
    <div class="trade-form">
      <div class="stake-input-row">
        <div class="stake-field">
          <label>Stake (USD)</label>
          <input type="number" id="stakeInput" value="10" min="1">
        </div>
        <div class="stake-field">
          <label>Duration</label>
          <div style="font-weight:800; font-size:16px;">1 Tick</div>
        </div>
      </div>
      <div class="rise-fall-grid">
        <button class="rf-btn rise" onclick="executeTrade('rise')">
          <span>↑ Rise</span>
          <small>Payout 1.92x</small>
        </button>
        <button class="rf-btn fall" onclick="executeTrade('fall')">
          <span>↓ Fall</span>
          <small>Payout 1.92x</small>
        </button>
      </div>
      <div id="tradeResultBox" style="display:none; padding:12px; border-radius:12px; font-size:13px; font-weight:600;"></div>
    </div>
  </div>

  <!-- ==================== BOTTOM NAVIGATION ==================== -->
  <nav class="bottom-nav">
    <button class="nav-btn active" data-page="home" onclick="switchPage('home')">
      <i class="fas fa-home"></i>
      <span>Home</span>
    </button>
    <button class="nav-btn" data-page="cfds" onclick="switchPage('cfds')">
      <i class="fas fa-chart-bar"></i>
      <span>CFDs</span>
    </button>
    <button class="nav-btn" data-page="exchange" onclick="switchPage('exchange')">
      <span class="dxn-icon" style="border:1.5px solid currentColor;">DXN</span>
      <span>Exchange</span>
    </button>
    <button class="nav-btn" data-page="options" onclick="switchPage('options')">
      <i class="fas fa-arrow-up-right-dots"></i>
      <span>Options</span>
    </button>
    <button class="nav-btn" data-page="portfolio" onclick="switchPage('portfolio')">
      <i class="fas fa-wallet"></i>
      <span>Portfolio</span>
    </button>
  </nav>

  <!-- ==================== MODAL SHEET ==================== -->
  <div class="modal-overlay" id="modalOverlay">
    <div class="bottom-sheet">
      <div class="sheet-handle"></div>
      <div class="sheet-title" id="sheetTitle">Deposit funds</div>

      <div class="method-grid" id="methodGrid">
        <div class="method-card selected" onclick="selectMethod(this)">
          <span style="color:#7c3aed; font-weight:800; font-size:12px;">DusuPay</span> Mobile Money
        </div>
        <div class="method-card" onclick="selectMethod(this)">
          <i class="fas fa-credit-card" style="color:#2563eb;"></i> Card
        </div>
        <div class="method-card" onclick="selectMethod(this)">
          <i class="fas fa-university" style="color:#059669;"></i> Bank Transfer
        </div>
        <div class="method-card" onclick="selectMethod(this)">
          <i class="fab fa-bitcoin" style="color:#f59e0b;"></i> Crypto
        </div>
      </div>

      <input type="number" class="sheet-input" id="modalAmount" placeholder="Enter amount (USD)" value="100">
      <button class="sheet-submit" id="modalSubmitBtn" onclick="submitModal()">Confirm Deposit</button>
    </div>
  </div>

  <!-- TOAST -->
  <div class="toast" id="toast">Done</div>
</div>

<script>
  // Global State
  let optionsDemoBalance = 9446.17;
  let cfdDemoBalance = 304.00;
  let privacyHidden = false;

  const pages = {
    home: document.getElementById('page-home'),
    cfds: document.getElementById('page-cfds'),
    exchange: document.getElementById('page-exchange'),
    options: document.getElementById('page-options'),
    portfolio: document.getElementById('page-portfolio'),
    bots: document.getElementById('page-bots'),
    trade: document.getElementById('page-trade')
  };

  const navBtns = document.querySelectorAll('.nav-btn');
  const browserUrl = document.getElementById('browserUrl');

  function switchPage(key) {
    Object.values(pages).forEach(p => p.classList.remove('active'));
    if (pages[key]) pages[key].classList.add('active');

    navBtns.forEach(btn => {
      btn.classList.toggle('active', btn.dataset.page === key);
    });

    const urls = {
      home: 'home.deriv.com/dashboard',
      cfds: 'home.deriv.com/cfds',
      exchange: 'home.deriv.com/exchange',
      options: 'home.deriv.com/options',
      portfolio: 'home.deriv.com/portfolio',
      bots: 'bot.deriv.com/#bot',
      trade: 'app.deriv.com/trade'
    };
    browserUrl.innerHTML = `<i class="fas fa-sliders-h" style="font-size:10px;"></i> ${urls[key] || 'home.deriv.com'}`;

    window.scrollTo({ top: 0 });

    if (key === 'trade') {
      setTimeout(drawLiveChart, 40);
    }
  }

  // Toast
  let toastT;
  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    clearTimeout(toastT);
    toastT = setTimeout(() => t.classList.remove('show'), 2100);
  }

  // Privacy toggle
  function togglePrivacy() {
    privacyHidden = !privacyHidden;
    const eye = document.getElementById('eyeIcon');
    eye.className = privacyHidden ? 'fas fa-eye' : 'fas fa-eye-slash';
    const optBal = document.getElementById('optionsBalance');
    const cfdBal = document.getElementById('cfdBalance');
    if (privacyHidden) {
      optBal.textContent = '****** USD';
      cfdBal.textContent = '****** USD';
    } else {
      optBal.textContent = optionsDemoBalance.toLocaleString('en-US', {minimumFractionDigits:2}) + ' USD';
      cfdBal.textContent = cfdDemoBalance.toFixed(2) + ' USD';
    }
    showToast(privacyHidden ? 'Balances hidden' : 'Balances visible');
  }

  // Real/Demo toggles
  function setCfdsAccount(type, el) {
    el.parentElement.querySelectorAll('.toggle-opt').forEach(o => o.classList.remove('active'));
    el.classList.add('active');
    document.getElementById('cfdBalance').textContent = type === 'demo' ? '304.00 USD' : '0.00 USD';
    showToast(type === 'demo' ? 'CFDs Demo account' : 'CFDs Real account');
  }

  function setOptionsAccount(type, el) {
    el.parentElement.querySelectorAll('.toggle-opt').forEach(o => o.classList.remove('active'));
    el.classList.add('active');
    document.getElementById('optionsBalance').textContent = type === 'demo' ? '9,446.17 USD' : '0.00 USD';
    showToast(type === 'demo' ? 'Options Demo account' : 'Options Real account');
  }

  // Refresh actions
  function refreshCfd() {
    cfdDemoBalance = +(cfdDemoBalance + (Math.random() * 12 - 6)).toFixed(2);
    document.getElementById('cfdBalance').textContent = cfdDemoBalance.toFixed(2) + ' USD';
    showToast('Updated just now');
  }

  function refreshOptions() {
    optionsDemoBalance = +(optionsDemoBalance + (Math.random() * 30 - 15)).toFixed(2);
    document.getElementById('optionsBalance').textContent = optionsDemoBalance.toLocaleString('en-US', {minimumFractionDigits:2}) + ' USD';
    showToast('Updated just now');
  }

  function resetDemoBalance() {
    optionsDemoBalance = 10000.00;
    document.getElementById('optionsBalance').textContent = '10,000.00 USD';
    showToast('Demo balance reset to 10,000 USD');
  }

  // Bot Builder Run
  const runBotBtn = document.getElementById('runBotBtn');
  const runStatus = document.getElementById('runStatus');
  let botRunning = false;

  runBotBtn.addEventListener('click', () => {
    botRunning = !botRunning;
    if (botRunning) {
      runBotBtn.classList.add('running');
      runBotBtn.innerHTML = '<i class="fas fa-stop"></i> Stop';
      runStatus.textContent = 'Bot is running...';
      showToast('Bot started successfully');
    } else {
      runBotBtn.classList.remove('running');
      runBotBtn.innerHTML = '<i class="fas fa-play"></i> Run';
      runStatus.textContent = 'Bot is not running';
      showToast('Bot stopped');
    }
  });

  // MODAL SYSTEM
  const overlay = document.getElementById('modalOverlay');
  const sheetTitle = document.getElementById('sheetTitle');
  const modalSubmitBtn = document.getElementById('modalSubmitBtn');
  let currentModalType = 'deposit';

  function openModal(type) {
    currentModalType = type;
    overlay.classList.add('open');
    if (type === 'deposit') {
      sheetTitle.textContent = 'Deposit funds';
      modalSubmitBtn.textContent = 'Confirm Deposit';
      modalSubmitBtn.style.background = '#ff444f';
      document.getElementById('modalAmount').value = 100;
    } else if (type === 'withdraw') {
      sheetTitle.textContent = 'Withdraw funds';
      modalSubmitBtn.textContent = 'Confirm Withdrawal';
      modalSubmitBtn.style.background = '#181c25';
      document.getElementById('modalAmount').value = 50;
    } else if (type === 'transfer') {
      sheetTitle.textContent = 'Transfer between accounts';
      modalSubmitBtn.textContent = 'Confirm Transfer';
      modalSubmitBtn.style.background = '#00a79d';
      document.getElementById('modalAmount').value = 25;
    }
  }

  overlay.addEventListener('click', (e) => {
    if (e.target === overlay) overlay.classList.remove('open');
  });

  function selectMethod(el) {
    document.querySelectorAll('.method-card').forEach(c => c.classList.remove('selected'));
    el.classList.add('selected');
  }

  function submitModal() {
    const amt = parseFloat(document.getElementById('modalAmount').value) || 0;
    if (amt <= 0) {
      showToast('Enter a valid amount');
      return;
    }
    if (currentModalType === 'deposit') {
      optionsDemoBalance += amt;
      document.getElementById('optionsBalance').textContent = optionsDemoBalance.toLocaleString('en-US', {minimumFractionDigits:2}) + ' USD';
      document.getElementById('onboardingBanner').style.display = 'none';
      showToast(`Deposited $${amt.toFixed(2)} USD`);
    } else if (currentModalType === 'withdraw') {
      if (amt > optionsDemoBalance) {
        showToast('Insufficient balance');
        return;
      }
      optionsDemoBalance -= amt;
      document.getElementById('optionsBalance').textContent = optionsDemoBalance.toLocaleString('en-US', {minimumFractionDigits:2}) + ' USD';
      showToast(`Withdrawn $${amt.toFixed(2)} USD`);
    } else if (currentModalType === 'transfer') {
      cfdDemoBalance += amt;
      document.getElementById('cfdBalance').textContent = cfdDemoBalance.toFixed(2) + ' USD';
      showToast(`Transferred $${amt.toFixed(2)} to CFDs`);
    }
    overlay.classList.remove('open');
  }

  // LIVE TRADE CHART
  const canvas = document.getElementById('liveChart');
  const ctx = canvas.getContext('2d');
  let prices = [];
  let livePrice = 2078.95;
  const livePriceEl = document.getElementById('livePrice');

  function initPrices() {
    prices = [];
    let p = 2078.95;
    for (let i = 0; i < 40; i++) {
      p += (Math.random() - 0.48) * 3.5;
      prices.push(p);
    }
    livePrice = p;
    livePriceEl.textContent = livePrice.toFixed(2);
  }

  function drawLiveChart() {
    if (!canvas || !ctx) return;
    const rect = canvas.parentElement.getBoundingClientRect();
    const w = rect.width - 16;
    const h = 210;
    const dpr = window.devicePixelRatio || 1;
    canvas.width = w * dpr;
    canvas.height = h * dpr;
    canvas.style.width = w + 'px';
    canvas.style.height = h + 'px';
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    ctx.clearRect(0, 0, w, h);

    if (prices.length === 0) initPrices();

    const min = Math.min(...prices) - 6;
    const max = Math.max(...prices) + 6;
    const range = max - min;
    const padL = 8, padR = 8, padT = 14, padB = 14;
    const gw = w - padL - padR;
    const gh = h - padT - padB;

    ctx.strokeStyle = '#2a303c';
    for (let i = 0; i <= 3; i++) {
      const y = padT + (i / 3) * gh;
      ctx.beginPath();
      ctx.moveTo(padL, y);
      ctx.lineTo(w - padR, y);
      ctx.stroke();
    }

    ctx.beginPath();
    ctx.strokeStyle = '#00e676';
    ctx.lineWidth = 2.2;
    for (let i = 0; i < prices.length; i++) {
      const x = padL + (i / (prices.length - 1)) * gw;
      const y = padT + ((max - prices[i]) / range) * gh;
      if (i === 0) ctx.moveTo(x, y);
      else ctx.lineTo(x, y);
    }
    ctx.stroke();

    const grad = ctx.createLinearGradient(0, padT, 0, h - padB);
    grad.addColorStop(0, 'rgba(0, 230, 118, 0.25)');
    grad.addColorStop(1, 'rgba(0, 230, 118, 0)');
    ctx.lineTo(w - padR, h - padB);
    ctx.lineTo(padL, h - padB);
    ctx.closePath();
    ctx.fillStyle = grad;
    ctx.fill();

    const lastX = padL + gw;
    const lastY = padT + ((max - prices[prices.length - 1]) / range) * gh;
    ctx.beginPath();
    ctx.arc(lastX - 2, lastY, 4, 0, Math.PI * 2);
    ctx.fillStyle = '#00e676';
    ctx.fill();
  }

  setInterval(() => {
    if (!pages.trade.classList.contains('active')) return;
    prices.shift();
    livePrice += (Math.random() - 0.49) * 4.2;
    prices.push(livePrice);
    livePriceEl.textContent = livePrice.toFixed(2);
    drawLiveChart();
  }, 1400);

  function executeTrade(dir) {
    const stake = parseFloat(document.getElementById('stakeInput').value) || 10;
    const box = document.getElementById('tradeResultBox');
    box.style.display = 'block';
    box.style.background = dir === 'rise' ? '#f0fdf4' : '#fef2f2';
    box.style.color = dir === 'rise' ? '#166534' : '#991b1b';
    box.textContent = `${dir === 'rise' ? '↑ RISE' : '↓ FALL'} trade placed for $${stake}...`;

    setTimeout(() => {
      const won = Math.random() > 0.4;
      if (won) {
        optionsDemoBalance += stake * 0.92;
        box.style.background = '#dcfce7';
        box.style.color = '#166534';
        box.textContent = `🎉 Trade won! +$${(stake * 0.92).toFixed(2)} added to Demo balance.`;
      } else {
        optionsDemoBalance = Math.max(0, optionsDemoBalance - stake);
        box.style.background = '#fee2e2';
        box.style.color = '#991b1b';
        box.textContent = `Trade lost (-$${stake.toFixed(2)}). Try again.`;
      }
      document.getElementById('optionsBalance').textContent = optionsDemoBalance.toLocaleString('en-US', {minimumFractionDigits:2}) + ' USD';
    }, 1800);
  }

  initPrices();
  window.addEventListener('resize', () => {
    if (pages.trade.classList.contains('active')) drawLiveChart();
  });
</script>
</body>
</html> deriv.com.
