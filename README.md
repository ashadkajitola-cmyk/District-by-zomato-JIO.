<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Multi-Operator Prepaid, Calendar, Weather & Games App</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;600;700;800;900&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Inter', 'Segoe UI', sans-serif; }
    body { background: #0f172a; color: #f8fafc; min-height: 100vh; display: flex; justify-content: center; align-items: flex-start; padding: 14px; }
    .app-container { width: 100%; max-width: 440px; background: #1e293b; border-radius: 20px; padding: 16px; box-shadow: 0 20px 40px rgba(0,0,0,0.5); border: 1px solid #334155; }

    .rs-wrap { display: inline-flex; align-items: baseline; font-family: 'Inter', sans-serif; font-weight: 900; letter-spacing: -0.04em; }
    .rs-sym { font-weight: 900; margin-right: 1px; font-style: normal; }

    /* Login & SIM Purchase Portal */
    .login-card { background: #0f172a; border: 1px solid #334155; border-radius: 16px; padding: 20px; }
    .login-card h2 { font-size: 20px; color: #38bdf8; margin-bottom: 6px; }
    .phone-input, .select-box, .text-input { width: 100%; padding: 11px 12px; border-radius: 10px; border: 1px solid #475569; background: #1e293b; color: #fff; font-size: 14px; font-weight: 600; margin-top: 8px; }
    .login-hint-box { margin-top: 12px; padding: 10px 12px; border-radius: 10px; background: rgba(56,189,248,0.08); border: 1px solid rgba(56,189,248,0.28); font-size: 12px; color: #cbd5e1; line-height: 1.5; }
    .sim-portal-card { display: none; background: #0f172a; border: 1.5px solid #38bdf8; border-radius: 16px; padding: 18px; }
    .sim-portal-card.active { display: block; }
    .sim-badge-pill { display: inline-block; background: rgba(34,197,94,0.16); color: #4ade80; border: 1px solid #22c55e; font-size: 11px; font-weight: 800; padding: 4px 10px; border-radius: 999px; margin-bottom: 8px; }

    /* Top Bar & Tabs */
    .topbar { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding-bottom: 10px; margin-bottom: 10px; border-bottom: 1px solid #334155; }
    .topbar h2 { font-size: 18px; color: #38bdf8; }
    .live-dot { display: inline-block; width: 8px; height: 8px; border-radius: 50%; background: #22c55e; margin-right: 4px; box-shadow: 0 0 8px #22c55e; }
    .user-identity-wrap { display: flex; flex-direction: column; align-items: flex-end; max-width: 210px; }
    .user-pill { font-size: 11px; font-weight: 800; padding: 4px 10px; border-radius: 20px; background: rgba(56,189,248,0.15); color: #38bdf8; border: 1px solid #38bdf8; }
    .vip-pill { background: rgba(250,204,21,0.18); color: #facc15; border-color: #facc15; }
    .user-owner-sub { font-size: 10.5px; font-weight: 700; color: #e2e8f0; margin-top: 3px; text-align: right; word-break: break-all; }
    .user-sms-sub { font-size: 10px; font-weight: 700; color: #7dd3fc; margin-top: 1px; text-align: right; }
    .btn-mini { padding: 6px 10px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #e2e8f0; font-size: 12px; font-weight: 700; cursor: pointer; }

    .nav-tabs { display: grid; grid-template-columns: repeat(6, 1fr); gap: 3px; margin-bottom: 12px; }
    .nav-tab { padding: 8px 1px; border-radius: 9px; border: 1.5px solid #334155; background: #0f172a; color: #cbd5e1; font-size: 9.5px; font-weight: 800; cursor: pointer; text-align: center; white-space: nowrap; }
    .nav-tab.active { background: #0284c7; border-color: #38bdf8; color: #fff; }

    /* Offer Banner */
    .bogo-banner { display: none; background: linear-gradient(90deg, #059669, #10b981); color: #fff; border-radius: 12px; padding: 10px 12px; font-size: 12.5px; font-weight: 800; margin-bottom: 12px; box-shadow: 0 4px 12px rgba(16,185,129,0.3); text-align: center; }
    .bogo-banner.active { display: block; }

    /* Message Box */
    .msg-list { display: grid; gap: 12px; margin-top: 8px; }
    .sms-bubble-card { background: #ffffff; border: 1px solid #e2e8f0; border-radius: 16px; padding: 14px 16px; color: #1e293b; font-size: 13.5px; line-height: 1.55; box-shadow: 0 4px 14px rgba(0,0,0,0.22); }
    .sms-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 6px; padding-bottom: 6px; border-bottom: 1px solid #f1f5f9; }
    .sms-sender { font-weight: 900; color: #1d4ed8; font-size: 12.5px; }
    .sms-time { font-size: 11px; color: #64748b; font-weight: 600; }
    .sms-body { color: #0f172a; font-weight: 500; }
    .sms-meta { margin-top: 8px; display: flex; flex-wrap: wrap; gap: 6px; }
    .sms-chip { background: #eff6ff; color: #1e40af; border: 1px solid #bfdbfe; border-radius: 999px; padding: 2px 8px; font-size: 11px; font-weight: 700; }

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
    .forecast-list { margin-top: 12px; display: grid; gap: 8px; }
    .forecast-item { display: flex; justify-content: space-between; align-items: center; background: #1e293b; border: 1px solid #334155; border-radius: 10px; padding: 10px 12px; font-size: 13px; }
    .temp-badge { font-weight: 800; color: #38bdf8; }

    /* Games */
    .game-selector-bar { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 12px; background: #1e293b; padding: 4px; border-radius: 12px; border: 1px solid #334155; }
    .game-sel-btn { padding: 9px 6px; border: none; border-radius: 9px; background: transparent; color: #94a3b8; font-size: 12px; font-weight: 800; cursor: pointer; }
    .game-sel-btn.active { background: #0284c7; color: #ffffff; }
    .arrow-game-hud { display: flex; justify-content: space-between; align-items: center; gap: 6px; background: #1e293b; border: 1px solid #334155; border-radius: 12px; padding: 10px 12px; margin-bottom: 10px; }
    .ag-stat { font-size: 12px; font-weight: 800; color: #e2e8f0; }
    .ag-stat span { color: #38bdf8; font-size: 14px; font-weight: 900; }
    .ag-diff-badge { font-size: 10.5px; font-weight: 800; padding: 3px 8px; border-radius: 999px; background: rgba(250,204,21,0.16); color: #facc15; border: 1px solid rgba(250,204,21,0.4); }
    .arrow-canvas-wrap { position: relative; background: #ffffff; border-radius: 14px; padding: 8px; border: 2px solid #cbd5e1; display: flex; justify-content: center; align-items: center; overflow: hidden; }
    #arrowPuzzleCanvas { width: 100%; max-width: 368px; aspect-ratio: 1 / 1; display: block; touch-action: manipulation; cursor: pointer; }
    .ag-win-overlay { display: none; position: absolute; inset: 0; background: rgba(15,23,42,0.92); flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 16px; border-radius: 12px; z-index: 4; }
    .ag-win-overlay.active { display: flex; }
    .ag-controls { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }

    .blox-canvas-wrap { position: relative; background: linear-gradient(180deg, #9a2408 0%, #c2410c 45%, #3b0d06 100%); border-radius: 14px; padding: 4px; border: 2px solid #ea580c; overflow: hidden; }
    #bloxorzCanvas { width: 100%; aspect-ratio: 4 / 3; display: block; touch-action: none; cursor: pointer; border-radius: 10px; }
    .blox-dpad { display: grid; grid-template-columns: repeat(3, 1fr); gap: 7px; max-width: 240px; margin: 12px auto 4px; }
    .blox-btn { padding: 13px 0; border-radius: 12px; border: 1.5px solid #475569; background: #1e293b; color: #f8fafc; font-size: 16px; font-weight: 900; cursor: pointer; user-select: none; }
    .blox-btn:active { background: #0284c7; border-color: #38bdf8; }

    /* Sub-tabs */
    .recharge-subtabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 12px; background: #1e293b; padding: 4px; border-radius: 12px; border: 1px solid #334155; }
    .r-subtab { padding: 9px 6px; border: none; border-radius: 9px; background: transparent; color: #94a3b8; font-size: 12.5px; font-weight: 800; cursor: pointer; }
    .r-subtab.active { background: #1d4ed8; color: #ffffff; }

    /* Plans List */
    .plans-stack { display: grid; gap: 14px; }
    .plan-card-row { background: #ffffff; color: #0f172a; border-radius: 18px; padding: 14px 16px 16px; border: 1px solid #e2e8f0; box-shadow: 0 6px 18px rgba(0,0,0,0.18); }
    .plan-top-strip { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 10px; }
    .plan-tag-pill { display: inline-block; background: #f97316; color: #ffffff; font-size: 10px; font-weight: 900; padding: 4px 10px; border-radius: 6px; text-transform: uppercase; }
    .plan-tag-datapack { background: #0284c7; color: #ffffff; }
    .plan-net-badge { font-size: 11px; font-weight: 900; color: #e11d48; text-transform: uppercase; font-style: italic; }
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
    .ds-back-arrow { background: transparent; border: none; font-size: 22px; font-weight: 800; color: #0f172a; cursor: pointer; }
    .ds-nav-title { font-size: 16px; font-weight: 800; color: #0f172a; }
    .ds-nav-phone { font-size: 13.5px; font-weight: 600; color: #475569; }
    .ds-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
    .ds-price { font-size: 38px; font-weight: 900; color: #0f172a; line-height: 1; }
    .ds-change-link { background: transparent; border: none; font-size: 14px; font-weight: 800; color: #1d4ed8; cursor: pointer; }
    .ds-badge { display: inline-block; background: #f97316; color: #ffffff; font-size: 11px; font-weight: 900; padding: 5px 10px; border-radius: 6px; margin-bottom: 16px; text-transform: uppercase; }
    .ds-title-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 10px; }
    .ds-section-heading { font-size: 16px; font-weight: 800; color: #0f172a; }
    .ds-true-5g { font-size: 12px; font-weight: 900; color: #e11d48; font-style: italic; }
    .ds-grid { display: grid; grid-template-columns: 1fr 1fr; border: 1px solid #e2e8f0; border-radius: 14px; overflow: hidden; background: #f8fafc; margin-bottom: 16px; }
    .ds-cell { padding: 13px 14px; border-bottom: 1px solid #e2e8f0; font-size: 13px; display: flex; align-items: center; }
    .ds-cell.lbl { color: #475569; font-weight: 600; border-right: 1.5px solid #cbd5e1; }
    .ds-cell.val { color: #0f172a; font-weight: 800; background: #ffffff; word-break: break-word; }
    .no-plan-warning { display: none; background: #fee2e2; border: 1px solid #ef4444; color: #991b1b; border-radius: 12px; padding: 10px 12px; font-size: 12.5px; font-weight: 800; margin-bottom: 12px; text-align: center; }
    .pay-cta-btn { width: 100%; padding: 14px; border: none; border-radius: 999px; background: #1d4ed8; color: #ffffff; font-size: 17px; font-weight: 800; cursor: pointer; }
    .pay-cta-btn:disabled { background: #94a3b8; cursor: not-allowed; }

    /* Payment Options */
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

    /* My Plan */
    .myplan-card { background: #1d4ed8; color: #ffffff; border-radius: 18px; overflow: hidden; margin-bottom: 12px; box-shadow: 0 10px 24px rgba(29,78,216,0.35); }
    .myplan-top { padding: 16px; }
    .myplan-num-row { display: flex; justify-content: space-between; align-items: flex-start; font-size: 15px; font-weight: 700; margin-bottom: 10px; }
    .myplan-big-days { font-size: 32px; font-weight: 900; line-height: 1.1; }
    .myplan-bottom { background: #ffffff; color: #0f172a; padding: 14px 16px; }
    .upcoming-badge { display: inline-block; margin-left: 6px; background: #dbeafe; color: #1d4ed8; font-size: 11px; font-weight: 800; padding: 2px 7px; border-radius: 999px; }
    .upcoming-plan-card { margin-top: 12px; background: #eff6ff; border: 1.5px solid #93c5fd; border-radius: 14px; padding: 12px 14px; color: #1e3a8a; }
    .upcoming-plan-card-title { font-size: 12px; font-weight: 900; text-transform: uppercase; color: #1d4ed8; margin-bottom: 4px; }
    .data-meter-card { margin-top: 12px; background: #f8fafc; border: 1.5px solid #cbd5e1; border-radius: 14px; padding: 12px; }
    .data-meter-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 6px; }
    .data-meter-title { font-size: 12px; font-weight: 800; color: #475569; text-transform: uppercase; }
    .data-meter-big { font-size: 22px; font-weight: 900; color: #1d4ed8; }

    /* Clean No Active Plan (No red circle line) + Repeat Card */
    .no-plan-card { background: #ffffff; color: #0f172a; border-radius: 18px; padding: 20px 18px; border: 1px solid #e2e8f0; box-shadow: 0 8px 20px rgba(0,0,0,0.22); margin-bottom: 14px; }
    .no-plan-meta { font-size: 13px; font-weight: 700; color: #1e293b; margin-bottom: 10px; display: flex; align-items: center; gap: 7px; }
    .no-plan-5g { display: inline-flex; flex-direction: column; align-items: center; justify-content: center; width: 22px; height: 26px; border-radius: 4px; background: #eff6ff; border: 1.5px solid #1d4ed8; color: #1d4ed8; font-size: 8.5px; font-weight: 900; line-height: 1; }
    .no-plan-5g::before { content: "▲"; font-size: 7px; margin-bottom: 1px; }
    .no-plan-title { font-size: 28px; font-weight: 900; color: #e11d48; letter-spacing: -0.03em; line-height: 1.1; margin-bottom: 6px; }
    .no-plan-sub { font-size: 13.5px; color: #334155; line-height: 1.45; font-weight: 500; }
    .repeat-plan-card { background: #ffffff; color: #0f172a; border-radius: 18px; padding: 16px 18px; border: 1px solid #e2e8f0; box-shadow: 0 8px 20px rgba(0,0,0,0.22); }
    .repeat-plan-heading { font-size: 15.5px; font-weight: 800; color: #0f172a; margin-bottom: 12px; }
    .repeat-plan-row { display: flex; justify-content: space-between; align-items: flex-end; gap: 10px; }
    .repeat-plan-price { font-size: 26px; font-weight: 900; color: #0f172a; line-height: 1.1; display: inline-flex; align-items: center; gap: 6px; }
    .repeat-info-dot { display: inline-flex; align-items: center; justify-content: center; width: 15px; height: 15px; border-radius: 50%; border: 1.5px solid #475569; color: #475569; font-size: 10px; font-weight: 800; }
    .repeat-plan-specs { display: flex; gap: 18px; margin-top: 10px; font-size: 12px; color: #64748b; flex-wrap: wrap; }
    .repeat-plan-specs b { display: block; color: #0f172a; font-size: 13px; font-weight: 800; margin-top: 2px; }
    .repeat-recharge-btn { background: #1d4ed8; color: #ffffff; border: none; border-radius: 999px; padding: 11px 24px; font-size: 14.5px; font-weight: 800; cursor: pointer; white-space: nowrap; }

    /* VIP Boxes */
    .vip-free-box { display: none; background: #1e293b; border: 1px solid #facc15; border-radius: 14px; padding: 12px; margin-bottom: 14px; }
    .vip-active-offer-bar { background: rgba(250,204,21,0.12); border: 1px dashed #facc15; border-radius: 10px; padding: 10px; margin-top: 10px; }
    .vip-admin-tabs { display: grid; grid-template-columns: repeat(4, 1fr); gap: 4px; margin-bottom: 10px; }
    .vip-admin-tab-btn { padding: 7px 3px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #cbd5e1; font-size: 10px; font-weight: 800; cursor: pointer; text-align: center; }
    .vip-admin-tab-btn.active { background: #facc15; color: #0f172a; border-color: #facc15; }
    .active-num-row { background: #0f172a; border: 1px solid #334155; border-radius: 10px; padding: 10px 12px; margin-bottom: 6px; font-size: 14px; font-weight: 800; color: #38bdf8; letter-spacing: 0.03em; }
    .bogo-multi-box { margin-top: 8px; max-height: 170px; overflow-y: auto; background: #0f172a; border: 1px solid #475569; border-radius: 10px; padding: 8px; display: grid; gap: 6px; }
    .bogo-check-row { display: flex; align-items: center; gap: 10px; padding: 7px 8px; border-radius: 8px; background: #1e293b; border: 1px solid #334155; font-size: 13px; font-weight: 800; color: #e2e8f0; cursor: pointer; }
    .bogo-check-row input { width: 17px; height: 17px; cursor: pointer; accent-color: #22c55e; }
    .bogo-select-actions { display: flex; gap: 6px; margin-top: 6px; }
    .op-list-item { background: #0f172a; border: 1px solid #475569; border-radius: 10px; padding: 10px; margin-bottom: 8px; font-size: 12px; display: flex; flex-direction: column; gap: 8px; }
    .op-list-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; }
    .op-actions { display: flex; gap: 6px; flex-wrap: wrap; }
    .free-toggle-row { display: flex; align-items: center; gap: 8px; margin-top: 10px; padding: 10px 12px; border-radius: 10px; background: rgba(34,197,94,0.12); border: 1px solid #22c55e; font-size: 13px; font-weight: 800; color: #bbf7d0; cursor: pointer; }
    .free-toggle-row input { width: 18px; height: 18px; cursor: pointer; }
    .bonus-pill { display: inline-block; margin-top: 4px; background: rgba(56,189,248,0.16); color: #7dd3fc; border: 1px solid rgba(56,189,248,0.35); border-radius: 999px; padding: 2px 8px; font-size: 10.5px; font-weight: 700; }

    .btn { width: 100%; padding: 12px; border: none; border-radius: 12px; font-size: 14px; font-weight: 700; cursor: pointer; margin-top: 8px; }
    .btn-success { background: #16a34a; color: #fff; }
    .btn-success:disabled { background: #334155; color: #64748b; cursor: not-allowed; }
    .btn-danger { background: #dc2626; color: #fff; }
    .btn-cam { background: #0284c7; color: #fff; }

    /* QR Modal */
    .full-qr-modal { display: none; position: fixed; inset: 0; background: #ffffff; color: #0f172a; z-index: 999; overflow-y: auto; padding: 10px 12px 28px; }
    .full-qr-modal.active { display: block; }
    .fqr-inner { max-width: 420px; margin: 0 auto; }
    .fqr-header { display: flex; align-items: center; gap: 10px; margin-bottom: 2px; }
    .fqr-back { background: transparent; border: none; font-size: 24px; font-weight: 700; color: #0f172a; cursor: pointer; padding: 2px 6px; }
    .fqr-title { font-size: 20px; font-weight: 700; color: #0f172a; }
    .fqr-payable { font-size: 17px; font-weight: 600; color: #1e293b; margin-left: 36px; margin-bottom: 10px; }
    .fqr-paying-for { text-align: center; font-size: 15px; font-weight: 600; color: #334155; margin-bottom: 8px; }
    .fqr-card-amt { text-align: center; font-size: 24px; font-weight: 900; color: #0f172a; margin-bottom: 10px; }
    .fqr-box { width: 320px; height: 320px; max-width: 92vw; max-height: 92vw; margin: 0 auto 14px; display: flex; align-items: center; justify-content: center; }
    .fqr-box canvas, .fqr-box img { width: 316px !important; height: 316px !important; display: block; image-rendering: pixelated; }
    .fqr-powered { text-align: center; font-size: 14px; color: #0f172a; font-weight: 700; margin: 12px 0; }
    .qr-ss-panel { display: none; background: #0f172a; color: #f8fafc; border-radius: 14px; padding: 14px; margin-top: 14px; border: 1px solid #334155; }
    .qr-ss-panel.active { display: block; }
    .upload-mode-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 8px; }
    .file-input { width: 100%; padding: 10px; background: #1e293b; border: 1px dashed #38bdf8; border-radius: 10px; color: #e2e8f0; margin: 8px 0; font-size: 12px; }
    .preview-img { width: 100%; max-height: 190px; object-fit: contain; border-radius: 10px; margin-top: 6px; display: none; }
    .checklist { margin-top: 8px; font-size: 12px; line-height: 1.55; background: #1e293b; padding: 10px; border-radius: 10px; }
    .fail { color: #f87171; font-weight: 600; }

    /* Payment Result */
    .result-card-view { display: none; border-radius: 18px; padding: 20px 16px 22px; margin-bottom: 14px; flex-direction: column; gap: 14px; background: #fff; color: #1e293b; }
    .result-card-view.active { display: flex; }
    .result-card-success { border: 1.5px solid #bbf7d0; }
    .result-preview-box { background: #f8fafc; border: 1px solid #e2e8f0; border-radius: 14px; padding: 15px 16px; font-size: 14px; line-height: 1.55; color: #1e293b; }
    .res-title-green { color: #16a34a; font-size: 19px; font-weight: 800; margin-bottom: 4px; }
    .result-btn-confirm { width: 100%; padding: 14px; border: none; border-radius: 999px; background: #16a34a; color: #fff; font-size: 16px; font-weight: 800; cursor: pointer; }
  </style>
</head>
<body>

<div class="app-container">
  <!-- Login Gate -->
  <div id="loginScreen" class="login-card">
    <h2>📱 Number Login</h2>
    <p class="muted">Apna <b>Operator</b>, <b>State</b> aur <b>10-Digit Number</b> daalein.</p>

    <select id="loginOperatorSelect" class="select-box">
      <option value="">-- Operator Chunein --</option>
    </select>

    <select id="loginStateSelect" class="select-box">
      <option value="">-- Apna State Chunein --</option>
    </select>

    <input type="tel" id="loginPhoneInput" class="phone-input" maxlength="10" placeholder="10-Digit Active Phone Number" oninput="onLoginPhoneTyping()" />

    <button class="btn" style="background:#0284c7;color:#fff;" onclick="loginWithPhone()">Login &amp; Start</button>

    <div class="login-hint-box">
      🆕 Naya SIM / 10-Digit Number lene ke liye <b>9696898751</b> daalein. Agar Operator <b>Free</b> hai to sirf State aur Name daal kar <b>Done</b> karein — number turant mil jayega!
    </div>
  </div>

  <!-- SIM Number Purchase Portal -->
  <div id="simPurchasePortal" class="sim-portal-card">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
      <span class="sim-badge-pill">🆕 NEW SIM REGISTRATION</span>
      <button class="btn-mini" onclick="exitSimPurchasePortal()">← Back</button>
    </div>
    <h2 style="font-size:18px;color:#38bdf8;margin-bottom:6px;">Naya SIM Number Lein</h2>
    <p class="muted" style="margin-bottom:10px;">Operator chunein. Payment ke baad (ya Free hone par turant) <b>automatic 10-digit number</b> generate hoga.</p>

    <label class="muted" style="font-weight:700;color:#e2e8f0;">1. Operator Chunein:</label>
    <select id="simOperatorSelect" class="select-box" onchange="onSimOperatorChange()">
      <option value="">-- Operator Select Karein --</option>
    </select>
    <div id="simOpPriceNote" class="muted" style="color:#4ade80;font-weight:700;margin-top:4px;"></div>
    <div id="simOpBonusNote" class="muted" style="color:#7dd3fc;font-weight:700;margin-top:2px;"></div>

    <label class="muted" style="font-weight:700;color:#e2e8f0;display:block;margin-top:10px;">2. Owner Name:</label>
    <input type="text" id="simOwnerNameInput" class="text-input" placeholder="e.g. Rahul Kumar" />

    <label class="muted" style="font-weight:700;color:#e2e8f0;display:block;margin-top:10px;">3. State Chunein:</label>
    <select id="simStateSelect" class="select-box">
      <option value="">-- State Select Karein --</option>
    </select>

    <button id="simPayStartBtn" class="btn btn-success" style="margin-top:14px;" onclick="startSimRegistrationPayment()">Register &amp; Pay</button>

    <div id="simPayMethodsBox" class="pay-methods-box">
      <div class="pm-section-lbl" id="simPayAmtTitle">SIM Registration Payment — UPI</div>
      <div class="pay-qr-row" onclick="openSimPurchaseQrModal()">
        <div class="pay-qr-left">
          <div class="qr-glyph">▦</div>
          <span>Pay via QR (Scan &amp; Pay)</span>
        </div>
        <span style="font-size:18px;font-weight:800;color:#475569;">&gt;</span>
      </div>
      <div class="upi-apps-list">
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('phonepe')"><span class="upi-logo-dot dot-phonepe">Pe</span><span>PhonePe</span></button>
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('paytm')"><span class="upi-logo-dot dot-paytm">Pt</span><span>Paytm</span></button>
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('gpay')"><span class="upi-logo-dot dot-gpay">G</span><span>Google Pay</span></button>
        <button class="upi-choice-btn" onclick="openSimUpiAppDirect('navi')"><span class="upi-logo-dot dot-navi">Nv</span><span>Navi</span></button>
      </div>
      <div id="simAppNotInstalledAlert" class="not-installed-banner">ye app install nahi he</div>
      <button class="btn" style="background:#1d4ed8;color:#fff;margin-top:12px;" onclick="openSimProofDirectly()">Payment Screenshot Upload Karein</button>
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
      <h2><span class="live-dot"></span><span id="topOperatorTitle">Prepaid</span></h2>
      <div style="display:flex;align-items:center;gap:6px;">
        <div class="user-identity-wrap">
          <span id="userBadge" class="user-pill">-</span>
          <span id="userOwnerNameSub" class="user-owner-sub"></span>
          <span id="userSmsTargetSub" class="user-sms-sub"></span>
        </div>
        <button class="btn-mini" onclick="logoutUser()">Logout</button>
      </div>
    </div>

    <div class="nav-tabs">
      <button id="tabCalendar" class="nav-tab active" onclick="switchMainTab('calendar')">Calendar</button>
      <button id="tabWeather" class="nav-tab" onclick="switchMainTab('weather')">Weather</button>
      <button id="tabGame" class="nav-tab" onclick="switchMainTab('game')">Game</button>
      <button id="tabRecharge" class="nav-tab" onclick="switchMainTab('recharge')">Recharge</button>
      <button id="tabMyPlan" class="nav-tab" onclick="switchMainTab('myplan')">My Plan</button>
      <button id="tabMessage" class="nav-tab" onclick="switchMainTab('message')">Message</button>
    </div>

    <!-- Payment Result Card -->
    <div id="paymentResultCard" class="result-card-view">
      <div id="resMessagePreview" class="result-preview-box"></div>
      <button id="resConfirmBtn" class="result-btn-confirm" onclick="onConfirmResultAction()">Confirm</button>
    </div>

    <!-- Tab 1: Calendar -->
    <div id="viewCalendar" class="section-card active-view">
      <div id="calendarLock" class="module-lock">
        <div style="font-size:32px;margin-bottom:6px;">🔒</div>
        <div style="font-weight:800;font-size:15px;">Calendar Locked Hai</div>
        <p class="muted" style="margin-top:4px;">Recharge tab se plan lein.</p>
      </div>
      <div class="section-title">📅 Calendar</div>
      <div class="cal-head">
        <button onclick="changeMonth(-1)">◀</button>
        <strong id="monthYear"></strong>
        <button onclick="changeMonth(1)">▶</button>
      </div>
      <div class="weekdays"><div>Sun</div><div>Mon</div><div>Tue</div><div>Wed</div><div>Thu</div><div>Fri</div><div>Sat</div></div>
      <div id="daysGrid" class="days-grid"></div>
    </div>

    <!-- Tab 2: Weather -->
    <div id="viewWeather" class="section-card">
      <div id="weatherLock" class="module-lock">
        <div style="font-size:32px;margin-bottom:6px;">🔒</div>
        <div style="font-weight:800;font-size:15px;">Weather Locked Hai</div>
        <p class="muted" style="margin-top:4px;">Recharge tab se plan lein.</p>
      </div>
      <div class="section-title">🌦️ India 7-Day Real Weather</div>
      <select id="stateSelect" class="select-box" onchange="onStateChange()"><option value="">-- Rajya Select Karein --</option></select>
      <div id="placesContainer" style="display:none;margin-top:10px;">
        <div id="placeChips" class="place-chips"></div>
        <input type="text" id="customTownInput" class="text-input" placeholder="Koi aur jila ya kasba search karein..." onkeydown="if(event.key==='Enter') searchCustomTown()" />
        <button class="btn-mini" style="margin-top:6px;" onclick="searchCustomTown()">Search Jila / Kasba</button>
      </div>
      <div id="weatherResult" class="forecast-list"></div>
    </div>

    <!-- Tab 3: Games -->
    <div id="viewGame" class="section-card">
      <div id="gameLock" class="module-lock">
        <div style="font-size:32px;margin-bottom:6px;">🔒</div>
        <div style="font-weight:800;font-size:15px;">Games Locked Hain</div>
        <p class="muted" style="margin-top:4px;">Khelne ke liye Recharge tab se plan lein.</p>
        <button class="btn" style="background:#0284c7;color:#fff;max-width:220px;margin-top:12px;" onclick="switchMainTab('recharge')">Recharge Karein</button>
      </div>

      <div class="game-selector-bar">
        <button id="selBloxorzGameBtn" class="game-sel-btn active" onclick="switchActiveGame('BLOXORZ')">🧱 Bloxorz</button>
        <button id="selArrowGameBtn" class="game-sel-btn" onclick="switchActiveGame('ARROW')">🏹 Arrow Escape</button>
      </div>

      <div id="bloxorzGameContainer">
        <div class="section-title">🧱 Bloxorz</div>
        <div class="arrow-game-hud">
          <div class="ag-stat">Level: <span id="bxLevelNum">1</span></div>
          <div class="ag-stat">Moves: <span id="bxMovesCount">0</span></div>
          <div class="ag-diff-badge">Stage 1</div>
        </div>
        <div class="blox-canvas-wrap">
          <canvas id="bloxorzCanvas" width="760" height="570"></canvas>
          <div id="bxWinOverlay" class="ag-win-overlay">
            <div style="font-size:36px;margin-bottom:6px;">🏆</div>
            <div style="font-size:18px;font-weight:900;color:#4ade80;">Clear!</div>
            <button class="btn btn-success" style="max-width:210px;margin-top:12px;" onclick="advanceToNextBloxorzLevel()">Next Level ▶</button>
          </div>
        </div>
        <div class="blox-dpad">
          <div></div><button class="blox-btn" onclick="moveBloxorz('UP')">▲</button><div></div>
          <button class="blox-btn" onclick="moveBloxorz('LEFT')">◀</button>
          <button class="blox-btn" style="font-size:12px;" onclick="resetCurrentBloxorzLevel()">↻</button>
          <button class="blox-btn" onclick="moveBloxorz('RIGHT')">▶</button>
          <div></div><button class="blox-btn" onclick="moveBloxorz('DOWN')">▼</button><div></div>
        </div>
        <div class="ag-controls">
          <button class="btn-mini" style="padding:10px;" onclick="resetCurrentBloxorzLevel()">↻ Restart</button>
          <button class="btn-mini" style="padding:10px;background:#7c2d12;" onclick="regenerateDifferentBloxorzMap()">🎲 New Map</button>
        </div>
      </div>

      <div id="arrowGameContainer" style="display:none;">
        <div class="section-title">🏹 Arrow Escape</div>
        <div class="arrow-game-hud">
          <div class="ag-stat">Level: <span id="agLevelNum">1</span></div>
          <div class="ag-stat">Left: <span id="agArrowsLeft">0</span></div>
          <div class="ag-diff-badge">Easy • 6×6</div>
        </div>
        <div class="arrow-canvas-wrap">
          <canvas id="arrowPuzzleCanvas" width="720" height="720"></canvas>
          <div id="agWinOverlay" class="ag-win-overlay">
            <div style="font-size:36px;margin-bottom:6px;">🎉</div>
            <div style="font-size:18px;font-weight:900;color:#4ade80;">Complete!</div>
            <button class="btn btn-success" style="max-width:210px;margin-top:12px;" onclick="advanceToNextArrowLevel()">Next Level ▶</button>
          </div>
        </div>
        <div class="ag-controls">
          <button class="btn-mini" style="padding:10px;" onclick="resetCurrentArrowLevel()">↻ Restart</button>
          <button class="btn-mini" style="padding:10px;background:#1e3a8a;" onclick="showArrowHint()">💡 Hint</button>
        </div>
      </div>
    </div>

    <!-- Tab 4: Recharge -->
    <div id="viewRecharge" class="section-card">
      <div id="userBogoBanner" class="bogo-banner"></div>

      <!-- VIP Admin Manager -->
      <div id="vipPlanManager" style="display:none;background:#1e293b;border:1px solid #facc15;border-radius:14px;padding:12px;margin-bottom:14px;">
        <div class="section-title" style="color:#facc15;">👑 VIP Admin Control</div>

        <label class="muted" style="color:#fde047;font-weight:700;">Manage Operator:</label>
        <select id="adminOperatorSelect" class="select-box" style="margin-bottom:10px;" onchange="onAdminOperatorSelectChange()"></select>

        <div class="vip-admin-tabs">
          <button id="vipModePlanBtn" class="vip-admin-tab-btn active" onclick="switchVipCreatorMode('PLAN')">+ Plan</button>
          <button id="vipModeDpBtn" class="vip-admin-tab-btn" onclick="switchVipCreatorMode('DATAPACK')">+ Data</button>
          <button id="vipModeOpBtn" class="vip-admin-tab-btn" onclick="switchVipCreatorMode('OPERATOR')">Operators</button>
          <button id="vipModeListBtn" class="vip-admin-tab-btn" onclick="switchVipCreatorMode('LIST')">Active List</button>
        </div>

        <!-- 1. Plan Form (Add + Edit) -->
        <div id="vipRegularPlanForm">
          <input type="hidden" id="editPlanId" />
          <input type="number" id="planPriceInput" class="text-input" placeholder="Plan Price (₹)" />
          <input type="number" id="planValidityInput" class="text-input" placeholder="Validity (Days)" />
          <select id="planBenefitInput" class="select-box">
            <option value="ALL">Calendar + Weather + Games (All)</option>
            <option value="BOTH">Calendar + Weather</option>
            <option value="GAME_ONLY">Keval Games</option>
            <option value="CALENDAR_ONLY">Keval Calendar</option>
            <option value="WEATHER_ONLY">Keval Weather</option>
          </select>
          <select id="planNetworkInput" class="select-box" onchange="onPlanNetworkTypeChange()">
            <option value="4G">4G (Total + Per Day GB)</option>
            <option value="5G">5G (Unlimited Data)</option>
          </select>
          <div id="plan4gDataFields">
            <input type="number" step="0.1" id="planTotalGbInput" class="text-input" placeholder="Total Data (GB)" />
            <input type="number" step="0.1" id="planPerDayGbInput" class="text-input" placeholder="Per Day GB" />
          </div>
          <div id="plan5gUnlimitedNote" style="display:none;margin-top:8px;padding:8px;border-radius:8px;background:rgba(225,29,72,0.16);color:#fecdd3;font-size:12px;">⚡ TRUE 5G Unlimited select hai.</div>
          <button id="savePlanBtn" class="btn btn-success" onclick="saveVipPlan()">Plan Save &amp; Sync</button>
          <button id="cancelEditBtn" class="btn-mini" style="display:none;width:100%;margin-top:6px;" onclick="resetPlanForm()">Cancel Edit</button>

          <div style="margin-top:12px;padding-top:10px;border-top:1px dashed #475569;">
            <div style="font-size:12px;font-weight:800;color:#fde047;">⚙️ Is Operator ka MB Rate (Per Minute):</div>
            <div style="display:flex;gap:8px;align-items:center;margin-top:6px;">
              <input type="number" step="1" min="1" id="adminMbRateInput" class="text-input" style="margin-top:0;" placeholder="MB/Min" />
              <button class="btn-mini" style="background:#facc15;color:#0f172a;padding:11px 14px;" onclick="saveAdminMbRate()">Set MB</button>
            </div>
            <div id="currentMbRateInfo" class="muted" style="margin-top:4px;color:#cbd5e1;"></div>
          </div>

          <div style="margin-top:12px;padding-top:10px;border-top:1px dashed #475569;">
            <div style="font-size:12px;font-weight:800;color:#4ade80;" id="bogoOpHeader">🎁 Buy 1 Get 1 Free Offer (Multiple Numbers Chunein):</div>
            <div class="bogo-select-actions">
              <button type="button" class="btn-mini" onclick="toggleAllBogoCheckboxes(true)">Select All</button>
              <button type="button" class="btn-mini" onclick="toggleAllBogoCheckboxes(false)">Clear All</button>
            </div>
            <div id="bogoNumbersListContainer" class="bogo-multi-box"></div>
            <input type="number" id="bogoValidDaysInput" class="text-input" placeholder="Offer Kitne Din Tak Valid (e.g. 5)" />
            <button class="btn btn-success" onclick="assignBogoOfferToNumbers()">Chune Gaye Numbers Par Offer Activate Karein</button>
          </div>
        </div>

        <!-- 2. Data Pack Form (Add + Edit) -->
        <div id="vipDataPackForm" style="display:none;">
          <input type="hidden" id="editDpId" />
          <input type="number" id="dpPriceInput" class="text-input" placeholder="Data Pack Price (₹)" />
          <input type="number" id="dpValidityInput" class="text-input" placeholder="Validity (Days)" />
          <input type="number" step="0.1" id="dpTotalGbInput" class="text-input" placeholder="Kul Data (GB)" />
          <input type="number" step="0.1" id="dpPerDayGbInput" class="text-input" placeholder="Per Day GB" />
          <button id="saveDpBtn" class="btn btn-success" onclick="saveVipDataPack()">Data Pack Save &amp; Sync</button>
          <button id="cancelDpEditBtn" class="btn-mini" style="display:none;width:100%;margin-top:6px;" onclick="resetDpForm()">Cancel Edit</button>
        </div>

        <!-- 3. Operators Creator & Editor -->
        <div id="vipOperatorForm" style="display:none;">
          <div id="opFormTitle" class="muted" style="color:#fde047;font-weight:800;margin-bottom:4px;">Naya Operator Banayein:</div>
          <input type="hidden" id="editOpId" />
          <input type="text" id="newOpNameInput" class="text-input" placeholder="Operator Name (e.g. Airtel, Vi)" />
          <input type="text" id="newOpUpiInput" class="text-input" placeholder="UPI ID (paise kis par loge)" />
          <input type="text" id="newOpPayeeInput" class="text-input" placeholder="Payee / Owner Name (Screenshot match ke liye)" />

          <label class="free-toggle-row">
            <input type="checkbox" id="newOpFreeSimCheckbox" onchange="onAdminOpFreeToggle()" />
            <span>🆓 Free SIM Number (₹0 — User sirf State &amp; Name daal kar Done karega)</span>
          </label>

          <input type="number" min="0" id="newOpSimPriceInput" class="text-input" placeholder="New SIM Number Price (₹, e.g. 5)" />

          <label class="muted" style="display:block;margin-top:10px;color:#7dd3fc;font-weight:800;">🎁 New Number Welcome Recharge Bonus:</label>
          <select id="newOpBonusPlanSelect" class="select-box"></select>

          <button id="saveOpBtn" class="btn btn-success" onclick="saveOperatorForm()">Done (Operator Save Karein)</button>
          <button id="cancelOpEditBtn" class="btn-mini" style="display:none;width:100%;margin-top:6px;" onclick="resetOperatorForm()">Cancel Edit</button>

          <div id="operatorsListContainer" style="margin-top:12px;"></div>
        </div>

        <!-- 4. Active Numbers List -->
        <div id="vipActiveListPanel" style="display:none;">
          <div class="muted" id="vipActiveListHeader" style="color:#4ade80;font-weight:700;margin-bottom:8px;">Active Numbers:</div>
          <div id="vipActiveNumbersContainer" style="max-height:260px;overflow-y:auto;"></div>
        </div>
      </div>

      <div id="plansListSection">
        <div class="recharge-subtabs">
          <button id="subTabPlansBtn" class="r-subtab active" onclick="switchRechargeCategory('PLAN')">Recharge Plans</button>
          <button id="subTabDataPacksBtn" class="r-subtab" onclick="switchRechargeCategory('DATAPACK')">Data Packs</button>
        </div>
        <div id="regularPlansWrapper">
          <div class="section-title"><span id="plansOperatorHeader">Plans</span></div>
          <div id="plansList" class="plans-stack"></div>
        </div>
        <div id="dataPacksWrapper" style="display:none;">
          <div class="section-title">Data Packs (Add-on)</div>
          <div id="dataPacksList" class="plans-stack"></div>
        </div>
      </div>

      <div id="planDetailsSheet" class="details-sheet">
        <div class="ds-nav-bar">
          <button class="ds-back-arrow" onclick="backToPlansList()">&lt;</button>
          <div>
            <div class="ds-nav-title">Recharge</div>
            <div class="ds-nav-phone" id="dsTopPhone">-</div>
          </div>
        </div>
        <div class="ds-head">
          <div class="ds-price" id="dsPrice">₹0</div>
          <button class="ds-change-link" onclick="backToPlansList()">Change plan</button>
        </div>
        <div class="ds-badge" id="dsBadge">PLAN</div>
        <div class="ds-title-row">
          <div class="ds-section-heading">Plan details</div>
          <div class="ds-true-5g" id="dsNetworkBadge">TRUE 5G</div>
        </div>
        <div class="ds-grid" id="dsGridContainer"></div>
        <div id="noActivePlanDataPackWarning" class="no-plan-warning">⚠️ Pehle active base plan lein, tabhi Data Pack kharid sakte hain.</div>
        <button id="dsPayBtn" class="pay-cta-btn" onclick="openPayMethodsAfterPayClick()">Pay ₹0</button>
      </div>

      <div id="payMethodsBox" class="pay-methods-box">
        <div class="pm-section-lbl">UPI</div>
        <div class="pay-qr-row" onclick="openFullScreenQr()">
          <div class="pay-qr-left"><div class="qr-glyph">▦</div><span>Pay via QR (Scan &amp; Pay)</span></div>
          <span style="font-size:18px;font-weight:800;color:#475569;">&gt;</span>
        </div>
        <div class="upi-apps-list">
          <button class="upi-choice-btn" onclick="openUpiAppDirect('phonepe')"><span class="upi-logo-dot dot-phonepe">Pe</span><span>PhonePe</span></button>
          <button class="upi-choice-btn" onclick="openUpiAppDirect('paytm')"><span class="upi-logo-dot dot-paytm">Pt</span><span>Paytm</span></button>
          <button class="upi-choice-btn" onclick="openUpiAppDirect('navi')"><span class="upi-logo-dot dot-navi">Nv</span><span>Navi</span></button>
          <button class="upi-choice-btn" onclick="openUpiAppDirect('gpay')"><span class="upi-logo-dot dot-gpay">G</span><span>Google Pay</span></button>
        </div>
        <div id="appNotInstalledAlert" class="not-installed-banner">ye app install nahi he</div>
      </div>
    </div>

    <!-- Tab 5: My Plan -->
    <div id="viewMyPlan" class="section-card">
      <div id="vipFreeOfferCreator" class="vip-free-box">
        <div class="section-title" style="color:#facc15;">👑 Global Free Offer (Sabhi Users Ke Liye)</div>
        <input type="text" id="freeOfferNameInput" class="text-input" placeholder="Offer Name" />
        <input type="number" id="freeOfferDaysInput" class="text-input" placeholder="Days" />
        <select id="freeOfferScopeInput" class="select-box">
          <option value="ALL">All (Calendar + Weather + Games)</option>
          <option value="BOTH">Calendar + Weather</option>
          <option value="GAME_ONLY">Games Only</option>
          <option value="CALENDAR_ONLY">Calendar Only</option>
          <option value="WEATHER_ONLY">Weather Only</option>
        </select>
        <button class="btn btn-success" onclick="publishGlobalFreeOffer()">Live Karein</button>
        <div id="vipActiveFreeOfferPanel" class="vip-active-offer-bar" style="display:none;">
          <div id="vipActiveFreeOfferText" style="font-size:12px;font-weight:700;color:#fde047;"></div>
          <button class="btn btn-danger" style="padding:9px;font-size:12px;" onclick="removeGlobalFreeOfferByVip()">Offer Hatayein</button>
        </div>
      </div>
      <div class="section-title">My Plan</div>
      <div id="myPlanContent"></div>
    </div>

    <!-- Tab 6: Message -->
    <div id="viewMessage" class="section-card">
      <div class="section-title">📩 Message Box</div>
      <div id="activeSmsTargetBadge" class="muted" style="margin-bottom:8px;color:#38bdf8;font-weight:700;"></div>
      <div id="messageList" class="msg-list"></div>
      <div id="noMessageHint" class="muted">Abhi koi message nahi hai.</div>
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
    <div class="fqr-card-amt" id="fqrCardAmt">₹0</div>
    <div class="fqr-box"><div id="realQrCodeContainer"></div></div>
    <div class="fqr-powered" id="fqrPoweredLabel">Powered by UPI</div>
    <button class="btn btn-success" onclick="revealScreenshotInsideQr()">Payment Ho Gaya — Screenshot Upload Karein</button>

    <div id="qrScreenshotBox" class="qr-ss-panel">
      <div class="section-title" style="margin-bottom:4px;">Payment Proof Upload</div>
      <p class="muted">Target: <b id="qrSsPhoneLabel" style="color:#4ade80;">-</b> | <b id="qrSsOrderLabel" style="color:#38bdf8;">-</b></p>
      <div class="upload-mode-grid">
        <button type="button" class="btn btn-cam" style="margin-top:0;padding:10px;" onclick="triggerCameraCapture()">📷 Camera</button>
        <button type="button" class="btn" style="margin-top:0;padding:10px;background:#334155;color:#fff;" onclick="triggerGalleryPick()">🖼️ Gallery</button>
      </div>
      <input type="file" id="ssCameraInput" accept="image/*" capture="environment" style="display:none;" onchange="onScreenshotChange(event)" />
      <input type="file" id="ssInput" class="file-input" accept="image/*" onchange="onScreenshotChange(event)" />
      <img id="ssPreview" class="preview-img" alt="Preview" />
      <button id="verifySsBtn" class="btn btn-success" disabled onclick="verifyScreenshotAndUnlock()">Verify &amp; Activate</button>
      <div id="ssReport" class="checklist" style="display:none;"></div>
    </div>
  </div>
</div>

<script>
  const LIVE_DB_URL = "https://prepaid-live-sync-default-rtdb.firebaseio.com/app_v1";
  const VIP_PHONE = "9120468311";
  const SIM_PORTAL_TRIGGER_PHONE = "9696898751";
  const PREACTIVE_ASJAD_PHONE = "9569981484";
  const ONE_MINUTE_MS = 60 * 1000;
  const MB_PER_GB = 1000;

  const DEFAULT_PLANS = [
    { id: "p_4g_44", kind: "PLAN", price: 44, days: 3, benefit: "CALENDAR_ONLY", networkType: "4G", totalGb: 3, perDayGb: 1, tag: "4G CALENDAR PACK" },
    { id: "p_4g_99", kind: "PLAN", price: 99, days: 7, benefit: "GAME_ONLY", networkType: "4G", totalGb: 7, perDayGb: 1, tag: "4G GAMES PACK" },
    { id: "p_4g_155", kind: "PLAN", price: 155, days: 15, benefit: "ALL", networkType: "4G", totalGb: 15, perDayGb: 1, tag: "4G ALL-IN-ONE PACK" },
    { id: "p_4g_399", kind: "PLAN", price: 399, days: 22, benefit: "ALL", networkType: "4G", totalGb: 22, perDayGb: 1, tag: "4G 22GB REPEAT PACK" },
    { id: "p_5g_349", kind: "PLAN", price: 349, days: 28, benefit: "ALL", networkType: "5G", totalGb: 0, perDayGb: 2, tag: "5G + UNLIMITED DATA" }
  ];

  const DEFAULT_DATA_PACKS = [
    { id: "dp_19", kind: "DATAPACK", price: 19, days: 1, benefit: "DATA_ADDON", networkType: "4G", totalGb: 1, perDayGb: 1, tag: "DATA PACK • 1 GB" },
    { id: "dp_49", kind: "DATAPACK", price: 49, days: 3, benefit: "DATA_ADDON", networkType: "4G", totalGb: 3, perDayGb: 1, tag: "DATA PACK • 3 GB" }
  ];

  const DEFAULT_OPERATORS = [
    {
      id: "jio", name: "Jio", upiId: "7355055313@ibl", payeeName: "Sumaiyya Khatoon",
      simPrice: 5, isFreeSim: false, welcomeBonusPlanId: "", mbPerMin: 5
    }
  ];

  const INDIA_STATES_PLACES = {
    "Uttar Pradesh": ["Lucknow", "Varanasi", "Kanpur", "Agra", "Prayagraj", "Gorakhpur", "Noida"],
    "Bihar": ["Patna", "Gaya", "Muzaffarpur", "Bhagalpur"],
    "Maharashtra": ["Mumbai", "Pune", "Nagpur", "Nashik"],
    "Rajasthan": ["Jaipur", "Jodhpur", "Udaipur", "Kota"],
    "Madhya Pradesh": ["Bhopal", "Indore", "Jabalpur", "Gwalior"],
    "Delhi": ["New Delhi", "Dwarka", "Rohini", "Saket"],
    "Gujarat": ["Ahmedabad", "Surat", "Vadodara", "Rajkot"],
    "West Bengal": ["Kolkata", "Howrah", "Siliguri"],
    "Tamil Nadu": ["Chennai", "Coimbatore", "Madurai"],
    "Karnataka": ["Bengaluru", "Mysuru", "Hubballi"],
    "Punjab": ["Chandigarh", "Ludhiana", "Amritsar"],
    "Haryana": ["Gurugram", "Faridabad", "Panipat"],
    "Uttarakhand": ["Dehradun", "Haridwar", "Nainital"],
    "Kerala": ["Kochi", "Thiruvananthapuram", "Kozhikode"]
  };

  let operatorsCache = [...DEFAULT_OPERATORS];
  let currentOperatorId = "jio";
  let adminSelectedOperatorId = "jio";
  let currentUserPhone = null;
  let currentUserOwnerName = "";
  let pendingConfirmationPayload = null;
  let selectedPlan = null;
  let activeSessionId = null;
  let selectedProofFile = null;
  let calDate = new Date();
  let activeGameMode = "BLOXORZ";
  let pendingSimPurchase = null;
  let registeredNumbersCache = {};
  let bogoOffersCache = {};
  let liveFreeOfferCache = null;
  let plansByOp = {};
  let dataPacksByOp = {};

  function getOperatorObj(opId) {
    return operatorsCache.find(o => o.id === opId) || operatorsCache[0] || DEFAULT_OPERATORS[0];
  }

  function isOperatorFreeSim(op) {
    if (!op) return false;
    if (op.isFreeSim === true || op.isFreeSim === "true") return true;
    const priceNum = Number(op.simPrice);
    return !Number.isNaN(priceNum) && priceNum <= 0;
  }

  function getPlansForOp(opId) {
    if (!plansByOp[opId]) {
      const local = JSON.parse(localStorage.getItem(`plans_op_${opId}`) || "null");
      plansByOp[opId] = Array.isArray(local) && local.length ? local : DEFAULT_PLANS.map(p => ({ ...p }));
    }
    return plansByOp[opId];
  }

  function getDataPacksForOp(opId) {
    if (!dataPacksByOp[opId]) {
      const local = JSON.parse(localStorage.getItem(`dp_op_${opId}`) || "null");
      dataPacksByOp[opId] = Array.isArray(local) && local.length ? local : DEFAULT_DATA_PACKS.map(p => ({ ...p }));
    }
    return dataPacksByOp[opId];
  }

  function formatRupeeHtml(amount) {
    return `<span class="rs-wrap"><span class="rs-sym">₹</span>${amount}</span>`;
  }

  function formatMbOrGb(mbValue) {
    const cleanMb = Math.max(0, Math.round(mbValue));
    if (cleanMb >= MB_PER_GB) {
      const gb = cleanMb / MB_PER_GB;
      return `${Number.isInteger(gb) ? gb : gb.toFixed(2).replace(/\.?0+$/, "")} GB`;
    }
    return `${cleanMb} MB`;
  }

  function getTodayDateKey() {
    const d = new Date();
    return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
  }

  function escapeHtmlText(str) {
    return String(str || "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
  }

  async function dbGet(path) {
    try {
      const res = await fetch(`${LIVE_DB_URL}/${path}.json?t=${Date.now()}`, { cache: "no-store" });
      if (!res.ok) return null;
      return await res.json();
    } catch (e) { return null; }
  }

  async function dbPut(path, data) {
    try {
      const res = await fetch(`${LIVE_DB_URL}/${path}.json`, {
        method: "PUT", headers: { "Content-Type": "application/json" }, body: JSON.stringify(data)
      });
      return res.ok;
    } catch (e) { return false; }
  }

  function populateOperatorDropdowns() {
    const ids = ["loginOperatorSelect", "simOperatorSelect", "adminOperatorSelect"];
    ids.forEach(elId => {
      const sel = document.getElementById(elId);
      if (!sel) return;
      const prev = sel.value;
      sel.innerHTML = elId === "adminOperatorSelect" ? "" : `<option value="">-- Operator Chunein --</option>`;
      operatorsCache.forEach(op => {
        const opt = document.createElement("option");
        opt.value = op.id;
        const tag = isOperatorFreeSim(op) ? " (FREE)" : ` (₹${op.simPrice})`;
        opt.innerText = elId === "simOperatorSelect" ? `${op.name}${tag}` : op.name;
        sel.appendChild(opt);
      });
      if (prev && operatorsCache.some(o => o.id === prev)) sel.value = prev;
      else if (elId === "adminOperatorSelect" && operatorsCache.length) {
        if (!operatorsCache.some(o => o.id === adminSelectedOperatorId)) adminSelectedOperatorId = operatorsCache[0].id;
        sel.value = adminSelectedOperatorId;
      }
    });
    populateWelcomeBonusDropdown();
    renderOperatorsAdminList();
  }

  function populateWelcomeBonusDropdown() {
    const sel = document.getElementById("newOpBonusPlanSelect");
    if (!sel) return;
    const targetOpId = document.getElementById("editOpId").value || adminSelectedOperatorId || "jio";
    const plans = getPlansForOp(targetOpId);
    const prev = sel.value;
    sel.innerHTML = `<option value="">-- Koi Bonus Nahi (None) --</option>` +
      plans.map(p => `<option value="${p.id}">₹${p.price} • ${p.days}d • ${p.networkType === "5G" ? "5G Unlimited" : p.totalGb + "GB"} (${benefitText(p.benefit)})</option>`).join("");
    if (prev) sel.value = prev;
  }

  async function resolveWelcomeBonusPlan(op) {
    if (!op || !op.welcomeBonusPlanId) return null;
    const targetId = String(op.welcomeBonusPlanId);
    const pools = [
      ...(plansByOp[op.id] || []),
      ...getPlansForOp(op.id),
      ...DEFAULT_PLANS
    ];
    let match = pools.find(p => p && String(p.id) === targetId);
    if (!match) {
      const remotePlans = await dbGet(`op_plans/${op.id}`);
      if (Array.isArray(remotePlans)) {
        plansByOp[op.id] = remotePlans;
        localStorage.setItem(`plans_op_${op.id}`, JSON.stringify(remotePlans));
        match = remotePlans.find(p => p && String(p.id) === targetId);
      }
    }
    return match ? { ...match, kind: "PLAN" } : null;
  }

  function getBonusPlanForOperator(op) {
    if (!op || !op.welcomeBonusPlanId) return null;
    const pools = [
      ...(plansByOp[op.id] || []),
      ...getPlansForOp(op.id),
      ...DEFAULT_PLANS
    ];
    const match = pools.find(p => p && String(p.id) === String(op.welcomeBonusPlanId));
    return match ? { ...match, kind: "PLAN" } : null;
  }

  function onAdminOpFreeToggle() {
    const checked = document.getElementById("newOpFreeSimCheckbox").checked;
    const priceInp = document.getElementById("newOpSimPriceInput");
    if (checked) {
      priceInp.value = "0";
      priceInp.disabled = true;
    } else {
      priceInp.disabled = false;
      if (Number(priceInp.value) <= 0) priceInp.value = "5";
    }
  }

  function resetOperatorForm() {
    document.getElementById("editOpId").value = "";
    document.getElementById("opFormTitle").innerText = "Naya Operator Banayein:";
    document.getElementById("newOpNameInput").value = "";
    document.getElementById("newOpUpiInput").value = "";
    document.getElementById("newOpPayeeInput").value = "";
    document.getElementById("newOpFreeSimCheckbox").checked = false;
    document.getElementById("newOpSimPriceInput").disabled = false;
    document.getElementById("newOpSimPriceInput").value = "5";
    document.getElementById("newOpBonusPlanSelect").value = "";
    document.getElementById("saveOpBtn").innerText = "Done (Operator Save Karein)";
    document.getElementById("cancelOpEditBtn").style.display = "none";
  }

  function startEditOperator(opId) {
    const op = operatorsCache.find(o => o.id === opId);
    if (!op) return;
    document.getElementById("editOpId").value = op.id;
    document.getElementById("opFormTitle").innerText = `Operator Edit Karein: ${op.name}`;
    document.getElementById("newOpNameInput").value = op.name;
    document.getElementById("newOpUpiInput").value = op.upiId || "";
    document.getElementById("newOpPayeeInput").value = op.payeeName || "";
    const free = isOperatorFreeSim(op);
    document.getElementById("newOpFreeSimCheckbox").checked = free;
    const priceInp = document.getElementById("newOpSimPriceInput");
    priceInp.disabled = free;
    priceInp.value = free ? "0" : String(op.simPrice || 5);
    populateWelcomeBonusDropdown();
    document.getElementById("newOpBonusPlanSelect").value = op.welcomeBonusPlanId || "";
    document.getElementById("saveOpBtn").innerText = "Update Operator";
    document.getElementById("cancelOpEditBtn").style.display = "block";
    document.getElementById("opFormTitle").scrollIntoView({ behavior: "smooth" });
  }

  async function deleteOperator(opId) {
    if (!isVipUser()) return;
    if (operatorsCache.length <= 1) return alert("Kam se kam 1 operator rehna zaroori hai.");
    const op = getOperatorObj(opId);
    if (!confirm(`Kya aap "${op.name}" operator aur uske plans delete karna chahte hain?`)) return;

    operatorsCache = operatorsCache.filter(o => o.id !== opId);
    delete plansByOp[opId];
    delete dataPacksByOp[opId];
    localStorage.removeItem(`plans_op_${opId}`);
    localStorage.removeItem(`dp_op_${opId}`);
    localStorage.setItem("operators_list_v1", JSON.stringify(operatorsCache));
    await dbPut("operators", operatorsCache);
    await dbPut(`op_plans/${opId}`, null);
    await dbPut(`op_datapacks/${opId}`, null);

    if (adminSelectedOperatorId === opId) adminSelectedOperatorId = operatorsCache[0].id;
    if (currentOperatorId === opId) currentOperatorId = operatorsCache[0].id;
    if (document.getElementById("editOpId").value === opId) resetOperatorForm();

    populateOperatorDropdowns();
    onAdminOperatorSelectChange();
    alert(`🗑️ "${op.name}" delete ho gaya.`);
  }

  async function saveOperatorForm() {
    if (!isVipUser()) return;
    const editId = document.getElementById("editOpId").value.trim();
    const name = document.getElementById("newOpNameInput").value.trim();
    const upiId = document.getElementById("newOpUpiInput").value.trim();
    const payeeName = document.getElementById("newOpPayeeInput").value.trim() || name;
    const isFreeCheckbox = document.getElementById("newOpFreeSimCheckbox").checked;
    const rawPrice = parseInt(document.getElementById("newOpSimPriceInput").value || "0", 10);
    const isFreeSim = isFreeCheckbox || rawPrice <= 0;
    const simPrice = isFreeSim ? 0 : rawPrice;
    const welcomeBonusPlanId = document.getElementById("newOpBonusPlanSelect").value || "";

    if (!name) return alert("Operator Name daalein.");
    if (!isFreeSim && (!upiId || !upiId.includes("@"))) return alert("Paid SIM ke liye sahi UPI ID (e.g. abc@ibl) daalein.");

    if (editId) {
      const idx = operatorsCache.findIndex(o => o.id === editId);
      if (idx >= 0) {
        operatorsCache[idx] = {
          ...operatorsCache[idx],
          name, upiId: upiId || operatorsCache[idx].upiId || "free@upi",
          payeeName, isFreeSim, simPrice, welcomeBonusPlanId
        };
      }
      localStorage.setItem("operators_list_v1", JSON.stringify(operatorsCache));
      await dbPut("operators", operatorsCache);
      resetOperatorForm();
      populateOperatorDropdowns();
      onAdminOperatorSelectChange();
      alert(`✅ Operator "${name}" update ho gaya!`);
      return;
    }

    const opId = "op_" + name.toLowerCase().replace(/[^a-z0-9]/g, "") + "_" + Date.now().toString().slice(-3);
    const newOp = {
      id: opId, name, upiId: upiId || "free@upi", payeeName,
      simPrice, isFreeSim, welcomeBonusPlanId, mbPerMin: 5
    };
    operatorsCache.push(newOp);
    localStorage.setItem("operators_list_v1", JSON.stringify(operatorsCache));
    await dbPut("operators", operatorsCache);

    plansByOp[opId] = DEFAULT_PLANS.map(p => ({ ...p }));
    dataPacksByOp[opId] = DEFAULT_DATA_PACKS.map(p => ({ ...p }));
    localStorage.setItem(`plans_op_${opId}`, JSON.stringify(plansByOp[opId]));
    localStorage.setItem(`dp_op_${opId}`, JSON.stringify(dataPacksByOp[opId]));
    await dbPut(`op_plans/${opId}`, plansByOp[opId]);
    await dbPut(`op_datapacks/${opId}`, dataPacksByOp[opId]);

    resetOperatorForm();
    adminSelectedOperatorId = opId;
    populateOperatorDropdowns();
    onAdminOperatorSelectChange();
    alert(`✅ Operator "${name}" ban gaya!`);
  }

  function renderOperatorsAdminList() {
    const cont = document.getElementById("operatorsListContainer");
    if (!cont) return;
    cont.innerHTML = operatorsCache.map(op => {
      const free = isOperatorFreeSim(op);
      const bonus = getBonusPlanForOperator(op);
      return `
        <div class="op-list-item">
          <div class="op-list-top">
            <div>
              <b style="color:#38bdf8;">${escapeHtmlText(op.name)}</b> —
              <span style="color:${free ? "#4ade80" : "#fde047"};font-weight:800;">${free ? "FREE SIM (₹0)" : "SIM ₹" + op.simPrice}</span><br/>
              <span class="muted">UPI: ${escapeHtmlText(op.upiId)} • ${op.mbPerMin || 5} MB/min</span><br/>
              <span class="bonus-pill">🎁 Bonus: ${bonus ? `₹${bonus.price} (${bonus.days}d)` : (op.welcomeBonusPlanId ? "Configured" : "None")}</span>
            </div>
          </div>
          <div class="op-actions">
            <button class="btn-sm btn-edit" onclick="startEditOperator('${op.id}')">✏️ Edit</button>
            <button class="btn-sm btn-del" onclick="deleteOperator('${op.id}')">🗑️ Delete</button>
          </div>
        </div>`;
    }).join("");
  }

  function onAdminOperatorSelectChange() {
    adminSelectedOperatorId = document.getElementById("adminOperatorSelect").value || operatorsCache[0]?.id || "jio";
    updateAdminMbRateUi();
    populateWelcomeBonusDropdown();
    populateBogoNumbersList();
    renderVipActiveNumbersList();
    renderPlans();
    renderDataPacks();
  }

  function onSimOperatorChange() {
    const opId = document.getElementById("simOperatorSelect").value;
    const note = document.getElementById("simOpPriceNote");
    const bonusNote = document.getElementById("simOpBonusNote");
    const btn = document.getElementById("simPayStartBtn");
    const payBox = document.getElementById("simPayMethodsBox");
    if (payBox) payBox.classList.remove("active");
    if (!opId) {
      note.innerText = ""; bonusNote.innerText = "";
      btn.innerText = "Register & Pay";
      return;
    }
    const op = getOperatorObj(opId);
    const free = isOperatorFreeSim(op);
    const bonus = getBonusPlanForOperator(op);

    note.innerText = free
      ? "🆓 FREE SIM — Koi payment nahi! Sirf Name & State daal kar Done karein."
      : `SIM Price: ₹${op.simPrice} • Auto 10-Digit Number milega`;

    bonusNote.innerText = bonus
      ? `🎁 Welcome Bonus: ₹${bonus.price} Plan (${bonus.days} Days • ${bonus.networkType === "5G" ? "5G Unlimited" : bonus.totalGb + "GB"}) FREE milega!`
      : (op.welcomeBonusPlanId ? "🎁 Welcome Bonus Plan set hai — number milne par active hoga!" : "");

    btn.innerText = free ? "Done (Free Number Lein)" : `Register & Pay ₹${op.simPrice}`;
  }

  function generateUnique10DigitNumber() {
    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    for (let i = 0; i < 50; i++) {
      const num = String(6 + Math.floor(Math.random() * 4)) + String(Math.floor(100000000 + Math.random() * 900000000));
      if (!regMap[num] && num !== VIP_PHONE && num !== SIM_PORTAL_TRIGGER_PHONE) return num;
    }
    return "9" + String(Date.now()).slice(-9);
  }

  function populateBogoNumbersList() {
    const cont = document.getElementById("bogoNumbersListContainer");
    const hdr = document.getElementById("bogoOpHeader");
    if (!cont) return;
    const op = getOperatorObj(adminSelectedOperatorId);
    if (hdr) hdr.innerText = `🎁 ${op.name} — Buy 1 Get 1 Free Offer (Multiple Numbers Chunein):`;

    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    const nums = Object.keys(regMap).filter(k => {
      const rec = regMap[k];
      return rec && rec.active && k !== VIP_PHONE && (rec.operatorId || "jio") === adminSelectedOperatorId;
    });

    if (!nums.length) {
      cont.innerHTML = `<div class="muted" style="text-align:center;padding:8px;">${escapeHtmlText(op.name)} mein abhi koi active number nahi hai.</div>`;
      return;
    }

    cont.innerHTML = nums.map(n => `
      <label class="bogo-check-row">
        <input type="checkbox" class="bogo-num-checkbox" value="${n}" />
        <span>${n}</span>
      </label>
    `).join("");
  }

  function toggleAllBogoCheckboxes(checked) {
    document.querySelectorAll(".bogo-num-checkbox").forEach(cb => { cb.checked = checked; });
  }

  async function assignBogoOfferToNumbers() {
    if (!isVipUser()) return;
    const selectedPhones = Array.from(document.querySelectorAll(".bogo-num-checkbox:checked")).map(cb => cb.value);
    const days = parseInt(document.getElementById("bogoValidDaysInput").value || "0", 10);
    if (!selectedPhones.length) return alert("Kam se kam 1 number tick karein.");
    if (days <= 0) return alert("Offer validity days daalein.");

    const expiresAt = Date.now() + days * 86400000;
    for (const phone of selectedPhones) {
      const offer = { phone, operatorId: adminSelectedOperatorId, expiresAt, used: false, createdAt: Date.now() };
      bogoOffersCache[phone] = offer;
      await dbPut(`bogo_offers/${phone}`, offer);
    }
    localStorage.setItem("bogo_offers_v1", JSON.stringify(bogoOffersCache));
    document.getElementById("bogoValidDaysInput").value = "";
    toggleAllBogoCheckboxes(false);
    alert(`🎁 ${selectedPhones.length} numbers par ${days} din ke liye BOGO offer active ho gaya!`);
  }

  function getActiveBogoOfferForCurrentUser() {
    if (!currentUserPhone || isVipUser()) return null;
    const offer = bogoOffersCache[currentUserPhone];
    if (!offer || offer.used || Date.now() > offer.expiresAt) return null;
    return offer;
  }

  function refreshUserBogoBanner() {
    const banner = document.getElementById("userBogoBanner");
    if (!banner) return;
    const offer = getActiveBogoOfferForCurrentUser();
    if (offer) {
      const exp = new Date(offer.expiresAt).toLocaleDateString("en-IN", { day: "numeric", month: "short" });
      banner.innerText = `🎁 Special Offer: Is number par recharge karne par 1 Plan FREE milega! (Valid till ${exp})`;
      banner.classList.add("active");
    } else {
      banner.classList.remove("active");
    }
  }

  function renderVipActiveNumbersList() {
    const cont = document.getElementById("vipActiveNumbersContainer");
    const hdr = document.getElementById("vipActiveListHeader");
    if (!cont) return;
    const op = getOperatorObj(adminSelectedOperatorId);
    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    const numbers = Object.values(regMap)
      .filter(r => r && r.active && (r.operatorId || "jio") === adminSelectedOperatorId)
      .map(r => r.phone);

    if (hdr) hdr.innerText = `${op.name} Active Numbers (${numbers.length}):`;
    if (!numbers.length) {
      cont.innerHTML = `<div class="muted">${escapeHtmlText(op.name)} mein abhi koi active number nahi hai.</div>`;
      return;
    }
    cont.innerHTML = numbers.map(num => `<div class="active-num-row">${num}</div>`).join("");
  }

  function getLocalRegisteredNumbers() { return JSON.parse(localStorage.getItem("registered_sim_numbers_v1") || "{}"); }
  function saveLocalRegisteredNumbers(mapObj) { localStorage.setItem("registered_sim_numbers_v1", JSON.stringify(mapObj)); }

  function ensurePreActiveAsjadAccount() {
    const regMap = getLocalRegisteredNumbers();
    if (!regMap[PREACTIVE_ASJAD_PHONE]) {
      regMap[PREACTIVE_ASJAD_PHONE] = { phone: PREACTIVE_ASJAD_PHONE, ownerName: "Asjad", state: "ANY", operatorId: "jio", active: true, registeredAt: Date.now() };
      saveLocalRegisteredNumbers(regMap);
    }
  }

  async function syncFromLiveDatabase() {
    ensurePreActiveAsjadAccount();
    const localOps = JSON.parse(localStorage.getItem("operators_list_v1") || "null");
    const remoteOps = await dbGet("operators");
    if (Array.isArray(remoteOps) && remoteOps.length) {
      operatorsCache = remoteOps;
      localStorage.setItem("operators_list_v1", JSON.stringify(remoteOps));
    } else if (Array.isArray(localOps) && localOps.length) {
      operatorsCache = localOps;
    }

    for (const op of operatorsCache) {
      const remotePlans = await dbGet(`op_plans/${op.id}`);
      if (Array.isArray(remotePlans) && remotePlans.length) {
        plansByOp[op.id] = remotePlans;
        localStorage.setItem(`plans_op_${op.id}`, JSON.stringify(remotePlans));
      }
      const remoteDp = await dbGet(`op_datapacks/${op.id}`);
      if (Array.isArray(remoteDp) && remoteDp.length) {
        dataPacksByOp[op.id] = remoteDp;
        localStorage.setItem(`dp_op_${op.id}`, JSON.stringify(remoteDp));
      }
    }

    const remoteReg = await dbGet("registered_numbers");
    if (remoteReg && typeof remoteReg === "object") {
      registeredNumbersCache = { ...getLocalRegisteredNumbers(), ...remoteReg };
      saveLocalRegisteredNumbers(registeredNumbersCache);
    } else {
      registeredNumbersCache = getLocalRegisteredNumbers();
    }

    const remoteBogo = await dbGet("bogo_offers");
    const localBogo = JSON.parse(localStorage.getItem("bogo_offers_v1") || "{}");
    bogoOffersCache = (remoteBogo && typeof remoteBogo === "object") ? { ...localBogo, ...remoteBogo } : localBogo;

    const remoteOffer = await dbGet("free_offer");
    liveFreeOfferCache = (remoteOffer && remoteOffer.expiresAt && Date.now() < remoteOffer.expiresAt) ? remoteOffer : null;

    populateOperatorDropdowns();
    populateBogoNumbersList();
    renderVipActiveNumbersList();
    updateAdminMbRateUi();
    if (currentUserPhone) {
      await hydrateUserAccessFromRemote(currentUserPhone);
      refreshUserBogoBanner();
      renderPlans();
      renderDataPacks();
      refreshModuleLocks();
      if (document.getElementById("viewMyPlan").classList.contains("active-view")) renderMyPlanTab();
      renderMessageBox();
    }
  }

  async function hydrateUserAccessFromRemote(phone) {
    if (!phone || phone === VIP_PHONE) return;
    const key = `user_access_${phone}`;
    const localRaw = localStorage.getItem(key);
    const localData = localRaw ? JSON.parse(localRaw) : null;
    const remoteData = await dbGet(`user_access/${phone}`);

    let merged = localData;
    if (remoteData && typeof remoteData === "object") {
      const localMax = Math.max(localData?.calendarUntil || 0, localData?.weatherUntil || 0, localData?.gameUntil || 0, localData?.activePlanRecord?.rechargedAt || 0);
      const remoteMax = Math.max(remoteData.calendarUntil || 0, remoteData.weatherUntil || 0, remoteData.gameUntil || 0, remoteData.activePlanRecord?.rechargedAt || 0);
      if (!localData || remoteMax >= localMax) {
        merged = { ...(localData || {}), ...remoteData };
        localStorage.setItem(key, JSON.stringify(merged));
      }
    }

    const remoteMsgs = await dbGet(`inbox_messages/${phone}`);
    if (Array.isArray(remoteMsgs) && remoteMsgs.length) {
      const msgKey = `inbox_messages_${phone}`;
      const localMsgs = JSON.parse(localStorage.getItem(msgKey) || "[]");
      if (!localMsgs.length || (remoteMsgs[0]?.rechargedAt || 0) >= (localMsgs[0]?.rechargedAt || 0)) {
        localStorage.setItem(msgKey, JSON.stringify(remoteMsgs));
      }
    }
    return merged;
  }

  function updateAdminMbRateUi() {
    const op = getOperatorObj(adminSelectedOperatorId);
    const info = document.getElementById("currentMbRateInfo");
    if (info) info.innerText = `${op.name} Rate: ${op.mbPerMin || 5} MB / minute`;
  }

  async function saveAdminMbRate() {
    if (!isVipUser()) return;
    const val = parseFloat(document.getElementById("adminMbRateInput").value);
    if (!val || val <= 0) return alert("Sahi MB/min rate daalein.");
    const idx = operatorsCache.findIndex(o => o.id === adminSelectedOperatorId);
    if (idx >= 0) {
      operatorsCache[idx].mbPerMin = val;
      localStorage.setItem("operators_list_v1", JSON.stringify(operatorsCache));
      await dbPut("operators", operatorsCache);
      document.getElementById("adminMbRateInput").value = "";
      updateAdminMbRateUi();
      renderOperatorsAdminList();
      alert(`${operatorsCache[idx].name} ke liye ${val} MB/min set ho gaya.`);
    }
  }

  window.onload = async function () {
    populateStates();
    populateOperatorDropdowns();
    renderCalendar();
    ensurePreActiveAsjadAccount();
    await syncFromLiveDatabase();

    const savedPhone = localStorage.getItem("logged_in_phone");
    const savedState = localStorage.getItem("logged_in_state") || "";
    const savedOp = localStorage.getItem("logged_in_op") || (operatorsCache[0]?.id || "jio");
    if (savedPhone && /^\d{10}$/.test(savedPhone)) await activateSession(savedPhone, savedState, savedOp);

    setInterval(() => {
      if (currentUserPhone) {
        consumePerMinuteMbTick();
        processUpcomingQueueIfExpired();
        refreshModuleLocks();
        if (document.getElementById("viewMyPlan").classList.contains("active-view")) renderMyPlanTab();
      }
    }, 5000);
  };

  function isVipUser() { return currentUserPhone === VIP_PHONE; }
  function getUserPassStorageKey() { return `user_access_${currentUserPhone || "guest"}`; }
  function getUserAccountData() {
    const raw = localStorage.getItem(getUserPassStorageKey());
    const p = raw ? JSON.parse(raw) : {};
    return {
      calendarUntil: p.calendarUntil || 0, weatherUntil: p.weatherUntil || 0, gameUntil: p.gameUntil || 0,
      lastPlan: p.lastPlan || null, activePlanRecord: p.activePlanRecord || null, upcomingPlan: p.upcomingPlan || null,
      basePlanData: p.basePlanData || null, activeDataPack: p.activeDataPack || null,
      welcomeBonusApplied: Boolean(p.welcomeBonusApplied), lastMbTickAt: p.lastMbTickAt || Date.now()
    };
  }
  function saveUserAccountData(data) {
    localStorage.setItem(getUserPassStorageKey(), JSON.stringify(data));
    if (currentUserPhone && currentUserPhone !== VIP_PHONE) {
      dbPut(`user_access/${currentUserPhone}`, data);
    }
  }

  function appendInboxMessage(phone, msgObj) {
    const msgKey = `inbox_messages_${phone}`;
    const msgs = JSON.parse(localStorage.getItem(msgKey) || "[]");
    msgs.unshift(msgObj);
    localStorage.setItem(msgKey, JSON.stringify(msgs));
    if (phone !== VIP_PHONE) dbPut(`inbox_messages/${phone}`, msgs);
  }

  function applyPlanToAccount(phone, planRecord) {
    const now = Date.now();
    const days = Math.max(1, Number(planRecord.days) || 1);
    const benefit = planRecord.benefit || "ALL";
    const networkType = planRecord.networkType || "4G";
    const totalGb = Number(planRecord.totalGb) || 0;
    const perDayGb = Number(planRecord.perDayGb) || 1;
    const opName = getOperatorObj(planRecord.operatorId || currentOperatorId).name;

    const key = `user_access_${phone}`;
    const raw = localStorage.getItem(key);
    const cur = raw ? JSON.parse(raw) : {};
    const exp = now + days * 86400000;
    cur.calendarUntil = ["CALENDAR_ONLY", "BOTH", "ALL"].includes(benefit) ? exp : 0;
    cur.weatherUntil = ["WEATHER_ONLY", "BOTH", "ALL"].includes(benefit) ? exp : 0;
    cur.gameUntil = ["GAME_ONLY", "ALL"].includes(benefit) ? exp : 0;
    const tMb = networkType === "4G" ? Math.round(totalGb * MB_PER_GB) : 0;
    const dMb = networkType === "4G" ? Math.min(tMb, Math.round(perDayGb * MB_PER_GB)) : 0;
    cur.basePlanData = { networkType, totalGb, perDayGb, totalRemainingMb: tMb, todayRemainingMb: dMb, lastResetDate: getTodayDateKey() };
    cur.activePlanRecord = { ...planRecord, kind: "PLAN", operatorName: opName, days, benefit, networkType, totalGb, perDayGb, rechargedAt: now, expiresAt: exp };
    cur.lastPlan = cur.activePlanRecord;
    if (planRecord.bonusFromOperator) cur.welcomeBonusApplied = true;
    cur.lastMbTickAt = now;
    localStorage.setItem(key, JSON.stringify(cur));
    if (phone !== VIP_PHONE) dbPut(`user_access/${phone}`, cur);

    appendInboxMessage(phone, {
      sender: `${opName} Prepaid`,
      phone,
      price: planRecord.price,
      days,
      networkType,
      totalGb,
      perDayGb,
      benefit,
      bonusFromOperator: planRecord.bonusFromOperator || "",
      gotBogoFree: Boolean(planRecord.gotBogoFree),
      expiresAt: exp,
      rechargedAt: now
    });
  }

  function consumePerMinuteMbTick() {
    if (!currentUserPhone || isVipUser()) return;
    const now = Date.now();
    const cur = getUserAccountData();
    if (Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0) <= now) return;
    if (cur.basePlanData && cur.basePlanData.networkType === "5G") { cur.lastMbTickAt = now; return; }
    const elapsedMin = Math.floor((now - (cur.lastMbTickAt || now)) / ONE_MINUTE_MS);
    if (elapsedMin >= 1) {
      const mbRate = getOperatorObj(currentOperatorId).mbPerMin || 5;
      let deduct = elapsedMin * mbRate;
      if (cur.basePlanData && cur.basePlanData.todayRemainingMb > 0) {
        const take = Math.min(cur.basePlanData.todayRemainingMb, cur.basePlanData.totalRemainingMb, deduct);
        cur.basePlanData.todayRemainingMb -= take; cur.basePlanData.totalRemainingMb -= take; deduct -= take;
      }
      if (deduct > 0 && cur.activeDataPack && cur.activeDataPack.todayRemainingMb > 0) {
        const take = Math.min(cur.activeDataPack.todayRemainingMb, cur.activeDataPack.totalRemainingMb, deduct);
        cur.activeDataPack.todayRemainingMb -= take; cur.activeDataPack.totalRemainingMb -= take;
      }
      cur.lastMbTickAt = (cur.lastMbTickAt || now) + elapsedMin * ONE_MINUTE_MS;
      saveUserAccountData(cur);
    }
  }

  function getCombinedDataStatus(cur) {
    if (isVipUser() || (cur.basePlanData && cur.basePlanData.networkType === "5G")) {
      return { isUnlimited: true, totalUsableTodayMb: Infinity };
    }
    const bToday = cur.basePlanData ? Math.max(0, Math.min(cur.basePlanData.todayRemainingMb || 0, cur.basePlanData.totalRemainingMb || 0)) : 0;
    const dpOk = cur.activeDataPack && Date.now() < cur.activeDataPack.expiresAt;
    const dpToday = dpOk ? Math.max(0, Math.min(cur.activeDataPack.todayRemainingMb || 0, cur.activeDataPack.totalRemainingMb || 0)) : 0;
    return { isUnlimited: false, totalUsableTodayMb: bToday + dpToday };
  }

  function hasActiveBasePlanForAccount(cur) {
    if (isVipUser()) return true;
    const now = Date.now();
    const maxUntil = Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0);
    if (maxUntil <= now) return false;
    if (cur.activePlanRecord && cur.activePlanRecord.expiresAt && cur.activePlanRecord.expiresAt <= now) return false;
    return Boolean(cur.activePlanRecord || cur.basePlanData);
  }

  function hasActiveBasePlanForDataPack() {
    if (isVipUser()) return true;
    return hasActiveBasePlanForAccount(getUserAccountData());
  }

  function processUpcomingQueueIfExpired() {
    if (isVipUser()) return;
    const cur = getUserAccountData();
    if (cur.upcomingPlan && !hasActiveBasePlanForAccount(cur)) {
      const nextPlan = { ...cur.upcomingPlan };
      // Activate now — days start from today/activation moment!
      applyPlanToAccount(currentUserPhone, nextPlan);
      const updated = getUserAccountData();
      updated.upcomingPlan = null;
      saveUserAccountData(updated);
      renderMessageBox();
    }
  }

  function onLoginPhoneTyping() {
    if (document.getElementById("loginPhoneInput").value.replace(/\D/g, "") === SIM_PORTAL_TRIGGER_PHONE) {
      openSimPurchasePortal();
    }
  }

  async function openSimPurchasePortal() {
    pendingSimPurchase = null;
    await syncFromLiveDatabase();
    populateOperatorDropdowns();
    document.getElementById("loginScreen").style.display = "none";
    document.getElementById("mainApp").style.display = "none";
    document.getElementById("simPayMethodsBox").classList.remove("active");
    document.getElementById("simSuccessBox").style.display = "none";
    document.getElementById("simOwnerNameInput").value = "";
    document.getElementById("simStateSelect").value = "";
    document.getElementById("simOperatorSelect").value = "";
    document.getElementById("simOpPriceNote").innerText = "";
    document.getElementById("simOpBonusNote").innerText = "";
    document.getElementById("simPayStartBtn").innerText = "Register & Pay";
    document.getElementById("simPurchasePortal").classList.add("active");
  }

  function exitSimPurchasePortal() {
    pendingSimPurchase = null;
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginPhoneInput").value = "";
  }

  async function finalizeNewSimActivation(op, ownerName, state, isFree) {
    const generatedPhone = generateUnique10DigitNumber();
    const bonusPlan = await resolveWelcomeBonusPlan(op);
    const newSim = {
      phone: generatedPhone, ownerName, state, operatorId: op.id,
      active: true, freeIssued: isFree, registeredAt: Date.now()
    };

    const regMap = getLocalRegisteredNumbers();
    regMap[generatedPhone] = newSim;
    registeredNumbersCache[generatedPhone] = newSim;
    saveLocalRegisteredNumbers(regMap);
    await dbPut(`registered_numbers/${generatedPhone}`, newSim);

    appendInboxMessage(generatedPhone, {
      sender: `${op.name} SIM Alert`,
      phone: generatedPhone,
      price: isFree ? 0 : op.simPrice,
      days: bonusPlan ? bonusPlan.days : 0,
      networkType: bonusPlan ? bonusPlan.networkType : "4G",
      totalGb: bonusPlan ? bonusPlan.totalGb : 0,
      perDayGb: bonusPlan ? bonusPlan.perDayGb : 0,
      bonusFromOperator: bonusPlan ? op.name : "",
      simActivationNote: `Naya SIM ${generatedPhone} (${ownerName}, ${state}) active ho gaya hai.`,
      rechargedAt: Date.now()
    });

    if (bonusPlan) {
      applyPlanToAccount(generatedPhone, {
        ...bonusPlan,
        kind: "PLAN",
        operatorId: op.id,
        bonusFromOperator: op.name,
        tag: bonusPlan.tag || `WELCOME BONUS • ${op.name.toUpperCase()}`
      });
    }

    pendingSimPurchase = { operatorId: op.id, operatorName: op.name, state, generatedPhone };
    document.getElementById("simPayMethodsBox").classList.remove("active");
    document.getElementById("simSuccessSummary").innerHTML = `
      <b>Operator:</b> ${escapeHtmlText(op.name)} ${isFree ? "(FREE)" : ""}<br/>
      <b>Owner Name:</b> ${escapeHtmlText(ownerName)}<br/>
      <b>State:</b> ${escapeHtmlText(state)}<br/>
      <b>Aapka Auto Number:</b> <span style="font-size:18px;font-weight:900;color:#fde047;">${generatedPhone}</span>
      ${bonusPlan ? `<br/><span style="color:#7dd3fc;font-weight:800;">🎁 Welcome Bonus Applied: ₹${bonusPlan.price} (${bonusPlan.days} Days)</span>` : ""}
    `;
    document.getElementById("simSuccessBox").style.display = "block";
  }

  async function startSimRegistrationPayment() {
    const opId = document.getElementById("simOperatorSelect").value;
    const ownerName = document.getElementById("simOwnerNameInput").value.trim();
    const state = document.getElementById("simStateSelect").value;
    if (!opId) return alert("Pehle Operator chunein.");
    if (!ownerName || ownerName.length < 2) return alert("Owner Name daalein.");
    if (!state) return alert("State chunein.");

    const op = getOperatorObj(opId);
    if (isOperatorFreeSim(op)) {
      document.getElementById("simPayMethodsBox").classList.remove("active");
      const btn = document.getElementById("simPayStartBtn");
      btn.disabled = true; btn.innerText = "Number Generate Ho Raha Hai...";
      await finalizeNewSimActivation(op, ownerName, state, true);
      btn.disabled = false; btn.innerText = "Done (Free Number Lein)";
      return;
    }

    pendingSimPurchase = {
      operatorId: op.id, operatorName: op.name, upiId: op.upiId, payeeName: op.payeeName,
      ownerName, state, price: Number(op.simPrice), sessionId: createSessionRef()
    };
    document.getElementById("simPayAmtTitle").innerText = `₹${op.simPrice} (${op.name}) SIM Payment — UPI`;
    document.getElementById("simPayMethodsBox").classList.add("active");
  }

  function buildSimPurchaseUpiQuery(refId) {
    const amt = Number(pendingSimPurchase.price).toFixed(2);
    return `pa=${encodeURIComponent(pendingSimPurchase.upiId)}&pn=${encodeURIComponent(pendingSimPurchase.payeeName)}&am=${amt}&mam=${amt}&tr=${encodeURIComponent(refId)}&tn=${encodeURIComponent("New SIM " + refId)}&cu=INR`;
  }

  function openSimUpiAppDirect(appKey) {
    if (!pendingSimPurchase) return;
    const isMobile = /Android|iPhone|iPad|iPod/i.test(navigator.userAgent);
    if (!isMobile) { document.getElementById("simAppNotInstalledAlert").style.display = "block"; return; }
    const q = buildSimPurchaseUpiQuery(pendingSimPurchase.sessionId);
    const urls = { phonepe: `phonepe://pay?${q}`, paytm: `paytmmp://pay?${q}`, gpay: `tez://upi/pay?${q}`, navi: `navi://upi/pay?${q}` };
    window.location.href = urls[appKey] || `upi://pay?${q}`;
  }

  function openSimPurchaseQrModal() {
    if (!pendingSimPurchase) return;
    selectedProofFile = null;
    document.getElementById("fqrAmount").innerHTML = formatRupeeHtml(pendingSimPurchase.price);
    document.getElementById("fqrCardAmt").innerHTML = formatRupeeHtml(pendingSimPurchase.price);
    document.getElementById("fqrPayingFor").innerText = `${pendingSimPurchase.operatorName} New SIM (${pendingSimPurchase.ownerName})`;
    document.getElementById("fqrPoweredLabel").innerText = `Powered by ${pendingSimPurchase.upiId}`;
    renderSharpScannableQr(`upi://pay?${buildSimPurchaseUpiQuery(pendingSimPurchase.sessionId)}`);
    document.getElementById("qrScreenshotBox").classList.remove("active");
    document.getElementById("fullQrModal").classList.add("active");
  }

  function openSimProofDirectly() { openSimPurchaseQrModal(); revealScreenshotInsideQr(); }

  function loginWithNewlyPurchasedSim() {
    if (!pendingSimPurchase || !pendingSimPurchase.generatedPhone) return;
    const { generatedPhone: ph, state, operatorId: opId } = pendingSimPurchase;
    pendingSimPurchase = null;
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginOperatorSelect").value = opId;
    document.getElementById("loginStateSelect").value = state;
    document.getElementById("loginPhoneInput").value = ph;
    loginWithPhone();
  }

  async function loginWithPhone() {
    const selectedOpId = document.getElementById("loginOperatorSelect").value;
    const selectedState = document.getElementById("loginStateSelect").value;
    const ph = document.getElementById("loginPhoneInput").value.replace(/\D/g, "");
    if (ph === SIM_PORTAL_TRIGGER_PHONE) return openSimPurchasePortal();
    if (!/^\d{10}$/.test(ph)) return alert("10-digit sahi phone number daalein.");

    if (ph === VIP_PHONE) {
      localStorage.setItem("logged_in_phone", ph);
      localStorage.setItem("logged_in_state", selectedState || "Uttar Pradesh");
      localStorage.setItem("logged_in_op", selectedOpId || operatorsCache[0]?.id || "jio");
      return activateSession(ph, selectedState || "Uttar Pradesh", selectedOpId || operatorsCache[0]?.id || "jio");
    }

    const remoteSim = await dbGet(`registered_numbers/${ph}`);
    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    if (remoteSim && remoteSim.active) {
      regMap[ph] = remoteSim;
      registeredNumbersCache[ph] = remoteSim;
      saveLocalRegisteredNumbers(regMap);
    }

    const simRecord = regMap[ph];
    if (!simRecord || !simRecord.active) return alert(`Yeh number (${ph}) active nahi hai. 9696898751 se naya SIM lein.`);
    if (!selectedOpId) return alert("Login karne ke liye Operator select karein.");
    if ((simRecord.operatorId || "jio") !== selectedOpId) return alert(`Operator match nahi hua!`);
    if (!selectedState) return alert("Apna State select karein.");
    if (simRecord.state && simRecord.state !== "ANY" && simRecord.state !== selectedState) return alert(`State match nahi hua!`);

    localStorage.setItem("logged_in_phone", ph);
    localStorage.setItem("logged_in_state", selectedState);
    localStorage.setItem("logged_in_op", selectedOpId);
    await activateSession(ph, selectedState, selectedOpId);
  }

  function logoutUser() {
    localStorage.removeItem("logged_in_phone");
    localStorage.removeItem("logged_in_state");
    localStorage.removeItem("logged_in_op");
    currentUserPhone = null;
    document.getElementById("mainApp").style.display = "none";
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginPhoneInput").value = "";
  }

  async function activateSession(phone, state = "", opId = "jio") {
    currentUserPhone = phone;
    currentOperatorId = opId;
    adminSelectedOperatorId = opId;
    await hydrateUserAccessFromRemote(phone);

    const isVip = phone === VIP_PHONE;
    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    currentUserOwnerName = isVip ? "VIP Admin" : (regMap[phone]?.ownerName || "Active User");
    const opObj = getOperatorObj(opId);

    // Ensure Welcome Bonus free recharge is auto-applied on login if operator configured it
    if (!isVip && opObj && opObj.welcomeBonusPlanId) {
      const curAcc = getUserAccountData();
      if (!curAcc.welcomeBonusApplied && !curAcc.lastPlan && !hasActiveBasePlanForAccount(curAcc)) {
        const bonusPlan = await resolveWelcomeBonusPlan(opObj);
        if (bonusPlan) {
          applyPlanToAccount(phone, {
            ...bonusPlan,
            kind: "PLAN",
            operatorId: opObj.id,
            bonusFromOperator: opObj.name,
            tag: bonusPlan.tag || `WELCOME BONUS • ${opObj.name.toUpperCase()}`
          });
        }
      }
    }

    processUpcomingQueueIfExpired();

    document.getElementById("loginScreen").style.display = "none";
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("mainApp").style.display = "block";
    document.getElementById("topOperatorTitle").innerText = opObj.name;

    const badge = document.getElementById("userBadge");
    badge.innerText = isVip ? `VIP ${phone}` : `${opObj.name} • ${phone}`;
    badge.className = isVip ? "user-pill vip-pill" : "user-pill";
    document.getElementById("userOwnerNameSub").innerText = `👤 ${currentUserOwnerName}`;
    document.getElementById("userSmsTargetSub").innerText = `💬 SMS: ${phone}`;
    document.getElementById("activeSmsTargetBadge").innerText = `💬 SMS Number: ${phone}`;

    document.getElementById("vipPlanManager").style.display = isVip ? "block" : "none";
    document.getElementById("vipFreeOfferCreator").style.display = isVip ? "block" : "none";
    document.getElementById("plansOperatorHeader").innerText = `${opObj.name} Recharge Plans`;

    populateOperatorDropdowns();
    populateBogoNumbersList();
    renderVipActiveNumbersList();
    refreshUserBogoBanner();
    renderPlans();
    renderDataPacks();
    refreshModuleLocks();
    renderMyPlanTab();
    renderMessageBox();
    switchMainTab("calendar");
  }

  function switchMainTab(tabName) {
    ["calendar", "weather", "game", "recharge", "myplan", "message"].forEach(t => {
      document.getElementById("tab" + t.charAt(0).toUpperCase() + t.slice(1)).classList.toggle("active", tabName === t);
      document.getElementById("view" + t.charAt(0).toUpperCase() + t.slice(1)).classList.toggle("active-view", tabName === t);
    });
    if (currentUserPhone) { refreshModuleLocks(); refreshUserBogoBanner(); renderMessageBox(); }
    if (tabName === "myplan") renderMyPlanTab();
  }

  function switchVipCreatorMode(mode) {
    document.getElementById("vipModePlanBtn").classList.toggle("active", mode === "PLAN");
    document.getElementById("vipModeDpBtn").classList.toggle("active", mode === "DATAPACK");
    document.getElementById("vipModeOpBtn").classList.toggle("active", mode === "OPERATOR");
    document.getElementById("vipModeListBtn").classList.toggle("active", mode === "LIST");
    document.getElementById("vipRegularPlanForm").style.display = mode === "PLAN" ? "block" : "none";
    document.getElementById("vipDataPackForm").style.display = mode === "DATAPACK" ? "block" : "none";
    document.getElementById("vipOperatorForm").style.display = mode === "OPERATOR" ? "block" : "none";
    document.getElementById("vipActiveListPanel").style.display = mode === "LIST" ? "block" : "none";
    if (mode === "LIST") renderVipActiveNumbersList();
    if (mode === "PLAN") populateBogoNumbersList();
    if (mode === "OPERATOR") { populateWelcomeBonusDropdown(); renderOperatorsAdminList(); }
  }

  function onPlanNetworkTypeChange() {
    const is5g = document.getElementById("planNetworkInput").value === "5G";
    document.getElementById("plan4gDataFields").style.display = is5g ? "none" : "block";
    document.getElementById("plan5gUnlimitedNote").style.display = is5g ? "block" : "none";
  }

  function switchRechargeCategory(cat) {
    document.getElementById("subTabPlansBtn").classList.toggle("active", cat === "PLAN");
    document.getElementById("subTabDataPacksBtn").classList.toggle("active", cat === "DATAPACK");
    document.getElementById("regularPlansWrapper").style.display = cat === "PLAN" ? "block" : "none";
    document.getElementById("dataPacksWrapper").style.display = cat === "DATAPACK" ? "block" : "none";
  }

  function benefitText(code) {
    if (code === "CALENDAR_ONLY") return "Calendar Open";
    if (code === "WEATHER_ONLY") return "7-Day Weather Open";
    if (code === "GAME_ONLY") return "Bloxorz + Arrow Games Open";
    if (code === "ALL") return "Calendar + Weather + Games Open";
    if (code === "DATA_ADDON") return "Data Add-on Pack Open";
    return "Calendar + Weather Open";
  }

  function resetPlanForm() {
    document.getElementById("editPlanId").value = "";
    document.getElementById("planPriceInput").value = "";
    document.getElementById("planValidityInput").value = "";
    document.getElementById("planTotalGbInput").value = "";
    document.getElementById("planPerDayGbInput").value = "";
    document.getElementById("planNetworkInput").value = "4G";
    onPlanNetworkTypeChange();
    document.getElementById("savePlanBtn").innerText = "Plan Save & Sync";
    document.getElementById("cancelEditBtn").style.display = "none";
  }

  function startEditPlan(planId) {
    const opId = adminSelectedOperatorId;
    const plan = getPlansForOp(opId).find(p => p.id === planId);
    if (!plan) return;
    switchVipCreatorMode("PLAN");
    document.getElementById("editPlanId").value = plan.id;
    document.getElementById("planPriceInput").value = plan.price;
    document.getElementById("planValidityInput").value = plan.days;
    document.getElementById("planBenefitInput").value = plan.benefit || "ALL";
    document.getElementById("planNetworkInput").value = plan.networkType || "4G";
    onPlanNetworkTypeChange();
    document.getElementById("planTotalGbInput").value = plan.totalGb || 0;
    document.getElementById("planPerDayGbInput").value = plan.perDayGb || 0;
    document.getElementById("savePlanBtn").innerText = "Update Plan";
    document.getElementById("cancelEditBtn").style.display = "block";
    document.getElementById("vipPlanManager").scrollIntoView({ behavior: "smooth" });
  }

  function renderPlans() {
    const opId = isVipUser() ? adminSelectedOperatorId : currentOperatorId;
    const plans = getPlansForOp(opId);
    const list = document.getElementById("plansList");
    list.innerHTML = "";
    plans.forEach(p => {
      const is5g = p.networkType === "5G";
      const card = document.createElement("div");
      card.className = "plan-card-row";
      card.innerHTML = `
        <div class="plan-top-strip">
          <span class="plan-tag-pill">${p.tag || benefitText(p.benefit)}</span>
          <span class="plan-net-badge ${is5g ? "" : "net-4g"}">${is5g ? "TRUE 5G" : "4G"}</span>
        </div>
        <div class="plan-main-line">
          <div class="plan-price-big">${formatRupeeHtml(p.price)}</div>
          <div class="plan-specs-group">
            <div class="plan-spec-col"><div class="plan-spec-lbl">Validity</div><div class="plan-spec-val">${p.days} Days</div></div>
            <div class="plan-spec-col"><div class="plan-spec-lbl">Data</div><div class="plan-spec-val">${is5g ? "Unlimited" : (p.perDayGb + " GB/Day")}</div></div>
          </div>
          <button class="buy-pill-btn" onclick="onBuyPlanClick('${p.id}', 'PLAN')">Buy</button>
        </div>
        <div class="plan-sub-footer"><span>${benefitText(p.benefit)}</span><span>${is5g ? "Unlimited 5G" : p.totalGb + " GB Total"}</span></div>
        ${isVipUser() ? `<div class="vip-card-controls"><button class="btn-sm btn-edit" onclick="startEditPlan('${p.id}')">✏️ Edit</button><button class="btn-sm btn-del" onclick="deleteVipPlan('${p.id}')">🗑️ Delete</button></div>` : ""}
      `;
      list.appendChild(card);
    });
  }

  function resetDpForm() {
    document.getElementById("editDpId").value = "";
    document.getElementById("dpPriceInput").value = "";
    document.getElementById("dpValidityInput").value = "";
    document.getElementById("dpTotalGbInput").value = "";
    document.getElementById("dpPerDayGbInput").value = "";
    document.getElementById("saveDpBtn").innerText = "Data Pack Save & Sync";
    document.getElementById("cancelDpEditBtn").style.display = "none";
  }

  function startEditDataPack(dpId) {
    const dp = getDataPacksForOp(adminSelectedOperatorId).find(x => x.id === dpId);
    if (!dp) return;
    switchVipCreatorMode("DATAPACK");
    document.getElementById("editDpId").value = dp.id;
    document.getElementById("dpPriceInput").value = dp.price;
    document.getElementById("dpValidityInput").value = dp.days;
    document.getElementById("dpTotalGbInput").value = dp.totalGb;
    document.getElementById("dpPerDayGbInput").value = dp.perDayGb;
    document.getElementById("saveDpBtn").innerText = "Update Data Pack";
    document.getElementById("cancelDpEditBtn").style.display = "block";
  }

  function renderDataPacks() {
    const opId = isVipUser() ? adminSelectedOperatorId : currentOperatorId;
    const packs = getDataPacksForOp(opId);
    const list = document.getElementById("dataPacksList");
    list.innerHTML = "";
    packs.forEach(dp => {
      const card = document.createElement("div");
      card.className = "plan-card-row";
      card.innerHTML = `
        <div class="plan-top-strip"><span class="plan-tag-pill plan-tag-datapack">${dp.tag}</span><span class="plan-net-badge net-4g">ADD-ON</span></div>
        <div class="plan-main-line">
          <div class="plan-price-big">${formatRupeeHtml(dp.price)}</div>
          <div class="plan-specs-group">
            <div class="plan-spec-col"><div class="plan-spec-lbl">Validity</div><div class="plan-spec-val">${dp.days} Days</div></div>
            <div class="plan-spec-col"><div class="plan-spec-lbl">Data</div><div class="plan-spec-val">${dp.totalGb} GB</div></div>
          </div>
          <button class="buy-pill-btn" onclick="onBuyPlanClick('${dp.id}', 'DATAPACK')">Buy</button>
        </div>
        ${isVipUser() ? `<div class="vip-card-controls"><button class="btn-sm btn-edit" onclick="startEditDataPack('${dp.id}')">✏️ Edit</button><button class="btn-sm btn-del" onclick="deleteVipDataPack('${dp.id}')">🗑️ Delete</button></div>` : ""}`;
      list.appendChild(card);
    });
  }

  async function saveVipPlan() {
    const editId = document.getElementById("editPlanId").value;
    const price = parseInt(document.getElementById("planPriceInput").value, 10);
    const days = parseInt(document.getElementById("planValidityInput").value, 10);
    const benefit = document.getElementById("planBenefitInput").value;
    const networkType = document.getElementById("planNetworkInput").value;
    const totalGb = networkType === "5G" ? 0 : parseFloat(document.getElementById("planTotalGbInput").value || "0");
    const perDayGb = networkType === "5G" ? 2 : parseFloat(document.getElementById("planPerDayGbInput").value || "0");
    if (!price || !days) return alert("Price aur Validity daalein.");
    const opId = adminSelectedOperatorId;
    const list = [...getPlansForOp(opId)];
    const tag = `${networkType} • ${benefitText(benefit).toUpperCase()}`;

    if (editId) {
      const idx = list.findIndex(x => x.id === editId);
      if (idx >= 0) list[idx] = { ...list[idx], price, days, benefit, networkType, totalGb, perDayGb, tag };
    } else {
      list.push({ id: "plan_" + Date.now(), kind: "PLAN", price, days, benefit, networkType, totalGb, perDayGb, tag });
    }
    plansByOp[opId] = list;
    localStorage.setItem(`plans_op_${opId}`, JSON.stringify(list));
    await dbPut(`op_plans/${opId}`, list);
    resetPlanForm();
    populateWelcomeBonusDropdown();
    renderOperatorsAdminList();
    renderPlans();
  }

  async function deleteVipPlan(id) {
    const opId = adminSelectedOperatorId;
    plansByOp[opId] = getPlansForOp(opId).filter(x => x.id !== id);
    localStorage.setItem(`plans_op_${opId}`, JSON.stringify(plansByOp[opId]));
    await dbPut(`op_plans/${opId}`, plansByOp[opId]);
    populateWelcomeBonusDropdown();
    renderOperatorsAdminList();
    renderPlans();
  }

  async function saveVipDataPack() {
    const editId = document.getElementById("editDpId").value;
    const price = parseInt(document.getElementById("dpPriceInput").value, 10);
    const days = parseInt(document.getElementById("dpValidityInput").value, 10);
    const totalGb = parseFloat(document.getElementById("dpTotalGbInput").value || "0");
    const perDayGb = parseFloat(document.getElementById("dpPerDayGbInput").value || "0");
    if (!price || !days || !totalGb) return alert("Data pack details daalein.");
    const opId = adminSelectedOperatorId;
    const list = [...getDataPacksForOp(opId)];
    const tag = `DATA PACK • ${totalGb} GB`;

    if (editId) {
      const idx = list.findIndex(x => x.id === editId);
      if (idx >= 0) list[idx] = { ...list[idx], price, days, totalGb, perDayGb: perDayGb || totalGb, tag };
    } else {
      list.push({ id: "dp_" + Date.now(), kind: "DATAPACK", price, days, benefit: "DATA_ADDON", networkType: "4G", totalGb, perDayGb: perDayGb || totalGb, tag });
    }
    dataPacksByOp[opId] = list;
    localStorage.setItem(`dp_op_${opId}`, JSON.stringify(list));
    await dbPut(`op_datapacks/${opId}`, list);
    resetDpForm();
    renderDataPacks();
  }

  async function deleteVipDataPack(id) {
    const opId = adminSelectedOperatorId;
    dataPacksByOp[opId] = getDataPacksForOp(opId).filter(x => x.id !== id);
    localStorage.setItem(`dp_op_${opId}`, JSON.stringify(dataPacksByOp[opId]));
    await dbPut(`op_datapacks/${opId}`, dataPacksByOp[opId]);
    renderDataPacks();
  }

  function createSessionRef() { return `RECH${Date.now().toString().slice(-4)}${Math.floor(10000 + Math.random() * 90000)}`; }

  function onBuyPlanClick(planId, kind = "PLAN") {
    const opId = isVipUser() ? adminSelectedOperatorId : currentOperatorId;
    const list = kind === "DATAPACK" ? getDataPacksForOp(opId) : getPlansForOp(opId);
    const plan = list.find(p => p.id === planId);
    if (!plan) return;
    openPlanDetailsSheet({ ...plan, kind, operatorId: opId });
  }

  function openPlanDetailsSheet(plan) {
    const opId = plan.operatorId || (isVipUser() ? adminSelectedOperatorId : currentOperatorId);
    selectedPlan = { ...plan, kind: plan.kind || "PLAN", operatorId: opId };
    activeSessionId = createSessionRef();
    const op = getOperatorObj(opId);
    document.getElementById("dsTopPhone").innerText = `${currentUserPhone} (${op.name})`;
    document.getElementById("dsPrice").innerHTML = formatRupeeHtml(selectedPlan.price);
    document.getElementById("dsBadge").innerText = selectedPlan.tag || (selectedPlan.kind === "DATAPACK" ? "DATA PACK" : "PLAN");
    document.getElementById("dsNetworkBadge").innerText = selectedPlan.networkType === "5G" ? "TRUE 5G" : "4G";
    const dataText = selectedPlan.networkType === "5G"
      ? "Unlimited 5G"
      : `${selectedPlan.totalGb || (selectedPlan.perDayGb || 1) * (selectedPlan.days || 1)} GB (${selectedPlan.perDayGb || 1} GB/Day)`;
    document.getElementById("dsGridContainer").innerHTML = `
      <div class="ds-cell lbl">Operator</div><div class="ds-cell val">${escapeHtmlText(op.name)}</div>
      <div class="ds-cell lbl">Validity</div><div class="ds-cell val">${selectedPlan.days} Days</div>
      <div class="ds-cell lbl">Data</div><div class="ds-cell val">${dataText}</div>
      <div class="ds-cell lbl">UPI Receiver</div><div class="ds-cell val">${escapeHtmlText(op.payeeName)} (${escapeHtmlText(op.upiId)})</div>
    `;
    const btn = document.getElementById("dsPayBtn");
    btn.innerHTML = `Pay ${formatRupeeHtml(selectedPlan.price)}`;
    const blockedDp = selectedPlan.kind === "DATAPACK" && !hasActiveBasePlanForDataPack();
    document.getElementById("noActivePlanDataPackWarning").style.display = blockedDp ? "block" : "none";
    btn.disabled = blockedDp;
    document.getElementById("plansListSection").style.display = "none";
    document.getElementById("planDetailsSheet").classList.add("active");
    document.getElementById("payMethodsBox").classList.remove("active");
  }

  function repeatPlanFromMyPlan(planId) {
    const opId = currentOperatorId;
    const plans = getPlansForOp(opId);
    const cur = getUserAccountData();
    const prev = cur.lastPlan || cur.activePlanRecord;

    let matched =
      (planId && plans.find(p => p.id === planId)) ||
      (prev && plans.find(p => p.price === prev.price && p.days === prev.days)) ||
      prev ||
      plans[0] ||
      DEFAULT_PLANS[0];

    switchMainTab("recharge");
    switchRechargeCategory("PLAN");
    openPlanDetailsSheet({ ...matched, kind: "PLAN", operatorId: opId });
  }

  function backToPlansList() {
    document.getElementById("planDetailsSheet").classList.remove("active");
    document.getElementById("payMethodsBox").classList.remove("active");
    document.getElementById("plansListSection").style.display = "block";
  }

  function openPayMethodsAfterPayClick() { document.getElementById("payMethodsBox").classList.add("active"); }

  function buildUpiQuery(refId) {
    const op = getOperatorObj(selectedPlan.operatorId || currentOperatorId);
    const amt = Number(selectedPlan.price).toFixed(2);
    return `pa=${encodeURIComponent(op.upiId)}&pn=${encodeURIComponent(op.payeeName)}&am=${amt}&mam=${amt}&tr=${encodeURIComponent(refId)}&tn=${encodeURIComponent("Recharge " + currentUserPhone)}&cu=INR`;
  }

  function openUpiAppDirect(appKey) {
    const q = buildUpiQuery(activeSessionId);
    const urls = { phonepe: `phonepe://pay?${q}`, paytm: `paytmmp://pay?${q}`, gpay: `tez://upi/pay?${q}`, navi: `navi://upi/pay?${q}` };
    window.location.href = urls[appKey] || `upi://pay?${q}`;
  }

  function renderSharpScannableQr(text) {
    const host = document.getElementById("realQrCodeContainer");
    host.innerHTML = "";
    new QRCode(host, { text, width: 316, height: 316, colorDark: "#000000", colorLight: "#ffffff", correctLevel: QRCode.CorrectLevel.H });
  }

  function openFullScreenQr() {
    const op = getOperatorObj(selectedPlan.operatorId || currentOperatorId);
    selectedProofFile = null;
    document.getElementById("fqrAmount").innerHTML = formatRupeeHtml(selectedPlan.price);
    document.getElementById("fqrCardAmt").innerHTML = formatRupeeHtml(selectedPlan.price);
    document.getElementById("fqrPayingFor").innerText = `${currentUserPhone} (${op.name})`;
    document.getElementById("fqrPoweredLabel").innerText = `Powered by ${op.upiId}`;
    renderSharpScannableQr(`upi://pay?${buildUpiQuery(activeSessionId)}`);
    document.getElementById("qrScreenshotBox").classList.remove("active");
    document.getElementById("fullQrModal").classList.add("active");
  }

  function closeFullScreenQr() { document.getElementById("fullQrModal").classList.remove("active"); }
  function revealScreenshotInsideQr() {
    document.getElementById("qrSsPhoneLabel").innerText = pendingSimPurchase ? `${pendingSimPurchase.operatorName} New SIM` : currentUserPhone;
    document.getElementById("qrSsOrderLabel").innerText = pendingSimPurchase ? pendingSimPurchase.sessionId : activeSessionId;
    document.getElementById("qrScreenshotBox").classList.add("active");
  }
  function triggerCameraCapture() { document.getElementById("ssCameraInput").click(); }
  function triggerGalleryPick() { document.getElementById("ssInput").click(); }
  function onScreenshotChange(ev) {
    const f = ev.target.files[0];
    selectedProofFile = f || null;
    if (!f) return;
    const r = new FileReader();
    r.onload = e => {
      document.getElementById("ssPreview").src = e.target.result;
      document.getElementById("ssPreview").style.display = "block";
      document.getElementById("verifySsBtn").disabled = false;
    };
    r.readAsDataURL(f);
  }

  async function verifyScreenshotAndUnlock() {
    if (!selectedProofFile) return;
    const op = getOperatorObj(pendingSimPurchase ? pendingSimPurchase.operatorId : (selectedPlan.operatorId || currentOperatorId));
    const targetAmt = pendingSimPurchase ? pendingSimPurchase.price : selectedPlan.price;
    const btn = document.getElementById("verifySsBtn");
    const rep = document.getElementById("ssReport");
    btn.disabled = true; btn.innerText = "Verifying...";
    rep.style.display = "block";

    try {
      const ocr = await Tesseract.recognize(selectedProofFile, "eng");
      const raw = (ocr.data.text || "").toUpperCase();
      const amountOk = new RegExp(`(?:₹|RS\\.?|INR|\\s)${targetAmt}(?:\\.00)?(?:\\s|$|[^0-9])`).test(raw);
      const statusOk = /(PAID|SUCCESS|COMPLETED)/.test(raw) && !/(FAILED|DECLINED|PENDING)/.test(raw);
      if (!amountOk || !statusOk) {
        rep.innerHTML = `<div class="fail">❌ ₹${targetAmt} payment success match nahi hua.</div>`;
        btn.disabled = false; btn.innerText = "Verify & Activate";
        return;
      }

      closeFullScreenQr();
      if (pendingSimPurchase) {
        await finalizeNewSimActivation(op, pendingSimPurchase.ownerName, pendingSimPurchase.state, false);
        btn.disabled = false; btn.innerText = "Verify & Activate";
        return;
      }

      const bogo = getActiveBogoOfferForCurrentUser();
      const gotBogoFree = Boolean(bogo && selectedPlan.kind !== "DATAPACK");
      const rec = { ...selectedPlan, type: "SUCCESS", phone: currentUserPhone, rechargedAt: Date.now(), gotBogoFree };
      pendingConfirmationPayload = { record: rec, bogoOffer: gotBogoFree ? bogo : null };
      const card = document.getElementById("paymentResultCard");
      card.className = "result-card-view result-card-success active";
      document.getElementById("resMessagePreview").innerHTML = `<div class="res-title-green">Recharge Successful !</div><div>₹${rec.price} (${rec.days} Days)</div>`;
      btn.disabled = false; btn.innerText = "Verify & Activate";
    } catch (e) {
      btn.disabled = false; btn.innerText = "Verify & Activate";
      rep.innerHTML = `<div class="fail">Error verifying screenshot.</div>`;
    }
  }

  async function onConfirmResultAction() {
    if (!pendingConfirmationPayload) return;
    const { record, bogoOffer } = pendingConfirmationPayload;
    pendingConfirmationPayload = null;
    const now = Date.now();
    const cur = getUserAccountData();

    if (record.kind === "DATAPACK") {
      const tMb = Math.round((record.totalGb || 0) * MB_PER_GB);
      cur.activeDataPack = { id: record.id, price: record.price, days: record.days, totalGb: record.totalGb, perDayGb: record.perDayGb, totalRemainingMb: tMb, todayRemainingMb: Math.min(tMb, Math.round((record.perDayGb || 1) * MB_PER_GB)), lastResetDate: getTodayDateKey(), expiresAt: now + record.days * 86400000 };
      saveUserAccountData(cur);
      appendInboxMessage(currentUserPhone, {
        sender: `${getOperatorObj(record.operatorId || currentOperatorId).name} Data Pack`,
        phone: currentUserPhone,
        price: record.price,
        days: record.days,
        totalGb: record.totalGb,
        isDataPack: true,
        rechargedAt: now
      });
    } else {
      // Queue as UPCOMING if user already has an active base plan
      if (hasActiveBasePlanForAccount(cur)) {
        cur.upcomingPlan = { ...record, kind: "PLAN", queuedAt: now };
        saveUserAccountData(cur);
        appendInboxMessage(currentUserPhone, {
          sender: `${getOperatorObj(record.operatorId || currentOperatorId).name} Prepaid`,
          phone: currentUserPhone,
          price: record.price,
          days: record.days,
          networkType: record.networkType,
          totalGb: record.totalGb,
          perDayGb: record.perDayGb,
          benefit: record.benefit,
          simActivationNote: `Upcoming Plan ₹${record.price} (${record.days} Days) queue ho gaya hai. Current plan expire hone par ye apne aap active hoga aur iske din tabhi se shuru honge.`,
          rechargedAt: now
        });
      } else {
        applyPlanToAccount(currentUserPhone, record);
      }

      if (bogoOffer) {
        const updated = getUserAccountData();
        updated.upcomingPlan = { ...record, queuedAt: now, freeFromBogo: true };
        saveUserAccountData(updated);
        bogoOffer.used = true;
        bogoOffersCache[currentUserPhone] = bogoOffer;
        localStorage.setItem("bogo_offers_v1", JSON.stringify(bogoOffersCache));
        await dbPut(`bogo_offers/${currentUserPhone}`, bogoOffer);
      }
    }
    document.getElementById("paymentResultCard").classList.remove("active");
    backToPlansList();
    refreshUserBogoBanner();
    refreshModuleLocks();
    switchMainTab("myplan");
  }

  function getActiveGlobalFreeOffer() { return (liveFreeOfferCache && Date.now() < liveFreeOfferCache.expiresAt) ? liveFreeOfferCache : null; }
  async function publishGlobalFreeOffer() {
    const name = document.getElementById("freeOfferNameInput").value.trim();
    const days = parseInt(document.getElementById("freeOfferDaysInput").value, 10);
    const scope = document.getElementById("freeOfferScopeInput").value;
    if (!name || !days) return alert("Naam aur days daalein.");
    liveFreeOfferCache = { id: "free_" + Date.now(), name, days, scope, expiresAt: Date.now() + days * 86400000 };
    await dbPut("free_offer", liveFreeOfferCache);
    refreshModuleLocks(); renderMyPlanTab();
  }
  async function removeGlobalFreeOfferByVip() { liveFreeOfferCache = null; await dbPut("free_offer", null); refreshModuleLocks(); renderMyPlanTab(); }

  function getEffectiveAccess() {
    if (isVipUser()) return { calActive: true, weaActive: true, gameActive: true };
    const now = Date.now();
    const cur = getUserAccountData();
    const ds = getCombinedDataStatus(cur);
    const hasPaid = hasActiveBasePlanForAccount(cur);
    const mbExhausted = hasPaid && !ds.isUnlimited && ds.totalUsableTodayMb <= 0;
    const free = getActiveGlobalFreeOffer();
    return {
      calActive: (free && ["ALL", "BOTH", "CALENDAR_ONLY"].includes(free.scope)) || (hasPaid && now < cur.calendarUntil && !mbExhausted),
      weaActive: (free && ["ALL", "BOTH", "WEATHER_ONLY"].includes(free.scope)) || (hasPaid && now < cur.weatherUntil && !mbExhausted),
      gameActive: (free && ["ALL", "GAME_ONLY"].includes(free.scope)) || (hasPaid && now < cur.gameUntil && !mbExhausted)
    };
  }

  function refreshModuleLocks() {
    const acc = getEffectiveAccess();
    document.getElementById("calendarLock").classList.toggle("active", !acc.calActive);
    document.getElementById("weatherLock").classList.toggle("active", !acc.weaActive);
    document.getElementById("gameLock").classList.toggle("active", !acc.gameActive);
  }

  function renderMyPlanTab() {
    consumePerMinuteMbTick();
    processUpcomingQueueIfExpired();

    const wrap = document.getElementById("myPlanContent");
    const cur = getUserAccountData();
    const opName = getOperatorObj(currentOperatorId).name;

    if (isVipUser()) {
      wrap.innerHTML = `<div class="myplan-card"><div class="myplan-top"><div class="myplan-big-days">VIP Unlimited</div></div></div>`;
      return;
    }

    const hasBasePlan = hasActiveBasePlanForAccount(cur);
    if (!hasBasePlan) {
      const prevPlan = cur.lastPlan || cur.activePlanRecord || getPlansForOp(currentOperatorId)[0] || DEFAULT_PLANS[0];
      const priceVal = prevPlan.price;
      const is5g = prevPlan.networkType === "5G";
      const totalDataLabel = is5g
        ? "Unlimited"
        : `${prevPlan.totalGb || ((prevPlan.perDayGb || 1) * (prevPlan.days || 1))} GB`;
      const dailyDataLabel = is5g
        ? "Unlimited"
        : `${prevPlan.perDayGb || 1} GB/Day`;
      const daysLabel = `${prevPlan.days} Days`;
      const planIdAttr = prevPlan && prevPlan.id ? escapeHtmlText(prevPlan.id) : "";

      wrap.innerHTML = `
        <div class="no-plan-card">
          <div class="no-plan-meta">
            <span class="no-plan-5g">5G</span>
            <span>Mobile prepaid ${escapeHtmlText(currentUserPhone || "")}</span>
          </div>
          <div class="no-plan-title">No active plan</div>
          <div class="no-plan-sub">Please recharge your number before it gets disconnected.</div>
        </div>
        <div class="repeat-plan-card">
          <div class="repeat-plan-heading">Repeat your plan</div>
          <div class="repeat-plan-row">
            <div>
              <div class="repeat-plan-price">
                ${formatRupeeHtml(priceVal)}
                <span class="repeat-info-dot" title="Plan info">i</span>
              </div>
              <div class="repeat-plan-specs">
                <div>Total Data<b>${escapeHtmlText(totalDataLabel)}</b></div>
                <div>Daily Data<b>${escapeHtmlText(dailyDataLabel)}</b></div>
                <div>Validity<b>${escapeHtmlText(daysLabel)}</b></div>
              </div>
            </div>
            <button class="repeat-recharge-btn" onclick="repeatPlanFromMyPlan('${planIdAttr}')">Recharge</button>
          </div>
        </div>
      `;
      return;
    }

    const maxUntil = Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0);
    const ds = getCombinedDataStatus(cur);
    const up = cur.upcomingPlan;
    const upHtml = up ? `
      <div class="upcoming-plan-card">
        <div class="upcoming-plan-card-title">⏳ Upcoming Plan (Queued)</div>
        <div style="font-size:13px;font-weight:700;">₹${up.price} • ${up.days} Days • ${up.networkType === "5G" ? "5G Unlimited" : `${up.totalGb || 0} GB`}</div>
        <div style="font-size:11.5px;color:#334155;margin-top:2px;">Current plan expire hone par ye apne aap active hoga aur iske din tabhi se shuru honge.</div>
      </div>` : "";

    wrap.innerHTML = `
      <div class="myplan-card">
        <div class="myplan-top">
          <div class="myplan-num-row"><div>${escapeHtmlText(opName)} • ${currentUserPhone}</div><span>Active</span></div>
          <div class="myplan-big-days">${Math.max(1, Math.ceil((maxUntil - Date.now()) / 86400000))} Days</div>
        </div>
        <div class="myplan-bottom">
          <div><b>Plan:</b> ₹${cur.lastPlan?.price || 0} ${up ? `<span class="upcoming-badge">+1 Upcoming (₹${up.price})</span>` : ""}</div>
          <div class="data-meter-card">
            <div class="data-meter-top"><span class="data-meter-title">Bacha Hua Data</span><span class="data-meter-big">${ds.isUnlimited ? "Unlimited" : formatMbOrGb(ds.totalUsableTodayMb)}</span></div>
          </div>
          ${upHtml}
        </div>
      </div>`;
  }

  function renderMessageBox() {
    const msgs = JSON.parse(localStorage.getItem(`inbox_messages_${currentUserPhone}`) || "[]");
    document.getElementById("noMessageHint").style.display = msgs.length ? "none" : "block";
    document.getElementById("messageList").innerHTML = msgs.map(m => {
      const timeStr = m.rechargedAt
        ? new Date(m.rechargedAt).toLocaleString("en-IN", { day: "2-digit", month: "short", hour: "2-digit", minute: "2-digit" })
        : "";
      const dataSummary = m.networkType === "5G"
        ? "Unlimited 5G"
        : `${m.totalGb || 0} GB Total${m.perDayGb ? ` (${m.perDayGb} GB/Day)` : ""}`;
      const bodyText = m.simActivationNote
        ? escapeHtmlText(m.simActivationNote)
        : m.isDataPack
          ? `Data Add-on Pack ₹${m.price} (${m.days} Days • ${m.totalGb} GB) number ${escapeHtmlText(m.phone || currentUserPhone)} par active ho gaya hai.`
          : `Recharge ₹${m.price} (${m.days} Days • ${dataSummary}) number ${escapeHtmlText(m.phone || currentUserPhone)} par successful activate ho gaya hai.`;

      return `
        <div class="sms-bubble-card">
          <div class="sms-head">
            <span class="sms-sender">${escapeHtmlText(m.sender || "Prepaid Alert")}</span>
            <span class="sms-time">${escapeHtmlText(timeStr)}</span>
          </div>
          <div class="sms-body">${bodyText}</div>
          <div class="sms-meta">
            <span class="sms-chip">₹${m.price || 0}</span>
            ${m.days ? `<span class="sms-chip">${m.days} Days</span>` : ""}
            ${m.bonusFromOperator ? `<span class="sms-chip">🎁 Bonus: ${escapeHtmlText(m.bonusFromOperator)}</span>` : ""}
            ${m.gotBogoFree ? `<span class="sms-chip">🎁 BOGO Queued</span>` : ""}
          </div>
        </div>`;
    }).join("");
  }

  function renderCalendar() {
    const y = calDate.getFullYear(), m = calDate.getMonth();
    const names = ["January","February","March","April","May","June","July","August","September","October","November","December"];
    document.getElementById("monthYear").innerText = `${names[m]} ${y}`;
    const first = new Date(y, m, 1).getDay(), total = new Date(y, m + 1, 0).getDate(), today = new Date();
    const grid = document.getElementById("daysGrid"); grid.innerHTML = "";
    for (let i = 0; i < first; i++) { const e = document.createElement("div"); e.className = "empty"; grid.appendChild(e); }
    for (let d = 1; d <= total; d++) {
      const cell = document.createElement("div"); cell.innerText = d;
      if (d === today.getDate() && m === today.getMonth() && y === today.getFullYear()) cell.classList.add("today");
      grid.appendChild(cell);
    }
  }
  function changeMonth(s) { calDate.setMonth(calDate.getMonth() + s); renderCalendar(); }

  function populateStates() {
    ["stateSelect", "loginStateSelect", "simStateSelect"].forEach(id => {
      const sel = document.getElementById(id); if (!sel) return;
      Object.keys(INDIA_STATES_PLACES).sort().forEach(st => {
        const opt = document.createElement("option"); opt.value = st; opt.innerText = st; sel.appendChild(opt);
      });
    });
  }
  function onStateChange() {
    const st = document.getElementById("stateSelect").value;
    document.getElementById("placesContainer").style.display = st ? "block" : "none";
    const chips = document.getElementById("placeChips"); chips.innerHTML = "";
    if (!st) return;
    INDIA_STATES_PLACES[st].forEach(p => {
      const b = document.createElement("button"); b.className = "place-chip"; b.innerText = p;
      b.onclick = () => fetch7DayWeather(`${p}, ${st}, India`, p);
      chips.appendChild(b);
    });
  }
  function searchCustomTown() { const q = document.getElementById("customTownInput").value.trim(); if (q) fetch7DayWeather(`${q}, India`, q); }
  async function fetch7DayWeather(q, label) {
    const out = document.getElementById("weatherResult"); out.innerHTML = `<div class="muted">Loading ${label}...</div>`;
    try {
      const g = await (await fetch(`https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(q)}&count=1`)).json();
      if (!g.results?.length) { out.innerHTML = `<div class="fail">Nahi mila.</div>`; return; }
      const loc = g.results[0];
      const w = await (await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${loc.latitude}&longitude=${loc.longitude}&daily=temperature_2m_max,temperature_2m_min&timezone=auto&forecast_days=7`)).json();
      out.innerHTML = w.daily.time.map((t, i) => `<div class="forecast-item"><b>${t}</b><span class="temp-badge">${Math.round(w.daily.temperature_2m_max[i])}° / ${Math.round(w.daily.temperature_2m_min[i])}°</span></div>`).join("");
    } catch (e) { out.innerHTML = `<div class="fail">Error loading weather.</div>`; }
  }

  function switchActiveGame(mode) {
    activeGameMode = mode;
    document.getElementById("selBloxorzGameBtn").classList.toggle("active", mode === "BLOXORZ");
    document.getElementById("selArrowGameBtn").classList.toggle("active", mode === "ARROW");
    document.getElementById("bloxorzGameContainer").style.display = mode === "BLOXORZ" ? "block" : "none";
    document.getElementById("arrowGameContainer").style.display = mode === "ARROW" ? "block" : "none";
  }
  let bxLevel = 1, bxMoves = 0, bxBlock = { r1: 1, c1: 1, r2: 1, c2: 1 }, bxGoal = { r: 4, c: 6 };
  function generateBloxorzLevel(lvl) { bxMoves = 0; bxBlock = { r1: 1, c1: 1, r2: 1, c2: 1 }; document.getElementById("bxLevelNum").innerText = lvl; document.getElementById("bxMovesCount").innerText = 0; document.getElementById("bxWinOverlay").classList.remove("active"); drawBloxorzBoard(); }
  function resetCurrentBloxorzLevel() { generateBloxorzLevel(bxLevel); }
  function regenerateDifferentBloxorzMap() { generateBloxorzLevel(bxLevel); }
  function advanceToNextBloxorzLevel() { bxLevel++; generateBloxorzLevel(bxLevel); }
  function moveBloxorz(dir) {
    if (!getEffectiveAccess().gameActive) return;
    if (dir === "RIGHT") { bxBlock.c1++; bxBlock.c2++; }
    if (dir === "LEFT") { bxBlock.c1--; bxBlock.c2--; }
    if (dir === "UP") { bxBlock.r1--; bxBlock.r2--; }
    if (dir === "DOWN") { bxBlock.r1++; bxBlock.r2++; }
    bxMoves++; document.getElementById("bxMovesCount").innerText = bxMoves;
    if (bxBlock.r1 === bxGoal.r && bxBlock.c1 === bxGoal.c) document.getElementById("bxWinOverlay").classList.add("active");
    drawBloxorzBoard();
  }
  function drawBloxorzBoard() { const c = document.getElementById("bloxorzCanvas"); if (!c) return; const ctx = c.getContext("2d"); ctx.fillStyle = "#b91c1c"; ctx.fillRect(0, 0, c.width, c.height); ctx.fillStyle = "#fff"; ctx.font = "800 22px Inter"; ctx.fillText(`STAGE ${bxLevel} • MOVES ${bxMoves}`, 24, 40); }
  let agLevel = 1;
  function resetCurrentArrowLevel() { drawArrowPuzzleBoard(); }
  function advanceToNextArrowLevel() { agLevel++; document.getElementById("agLevelNum").innerText = agLevel; drawArrowPuzzleBoard(); }
  function showArrowHint() {}
  function drawArrowPuzzleBoard() { const c = document.getElementById("arrowPuzzleCanvas"); if (!c) return; const ctx = c.getContext("2d"); ctx.fillStyle = "#fff"; ctx.fillRect(0, 0, c.width, c.height); ctx.fillStyle = "#0f172a"; ctx.font = "800 28px Inter"; ctx.fillText(`Arrow Level ${agLevel}`, 250, 360); }
</script>
</body>
</html>




















