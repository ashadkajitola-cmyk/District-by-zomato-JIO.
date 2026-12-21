<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Calendar, Weather, Games & Recharge App</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;600;700;800;900&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Inter', 'Segoe UI', sans-serif; }
    body { background: #0f172a; color: #f8fafc; min-height: 100vh; display: flex; justify-content: center; align-items: flex-start; padding: 14px; }
    .app-container { width: 100%; max-width: 440px; background: #1e293b; border-radius: 20px; padding: 16px; box-shadow: 0 20px 40px rgba(0,0,0,0.5); border: 1px solid #334155; }

    /* Rupee Symbol & Number Styling */
    .rs-wrap { display: inline-flex; align-items: baseline; font-family: 'Inter', sans-serif; font-weight: 900; letter-spacing: -0.04em; }
    .rs-sym { font-weight: 900; margin-right: 1px; font-style: normal; }

    /* Login & SIM Purchase Portal */
    .login-card { background: #0f172a; border: 1px solid #334155; border-radius: 16px; padding: 20px; }
    .login-card h2 { font-size: 20px; color: #38bdf8; margin-bottom: 6px; }
    .phone-input, .select-box, .text-input, .idea-textarea { width: 100%; padding: 11px 12px; border-radius: 10px; border: 1px solid #475569; background: #1e293b; color: #fff; font-size: 14px; font-weight: 600; margin-top: 8px; }
    .idea-textarea { min-height: 92px; resize: vertical; line-height: 1.45; }
    .login-hint-box { margin-top: 12px; padding: 10px 12px; border-radius: 10px; background: rgba(56,189,248,0.08); border: 1px solid rgba(56,189,248,0.28); font-size: 12px; color: #cbd5e1; line-height: 1.5; }
    .sim-portal-card { display: none; background: #0f172a; border: 1.5px solid #38bdf8; border-radius: 16px; padding: 18px; }
    .sim-portal-card.active { display: block; }
    .sim-badge-pill { display: inline-block; background: rgba(34,197,94,0.16); color: #4ade80; border: 1px solid #22c55e; font-size: 11px; font-weight: 800; padding: 4px 10px; border-radius: 999px; margin-bottom: 8px; }

    /* Top Bar & Tabs */
    .topbar { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding-bottom: 10px; margin-bottom: 10px; border-bottom: 1px solid #334155; }
    .topbar h2 { font-size: 18px; color: #38bdf8; }
    .live-dot { display: inline-block; width: 8px; height: 8px; border-radius: 50%; background: #22c55e; margin-right: 4px; box-shadow: 0 0 8px #22c55e; }
    .user-identity-wrap { display: flex; flex-direction: column; align-items: flex-end; max-width: 195px; }
    .user-pill { font-size: 11.5px; font-weight: 800; padding: 4px 10px; border-radius: 20px; background: rgba(56,189,248,0.15); color: #38bdf8; border: 1px solid #38bdf8; }
    .vip-pill { background: rgba(250,204,21,0.18); color: #facc15; border-color: #facc15; }
    .user-owner-sub { font-size: 10.5px; font-weight: 700; color: #e2e8f0; margin-top: 3px; padding-right: 2px; text-align: right; word-break: break-all; }
    .user-sms-sub { font-size: 10px; font-weight: 700; color: #7dd3fc; margin-top: 1px; padding-right: 2px; text-align: right; word-break: break-all; }
    .btn-mini { padding: 6px 10px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #e2e8f0; font-size: 12px; font-weight: 700; cursor: pointer; }

    .nav-tabs { display: grid; grid-template-columns: repeat(6, 1fr); gap: 3px; margin-bottom: 12px; }
    .nav-tabs.vip-has-system { grid-template-columns: repeat(7, 1fr); }
    .nav-tab { padding: 8px 1px; border-radius: 9px; border: 1.5px solid #334155; background: #0f172a; color: #cbd5e1; font-size: 9px; font-weight: 800; cursor: pointer; text-align: center; white-space: nowrap; }
    .nav-tab.active { background: #0284c7; border-color: #38bdf8; color: #fff; }
    .nav-tab.vip-sys-tab { border-color: rgba(250,204,21,0.55); color: #fde047; }
    .nav-tab.vip-sys-tab.active { background: #ca8a04; border-color: #facc15; color: #0f172a; }
    .nav-tab.has-alert { border-color: #facc15; color: #fde047; }

    /* Live System Banner for all Users */
    .live-system-banner {
      display: none;
      background: linear-gradient(135deg, #1e1b4b, #312e81);
      border: 1.5px solid #facc15;
      border-radius: 14px;
      padding: 11px 13px;
      margin-bottom: 12px;
      font-size: 12.5px;
      color: #fef08a;
      line-height: 1.45;
    }
    .live-system-banner.active { display: block; }
    .live-sys-claim-btn {
      margin-top: 8px;
      padding: 7px 12px;
      border: none;
      border-radius: 8px;
      background: #facc15;
      color: #0f172a;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
    }

    /* System Tab Panel (VIP Only) */
    .sys-idea-card {
      background: #1e293b;
      border: 1px solid #facc15;
      border-radius: 14px;
      padding: 13px;
      margin-bottom: 12px;
    }
    .sys-chip-row { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 8px; }
    .sys-example-chip {
      background: #0f172a;
      border: 1px solid #475569;
      color: #cbd5e1;
      padding: 5px 9px;
      border-radius: 999px;
      font-size: 10.5px;
      font-weight: 700;
      cursor: pointer;
    }
    .sys-example-chip:hover { border-color: #facc15; color: #fde047; }
    .sys-log-item {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 12px;
      padding: 10px 12px;
      margin-top: 8px;
      font-size: 12px;
      line-height: 1.45;
    }
    .sys-log-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 4px; }
    .sys-badge-type { font-size: 10px; font-weight: 900; padding: 2px 7px; border-radius: 999px; background: rgba(250,204,21,0.18); color: #facc15; border: 1px solid rgba(250,204,21,0.4); }
    .sys-preview-box {
      display: none;
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: 10px;
      background: rgba(34,197,94,0.12);
      border: 1px solid #22c55e;
      font-size: 12px;
      color: #dcfce7;
      line-height: 1.45;
    }

    /* Message Box */
    .msg-list { display: grid; gap: 12px; margin-top: 8px; }
    .sms-bubble-card {
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-radius: 16px;
      padding: 15px 16px;
      color: #1e293b;
      font-size: 14.5px;
      line-height: 1.55;
      box-shadow: 0 4px 14px rgba(0,0,0,0.22);
      position: relative;
    }
    .sms-bubble-card.expired-sms {
      border-color: #fca5a5;
      background: #fff8f8;
    }
    .sms-header-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      padding-bottom: 6px;
      border-bottom: 1px solid #e2e8f0;
      font-size: 12px;
      color: #475569;
      font-weight: 700;
    }
    .sms-del-mini {
      background: #f1f5f9;
      color: #334155;
      border: 1px solid #cbd5e1;
      border-radius: 6px;
      padding: 3px 8px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
    }
    .msg-continue-btn { width: 100%; margin-top: 10px; padding: 10px 12px; border: none; border-radius: 10px; background: #2563eb; color: #ffffff; font-size: 13px; font-weight: 800; cursor: pointer; }

    .section-card { display: none; background: #0f172a; border: 1px solid #334155; border-radius: 16px; padding: 14px; margin-bottom: 14px; position: relative; }
    .section-card.active-view { display: block; }
    .section-title { font-size: 15px; font-weight: 700; color: #e2e8f0; margin-bottom: 8px; }
    .muted { font-size: 12px; color: #94a3b8; line-height: 1.45; }

    /* Lock Overlay */
    .module-lock { position: absolute; inset: 0; background: rgba(15,23,42,0.95); backdrop-filter: blur(5px); border-radius: 16px; display: none; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 16px; z-index: 8; }
    .module-lock.active { display: flex; }

    /* Calendar */
    .cal-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .cal-head button { background: #1e293b; color: #fff; border: 1px solid #475569; padding: 6px 12px; border-radius: 8px; cursor: pointer; }
    .weekdays, .days-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 5px; text-align: center; }
    .weekdays div { font-size: 11px; color: #94a3b8; font-weight: 700; padding-bottom: 4px; }
    .days-grid div { padding: 10px 0; background: #1e293b; border-radius: 8px; font-size: 13px; font-weight: 600; }
    .days-grid div.today { background: #0284c7; color: #fff; }
    .days-grid div.empty { background: transparent; }

    /* Weather */
    .place-chips { display: flex; flex-wrap: wrap; gap: 7px; margin-top: 10px; }
    .place-chip { background: #1e293b; border: 1px solid #475569; color: #e2e8f0; padding: 7px 11px; border-radius: 20px; font-size: 12px; font-weight: 700; cursor: pointer; }
    .place-chip.active { background: #0284c7; border-color: #38bdf8; color: #fff; }
    .forecast-list { margin-top: 12px; display: grid; gap: 8px; }
    .forecast-item { display: flex; justify-content: space-between; align-items: center; background: #1e293b; border: 1px solid #334155; border-radius: 10px; padding: 10px 12px; font-size: 13px; }
    .temp-badge { font-weight: 800; color: #38bdf8; }

    /* Game Switcher & Arrow Escape + Bloxorz Game */
    .game-selector-bar { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 12px; background: #1e293b; padding: 4px; border-radius: 12px; border: 1px solid #334155; }
    .game-sel-btn { padding: 9px 6px; border: none; border-radius: 9px; background: transparent; color: #94a3b8; font-size: 12px; font-weight: 800; cursor: pointer; }
    .game-sel-btn.active { background: #0284c7; color: #ffffff; }

    .arrow-game-hud { display: flex; justify-content: space-between; align-items: center; gap: 6px; background: #1e293b; border: 1px solid #334155; border-radius: 12px; padding: 10px 12px; margin-bottom: 10px; }
    .ag-stat { font-size: 12px; font-weight: 800; color: #e2e8f0; }
    .ag-stat span { color: #38bdf8; font-size: 14px; font-weight: 900; }
    .ag-diff-badge { font-size: 10.5px; font-weight: 800; padding: 3px 8px; border-radius: 999px; background: rgba(250,204,21,0.16); color: #facc15; border: 1px solid rgba(250,204,21,0.4); }
    .arrow-canvas-wrap { position: relative; background: #ffffff; border-radius: 14px; padding: 8px; border: 2px solid #cbd5e1; box-shadow: inset 0 2px 8px rgba(0,0,0,0.08); display: flex; justify-content: center; align-items: center; overflow: hidden; }
    #arrowPuzzleCanvas { width: 100%; max-width: 368px; aspect-ratio: 1 / 1; display: block; touch-action: manipulation; cursor: pointer; }
    .ag-win-overlay { display: none; position: absolute; inset: 0; background: rgba(15,23,42,0.92); flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 16px; border-radius: 12px; z-index: 4; }
    .ag-win-overlay.active { display: flex; }
    .ag-controls { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }

    /* Bloxorz Isometric Block Roll Game */
    .blox-canvas-wrap { position: relative; background: linear-gradient(180deg, #9a2408 0%, #c2410c 45%, #3b0d06 100%); border-radius: 14px; padding: 4px; border: 2px solid #ea580c; box-shadow: 0 8px 20px rgba(0,0,0,0.4); overflow: hidden; }
    #bloxorzCanvas { width: 100%; aspect-ratio: 4 / 3; display: block; touch-action: none; cursor: pointer; border-radius: 10px; }
    .blox-dpad { display: grid; grid-template-columns: repeat(3, 1fr); gap: 7px; max-width: 240px; margin: 12px auto 4px; }
    .blox-btn { padding: 13px 0; border-radius: 12px; border: 1.5px solid #475569; background: #1e293b; color: #f8fafc; font-size: 16px; font-weight: 900; cursor: pointer; user-select: none; }
    .blox-btn:active { background: #0284c7; border-color: #38bdf8; transform: scale(0.96); }
    .blox-legend { display: flex; justify-content: space-around; flex-wrap: wrap; gap: 6px; margin-top: 8px; font-size: 11px; color: #cbd5e1; background: #1e293b; padding: 7px 10px; border-radius: 10px; border: 1px solid #334155; }

    /* Sub-tabs inside Recharge */
    .recharge-subtabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 12px; background: #1e293b; padding: 4px; border-radius: 12px; border: 1px solid #334155; }
    .r-subtab { padding: 9px 6px; border: none; border-radius: 9px; background: transparent; color: #94a3b8; font-size: 12.5px; font-weight: 800; cursor: pointer; }
    .r-subtab.active { background: #1d4ed8; color: #ffffff; }

    /* Plans List */
    .plans-stack { display: grid; gap: 14px; }
    .plan-card-row { background: #ffffff; color: #0f172a; border-radius: 18px; padding: 14px 16px 16px; border: 1px solid #e2e8f0; box-shadow: 0 6px 18px rgba(0,0,0,0.18); }
    .plan-top-strip { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 10px; }
    .plan-tag-pill { display: inline-block; background: #f97316; color: #ffffff; font-size: 10px; font-weight: 900; padding: 4px 10px; border-radius: 6px; letter-spacing: 0.3px; text-transform: uppercase; }
    .plan-tag-datapack { background: #0284c7; color: #ffffff; }
    .plan-net-badge { font-size: 11px; font-weight: 900; color: #e11d48; letter-spacing: 0.5px; text-transform: uppercase; font-style: italic; }
    .plan-net-badge.net-4g { color: #1d4ed8; font-style: normal; }
    .plan-main-line { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
    .plan-price-big { font-size: 29px; font-weight: 900; color: #0f172a; letter-spacing: -0.04em; line-height: 1; }
    .plan-specs-group { display: flex; gap: 12px; align-items: flex-start; flex: 1; justify-content: flex-end; margin-right: 4px; }
    .plan-spec-col { font-size: 11.5px; line-height: 1.35; color: #475569; }
    .plan-spec-lbl { color: #64748b; font-weight: 600; font-size: 10.5px; }
    .plan-spec-val { color: #0f172a; font-weight: 800; font-size: 12px; margin-top: 2px; }
    .buy-pill-btn { background: #1d4ed8; color: #ffffff; border: none; border-radius: 999px; padding: 10px 20px; font-size: 14px; font-weight: 800; cursor: pointer; white-space: nowrap; }
    .plan-sub-footer { margin-top: 10px; padding-top: 8px; border-top: 1px solid #f1f5f9; display: flex; justify-content: space-between; align-items: center; font-size: 11.5px; color: #475569; font-weight: 700; }
    .vip-card-controls { display: flex; gap: 8px; margin-top: 10px; padding-top: 8px; border-top: 1px solid #f1f5f9; }
    .btn-sm { padding: 6px 10px; border-radius: 8px; border: none; font-size: 12px; font-weight: 700; cursor: pointer; }
    .btn-edit { background: #eab308; color: #0f172a; }
    .btn-del { background: #ef4444; color: #fff; }

    /* Plan Details Sheet */
    .details-sheet { display: none; background: #ffffff; color: #0f172a; border-radius: 22px; padding: 16px 16px 20px; margin-top: 6px; border: 1px solid #e2e8f0; }
    .details-sheet.active { display: block; }
    .ds-nav-bar { display: flex; align-items: center; gap: 12px; margin-bottom: 14px; }
    .ds-back-arrow { background: transparent; border: none; font-size: 22px; font-weight: 800; color: #0f172a; cursor: pointer; line-height: 1; padding: 2px 4px; }
    .ds-nav-title { font-size: 16px; font-weight: 800; color: #0f172a; line-height: 1.2; }
    .ds-nav-phone { font-size: 14px; font-weight: 600; color: #475569; margin-top: 1px; }

    .ds-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
    .ds-price { font-size: 38px; font-weight: 900; color: #0f172a; letter-spacing: -0.04em; line-height: 1; }
    .ds-change-link { background: transparent; border: none; font-size: 14px; font-weight: 800; color: #1d4ed8; cursor: pointer; }
    .ds-badge { display: inline-block; background: #f97316; color: #ffffff; font-size: 11px; font-weight: 900; padding: 5px 10px; border-radius: 6px; margin-bottom: 16px; text-transform: uppercase; letter-spacing: 0.3px; }
    .ds-badge.is-dp { background: #0284c7; }

    .ds-title-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .ds-section-heading { font-size: 16px; font-weight: 800; color: #0f172a; }
    .ds-true-5g { font-size: 12px; font-weight: 900; color: #e11d48; font-style: italic; letter-spacing: 0.4px; }
    .ds-true-4g { font-size: 12px; font-weight: 900; color: #1d4ed8; letter-spacing: 0.4px; }

    .ds-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      border: 1px solid #e2e8f0;
      border-radius: 14px;
      overflow: hidden;
      background: #f8fafc;
      margin-bottom: 16px;
    }
    .ds-cell {
      padding: 13px 14px;
      border-bottom: 1px solid #e2e8f0;
      font-size: 13.5px;
      display: flex;
      align-items: center;
    }
    .ds-cell.lbl {
      color: #475569;
      font-weight: 600;
      border-right: 1.5px solid #cbd5e1;
      background: #f8fafc;
    }
    .ds-cell.val {
      color: #0f172a;
      font-weight: 800;
      background: #ffffff;
      justify-content: flex-start;
      word-break: break-word;
    }
    .ds-grid .ds-cell:nth-last-child(1),
    .ds-grid .ds-cell:nth-last-child(2) {
      border-bottom: none;
    }

    .no-plan-warning {
      display: none;
      background: #fee2e2;
      border: 1px solid #ef4444;
      color: #991b1b;
      border-radius: 12px;
      padding: 10px 12px;
      font-size: 12.5px;
      font-weight: 800;
      margin-bottom: 12px;
      text-align: center;
    }

    .pay-cta-btn {
      width: 100%;
      padding: 14px;
      border: none;
      border-radius: 999px;
      background: #1d4ed8;
      color: #ffffff;
      font-size: 17px;
      font-weight: 800;
      cursor: pointer;
    }
    .pay-cta-btn:disabled {
      background: #94a3b8;
      color: #f1f5f9;
      cursor: not-allowed;
      opacity: 0.75;
    }

    /* Payment Options Box */
    .pay-methods-box { display: none; background: #f8fafc; color: #0f172a; border-radius: 18px; padding: 16px; margin-top: 14px; border: 1px solid #cbd5e1; }
    .pay-methods-box.active { display: block; }
    .pm-section-lbl { font-size: 14px; font-weight: 800; color: #0f172a; margin-bottom: 10px; }
    .pay-qr-row { display: flex; align-items: center; justify-content: space-between; background: #ffffff; border: 1px solid #e2e8f0; border-radius: 14px; padding: 13px 14px; cursor: pointer; margin-bottom: 14px; }
    .pay-qr-left { display: flex; align-items: center; gap: 12px; font-size: 15px; font-weight: 700; color: #0f172a; }
    .qr-glyph { width: 34px; height: 34px; border-radius: 10px; background: #eff6ff; color: #1d4ed8; display: flex; align-items: center; justify-content: center; font-size: 18px; font-weight: 900; border: 1px solid #bfdbfe; }

    .upi-apps-list { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .upi-choice-btn { display: flex; align-items: center; justify-content: center; gap: 8px; padding: 12px 10px; border-radius: 12px; background: #ffffff; border: 1.5px solid #cbd5e1; color: #0f172a; font-size: 13px; font-weight: 800; cursor: pointer; }
    .upi-logo-dot { width: 22px; height: 22px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 900; color: #fff; }
    .dot-phonepe { background: #5f259f; }
    .dot-paytm { background: #00baf2; }
    .dot-gpay { background: #1a73e8; }
    .dot-navi { background: #00b894; }

    .not-installed-banner { display: none; margin-top: 10px; padding: 10px; border-radius: 10px; background: #fee2e2; border: 1px solid #ef4444; color: #991b1b; font-size: 13px; font-weight: 800; text-align: center; }
    .pending-4hr-note { display: none; margin-top: 10px; padding: 10px; border-radius: 10px; background: #eff6ff; border: 1px solid #93c5fd; color: #1e3a8a; font-size: 12px; font-weight: 700; }

    /* My Plan Card + Live Data / MB Meter */
    .myplan-card { background: #1d4ed8; color: #ffffff; border-radius: 18px; overflow: hidden; margin-bottom: 12px; box-shadow: 0 10px 24px rgba(29,78,216,0.35); }
    .myplan-top { padding: 16px; }
    .myplan-num-row { display: flex; justify-content: space-between; align-items: flex-start; font-size: 15px; font-weight: 700; margin-bottom: 10px; }
    .myplan-owner-tag { font-size: 12px; font-weight: 700; color: #bfdbfe; margin-top: 2px; }
    .myplan-sms-tag { font-size: 12px; font-weight: 700; color: #e0f2fe; margin-top: 2px; word-break: break-all; }
    .myplan-crown-line { font-size: 13px; font-weight: 700; color: #fde047; margin-bottom: 6px; }
    .myplan-big-days { font-size: 32px; font-weight: 900; line-height: 1.1; }
    .myplan-sub-row { display: flex; justify-content: space-between; font-size: 12px; color: #dbeafe; margin-top: 8px; }
    .myplan-bottom { background: #ffffff; color: #0f172a; padding: 14px 16px; }
    .myplan-meta-grid { display: flex; justify-content: space-between; align-items: flex-start; gap: 10px; }
    .myplan-label { font-size: 11px; color: #64748b; font-weight: 700; }
    .myplan-val { font-size: 17px; font-weight: 900; color: #0f172a; margin-top: 2px; }
    .myplan-val-red { font-size: 16px; font-weight: 900; color: #dc2626; margin-top: 2px; }
    .upcoming-badge { display: inline-block; margin-left: 6px; background: #dbeafe; color: #1d4ed8; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 999px; }
    .myplan-benefits-box { margin-top: 10px; padding-top: 10px; border-top: 1px solid #e2e8f0; font-size: 12px; font-weight: 700; color: #1e293b; }

    /* Live Data Balance Box inside My Plan */
    .data-meter-card {
      margin-top: 12px;
      background: #f8fafc;
      border: 1.5px solid #cbd5e1;
      border-radius: 14px;
      padding: 12px;
    }
    .data-meter-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
    }
    .data-meter-title { font-size: 12px; font-weight: 800; color: #475569; text-transform: uppercase; }
    .data-meter-big { font-size: 22px; font-weight: 900; color: #1d4ed8; }
    .data-meter-big.is-zero { color: #dc2626; }
    .data-bar-bg { width: 100%; height: 9px; background: #e2e8f0; border-radius: 999px; overflow: hidden; margin: 6px 0 8px; }
    .data-bar-fill { height: 100%; background: #16a34a; border-radius: 999px; transition: width 0.4s ease; }
    .data-breakdown-row { display: flex; justify-content: space-between; font-size: 11.5px; font-weight: 700; color: #334155; }

    .upcoming-info-note { margin-top: 8px; font-size: 11px; font-weight: 700; color: #0369a1; background: #f0f9ff; border: 1px solid #bae6fd; border-radius: 8px; padding: 7px 9px; }
    .repeat-plan-btn { width: 100%; margin-top: 10px; padding: 10px 12px; border: none; border-radius: 10px; background: #1d4ed8; color: #ffffff; font-size: 13px; font-weight: 800; cursor: pointer; }

    /* VIP Boxes */
    .vip-free-box { display: none; background: #1e293b; border: 1px solid #facc15; border-radius: 14px; padding: 12px; margin-bottom: 14px; }
    .vip-active-offer-bar { background: rgba(250,204,21,0.12); border: 1px dashed #facc15; border-radius: 10px; padding: 10px; margin-top: 10px; }
    .vip-admin-tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 10px; }
    .vip-admin-tab-btn { padding: 8px 6px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #cbd5e1; font-size: 11.5px; font-weight: 800; cursor: pointer; }
    .vip-admin-tab-btn.active { background: #facc15; color: #0f172a; border-color: #facc15; }

    .btn { width: 100%; padding: 12px; border: none; border-radius: 12px; font-size: 14px; font-weight: 700; cursor: pointer; margin-top: 8px; }
    .btn-success { background: #16a34a; color: #fff; }
    .btn-success:disabled { background: #334155; color: #64748b; cursor: not-allowed; }
    .btn-danger { background: #dc2626; color: #fff; }
    .btn-cam { background: #0284c7; color: #fff; }

    /* Fullscreen QR Modal */
    .full-qr-modal { display: none; position: fixed; inset: 0; background: #ffffff; color: #0f172a; z-index: 999; overflow-y: auto; padding: 10px 12px 28px; }
    .full-qr-modal.active { display: block; }
    .fqr-inner { max-width: 420px; margin: 0 auto; }
    .fqr-header { display: flex; align-items: center; gap: 10px; margin-bottom: 2px; }
    .fqr-back { background: transparent; border: none; font-size: 24px; font-weight: 700; color: #0f172a; cursor: pointer; padding: 2px 6px; }
    .fqr-title { font-size: 20px; font-weight: 700; color: #0f172a; }
    .fqr-payable { font-size: 17px; font-weight: 600; color: #1e293b; margin-left: 36px; margin-bottom: 10px; }
    .fqr-payable b { font-weight: 800; color: #0f172a; }
    .fqr-paying-for { text-align: center; font-size: 15px; font-weight: 600; color: #334155; margin-bottom: 8px; }
    .fqr-paying-for b { font-weight: 800; color: #0f172a; }

    .fqr-card-shell { background: #ffffff; padding: 8px 4px 12px; margin-bottom: 10px; }
    .fqr-card-amt { text-align: center; font-size: 24px; font-weight: 900; color: #0f172a; margin-bottom: 10px; }

    .fqr-box { width: 320px; height: 320px; max-width: 92vw; max-height: 92vw; margin: 0 auto 14px; background: #ffffff; border: none; outline: none; box-shadow: none; display: flex; align-items: center; justify-content: center; }
    .fqr-box canvas, .fqr-box img { width: 316px !important; height: 316px !important; display: block; border: none; outline: none; image-rendering: -moz-crisp-edges; image-rendering: -webkit-crisp-edges; image-rendering: pixelated; image-rendering: crisp-edges; }

    .fqr-share-row { display: flex; justify-content: center; margin-bottom: 10px; }
    .fqr-share-btn { width: 46px; height: 46px; border-radius: 50%; border: 1px solid #e2e8f0; background: #ffffff; color: #1d4ed8; display: inline-flex; align-items: center; justify-content: center; cursor: pointer; box-shadow: 0 2px 6px rgba(0,0,0,0.05); }
    .fqr-status { display: flex; justify-content: center; align-items: center; gap: 10px; font-size: 16px; font-weight: 700; color: #0f172a; }
    .fqr-spin { width: 22px; height: 22px; border: 3px solid #cbd5e1; border-top-color: #2563eb; border-radius: 50%; animation: spin 0.9s linear infinite; }
    @keyframes spin { to { transform: rotate(360deg); } }
    .fqr-scan-lbl { text-align: center; font-size: 15px; font-weight: 700; color: #1e293b; margin-bottom: 10px; }
    .fqr-icons { display: flex; justify-content: center; gap: 8px; flex-wrap: wrap; margin-bottom: 8px; }
    .fqr-icon { width: 36px; height: 36px; border-radius: 50%; border: 1px solid #e2e8f0; background: #ffffff; font-size: 10px; font-weight: 800; display: flex; align-items: center; justify-content: center; color: #0f172a; }
    .fqr-more { text-align: center; font-size: 12px; color: #64748b; margin-bottom: 10px; }
    .fqr-powered { text-align: center; font-size: 14px; color: #0f172a; font-weight: 700; margin-bottom: 14px; }

    .qr-ss-panel { display: none; background: #0f172a; color: #f8fafc; border-radius: 14px; padding: 14px; margin-top: 14px; border: 1px solid #334155; }
    .qr-ss-panel.active { display: block; }
    .upload-mode-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 8px; }
    .file-input { width: 100%; padding: 10px; background: #1e293b; border: 1px dashed #38bdf8; border-radius: 10px; color: #e2e8f0; margin: 8px 0; font-size: 12px; }
    .preview-img { width: 100%; max-height: 190px; object-fit: contain; border-radius: 10px; margin-top: 6px; display: none; }
    .checklist { margin-top: 8px; font-size: 12px; line-height: 1.55; background: #1e293b; padding: 10px; border-radius: 10px; }
    .pass { color: #4ade80; font-weight: 600; }
    .fail { color: #f87171; font-weight: 600; }

    /* Payment Result Card with Single Confirm Button */
    .result-card-view { display: none; border-radius: 18px; padding: 20px 16px 22px; margin-bottom: 14px; flex-direction: column; justify-content: space-between; gap: 14px; }
    .result-card-view.active { display: flex; }
    .result-card-failed { background: #ffffff; color: #1e293b; border: 1.5px solid #fecdd3; }
    .result-card-success { background: #ffffff; color: #1e293b; border: 1.5px solid #bbf7d0; }

    .result-preview-box {
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 14px;
      padding: 15px 16px;
      text-align: left;
      font-size: 14.5px;
      line-height: 1.55;
      color: #1e293b;
    }
    .res-title-green { color: #16a34a; font-size: 19px; font-weight: 800; margin-bottom: 4px; }
    .res-title-red { color: #dc2626; font-size: 19px; font-weight: 800; margin-bottom: 4px; }
    .msg-blue-hl { color: #1d4ed8; text-decoration: underline; font-weight: 500; word-break: break-all; }

    .result-btn-confirm {
      width: 100%;
      padding: 14px;
      border: none;
      border-radius: 999px;
      background: #16a34a;
      color: #ffffff;
      font-size: 16px;
      font-weight: 800;
      cursor: pointer;
    }
    .result-btn-confirm.is-failed {
      background: #dc2626;
    }
  </style>
</head>
<body>

<div class="app-container">
  <!-- Login Gate (State + 10-Digit Number) -->
  <div id="loginScreen" class="login-card">
    <h2>📱 Number Login</h2>
    <p class="muted">Login karte samay apna <b>State</b> aur <b>10-Digit Number</b> daalein.</p>

    <select id="loginStateSelect" class="select-box">
      <option value="">-- Apna State Chunein --</option>
    </select>

    <input type="tel" id="loginPhoneInput" class="phone-input" maxlength="10" placeholder="10-Digit Active Phone Number" oninput="onLoginPhoneTyping()" />

    <button class="btn" style="background:#0284c7;color:#fff;" onclick="loginWithPhone()">Login &amp; Start</button>

    <div class="login-hint-box">
      🆕 Naya SIM / 10-Digit Number lene ke liye <b>9696898751</b> daal kar login karein (₹5 registration fee). Naye number par <b>₹1 wala recharge</b> (1 Day • 1 GB • Calendar + Weather) automatically milega!
    </div>
  </div>

  <!-- SIM Number Purchase Portal (9696898751) -->
  <div id="simPurchasePortal" class="sim-portal-card">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
      <span class="sim-badge-pill">🆕 NEW NUMBER REGISTRATION PORTAL</span>
      <button class="btn-mini" onclick="exitSimPurchasePortal()">← Back to Login</button>
    </div>
    <h2 style="font-size:19px;color:#38bdf8;margin-bottom:6px;">Apna Pasandida Number Purchase Karein</h2>
    <p class="muted" style="margin-bottom:10px;">Owner Name, State aur apni marzi ka 10-digit number daalein. Registration fee: <b>₹5</b>.</p>

    <label class="muted" style="font-weight:700;color:#e2e8f0;">1. Owner Name:</label>
    <input type="text" id="simOwnerNameInput" class="text-input" placeholder="e.g. Rahul Kumar" />

    <label class="muted" style="font-weight:700;color:#e2e8f0;display:block;margin-top:10px;">2. State Chunein:</label>
    <select id="simStateSelect" class="select-box">
      <option value="">-- State Select Karein --</option>
    </select>

    <label class="muted" style="font-weight:700;color:#e2e8f0;display:block;margin-top:10px;">3. Apni Marzi ka 10-Digit Number Likhein:</label>
    <input type="tel" id="simDesiredNumberInput" class="phone-input" maxlength="10" placeholder="10-Digit Choice Number (e.g. 9876543210)" />

    <button class="btn btn-success" style="margin-top:14px;" onclick="startSimRegistrationPayment()">Register &amp; Pay ₹5</button>

    <div id="simPayMethodsBox" class="pay-methods-box">
      <div class="pm-section-lbl">₹5 Registration Payment — UPI</div>
      <div class="pay-qr-row" onclick="openSimPurchaseQrModal()">
        <div class="pay-qr-left">
          <div class="qr-glyph">▦</div>
          <span>Pay ₹5 via QR (Scan &amp; Pay)</span>
        </div>
        <span style="font-size:18px;font-weight:800;color:#475569;">&gt;</span>
      </div>

      <div class="pm-section-lbl">UPI Apps</div>
      <div class="upi-apps-list">
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('phonepe')">
          <span class="upi-logo-dot dot-phonepe">Pe</span>
          <span>PhonePe</span>
        </button>
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('paytm')">
          <span class="upi-logo-dot dot-paytm">Pt</span>
          <span>Paytm</span>
        </button>
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('gpay')">
          <span class="upi-logo-dot dot-gpay">G</span>
          <span>Google Pay</span>
        </button>
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('navi')">
          <span class="upi-logo-dot dot-navi">Nv</span>
          <span>Navi</span>
        </button>
      </div>

      <div id="simAppNotInstalledAlert" class="not-installed-banner">ye app install nahi he</div>

      <button class="btn" style="background:#1d4ed8;color:#fff;margin-top:12px;" onclick="openSimProofDirectly()">Payment Screenshot / Photo Upload Karein</button>
    </div>

    <div id="simSuccessBox" style="display:none;margin-top:14px;background:#052e16;border:1.5px solid #22c55e;border-radius:14px;padding:14px;color:#dcfce7;">
      <div style="font-size:16px;font-weight:900;color:#4ade80;margin-bottom:6px;">✅ Number Active Ho Gaya Hai!</div>
      <div id="simSuccessSummary" style="font-size:13px;line-height:1.55;"></div>
      <button class="btn btn-success" style="margin-top:10px;" onclick="loginWithNewlyPurchasedSim()">Abhi Login Karein ▶</button>
    </div>
  </div>

  <!-- Main App -->
  <div id="mainApp" style="display:none;">
    <div class="topbar">
      <h2><span class="live-dot" title="Live Database Connected"></span>Prepaid App</h2>
      <div style="display:flex;align-items:center;gap:6px;">
        <div class="user-identity-wrap">
          <span id="userBadge" class="user-pill">-</span>
          <span id="userOwnerNameSub" class="user-owner-sub"></span>
          <span id="userSmsTargetSub" class="user-sms-sub"></span>
        </div>
        <button class="btn-mini" onclick="logoutUser()">Logout</button>
      </div>
    </div>

    <!-- Live System Idea Banner (Visible to Users when VIP activates an idea) -->
    <div id="liveSystemBanner" class="live-system-banner">
      <div id="liveSystemBannerText"></div>
      <button id="liveSystemClaimBtn" class="live-sys-claim-btn" style="display:none;" onclick="claimLiveSystemBonusData()">🎁 Free Data Claim Karein</button>
    </div>

    <div id="mainNavTabs" class="nav-tabs">
      <button id="tabCalendar" class="nav-tab active" onclick="switchMainTab('calendar')">Calendar</button>
      <button id="tabWeather" class="nav-tab" onclick="switchMainTab('weather')">Weather</button>
      <button id="tabGame" class="nav-tab" onclick="switchMainTab('game')">Game</button>
      <button id="tabRecharge" class="nav-tab" onclick="switchMainTab('recharge')">Recharge</button>
      <button id="tabMyPlan" class="nav-tab" onclick="switchMainTab('myplan')">My Plan</button>
      <button id="tabMessage" class="nav-tab" onclick="switchMainTab('message')">Message</button>
      <button id="tabSystem" class="nav-tab vip-sys-tab" style="display:none;" onclick="switchMainTab('system')">System</button>
    </div>

    <!-- Payment Result Card with Single Confirm Button -->
    <div id="paymentResultCard" class="result-card-view">
      <div id="resMessagePreview" class="result-preview-box"></div>
      <button id="resConfirmBtn" class="result-btn-confirm" onclick="onConfirmResultAction()">Confirm</button>
    </div>

    <!-- Tab 1: Calendar -->
    <div id="viewCalendar" class="section-card active-view">
      <div id="calendarLock" class="module-lock">
        <div style="font-size:32px;margin-bottom:6px;">🔒</div>
        <div id="calLockTitle" style="font-weight:800;font-size:15px;">Calendar Locked Hai</div>
        <p id="calLockDesc" class="muted" style="margin-top:4px;">Recharge tab se plan lein ya agar MB khatam ho gaya hai to Data Pack lein.</p>
      </div>
      <div class="section-title">📅 Calendar <span id="calExpiryTag" style="font-size:12px;color:#4ade80;"></span></div>
      <div class="cal-head">
        <button onclick="changeMonth(-1)">◀</button>
        <strong id="monthYear"></strong>
        <button onclick="changeMonth(1)">▶</button>
      </div>
      <div class="weekdays">
        <div>Sun</div><div>Mon</div><div>Tue</div><div>Wed</div><div>Thu</div><div>Fri</div><div>Sat</div>
      </div>
      <div id="daysGrid" class="days-grid"></div>
    </div>

    <!-- Tab 2: India 7-Day Real Weather -->
    <div id="viewWeather" class="section-card">
      <div id="weatherLock" class="module-lock">
        <div style="font-size:32px;margin-bottom:6px;">🔒</div>
        <div id="weaLockTitle" style="font-weight:800;font-size:15px;">Weather Locked Hai</div>
        <p id="weaLockDesc" class="muted" style="margin-top:4px;">Recharge tab se plan lein ya agar MB khatam ho gaya hai to Data Pack lein.</p>
      </div>
      <div class="section-title">🌦️ India 7-Day Real Weather <span id="weatherExpiryTag" style="font-size:12px;color:#4ade80;"></span></div>
      <label class="muted">Rajya (State) Chunein:</label>
      <select id="stateSelect" class="select-box" onchange="onStateChange()">
        <option value="">-- Rajya Select Karein --</option>
      </select>

      <div id="placesContainer" style="display:none;margin-top:10px;">
        <div class="muted">Is rajya ke Jile aur Kasbe (Click karke 7-day weather dekhein):</div>
        <div id="placeChips" class="place-chips"></div>
        <input type="text" id="customTownInput" class="text-input" placeholder="Koi aur jila ya kasba search karein..." onkeydown="if(event.key==='Enter') searchCustomTown()" />
        <button class="btn-mini" style="margin-top:6px;" onclick="searchCustomTown()">Search Jila / Kasba</button>
      </div>

      <div id="weatherResult" class="forecast-list"></div>
    </div>

    <!-- Tab 3: Unlimited Games (Bloxorz + Arrow Escape) -->
    <div id="viewGame" class="section-card">
      <div id="gameLock" class="module-lock">
        <div style="font-size:32px;margin-bottom:6px;">🔒</div>
        <div id="gameLockTitle" style="font-weight:800;font-size:15px;">Games Locked Hain</div>
        <p id="gameLockDesc" class="muted" style="margin-top:4px;max-width:290px;">Khelne ke liye Recharge tab se plan lein. VIP number (9120468311) ke liye hamesha free hai.</p>
        <button class="btn" style="background:#0284c7;color:#fff;max-width:220px;margin-top:12px;" onclick="switchMainTab('recharge')">Recharge Karein</button>
      </div>

      <div class="game-selector-bar">
        <button id="selBloxorzGameBtn" class="game-sel-btn active" onclick="switchActiveGame('BLOXORZ')">🧱 Bloxorz (3D Block)</button>
        <button id="selArrowGameBtn" class="game-sel-btn" onclick="switchActiveGame('ARROW')">🏹 Arrow Escape</button>
      </div>

      <!-- Game A: Bloxorz -->
      <div id="bloxorzGameContainer">
        <div class="section-title">🧱 Bloxorz — Rolling Block Puzzle <span id="gameExpiryTag" style="font-size:12px;color:#4ade80;"></span></div>
        <p class="muted" style="margin-bottom:8px;">Block ko roll karke seedha (khada) karke <b>Square Hole</b> me girayein! Har level ke saath rasta aur zyada kathin hoga.</p>

        <div class="arrow-game-hud">
          <div class="ag-stat">Level: <span id="bxLevelNum">1</span></div>
          <div class="ag-stat">Moves: <span id="bxMovesCount">0</span></div>
          <div id="bxDiffLabel" class="ag-diff-badge">Stage 1 • Easy</div>
        </div>

        <div class="blox-canvas-wrap">
          <canvas id="bloxorzCanvas" width="760" height="570"></canvas>
          <div id="bxWinOverlay" class="ag-win-overlay">
            <div style="font-size:36px;margin-bottom:6px;">🏆</div>
            <div id="bxWinTitle" style="font-size:18px;font-weight:900;color:#4ade80;">Bloxorz Level 1 Clear!</div>
            <p id="bxWinSub" class="muted" style="color:#e2e8f0;margin-top:4px;">Agla level aur zyada kathin hoga!</p>
            <button class="btn btn-success" style="max-width:210px;margin-top:12px;" onclick="advanceToNextBloxorzLevel()">Next Level ▶</button>
          </div>
        </div>

        <div class="blox-legend">
          <span>⬜ Normal Tile</span>
          <span style="color:#fdba74;">🟧 Fragile (Khade Hone Par Tutegi)</span>
          <span style="color:#7dd3fc;">🔘 Switch (Bridge)</span>
        </div>

        <div class="blox-dpad">
          <div></div>
          <button class="blox-btn" onclick="moveBloxorz('UP')">▲</button>
          <div></div>
          <button class="blox-btn" onclick="moveBloxorz('LEFT')">◀</button>
          <button class="blox-btn" style="font-size:12px;" onclick="resetCurrentBloxorzLevel()">↻</button>
          <button class="blox-btn" onclick="moveBloxorz('RIGHT')">▶</button>
          <div></div>
          <button class="blox-btn" onclick="moveBloxorz('DOWN')">▼</button>
          <div></div>
        </div>

        <div class="ag-controls">
          <button class="btn-mini" style="padding:10px;font-size:12.5px;" onclick="resetCurrentBloxorzLevel()">↻ Restart Level</button>
          <button class="btn-mini" style="padding:10px;font-size:12.5px;background:#7c2d12;border-color:#ea580c;" onclick="regenerateDifferentBloxorzMap()">🎲 New Puzzle Map</button>
        </div>
      </div>

      <!-- Game B: Arrow Escape Puzzle -->
      <div id="arrowGameContainer" style="display:none;">
        <div class="section-title">🏹 Arrow Escape Puzzle <span id="arrowExpiryTag" style="font-size:12px;color:#4ade80;"></span></div>
        <p class="muted" style="margin-bottom:8px;">Jis teer (arrow) ka rasta aage se khula hai us par tap karke bahar nikalein. Agar rasta ruka hoga to teer laal (red) hoga!</p>

        <div class="arrow-game-hud">
          <div class="ag-stat">Level: <span id="agLevelNum">1</span></div>
          <div class="ag-stat">Arrows Left: <span id="agArrowsLeft">0</span></div>
          <div id="agDifficultyLabel" class="ag-diff-badge">Easy • 6×6</div>
        </div>

        <div class="arrow-canvas-wrap">
          <canvas id="arrowPuzzleCanvas" width="720" height="720"></canvas>
          <div id="agWinOverlay" class="ag-win-overlay">
            <div style="font-size:36px;margin-bottom:6px;">🎉</div>
            <div id="agWinTitle" style="font-size:18px;font-weight:900;color:#4ade80;">Level 1 Complete!</div>
            <p class="muted" style="color:#e2e8f0;margin-top:4px;">Agla level aur zyada kathin hoga!</p>
            <button class="btn btn-success" style="max-width:210px;margin-top:12px;" onclick="advanceToNextArrowLevel()">Next Level ▶</button>
          </div>
        </div>

        <div class="ag-controls">
          <button class="btn-mini" style="padding:10px;font-size:12.5px;" onclick="resetCurrentArrowLevel()">↻ Restart Level</button>
          <button class="btn-mini" style="padding:10px;font-size:12.5px;background:#1e3a8a;border-color:#3b82f6;" onclick="showArrowHint()">💡 Hint (Free Path)</button>
        </div>
      </div>
    </div>

    <!-- Tab 4: Recharge Plans & Data Packs -->
    <div id="viewRecharge" class="section-card">
      <div id="vipPlanManager" style="display:none;background:#1e293b;border:1px solid #facc15;border-radius:14px;padding:12px;margin-bottom:14px;">
        <div class="section-title" style="color:#facc15;">👑 Live VIP Admin Manager (9120468311)</div>

        <div class="vip-admin-tabs">
          <button id="vipModePlanBtn" class="vip-admin-tab-btn active" onclick="switchVipCreatorMode('PLAN')">+ Create Plan</button>
          <button id="vipModeDpBtn" class="vip-admin-tab-btn" onclick="switchVipCreatorMode('DATAPACK')">+ Create Data Pack</button>
        </div>

        <div id="vipRegularPlanForm">
          <input type="hidden" id="editPlanId" />
          <input type="number" id="planPriceInput" class="text-input" placeholder="Plan Price (₹ me, e.g. 349)" />
          <input type="number" id="planValidityInput" class="text-input" placeholder="Validity (Days me, e.g. 28)" />
          <select id="planBenefitInput" class="select-box">
            <option value="ALL">Teeno Open Honge (Calendar + Weather + Games)</option>
            <option value="BOTH">Calendar + Weather Open Honge</option>
            <option value="GAME_ONLY">Keval Games Open Honge (Bloxorz + Arrow)</option>
            <option value="CALENDAR_ONLY">Keval Calendar Open Hoga</option>
            <option value="WEATHER_ONLY">Keval Weather Open Hoga</option>
          </select>
          <select id="planNetworkInput" class="select-box" onchange="onPlanNetworkTypeChange()">
            <option value="4G">4G Network (Total Data + Per Day GB)</option>
            <option value="5G">5G Network (Unlimited Data)</option>
          </select>
          <div id="plan4gDataFields">
            <input type="number" step="0.1" id="planTotalGbInput" class="text-input" placeholder="Total Data (GB me, e.g. 50 — 1 GB = 1000 MB)" />
            <input type="number" step="0.1" id="planPerDayGbInput" class="text-input" placeholder="Per Day Data (GB/Day me, e.g. 1 ya 1.5 ya 2)" />
          </div>
          <div id="plan5gUnlimitedNote" style="display:none;margin-top:8px;padding:8px 10px;border-radius:8px;background:rgba(225,29,72,0.16);border:1px solid #fb7185;color:#fecdd3;font-size:12px;font-weight:700;">
            ⚡ TRUE 5G Unlimited Data select hai — Data aur Per Day GB dalne ki zarurat nahi hai.
          </div>
          <button id="savePlanBtn" class="btn btn-success" onclick="saveVipPlan()">Plan Create &amp; Live Sync Karein</button>
          <button id="cancelEditBtn" class="btn-mini" style="display:none;width:100%;margin-top:6px;" onclick="resetPlanForm()">Cancel Edit</button>
        </div>

        <div id="vipDataPackForm" style="display:none;">
          <input type="hidden" id="editDpId" />
          <input type="number" id="dpPriceInput" class="text-input" placeholder="Data Pack Price (₹ me, e.g. 19 ya 49)" />
          <input type="number" id="dpValidityInput" class="text-input" placeholder="Data Pack Validity (Days me, e.g. 1 ya 7)" />
          <input type="number" step="0.1" id="dpTotalGbInput" class="text-input" placeholder="Kul Data (Total GB me, e.g. 1 ya 5 — 1 GB = 1000 MB)" />
          <input type="number" step="0.1" id="dpPerDayGbInput" class="text-input" placeholder="Per Day GB (e.g. 1 ya 2 GB/Day)" />
          <button id="saveDpBtn" class="btn btn-success" onclick="saveVipDataPack()">Data Pack Create &amp; Live Sync Karein</button>
          <button id="cancelDpEditBtn" class="btn-mini" style="display:none;width:100%;margin-top:6px;" onclick="resetDpForm()">Cancel Edit</button>
        </div>

        <div style="margin-top:12px;padding-top:10px;border-top:1px dashed #475569;">
          <div style="font-size:12px;font-weight:800;color:#fde047;">⚙️ Per Minute Kitni MB Kharch Hogi (Set Rate):</div>
          <div style="display:flex;gap:8px;align-items:center;margin-top:6px;">
            <input type="number" step="1" min="1" id="adminMbRateInput" class="text-input" style="margin-top:0;" placeholder="MB per minute (Default: 5)" />
            <button class="btn-mini" style="background:#facc15;color:#0f172a;padding:11px 14px;white-space:nowrap;" onclick="saveAdminMbRate()">Set MB/Min</button>
          </div>
          <div id="currentMbRateInfo" class="muted" style="margin-top:4px;color:#cbd5e1;">Abhi rate: 5 MB / minute</div>
        </div>
      </div>

      <div id="pending4hrBanner" class="pending-4hr-note">
        ⏳ 4-Hour Pending Order Active: <span id="pending4hrText"></span>
        <button class="btn-mini" style="margin-top:6px;display:block;" onclick="reopenPending4hrOrder()">Screenshot / Photo Upload Karein</button>
      </div>

      <div id="plansListSection">
        <div class="recharge-subtabs">
          <button id="subTabPlansBtn" class="r-subtab active" onclick="switchRechargeCategory('PLAN')">Recharge Plans</button>
          <button id="subTabDataPacksBtn" class="r-subtab" onclick="switchRechargeCategory('DATAPACK')">Data Packs (Add-on)</button>
        </div>

        <div id="regularPlansWrapper">
          <div class="section-title">Recharge Plans <span style="font-size:11px;color:#4ade80;font-weight:600;">• Live Synced</span></div>
          <div id="plansList" class="plans-stack"></div>
        </div>

        <div id="dataPacksWrapper" style="display:none;">
          <div class="section-title">Data Packs (Add-on MB/GB) <span style="font-size:11px;color:#38bdf8;font-weight:600;">• Active Plan Zaruri</span></div>
          <div id="dataPacksList" class="plans-stack"></div>
        </div>
      </div>

      <div id="planDetailsSheet" class="details-sheet">
        <div class="ds-nav-bar">
          <button class="ds-back-arrow" onclick="backToPlansList()">&lt;</button>
          <div>
            <div class="ds-nav-title">Recharge</div>
            <div class="ds-nav-phone" id="dsTopPhone">9120468311</div>
          </div>
        </div>

        <div class="ds-head">
          <div class="ds-price" id="dsPrice"><span class="rs-wrap"><span class="rs-sym">₹</span>0</span></div>
          <button class="ds-change-link" onclick="backToPlansList()">Change plan</button>
        </div>
        <div class="ds-badge" id="dsBadge">PLAN DETAILS</div>

        <div class="ds-title-row">
          <div class="ds-section-heading">Plan details</div>
          <div class="ds-true-5g" id="dsNetworkBadge">TRUE 5G</div>
        </div>

        <div class="ds-grid" id="dsGridContainer"></div>

        <div id="noActivePlanDataPackWarning" class="no-plan-warning">
          ⚠️ Aapke paas abhi koi active base plan nahi hai. Pehle Recharge Plan lein, tabhi Data Pack kharid sakte hain.
        </div>

        <button id="dsPayBtn" class="pay-cta-btn" onclick="openPayMethodsAfterPayClick()">Pay ₹0</button>
      </div>

      <div id="payMethodsBox" class="pay-methods-box">
        <div class="pm-section-lbl">UPI</div>
        <div class="pay-qr-row" onclick="openFullScreenQr()">
          <div class="pay-qr-left">
            <div class="qr-glyph">▦</div>
            <span>Pay via QR (User 2 ke Phone se Scan Karein)</span>
          </div>
          <span style="font-size:18px;font-weight:800;color:#475569;">&gt;</span>
        </div>

        <div class="pm-section-lbl">UPI Apps</div>
        <div class="upi-apps-list">
          <button class="upi-choice-btn" onclick="openUpiAppDirect('phonepe')">
            <span class="upi-logo-dot dot-phonepe">Pe</span>
            <span>PhonePe</span>
          </button>
          <button class="upi-choice-btn" onclick="openUpiAppDirect('paytm')">
            <span class="upi-logo-dot dot-paytm">Pt</span>
            <span>Paytm</span>
          </button>
          <button class="upi-choice-btn" onclick="openUpiAppDirect('navi')">
            <span class="upi-logo-dot dot-navi">Nv</span>
            <span>Navi</span>
          </button>
          <button class="upi-choice-btn" onclick="openUpiAppDirect('gpay')">
            <span class="upi-logo-dot dot-gpay">G</span>
            <span>Google Pay</span>
          </button>
        </div>

        <div id="appNotInstalledAlert" class="not-installed-banner">ye app install nahi he</div>
      </div>
    </div>

    <!-- Tab 5: My Plan -->
    <div id="viewMyPlan" class="section-card">
      <div id="vipFreeOfferCreator" class="vip-free-box">
        <div class="section-title" style="color:#facc15;">👑 Live VIP Free Offer Control (9120468311)</div>
        <input type="text" id="freeOfferNameInput" class="text-input" placeholder="Free Offer Ka Naam (e.g. Maha Diwali Free Pass)" />
        <input type="number" id="freeOfferDaysInput" class="text-input" placeholder="Kitne Din Tak Free (Days, e.g. 7)" />
        <select id="freeOfferScopeInput" class="select-box">
          <option value="ALL">Free Me Kya Chalega: Calendar + Weather + Games (Teeno)</option>
          <option value="BOTH">Free Me Kya Chalega: Calendar + 7-Day Weather</option>
          <option value="GAME_ONLY">Free Me Kya Chalega: Keval Games (Bloxorz + Arrow)</option>
          <option value="CALENDAR_ONLY">Free Me Kya Chalega: Keval Calendar</option>
          <option value="WEATHER_ONLY">Free Me Kya Chalega: Keval 7-Day Weather</option>
        </select>
        <button class="btn btn-success" onclick="publishGlobalFreeOffer()">Done (Sabhi Phone Me Live Karein)</button>

        <div id="vipActiveFreeOfferPanel" class="vip-active-offer-bar" style="display:none;">
          <div id="vipActiveFreeOfferText" style="font-size:12px;font-weight:700;color:#fde047;"></div>
          <button class="btn btn-danger" style="padding:9px;font-size:12px;" onclick="removeGlobalFreeOfferByVip()">Sabhi User Se Free Offer Hatayein</button>
        </div>
      </div>

      <div class="section-title">My Plan</div>
      <div id="myPlanContent"></div>
    </div>

    <!-- Tab 6: Message Box Tab -->
    <div id="viewMessage" class="section-card">
      <div class="section-title">📩 Message Box</div>
      <div id="activeSmsTargetBadge" class="muted" style="margin-bottom:8px;color:#38bdf8;font-weight:700;"></div>
      <div id="messageList" class="msg-list"></div>
      <div id="noMessageHint" class="muted">Abhi koi message nahi hai.</div>
    </div>

    <!-- Tab 7: VIP SYSTEM TAB (9120468311 Only) -->
    <div id="viewSystem" class="section-card">
      <div class="sys-idea-card">
        <div class="section-title" style="color:#facc15;">⚙️ System Command Center (VIP Only)</div>
        <p class="muted" style="color:#cbd5e1;">
          Jo bhi naya offer, plan, data pack, MB rate ya announcement ka idea aapke dimaag me aaye — bas neeche likh dein. System use samajhkar turant sabhi users ke liye <b>ACTIVE</b> kar dega!
        </p>

        <textarea id="vipSystemIdeaInput" class="idea-textarea" placeholder="Apna idea yaha likhein... e.g. Diwali offer 5 din free all, ya 500 MB free data sabko, ya ₹199 ka 14 din wala plan banao..."></textarea>

        <div class="sys-chip-row">
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('Diwali Free Pass 5 din free all')">+ Free Pass Idea</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('Sabko 500 MB free data bonus 2 din')">+ Free Data Bonus</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('₹199 ka 14 din 1.5gb/day all plan banao')">+ New Plan Idea</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('₹29 ka 2 gb 3 din data pack banao')">+ Data Pack Idea</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('mb rate 2 per minute kar do')">+ Change MB Rate</span>
          <span class="sys-example-chip" onclick="fillSystemIdeaExample('Sabhi free offer band karo')">+ Stop Free Offer</span>
        </div>

        <button class="btn" style="background:#facc15;color:#0f172a;font-weight:900;margin-top:10px;" onclick="executeVipSystemIdea()">🚀 System Me Idea Activate Karein</button>

        <div id="sysIdeaResultPreview" class="sys-preview-box"></div>
      </div>

      <div class="section-title" style="color:#fde047;">📌 Active System Ideas &amp; Live Status</div>
      <div id="sysActiveIdeasList" class="muted">Abhi koi custom system idea active nahi hai.</div>
    </div>
  </div>
</div>

<!-- Full Screen QR Modal -->
<div id="fullQrModal" class="full-qr-modal">
  <div class="fqr-inner">
    <div class="fqr-header">
      <button class="fqr-back" onclick="closeFullScreenQr()">&lt;</button>
      <div class="fqr-title">Payment</div>
    </div>
    <div class="fqr-payable">Amount payable: <b id="fqrAmount">₹0</b></div>
    <div class="fqr-paying-for">Paying for: <b id="fqrPayingFor">-</b></div>

    <div class="fqr-card-shell">
      <div class="fqr-card-amt" id="fqrCardAmt">₹0</div>
      <div class="fqr-box">
        <div id="realQrCodeContainer"></div>
      </div>
      <div class="fqr-share-row">
        <button class="fqr-share-btn" onclick="shareFullQr()" aria-label="Share QR">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="18" cy="5" r="3"></circle>
            <circle cx="6" cy="12" r="3"></circle>
            <circle cx="18" cy="19" r="3"></circle>
            <line x1="8.59" y1="13.51" x2="15.42" y2="17.49"></line>
            <line x1="15.41" y1="6.51" x2="8.59" y2="10.49"></line>
          </svg>
        </button>
      </div>
      <div class="fqr-status">
        <span>Fetching your payment status</span>
        <span class="fqr-spin"></span>
      </div>
    </div>

    <div class="fqr-scan-lbl">Is QR ko User 2 ke phone ke UPI app se scan karke pay karein</div>
    <div class="fqr-icons">
      <div class="fqr-icon">CRED</div>
      <div class="fqr-icon">GPay</div>
      <div class="fqr-icon">Pay</div>
      <div class="fqr-icon">HDFC</div>
      <div class="fqr-icon">BHIM</div>
      <div class="fqr-icon">Paytm</div>
      <div class="fqr-icon">UPI</div>
    </div>
    <div class="fqr-more">&amp; more</div>

    <div class="fqr-powered">Powered by <b>7355055313@ibl</b> • <span id="fqrOrder">4-Hr Valid</span></div>

    <button class="btn btn-success" onclick="revealScreenshotInsideQr()">Payment Ho Gaya — Screen Photo / Screenshot Upload Karein</button>

    <div id="qrScreenshotBox" class="qr-ss-panel">
      <div class="section-title" style="margin-bottom:4px;">Payment Screen Photo / Screenshot Upload Karein</div>
      <p class="muted">Target Number: <b id="qrSsPhoneLabel" style="color:#4ade80;">-</b> | Session: <b id="qrSsOrderLabel" style="color:#38bdf8;">-</b></p>
      <p class="muted" style="color:#bae6fd;margin-top:3px;">✅ Payment success screen ki saaf camera photo ya original screenshot upload karein.</p>
      <p class="muted" style="color:#fca5a5;margin-top:3px;">⚠️ Whitener/Brush, text edit, AI generated/AI edited image, ya pehle use ho chuka proof turant Failed hoga.</p>

      <div class="upload-mode-grid">
        <button type="button" class="btn btn-cam" style="margin-top:0;padding:10px 8px;font-size:12px;" onclick="triggerCameraCapture()">📷 Camera se Photo Lein</button>
        <button type="button" class="btn" style="margin-top:0;padding:10px 8px;font-size:12px;background:#334155;color:#fff;" onclick="triggerGalleryPick()">🖼️ Gallery se Chunein</button>
      </div>

      <input type="file" id="ssCameraInput" accept="image/*" capture="environment" style="display:none;" onchange="onScreenshotChange(event)" />
      <input type="file" id="ssInput" class="file-input" accept="image/*" onchange="onScreenshotChange(event)" />
      <img id="ssPreview" class="preview-img" alt="Payment Proof Preview" />
      <button id="verifySsBtn" class="btn btn-success" disabled onclick="verifyScreenshotAndUnlock()">Verify Payment &amp; Activate</button>
      <div id="ssReport" class="checklist" style="display:none;"></div>
    </div>
  </div>
</div>

<script>
  const LIVE_DB_URL = "https://prepaid-live-sync-default-rtdb.firebaseio.com/app_v1";

  const VIP_PHONE = "9120468311";
  const SIM_PORTAL_TRIGGER_PHONE = "9696898751";
  const PREACTIVE_ASJAD_PHONE = "9569981484";
  const SIM_REGISTRATION_PRICE = 5;

  const UPI_ID = "7355055313@ibl";
  const MERCHANT_PHONE = "7355055313";
  const PAYEE_NAME = "Sumaiyya Khatoon";
  const FOUR_HOURS_MS = 4 * 60 * 60 * 1000;
  const TEN_HOURS_MS = 10 * 60 * 60 * 1000;
  const TWENTY_FOUR_HOURS_MS = 24 * 60 * 60 * 1000;
  const ONE_HOUR_MS = 60 * 60 * 1000;
  const ONE_MINUTE_MS = 60 * 1000;
  const MB_PER_GB = 1000;

  const INDIA_STATES_PLACES = {
    "Uttar Pradesh": ["Lucknow", "Varanasi", "Kanpur", "Agra", "Prayagraj", "Gorakhpur", "Noida", "Barabanki", "Faizabad"],
    "Bihar": ["Patna", "Gaya", "Muzaffarpur", "Bhagalpur", "Darbhanga", "Purnia"],
    "Maharashtra": ["Mumbai", "Pune", "Nagpur", "Nashik", "Aurangabad", "Thane"],
    "Rajasthan": ["Jaipur", "Jodhpur", "Udaipur", "Kota", "Ajmer", "Bikaner"],
    "Madhya Pradesh": ["Bhopal", "Indore", "Jabalpur", "Gwalior", "Ujjain", "Rewa"],
    "Delhi": ["New Delhi", "Dwarka", "Rohini", "Saket", "Shahdara"],
    "Gujarat": ["Ahmedabad", "Surat", "Vadodara", "Rajkot", "Bhavnagar", "Jamnagar"],
    "West Bengal": ["Kolkata", "Howrah", "Siliguri", "Durgapur", "Asansol"],
    "Tamil Nadu": ["Chennai", "Coimbatore", "Madurai", "Tiruchirappalli", "Salem"],
    "Karnataka": ["Bengaluru", "Mysuru", "Hubballi", "Mangaluru", "Belagavi"],
    "Telangana": ["Hyderabad", "Warangal", "Nizamabad", "Karimnagar"],
    "Punjab": ["Chandigarh", "Ludhiana", "Amritsar", "Jalandhar", "Patiala"],
    "Haryana": ["Gurugram", "Faridabad", "Panipat", "Karnal", "Hisar"],
    "Jharkhand": ["Ranchi", "Jamshedpur", "Dhanbad", "Bokaro"],
    "Chhattisgarh": ["Raipur", "Bhilai", "Bilaspur", "Korba"],
    "Odisha": ["Bhubaneswar", "Cuttack", "Rourkela", "Puri"],
    "Assam": ["Guwahati", "Dibrugarh", "Silchar", "Jorhat"],
    "Uttarakhand": ["Dehradun", "Haridwar", "Haldwani", "Nainital"],
    "Himachal Pradesh": ["Shimla", "Manali", "Dharamshala", "Mandi"],
    "Kerala": ["Kochi", "Thiruvananthapuram", "Kozhikode", "Thrissur"]
  };

  const DEFAULT_PLANS = [
    { id: "p_4g_44", kind: "PLAN", price: 44, days: 3, benefit: "CALENDAR_ONLY", networkType: "4G", totalGb: 3, perDayGb: 1, tag: "4G CALENDAR PACK" },
    { id: "p_4g_99", kind: "PLAN", price: 99, days: 7, benefit: "GAME_ONLY", networkType: "4G", totalGb: 7, perDayGb: 1, tag: "4G GAMES PACK (BLOXORZ + ARROW)" },
    { id: "p_4g_155", kind: "PLAN", price: 155, days: 15, benefit: "ALL", networkType: "4G", totalGb: 15, perDayGb: 1, tag: "4G ALL-IN-ONE PACK" },
    { id: "p_5g_349", kind: "PLAN", price: 349, days: 28, benefit: "ALL", networkType: "5G", totalGb: 0, perDayGb: 0, tag: "5G + UNLIMITED DATA" },
    { id: "p_4g_399", kind: "PLAN", price: 399, days: 22, benefit: "BOTH", networkType: "4G", totalGb: 22, perDayGb: 1, tag: "4G 22 GB • CALENDAR + 7-DAY WEATHER" }
  ];

  const DEFAULT_DATA_PACKS = [
    { id: "dp_19", kind: "DATAPACK", price: 19, days: 1, benefit: "DATA_ADDON", networkType: "4G", totalGb: 1, perDayGb: 1, tag: "DATA PACK • 1 GB" },
    { id: "dp_49", kind: "DATAPACK", price: 49, days: 3, benefit: "DATA_ADDON", networkType: "4G", totalGb: 3, perDayGb: 1, tag: "DATA PACK • 3 GB" },
    { id: "dp_99", kind: "DATAPACK", price: 99, days: 7, benefit: "DATA_ADDON", networkType: "4G", totalGb: 7, perDayGb: 1, tag: "DATA PACK • 7 GB" }
  ];

  let currentUserPhone = null;
  let currentUserOwnerName = "";
  let currentUserState = "";
  let pendingConfirmationPayload = null;
  let selectedPlan = null;
  let activeSessionId = null;
  let activePaymentChannel = "QR";
  let selectedProofFile = null;
  let calDate = new Date();
  let lastResultWasSuccess = false;
  let activeRechargeCategory = "PLAN";
  let activeGameMode = "BLOXORZ";

  let pendingSimPurchase = null;
  let registeredNumbersCache = {};

  let livePlansCache = [...DEFAULT_PLANS];
  let liveDataPacksCache = [...DEFAULT_DATA_PACKS];
  let liveFreeOfferCache = null;
  let liveMbPerMinute = 5;
  let liveSystemIdeasCache = [];
  let liveBonusDataOfferCache = null;

  function formatRupeeHtml(amount) {
    return `<span class="rs-wrap"><span class="rs-sym">₹</span>${amount}</span>`;
  }

  function formatMbOrGb(mbValue) {
    const cleanMb = Math.max(0, Math.round(mbValue));
    if (cleanMb >= MB_PER_GB) {
      const gb = cleanMb / MB_PER_GB;
      const formatted = Number.isInteger(gb) ? gb.toString() : gb.toFixed(2).replace(/\.?0+$/, "");
      return `${formatted} GB`;
    }
    return `${cleanMb} MB`;
  }

  function getTodayDateKey() {
    const d = new Date();
    return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
  }

  async function dbGet(path) {
    try {
      const res = await fetch(`${LIVE_DB_URL}/${path}.json?t=${Date.now()}`, { cache: "no-store" });
      if (!res.ok) return null;
      return await res.json();
    } catch (e) {
      return null;
    }
  }

  async function dbPut(path, data) {
    try {
      const res = await fetch(`${LIVE_DB_URL}/${path}.json`, {
        method: "PUT",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(data)
      });
      return res.ok;
    } catch (e) {
      return false;
    }
  }

  /* =========================================================================
     VIP SYSTEM IDEA ENGINE (ADMIN 9120468311)
     ========================================================================= */
  function fillSystemIdeaExample(text) {
    const inp = document.getElementById("vipSystemIdeaInput");
    if (inp) inp.value = text;
  }

  async function executeVipSystemIdea() {
    if (!isVipUser()) return;
    const rawText = (document.getElementById("vipSystemIdeaInput").value || "").trim();
    if (!rawText) {
      alert("Pehle apna offer ya system idea likhein!");
      return;
    }

    const lower = rawText.toLowerCase();
    const previewBox = document.getElementById("sysIdeaResultPreview");
    const now = Date.now();
    let resultMsg = "";
    let ideaType = "ANNOUNCEMENT";

    // Helper: extract numbers
    const priceMatch = rawText.match(/(?:₹|rs\.?|rupee|price)\s*(\d+)/i);
    const daysMatch = rawText.match(/(\d+)\s*(?:din|day|days)/i);
    const gbMatch = rawText.match(/(\d+(?:\.\d+)?)\s*gb(?!\/)/i);
    const mbMatch = rawText.match(/(\d+)\s*mb/i);
    const perDayGbMatch = rawText.match(/(\d+(?:\.\d+)?)\s*gb\s*(?:\/|per)\s*day/i);

    const parsedDays = daysMatch ? Math.max(1, parseInt(daysMatch[1], 10)) : 3;
    const parsedPrice = priceMatch ? Math.max(1, parseInt(priceMatch[1], 10)) : null;

    const wantsStopOffer = /(band|hata|stop|remove|off|delete).*(offer|pass|free|banner|announcement)/.test(lower) ||
      /(offer|pass|free|banner|announcement).*(band|hata|stop|remove|off|delete)/.test(lower);

    const wantsMbRate = /(mb\s*rate|rate\s*mb|per\s*minute|\/min)/.test(lower) && /\d+/.test(lower);
    const wantsDataPack = /(data\s*pack|addon|add-on|booster)/.test(lower) && parsedPrice !== null;
    const wantsNewPlan = /(plan|recharge)/.test(lower) && parsedPrice !== null && !wantsDataPack;
    const wantsBonusData = /(free|bonus|gift|extra|sabko)/.test(lower) && (mbMatch || gbMatch) && !wantsNewPlan && !wantsDataPack;
    const wantsFreePass = /(free|pass|offer|muft)/.test(lower) && !wantsStopOffer && !wantsBonusData && !wantsNewPlan && !wantsDataPack;

    if (wantsStopOffer) {
      ideaType = "STOP_OFFER";
      liveFreeOfferCache = null;
      liveBonusDataOfferCache = null;
      liveSystemIdeasCache = [];
      localStorage.removeItem("global_vip_free_offer_v1");
      localStorage.removeItem("global_bonus_data_offer_v1");
      localStorage.setItem("global_system_ideas_v1", "[]");
      await Promise.all([
        dbPut("free_offer", null),
        dbPut("bonus_data_offer", null),
        dbPut("system_ideas", [])
      ]);
      resultMsg = `✅ Sabhi free offers, bonus data offers aur live system banners band kar diye gaye hain.`;
    } else if (wantsMbRate) {
      ideaType = "MB_RATE";
      const rateMatch = rawText.match(/(\d+(?:\.\d+)?)/);
      const newRate = rateMatch ? Math.max(1, parseFloat(rateMatch[1])) : 5;
      liveMbPerMinute = newRate;
      localStorage.setItem("admin_mb_per_min_v1", String(newRate));
      await dbPut("mb_per_minute", newRate);
      updateAdminMbRateUi();
      resultMsg = `✅ Per minute MB deduction rate update ho gaya: <b>${newRate} MB / minute</b>.`;
    } else if (wantsDataPack) {
      ideaType = "NEW_DATAPACK";
      const totalGb = gbMatch ? parseFloat(gbMatch[1]) : (mbMatch ? parseFloat((parseInt(mbMatch[1], 10) / MB_PER_GB).toFixed(2)) : 1);
      const perDayGb = perDayGbMatch ? parseFloat(perDayGbMatch[1]) : totalGb;
      const newDp = {
        id: "dp_sys_" + now,
        kind: "DATAPACK",
        price: parsedPrice,
        days: parsedDays,
        benefit: "DATA_ADDON",
        networkType: "4G",
        totalGb,
        perDayGb,
        tag: `DATA PACK • ${totalGb} GB`
      };
      const packs = [...getDataPacks(), newDp];
      liveDataPacksCache = packs;
      localStorage.setItem("custom_datapacks_v5", JSON.stringify(packs));
      await dbPut("data_packs", packs);
      renderDataPacks();
      resultMsg = `✅ Naya Data Pack live ho gaya: <b>₹${parsedPrice} • ${totalGb} GB • ${parsedDays} Days</b> (Recharge → Data Packs me dikhega).`;
    } else if (wantsNewPlan) {
      ideaType = "NEW_PLAN";
      const is5g = lower.includes("5g") || lower.includes("unlimited");
      const benefit = lower.includes("game") && !lower.includes("all") && !lower.includes("teen")
        ? "GAME_ONLY"
        : (lower.includes("calendar") && !lower.includes("weather") && !lower.includes("all")
          ? "CALENDAR_ONLY"
          : (lower.includes("weather") && !lower.includes("calendar") && !lower.includes("all")
            ? "WEATHER_ONLY"
            : (lower.includes("both") || (lower.includes("calendar") && lower.includes("weather") && !lower.includes("game"))
              ? "BOTH"
              : "ALL")));
      const totalGb = is5g ? 0 : (gbMatch ? parseFloat(gbMatch[1]) : (perDayGbMatch ? parseFloat(perDayGbMatch[1]) * parsedDays : parsedDays));
      const perDayGb = is5g ? 0 : (perDayGbMatch ? parseFloat(perDayGbMatch[1]) : Math.max(1, +(totalGb / parsedDays).toFixed(1)));
      const newPlan = {
        id: "plan_sys_" + now,
        kind: "PLAN",
        price: parsedPrice,
        days: parsedDays,
        benefit,
        networkType: is5g ? "5G" : "4G",
        totalGb,
        perDayGb,
        tag: is5g ? `5G + ${benefitText(benefit).toUpperCase()}` : `4G ${totalGb} GB • ${benefitText(benefit).toUpperCase()}`
      };
      const plans = [...getPlans(), newPlan];
      livePlansCache = plans;
      localStorage.setItem("custom_plans_v5", JSON.stringify(plans));
      await dbPut("plans", plans);
      renderPlans();
      resultMsg = `✅ Naya Recharge Plan live ho gaya: <b>₹${parsedPrice} • ${parsedDays} Days • ${is5g ? "5G Unlimited" : totalGb + " GB"} • ${benefitText(benefit)}</b>.`;
    } else if (wantsBonusData) {
      ideaType = "BONUS_DATA";
      const bonusMb = gbMatch ? Math.round(parseFloat(gbMatch[1]) * MB_PER_GB) : (mbMatch ? parseInt(mbMatch[1], 10) : 500);
      const bonusOffer = {
        id: "bonus_" + now,
        title: rawText.slice(0, 60),
        bonusMb,
        days: parsedDays,
        expiresAt: now + parsedDays * 24 * 60 * 60 * 1000
      };
      liveBonusDataOfferCache = bonusOffer;
      localStorage.setItem("global_bonus_data_offer_v1", JSON.stringify(bonusOffer));
      await dbPut("bonus_data_offer", bonusOffer);
      resultMsg = `✅ Sabhi users ke liye <b>${formatMbOrGb(bonusMb)} Free Data Bonus</b> (${parsedDays} Days) live ho gaya! Users banner se claim kar sakte hain.`;
    } else if (wantsFreePass) {
      ideaType = "FREE_OFFER";
      const scope = lower.includes("game") && !lower.includes("all") && !lower.includes("teen")
        ? "GAME_ONLY"
        : (lower.includes("calendar") && !lower.includes("weather") && !lower.includes("all")
          ? "CALENDAR_ONLY"
          : (lower.includes("weather") && !lower.includes("calendar") && !lower.includes("all")
            ? "WEATHER_ONLY"
            : (lower.includes("both") ? "BOTH" : "ALL")));
      const cleanName = rawText.replace(/\d+\s*(?:din|day|days)/ig, "").trim().slice(0, 42) || "VIP Special Free Offer";
      const offer = {
        id: "free_sys_" + now,
        name: cleanName,
        days: parsedDays,
        scope,
        expiresAt: now + parsedDays * 24 * 60 * 60 * 1000
      };
      liveFreeOfferCache = offer;
      localStorage.setItem("global_vip_free_offer_v1", JSON.stringify(offer));
      await dbPut("free_offer", offer);
      resultMsg = `✅ Free Offer sabhi phones me ACTIVE ho gaya: <b>"${escapeHtmlText(cleanName)}" (${parsedDays} Days • ${benefitText(scope)})</b>.`;
    } else {
      ideaType = "ANNOUNCEMENT";
      resultMsg = `✅ Aapka System Idea live announcement banner ke roop me sabhi users ke phone par ACTIVE ho gaya hai.`;
    }

    if (ideaType !== "STOP_OFFER") {
      const ideaEntry = {
        id: "idea_" + now,
        type: ideaType,
        text: rawText,
        summary: resultMsg.replace(/<[^>]+>/g, ""),
        createdAt: now,
        active: true
      };
      liveSystemIdeasCache = [ideaEntry, ...liveSystemIdeasCache.filter(x => x && x.active)].slice(0, 12);
      localStorage.setItem("global_system_ideas_v1", JSON.stringify(liveSystemIdeasCache));
      await dbPut("system_ideas", liveSystemIdeasCache);
    }

    document.getElementById("vipSystemIdeaInput").value = "";
    previewBox.innerHTML = resultMsg;
    previewBox.style.display = "block";
    renderSystemIdeasList();
    renderLiveSystemBanner();
    refreshModuleLocks();
    if (document.getElementById("viewMyPlan").classList.contains("active-view")) {
      renderMyPlanTab();
    }
  }

  async function removeSystemIdeaById(id) {
    if (!isVipUser()) return;
    liveSystemIdeasCache = liveSystemIdeasCache.filter(x => x.id !== id);
    localStorage.setItem("global_system_ideas_v1", JSON.stringify(liveSystemIdeasCache));
    await dbPut("system_ideas", liveSystemIdeasCache);
    renderSystemIdeasList();
    renderLiveSystemBanner();
  }

  function renderSystemIdeasList() {
    const host = document.getElementById("sysActiveIdeasList");
    if (!host) return;
    if (!liveSystemIdeasCache || !liveSystemIdeasCache.length) {
      host.innerHTML = `<div class="muted">Abhi koi custom system idea active nahi hai.</div>`;
      return;
    }
    host.innerHTML = liveSystemIdeasCache.map(item => `
      <div class="sys-log-item">
        <div class="sys-log-head">
          <span class="sys-badge-type">${escapeHtmlText(item.type)}</span>
          <button class="sms-del-mini" onclick="removeSystemIdeaById('${item.id}')">Remove</button>
        </div>
        <div style="color:#f8fafc;font-weight:700;">"${escapeHtmlText(item.text)}"</div>
        <div style="color:#94a3b8;font-size:11px;margin-top:3px;">${escapeHtmlText(item.summary || "")} • ${formatImageMessageDateTime(item.createdAt)}</div>
      </div>
    `).join("");
  }

  function renderLiveSystemBanner() {
    const banner = document.getElementById("liveSystemBanner");
    const txtEl = document.getElementById("liveSystemBannerText");
    const claimBtn = document.getElementById("liveSystemClaimBtn");
    if (!banner || !txtEl || !claimBtn) return;

    const bonus = liveBonusDataOfferCache;
    const bonusActive = bonus && bonus.expiresAt && Date.now() < bonus.expiresAt;
    const claimedKey = bonusActive ? `claimed_bonus_${currentUserPhone}_${bonus.id}` : "";
    const alreadyClaimed = bonusActive && localStorage.getItem(claimedKey) === "1";

    const latestAnn = (liveSystemIdeasCache || []).find(x => x.type === "ANNOUNCEMENT" && x.active);

    if (bonusActive && !alreadyClaimed && !isVipUser()) {
      txtEl.innerHTML = `🎁 <b>VIP Live Offer:</b> ${escapeHtmlText(bonus.title)} — <b>${formatMbOrGb(bonus.bonusMb)} Free Data</b> (${bonus.days} Days)`;
      claimBtn.style.display = "inline-block";
      banner.classList.add("active");
    } else if (latestAnn) {
      txtEl.innerHTML = `📢 <b>Admin System Update:</b> ${escapeHtmlText(latestAnn.text)}`;
      claimBtn.style.display = "none";
      banner.classList.add("active");
    } else {
      banner.classList.remove("active");
    }
  }

  function claimLiveSystemBonusData() {
    const bonus = liveBonusDataOfferCache;
    if (!bonus || !currentUserPhone || isVipUser()) return;
    const claimedKey = `claimed_bonus_${currentUserPhone}_${bonus.id}`;
    if (localStorage.getItem(claimedKey) === "1") {
      alert("Aap yeh bonus data pehle hi claim kar chuke hain.");
      return;
    }

    const now = Date.now();
    const cur = getUserAccountData();
    const addMb = Math.max(50, bonus.bonusMb || 500);
    const expiresAt = now + (bonus.days || 2) * 24 * 60 * 60 * 1000;

    if (cur.activeDataPack && cur.activeDataPack.expiresAt > now) {
      cur.activeDataPack.totalRemainingMb += addMb;
      cur.activeDataPack.todayRemainingMb += addMb;
      cur.activeDataPack.expiresAt = Math.max(cur.activeDataPack.expiresAt, expiresAt);
    } else {
      cur.activeDataPack = {
        id: bonus.id,
        price: 0,
        days: bonus.days || 2,
        totalGb: +(addMb / MB_PER_GB).toFixed(2),
        perDayGb: +(addMb / MB_PER_GB).toFixed(2),
        totalRemainingMb: addMb,
        todayRemainingMb: addMb,
        lastResetDate: getTodayDateKey(),
        expiresAt
      };
    }
    cur.lastMbTickAt = now;
    saveUserAccountData(cur);
    localStorage.setItem(claimedKey, "1");

    alert(`🎉 Badhai ho! Aapke account me ${formatMbOrGb(addMb)} Free Bonus Data add ho gaya hai.`);
    renderLiveSystemBanner();
    refreshModuleLocks();
    renderMyPlanTab();
  }

  /* =========================================================================
     BLUE-HIGHLIGHTED MESSAGE & SMS APP DISPATCH
     ========================================================================= */
  function escapeHtmlText(str) {
    return String(str || "")
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;");
  }

  function syncProfileSmsDisplay() {
    const targetNum = currentUserPhone || "-";
    const smsSub = document.getElementById("userSmsTargetSub");
    const badge = document.getElementById("activeSmsTargetBadge");
    if (smsSub) {
      smsSub.innerText = `💬 SMS: ${targetNum}`;
    }
    if (badge) {
      badge.innerText = `💬 SMS Number: ${targetNum}`;
    }
  }

  function formatImageMessageDateTime(ts) {
    const d = new Date(ts || Date.now());
    const months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];
    const mmm = months[d.getMonth()];
    const dd = d.getDate();
    const hh = String(d.getHours()).padStart(2, "0");
    const mm = String(d.getMinutes()).padStart(2, "0");
    return `${mmm} ${dd}, ${hh}:${mm}`;
  }

  function getExactImagePlainText(m) {
    const isSuccess = m.type === "SUCCESS";
    const statusLine = isSuccess ? "Recharge Successful !" : "Recharge Failed !";
    const planNameVal = Number(m.price || 0).toFixed(1);
    const phoneNum = m.phone || currentUserPhone || "-";
    const is5g = m.networkType === "5G";
    const daysVal = m.days || 1;
    const benefitLabel = m.kind === "DATAPACK" ? "Data Add-on Pack Open" : benefitText(m.benefit);
    const dataSummary = is5g
      ? `Unlimited 5G Data`
      : `${m.totalGb || 1}GB (${m.perDayGb || 1}GB/Day 4G Data)`;
    const txId = m.utr || ("BR" + String(m.rechargedAt || Date.now()).slice(-10));

    return [
      statusLine,
      `Plan Name : ${planNameVal}`,
      `Jio Number : ${phoneNum}`,
      `Entitlement :`,
      `Benefits: ${benefitLabel} | Data: ${dataSummary}. Validity - ${daysVal} Days`,
      `Transaction ID : ${txId}`,
      `View plan details - http://tiny.jio.com/dmyjioplans`,
      `You can check usage details for this recharge by clicking`
    ].join("\n");
  }

  function buildExactImageTemplateHtml(m, inlineStyleMode = false) {
    const isSuccess = m.type === "SUCCESS";
    const titleColor = isSuccess ? "#16a34a" : "#dc2626";
    const titleText = isSuccess ? "Recharge Successful !" : "Recharge Failed !";

    const planNameVal = Number(m.price || 0).toFixed(1);
    const phoneNum = escapeHtmlText(m.phone || currentUserPhone || "-");
    const is5g = m.networkType === "5G";
    const daysVal = escapeHtmlText(m.days || 1);
    const benefitLabel = escapeHtmlText(m.kind === "DATAPACK" ? "Data Add-on Pack Open" : benefitText(m.benefit));
    const txId = escapeHtmlText(m.utr || ("BR" + String(m.rechargedAt || Date.now()).slice(-10)));

    const blueStyle = inlineStyleMode
      ? `style="color:#1d4ed8;text-decoration:underline;font-weight:500;"`
      : `class="msg-blue-hl"`;

    const titleStyle = inlineStyleMode
      ? `style="color:${titleColor};font-size:19px;font-weight:800;margin:0 0 4px 0;"`
      : `class="${isSuccess ? "res-title-green" : "res-title-red"}"`;

    const bodyStyle = inlineStyleMode
      ? `style="color:#1e293b;font-family:'Inter','Segoe UI',sans-serif;font-size:15px;line-height:1.55;background:#ffffff;padding:16px;border-radius:12px;"`
      : ``;

    const lineStyle = inlineStyleMode ? `style="margin:0 0 2px 0;"` : ``;

    const dataLineHtml = is5g
      ? `Data: <span ${blueStyle}>Unlimited 5G</span> Data`
      : `Data: <span ${blueStyle}>${escapeHtmlText(m.totalGb || 1)}GB</span> (<span ${blueStyle}>${escapeHtmlText(m.perDayGb || 1)}GB</span>/Day 4G Data)`;

    return `
      <div ${bodyStyle}>
        <div ${titleStyle}>${titleText}</div>
        <div ${lineStyle}>Plan Name : ${escapeHtmlText(planNameVal)}</div>
        <div ${lineStyle}>Jio Number : <span ${blueStyle}>${phoneNum}</span></div>
        <div ${lineStyle}>Entitlement :</div>
        <div ${lineStyle}>Benefits: <span ${blueStyle}>${benefitLabel}</span> | ${dataLineHtml}. Validity - ${daysVal} Days</div>
        <div ${lineStyle}>Transaction ID : <span ${blueStyle}>${txId}</span></div>
        <div ${lineStyle}>View plan details - <span ${blueStyle}>http://tiny.jio.com/dmyjioplans</span></div>
        <div ${lineStyle}>You can check usage details for this recharge by clicking</div>
      </div>
    `;
  }

  async function copyRichHtmlToClipboard(richHtml, plainText) {
    try {
      if (navigator.clipboard && window.ClipboardItem) {
        const htmlBlob = new Blob([richHtml], { type: "text/html" });
        const textBlob = new Blob([plainText], { type: "text/plain" });
        await navigator.clipboard.write([
          new ClipboardItem({
            "text/html": htmlBlob,
            "text/plain": textBlob
          })
        ]);
        return true;
      }
    } catch (e) {}

    try {
      const tempDiv = document.createElement("div");
      tempDiv.innerHTML = richHtml;
      tempDiv.style.position = "fixed";
      tempDiv.style.left = "-9999px";
      document.body.appendChild(tempDiv);

      const range = document.createRange();
      range.selectNodeContents(tempDiv);
      const sel = window.getSelection();
      sel.removeAllRanges();
      sel.addRange(range);
      const ok = document.execCommand("copy");
      sel.removeAllRanges();
      document.body.removeChild(tempDiv);
      return ok;
    } catch (e) {
      return false;
    }
  }

  async function dispatchMessageToSmsApp(record) {
    const targetNum = String(record.phone || currentUserPhone || "").replace(/\D/g, "");
    if (!targetNum) return;

    const bodyText = getExactImagePlainText(record);
    const richHtml = buildExactImageTemplateHtml(record, true);
    await copyRichHtmlToClipboard(richHtml, bodyText);

    const isIOS = /iPhone|iPad|iPod/i.test(navigator.userAgent);
    const sep = isIOS ? "&" : "?";
    const smsUri = `sms:${encodeURIComponent(targetNum)}${sep}body=${encodeURIComponent(bodyText)}`;

    const link = document.createElement("a");
    link.href = smsUri;
    link.style.display = "none";
    document.body.appendChild(link);
    link.click();
    setTimeout(() => {
      if (link.parentNode) link.parentNode.removeChild(link);
    }, 250);
  }

  /* =========================================================================
     REGISTERED NUMBERS REGISTRY + ACTIVE ₹399 PLAN ON 9569981484 (ASJAD)
     ========================================================================= */
  function getLocalRegisteredNumbers() {
    return JSON.parse(localStorage.getItem("registered_sim_numbers_v1") || "{}");
  }

  function saveLocalRegisteredNumbers(mapObj) {
    localStorage.setItem("registered_sim_numbers_v1", JSON.stringify(mapObj));
  }

  function ensurePreActiveAsjadAccount() {
    const regMap = getLocalRegisteredNumbers();
    if (!regMap[PREACTIVE_ASJAD_PHONE]) {
      regMap[PREACTIVE_ASJAD_PHONE] = {
        phone: PREACTIVE_ASJAD_PHONE,
        ownerName: "Asjad",
        state: "ANY",
        active: true,
        welcomeClaimed: true,
        registeredAt: Date.now()
      };
      saveLocalRegisteredNumbers(regMap);
    }

    const asjadKey = `user_access_${PREACTIVE_ASJAD_PHONE}`;
    const existingRaw = localStorage.getItem(asjadKey);
    const existingParsed = existingRaw ? JSON.parse(existingRaw) : null;

    if (!existingParsed || !existingParsed.activePlanRecord || existingParsed.activePlanRecord.id !== "pre_asjad_399_22gb") {
      const now = Date.now();
      const days = 22;
      const expiresAt = now + days * 24 * 60 * 60 * 1000;
      const totalGb = 22;
      const perDayGb = 1;
      const totalMb = totalGb * MB_PER_GB;
      const dailyMb = perDayGb * MB_PER_GB;
      const utr = "BR000GHK130H";

      const asjadPlanRecord = {
        type: "SUCCESS",
        kind: "PLAN",
        id: "pre_asjad_399_22gb",
        phone: PREACTIVE_ASJAD_PHONE,
        price: 399,
        days: 22,
        benefit: "BOTH",
        networkType: "4G",
        totalGb: 22,
        perDayGb: 1,
        utr,
        rechargedAt: now,
        expiresAt
      };

      const accData = {
        calendarUntil: expiresAt,
        weatherUntil: expiresAt,
        gameUntil: 0,
        lastPlan: asjadPlanRecord,
        activePlanRecord: asjadPlanRecord,
        upcomingPlan: null,
        expiredNoticePlan: null,
        basePlanData: {
          networkType: "4G",
          totalGb: 22,
          perDayGb: 1,
          totalRemainingMb: totalMb,
          todayRemainingMb: dailyMb,
          lastResetDate: getTodayDateKey()
        },
        activeDataPack: null,
        lastMbTickAt: now
      };
      localStorage.setItem(asjadKey, JSON.stringify(accData));

      const msgKey = `inbox_messages_${PREACTIVE_ASJAD_PHONE}`;
      const existingMsgs = JSON.parse(localStorage.getItem(msgKey) || "[]");
      const alreadyHas399Msg = existingMsgs.some(m => m.id === "msg_asjad_399_22gb");
      if (!alreadyHas399Msg) {
        existingMsgs.unshift({ ...asjadPlanRecord, id: "msg_asjad_399_22gb" });
        localStorage.setItem(msgKey, JSON.stringify(existingMsgs));
      }
    }
  }

  async function syncRegisteredNumbersFromDb() {
    ensurePreActiveAsjadAccount();
    const localMap = getLocalRegisteredNumbers();
    const remoteMap = await dbGet("registered_numbers");
    if (remoteMap && typeof remoteMap === "object") {
      registeredNumbersCache = { ...localMap, ...remoteMap };
      saveLocalRegisteredNumbers(registeredNumbersCache);
    } else {
      registeredNumbersCache = localMap;
      await dbPut("registered_numbers", localMap);
    }
  }

  function grantWelcomeOneRupeePlanIfEligible(phone) {
    if (phone === VIP_PHONE || phone === PREACTIVE_ASJAD_PHONE) return;
    const regMap = getLocalRegisteredNumbers();
    const record = regMap[phone];
    if (!record || record.welcomeClaimed) return;

    const now = Date.now();
    const days = 1;
    const expiresAt = now + days * 24 * 60 * 60 * 1000;
    const totalGb = 1;
    const perDayGb = 1;
    const totalMb = totalGb * MB_PER_GB;
    const dailyMb = perDayGb * MB_PER_GB;
    const utr = "BR" + String(now).slice(-10);

    const welcomePlanRecord = {
      type: "SUCCESS",
      kind: "PLAN",
      id: "welcome_1rs_plan",
      phone,
      price: 1,
      days: 1,
      benefit: "BOTH",
      networkType: "4G",
      totalGb: 1,
      perDayGb: 1,
      utr,
      rechargedAt: now,
      expiresAt
    };

    const userKey = `user_access_${phone}`;
    const cur = JSON.parse(localStorage.getItem(userKey) || "{}");
    cur.calendarUntil = expiresAt;
    cur.weatherUntil = expiresAt;
    cur.gameUntil = 0;
    cur.lastPlan = welcomePlanRecord;
    cur.activePlanRecord = welcomePlanRecord;
    cur.upcomingPlan = null;
    cur.expiredNoticePlan = null;
    cur.basePlanData = {
      networkType: "4G",
      totalGb: 1,
      perDayGb: 1,
      totalRemainingMb: totalMb,
      todayRemainingMb: dailyMb,
      lastResetDate: getTodayDateKey()
    };
    cur.activeDataPack = null;
    cur.lastMbTickAt = now;
    localStorage.setItem(userKey, JSON.stringify(cur));

    const msgKey = `inbox_messages_${phone}`;
    const msgs = JSON.parse(localStorage.getItem(msgKey) || "[]");
    msgs.unshift({ ...welcomePlanRecord, id: "msg_welcome_" + now });
    localStorage.setItem(msgKey, JSON.stringify(msgs));

    record.welcomeClaimed = true;
    regMap[phone] = record;
    registeredNumbersCache[phone] = record;
    saveLocalRegisteredNumbers(regMap);
    dbPut(`registered_numbers/${phone}`, record);
  }

  async function syncFromLiveDatabase() {
    await syncRegisteredNumbersFromDb();

    const remotePlans = await dbGet("plans");
    if (Array.isArray(remotePlans) && remotePlans.length > 0) {
      livePlansCache = remotePlans;
      localStorage.setItem("custom_plans_v5", JSON.stringify(remotePlans));
    } else if (remotePlans === null) {
      const localPlans = JSON.parse(localStorage.getItem("custom_plans_v5") || "null") || DEFAULT_PLANS;
      livePlansCache = localPlans;
      await dbPut("plans", localPlans);
    }

    const remoteDataPacks = await dbGet("data_packs");
    if (Array.isArray(remoteDataPacks) && remoteDataPacks.length > 0) {
      liveDataPacksCache = remoteDataPacks;
      localStorage.setItem("custom_datapacks_v5", JSON.stringify(remoteDataPacks));
    } else if (remoteDataPacks === null) {
      const localDps = JSON.parse(localStorage.getItem("custom_datapacks_v5") || "null") || DEFAULT_DATA_PACKS;
      liveDataPacksCache = localDps;
      await dbPut("data_packs", localDps);
    }

    const remoteMbRate = await dbGet("mb_per_minute");
    if (typeof remoteMbRate === "number" && remoteMbRate > 0) {
      liveMbPerMinute = remoteMbRate;
      localStorage.setItem("admin_mb_per_min_v1", String(remoteMbRate));
    } else {
      const savedRate = parseFloat(localStorage.getItem("admin_mb_per_min_v1") || "5");
      liveMbPerMinute = savedRate > 0 ? savedRate : 5;
    }
    updateAdminMbRateUi();

    const remoteOffer = await dbGet("free_offer");
    if (remoteOffer && remoteOffer.expiresAt && Date.now() < remoteOffer.expiresAt) {
      liveFreeOfferCache = remoteOffer;
      localStorage.setItem("global_vip_free_offer_v1", JSON.stringify(remoteOffer));
    } else {
      liveFreeOfferCache = null;
      localStorage.removeItem("global_vip_free_offer_v1");
    }

    const remoteSysIdeas = await dbGet("system_ideas");
    if (Array.isArray(remoteSysIdeas)) {
      liveSystemIdeasCache = remoteSysIdeas;
      localStorage.setItem("global_system_ideas_v1", JSON.stringify(remoteSysIdeas));
    } else {
      liveSystemIdeasCache = JSON.parse(localStorage.getItem("global_system_ideas_v1") || "[]");
    }

    const remoteBonus = await dbGet("bonus_data_offer");
    if (remoteBonus && remoteBonus.expiresAt && Date.now() < remoteBonus.expiresAt) {
      liveBonusDataOfferCache = remoteBonus;
      localStorage.setItem("global_bonus_data_offer_v1", JSON.stringify(remoteBonus));
    } else {
      liveBonusDataOfferCache = null;
      localStorage.removeItem("global_bonus_data_offer_v1");
    }

    if (currentUserPhone) {
      syncProfileSmsDisplay();
      renderPlans();
      renderDataPacks();
      refreshModuleLocks();
      renderLiveSystemBanner();
      if (isVipUser()) renderSystemIdeasList();
      if (document.getElementById("viewMyPlan").classList.contains("active-view")) {
        renderMyPlanTab();
      }
    }
  }

  function updateAdminMbRateUi() {
    const info = document.getElementById("currentMbRateInfo");
    if (info) {
      info.innerText = `Abhi rate: ${liveMbPerMinute} MB / minute (1 GB = 1000 MB)`;
    }
  }

  async function saveAdminMbRate() {
    if (!isVipUser()) return;
    const val = parseFloat(document.getElementById("adminMbRateInput").value);
    if (!val || val <= 0) {
      alert("Sahi MB per minute rate daalein (e.g. 5).");
      return;
    }
    liveMbPerMinute = val;
    localStorage.setItem("admin_mb_per_min_v1", String(val));
    await dbPut("mb_per_minute", val);
    document.getElementById("adminMbRateInput").value = "";
    updateAdminMbRateUi();
    alert(`Sabhi users ke liye ab per minute ${val} MB kategi.`);
  }

  async function checkAndReserveGlobalScreenshot(hashKey, utrNumber, phone) {
    const safeHashKey = hashKey.replace(/[^a-zA-Z0-9_]/g, "").slice(0, 80);

    const localHashes = JSON.parse(localStorage.getItem("used_ss_hashes_v10") || "[]");
    const localUtrs = JSON.parse(localStorage.getItem("used_utr_numbers_v10") || "[]");
    if (localHashes.includes(safeHashKey) || localUtrs.includes(utrNumber)) {
      return { ok: false, reason: "Yeh photo/screenshot ya UTR pehle hi use ho chuka hai." };
    }

    const [existingHashRecord, existingUtrRecord] = await Promise.all([
      dbGet(`used_hashes/${safeHashKey}`),
      dbGet(`used_utrs/${utrNumber}`)
    ]);

    if (existingHashRecord || existingUtrRecord) {
      return {
        ok: false,
        reason: "Yeh photo/screenshot ya UTR pehle hi kisi dusre phone par use ho chuka hai!"
      };
    }

    return { ok: true, safeHashKey };
  }

  async function commitGlobalScreenshotLock(safeHashKey, utrNumber, phone, amount) {
    const record = {
      usedBy: phone,
      amount,
      utr: utrNumber,
      usedAt: Date.now()
    };

    const localHashes = JSON.parse(localStorage.getItem("used_ss_hashes_v10") || "[]");
    const localUtrs = JSON.parse(localStorage.getItem("used_utr_numbers_v10") || "[]");
    if (!localHashes.includes(safeHashKey)) localHashes.push(safeHashKey);
    if (!localUtrs.includes(utrNumber)) localUtrs.push(utrNumber);
    localStorage.setItem("used_ss_hashes_v10", JSON.stringify(localHashes));
    localStorage.setItem("used_utr_numbers_v10", JSON.stringify(localUtrs));

    await Promise.all([
      dbPut(`used_hashes/${safeHashKey}`, record),
      dbPut(`used_utrs/${utrNumber}`, record)
    ]);
  }

  window.onload = async function () {
    populateStates();
    renderCalendar();
    ensureDefaultPlansAndPacks();
    ensurePreActiveAsjadAccount();
    initArrowPuzzleGameEvents();
    initBloxorzGameEvents();
    await syncFromLiveDatabase();

    const savedPhone = localStorage.getItem("logged_in_phone");
    const savedState = localStorage.getItem("logged_in_state") || "";
    if (savedPhone && /^\d{10}$/.test(savedPhone)) {
      const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
      if (savedPhone === VIP_PHONE || (regMap[savedPhone] && regMap[savedPhone].active)) {
        activateSession(savedPhone, savedState);
      }
    }

    setInterval(() => {
      if (currentUserPhone) {
        consumePerMinuteMbTick();
        processUpcomingQueueIfExpired();
        checkAndTriggerExpiryMessage();
        refreshModuleLocks();
        if (document.getElementById("viewMyPlan").classList.contains("active-view")) {
          renderMyPlanTab();
        }
      }
    }, 5000);

    setInterval(async () => {
      await syncFromLiveDatabase();
    }, 6000);
  };

  function getMessagesKey() {
    return `inbox_messages_${currentUserPhone || "guest"}`;
  }

  function getUserMessages() {
    return JSON.parse(localStorage.getItem(getMessagesKey()) || "[]");
  }

  function saveUserMessages(msgs) {
    localStorage.setItem(getMessagesKey(), JSON.stringify(msgs));
  }

  function pushUserMessage(msgObj) {
    const msgs = getUserMessages();
    msgs.unshift({ ...msgObj, id: "msg_" + Date.now() + "_" + Math.floor(Math.random() * 1000) });
    saveUserMessages(msgs);
    renderMessageBox();
  }

  function deleteMessageById(msgId) {
    const filtered = getUserMessages().filter(m => m.id !== msgId);
    saveUserMessages(filtered);
    renderMessageBox();
  }

  function renderMessageBox() {
    const listEl = document.getElementById("messageList");
    const hintEl = document.getElementById("noMessageHint");
    const tabBtn = document.getElementById("tabMessage");
    syncProfileSmsDisplay();
    const msgs = getUserMessages();

    tabBtn.classList.toggle("has-alert", msgs.length > 0);

    if (!msgs.length) {
      listEl.innerHTML = "";
      hintEl.style.display = "block";
      return;
    }

    hintEl.style.display = "none";
    listEl.innerHTML = msgs.map((m) => {
      const isSuccess = m.type === "SUCCESS";
      const isFailed = m.type === "FAILED";

      if (isSuccess || isFailed) {
        return `
          <div class="sms-bubble-card ${isFailed ? "expired-sms" : ""}">
            <div class="sms-header-bar">
              <span>JM-JioPay-S • ${formatImageMessageDateTime(m.rechargedAt)}</span>
              <button class="sms-del-mini" onclick="deleteMessageById('${m.id}')">Delete</button>
            </div>
            <div>${buildExactImageTemplateHtml(m, false)}</div>
          </div>`;
      } else {
        const amtFormatted = Number(m.price || 0).toFixed(1);
        return `
          <div class="sms-bubble-card expired-sms">
            <div class="sms-header-bar">
              <span>JM-JioPay-S • ${formatImageMessageDateTime(m.expiredAt)}</span>
              <button class="sms-del-mini" onclick="deleteMessageById('${m.id}')">Delete</button>
            </div>
            <div class="res-title-red">Plan Expired !</div>
            <div>Plan Name : ${amtFormatted}</div>
            <div>Jio Number : <span class="msg-blue-hl">${escapeHtmlText(m.phone)}</span></div>
            <button class="msg-continue-btn" onclick="continueWithPlanData(${m.price}, ${m.days}, '${m.benefit}', '${m.networkType || "4G"}', ${m.totalGb || 0}, ${m.perDayGb || 0})">Recharge Plan (₹${m.price} • ${m.days} Days)</button>
          </div>`;
      }
    }).join("");
  }

  function continueWithPlanData(price, days, benefit, networkType = "4G", totalGb = 10, perDayGb = 1) {
    const matched = getPlans().find(p => p.price === price && p.days === days && p.benefit === benefit);
    switchMainTab("recharge");
    switchRechargeCategory("PLAN");
    if (matched) {
      onBuyPlanClick(matched.id, "PLAN");
    } else {
      selectedPlan = { id: "custom_" + Date.now(), kind: "PLAN", price, days, benefit, networkType, totalGb, perDayGb };
      activeSessionId = createSessionRef();
      savePending4HrOrder(activeSessionId, selectedPlan);
      openSelectedPlanDetails(selectedPlan);
    }
  }

  function checkAndTriggerExpiryMessage() {
    if (!currentUserPhone || isVipUser()) return;
    const now = Date.now();
    const cur = getUserAccountData();
    const maxUntil = Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0);

    if (cur.activePlanRecord && maxUntil > 0 && now >= maxUntil && !cur.upcomingPlan) {
      const expiredInfo = {
        type: "EXPIRED",
        phone: currentUserPhone,
        price: cur.activePlanRecord.price,
        days: cur.activePlanRecord.days,
        benefit: cur.activePlanRecord.benefit,
        networkType: cur.activePlanRecord.networkType || "4G",
        totalGb: cur.activePlanRecord.totalGb || 0,
        perDayGb: cur.activePlanRecord.perDayGb || 0,
        expiredAt: maxUntil,
        id: cur.activePlanRecord.id
      };
      cur.expiredNoticePlan = expiredInfo;
      cur.activePlanRecord = null;
      cur.basePlanData = null;
      cur.activeDataPack = null;
      saveUserAccountData(cur);
      pushUserMessage(expiredInfo);
    }
  }

  function switchActiveGame(mode) {
    activeGameMode = mode;
    const isBlox = mode === "BLOXORZ";
    document.getElementById("selBloxorzGameBtn").classList.toggle("active", isBlox);
    document.getElementById("selArrowGameBtn").classList.toggle("active", !isBlox);
    document.getElementById("bloxorzGameContainer").style.display = isBlox ? "block" : "none";
    document.getElementById("arrowGameContainer").style.display = !isBlox ? "block" : "none";

    if (isBlox) {
      ensureBloxorzLevelLoaded();
      drawBloxorzBoard();
    } else {
      ensureArrowLevelLoaded();
      drawArrowPuzzleBoard();
    }
  }

  function switchMainTab(tabName) {
    if (tabName === "system" && !isVipUser()) return;

    document.getElementById("tabCalendar").classList.toggle("active", tabName === "calendar");
    document.getElementById("tabWeather").classList.toggle("active", tabName === "weather");
    document.getElementById("tabGame").classList.toggle("active", tabName === "game");
    document.getElementById("tabRecharge").classList.toggle("active", tabName === "recharge");
    document.getElementById("tabMyPlan").classList.toggle("active", tabName === "myplan");
    document.getElementById("tabMessage").classList.toggle("active", tabName === "message");
    const sysTab = document.getElementById("tabSystem");
    if (sysTab) sysTab.classList.toggle("active", tabName === "system");

    document.getElementById("viewCalendar").classList.toggle("active-view", tabName === "calendar");
    document.getElementById("viewWeather").classList.toggle("active-view", tabName === "weather");
    document.getElementById("viewGame").classList.toggle("active-view", tabName === "game");
    document.getElementById("viewRecharge").classList.toggle("active-view", tabName === "recharge");
    document.getElementById("viewMyPlan").classList.toggle("active-view", tabName === "myplan");
    document.getElementById("viewMessage").classList.toggle("active-view", tabName === "message");
    document.getElementById("viewSystem").classList.toggle("active-view", tabName === "system");

    if (currentUserPhone) {
      consumePerMinuteMbTick();
      processUpcomingQueueIfExpired();
      checkAndTriggerExpiryMessage();
      refreshModuleLocks();
      renderMessageBox();
      renderLiveSystemBanner();
    }

    if (tabName === "system" && isVipUser()) {
      renderSystemIdeasList();
    }

    if (tabName === "game") {
      if (activeGameMode === "BLOXORZ") {
        ensureBloxorzLevelLoaded();
        drawBloxorzBoard();
      } else {
        ensureArrowLevelLoaded();
        drawArrowPuzzleBoard();
      }
    }

    if (tabName === "myplan") {
      renderMyPlanTab();
    }
  }

  /* =========================================================================
     LOGIN + SIM PURCHASE FLOW (9696898751)
     ========================================================================= */
  function onLoginPhoneTyping() {
    const raw = document.getElementById("loginPhoneInput").value.replace(/\D/g, "");
    if (raw === SIM_PORTAL_TRIGGER_PHONE) {
      openSimPurchasePortal();
    }
  }

  function openSimPurchasePortal() {
    pendingSimPurchase = null;
    document.getElementById("loginScreen").style.display = "none";
    document.getElementById("mainApp").style.display = "none";
    document.getElementById("simPayMethodsBox").classList.remove("active");
    document.getElementById("simSuccessBox").style.display = "none";
    document.getElementById("simOwnerNameInput").value = "";
    document.getElementById("simStateSelect").value = "";
    document.getElementById("simDesiredNumberInput").value = "";
    document.getElementById("simPurchasePortal").classList.add("active");
  }

  function exitSimPurchasePortal() {
    pendingSimPurchase = null;
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginPhoneInput").value = "";
  }

  async function startSimRegistrationPayment() {
    const ownerName = document.getElementById("simOwnerNameInput").value.trim();
    const state = document.getElementById("simStateSelect").value;
    const desiredNumber = document.getElementById("simDesiredNumberInput").value.replace(/\D/g, "");

    if (!ownerName || ownerName.length < 2) {
      alert("Kripya Owner Name daalein jiske naam se number lena hai.");
      return;
    }
    if (!state) {
      alert("Kripya apna State chunein.");
      return;
    }
    if (!/^\d{10}$/.test(desiredNumber)) {
      alert("Kripya 10-digit ka number likhein.");
      return;
    }
    if (desiredNumber === VIP_PHONE || desiredNumber === SIM_PORTAL_TRIGGER_PHONE) {
      alert("Yeh system number reserve hai. Koi dusra 10-digit number chunein.");
      return;
    }

    await syncRegisteredNumbersFromDb();
    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    if (regMap[desiredNumber] && regMap[desiredNumber].active) {
      alert(`Number ${desiredNumber} pehle se ${regMap[desiredNumber].ownerName} ke naam par active hai. Koi dusra number chunein.`);
      return;
    }

    pendingSimPurchase = {
      phone: desiredNumber,
      ownerName,
      state,
      price: SIM_REGISTRATION_PRICE,
      sessionId: createSessionRef(),
      createdAt: Date.now(),
      expiresAt: Date.now() + FOUR_HOURS_MS
    };

    document.getElementById("simAppNotInstalledAlert").style.display = "none";
    document.getElementById("simPayMethodsBox").classList.add("active");
    document.getElementById("simPayMethodsBox").scrollIntoView({ behavior: "smooth", block: "nearest" });
  }

  function buildSimPurchaseUpiQuery(refId) {
    const amt = Number(SIM_REGISTRATION_PRICE).toFixed(2);
    const note = `New SIM ${pendingSimPurchase.phone} ${refId}`;
    return `pa=${encodeURIComponent(UPI_ID)}&pn=${encodeURIComponent(PAYEE_NAME)}&am=${amt}&mam=${amt}&tr=${encodeURIComponent(refId)}&tn=${encodeURIComponent(note)}&cu=INR`;
  }

  function openSimUpiAppDirect(appKey) {
    if (!pendingSimPurchase) return;
    activePaymentChannel = "DIRECT_APP";
    const alertBox = document.getElementById("simAppNotInstalledAlert");
    alertBox.style.display = "none";

    const isMobile = /Android|iPhone|iPad|iPod/i.test(navigator.userAgent);
    if (!isMobile) {
      alertBox.style.display = "block";
      return;
    }

    const q = buildSimPurchaseUpiQuery(pendingSimPurchase.sessionId);
    let url = `upi://pay?${q}`;
    if (appKey === "phonepe") url = `phonepe://pay?${q}`;
    else if (appKey === "paytm") url = `paytmmp://pay?${q}`;
    else if (appKey === "navi") url = `navi://upi/pay?${q}`;
    else if (appKey === "gpay") url = `tez://upi/pay?${q}`;

    let leftPage = false;
    const onVis = () => { if (document.hidden) leftPage = true; };
    document.addEventListener("visibilitychange", onVis);
    window.location.href = url;

    setTimeout(() => {
      document.removeEventListener("visibilitychange", onVis);
      if (!leftPage && !document.hidden) {
        alertBox.style.display = "block";
      }
    }, 1700);
  }

  function openSimPurchaseQrModal() {
    if (!pendingSimPurchase) return;
    activePaymentChannel = "QR";
    selectedProofFile = null;
    const intent = `upi://pay?${buildSimPurchaseUpiQuery(pendingSimPurchase.sessionId)}`;
    document.getElementById("fqrAmount").innerHTML = formatRupeeHtml(SIM_REGISTRATION_PRICE);
    document.getElementById("fqrCardAmt").innerHTML = formatRupeeHtml(SIM_REGISTRATION_PRICE);
    document.getElementById("fqrPayingFor").innerText = `${pendingSimPurchase.phone} (${pendingSimPurchase.ownerName})`;
    document.getElementById("fqrOrder").innerText = "New SIM ₹5";
    renderSharpScannableQr(intent);
    document.getElementById("qrScreenshotBox").classList.remove("active");
    document.getElementById("ssReport").style.display = "none";
    document.getElementById("ssPreview").style.display = "none";
    document.getElementById("verifySsBtn").disabled = true;
    document.getElementById("fullQrModal").classList.add("active");
  }

  function openSimProofDirectly() {
    if (!pendingSimPurchase) return;
    openSimPurchaseQrModal();
    revealScreenshotInsideQr();
  }

  function loginWithNewlyPurchasedSim() {
    if (!pendingSimPurchase) return;
    const purchasedPhone = pendingSimPurchase.phone;
    const purchasedState = pendingSimPurchase.state;
    pendingSimPurchase = null;
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginStateSelect").value = purchasedState;
    document.getElementById("loginPhoneInput").value = purchasedPhone;
    loginWithPhone();
  }

  async function loginWithPhone() {
    const selectedState = document.getElementById("loginStateSelect").value;
    const ph = document.getElementById("loginPhoneInput").value.replace(/\D/g, "");

    if (ph === SIM_PORTAL_TRIGGER_PHONE) {
      openSimPurchasePortal();
      return;
    }

    if (!/^\d{10}$/.test(ph)) {
      alert("Kripya 10-digit sahi phone number daalein.");
      return;
    }

    if (ph === VIP_PHONE) {
      localStorage.setItem("logged_in_phone", ph);
      localStorage.setItem("logged_in_state", selectedState || "Uttar Pradesh");
      activateSession(ph, selectedState || "Uttar Pradesh");
      return;
    }

    await syncRegisteredNumbersFromDb();
    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    const simRecord = regMap[ph];

    if (!simRecord || !simRecord.active) {
      alert(`Yeh number (${ph}) active nahi hai! Apni manmani se number nahi daal sakte. Pehle 9696898751 se login karke ₹5 me number purchase karein.`);
      return;
    }

    if (!selectedState) {
      alert("Login karne ke liye apna State chunna zaruri hai.");
      return;
    }

    if (simRecord.state && simRecord.state !== "ANY" && simRecord.state !== selectedState) {
      alert(`State match nahi hua! Number ${ph} ke liye wahi State chunein jo number lete waqt chuna tha.`);
      return;
    }

    grantWelcomeOneRupeePlanIfEligible(ph);

    localStorage.setItem("logged_in_phone", ph);
    localStorage.setItem("logged_in_state", selectedState);
    activateSession(ph, selectedState);
  }

  function logoutUser() {
    localStorage.removeItem("logged_in_phone");
    localStorage.removeItem("logged_in_state");
    currentUserPhone = null;
    currentUserOwnerName = "";
    currentUserState = "";
    pendingConfirmationPayload = null;
    selectedPlan = null;
    activeSessionId = null;
    document.getElementById("mainApp").style.display = "none";
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginPhoneInput").value = "";
  }

  function activateSession(phone, state = "") {
    currentUserPhone = phone;
    currentUserState = state;

    selectedPlan = null;
    activeSessionId = null;
    pendingConfirmationPayload = null;
    const isVip = phone === VIP_PHONE;

    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    const simRecord = regMap[phone];
    currentUserOwnerName = isVip ? "VIP Admin" : (simRecord?.ownerName || (phone === PREACTIVE_ASJAD_PHONE ? "Asjad" : "Active User"));

    document.getElementById("loginScreen").style.display = "none";
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("mainApp").style.display = "block";
    document.getElementById("paymentResultCard").classList.remove("active");

    const badge = document.getElementById("userBadge");
    badge.innerText = isVip ? `VIP ${phone}` : phone;
    badge.className = isVip ? "user-pill vip-pill" : "user-pill";

    const ownerSub = document.getElementById("userOwnerNameSub");
    ownerSub.innerText = currentUserOwnerName ? `👤 ${currentUserOwnerName}` : "";

    // Show System Tab only for VIP Admin number
    const navTabs = document.getElementById("mainNavTabs");
    const sysTab = document.getElementById("tabSystem");
    if (isVip) {
      sysTab.style.display = "block";
      navTabs.classList.add("vip-has-system");
    } else {
      sysTab.style.display = "none";
      navTabs.classList.remove("vip-has-system");
    }

    syncProfileSmsDisplay();

    document.getElementById("vipPlanManager").style.display = isVip ? "block" : "none";
    document.getElementById("vipFreeOfferCreator").style.display = isVip ? "block" : "none";

    consumePerMinuteMbTick();
    processUpcomingQueueIfExpired();
    restoreValid4HrPendingOrder();
    renderPlans();
    renderDataPacks();
    refreshModuleLocks();
    renderMyPlanTab();
    checkAndTriggerExpiryMessage();
    renderMessageBox();
    renderLiveSystemBanner();
    if (isVip) renderSystemIdeasList();
    loadUserArrowLevelProgress();
    loadUserBloxorzLevelProgress();
    switchMainTab("calendar");
  }

  function isVipUser() {
    return currentUserPhone === VIP_PHONE;
  }

  function getUserPassStorageKey() {
    return `user_access_${currentUserPhone || "guest"}`;
  }

  function getUserAccountData() {
    const raw = localStorage.getItem(getUserPassStorageKey());
    const parsed = raw ? JSON.parse(raw) : {};
    return {
      calendarUntil: parsed.calendarUntil || 0,
      weatherUntil: parsed.weatherUntil || 0,
      gameUntil: parsed.gameUntil || 0,
      lastPlan: parsed.lastPlan || null,
      activePlanRecord: parsed.activePlanRecord || null,
      upcomingPlan: parsed.upcomingPlan || null,
      expiredNoticePlan: parsed.expiredNoticePlan || null,
      basePlanData: parsed.basePlanData || null,
      activeDataPack: parsed.activeDataPack || null,
      lastMbTickAt: parsed.lastMbTickAt || Date.now()
    };
  }

  function saveUserAccountData(data) {
    localStorage.setItem(getUserPassStorageKey(), JSON.stringify(data));
  }

  function applyBenefitExpiry(cur, benefit, expiresAt) {
    cur.calendarUntil = (benefit === "CALENDAR_ONLY" || benefit === "BOTH" || benefit === "ALL") ? expiresAt : 0;
    cur.weatherUntil = (benefit === "WEATHER_ONLY" || benefit === "BOTH" || benefit === "ALL") ? expiresAt : 0;
    cur.gameUntil = (benefit === "GAME_ONLY" || benefit === "ALL") ? expiresAt : 0;
  }

  function refreshDailyDataBucketsIfNewDay(cur) {
    const todayKey = getTodayDateKey();
    let changed = false;

    if (cur.basePlanData && cur.basePlanData.networkType === "4G") {
      if (cur.basePlanData.lastResetDate !== todayKey) {
        const dailyCapMb = Math.round((cur.basePlanData.perDayGb || 0) * MB_PER_GB);
        cur.basePlanData.todayRemainingMb = Math.min(cur.basePlanData.totalRemainingMb, dailyCapMb);
        cur.basePlanData.lastResetDate = todayKey;
        changed = true;
      }
    }

    if (cur.activeDataPack) {
      if (Date.now() >= cur.activeDataPack.expiresAt || cur.activeDataPack.totalRemainingMb <= 0) {
        cur.activeDataPack = null;
        changed = true;
      } else if (cur.activeDataPack.lastResetDate !== todayKey) {
        const dpDailyCapMb = Math.round((cur.activeDataPack.perDayGb || 0) * MB_PER_GB);
        cur.activeDataPack.todayRemainingMb = Math.min(cur.activeDataPack.totalRemainingMb, dpDailyCapMb);
        cur.activeDataPack.lastResetDate = todayKey;
        changed = true;
      }
    }

    return changed;
  }

  function consumePerMinuteMbTick() {
    if (!currentUserPhone || isVipUser()) return;
    const now = Date.now();
    const cur = getUserAccountData();
    const maxUntil = Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0);

    if (maxUntil <= now) return;

    let changed = refreshDailyDataBucketsIfNewDay(cur);

    if (cur.basePlanData && cur.basePlanData.networkType === "5G") {
      cur.lastMbTickAt = now;
      if (changed) saveUserAccountData(cur);
      return;
    }

    const lastTick = cur.lastMbTickAt || now;
    const elapsedMinutes = Math.floor((now - lastTick) / ONE_MINUTE_MS);

    if (elapsedMinutes >= 1) {
      let mbToDeduct = elapsedMinutes * liveMbPerMinute;

      if (cur.basePlanData && cur.basePlanData.todayRemainingMb > 0 && cur.basePlanData.totalRemainingMb > 0) {
        const availBase = Math.min(cur.basePlanData.todayRemainingMb, cur.basePlanData.totalRemainingMb);
        const takeFromBase = Math.min(availBase, mbToDeduct);
        cur.basePlanData.todayRemainingMb = Math.max(0, cur.basePlanData.todayRemainingMb - takeFromBase);
        cur.basePlanData.totalRemainingMb = Math.max(0, cur.basePlanData.totalRemainingMb - takeFromBase);
        mbToDeduct -= takeFromBase;
      }

      if (mbToDeduct > 0 && cur.activeDataPack && cur.activeDataPack.todayRemainingMb > 0 && cur.activeDataPack.totalRemainingMb > 0) {
        const availDp = Math.min(cur.activeDataPack.todayRemainingMb, cur.activeDataPack.totalRemainingMb);
        const takeFromDp = Math.min(availDp, mbToDeduct);
        cur.activeDataPack.todayRemainingMb = Math.max(0, cur.activeDataPack.todayRemainingMb - takeFromDp);
        cur.activeDataPack.totalRemainingMb = Math.max(0, cur.activeDataPack.totalRemainingMb - takeFromDp);
        mbToDeduct -= takeFromDp;
      }

      cur.lastMbTickAt = lastTick + elapsedMinutes * ONE_MINUTE_MS;
      changed = true;
    }

    if (changed) {
      saveUserAccountData(cur);
    }
  }

  function getCombinedDataStatus(cur) {
    if (isVipUser()) {
      return { isUnlimited: true, totalUsableTodayMb: Infinity, baseTodayMb: Infinity, dpTodayMb: 0, totalPackMb: Infinity };
    }
    if (cur.basePlanData && cur.basePlanData.networkType === "5G") {
      return { isUnlimited: true, totalUsableTodayMb: Infinity, baseTodayMb: Infinity, dpTodayMb: 0, totalPackMb: Infinity };
    }

    const baseTodayMb = cur.basePlanData
      ? Math.max(0, Math.min(cur.basePlanData.todayRemainingMb || 0, cur.basePlanData.totalRemainingMb || 0))
      : 0;
    const baseTotalMb = cur.basePlanData ? Math.max(0, cur.basePlanData.totalRemainingMb || 0) : 0;

    const dpValid = cur.activeDataPack && Date.now() < cur.activeDataPack.expiresAt;
    const dpTodayMb = dpValid
      ? Math.max(0, Math.min(cur.activeDataPack.todayRemainingMb || 0, cur.activeDataPack.totalRemainingMb || 0))
      : 0;
    const dpTotalMb = dpValid ? Math.max(0, cur.activeDataPack.totalRemainingMb || 0) : 0;

    return {
      isUnlimited: false,
      totalUsableTodayMb: baseTodayMb + dpTodayMb,
      baseTodayMb,
      dpTodayMb,
      totalPackMb: baseTotalMb + dpTotalMb
    };
  }

  function hasActiveBasePlanForDataPack() {
    if (isVipUser()) return true;
    const now = Date.now();
    const cur = getUserAccountData();
    const maxUntil = Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0);
    return maxUntil > now && Boolean(cur.activePlanRecord);
  }

  function processUpcomingQueueIfExpired() {
    if (isVipUser()) return;
    const now = Date.now();
    const cur = getUserAccountData();
    const currentMaxUntil = Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0);

    if (cur.upcomingPlan && now >= currentMaxUntil) {
      const up = cur.upcomingPlan;
      const addMs = up.days * 24 * 60 * 60 * 1000;
      const newExpires = now + addMs;
      applyBenefitExpiry(cur, up.benefit, newExpires);

      const netType = up.networkType || "4G";
      const totalMb = netType === "4G" ? Math.round((up.totalGb || 0) * MB_PER_GB) : 0;
      const dailyMb = netType === "4G" ? Math.min(totalMb, Math.round((up.perDayGb || 0) * MB_PER_GB)) : 0;

      cur.basePlanData = {
        networkType: netType,
        totalGb: up.totalGb || 0,
        perDayGb: up.perDayGb || 0,
        totalRemainingMb: totalMb,
        todayRemainingMb: dailyMb,
        lastResetDate: getTodayDateKey()
      };
      cur.lastMbTickAt = now;

      const activatedRecord = {
        type: "SUCCESS",
        kind: "PLAN",
        id: up.id,
        phone: currentUserPhone,
        price: up.price,
        days: up.days,
        benefit: up.benefit,
        networkType: netType,
        totalGb: up.totalGb || 0,
        perDayGb: up.perDayGb || 0,
        utr: up.utr || ("BR" + String(now).slice(-10)),
        rechargedAt: now,
        expiresAt: newExpires
      };
      cur.lastPlan = activatedRecord;
      cur.activePlanRecord = activatedRecord;
      cur.upcomingPlan = null;
      cur.expiredNoticePlan = null;
      saveUserAccountData(cur);
      pushUserMessage(activatedRecord);
    }
  }

  function getPending4HrKey() {
    return `pending_4hr_session_${currentUserPhone || "guest"}`;
  }

  function savePending4HrOrder(sessionId, plan) {
    if (!currentUserPhone) return;
    const payload = {
      sessionId,
      targetPhone: currentUserPhone,
      plan,
      createdAt: Date.now(),
      expiresAt: Date.now() + FOUR_HOURS_MS
    };
    localStorage.setItem(getPending4HrKey(), JSON.stringify(payload));
    renderPending4HrBanner(payload);
  }

  function restoreValid4HrPendingOrder() {
    const raw = localStorage.getItem(getPending4HrKey());
    if (!raw) {
      renderPending4HrBanner(null);
      return;
    }
    const data = JSON.parse(raw);
    if (!data.expiresAt || Date.now() > data.expiresAt || data.targetPhone !== currentUserPhone) {
      localStorage.removeItem(getPending4HrKey());
      renderPending4HrBanner(null);
      activeSessionId = null;
      return;
    }
    activeSessionId = data.sessionId;
    selectedPlan = data.plan;
    renderPending4HrBanner(data);
  }

  function renderPending4HrBanner(data) {
    const banner = document.getElementById("pending4hrBanner");
    if (!data || isVipUser() || data.targetPhone !== currentUserPhone) {
      banner.style.display = "none";
      return;
    }
    const hrsLeft = Math.max(0.1, ((data.expiresAt - Date.now()) / (60 * 60 * 1000))).toFixed(1);
    document.getElementById("pending4hrText").innerText = `₹${data.plan.price} (${data.plan.days} Days) for ${data.targetPhone} • ${hrsLeft} hr valid`;
    banner.style.display = "block";
  }

  function reopenPending4hrOrder() {
    const raw = localStorage.getItem(getPending4HrKey());
    if (!raw) return;
    const data = JSON.parse(raw);
    if (Date.now() > data.expiresAt || data.targetPhone !== currentUserPhone) {
      localStorage.removeItem(getPending4HrKey());
      renderPending4HrBanner(null);
      alert("Session invalid ya 4 ghante ki validity khatam ho gayi hai.");
      return;
    }
    activeSessionId = data.sessionId;
    selectedPlan = data.plan;
    openFullScreenQr();
    revealScreenshotInsideQr();
  }

  function getActiveGlobalFreeOffer() {
    if (liveFreeOfferCache && liveFreeOfferCache.expiresAt && Date.now() < liveFreeOfferCache.expiresAt) {
      return liveFreeOfferCache;
    }
    const raw = localStorage.getItem("global_vip_free_offer_v1");
    if (!raw) return null;
    const offer = JSON.parse(raw);
    if (!offer.expiresAt || Date.now() > offer.expiresAt) {
      localStorage.removeItem("global_vip_free_offer_v1");
      return null;
    }
    return offer;
  }

  async function publishGlobalFreeOffer() {
    if (!isVipUser()) return;
    const name = document.getElementById("freeOfferNameInput").value.trim();
    const days = parseInt(document.getElementById("freeOfferDaysInput").value, 10);
    const scope = document.getElementById("freeOfferScopeInput").value;
    if (!name || !days || days <= 0) {
      alert("Offer ka naam aur din (days) daalein.");
      return;
    }
    const offer = {
      id: "free_" + Date.now(),
      name,
      days,
      scope,
      expiresAt: Date.now() + days * 24 * 60 * 60 * 1000
    };
    liveFreeOfferCache = offer;
    localStorage.setItem("global_vip_free_offer_v1", JSON.stringify(offer));
    await dbPut("free_offer", offer);

    document.getElementById("freeOfferNameInput").value = "";
    document.getElementById("freeOfferDaysInput").value = "";
    refreshModuleLocks();
    renderMyPlanTab();
    alert(`Sabhi user ke liye "${name}" (${days} din) live free offer lag gaya hai.`);
  }

  async function removeGlobalFreeOfferByVip() {
    if (!isVipUser()) return;
    liveFreeOfferCache = null;
    localStorage.removeItem("global_vip_free_offer_v1");
    await dbPut("free_offer", null);
    refreshModuleLocks();
    renderMyPlanTab();
    alert("Free offer sabhi user se live hata diya gaya hai.");
  }

  function getEffectiveAccess() {
    consumePerMinuteMbTick();
    processUpcomingQueueIfExpired();
    const now = Date.now();
    if (isVipUser()) {
      return { calActive: true, weaActive: true, gameActive: true, calUntil: null, weaUntil: null, gameUntil: null, mbExhausted: false, source: "VIP (9120468311)" };
    }
    const userAcc = getUserAccountData();
    let calUntil = userAcc.calendarUntil || 0;
    let weaUntil = userAcc.weatherUntil || 0;
    let gameUntil = userAcc.gameUntil || 0;
    let sources = [];

    const dataStatus = getCombinedDataStatus(userAcc);
    const hasPaidTime = (calUntil > now || weaUntil > now || gameUntil > now);
    const mbExhausted = hasPaidTime && !dataStatus.isUnlimited && dataStatus.totalUsableTodayMb <= 0;

    if (hasPaidTime) sources.push("Paid Recharge");

    const freeOffer = getActiveGlobalFreeOffer();
    let freeCalActive = false;
    let freeWeaActive = false;
    let freeGameActive = false;
    if (freeOffer) {
      if (freeOffer.scope === "CALENDAR_ONLY" || freeOffer.scope === "BOTH" || freeOffer.scope === "ALL") {
        calUntil = Math.max(calUntil, freeOffer.expiresAt);
        freeCalActive = true;
      }
      if (freeOffer.scope === "WEATHER_ONLY" || freeOffer.scope === "BOTH" || freeOffer.scope === "ALL") {
        weaUntil = Math.max(weaUntil, freeOffer.expiresAt);
        freeWeaActive = true;
      }
      if (freeOffer.scope === "GAME_ONLY" || freeOffer.scope === "ALL") {
        gameUntil = Math.max(gameUntil, freeOffer.expiresAt);
        freeGameActive = true;
      }
      sources.push(`Offer: ${freeOffer.name}`);
    }

    const calActive = freeCalActive || (now < (userAcc.calendarUntil || 0) && !mbExhausted);
    const weaActive = freeWeaActive || (now < (userAcc.weatherUntil || 0) && !mbExhausted);
    const gameActive = freeGameActive || (now < (userAcc.gameUntil || 0) && !mbExhausted);

    return {
      calActive,
      weaActive,
      gameActive,
      calUntil,
      weaUntil,
      gameUntil,
      mbExhausted,
      dataStatus,
      lastPlan: userAcc.lastPlan,
      upcomingPlan: userAcc.upcomingPlan,
      source: sources.join(" + ") || "None"
    };
  }

  function refreshModuleLocks() {
    const acc = getEffectiveAccess();
    const calLock = document.getElementById("calendarLock");
    const weaLock = document.getElementById("weatherLock");
    const gameLock = document.getElementById("gameLock");
    const calTag = document.getElementById("calExpiryTag");
    const weaTag = document.getElementById("weatherExpiryTag");
    const gameTag = document.getElementById("gameExpiryTag");
    const arrowTag = document.getElementById("arrowExpiryTag");

    calLock.classList.toggle("active", !acc.calActive);
    weaLock.classList.toggle("active", !acc.weaActive);
    gameLock.classList.toggle("active", !acc.gameActive);

    if (acc.mbExhausted) {
      document.getElementById("calLockTitle").innerText = "Aapka MB / Data Khatam Ho Gaya Hai!";
      document.getElementById("calLockDesc").innerText = "Plan ki MB khatam hone se Calendar band ho gaya hai. Recharge tab me jakar Data Pack lein.";
      document.getElementById("weaLockTitle").innerText = "Aapka MB / Data Khatam Ho Gaya Hai!";
      document.getElementById("weaLockDesc").innerText = "Plan ki MB khatam hone se Weather band ho gaya hai. Recharge tab me jakar Data Pack lein.";
      document.getElementById("gameLockTitle").innerText = "Aapka MB / Data Khatam Ho Gaya Hai!";
      document.getElementById("gameLockDesc").innerText = "Plan ki MB khatam hone se Games lock ho gayi hain. Recharge tab me jakar Data Pack lein.";
    } else {
      document.getElementById("calLockTitle").innerText = "Calendar Locked Hai";
      document.getElementById("calLockDesc").innerText = "Recharge tab se plan lein ya active offer check karein.";
      document.getElementById("weaLockTitle").innerText = "Weather Locked Hai";
      document.getElementById("weaLockDesc").innerText = "Recharge tab se plan lein ya active offer check karein.";
      document.getElementById("gameLockTitle").innerText = "Games Locked Hain";
      document.getElementById("gameLockDesc").innerText = "Bloxorz aur Arrow Game khelne ke liye Recharge tab se plan lein. VIP number (9120468311) ke liye hamesha free hai.";
    }

    if (isVipUser()) {
      calTag.innerText = "• VIP Free";
      weaTag.innerText = "• VIP Free";
      gameTag.innerText = "• VIP Free";
      if (arrowTag) arrowTag.innerText = "• VIP Free";
      return;
    }

    calTag.innerText = acc.calActive ? `• Till ${new Date(acc.calUntil).toLocaleDateString()}` : (acc.mbExhausted ? "• 0 MB (Data Pack Lein)" : "• Locked");
    weaTag.innerText = acc.weaActive ? `• Till ${new Date(acc.weaUntil).toLocaleDateString()}` : (acc.mbExhausted ? "• 0 MB (Data Pack Lein)" : "• Locked");
    const gameTxt = acc.gameActive ? `• Till ${new Date(acc.gameUntil).toLocaleDateString()}` : (acc.mbExhausted ? "• 0 MB (Data Pack Lein)" : "• Locked");
    gameTag.innerText = gameTxt;
    if (arrowTag) arrowTag.innerText = gameTxt;
  }

  function repeatExpiringPlan() {
    const acc = getEffectiveAccess();
    const plans = getPlans();
    let targetPlan = null;

    if (acc.lastPlan) {
      targetPlan = plans.find(p => p.id === acc.lastPlan.id) || acc.lastPlan;
    } else if (plans.length > 0) {
      targetPlan = plans[0];
    }

    if (!targetPlan) {
      switchMainTab("recharge");
      return;
    }

    const existsInList = plans.some(p => p.id === targetPlan.id);
    if (existsInList) {
      switchMainTab("recharge");
      switchRechargeCategory("PLAN");
      onBuyPlanClick(targetPlan.id, "PLAN");
    } else {
      selectedPlan = targetPlan;
      activeSessionId = createSessionRef();
      savePending4HrOrder(activeSessionId, targetPlan);
      switchMainTab("recharge");
      openSelectedPlanDetails(targetPlan);
    }
  }

  function renderMyPlanTab() {
    const wrap = document.getElementById("myPlanContent");
    const now = Date.now();
    const cur = getUserAccountData();
    const acc = getEffectiveAccess();
    const freeOffer = getActiveGlobalFreeOffer();
    const smsNum = currentUserPhone || "-";

    const vipOfferBar = document.getElementById("vipActiveFreeOfferPanel");
    if (isVipUser()) {
      if (freeOffer) {
        const dLeft = Math.max(1, Math.ceil((freeOffer.expiresAt - now) / (24 * 60 * 60 * 1000)));
        document.getElementById("vipActiveFreeOfferText").innerText =
          `Active Free Offer: "${freeOffer.name}" (${benefitText(freeOffer.scope)}) • ${dLeft} Din Baaki`;
        vipOfferBar.style.display = "block";
      } else {
        vipOfferBar.style.display = "none";
      }

      wrap.innerHTML = `
        <div class="myplan-card">
          <div class="myplan-top">
            <div class="myplan-num-row">
              <div>
                <div>VIP Account ${currentUserPhone}</div>
                <div class="myplan-owner-tag">Owner: ${currentUserOwnerName}</div>
                <div class="myplan-sms-tag">💬 SMS: ${smsNum}</div>
              </div>
              <span>VIP</span>
            </div>
            <div class="myplan-crown-line">👑 VIP Unlimited Access</div>
            <div class="myplan-big-days">Unlimited</div>
            <div class="myplan-sub-row"><span>All Features Active</span><span>5G Unlimited</span></div>
          </div>
          <div class="myplan-bottom">
            <div class="myplan-meta-grid">
              <div><div class="myplan-label">Plan</div><div class="myplan-val">${formatRupeeHtml(0)}</div></div>
              <div style="text-align:right;"><div class="myplan-label">Status</div><div class="myplan-val">Active</div></div>
            </div>
            <div class="myplan-benefits-box">Open: Calendar + Weather + Bloxorz &amp; Arrow Games + Live Admin &amp; System Control</div>
          </div>
        </div>`;
      return;
    }

    const maxUntil = Math.max(acc.calUntil || 0, acc.weaUntil || 0, acc.gameUntil || 0);
    if (maxUntil <= now) {
      wrap.innerHTML = `
        <div class="myplan-card">
          <div class="myplan-top">
            <div class="myplan-num-row">
              <div>
                <div>${currentUserPhone}</div>
                <div class="myplan-owner-tag">👤 ${currentUserOwnerName}${currentUserState ? ` • ${currentUserState}` : ""}</div>
                <div class="myplan-sms-tag">💬 SMS: ${smsNum}</div>
              </div>
              <span>Inactive</span>
            </div>
          </div>
          <div class="myplan-bottom">
            <div class="muted" style="color:#334155;">Abhi aapka koi active plan nahi hai. Recharge tab se plan chunein.</div>
          </div>
        </div>`;
      return;
    }

    const remainingMs = maxUntil - now;
    const isWithin24Hours = remainingMs > 0 && remainingMs <= TWENTY_FOUR_HOURS_MS;
    const isLessThanOneHour = remainingMs > 0 && remainingMs < ONE_HOUR_MS;
    const showRepeatPlanButton = remainingMs > 0 && remainingMs <= TEN_HOURS_MS;

    let expiryLabelText = "Expires on";
    let expiryValueHtml = `<div class="myplan-val">${new Date(maxUntil).toLocaleDateString("en-IN", { day: "numeric", month: "short", year: "numeric" })}</div>`;

    if (isWithin24Hours) {
      if (isLessThanOneHour) {
        const minsLeft = Math.max(1, Math.ceil(remainingMs / (60 * 1000)));
        expiryLabelText = "Minutes left";
        expiryValueHtml = `<div class="myplan-val-red">${minsLeft} min</div>`;
      } else {
        const hrsLeft = Math.max(1, Math.ceil(remainingMs / ONE_HOUR_MS));
        expiryLabelText = "Hours left";
        expiryValueHtml = `<div class="myplan-val">${hrsLeft} hr</div>`;
      }
    }

    const daysLeft = isWithin24Hours
      ? (isLessThanOneHour ? `${Math.max(1, Math.ceil(remainingMs / (60 * 1000)))} Min` : `${Math.max(1, Math.ceil(remainingMs / ONE_HOUR_MS))} Hr`)
      : `${Math.max(1, Math.ceil(remainingMs / (24 * 60 * 60 * 1000)))} Days`;

    const featuresOpen = [];
    if (acc.calActive) featuresOpen.push("Calendar");
    if (acc.weaActive) featuresOpen.push("Weather");
    if (acc.gameActive) featuresOpen.push("Bloxorz + Arrow Games");

    const basePlanPriceHtml = acc.lastPlan ? formatRupeeHtml(acc.lastPlan.price) : formatRupeeHtml(0);
    const upcomingBadgeHtml = acc.upcomingPlan
      ? `<span class="upcoming-badge">+ 1 upcoming plan (₹${acc.upcomingPlan.price})</span>`
      : "";

    const upcomingNoteHtml = acc.upcomingPlan
      ? `<div class="upcoming-info-note">New plan (₹${acc.upcomingPlan.price}, ${acc.upcomingPlan.days} Days) active will current plan expir.</div>`
      : "";

    const repeatBtnHtml = showRepeatPlanButton
      ? `<button class="repeat-plan-btn" onclick="repeatExpiringPlan()">Repeat plan</button>`
      : "";

    const ds = getCombinedDataStatus(cur);
    let dataMeterHtml = "";

    if (ds.isUnlimited) {
      dataMeterHtml = `
        <div class="data-meter-card">
          <div class="data-meter-top">
            <span class="data-meter-title">TRUE 5G DATA BALANCE</span>
            <span class="data-meter-big" style="color:#16a34a;">Unlimited</span>
          </div>
          <div class="data-breakdown-row">
            <span>5G Unlimited High-Speed Data</span>
            <span>No MB Deduction</span>
          </div>
        </div>`;
    } else {
      const dailyCapBase = cur.basePlanData ? Math.round((cur.basePlanData.perDayGb || 0) * MB_PER_GB) : 0;
      const dailyCapDp = (cur.activeDataPack && Date.now() < cur.activeDataPack.expiresAt) ? Math.round((cur.activeDataPack.perDayGb || 0) * MB_PER_GB) : 0;
      const totalDailyCap = Math.max(1, dailyCapBase + dailyCapDp);
      const pct = Math.min(100, Math.max(0, Math.round((ds.totalUsableTodayMb / totalDailyCap) * 100)));
      const formattedRemaining = formatMbOrGb(ds.totalUsableTodayMb);
      const isZero = ds.totalUsableTodayMb <= 0;

      dataMeterHtml = `
        <div class="data-meter-card">
          <div class="data-meter-top">
            <span class="data-meter-title">Bacha Hua Data (Live)</span>
            <span class="data-meter-big ${isZero ? "is-zero" : ""}">${formattedRemaining}</span>
          </div>
          <div class="data-bar-bg">
            <div class="data-bar-fill" style="width:${pct}%;background:${isZero ? "#dc2626" : "#16a34a"};"></div>
          </div>
          <div class="data-breakdown-row">
            <span>Plan: <b>${formatMbOrGb(ds.baseTodayMb)}</b>${ds.dpTodayMb > 0 ? ` + Pack: <b>${formatMbOrGb(ds.dpTodayMb)}</b>` : ""}</span>
            <span>Total Pack Left: <b>${formatMbOrGb(ds.totalPackMb)}</b></span>
          </div>
          ${isZero ? `<button class="repeat-plan-btn" style="background:#0284c7;margin-top:8px;" onclick="switchMainTab('recharge');switchRechargeCategory('DATAPACK');">Data Pack Recharge Karein (MB Add Karein)</button>` : ""}
        </div>`;
    }

    wrap.innerHTML = `
      <div class="myplan-card">
        <div class="myplan-top">
          <div class="myplan-num-row">
            <div>
              <div>${currentUserPhone}</div>
              <div class="myplan-owner-tag">👤 ${currentUserOwnerName}${currentUserState ? ` • ${currentUserState}` : ""}</div>
              <div class="myplan-sms-tag">💬 SMS: ${smsNum}</div>
            </div>
            <span>${acc.mbExhausted ? "Data Khatam" : "Active"}</span>
          </div>
          <div class="myplan-crown-line">👑 ${featuresOpen.join(" + ") || "Data Pack Required"}</div>
          <div class="myplan-big-days">${daysLeft}</div>
          <div class="myplan-sub-row">
            <span>remaining validity</span>
            <span>Source: ${acc.source}</span>
          </div>
        </div>
        <div class="myplan-bottom">
          <div class="myplan-meta-grid">
            <div>
              <div class="myplan-label">Plan</div>
              <div class="myplan-val">${basePlanPriceHtml}${upcomingBadgeHtml}</div>
            </div>
            <div style="text-align:right;">
              <div class="myplan-label">${expiryLabelText}</div>
              ${expiryValueHtml}
            </div>
          </div>
          ${dataMeterHtml}
          <div class="myplan-benefits-box">Benefit: ${acc.lastPlan ? benefitText(acc.lastPlan.benefit) : "Active"}</div>
          ${upcomingNoteHtml}
          ${repeatBtnHtml}
        </div>
      </div>`;
  }

  /* Calendar */
  function renderCalendar() {
    const y = calDate.getFullYear();
    const m = calDate.getMonth();
    const names = ["January","February","March","April","May","June","July","August","September","October","November","December"];
    document.getElementById("monthYear").innerText = `${names[m]} ${y}`;
    const first = new Date(y, m, 1).getDay();
    const total = new Date(y, m + 1, 0).getDate();
    const today = new Date();
    const grid = document.getElementById("daysGrid");
    grid.innerHTML = "";

    for (let i = 0; i < first; i++) {
      const e = document.createElement("div");
      e.className = "empty";
      grid.appendChild(e);
    }
    for (let d = 1; d <= total; d++) {
      const cell = document.createElement("div");
      cell.innerText = d;
      if (d === today.getDate() && m === today.getMonth() && y === today.getFullYear()) {
        cell.classList.add("today");
      }
      grid.appendChild(cell);
    }
  }

  function changeMonth(step) {
    calDate.setMonth(calDate.getMonth() + step);
    renderCalendar();
  }

  /* Weather & State Dropdown Population */
  function populateStates() {
    const weatherSel = document.getElementById("stateSelect");
    const loginSel = document.getElementById("loginStateSelect");
    const simSel = document.getElementById("simStateSelect");

    Object.keys(INDIA_STATES_PLACES).sort().forEach(st => {
      [weatherSel, loginSel, simSel].forEach(sel => {
        if (!sel) return;
        const opt = document.createElement("option");
        opt.value = st;
        opt.innerText = st;
        sel.appendChild(opt);
      });
    });
  }

  function onStateChange() {
    const st = document.getElementById("stateSelect").value;
    const container = document.getElementById("placesContainer");
    const chips = document.getElementById("placeChips");
    document.getElementById("weatherResult").innerHTML = "";

    if (!st) {
      container.style.display = "none";
      return;
    }

    container.style.display = "block";
    chips.innerHTML = "";
    INDIA_STATES_PLACES[st].forEach(place => {
      const btn = document.createElement("button");
      btn.className = "place-chip";
      btn.innerText = place;
      btn.onclick = () => fetch7DayWeather(`${place}, ${st}, India`, place, btn);
      chips.appendChild(btn);
    });
  }

  function searchCustomTown() {
    const st = document.getElementById("stateSelect").value;
    const q = document.getElementById("customTownInput").value.trim();
    if (!q) return;
    fetch7DayWeather(`${q}${st ? ", " + st : ""}, India`, q, null);
  }

  function weatherCodeLabel(code) {
    if (code === 0) return "☀️ Clear Sky";
    if ([1, 2, 3].includes(code)) return "⛅ Partly Cloudy";
    if ([45, 48].includes(code)) return "🌫️ Fog / Mist";
    if ([51, 53, 55, 61, 63, 65, 80, 81, 82].includes(code)) return "🌧️ Rain";
    if ([71, 73, 75].includes(code)) return "❄️ Snow";
    if ([95, 96, 99].includes(code)) return "⛈️ Thunderstorm";
    return "🌤️ Weather";
  }

  async function fetch7DayWeather(queryText, labelTitle, btnEl) {
    if (!getEffectiveAccess().weaActive) {
      alert("Weather dekhne ke liye active plan aur MB hona zaruri hai.");
      return;
    }

    document.querySelectorAll(".place-chip").forEach(c => c.classList.remove("active"));
    if (btnEl) btnEl.classList.add("active");

    const out = document.getElementById("weatherResult");
    out.innerHTML = `<div class="muted">🔍 ${labelTitle} ka 7-day weather load ho raha hai...</div>`;

    try {
      const geoRes = await fetch(`https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(queryText)}&count=1&language=en&format=json`);
      const geoData = await geoRes.json();
      if (!geoData.results || !geoData.results.length) {
        out.innerHTML = `<div class="fail">Jila / kasba nahi mila. Dusra naam try karein.</div>`;
        return;
      }

      const loc = geoData.results[0];
      const wxRes = await fetch(
        `https://api.open-meteo.com/v1/forecast?latitude=${loc.latitude}&longitude=${loc.longitude}&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max&timezone=auto&forecast_days=7`
      );
      const wxData = await wxRes.json();
      const daily = wxData.daily;

      let html = `<div style="font-size:13px;font-weight:700;color:#38bdf8;margin-bottom:4px;">📍 ${loc.name}${loc.admin1 ? ", " + loc.admin1 : ""} — Next 7 Days</div>`;
      for (let i = 0; i < daily.time.length; i++) {
        const dt = new Date(daily.time[i]).toLocaleDateString("en-IN", { weekday: "short", day: "numeric", month: "short" });
        const cond = weatherCodeLabel(daily.weather_code[i]);
        const hi = Math.round(daily.temperature_2m_max[i]);
        const lo = Math.round(daily.temperature_2m_min[i]);
        const rain = daily.precipitation_probability_max?.[i] ?? 0;
        html += `
          <div class="forecast-item">
            <div><b>${dt}</b> • <span style="color:#cbd5e1;">${cond}</span><div style="font-size:11px;color:#94a3b8;">Rain chance: ${rain}%</div></div>
            <div class="temp-badge">${hi}°C / ${lo}°C</div>
          </div>`;
      }
      out.innerHTML = html;
    } catch (err) {
      out.innerHTML = `<div class="fail">Weather data fetch nahi ho paaya. Internet check karein.</div>`;
    }
  }

  /* =========================================================================
     BLOXORZ — UNLIMITED PROGRESSIVE 3D ISOMETRIC ROLLING BLOCK PUZZLE
     ========================================================================= */
  let bxLevel = 1;
  let bxMoves = 0;
  let bxMapSeedOffset = 0;
  let bxGrid = [];
  let bxStart = { r: 1, c: 1 };
  let bxGoal = { r: 4, c: 6 };
  let bxSwitch = null;
  let bxBridgeActive = false;
  let bxBlock = { r1: 1, c1: 1, r2: 1, c2: 1 };
  let bxFallingAnim = null;

  function getBloxorzLevelStorageKey() {
    return `bloxorz_level_${currentUserPhone || "guest"}`;
  }

  function loadUserBloxorzLevelProgress() {
    const saved = parseInt(localStorage.getItem(getBloxorzLevelStorageKey()) || "1", 10);
    bxLevel = saved >= 1 ? saved : 1;
    bxMapSeedOffset = 0;
    generateBloxorzLevel(bxLevel);
  }

  function saveUserBloxorzLevelProgress() {
    localStorage.setItem(getBloxorzLevelStorageKey(), String(bxLevel));
  }

  function ensureBloxorzLevelLoaded() {
    if (!bxGrid.length) {
      loadUserBloxorzLevelProgress();
    }
  }

  function regenerateDifferentBloxorzMap() {
    if (!getEffectiveAccess().gameActive) return;
    bxMapSeedOffset += 1;
    generateBloxorzLevel(bxLevel);
  }

  function seededRand(seed) {
    let x = Math.sin(seed * 9999.91 + 17.3) * 10000;
    return x - Math.floor(x);
  }

  function getNextBlockCoords(state, dir) {
    const isStanding = (state.r1 === state.r2 && state.c1 === state.c2);
    if (isStanding) {
      const r = state.r1, c = state.c1;
      if (dir === "UP")    return { r1: r - 2, c1: c, r2: r - 1, c2: c };
      if (dir === "DOWN")  return { r1: r + 1, c1: c, r2: r + 2, c2: c };
      if (dir === "LEFT")  return { r1: r, c1: c - 2, r2: r, c2: c - 1 };
      if (dir === "RIGHT") return { r1: r, c1: c + 1, r2: r, c2: c + 2 };
    } else if (state.c1 === state.c2) {
      const rMin = Math.min(state.r1, state.r2);
      const rMax = Math.max(state.r1, state.r2);
      const c = state.c1;
      if (dir === "UP")    return { r1: rMin - 1, c1: c, r2: rMin - 1, c2: c };
      if (dir === "DOWN")  return { r1: rMax + 1, c1: c, r2: rMax + 1, c2: c };
      if (dir === "LEFT")  return { r1: rMin, c1: c - 1, r2: rMax, c2: c - 1 };
      if (dir === "RIGHT") return { r1: rMin, c1: c + 1, r2: rMax, c2: c + 1 };
    } else {
      const cMin = Math.min(state.c1, state.c2);
      const cMax = Math.max(state.c1, state.c2);
      const r = state.r1;
      if (dir === "UP")    return { r1: r - 1, c1: cMin, r2: r - 1, c2: cMax };
      if (dir === "DOWN")  return { r1: r + 1, c1: cMin, r2: r + 1, c2: cMax };
      if (dir === "LEFT")  return { r1: r, c1: cMin - 1, r2: r, c2: cMin - 1 };
      if (dir === "RIGHT") return { r1: r, c1: cMax + 1, r2: r, c2: cMax + 1 };
    }
    return state;
  }

  function isCellWalkable(grid, r, c, bridgeOpen) {
    if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length) return false;
    const t = grid[r][c];
    if (t === 0) return false;
    if (t === 4 && !bridgeOpen) return false;
    return true;
  }

  function isBlockStateValid(grid, st, goal, bridgeOpen) {
    const standing = (st.r1 === st.r2 && st.c1 === st.c2);
    if (standing && st.r1 === goal.r && st.c1 === goal.c) return true;
    if (!isCellWalkable(grid, st.r1, st.c1, bridgeOpen)) return false;
    if (!isCellWalkable(grid, st.r2, st.c2, bridgeOpen)) return false;
    if (standing && grid[st.r1][st.c1] === 2) return false;
    return true;
  }

  function generateBloxorzLevel(lvl) {
    document.getElementById("bxWinOverlay").classList.remove("active");
    bxFallingAnim = null;

    const rows = Math.min(11, 6 + Math.floor((lvl - 1) / 3));
    const cols = Math.min(14, 8 + Math.floor((lvl - 1) / 2));
    const minStepsTarget = Math.min(26, 6 + lvl * 2);

    let bestPuzzle = null;

    for (let attempt = 0; attempt < 24; attempt++) {
      const seedBase = lvl * 131 + bxMapSeedOffset * 37 + attempt * 19;
      const grid = Array.from({ length: rows }, () => Array(cols).fill(0));

      const startR = 1 + Math.floor(seededRand(seedBase + 1) * (rows - 2));
      const startC = 1;
      const start = { r: startR, c: startC };
      grid[startR][startC] = 1;

      let cur = { r1: startR, c1: startC, r2: startR, c2: startC };
      const visitedKeys = new Set([`${cur.r1},${cur.c1},${cur.r2},${cur.c2}`]);
      const dirs = ["RIGHT", "UP", "DOWN", "LEFT"];
      let validMovesMade = 0;
      let lastStanding = { r: startR, c: startC };
      const pathTiles = new Set([`${startR},${startC}`]);

      for (let step = 0; step < minStepsTarget * 4 && validMovesMade < minStepsTarget; step++) {
        const shuffled = [...dirs].sort((a, b) =>
          seededRand(seedBase + step * 7 + a.charCodeAt(0)) - seededRand(seedBase + step * 7 + b.charCodeAt(0))
        );
        if (seededRand(seedBase + step * 13) < 0.48) {
          shuffled.unshift("RIGHT");
        }

        for (const d of shuffled) {
          const nxt = getNextBlockCoords(cur, d);
          if (nxt.r1 < 1 || nxt.r1 >= rows - 1 || nxt.r2 < 1 || nxt.r2 >= rows - 1) continue;
          if (nxt.c1 < 1 || nxt.c1 >= cols - 1 || nxt.c2 < 1 || nxt.c2 >= cols - 1) continue;

          const key = `${nxt.r1},${nxt.c1},${nxt.r2},${nxt.c2}`;
          if (visitedKeys.has(key)) continue;

          visitedKeys.add(key);
          grid[nxt.r1][nxt.c1] = 1;
          grid[nxt.r2][nxt.c2] = 1;
          pathTiles.add(`${nxt.r1},${nxt.c1}`);
          pathTiles.add(`${nxt.r2},${nxt.c2}`);

          cur = nxt;
          validMovesMade++;
          if (cur.r1 === cur.r2 && cur.c1 === cur.c2 && !(cur.r1 === startR && cur.c1 === startC)) {
            lastStanding = { r: cur.r1, c: cur.c1 };
          }
          break;
        }
      }

      const goal = { r: lastStanding.r, c: lastStanding.c };
      grid[goal.r][goal.c] = 1;
      for (let dr = -1; dr <= 1; dr++) {
        for (let dc = -1; dc <= 1; dc++) {
          const nr = goal.r + dr, nc = goal.c + dc;
          if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && seededRand(seedBase + nr * 5 + nc) < 0.65) {
            grid[nr][nc] = 1;
          }
        }
      }

      for (let dr = -1; dr <= 1; dr++) {
        for (let dc = 0; dc <= 1; dc++) {
          const nr = start.r + dr, nc = start.c + dc;
          if (nr >= 0 && nr < rows && nc >= 0 && nc < cols) {
            grid[nr][nc] = 1;
          }
        }
      }

      if (lvl >= 3) {
        for (let r = 0; r < rows; r++) {
          for (let c = 0; c < cols; c++) {
            if (grid[r][c] === 1 && !(r === start.r && c === start.c) && !(r === goal.r && c === goal.c)) {
              if (!pathTiles.has(`${r},${c}`) && seededRand(seedBase + r * 31 + c * 17) < Math.min(0.45, 0.14 + lvl * 0.02)) {
                grid[r][c] = 2;
              }
            }
          }
        }
      }

      let swObj = null;
      if (lvl >= 4) {
        const candidates = [];
        for (let r = 1; r < rows - 1; r++) {
          for (let c = 1; c < Math.floor(cols / 2); c++) {
            if (grid[r][c] === 1 && !(r === start.r && c === start.c) && !(r === goal.r && c === goal.c)) {
              candidates.push([r, c]);
            }
          }
        }
        const bridgeCandidates = [];
        for (let r = 1; r < rows - 1; r++) {
          for (let c = Math.floor(cols / 2); c < cols - 1; c++) {
            if (grid[r][c] === 1 && !(r === goal.r && c === goal.c) && Math.abs(c - goal.c) >= 2) {
              bridgeCandidates.push([r, c]);
            }
          }
        }
        if (candidates.length > 0 && bridgeCandidates.length > 0) {
          const swPos = candidates[Math.floor(seededRand(seedBase + 77) * candidates.length)];
          const brPos = bridgeCandidates[Math.floor(seededRand(seedBase + 88) * bridgeCandidates.length)];
          grid[swPos[0]][swPos[1]] = 3;
          grid[brPos[0]][brPos[1]] = 4;
          swObj = { r: swPos[0], c: swPos[1], bridges: [brPos] };
        }
      }

      if (validMovesMade >= Math.max(4, Math.floor(minStepsTarget * 0.6))) {
        bestPuzzle = { grid, start, goal, swObj, steps: validMovesMade };
        break;
      }
      bestPuzzle = { grid, start, goal, swObj, steps: validMovesMade };
    }

    bxGrid = bestPuzzle.grid;
    bxStart = bestPuzzle.start;
    bxGoal = bestPuzzle.goal;
    bxSwitch = bestPuzzle.swObj;
    resetCurrentBloxorzLevel();
  }

  function resetCurrentBloxorzLevel() {
    bxMoves = 0;
    bxBridgeActive = false;
    bxFallingAnim = null;
    bxBlock = { r1: bxStart.r, c1: bxStart.c, r2: bxStart.r, c2: bxStart.c };
    document.getElementById("bxWinOverlay").classList.remove("active");
    updateBloxorzHud();
    drawBloxorzBoard();
  }

  function advanceToNextBloxorzLevel() {
    if (!getEffectiveAccess().gameActive) return;
    bxLevel += 1;
    bxMapSeedOffset = 0;
    saveUserBloxorzLevelProgress();
    generateBloxorzLevel(bxLevel);
  }

  function updateBloxorzHud() {
    document.getElementById("bxLevelNum").innerText = bxLevel;
    document.getElementById("bxMovesCount").innerText = bxMoves;
    let tier = "Easy";
    if (bxLevel >= 3 && bxLevel <= 5) tier = "Medium (Fragile Tiles)";
    else if (bxLevel >= 6 && bxLevel <= 10) tier = "Hard (Switches + Bridges)";
    else if (bxLevel >= 11) tier = "Master Puzzle";
    document.getElementById("bxDiffLabel").innerText = `Stage ${bxLevel} • ${tier}`;
  }

  function moveBloxorz(dir) {
    if (!getEffectiveAccess().gameActive) {
      alert("Game khelne ke liye active recharge hona zaruri hai.");
      return;
    }
    if (bxFallingAnim || document.getElementById("bxWinOverlay").classList.contains("active")) return;

    const next = getNextBlockCoords(bxBlock, dir);
    bxBlock = next;
    bxMoves += 1;

    if (bxSwitch) {
      const hitSwitch =
        (next.r1 === bxSwitch.r && next.c1 === bxSwitch.c) ||
        (next.r2 === bxSwitch.r && next.c2 === bxSwitch.c);
      if (hitSwitch) {
        bxBridgeActive = !bxBridgeActive;
      }
    }

    updateBloxorzHud();

    const standing = (next.r1 === next.r2 && next.c1 === next.c2);

    if (standing && next.r1 === bxGoal.r && next.c1 === bxGoal.c) {
      drawBloxorzBoard(true);
      setTimeout(() => {
        document.getElementById("bxWinTitle").innerText = `Bloxorz Level ${bxLevel} Clear!`;
        document.getElementById("bxWinSub").innerText = `Total Moves: ${bxMoves} • Agla level aur kathin hoga!`;
        document.getElementById("bxWinOverlay").classList.add("active");
      }, 260);
      return;
    }

    if (!isBlockStateValid(bxGrid, next, bxGoal, bxBridgeActive)) {
      bxFallingAnim = { progress: 0 };
      drawBloxorzBoard();
      setTimeout(() => {
        resetCurrentBloxorzLevel();
      }, 420);
      return;
    }

    drawBloxorzBoard();
  }

  function initBloxorzGameEvents() {
    const canvas = document.getElementById("bloxorzCanvas");
    let touchStartX = 0, touchStartY = 0;

    canvas.addEventListener("touchstart", (e) => {
      if (e.touches.length > 0) {
        touchStartX = e.touches[0].clientX;
        touchStartY = e.touches[0].clientY;
      }
    }, { passive: true });

    canvas.addEventListener("touchend", (e) => {
      if (e.changedTouches.length > 0) {
        const dx = e.changedTouches[0].clientX - touchStartX;
        const dy = e.changedTouches[0].clientY - touchStartY;
        if (Math.max(Math.abs(dx), Math.abs(dy)) > 22) {
          if (Math.abs(dx) > Math.abs(dy)) {
            moveBloxorz(dx > 0 ? "RIGHT" : "LEFT");
          } else {
            moveBloxorz(dy > 0 ? "DOWN" : "UP");
          }
        }
      }
    });

    window.addEventListener("keydown", (e) => {
      if (!document.getElementById("viewGame").classList.contains("active-view")) return;
      if (activeGameMode !== "BLOXORZ") return;
      if (e.key === "ArrowUp" || e.key === "w") { e.preventDefault(); moveBloxorz("UP"); }
      if (e.key === "ArrowDown" || e.key === "s") { e.preventDefault(); moveBloxorz("DOWN"); }
      if (e.key === "ArrowLeft" || e.key === "a") { e.preventDefault(); moveBloxorz("LEFT"); }
      if (e.key === "ArrowRight" || e.key === "d") { e.preventDefault(); moveBloxorz("RIGHT"); }
    });
  }

  function drawBloxorzBoard(sunkInGoal = false) {
    const canvas = document.getElementById("bloxorzCanvas");
    if (!canvas || !bxGrid.length) return;
    const ctx = canvas.getContext("2d");
    const W = canvas.width;
    const H = canvas.height;

    ctx.clearRect(0, 0, W, H);

    const bgGrad = ctx.createLinearGradient(0, 0, 0, H);
    bgGrad.addColorStop(0, "#ea580c");
    bgGrad.addColorStop(0.55, "#b91c1c");
    bgGrad.addColorStop(1, "#2a0804");
    ctx.fillStyle = bgGrad;
    ctx.fillRect(0, 0, W, H);

    ctx.fillStyle = "rgba(255,255,255,0.85)";
    ctx.font = "800 18px Inter, sans-serif";
    ctx.fillText(`STAGE ${bxLevel}`, 20, 30);
    ctx.textAlign = "right";
    ctx.fillText(`MOVES: ${bxMoves}`, W - 20, 30);
    ctx.textAlign = "left";

    const rows = bxGrid.length;
    const cols = bxGrid[0].length;

    const totalSpan = rows + cols;
    const tileW = Math.min(68, Math.floor((W * 0.86) / (totalSpan * 0.52)));
    const tileH = Math.round(tileW * 0.52);
    const tileDepth = Math.round(tileH * 0.42);

    const originX = W / 2 + ((rows - cols) * tileW) / 4;
    const originY = H / 2 - ((rows + cols) * tileH) / 4 + 26;

    const isoPt = (r, c, z = 0) => ({
      x: originX + (c - r) * (tileW / 2),
      y: originY + (c + r) * (tileH / 2) - z
    });

    for (let sum = 0; sum <= rows + cols - 2; sum++) {
      for (let r = 0; r < rows; r++) {
        const c = sum - r;
        if (c < 0 || c >= cols) continue;

        const t = bxGrid[r][c];
        if (t === 0) continue;
        if (t === 4 && !bxBridgeActive) continue;

        const isGoal = (r === bxGoal.r && c === bxGoal.c);
        const pTop = isoPt(r, c, 0);
        const pRight = isoPt(r, c + 1, 0);
        const pBot = isoPt(r + 1, c + 1, 0);
        const pLeft = isoPt(r + 1, c, 0);

        ctx.beginPath();
        ctx.moveTo(pLeft.x, pLeft.y);
        ctx.lineTo(pBot.x, pBot.y);
        ctx.lineTo(pBot.x, pBot.y + tileDepth);
        ctx.lineTo(pLeft.x, pLeft.y + tileDepth);
        ctx.closePath();
        ctx.fillStyle = t === 2 ? "#9a3412" : (t === 4 ? "#0369a1" : "#64748b");
        ctx.fill();

        ctx.beginPath();
        ctx.moveTo(pBot.x, pBot.y);
        ctx.lineTo(pRight.x, pRight.y);
        ctx.lineTo(pRight.x, pRight.y + tileDepth);
        ctx.lineTo(pBot.x, pBot.y + tileDepth);
        ctx.closePath();
        ctx.fillStyle = t === 2 ? "#7c2d12" : (t === 4 ? "#075985" : "#475569");
        ctx.fill();

        ctx.beginPath();
        ctx.moveTo(pTop.x, pTop.y);
        ctx.lineTo(pRight.x, pRight.y);
        ctx.lineTo(pBot.x, pBot.y);
        ctx.lineTo(pLeft.x, pLeft.y);
        ctx.closePath();

        if (isGoal) {
          ctx.fillStyle = "#090d16";
        } else if (t === 2) {
          ctx.fillStyle = "#fb923c";
        } else if (t === 4) {
          ctx.fillStyle = "#38bdf8";
        } else {
          ctx.fillStyle = ((r + c) % 2 === 0) ? "#e2e8f0" : "#cbd5e1";
        }
        ctx.fill();
        ctx.strokeStyle = isGoal ? "#1e293b" : "#94a3b8";
        ctx.lineWidth = 1.4;
        ctx.stroke();

        if (t === 3) {
          const center = isoPt(r + 0.5, c + 0.5, 0);
          ctx.beginPath();
          ctx.ellipse(center.x, center.y, tileW * 0.18, tileH * 0.18, 0, 0, Math.PI * 2);
          ctx.fillStyle = bxBridgeActive ? "#22c55e" : "#0284c7";
          ctx.fill();
          ctx.strokeStyle = "#ffffff";
          ctx.lineWidth = 1.5;
          ctx.stroke();
        }
      }
    }

    const rMin = Math.min(bxBlock.r1, bxBlock.r2);
    const rMax = Math.max(bxBlock.r1, bxBlock.r2) + 1;
    const cMin = Math.min(bxBlock.c1, bxBlock.c2);
    const cMax = Math.max(bxBlock.c1, bxBlock.c2) + 1;

    const isStanding = (bxBlock.r1 === bxBlock.r2 && bxBlock.c1 === bxBlock.c2);
    let blockHeight = isStanding ? tileW * 1.02 : tileW * 0.51;
    let zDrop = 0;

    if (sunkInGoal) {
      zDrop = -blockHeight * 0.65;
    } else if (bxFallingAnim) {
      zDrop = -tileW * 0.85;
    }

    const bTop = isoPt(rMin, cMin, zDrop);
    const bRight = isoPt(rMin, cMax, zDrop);
    const bBot = isoPt(rMax, cMax, zDrop);
    const bLeft = isoPt(rMax, cMin, zDrop);

    const tTop = isoPt(rMin, cMin, zDrop + blockHeight);
    const tRight = isoPt(rMin, cMax, zDrop + blockHeight);
    const tBot = isoPt(rMax, cMax, zDrop + blockHeight);
    const tLeft = isoPt(rMax, cMin, zDrop + blockHeight);

    ctx.beginPath();
    ctx.moveTo(tLeft.x, tLeft.y);
    ctx.lineTo(tBot.x, tBot.y);
    ctx.lineTo(bBot.x, bBot.y);
    ctx.lineTo(bLeft.x, bLeft.y);
    ctx.closePath();
    ctx.fillStyle = "#57534e";
    ctx.fill();
    ctx.strokeStyle = "#292524";
    ctx.lineWidth = 1.6;
    ctx.stroke();

    ctx.beginPath();
    ctx.moveTo(tBot.x, tBot.y);
    ctx.lineTo(tRight.x, tRight.y);
    ctx.lineTo(bRight.x, bRight.y);
    ctx.lineTo(bBot.x, bBot.y);
    ctx.closePath();
    ctx.fillStyle = "#44403c";
    ctx.fill();
    ctx.stroke();

    ctx.beginPath();
    ctx.moveTo(tTop.x, tTop.y);
    ctx.lineTo(tRight.x, tRight.y);
    ctx.lineTo(tBot.x, tBot.y);
    ctx.lineTo(tLeft.x, tLeft.y);
    ctx.closePath();
    const blockGrad = ctx.createLinearGradient(tLeft.x, tTop.y, tRight.x, tBot.y);
    blockGrad.addColorStop(0, "#9a3412");
    blockGrad.addColorStop(0.5, "#78716c");
    blockGrad.addColorStop(1, "#7c2d12");
    ctx.fillStyle = blockGrad;
    ctx.fill();
    ctx.stroke();
  }

  /* =========================================================================
     UNLIMITED ARROW ESCAPE PUZZLE GAME
     ========================================================================= */
  const AG_DIRS = [
    { dr: -1, dc: 0, name: "UP" },
    { dr: 0, dc: 1, name: "RIGHT" },
    { dr: 1, dc: 0, name: "DOWN" },
    { dr: 0, dc: -1, name: "LEFT" }
  ];

  let agLevel = 1;
  let agGridSize = 6;
  let agArrows = [];
  let agInitialSnapshot = [];
  let agHintArrowId = null;
  let agAnimLoopRunning = false;

  function getArrowLevelStorageKey() {
    return `arrow_game_level_${currentUserPhone || "guest"}`;
  }

  function loadUserArrowLevelProgress() {
    const saved = parseInt(localStorage.getItem(getArrowLevelStorageKey()) || "1", 10);
    agLevel = saved >= 1 ? saved : 1;
    generateArrowLevel(agLevel);
  }

  function saveUserArrowLevelProgress() {
    localStorage.setItem(getArrowLevelStorageKey(), String(agLevel));
  }

  function ensureArrowLevelLoaded() {
    if (!agArrows.length && !agInitialSnapshot.length) {
      loadUserArrowLevelProgress();
    }
  }

  function getDifficultyProfileForLevel(lvl) {
    const size = Math.min(16, 6 + Math.floor((lvl - 1) / 2));
    const maxLen = Math.min(9, 3 + Math.floor((lvl - 1) / 3));
    const densityTarget = Math.min(0.84, 0.48 + (lvl - 1) * 0.025);
    let label = "Easy";
    if (lvl >= 3 && lvl <= 5) label = "Medium";
    else if (lvl >= 6 && lvl <= 10) label = "Hard";
    else if (lvl >= 11 && lvl <= 18) label = "Expert";
    else if (lvl >= 19) label = "Master";
    return { size, maxLen, densityTarget, label };
  }

  function isPathClearToEdge(occupiedMap, size, headR, headC, dirIdx, selfId) {
    const d = AG_DIRS[dirIdx];
    let r = headR + d.dr;
    let c = headC + d.dc;
    while (r >= 0 && r < size && c >= 0 && c < size) {
      const occ = occupiedMap[r][c];
      if (occ !== null && occ !== selfId) {
        return false;
      }
      r += d.dr;
      c += d.dc;
    }
    return true;
  }

  function generateArrowLevel(lvl) {
    const profile = getDifficultyProfileForLevel(lvl);
    const size = profile.size;
    agGridSize = size;
    agHintArrowId = null;
    document.getElementById("agWinOverlay").classList.remove("active");

    const occ = Array.from({ length: size }, () => Array(size).fill(null));
    const generated = [];
    const targetCells = Math.floor(size * size * profile.densityTarget);
    let filledCells = 0;
    let idCounter = 1;
    let attempts = 0;
    const maxAttempts = size * size * 18;

    while (filledCells < targetCells && attempts < maxAttempts) {
      attempts++;
      const r0 = Math.floor(Math.random() * size);
      const c0 = Math.floor(Math.random() * size);
      if (occ[r0][c0] !== null) continue;

      const dirOrder = [0, 1, 2, 3].sort(() => Math.random() - 0.5);
      let placed = false;

      for (const dirIdx of dirOrder) {
        if (!isPathClearToEdge(occ, size, r0, c0, dirIdx, idCounter)) continue;

        const cells = [[r0, c0]];
        const desiredLen = 2 + Math.floor(Math.random() * (profile.maxLen - 1));
        const exitDir = AG_DIRS[dirIdx];

        const isOnOwnExitRay = (rr, cc) => {
          if (exitDir.dr === -1) return cc === c0 && rr < r0;
          if (exitDir.dr === 1) return cc === c0 && rr > r0;
          if (exitDir.dc === -1) return rr === r0 && cc < c0;
          if (exitDir.dc === 1) return rr === r0 && cc > c0;
          return false;
        };

        while (cells.length < desiredLen) {
          const [tr, tc] = cells[cells.length - 1];
          const neighbors = [0, 1, 2, 3]
            .map(i => [tr + AG_DIRS[i].dr, tc + AG_DIRS[i].dc])
            .filter(([nr, nc]) =>
              nr >= 0 && nr < size &&
              nc >= 0 && nc < size &&
              occ[nr][nc] === null &&
              !cells.some(([cr, cc]) => cr === nr && cc === nc) &&
              !isOnOwnExitRay(nr, nc)
            );

          if (!neighbors.length) break;
          const nextCell = neighbors[Math.floor(Math.random() * neighbors.length)];
          cells.push(nextCell);
        }

        if (cells.length >= 2) {
          const arrowId = idCounter++;
          cells.forEach(([cr, cc]) => { occ[cr][cc] = arrowId; });
          generated.push({
            id: arrowId,
            cells,
            dirIdx,
            state: "idle",
            animOffset: 0,
            blockTimer: 0
          });
          filledCells += cells.length;
          placed = true;
          break;
        }
      }

      if (!placed && attempts % 25 === 0) {
        for (const dirIdx of dirOrder) {
          if (isPathClearToEdge(occ, size, r0, c0, dirIdx, idCounter)) {
            const arrowId = idCounter++;
            occ[r0][c0] = arrowId;
            generated.push({
              id: arrowId,
              cells: [[r0, c0]],
              dirIdx,
              state: "idle",
              animOffset: 0,
              blockTimer: 0
            });
            filledCells += 1;
            break;
          }
        }
      }
    }

    agArrows = generated;
    agInitialSnapshot = JSON.parse(JSON.stringify(generated));
    updateArrowHud();
    drawArrowPuzzleBoard();
  }

  function resetCurrentArrowLevel() {
    if (!getEffectiveAccess().gameActive) return;
    agArrows = JSON.parse(JSON.stringify(agInitialSnapshot));
    agHintArrowId = null;
    document.getElementById("agWinOverlay").classList.remove("active");
    updateArrowHud();
    drawArrowPuzzleBoard();
  }

  function advanceToNextArrowLevel() {
    if (!getEffectiveAccess().gameActive) return;
    agLevel += 1;
    saveUserArrowLevelProgress();
    generateArrowLevel(agLevel);
  }

  function showArrowHint() {
    if (!getEffectiveAccess().gameActive) return;
    const occ = buildCurrentOccupancyGrid();
    const solvableArrow = agArrows.find(a =>
      a.state === "idle" && isPathClearToEdge(occ, agGridSize, a.cells[0][0], a.cells[0][1], a.dirIdx, a.id)
    );
    if (solvableArrow) {
      agHintArrowId = solvableArrow.id;
      drawArrowPuzzleBoard();
    }
  }

  function buildCurrentOccupancyGrid() {
    const occ = Array.from({ length: agGridSize }, () => Array(agGridSize).fill(null));
    for (const a of agArrows) {
      if (a.state === "exiting") continue;
      for (const [r, c] of a.cells) {
        if (r >= 0 && r < agGridSize && c >= 0 && c < agGridSize) {
          occ[r][c] = a.id;
        }
      }
    }
    return occ;
  }

  function updateArrowHud() {
    const profile = getDifficultyProfileForLevel(agLevel);
    const activeCount = agArrows.filter(a => a.state !== "exiting").length;
    document.getElementById("agLevelNum").innerText = agLevel;
    document.getElementById("agArrowsLeft").innerText = activeCount;
    document.getElementById("agDifficultyLabel").innerText = `${profile.label} • ${agGridSize}×${agGridSize}`;
  }

  function startArrowAnimLoop() {
    if (agAnimLoopRunning) return;
    agAnimLoopRunning = true;
    const step = () => {
      let needsMoreFrames = false;
      let removedAny = false;

      for (let i = agArrows.length - 1; i >= 0; i--) {
        const a = agArrows[i];
        if (a.state === "exiting") {
          a.animOffset += 0.55;
          needsMoreFrames = true;
          if (a.animOffset > agGridSize + 2) {
            agArrows.splice(i, 1);
            removedAny = true;
          }
        } else if (a.state === "blocked") {
          a.blockTimer -= 1;
          needsMoreFrames = true;
          if (a.blockTimer <= 0) {
            a.state = "idle";
          }
        }
      }

      if (removedAny) {
        updateArrowHud();
        if (agArrows.length === 0) {
          document.getElementById("agWinTitle").innerText = `Level ${agLevel} Complete!`;
          document.getElementById("agWinOverlay").classList.add("active");
        }
      }

      drawArrowPuzzleBoard();

      if (needsMoreFrames) {
        requestAnimationFrame(step);
      } else {
        agAnimLoopRunning = false;
      }
    };
    requestAnimationFrame(step);
  }

  function handleArrowCanvasTap(clientX, clientY) {
    if (!getEffectiveAccess().gameActive) {
      alert("Game khelne ke liye active recharge hona zaruri hai.");
      return;
    }
    const canvas = document.getElementById("arrowPuzzleCanvas");
    const rect = canvas.getBoundingClientRect();
    const scaleX = canvas.width / rect.width;
    const scaleY = canvas.height / rect.height;
    const px = (clientX - rect.left) * scaleX;
    const py = (clientY - rect.top) * scaleY;

    const pad = 28;
    const cellSize = (canvas.width - pad * 2) / agGridSize;
    const tappedC = Math.floor((px - pad) / cellSize);
    const tappedR = Math.floor((py - pad) / cellSize);

    if (tappedR < 0 || tappedR >= agGridSize || tappedC < 0 || tappedC >= agGridSize) return;

    const occ = buildCurrentOccupancyGrid();
    const targetId = occ[tappedR][tappedC];
    if (!targetId) return;

    const arrow = agArrows.find(a => a.id === targetId && a.state !== "exiting");
    if (!arrow) return;

    agHintArrowId = null;
    const [headR, headC] = arrow.cells[0];
    const clear = isPathClearToEdge(occ, agGridSize, headR, headC, arrow.dirIdx, arrow.id);

    if (clear) {
      arrow.state = "exiting";
      arrow.animOffset = 0.25;
      updateArrowHud();
    } else {
      arrow.state = "blocked";
      arrow.blockTimer = 24;
    }
    startArrowAnimLoop();
  }

  function initArrowPuzzleGameEvents() {
    const canvas = document.getElementById("arrowPuzzleCanvas");
    canvas.addEventListener("click", (e) => {
      handleArrowCanvasTap(e.clientX, e.clientY);
    });
  }

  function drawArrowPuzzleBoard() {
    const canvas = document.getElementById("arrowPuzzleCanvas");
    if (!canvas) return;
    const ctx = canvas.getContext("2d");
    const W = canvas.width;
    const H = canvas.height;
    const pad = 28;
    const cellSize = (W - pad * 2) / agGridSize;

    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = "#ffffff";
    ctx.fillRect(0, 0, W, H);

    ctx.fillStyle = "#e2e8f0";
    for (let r = 0; r < agGridSize; r++) {
      for (let c = 0; c < agGridSize; c++) {
        const cx = pad + (c + 0.5) * cellSize;
        const cy = pad + (r + 0.5) * cellSize;
        ctx.beginPath();
        ctx.arc(cx, cy, Math.max(2, cellSize * 0.05), 0, Math.PI * 2);
        ctx.fill();
      }
    }

    const strokeW = Math.max(4, Math.min(10, cellSize * 0.16));

    for (const a of agArrows) {
      const dir = AG_DIRS[a.dirIdx];
      let offsetX = dir.dc * a.animOffset * cellSize;
      let offsetY = dir.dr * a.animOffset * cellSize;

      if (a.state === "blocked") {
        const shake = Math.sin(a.blockTimer * 1.4) * 5;
        offsetX += dir.dc !== 0 ? shake : shake * 0.4;
        offsetY += dir.dr !== 0 ? shake : shake * 0.4;
      }

      let color = "#0f172a";
      if (a.state === "blocked") color = "#dc2626";
      else if (a.state === "exiting") color = "#16a34a";
      else if (agHintArrowId === a.id) color = "#2563eb";

      ctx.save();
      ctx.strokeStyle = color;
      ctx.fillStyle = color;
      ctx.lineWidth = strokeW;
      ctx.lineCap = "round";
      ctx.lineJoin = "round";

      if (a.state === "blocked") {
        ctx.shadowColor = "rgba(220, 38, 38, 0.45)";
        ctx.shadowBlur = 12;
      }

      const pts = [];
      for (let i = a.cells.length - 1; i >= 0; i--) {
        const [r, c] = a.cells[i];
        pts.push({
          x: pad + (c + 0.5) * cellSize + offsetX,
          y: pad + (r + 0.5) * cellSize + offsetY
        });
      }

      const headPt = pts[pts.length - 1];
      const tipX = headPt.x + dir.dc * (cellSize * 0.28);
      const tipY = headPt.y + dir.dr * (cellSize * 0.28);

      ctx.beginPath();
      if (pts.length === 1) {
        const tailX = headPt.x - dir.dc * (cellSize * 0.28);
        const tailY = headPt.y - dir.dr * (cellSize * 0.28);
        ctx.moveTo(tailX, tailY);
        ctx.lineTo(tipX, tipY);
      } else {
        ctx.moveTo(pts[0].x, pts[0].y);
        for (let i = 1; i < pts.length; i++) {
          ctx.lineTo(pts[i].x, pts[i].y);
        }
        ctx.lineTo(tipX, tipY);
      }
      ctx.stroke();

      const headLen = Math.max(10, cellSize * 0.28);
      const headHalfW = Math.max(7, cellSize * 0.21);
      const angle = Math.atan2(dir.dr, dir.dc);

      ctx.beginPath();
      ctx.moveTo(tipX + Math.cos(angle) * (headLen * 0.35), tipY + Math.sin(angle) * (headLen * 0.35));
      ctx.lineTo(
        tipX - Math.cos(angle) * headLen + Math.cos(angle + Math.PI / 2) * headHalfW,
        tipY - Math.sin(angle) * headLen + Math.sin(angle + Math.PI / 2) * headHalfW
      );
      ctx.lineTo(
        tipX - Math.cos(angle) * headLen + Math.cos(angle - Math.PI / 2) * headHalfW,
        tipY - Math.sin(angle) * headLen + Math.sin(angle - Math.PI / 2) * headHalfW
      );
      ctx.closePath();
      ctx.fill();

      ctx.restore();
    }
  }

  /* =========================================================================
     ADMIN PLANS & DATA PACKS
     ========================================================================= */
  function ensureDefaultPlansAndPacks() {
    if (!localStorage.getItem("custom_plans_v5")) {
      localStorage.setItem("custom_plans_v5", JSON.stringify(DEFAULT_PLANS));
    }
    if (!localStorage.getItem("custom_datapacks_v5")) {
      localStorage.setItem("custom_datapacks_v5", JSON.stringify(DEFAULT_DATA_PACKS));
    }
    livePlansCache = JSON.parse(localStorage.getItem("custom_plans_v5") || "[]");
    liveDataPacksCache = JSON.parse(localStorage.getItem("custom_datapacks_v5") || "[]");
  }

  function getPlans() {
    return livePlansCache.length ? livePlansCache : JSON.parse(localStorage.getItem("custom_plans_v5") || "[]");
  }

  function getDataPacks() {
    return liveDataPacksCache.length ? liveDataPacksCache : JSON.parse(localStorage.getItem("custom_datapacks_v5") || "[]");
  }

  function switchVipCreatorMode(mode) {
    const isPlan = mode === "PLAN";
    document.getElementById("vipModePlanBtn").classList.toggle("active", isPlan);
    document.getElementById("vipModeDpBtn").classList.toggle("active", !isPlan);
    document.getElementById("vipRegularPlanForm").style.display = isPlan ? "block" : "none";
    document.getElementById("vipDataPackForm").style.display = !isPlan ? "block" : "none";
  }

  function onPlanNetworkTypeChange() {
    const net = document.getElementById("planNetworkInput").value;
    const is5g = net === "5G";
    document.getElementById("plan4gDataFields").style.display = is5g ? "none" : "block";
    document.getElementById("plan5gUnlimitedNote").style.display = is5g ? "block" : "none";
  }

  function switchRechargeCategory(cat) {
    activeRechargeCategory = cat;
    const isPlan = cat === "PLAN";
    document.getElementById("subTabPlansBtn").classList.toggle("active", isPlan);
    document.getElementById("subTabDataPacksBtn").classList.toggle("active", !isPlan);
    document.getElementById("regularPlansWrapper").style.display = isPlan ? "block" : "none";
    document.getElementById("dataPacksWrapper").style.display = !isPlan ? "block" : "none";
  }

  function benefitText(code) {
    if (code === "CALENDAR_ONLY") return "Calendar Open";
    if (code === "WEATHER_ONLY") return "7-Day Weather Open";
    if (code === "GAME_ONLY") return "Bloxorz + Arrow Games Open";
    if (code === "ALL") return "Calendar + 7-Day Weather + Bloxorz & Arrow Games Open";
    if (code === "DATA_ADDON") return "Data Add-on Pack Open";
    return "Calendar Open + 7-Day Weather Open";
  }

  function renderPlans() {
    const plans = getPlans();
    const list = document.getElementById("plansList");
    list.innerHTML = "";
    const vip = isVipUser();

    if (!plans.length) {
      list.innerHTML = `<div class="muted">Abhi koi plan nahi hai.</div>`;
      return;
    }

    plans.forEach(p => {
      const card = document.createElement("div");
      card.className = "plan-card-row";
      const is5g = p.networkType === "5G";
      const badgeText = p.tag || (is5g ? "5G + UNLIMITED DATA" : `4G ${benefitText(p.benefit).toUpperCase()}`);
      const dataColVal = is5g ? "Unlimited" : `${p.perDayGb || 0} GB/Day`;
      const totalDataFooter = is5g ? "Unlimited 5G Data" : `Total: ${p.totalGb || 0} GB (${(p.totalGb || 0) * MB_PER_GB} MB)`;

      card.innerHTML = `
        <div class="plan-top-strip">
          <span class="plan-tag-pill">${badgeText}</span>
          <span class="plan-net-badge ${is5g ? "" : "net-4g"}">${is5g ? "TRUE 5G" : "4G HIGH SPEED"}</span>
        </div>
        <div class="plan-main-line">
          <div class="plan-price-big">${formatRupeeHtml(p.price)}</div>
          <div class="plan-specs-group">
            <div class="plan-spec-col">
              <div class="plan-spec-lbl">Validity</div>
              <div class="plan-spec-val">${p.days} Days</div>
            </div>
            <div class="plan-spec-col">
              <div class="plan-spec-lbl">Data</div>
              <div class="plan-spec-val">${dataColVal}</div>
            </div>
          </div>
          <button class="buy-pill-btn" onclick="onBuyPlanClick('${p.id}', 'PLAN')">Buy</button>
        </div>
        <div class="plan-sub-footer">
          <span>${benefitText(p.benefit)}</span>
          <span>${totalDataFooter}</span>
        </div>
        ${vip ? `
          <div class="vip-card-controls">
            <button class="btn-sm btn-edit" onclick="editVipPlan('${p.id}')">Edit</button>
            <button class="btn-sm btn-del" onclick="deleteVipPlan('${p.id}')">Delete</button>
          </div>` : ""}
      `;
      list.appendChild(card);
    });
  }

  function renderDataPacks() {
    const packs = getDataPacks();
    const list = document.getElementById("dataPacksList");
    list.innerHTML = "";
    const vip = isVipUser();

    if (!packs.length) {
      list.innerHTML = `<div class="muted">Abhi koi Data Pack nahi hai.</div>`;
      return;
    }

    packs.forEach(dp => {
      const card = document.createElement("div");
      card.className = "plan-card-row";
      const badgeText = dp.tag || `DATA PACK • ${dp.totalGb} GB`;

      card.innerHTML = `
        <div class="plan-top-strip">
          <span class="plan-tag-pill plan-tag-datapack">${badgeText}</span>
          <span class="plan-net-badge net-4g">DATA ADD-ON</span>
        </div>
        <div class="plan-main-line">
          <div class="plan-price-big">${formatRupeeHtml(dp.price)}</div>
          <div class="plan-specs-group">
            <div class="plan-spec-col">
              <div class="plan-spec-lbl">Validity</div>
              <div class="plan-spec-val">${dp.days} Days</div>
            </div>
            <div class="plan-spec-col">
              <div class="plan-spec-lbl">Total Data</div>
              <div class="plan-spec-val">${dp.totalGb} GB</div>
            </div>
          </div>
          <button class="buy-pill-btn" onclick="onBuyPlanClick('${dp.id}', 'DATAPACK')">Buy</button>
        </div>
        <div class="plan-sub-footer">
          <span>Per Day: ${dp.perDayGb} GB/Day</span>
          <span>${dp.totalGb * MB_PER_GB} MB Add-on</span>
        </div>
        ${vip ? `
          <div class="vip-card-controls">
            <button class="btn-sm btn-edit" onclick="editVipDataPack('${dp.id}')">Edit</button>
            <button class="btn-sm btn-del" onclick="deleteVipDataPack('${dp.id}')">Delete</button>
          </div>` : ""}
      `;
      list.appendChild(card);
    });
  }

  async function saveVipPlan() {
    const price = parseInt(document.getElementById("planPriceInput").value, 10);
    const days = parseInt(document.getElementById("planValidityInput").value, 10);
    const benefit = document.getElementById("planBenefitInput").value;
    const networkType = document.getElementById("planNetworkInput").value;
    const totalGb = networkType === "5G" ? 0 : parseFloat(document.getElementById("planTotalGbInput").value || "0");
    const perDayGb = networkType === "5G" ? 0 : parseFloat(document.getElementById("planPerDayGbInput").value || "0");
    const editId = document.getElementById("editPlanId").value;

    if (!price || price <= 0 || !days || days <= 0) {
      alert("Sahi Price aur Validity (days) daalein.");
      return;
    }
    if (networkType === "4G" && (totalGb <= 0 || perDayGb <= 0)) {
      alert("4G Plan me Total Data (GB) aur Per Day GB dono daalein.");
      return;
    }

    const tag = networkType === "5G"
      ? `5G + ${benefitText(benefit).toUpperCase()}`
      : `4G ${totalGb} GB • ${benefitText(benefit).toUpperCase()}`;

    let plans = [...getPlans()];
    if (editId) {
      plans = plans.map(p => p.id === editId
        ? { ...p, kind: "PLAN", price, days, benefit, networkType, totalGb, perDayGb, tag }
        : p);
    } else {
      plans.push({ id: "plan_" + Date.now(), kind: "PLAN", price, days, benefit, networkType, totalGb, perDayGb, tag });
    }
    livePlansCache = plans;
    localStorage.setItem("custom_plans_v5", JSON.stringify(plans));
    await dbPut("plans", plans);

    resetPlanForm();
    renderPlans();
  }

  function editVipPlan(id) {
    const p = getPlans().find(x => x.id === id);
    if (!p) return;
    switchVipCreatorMode("PLAN");
    document.getElementById("editPlanId").value = p.id;
    document.getElementById("planPriceInput").value = p.price;
    document.getElementById("planValidityInput").value = p.days;
    document.getElementById("planBenefitInput").value = p.benefit;
    document.getElementById("planNetworkInput").value = p.networkType || "4G";
    onPlanNetworkTypeChange();
    document.getElementById("planTotalGbInput").value = p.totalGb || "";
    document.getElementById("planPerDayGbInput").value = p.perDayGb || "";
    document.getElementById("savePlanBtn").innerText = "Plan Update & Live Sync Karein";
    document.getElementById("cancelEditBtn").style.display = "block";
  }

  async function deleteVipPlan(id) {
    const plans = getPlans().filter(x => x.id !== id);
    livePlansCache = plans;
    localStorage.setItem("custom_plans_v5", JSON.stringify(plans));
    await dbPut("plans", plans);

    if (selectedPlan && selectedPlan.id === id) selectedPlan = null;
    if (document.getElementById("editPlanId").value === id) resetPlanForm();
    renderPlans();
  }

  function resetPlanForm() {
    document.getElementById("editPlanId").value = "";
    document.getElementById("planPriceInput").value = "";
    document.getElementById("planValidityInput").value = "";
    document.getElementById("planBenefitInput").value = "ALL";
    document.getElementById("planNetworkInput").value = "4G";
    onPlanNetworkTypeChange();
    document.getElementById("planTotalGbInput").value = "";
    document.getElementById("planPerDayGbInput").value = "";
    document.getElementById("savePlanBtn").innerText = "Plan Create & Live Sync Karein";
    document.getElementById("cancelEditBtn").style.display = "none";
  }

  async function saveVipDataPack() {
    const price = parseInt(document.getElementById("dpPriceInput").value, 10);
    const days = parseInt(document.getElementById("dpValidityInput").value, 10);
    const totalGb = parseFloat(document.getElementById("dpTotalGbInput").value || "0");
    const perDayGb = parseFloat(document.getElementById("dpPerDayGbInput").value || "0");
    const editId = document.getElementById("editDpId").value;

    if (!price || price <= 0 || !days || days <= 0 || totalGb <= 0 || perDayGb <= 0) {
      alert("Data Pack me Price, Validity, Kul Data (GB) aur Per Day GB sabhi sahi daalein.");
      return;
    }

    const tag = `DATA PACK • ${totalGb} GB`;
    let packs = [...getDataPacks()];
    if (editId) {
      packs = packs.map(d => d.id === editId
        ? { ...d, kind: "DATAPACK", price, days, benefit: "DATA_ADDON", networkType: "4G", totalGb, perDayGb, tag }
        : d);
    } else {
      packs.push({ id: "dp_" + Date.now(), kind: "DATAPACK", price, days, benefit: "DATA_ADDON", networkType: "4G", totalGb, perDayGb, tag });
    }

    liveDataPacksCache = packs;
    localStorage.setItem("custom_datapacks_v5", JSON.stringify(packs));
    await dbPut("data_packs", packs);

    resetDpForm();
    renderDataPacks();
  }

  function editVipDataPack(id) {
    const d = getDataPacks().find(x => x.id === id);
    if (!d) return;
    switchVipCreatorMode("DATAPACK");
    document.getElementById("editDpId").value = d.id;
    document.getElementById("dpPriceInput").value = d.price;
    document.getElementById("dpValidityInput").value = d.days;
    document.getElementById("dpTotalGbInput").value = d.totalGb;
    document.getElementById("dpPerDayGbInput").value = d.perDayGb;
    document.getElementById("saveDpBtn").innerText = "Data Pack Update & Live Sync Karein";
    document.getElementById("cancelDpEditBtn").style.display = "block";
  }

  async function deleteVipDataPack(id) {
    const packs = getDataPacks().filter(x => x.id !== id);
    liveDataPacksCache = packs;
    localStorage.setItem("custom_datapacks_v5", JSON.stringify(packs));
    await dbPut("data_packs", packs);

    if (selectedPlan && selectedPlan.id === id) selectedPlan = null;
    if (document.getElementById("editDpId").value === id) resetDpForm();
    renderDataPacks();
  }

  function resetDpForm() {
    document.getElementById("editDpId").value = "";
    document.getElementById("dpPriceInput").value = "";
    document.getElementById("dpValidityInput").value = "";
    document.getElementById("dpTotalGbInput").value = "";
    document.getElementById("dpPerDayGbInput").value = "";
    document.getElementById("saveDpBtn").innerText = "Data Pack Create & Live Sync Karein";
    document.getElementById("cancelDpEditBtn").style.display = "none";
  }

  function createSessionRef() {
    const rnd = Math.floor(10000 + Math.random() * 90000);
    const t = Date.now().toString().slice(-4);
    return `RECH${t}${rnd}`;
  }

  function openSelectedPlanDetails(plan) {
    const isDataPack = plan.kind === "DATAPACK";
    const is5g = plan.networkType === "5G";

    document.getElementById("dsTopPhone").innerText = `${currentUserPhone || "-"} (${currentUserOwnerName})`;
    document.getElementById("dsPrice").innerHTML = formatRupeeHtml(plan.price);

    const badgeEl = document.getElementById("dsBadge");
    badgeEl.innerText = (plan.tag || benefitText(plan.benefit)).toUpperCase();
    badgeEl.className = isDataPack ? "ds-badge is-dp" : "ds-badge";

    const netBadge = document.getElementById("dsNetworkBadge");
    if (isDataPack) {
      netBadge.innerText = "DATA PACK";
      netBadge.className = "ds-true-4g";
    } else if (is5g) {
      netBadge.innerText = "TRUE 5G";
      netBadge.className = "ds-true-5g";
    } else {
      netBadge.innerText = "4G HIGH SPEED";
      netBadge.className = "ds-true-4g";
    }

    const totalDataDisplay = is5g ? "Unlimited" : `${plan.totalGb || 0} GB`;
    const highSpeedDisplay = is5g ? "Unlimited 5G" : `${plan.perDayGb || 0} GB/Day`;
    const benefitDisplay = isDataPack ? "Add-on Data (Active Plan)" : benefitText(plan.benefit);

    document.getElementById("dsGridContainer").innerHTML = `
      <div class="ds-cell lbl">Pack validity</div>
      <div class="ds-cell val">${plan.days} Days</div>
      <div class="ds-cell lbl">Total data</div>
      <div class="ds-cell val">${totalDataDisplay}</div>
      <div class="ds-cell lbl">Data at high speed*</div>
      <div class="ds-cell val">${highSpeedDisplay}</div>
      <div class="ds-cell lbl">Benefits</div>
      <div class="ds-cell val">${benefitDisplay}</div>
      <div class="ds-cell lbl">Receiver / UPI</div>
      <div class="ds-cell val">Sumaiyya Khatoon (${UPI_ID})</div>
    `;

    const payBtn = document.getElementById("dsPayBtn");
    const warnBox = document.getElementById("noActivePlanDataPackWarning");
    payBtn.innerHTML = `Pay ${formatRupeeHtml(plan.price)}`;

    if (isDataPack && !hasActiveBasePlanForDataPack()) {
      warnBox.style.display = "block";
      payBtn.disabled = true;
    } else {
      warnBox.style.display = "none";
      payBtn.disabled = false;
    }

    document.getElementById("plansListSection").style.display = "none";
    document.getElementById("planDetailsSheet").classList.add("active");
    document.getElementById("payMethodsBox").classList.remove("active");
  }

  function onBuyPlanClick(planId, kind = "PLAN") {
    const sourceList = kind === "DATAPACK" ? getDataPacks() : getPlans();
    const plan = sourceList.find(p => p.id === planId);
    if (!plan) return;
    selectedPlan = { ...plan, kind };
    activeSessionId = createSessionRef();

    document.getElementById("paymentResultCard").classList.remove("active");
    if (!(kind === "DATAPACK" && !hasActiveBasePlanForDataPack())) {
      savePending4HrOrder(activeSessionId, selectedPlan);
    }
    openSelectedPlanDetails(selectedPlan);
  }

  function backToPlansList() {
    document.getElementById("planDetailsSheet").classList.remove("active");
    document.getElementById("payMethodsBox").classList.remove("active");
    document.getElementById("plansListSection").style.display = "block";
  }

  function openPayMethodsAfterPayClick() {
    if (!selectedPlan || !activeSessionId) return;
    if (selectedPlan.kind === "DATAPACK" && !hasActiveBasePlanForDataPack()) {
      alert("Aapke paas abhi koi active plan nahi hai. Data Pack lene ke liye pehle active plan hona zaruri hai.");
      return;
    }
    document.getElementById("appNotInstalledAlert").style.display = "none";
    document.getElementById("payMethodsBox").classList.add("active");
    document.getElementById("payMethodsBox").scrollIntoView({ behavior: "smooth", block: "nearest" });
  }

  function buildUpiQuery(refId) {
    const amt = Number(selectedPlan.price).toFixed(2);
    const note = `Recharge ${currentUserPhone} ${refId}`;
    return `pa=${encodeURIComponent(UPI_ID)}&pn=${encodeURIComponent(PAYEE_NAME)}&am=${amt}&mam=${amt}&tr=${encodeURIComponent(refId)}&tn=${encodeURIComponent(note)}&cu=INR`;
  }

  function getSpecificUpiUrl(appKey, refId) {
    const q = buildUpiQuery(refId);
    if (appKey === "phonepe") return `phonepe://pay?${q}`;
    if (appKey === "paytm") return `paytmmp://pay?${q}`;
    if (appKey === "navi") return `navi://upi/pay?${q}`;
    if (appKey === "gpay") return `tez://upi/pay?${q}`;
    return `upi://pay?${q}`;
  }

  function openUpiAppDirect(appKey) {
    if (!selectedPlan || !activeSessionId) return;
    if (selectedPlan.kind === "DATAPACK" && !hasActiveBasePlanForDataPack()) return;

    activePaymentChannel = "DIRECT_APP";
    savePending4HrOrder(activeSessionId, selectedPlan);

    const alertBox = document.getElementById("appNotInstalledAlert");
    alertBox.style.display = "none";

    const isMobile = /Android|iPhone|iPad|iPod/i.test(navigator.userAgent);
    if (!isMobile) {
      alertBox.style.display = "block";
      return;
    }

    let leftPage = false;
    const onVis = () => { if (document.hidden) leftPage = true; };
    document.addEventListener("visibilitychange", onVis);

    window.location.href = getSpecificUpiUrl(appKey, activeSessionId);

    setTimeout(() => {
      document.removeEventListener("visibilitychange", onVis);
      if (!leftPage && !document.hidden) {
        alertBox.style.display = "block";
      }
    }, 1700);
  }

  function renderSharpScannableQr(upiIntentString) {
    const host = document.getElementById("realQrCodeContainer");
    host.innerHTML = "";

    const tempHolder = document.createElement("div");
    tempHolder.style.display = "none";
    document.body.appendChild(tempHolder);

    new QRCode(tempHolder, {
      text: upiIntentString,
      width: 316,
      height: 316,
      colorDark: "#000000",
      colorLight: "#ffffff",
      correctLevel: QRCode.CorrectLevel.H
    });

    const generatedCanvas = tempHolder.querySelector("canvas");
    const generatedImg = tempHolder.querySelector("img");

    const hiDpiCanvas = document.createElement("canvas");
    hiDpiCanvas.width = 720;
    hiDpiCanvas.height = 720;
    const ctx = hiDpiCanvas.getContext("2d");
    ctx.imageSmoothingEnabled = false;
    ctx.fillStyle = "#ffffff";
    ctx.fillRect(0, 0, 720, 720);

    if (generatedCanvas) {
      ctx.drawImage(generatedCanvas, 0, 0, 720, 720);
      host.appendChild(hiDpiCanvas);
      document.body.removeChild(tempHolder);
      return;
    }

    if (generatedImg) {
      const imgEl = document.createElement("img");
      imgEl.src = generatedImg.src;
      imgEl.alt = "QR Code";
      imgEl.style.width = "316px";
      imgEl.style.height = "316px";
      imgEl.style.imageRendering = "pixelated";
      host.appendChild(imgEl);
    }

    document.body.removeChild(tempHolder);
  }

  function openFullScreenQr() {
    if (!selectedPlan || !activeSessionId) return;
    if (selectedPlan.kind === "DATAPACK" && !hasActiveBasePlanForDataPack()) return;

    activePaymentChannel = "QR";
    selectedProofFile = null;
    savePending4HrOrder(activeSessionId, selectedPlan);
    const intent = `upi://pay?${buildUpiQuery(activeSessionId)}`;
    document.getElementById("fqrAmount").innerHTML = formatRupeeHtml(selectedPlan.price);
    document.getElementById("fqrCardAmt").innerHTML = formatRupeeHtml(selectedPlan.price);
    document.getElementById("fqrPayingFor").innerText = currentUserPhone;
    document.getElementById("fqrOrder").innerText = "4-Hr Valid";
    renderSharpScannableQr(intent);
    document.getElementById("qrScreenshotBox").classList.remove("active");
    document.getElementById("ssReport").style.display = "none";
    document.getElementById("ssPreview").style.display = "none";
    document.getElementById("verifySsBtn").disabled = true;
    document.getElementById("fullQrModal").classList.add("active");
  }

  function closeFullScreenQr() {
    document.getElementById("fullQrModal").classList.remove("active");
  }

  function shareFullQr() {
    const shareText = pendingSimPurchase
      ? `Pay ₹${SIM_REGISTRATION_PRICE} to Sumaiyya Khatoon (${UPI_ID}) for New SIM ${pendingSimPurchase.phone}`
      : `Pay ₹${selectedPlan.price} to Sumaiyya Khatoon (${UPI_ID}) for ${currentUserPhone}`;
    if (navigator.share) navigator.share({ title: "UPI Payment QR", text: shareText });
    else alert(shareText);
  }

  function revealScreenshotInsideQr() {
    const box = document.getElementById("qrScreenshotBox");
    if (pendingSimPurchase) {
      document.getElementById("qrSsPhoneLabel").innerText = `${pendingSimPurchase.phone} (New SIM)`;
      document.getElementById("qrSsOrderLabel").innerText = pendingSimPurchase.sessionId;
    } else {
      document.getElementById("qrSsPhoneLabel").innerText = currentUserPhone;
      document.getElementById("qrSsOrderLabel").innerText = activeSessionId;
    }
    box.classList.add("active");
    box.scrollIntoView({ behavior: "smooth", block: "start" });
  }

  function triggerCameraCapture() {
    document.getElementById("ssCameraInput").click();
  }

  function triggerGalleryPick() {
    document.getElementById("ssInput").click();
  }

  function onScreenshotChange(e) {
    const file = e.target.files[0];
    if (!file) return;
    selectedProofFile = file;
    const prev = document.getElementById("ssPreview");
    prev.src = URL.createObjectURL(file);
    prev.style.display = "block";
    document.getElementById("verifySsBtn").disabled = false;
    document.getElementById("ssReport").style.display = "none";
  }

  function getFileFingerprint(file) {
    return new Promise((resolve) => {
      const reader = new FileReader();
      reader.onload = async (ev) => {
        const hashBuf = await crypto.subtle.digest("SHA-256", ev.target.result);
        const hashHex = Array.from(new Uint8Array(hashBuf)).map(b => b.toString(16).padStart(2, "0")).join("");
        resolve(hashHex);
      };
      reader.readAsArrayBuffer(file);
    });
  }

  function extractRealCameraExifAndAiSignals(file) {
    return new Promise((resolve) => {
      const reader = new FileReader();
      reader.onload = (ev) => {
        const buf = new Uint8Array(ev.target.result);
        const headerStr = new TextDecoder("latin1").decode(buf.slice(0, Math.min(buf.length, 262144)));
        const lowerHdr = headerStr.toLowerCase();

        const hasEditingSoftwareTag = /(photoshop|picsart|snapseed|canva|pixellab|gimp|lightroom|photopea|inshot|meitu|adobe|remini|erase|magic eraser|cleanup)/i.test(lowerHdr);
        const hasAiGeneratorMetadata = /(midjourney|dall-e|dalle|stable diffusion|comfyui|automatic1111|firefly|imagen|gemini|chatgpt|openai|leonardo\.ai|c2pa|jumb|trainedalgorithmicmedia|compositewithTrainedAlgorithmicMedia|ai-generated|generated by ai)/i.test(lowerHdr);
        const hasDeviceOrCameraMarker = /(exif|jfjf|jfif|camera|samsung|redmi|xiaomi|realme|vivo|oppo|oneplus|apple|iphone|motorola|pixel|poco|iqoo|infinix|tecno|android|screenshot)/i.test(lowerHdr);

        resolve({
          hasEditingSoftwareTag,
          hasAiGeneratorMetadata,
          hasDeviceOrCameraMarker
        });
      };
      reader.readAsArrayBuffer(file);
    });
  }

  function analyzeImageForTamperingAndAi(imgEl) {
    return new Promise((resolve) => {
      const canvas = document.createElement("canvas");
      const maxW = 680;
      const scale = Math.min(1, maxW / imgEl.naturalWidth);
      const w = Math.max(120, Math.floor(imgEl.naturalWidth * scale));
      const h = Math.max(120, Math.floor(imgEl.naturalHeight * scale));
      canvas.width = w;
      canvas.height = h;
      const ctx = canvas.getContext("2d");
      ctx.drawImage(imgEl, 0, 0, w, h);

      const data = ctx.getImageData(0, 0, w, h).data;

      const idx = (x, y) => (y * w + x) * 4;
      let brightPixels = 0;
      let totalSampled = 0;
      let pureFlatBrushBlocks = 0;
      let highContrastBlocks = 0;
      let colorEntropyBins = new Set();

      const yStart = Math.floor(h * 0.08);
      const yEnd = Math.floor(h * 0.90);
      const block = 14;

      for (let by = yStart; by < yEnd - block; by += block) {
        for (let bx = 10; bx < w - 10 - block; bx += block) {
          let sumLum = 0, sumSq = 0, count = 0;
          let minLum = 255, maxLum = 0;
          let nearWhitePure = 0;
          let greenDom = 0, blueDom = 0;

          for (let dy = 0; dy < block; dy += 2) {
            for (let dx = 0; dx < block; dx += 2) {
              const p = idx(bx + dx, by + dy);
              const r = data[p], g = data[p + 1], b = data[p + 2];
              const lum = 0.299 * r + 0.587 * g + 0.114 * b;
              sumLum += lum;
              sumSq += lum * lum;
              if (lum < minLum) minLum = lum;
              if (lum > maxLum) maxLum = lum;
              if (r > 246 && g > 246 && b > 246) nearWhitePure++;
              if (g > r + 18 && g > b + 15) greenDom++;
              if (b > r + 18 && b > g + 10) blueDom++;
              colorEntropyBins.add(`${r >> 5}_${g >> 5}_${b >> 5}`);
              count++;
            }
          }

          const mean = sumLum / count;
          const variance = (sumSq / count) - (mean * mean);
          const std = Math.sqrt(Math.max(0, variance));
          const range = maxLum - minLum;

          if (mean > 175) brightPixels++;
          totalSampled++;

          if (nearWhitePure >= count * 0.85 && range < 4 && std < 1.2) {
            let surroundingHasContrast = false;
            const pLeft = idx(Math.max(0, bx - 4), by + 4);
            const pRight = idx(Math.min(w - 1, bx + block + 4), by + 4);
            const lL = 0.299 * data[pLeft] + 0.587 * data[pLeft + 1] + 0.114 * data[pLeft + 2];
            const lR = 0.299 * data[pRight] + 0.587 * data[pRight + 1] + 0.114 * data[pRight + 2];
            if (Math.abs(mean - lL) > 22 || Math.abs(mean - lR) > 22) {
              surroundingHasContrast = true;
            }
            if (surroundingHasContrast && mean < 252) {
              pureFlatBrushBlocks++;
            }
          }

          if (range > 75 && std > 24) {
            highContrastBlocks++;
          }
        }
      }

      const isOverPaintedBrush = pureFlatBrushBlocks > 9;
      const isUiPlausible = brightPixels >= totalSampled * 0.06 || highContrastBlocks >= 10;
      const isSuspiciousLowEntropyAi = colorEntropyBins.size < 22 && highContrastBlocks > 8;

      resolve({
        ok: !isOverPaintedBrush && !isSuspiciousLowEntropyAi && isUiPlausible,
        isOverPaintedBrush,
        isSuspiciousLowEntropyAi,
        isUiPlausible,
        pureFlatBrushBlocks,
        uniqueColors: colorEntropyBins.size
      });
    });
  }

  function loadImageElementFromFile(file) {
    return new Promise((resolve, reject) => {
      const img = new Image();
      const url = URL.createObjectURL(file);
      img.onload = () => { URL.revokeObjectURL(url); resolve(img); };
      img.onerror = (err) => { URL.revokeObjectURL(url); reject(err); };
      img.src = url;
    });
  }

  function showPaymentResultCard(isSuccess, resultRecord) {
    lastResultWasSuccess = isSuccess;
    pendingConfirmationPayload = resultRecord;

    const card = document.getElementById("paymentResultCard");
    const preview = document.getElementById("resMessagePreview");
    const confirmBtn = document.getElementById("resConfirmBtn");

    card.classList.remove("result-card-success", "result-card-failed");
    card.classList.add(isSuccess ? "result-card-success" : "result-card-failed", "active");

    preview.innerHTML = buildExactImageTemplateHtml(resultRecord, false);

    confirmBtn.innerText = "Confirm";
    confirmBtn.className = isSuccess ? "result-btn-confirm" : "result-btn-confirm is-failed";

    card.scrollIntoView({ behavior: "smooth", block: "center" });
  }

  async function onConfirmResultAction() {
    if (!pendingConfirmationPayload) return;

    const record = pendingConfirmationPayload;
    pushUserMessage(record);
    await dispatchMessageToSmsApp(record);

    document.getElementById("paymentResultCard").classList.remove("active");
    pendingConfirmationPayload = null;

    if (lastResultWasSuccess) {
      switchMainTab("myplan");
    } else {
      switchMainTab("recharge");
      if (selectedPlan && activeSessionId) {
        openFullScreenQr();
      }
    }
  }

  function failPaymentWithMessage(reportEl, reasons, planRef) {
    if (pendingSimPurchase) {
      reportEl.innerHTML = `<div class="fail">❌ Payment Verification Failed!</div>` +
        reasons.map(r => `<div class="fail">• ${r}</div>`).join("");
      return;
    }

    const failedRecord = {
      type: "FAILED",
      kind: planRef.kind || "PLAN",
      phone: currentUserPhone,
      price: planRef.price,
      days: planRef.days,
      benefit: planRef.benefit,
      networkType: planRef.networkType || "4G",
      totalGb: planRef.totalGb || 0,
      perDayGb: planRef.perDayGb || 0,
      utr: "FAIL" + String(Date.now()).slice(-8),
      rechargedAt: Date.now()
    };

    reportEl.innerHTML = `<div class="fail">❌ Payment Verification Failed!</div>` +
      reasons.map(r => `<div class="fail">• ${r}</div>`).join("");

    setTimeout(() => {
      closeFullScreenQr();
      showPaymentResultCard(false, failedRecord);
    }, 900);
  }

  async function verifyScreenshotAndUnlock() {
    if (!selectedProofFile) return;

    const isSimPurchaseMode = Boolean(pendingSimPurchase);
    const targetPlan = isSimPurchaseMode
      ? { id: "sim_reg_5", kind: "SIM_REG", price: SIM_REGISTRATION_PRICE, days: 1, benefit: "BOTH", networkType: "4G", totalGb: 1, perDayGb: 1 }
      : selectedPlan;

    if (!targetPlan) return;

    const report = document.getElementById("ssReport");
    report.style.display = "block";
    report.innerHTML = `<div>🔍 Deep Forensics Scan + AI Check + Global Anti-Duplicate Verification chal raha hai...</div>`;

    const meta = await extractRealCameraExifAndAiSignals(selectedProofFile);
    if (meta.hasAiGeneratorMetadata) {
      return failPaymentWithMessage(report, ["AI Generated / AI Edited image detect hui hai! Real payment photo ya screenshot upload karein."], targetPlan);
    }
    if (meta.hasEditingSoftwareTag) {
      return failPaymentWithMessage(report, ["Photo/Screenshot editing app (Photoshop/PicsArt/Snapseed/Canva/Lightroom) se edit ki gayi hai!"], targetPlan);
    }

    const imgEl = await loadImageElementFromFile(selectedProofFile);
    const tamperRes = await analyzeImageForTamperingAndAi(imgEl);
    if (!tamperRes.ok) {
      const reasons = [];
      if (tamperRes.isOverPaintedBrush) reasons.push("Image par whitener/brush/erase mark detect hua hai.");
      if (tamperRes.isSuspiciousLowEntropyAi) reasons.push("Yeh image synthetic / AI generated lag rahi hai.");
      if (!tamperRes.isUiPlausible) reasons.push("Saaf payment success screen photo ya screenshot upload karein.");
      return failPaymentWithMessage(report, reasons, targetPlan);
    }

    const fileHash = await getFileFingerprint(selectedProofFile);

    const ocrRes = await Tesseract.recognize(selectedProofFile, "eng");
    const rawText = ocrRes.data.text || "";
    const low = rawText.toLowerCase();
    const digitsOnly = rawText.replace(/\D/g, "");

    const amountRegex = new RegExp(`(?:₹|rs\\.?|inr|\\s|^)${targetPlan.price}(?:\\.00|\\.0)?(?:\\s|$|[^0-9])`, "i");
    const hasExactPrice = amountRegex.test(rawText);

    const hasSuccessWord = /(success|successful|completed|paid|done|payment received|credited|debited|sent)/i.test(low);
    const hasReceiverUpiOrPhone =
      low.includes("7355055313") ||
      low.includes("sumaiyya") ||
      low.includes("khatoon") ||
      digitsOnly.includes(MERCHANT_PHONE);

    const utrMatches = rawText.match(/\b\d{12}\b/g) || [];
    const utrNumber = utrMatches[0] || ("TX" + fileHash.slice(0, 10).toUpperCase());

    const failReasons = [];
    if (!hasExactPrice) failReasons.push(`Payment amount ₹${targetPlan.price} proof me match nahi hua.`);
    if (!hasSuccessWord) failReasons.push("Payment Successful / Completed status confirm nahi hua.");
    if (!hasReceiverUpiOrPhone) failReasons.push(`Receiver Sumaiyya Khatoon (${UPI_ID} / ${MERCHANT_PHONE}) match nahi hua.`);

    if (failReasons.length > 0) {
      return failPaymentWithMessage(report, failReasons, targetPlan);
    }

    const globalCheck = await checkAndReserveGlobalScreenshot(fileHash, utrNumber, isSimPurchaseMode ? pendingSimPurchase.phone : currentUserPhone);
    if (!globalCheck.ok) {
      return failPaymentWithMessage(report, [globalCheck.reason], targetPlan);
    }

    await commitGlobalScreenshotLock(
      globalCheck.safeHashKey,
      utrNumber,
      isSimPurchaseMode ? pendingSimPurchase.phone : currentUserPhone,
      targetPlan.price
    );

    if (isSimPurchaseMode) {
      const simInfo = pendingSimPurchase;
      const newRecord = {
        phone: simInfo.phone,
        ownerName: simInfo.ownerName,
        state: simInfo.state,
        active: true,
        welcomeClaimed: false,
        registeredAt: Date.now(),
        utr: utrNumber
      };

      const regMap = getLocalRegisteredNumbers();
      regMap[simInfo.phone] = newRecord;
      registeredNumbersCache[simInfo.phone] = newRecord;
      saveLocalRegisteredNumbers(regMap);
      await dbPut(`registered_numbers/${simInfo.phone}`, newRecord);

      closeFullScreenQr();
      document.getElementById("simPayMethodsBox").classList.remove("active");
      document.getElementById("simSuccessSummary").innerHTML = `
        <b>Owner:</b> ${escapeHtmlText(simInfo.ownerName)}<br/>
        <b>Number:</b> ${simInfo.phone}<br/>
        <b>State:</b> ${escapeHtmlText(simInfo.state)}<br/>
        <b>Welcome Gift:</b> Login karte hi <b>₹1 Recharge</b> (1 Day • 1 GB • Calendar + Weather) FREE milega!
      `;
      document.getElementById("simSuccessBox").style.display = "block";
      return;
    }

    localStorage.removeItem(getPending4HrKey());
    renderPending4HrBanner(null);

    const now = Date.now();
    const cur = getUserAccountData();
    const isDataPack = targetPlan.kind === "DATAPACK";

    if (isDataPack) {
      const dpDaysMs = targetPlan.days * 24 * 60 * 60 * 1000;
      const dpTotalMb = Math.round((targetPlan.totalGb || 1) * MB_PER_GB);
      const dpDailyMb = Math.min(dpTotalMb, Math.round((targetPlan.perDayGb || 1) * MB_PER_GB));
      const dpExpiresAt = now + dpDaysMs;

      if (cur.activeDataPack && cur.activeDataPack.expiresAt > now) {
        cur.activeDataPack.totalRemainingMb += dpTotalMb;
        cur.activeDataPack.todayRemainingMb += dpDailyMb;
        cur.activeDataPack.expiresAt = Math.max(cur.activeDataPack.expiresAt, dpExpiresAt);
      } else {
        cur.activeDataPack = {
          id: targetPlan.id,
          price: targetPlan.price,
          days: targetPlan.days,
          totalGb: targetPlan.totalGb,
          perDayGb: targetPlan.perDayGb,
          totalRemainingMb: dpTotalMb,
          todayRemainingMb: dpDailyMb,
          lastResetDate: getTodayDateKey(),
          expiresAt: dpExpiresAt
        };
      }
      cur.lastMbTickAt = now;
      saveUserAccountData(cur);

      const dpRecord = {
        type: "SUCCESS",
        kind: "DATAPACK",
        id: targetPlan.id,
        phone: currentUserPhone,
        price: targetPlan.price,
        days: targetPlan.days,
        benefit: "DATA_ADDON",
        networkType: "4G",
        totalGb: targetPlan.totalGb,
        perDayGb: targetPlan.perDayGb,
        utr: utrNumber,
        rechargedAt: now,
        expiresAt: dpExpiresAt
      };

      closeFullScreenQr();
      refreshModuleLocks();
      renderMyPlanTab();
      showPaymentResultCard(true, dpRecord);
      return;
    }

    const currentMaxUntil = Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0);
    const hasActiveCurrentPlan = currentMaxUntil > now;

    if (hasActiveCurrentPlan) {
      cur.upcomingPlan = {
        id: targetPlan.id,
        price: targetPlan.price,
        days: targetPlan.days,
        benefit: targetPlan.benefit,
        networkType: targetPlan.networkType || "4G",
        totalGb: targetPlan.totalGb || 0,
        perDayGb: targetPlan.perDayGb || 0,
        utr: utrNumber,
        queuedAt: now
      };
      saveUserAccountData(cur);

      const queuedRecord = {
        type: "SUCCESS",
        kind: "PLAN",
        id: targetPlan.id,
        phone: currentUserPhone,
        price: targetPlan.price,
        days: targetPlan.days,
        benefit: targetPlan.benefit,
        networkType: targetPlan.networkType || "4G",
        totalGb: targetPlan.totalGb || 0,
        perDayGb: targetPlan.perDayGb || 0,
        utr: utrNumber,
        rechargedAt: now,
        expiresAt: currentMaxUntil + targetPlan.days * 24 * 60 * 60 * 1000
      };

      closeFullScreenQr();
      refreshModuleLocks();
      renderMyPlanTab();
      showPaymentResultCard(true, queuedRecord);
    } else {
      const expiresAt = now + targetPlan.days * 24 * 60 * 60 * 1000;
      applyBenefitExpiry(cur, targetPlan.benefit, expiresAt);

      const netType = targetPlan.networkType || "4G";
      const totalMb = netType === "4G" ? Math.round((targetPlan.totalGb || 0) * MB_PER_GB) : 0;
      const dailyMb = netType === "4G" ? Math.min(totalMb, Math.round((targetPlan.perDayGb || 0) * MB_PER_GB)) : 0;

      cur.basePlanData = {
        networkType: netType,
        totalGb: targetPlan.totalGb || 0,
        perDayGb: targetPlan.perDayGb || 0,
        totalRemainingMb: totalMb,
        todayRemainingMb: dailyMb,
        lastResetDate: getTodayDateKey()
      };
      cur.lastMbTickAt = now;

      const activatedRecord = {
        type: "SUCCESS",
        kind: "PLAN",
        id: targetPlan.id,
        phone: currentUserPhone,
        price: targetPlan.price,
        days: targetPlan.days,
        benefit: targetPlan.benefit,
        networkType: netType,
        totalGb: targetPlan.totalGb || 0,
        perDayGb: targetPlan.perDayGb || 0,
        utr: utrNumber,
        rechargedAt: now,
        expiresAt
      };
      cur.lastPlan = activatedRecord;
      cur.activePlanRecord = activatedRecord;
      cur.expiredNoticePlan = null;
      saveUserAccountData(cur);

      closeFullScreenQr();
      refreshModuleLocks();
      renderMyPlanTab();
      showPaymentResultCard(true, activatedRecord);
    }
  }
</script>
</body>
</html>



















