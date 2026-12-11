<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Calendar, Weather, Arrow Game & Recharge App</title>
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
    .phone-input, .select-box, .text-input { width: 100%; padding: 11px 12px; border-radius: 10px; border: 1px solid #475569; background: #1e293b; color: #fff; font-size: 14px; font-weight: 600; margin-top: 8px; }
    .login-hint-box { margin-top: 12px; padding: 10px 12px; border-radius: 10px; background: rgba(56,189,248,0.08); border: 1px solid rgba(56,189,248,0.28); font-size: 12px; color: #cbd5e1; line-height: 1.5; }
    .sim-portal-card { display: none; background: #0f172a; border: 1.5px solid #38bdf8; border-radius: 16px; padding: 18px; }
    .sim-portal-card.active { display: block; }
    .sim-badge-pill { display: inline-block; background: rgba(34,197,94,0.16); color: #4ade80; border: 1px solid #22c55e; font-size: 11px; font-weight: 800; padding: 4px 10px; border-radius: 999px; margin-bottom: 8px; }

    /* Top Bar & 6 Tabs in One Line */
    .topbar { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding-bottom: 10px; margin-bottom: 10px; border-bottom: 1px solid #334155; }
    .topbar h2 { font-size: 18px; color: #38bdf8; }
    .live-dot { display: inline-block; width: 8px; height: 8px; border-radius: 50%; background: #22c55e; margin-right: 4px; box-shadow: 0 0 8px #22c55e; }
    .user-identity-wrap { display: flex; flex-direction: column; align-items: flex-end; max-width: 195px; }
    .user-pill { font-size: 11.5px; font-weight: 800; padding: 4px 10px; border-radius: 20px; background: rgba(56,189,248,0.15); color: #38bdf8; border: 1px solid #38bdf8; }
    .vip-pill { background: rgba(250,204,21,0.18); color: #facc15; border-color: #facc15; }
    .user-owner-sub { font-size: 10.5px; font-weight: 700; color: #e2e8f0; margin-top: 3px; padding-right: 2px; text-align: right; word-break: break-all; }
    .user-gmail-sub { font-size: 10px; font-weight: 700; color: #7dd3fc; margin-top: 1px; padding-right: 2px; text-align: right; word-break: break-all; }
    .btn-mini { padding: 6px 10px; border-radius: 8px; border: 1px solid #475569; background: #0f172a; color: #e2e8f0; font-size: 12px; font-weight: 700; cursor: pointer; }

    .nav-tabs { display: grid; grid-template-columns: repeat(6, 1fr); gap: 3px; margin-bottom: 12px; }
    .nav-tab { padding: 8px 1px; border-radius: 9px; border: 1.5px solid #334155; background: #0f172a; color: #cbd5e1; font-size: 9.5px; font-weight: 800; cursor: pointer; text-align: center; white-space: nowrap; }
    .nav-tab.active { background: #0284c7; border-color: #38bdf8; color: #fff; }
    .nav-tab.has-alert { border-color: #facc15; color: #fde047; }

    /* Message Box */
    .msg-list { display: grid; gap: 12px; margin-top: 8px; }
    .sms-bubble-card {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 18px;
      padding: 15px 16px;
      color: #f1f5f9;
      font-size: 14px;
      line-height: 1.52;
      box-shadow: 0 4px 14px rgba(0,0,0,0.22);
      position: relative;
    }
    .sms-bubble-card.expired-sms {
      border-color: #ef4444;
      background: #2a1218;
    }
    .sms-header-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
      padding-bottom: 6px;
      border-bottom: 1px solid rgba(255,255,255,0.09);
      font-size: 11.5px;
      color: #94a3b8;
      font-weight: 700;
    }
    .sms-blue-link {
      color: #38bdf8;
      text-decoration: underline;
      font-weight: 600;
      word-break: break-all;
    }
    .sms-del-mini {
      background: rgba(255,255,255,0.1);
      color: #cbd5e1;
      border: none;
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

    /* Arrow Escape Puzzle Game */
    .arrow-game-hud { display: flex; justify-content: space-between; align-items: center; gap: 6px; background: #1e293b; border: 1px solid #334155; border-radius: 12px; padding: 10px 12px; margin-bottom: 10px; }
    .ag-stat { font-size: 12px; font-weight: 800; color: #e2e8f0; }
    .ag-stat span { color: #38bdf8; font-size: 14px; font-weight: 900; }
    .ag-diff-badge { font-size: 10.5px; font-weight: 800; padding: 3px 8px; border-radius: 999px; background: rgba(250,204,21,0.16); color: #facc15; border: 1px solid rgba(250,204,21,0.4); }
    .arrow-canvas-wrap { position: relative; background: #ffffff; border-radius: 14px; padding: 8px; border: 2px solid #cbd5e1; box-shadow: inset 0 2px 8px rgba(0,0,0,0.08); display: flex; justify-content: center; align-items: center; overflow: hidden; }
    #arrowPuzzleCanvas { width: 100%; max-width: 368px; aspect-ratio: 1 / 1; display: block; touch-action: manipulation; cursor: pointer; }
    .ag-win-overlay { display: none; position: absolute; inset: 0; background: rgba(15,23,42,0.92); flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 16px; border-radius: 12px; z-index: 4; }
    .ag-win-overlay.active { display: flex; }
    .ag-controls { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }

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
    .myplan-gmail-tag { font-size: 12px; font-weight: 700; color: #e0f2fe; margin-top: 2px; word-break: break-all; }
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

    /* Payment Result Card + Manual Send Button */
    .result-card-view { display: none; border-radius: 18px; padding: 24px 18px 26px; text-align: center; margin-bottom: 14px; min-height: 410px; flex-direction: column; justify-content: space-between; }
    .result-card-view.active { display: flex; }
    .result-card-failed { background: #fdf2f4; color: #111827; border: 1px solid #fecdd3; }
    .result-card-success { background: #ecfdf5; color: #064e3b; border: 1px solid #a7f3d0; }
    .result-circle { width: 60px; height: 60px; border-radius: 50%; margin: 0 auto 14px; display: flex; align-items: center; justify-content: center; font-size: 28px; font-weight: 900; color: #ffffff; }
    .circle-red { background: #f41143; }
    .circle-green { background: #16a34a; }
    .result-heading { font-size: 23px; font-weight: 900; margin-bottom: 12px; }
    .result-sub { font-size: 13px; line-height: 1.65; margin-bottom: 16px; }
    .result-actions-stack { display: grid; gap: 9px; width: 100%; }
    .result-btn-send-gmail { width: 100%; padding: 14px; border: none; border-radius: 999px; background: #0f172a; color: #ffffff; font-size: 15px; font-weight: 800; cursor: pointer; }
    .result-btn-secondary { width: 100%; padding: 11px; border: 1.5px solid #0f172a; border-radius: 999px; background: #ffffff; color: #0f172a; font-size: 13px; font-weight: 800; cursor: pointer; }
    .result-btn-blue { width: 100%; padding: 14px; border: none; border-radius: 999px; background: #1d4ed8; color: #ffffff; font-size: 15px; font-weight: 800; cursor: pointer; }
    .result-btn-green { width: 100%; padding: 14px; border: none; border-radius: 999px; background: #16a34a; color: #ffffff; font-size: 15px; font-weight: 800; cursor: pointer; }
    .result-send-status { font-size: 12px; font-weight: 700; margin-top: 4px; min-height: 18px; }
  </style>
</head>
<body>

<div class="app-container">
  <!-- Login Gate (State + 10-Digit Number + Gmail ID) -->
  <div id="loginScreen" class="login-card">
    <h2>📱 Number &amp; Gmail Login</h2>
    <p class="muted">Login karte samay apna <b>State</b>, <b>10-Digit Number</b> aur <b>Gmail ID</b> daalein jisse recharge success ya failed hone par send dabane par message jayega.</p>

    <select id="loginStateSelect" class="select-box">
      <option value="">-- Apna State Chunein --</option>
    </select>

    <input type="tel" id="loginPhoneInput" class="phone-input" maxlength="10" placeholder="10-Digit Active Phone Number" oninput="onLoginPhoneTyping()" />

    <input type="email" id="loginGmailInput" class="text-input" placeholder="Apni Gmail ID (e.g. name@gmail.com)" />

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
    <p class="muted" style="margin-bottom:10px;">Owner Name, Gmail ID, State aur apni marzi ka 10-digit number daalein. Registration fee: <b>₹5</b>.</p>

    <label class="muted" style="font-weight:700;color:#e2e8f0;">1. Owner Name:</label>
    <input type="text" id="simOwnerNameInput" class="text-input" placeholder="e.g. Rahul Kumar" />

    <label class="muted" style="font-weight:700;color:#e2e8f0;display:block;margin-top:10px;">2. User Gmail ID:</label>
    <input type="email" id="simOwnerGmailInput" class="text-input" placeholder="e.g. rahulkumar@gmail.com" />

    <label class="muted" style="font-weight:700;color:#e2e8f0;display:block;margin-top:10px;">3. State Chunein:</label>
    <select id="simStateSelect" class="select-box">
      <option value="">-- State Select Karein --</option>
    </select>

    <label class="muted" style="font-weight:700;color:#e2e8f0;display:block;margin-top:10px;">4. Apni Marzi ka 10-Digit Number Likhein:</label>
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
          <span id="userGmailSub" class="user-gmail-sub"></span>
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

    <!-- Payment Result Card (Success or Failed) with Manual Send Button -->
    <div id="paymentResultCard" class="result-card-view">
      <div>
        <div id="resIconCircle" class="result-circle circle-red">✕</div>
        <div id="resHeading" class="result-heading">Recharge failed!</div>
        <div id="resSubText" class="result-sub">We could not process your payment.</div>
        <div id="resGmailTargetLine" style="font-size:12px;font-weight:800;margin-bottom:8px;"></div>
      </div>
      <div class="result-actions-stack">
        <button id="resSendGmailBtn" class="result-btn-send-gmail" onclick="sendCurrentResultToGmail()">Send</button>
        <button id="resCopyMsgBtn" class="result-btn-secondary" onclick="copyCurrentResultMessage()">Copy Message Text</button>
        <button id="resActionBtn" class="result-btn-blue" onclick="onResultActionClick()">Retry payment</button>
        <div id="resSendStatus" class="result-send-status"></div>
      </div>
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

    <!-- Tab 3: Unlimited Arrow Escape Game -->
    <div id="viewGame" class="section-card">
      <div id="gameLock" class="module-lock">
        <div style="font-size:32px;margin-bottom:6px;">🔒</div>
        <div id="gameLockTitle" style="font-weight:800;font-size:15px;">Teer Game Locked Hai</div>
        <p id="gameLockDesc" class="muted" style="margin-top:4px;max-width:290px;">Khelne ke liye Recharge tab se plan lein. VIP number (9120468311) ke liye hamesha free hai.</p>
        <button class="btn" style="background:#0284c7;color:#fff;max-width:220px;margin-top:12px;" onclick="switchMainTab('recharge')">Recharge Karein</button>
      </div>

      <div class="section-title">🏹 Arrow Escape Puzzle <span id="gameExpiryTag" style="font-size:12px;color:#4ade80;"></span></div>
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
            <option value="ALL">Teeno Open Honge (Calendar + Weather + Game)</option>
            <option value="BOTH">Calendar + Weather Open Honge</option>
            <option value="GAME_ONLY">Keval Teer Game Open Hoga</option>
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
          <option value="ALL">Free Me Kya Chalega: Calendar + Weather + Teer Game (Teeno)</option>
          <option value="BOTH">Free Me Kya Chalega: Calendar + 7-Day Weather</option>
          <option value="GAME_ONLY">Free Me Kya Chalega: Keval Teer Game</option>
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
      <div id="activeGmailInfoBadge" class="muted" style="margin-bottom:8px;color:#38bdf8;font-weight:700;"></div>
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
    { id: "p_4g_99", kind: "PLAN", price: 99, days: 7, benefit: "GAME_ONLY", networkType: "4G", totalGb: 7, perDayGb: 1, tag: "4G TEER GAME PACK" },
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
  let currentUserGmail = "";
  let latestResultPayload = null;
  let selectedPlan = null;
  let activeSessionId = null;
  let activePaymentChannel = "QR";
  let selectedProofFile = null;
  let calDate = new Date();
  let lastResultWasSuccess = false;
  let activeRechargeCategory = "PLAN";

  let pendingSimPurchase = null;
  let registeredNumbersCache = {};

  let livePlansCache = [...DEFAULT_PLANS];
  let liveDataPacksCache = [...DEFAULT_DATA_PACKS];
  let liveFreeOfferCache = null;
  let liveMbPerMinute = 5;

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
     GMAIL MESSAGE BUILDER & SEND HANDLER (mailto + Gmail Web + Copy)
     ========================================================================= */
  function getUserGmailStorageKey(phone = currentUserPhone) {
    return `user_gmail_${phone || "guest"}`;
  }

  function resolveUserGmail(phone = currentUserPhone) {
    if (currentUserGmail && currentUserGmail.includes("@")) return currentUserGmail.trim();
    const saved = localStorage.getItem(getUserGmailStorageKey(phone));
    if (saved && saved.includes("@")) return saved.trim();
    const globalSaved = localStorage.getItem("logged_in_gmail");
    if (globalSaved && globalSaved.includes("@")) return globalSaved.trim();
    const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
    if (regMap[phone] && regMap[phone].gmail) return regMap[phone].gmail.trim();
    return "";
  }

  function syncProfileGmailDisplay() {
    const gmail = resolveUserGmail(currentUserPhone);
    const gmailSub = document.getElementById("userGmailSub");
    const badge = document.getElementById("activeGmailInfoBadge");
    if (gmailSub) {
      gmailSub.innerText = gmail ? `✉️ ${gmail}` : "✉️ Gmail Not Set";
    }
    if (badge) {
      badge.innerText = gmail ? `📧 Gmail ID: ${gmail}` : "📧 Gmail ID: Not set";
    }
  }

  function buildRechargeGmailMessage(payload) {
    if (!payload) return { subject: "Recharge Alert", body: "" };
    const isSuccess = payload.isSuccess;
    const rec = payload.record || {};
    const phoneNum = rec.phone || currentUserPhone || "-";
    const priceVal = Number(rec.price || selectedPlan?.price || 0).toFixed(2);
    const daysVal = rec.days || selectedPlan?.days || 1;
    const is5g = (rec.networkType || selectedPlan?.networkType) === "5G";
    const dataLine = is5g
      ? "Unlimited 5G data"
      : `${rec.perDayGb || selectedPlan?.perDayGb || 1}GB/day data (Total ${rec.totalGb || selectedPlan?.totalGb || 1}GB)`;
    const dtFormatted = formatSmsDateTime(rec.rechargedAt || Date.now());

    if (isSuccess) {
      const benefitLabel = (rec.kind || selectedPlan?.kind) === "DATAPACK"
        ? "Data Add-on access"
        : `${benefitText(rec.benefit || selectedPlan?.benefit)} access`;

      return {
        subject: `Recharge Successful - RS. ${priceVal} (${phoneNum})`,
        body: [
          `Recharge of RS. ${priceVal} is successful for your Number ${phoneNum} on ${dtFormatted}.`,
          ``,
          `Entitlements:`,
          `- Plan Validity: ${daysVal} days`,
          `- Data: ${dataLine}`,
          `- Active Service: ${benefitLabel}`,
          `- UTR / Ref ID: ${rec.utr || "Verified"}`
        ].join("\n")
      };
    } else {
      return {
        subject: `Recharge Failed - RS. ${priceVal} (${phoneNum})`,
        body: [
          `Recharge of RS. ${priceVal} FAILED for your Number ${phoneNum} on ${dtFormatted}.`,
          ``,
          `Details:`,
          `- Plan Attempted: RS. ${priceVal} (${daysVal} Days)`,
          `- Reason: ${payload.failReason || "Payment verification failed"}`,
          ``,
          `Please retry with a valid unedited payment screenshot or photo.`
        ].join("\n")
      };
    }
  }

  function sendCurrentResultToGmail() {
    const statusEl = document.getElementById("resSendStatus");
    const targetGmail = resolveUserGmail(currentUserPhone);

    if (!targetGmail || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(targetGmail)) {
      if (statusEl) {
        statusEl.style.color = "#dc2626";
        statusEl.innerText = "Gmail ID set nahi hai. Logout karke Number + Gmail ID daalein.";
      }
      return;
    }

    const msg = buildRechargeGmailMessage(latestResultPayload);
    const fullText = `To: ${targetGmail}\nSubject: ${msg.subject}\n\n${msg.body}`;
    navigator.clipboard?.writeText(fullText).catch(() => {});

    const mailtoUrl =
      `mailto:${encodeURIComponent(targetGmail)}` +
      `?subject=${encodeURIComponent(msg.subject)}` +
      `&body=${encodeURIComponent(msg.body)}`;

    window.location.href = mailtoUrl;

    setTimeout(() => {
      const gmailWebUrl =
        `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(targetGmail)}` +
        `&su=${encodeURIComponent(msg.subject)}&body=${encodeURIComponent(msg.body)}`;
      window.open(gmailWebUrl, "_blank", "noopener,noreferrer");
    }, 900);

    if (statusEl) {
      statusEl.style.color = "#15803d";
      statusEl.innerText = `Mail / Gmail open kiya gaya (${targetGmail}). Message copy bhi ho gaya hai.`;
    }
  }

  function copyCurrentResultMessage() {
    const statusEl = document.getElementById("resSendStatus");
    const targetGmail = resolveUserGmail(currentUserPhone) || "Not set";
    const msg = buildRechargeGmailMessage(latestResultPayload);
    const text = `To: ${targetGmail}\nSubject: ${msg.subject}\n\n${msg.body}`;
    navigator.clipboard?.writeText(text).then(() => {
      if (statusEl) {
        statusEl.style.color = "#0f172a";
        statusEl.innerText = "Message text clipboard me copy ho gaya hai.";
      }
    }).catch(() => {
      if (statusEl) {
        statusEl.style.color = "#dc2626";
        statusEl.innerText = "Copy nahi ho saka, kripya dobara try karein.";
      }
    });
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
        gmail: "",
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
      const utr = "614843992201";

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

  function formatSmsDateTime(ts) {
    const d = new Date(ts || Date.now());
    const dd = String(d.getDate()).padStart(2, "0");
    const months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];
    const mmm = months[d.getMonth()];
    const yy = String(d.getFullYear()).slice(-2);
    const hh = String(d.getHours()).padStart(2, "0");
    const mm = String(d.getMinutes()).padStart(2, "0");
    return `${dd}-${mmm}-${yy} ${hh}:${mm}`;
  }

  function buildExactRechargeSmsHtml(m) {
    const amtFormatted = Number(m.price || 0).toFixed(2);
    const phoneNum = m.phone || currentUserPhone || "-";
    const daysVal = m.days || 1;
    const is5g = m.networkType === "5G";
    const dailyDataStr = is5g
      ? "Unlimited 5G data"
      : `${m.perDayGb || 1}GB/day data (Total ${m.totalGb || 1}GB)`;
    const benefitLabel = m.kind === "DATAPACK"
      ? "Data Add-on access"
      : `${benefitText(m.benefit)} access`;
    const dtFormatted = formatSmsDateTime(m.rechargedAt);

    return `Recharge of <span class="sms-blue-link">RS. ${amtFormatted}</span> is successful for your Jio Number <span class="sms-blue-link">${phoneNum}</span> on <span class="sms-blue-link">${dtFormatted}</span>.<br>
Entitlements:<br>
Plan Validity: <span class="sms-blue-link">${daysVal} days</span><br>
Data: ${dailyDataStr}<br>
Voice: Unlimited calls<br>
SMS: 100 SMS/day<br>
Active Service: ${benefitLabel}<br>
Track your usage and manage your account with MyJio App, click <span class="sms-blue-link">https://www.jio.com/en-in/my-account</span>`;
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
    const utr = "1001" + String(now).slice(-8);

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

    if (currentUserPhone) {
      syncProfileGmailDisplay();
      renderPlans();
      renderDataPacks();
      refreshModuleLocks();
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
    await syncFromLiveDatabase();

    const savedPhone = localStorage.getItem("logged_in_phone");
    const savedState = localStorage.getItem("logged_in_state") || "";
    const savedGmail = localStorage.getItem("logged_in_gmail") || "";
    if (savedPhone && /^\d{10}$/.test(savedPhone)) {
      const regMap = { ...getLocalRegisteredNumbers(), ...registeredNumbersCache };
      if (savedPhone === VIP_PHONE || (regMap[savedPhone] && regMap[savedPhone].active)) {
        activateSession(savedPhone, savedState, savedGmail);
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
    syncProfileGmailDisplay();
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

      if (isSuccess) {
        const smsHtml = buildExactRechargeSmsHtml(m);
        return `
          <div class="sms-bubble-card">
            <div class="sms-header-bar">
              <span>JD-JIOINF • ${formatSmsDateTime(m.rechargedAt)}</span>
              <button class="sms-del-mini" onclick="deleteMessageById('${m.id}')">Delete</button>
            </div>
            <div>${smsHtml}</div>
          </div>`;
      } else if (isFailed) {
        const amtFormatted = Number(m.price || 0).toFixed(2);
        return `
          <div class="sms-bubble-card expired-sms">
            <div class="sms-header-bar">
              <span>JD-JIOINF (FAILED) • ${formatSmsDateTime(m.rechargedAt)}</span>
              <button class="sms-del-mini" onclick="deleteMessageById('${m.id}')">Delete</button>
            </div>
            <div>Recharge of <span class="sms-blue-link">RS. ${amtFormatted}</span> for Number <span class="sms-blue-link">${m.phone}</span> has <b>FAILED</b>. Reason: ${m.failReason || "Payment verification failed"}.</div>
            <button class="msg-continue-btn" onclick="continueWithPlanData(${m.price}, ${m.days}, '${m.benefit}', '${m.networkType || "4G"}', ${m.totalGb || 0}, ${m.perDayGb || 0})">Retry Plan (₹${m.price} • ${m.days} Days)</button>
          </div>`;
      } else {
        const amtFormatted = Number(m.price || 0).toFixed(2);
        return `
          <div class="sms-bubble-card expired-sms">
            <div class="sms-header-bar">
              <span>JD-JIOINF • ${formatSmsDateTime(m.expiredAt)}</span>
              <button class="sms-del-mini" onclick="deleteMessageById('${m.id}')">Delete</button>
            </div>
            <div>Your plan of <span class="sms-blue-link">RS. ${amtFormatted}</span> on Jio Number <span class="sms-blue-link">${m.phone}</span> has expired on <span class="sms-blue-link">${formatSmsDateTime(m.expiredAt)}</span>. Recharge now at <span class="sms-blue-link">https://www.jio.com/en-in/my-account</span></div>
            <button class="msg-continue-btn" onclick="continueWithPlanData(${m.price}, ${m.days}, '${m.benefit}', '${m.networkType || "4G"}', ${m.totalGb || 0}, ${m.perDayGb || 0})">Continue with Plan (₹${m.price} • ${m.days} Days)</button>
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

  function switchMainTab(tabName) {
    document.getElementById("tabCalendar").classList.toggle("active", tabName === "calendar");
    document.getElementById("tabWeather").classList.toggle("active", tabName === "weather");
    document.getElementById("tabGame").classList.toggle("active", tabName === "game");
    document.getElementById("tabRecharge").classList.toggle("active", tabName === "recharge");
    document.getElementById("tabMyPlan").classList.toggle("active", tabName === "myplan");
    document.getElementById("tabMessage").classList.toggle("active", tabName === "message");

    document.getElementById("viewCalendar").classList.toggle("active-view", tabName === "calendar");
    document.getElementById("viewWeather").classList.toggle("active-view", tabName === "weather");
    document.getElementById("viewGame").classList.toggle("active-view", tabName === "game");
    document.getElementById("viewRecharge").classList.toggle("active-view", tabName === "recharge");
    document.getElementById("viewMyPlan").classList.toggle("active-view", tabName === "myplan");
    document.getElementById("viewMessage").classList.toggle("active-view", tabName === "message");

    if (currentUserPhone) {
      consumePerMinuteMbTick();
      processUpcomingQueueIfExpired();
      checkAndTriggerExpiryMessage();
      refreshModuleLocks();
      renderMessageBox();
    }

    if (tabName === "game") {
      ensureArrowLevelLoaded();
      drawArrowPuzzleBoard();
    }

    if (tabName === "myplan") {
      renderMyPlanTab();
    }
  }

  /* =========================================================================
     LOGIN (NUMBER + GMAIL ID) + SIM PURCHASE FLOW (9696898751)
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
    document.getElementById("simOwnerGmailInput").value = "";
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
    const ownerGmail = document.getElementById("simOwnerGmailInput").value.trim();
    const state = document.getElementById("simStateSelect").value;
    const desiredNumber = document.getElementById("simDesiredNumberInput").value.replace(/\D/g, "");

    if (!ownerName || ownerName.length < 2) {
      alert("Kripya Owner Name daalein jiske naam se number lena hai.");
      return;
    }
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(ownerGmail)) {
      alert("Kripya User ka sahi Gmail address daalein (e.g. user@gmail.com).");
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
      gmail: ownerGmail,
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
    const purchasedGmail = pendingSimPurchase.gmail;
    pendingSimPurchase = null;
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginStateSelect").value = purchasedState;
    document.getElementById("loginPhoneInput").value = purchasedPhone;
    document.getElementById("loginGmailInput").value = purchasedGmail;
    loginWithPhone();
  }

  async function loginWithPhone() {
    const selectedState = document.getElementById("loginStateSelect").value;
    const ph = document.getElementById("loginPhoneInput").value.replace(/\D/g, "");
    const gmailVal = document.getElementById("loginGmailInput").value.trim();

    if (ph === SIM_PORTAL_TRIGGER_PHONE) {
      openSimPurchasePortal();
      return;
    }

    if (!/^\d{10}$/.test(ph)) {
      alert("Kripya 10-digit sahi phone number daalein.");
      return;
    }

    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(gmailVal)) {
      alert("Login karne ke liye apni sahi Gmail ID daalein (e.g. name@gmail.com).");
      return;
    }

    if (ph === VIP_PHONE) {
      localStorage.setItem("logged_in_phone", ph);
      localStorage.setItem("logged_in_state", selectedState || "Uttar Pradesh");
      localStorage.setItem("logged_in_gmail", gmailVal);
      localStorage.setItem(getUserGmailStorageKey(ph), gmailVal);
      activateSession(ph, selectedState || "Uttar Pradesh", gmailVal);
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

    simRecord.gmail = gmailVal;
    regMap[ph] = simRecord;
    registeredNumbersCache[ph] = simRecord;
    saveLocalRegisteredNumbers(regMap);
    localStorage.setItem(getUserGmailStorageKey(ph), gmailVal);
    await dbPut(`registered_numbers/${ph}`, simRecord);

    grantWelcomeOneRupeePlanIfEligible(ph);

    localStorage.setItem("logged_in_phone", ph);
    localStorage.setItem("logged_in_state", selectedState);
    localStorage.setItem("logged_in_gmail", gmailVal);
    activateSession(ph, selectedState, gmailVal);
  }

  function logoutUser() {
    localStorage.removeItem("logged_in_phone");
    localStorage.removeItem("logged_in_state");
    localStorage.removeItem("logged_in_gmail");
    currentUserPhone = null;
    currentUserOwnerName = "";
    currentUserState = "";
    currentUserGmail = "";
    latestResultPayload = null;
    selectedPlan = null;
    activeSessionId = null;
    document.getElementById("mainApp").style.display = "none";
    document.getElementById("simPurchasePortal").classList.remove("active");
    document.getElementById("loginScreen").style.display = "block";
    document.getElementById("loginPhoneInput").value = "";
    document.getElementById("loginGmailInput").value = "";
  }

  function activateSession(phone, state = "", gmail = "") {
    currentUserPhone = phone;
    currentUserState = state;
    currentUserGmail = gmail || localStorage.getItem(getUserGmailStorageKey(phone)) || localStorage.getItem("logged_in_gmail") || "";
    if (currentUserGmail) {
      localStorage.setItem(getUserGmailStorageKey(phone), currentUserGmail);
      localStorage.setItem("logged_in_gmail", currentUserGmail);
    }

    selectedPlan = null;
    activeSessionId = null;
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

    syncProfileGmailDisplay();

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
    loadUserArrowLevelProgress();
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
        utr: up.utr || "Verified",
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

    calLock.classList.toggle("active", !acc.calActive);
    weaLock.classList.toggle("active", !acc.weaActive);
    gameLock.classList.toggle("active", !acc.gameActive);

    if (acc.mbExhausted) {
      document.getElementById("calLockTitle").innerText = "Aapka MB / Data Khatam Ho Gaya Hai!";
      document.getElementById("calLockDesc").innerText = "Plan ki MB khatam hone se Calendar band ho gaya hai. Recharge tab me jakar Data Pack lein.";
      document.getElementById("weaLockTitle").innerText = "Aapka MB / Data Khatam Ho Gaya Hai!";
      document.getElementById("weaLockDesc").innerText = "Plan ki MB khatam hone se Weather band ho gaya hai. Recharge tab me jakar Data Pack lein.";
      document.getElementById("gameLockTitle").innerText = "Aapka MB / Data Khatam Ho Gaya Hai!";
      document.getElementById("gameLockDesc").innerText = "Plan ki MB khatam hone se Teer Game lock ho gaya hai. Recharge tab me jakar Data Pack lein.";
    } else {
      document.getElementById("calLockTitle").innerText = "Calendar Locked Hai";
      document.getElementById("calLockDesc").innerText = "Recharge tab se plan lein ya active offer check karein.";
      document.getElementById("weaLockTitle").innerText = "Weather Locked Hai";
      document.getElementById("weaLockDesc").innerText = "Recharge tab se plan lein ya active offer check karein.";
      document.getElementById("gameLockTitle").innerText = "Teer Game Locked Hai";
      document.getElementById("gameLockDesc").innerText = "Khelne ke liye Recharge tab se plan lein. VIP number (9120468311) ke liye hamesha free hai.";
    }

    if (isVipUser()) {
      calTag.innerText = "• VIP Free";
      weaTag.innerText = "• VIP Free";
      gameTag.innerText = "• VIP Free";
      return;
    }

    calTag.innerText = acc.calActive ? `• Till ${new Date(acc.calUntil).toLocaleDateString()}` : (acc.mbExhausted ? "• 0 MB (Data Pack Lein)" : "• Locked");
    weaTag.innerText = acc.weaActive ? `• Till ${new Date(acc.weaUntil).toLocaleDateString()}` : (acc.mbExhausted ? "• 0 MB (Data Pack Lein)" : "• Locked");
    gameTag.innerText = acc.gameActive ? `• Till ${new Date(acc.gameUntil).toLocaleDateString()}` : (acc.mbExhausted ? "• 0 MB (Data Pack Lein)" : "• Locked");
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
    const userGmail = resolveUserGmail(currentUserPhone) || "Not set";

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
                <div class="myplan-gmail-tag">✉️ ${userGmail}</div>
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
            <div class="myplan-benefits-box">Open: Calendar + Weather + Teer Game + Live Admin &amp; MB Rate Control</div>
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
                <div class="myplan-gmail-tag">✉️ ${userGmail}</div>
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
    if (acc.gameActive) featuresOpen.push("Teer Game");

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
              <div class="myplan-gmail-tag">✉️ ${userGmail}</div>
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
      alert("Teer Game khelne ke liye active recharge hona zaruri hai.");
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
    if (code === "GAME_ONLY") return "Teer Game Open";
    if (code === "ALL") return "Calendar + Weather + Teer Game";
    if (code === "DATA_ADDON") return "Data Add-on Pack";
    return "Calendar + 7-Day Weather";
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
    document.getElementById("fqrPayingFor").innerText = currentUserPhone || MERCHANT_PHONE;
    document.getElementById("fqrOrder").innerText = `4-Hr Valid`;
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

  async function shareFullQr() {
    const amt = pendingSimPurchase ? SIM_REGISTRATION_PRICE : selectedPlan?.price;
    const target = pendingSimPurchase ? pendingSimPurchase.phone : currentUserPhone;
    if (!amt) return;
    const text = `Pay ₹${amt} for ${target} to ${PAYEE_NAME} (${UPI_ID} / ${MERCHANT_PHONE})`;
    if (navigator.share) {
      try { await navigator.share({ title: "Payment QR", text }); return; } catch (e) {}
    }
    navigator.clipboard?.writeText(text).catch(() => {});
    alert("Payment details copy ho gayi hain.");
  }

  function revealScreenshotInsideQr() {
    if (pendingSimPurchase) {
      document.getElementById("qrSsPhoneLabel").innerText = `${pendingSimPurchase.phone} (${pendingSimPurchase.ownerName})`;
      document.getElementById("qrSsOrderLabel").innerText = pendingSimPurchase.sessionId;
    } else {
      document.getElementById("qrSsPhoneLabel").innerText = currentUserPhone || "-";
      document.getElementById("qrSsOrderLabel").innerText = activeSessionId || "Active";
    }
    const box = document.getElementById("qrScreenshotBox");
    box.classList.add("active");
    box.scrollIntoView({ behavior: "smooth", block: "nearest" });
  }

  function triggerCameraCapture() {
    const camInp = document.getElementById("ssCameraInput");
    camInp.value = "";
    camInp.click();
  }

  function triggerGalleryPick() {
    const galInp = document.getElementById("ssInput");
    galInp.value = "";
    galInp.click();
  }

  function onScreenshotChange(ev) {
    const f = ev.target.files[0];
    const img = document.getElementById("ssPreview");
    const btn = document.getElementById("verifySsBtn");
    selectedProofFile = f || null;
    if (!f) {
      img.style.display = "none";
      btn.disabled = true;
      return;
    }
    const r = new FileReader();
    r.onload = e => {
      img.src = e.target.result;
      img.style.display = "block";
      btn.disabled = false;
    };
    r.readAsDataURL(f);
  }

  async function getImageHash(file) {
    const dataUrl = await new Promise((res, rej) => {
      const r = new FileReader();
      r.onload = () => res(r.result);
      r.onerror = rej;
      r.readAsDataURL(file);
    });
    const img = await new Promise((res, rej) => {
      const i = new Image();
      i.onload = () => res(i);
      i.onerror = rej;
      i.src = dataUrl;
    });
    const c = document.createElement("canvas");
    c.width = 24; c.height = 24;
    const ctx = c.getContext("2d");
    ctx.drawImage(img, 0, 0, 24, 24);
    const d = ctx.getImageData(0, 0, 24, 24).data;
    let bits = "";
    for (let i = 0; i < d.length; i += 4) {
      bits += ((d[i] + d[i+1] + d[i+2]) / 3) > 128 ? "1" : "0";
    }
    return `H24_${bits}`;
  }

  async function inspectScreenshotAuthenticity(file, allowExternalPhoneCameraPhoto) {
    const reasons = [];

    const buf = await file.arrayBuffer();
    const bytes = new Uint8Array(buf);
    const scanLen = Math.min(bytes.length, 131072);
    let ascii = "";
    for (let i = 0; i < scanLen; i++) {
      const b = bytes[i];
      if (b >= 32 && b <= 126) ascii += String.fromCharCode(b);
    }
    const metaUpper = ascii.toUpperCase();

    const editorSignatures = [
      "PHOTOSHOP", "ADOBE", "PICSART", "SNAPSEED", "PIXELLAB", "CANVA",
      "LIGHTROOM", "GIMP", "REMINI", "FACEAPP", "INSHOT", "POLISH",
      "PHOTO EDITOR", "PAINT.NET", "COREL", "AFFINITY", "FIGMA", "SKETCH",
      "MARKUP", "DOODLE", "IBISPAINT", "PROCREATE", "MIUI GALLERY EDITOR",
      "SAMSUNG PHOTO EDITOR", "GOOGLE PHOTOS EDITOR"
    ];
    const aiSignatures = [
      "MIDJOURNEY", "DALL-E", "DALLE", "STABLE DIFFUSION", "FIREFLY",
      "IMAGEN", "GEMINI", "OPENAI", "COMFYUI", "AUTOMATIC1111",
      "NOVELAI", "LEONARDO.AI", "FLUX", "BING IMAGE", "C2PA",
      "TRAINEDALGORITHMICMEDIA", "DIGITAL SOURCE TYPE", "SYNTHID",
      "AI GENERATED", "GENERATED BY AI", "ADOBE FIREFLY"
    ];
    const cameraExifMarkers = ["EXIF", "FNUMBER", "EXPOSURETIME", "ISOSPEEDRATINGS", "FOCALLENGTH", "LENSMODEL"];

    const matchedEditor = editorSignatures.find(sig => metaUpper.includes(sig));
    const matchedAi = aiSignatures.find(sig => metaUpper.includes(sig));
    const hasCameraExif = cameraExifMarkers.filter(tag => metaUpper.includes(tag)).length >= 2;

    if (matchedEditor) reasons.push(`Photo edit app signature mila (${matchedEditor})`);
    if (matchedAi) reasons.push(`AI se bani/edit hui image ka signature mila (${matchedAi})`);
    if (hasCameraExif && !allowExternalPhoneCameraPhoto) {
      reasons.push("Camera photo ke liye pehle QR scan option chunein");
    }

    const dataUrl = await new Promise((res, rej) => {
      const r = new FileReader();
      r.onload = () => res(r.result);
      r.onerror = rej;
      r.readAsDataURL(file);
    });
    const img = await new Promise((res, rej) => {
      const i = new Image();
      i.onload = () => res(i);
      i.onerror = rej;
      i.src = dataUrl;
    });

    const w = img.naturalWidth || img.width;
    const h = img.naturalHeight || img.height;

    if (w < 240 || h < 320) {
      reasons.push("Photo bahut chhoti ya unclear hai, saaf photo upload karein");
    }

    const canvas = document.createElement("canvas");
    canvas.width = w;
    canvas.height = h;
    const ctx = canvas.getContext("2d");
    ctx.drawImage(img, 0, 0, w, h);
    const imgData = ctx.getImageData(0, 0, w, h).data;

    const isExactSquareAiSize =
      w === h && [512, 768, 1024, 1280, 1536, 2048].includes(w) && !hasCameraExif;

    let anyColorBrushBlocks = 0;
    let totalBlocks = 0;
    let flatSolidBlocks = 0;
    let noisyBgBlocks = 0;
    let ultraSmoothBlocks = 0;

    const step = 4;
    for (let y = 10; y < h - 16; y += step) {
      for (let x = 10; x < w - 16; x += step) {
        totalBlocks++;
        let sumR = 0, sumG = 0, sumB = 0;
        let minR = 255, maxR = 0, minG = 255, maxG = 0, minB = 255, maxB = 0;
        let sumLum = 0, sumLumSq = 0;
        const n = 16;

        for (let dy = 0; dy < 4; dy++) {
          for (let dx = 0; dx < 4; dx++) {
            const idx = ((y + dy) * w + (x + dx)) * 4;
            const r = imgData[idx], g = imgData[idx + 1], b = imgData[idx + 2];
            if (r < minR) minR = r; if (r > maxR) maxR = r;
            if (g < minG) minG = g; if (g > maxG) maxG = g;
            if (b < minB) minB = b; if (b > maxB) maxB = b;
            const lum = 0.299 * r + 0.587 * g + 0.114 * b;
            sumR += r; sumG += g; sumB += b;
            sumLum += lum;
            sumLumSq += lum * lum;
          }
        }

        const meanR = sumR / n, meanG = sumG / n, meanB = sumB / n;
        const meanLum = sumLum / n;
        const variance = (sumLumSq / n) - (meanLum * meanLum);
        const channelSpread = Math.max(maxR - minR, maxG - minG, maxB - minB);

        if (variance < 0.04 && channelSpread <= 1) {
          ultraSmoothBlocks++;
        }

        if (variance < 0.24 && channelSpread <= 3) {
          flatSolidBlocks++;

          let sharpJumpEdges = 0;
          let distinctSurroundColors = 0;
          const ringOffsets = [
            [-5, 1], [8, 1], [1, -5], [1, 8],
            [-5, -5], [8, 8], [-5, 8], [8, -5]
          ];

          for (const [ox, oy] of ringOffsets) {
            const px = x + ox, py = y + oy;
            if (px >= 0 && px < w && py >= 0 && py < h) {
              const oIdx = (py * w + px) * 4;
              const dr = Math.abs(imgData[oIdx] - meanR);
              const dg = Math.abs(imgData[oIdx + 1] - meanG);
              const db = Math.abs(imgData[oIdx + 2] - meanB);
              const colorDiff = (dr + dg + db) / 3;

              if (colorDiff >= 11 && colorDiff <= 195) {
                sharpJumpEdges++;
              }
              if (colorDiff >= 7) {
                distinctSurroundColors++;
              }
            }
          }

          if (sharpJumpEdges >= 3 && distinctSurroundColors >= 4) {
            anyColorBrushBlocks++;
          }
        } else if (variance > 8 && variance < 220) {
          noisyBgBlocks++;
        }
      }
    }

    const safeBlocks = Math.max(1, totalBlocks);
    const isExternalPhoto =
      hasCameraExif ||
      (flatSolidBlocks / safeBlocks < 0.18 && noisyBgBlocks / safeBlocks > 0.28);

    const looksLikeSyntheticAi =
      isExactSquareAiSize ||
      (!hasCameraExif && !isExternalPhoto && (ultraSmoothBlocks / safeBlocks) > 0.62);

    if (looksLikeSyntheticAi) {
      reasons.push("Image AI se bani ya AI se edit ki gayi lagti hai");
    }

    if (anyColorBrushBlocks >= 3) {
      reasons.push("Photo/Screen par kisi color ka Whitener / Brush edit pakda gaya hai");
    }

    if (!allowExternalPhoneCameraPhoto && isExternalPhoto) {
      reasons.push("Camera photo ke liye pehle QR option se pay karein");
    }

    return {
      isAuthentic: reasons.length === 0,
      reasons,
      canvas,
      width: w,
      height: h,
      isExternalPhoto
    };
  }

  function verifyOcrIntegrityAndFields(ocrData, forensicInfo, pendingData, expectedPrice, targetOwnerPhone) {
    const rawText = (ocrData.text || "").toUpperCase();
    const cleanText = rawText.replace(/[^A-Z0-9@.]/g, "");

    const receiverOk =
      cleanText.includes("SUMAIYYA") ||
      cleanText.includes("KHATOON") ||
      cleanText.includes("7355055313@IBL") ||
      cleanText.includes(MERCHANT_PHONE);

    const hasFailureWord = /(FAILED|DECLINED|PENDING|PROCESSING|CANCELLED|ERROR|UNSUCCESSFUL)/.test(rawText);
    const statusOk = !hasFailureWord && /(PAID|SUCCESS|SUCCESSFUL|COMPLETED|TRANSACTION SUCCESSFUL)/.test(rawText);

    const priceStr = String(expectedPrice);
    const strictAmtRegex = new RegExp(`(?:₹|RS\\.?|INR)\\s*${priceStr}(?:\\.00)?(?:\\s|$|[^0-9])`);
    const wordAmtRegex = new RegExp(`(?:^|\\s)${priceStr}(?:\\.00)?(?:\\s|$)`);
    const amountOk = strictAmtRegex.test(rawText) || wordAmtRegex.test(rawText);

    const all12DigitNumbers = (rawText.match(/\b\d{12}\b/g) || []).filter(num => !num.startsWith("91" + targetOwnerPhone));
    const utrNumber = all12DigitNumbers.length > 0 ? all12DigitNumbers[0] : null;
    const utrOk = Boolean(utrNumber);

    const now = new Date();
    const dayNum = String(now.getDate());
    const yearFull = String(now.getFullYear());
    const monthShortNames = ["JAN", "FEB", "MAR", "APR", "MAY", "JUN", "JUL", "AUG", "SEP", "OCT", "NOV", "DEC"];
    const monthFullNames = ["JANUARY", "FEBRUARY", "MARCH", "APRIL", "MAY", "JUNE", "JULY", "AUGUST", "SEPTEMBER", "OCTOBER", "NOVEMBER", "DECEMBER"];
    const curMonthShort = monthShortNames[now.getMonth()];
    const curMonthFull = monthFullNames[now.getMonth()];
    const curMonthNum = String(now.getMonth() + 1).padStart(2, "0");

    const hasTodayDate =
      (rawText.includes(curMonthShort) || rawText.includes(curMonthFull) || rawText.includes(`/${curMonthNum}/`) || rawText.includes(`-${curMonthNum}-`)) &&
      (new RegExp(`\\b0?${dayNum}\\b`).test(rawText)) &&
      rawText.includes(yearFull);

    const timeMatch = rawText.match(/\b([01]?\d|2[0-3]):([0-5]\d)\s*(AM|PM)?\b/);
    let hasValidTime = Boolean(timeMatch);
    if (timeMatch) {
      let hr = parseInt(timeMatch[1], 10);
      const min = parseInt(timeMatch[2], 10);
      const ampm = timeMatch[3];
      if (ampm === "PM" && hr < 12) hr += 12;
      if (ampm === "AM" && hr === 12) hr = 0;

      const ssTime = new Date(now.getFullYear(), now.getMonth(), now.getDate(), hr, min, 0).getTime();
      const diffMs = now.getTime() - ssTime;
      if (diffMs < -10 * 60 * 1000 || diffMs > FOUR_HOURS_MS) {
        hasValidTime = false;
      }
    }

    const sessionOwnerOk = pendingData && pendingData.targetPhone === targetOwnerPhone;
    const extractedPhones = (rawText.match(/(?:\+91[\s-]?)?[6-9]\d{9}\b/g) || [])
      .map(p => p.replace(/\D/g, "").slice(-10))
      .filter(p => p !== MERCHANT_PHONE);

    let screenshotPhoneMatchOk = true;
    if (activePaymentChannel !== "QR" && extractedPhones.length > 0 && !pendingSimPurchase) {
      screenshotPhoneMatchOk = extractedPhones.includes(targetOwnerPhone);
    }

    let localBoxTampered = false;
    let tamperDetailReason = "";

    if (ocrData.words && forensicInfo && forensicInfo.canvas) {
      const ctx = forensicInfo.canvas.getContext("2d");
      const w = forensicInfo.width;
      const h = forensicInfo.height;
      const dateTimeWordHeights = [];

      for (const wordObj of ocrData.words) {
        const txt = (wordObj.text || "").toUpperCase().trim();
        if (!txt || !wordObj.bbox) continue;

        const { x0, y0, x1, y1 } = wordObj.bbox;
        const wordW = x1 - x0;
        const wordH = y1 - y0;

        const isDateOrTimeWord =
          txt.includes(curMonthShort) ||
          txt.includes(curMonthFull) ||
          txt.includes(yearFull) ||
          /\d{1,2}:\d{2}/.test(txt) ||
          txt === "AM" ||
          txt === "PM" ||
          /^\d{1,2}$/.test(txt);

        if (isDateOrTimeWord && wordH > 6) {
          dateTimeWordHeights.push({ txt, wordH, y0 });
        }

        const isCriticalField =
          isDateOrTimeWord ||
          txt.includes(priceStr) ||
          txt.includes("SUMAIYYA") ||
          txt.includes("KHATOON") ||
          txt.includes("PAID") ||
          /\d{12}/.test(txt);

        if (isCriticalField && wordW > 6 && wordH > 6) {
          const padX = 8;
          const bx = Math.max(0, x0 - padX);
          const bw = Math.min(w - bx, wordW + padX * 2);

          const innerY0 = Math.max(0, y0 - 2);
          const innerY1 = Math.min(h - 1, y1 + 2);
          const outerTopY = Math.max(0, y0 - 22);
          const outerBotY = Math.min(h - 1, y1 + 22);

          if (bw > 8 && innerY1 > innerY0 && outerBotY - outerTopY > 25) {
            const innerPx = ctx.getImageData(bx, innerY0, bw, innerY1 - innerY0).data;
            const topPx = ctx.getImageData(bx, outerTopY, bw, 6).data;
            const botPx = ctx.getImageData(bx, outerBotY - 5, bw, 6).data;

            const getRefBgColor = (pxArr) => {
              let rSum = 0, gSum = 0, bSum = 0, cnt = 0;
              for (let i = 0; i < pxArr.length; i += 4) {
                rSum += pxArr[i]; gSum += pxArr[i + 1]; bSum += pxArr[i + 2];
                cnt++;
              }
              return cnt ? [rSum / cnt, gSum / cnt, bSum / cnt] : [255, 255, 255];
            };

            const [tr, tg, tb] = getRefBgColor(topPx);
            const [br, bg, bb] = getRefBgColor(botPx);
            const refR = (tr + br) / 2;
            const refG = (tg + bg) / 2;
            const refB = (tb + bb) / 2;

            const refConsistency = (Math.abs(tr - br) + Math.abs(tg - bg) + Math.abs(tb - bb)) / 3;

            if (refConsistency < 18) {
              let mismatchedBgPixels = 0;
              let uniformFlatInsidePixels = 0;
              const totalInner = innerPx.length / 4;

              for (let i = 0; i < innerPx.length; i += 4) {
                const r = innerPx[i], g = innerPx[i + 1], b = innerPx[i + 2];
                const diffFromRef = (Math.abs(r - refR) + Math.abs(g - refG) + Math.abs(b - refB)) / 3;

                const isSolidDigitalHex = (r >= 253 && g >= 253 && b >= 253) || (r <= 3 && g <= 3 && b <= 3);
                if (isSolidDigitalHex && diffFromRef > 14) {
                  uniformFlatInsidePixels++;
                }

                const isLikelyBgHalo = diffFromRef > 18 && diffFromRef < 120;
                if (isLikelyBgHalo) {
                  mismatchedBgPixels++;
                }
              }

              if (uniformFlatInsidePixels > totalInner * 0.12 || mismatchedBgPixels > totalInner * 0.28) {
                localBoxTampered = true;
                tamperDetailReason = `Text ke peeche whitener/color patch pakda gaya ("${txt}")`;
                break;
              }
            }
          }
        }
      }

      if (!localBoxTampered && dateTimeWordHeights.length >= 3) {
        const heights = dateTimeWordHeights.map(d => d.wordH).sort((a, b) => a - b);
        const minH = heights[0];
        const maxH = heights[heights.length - 1];
        if (minH >= 8 && maxH / minH > 1.75) {
          localBoxTampered = true;
          tamperDetailReason = "Date/Time me alag size ka edited text (font mismatch) pakda gaya";
        }
      }
    }

    return {
      receiverOk,
      statusOk,
      amountOk,
      utrOk,
      utrNumber,
      hasTodayDate,
      hasValidTime,
      sessionOwnerOk,
      screenshotPhoneMatchOk,
      localBoxTampered,
      tamperDetailReason
    };
  }

  function showFinalStatus(isSuccess, successRecord = null, failReason = "") {
    closeFullScreenQr();
    lastResultWasSuccess = isSuccess;
    const amt = selectedPlan ? `₹${selectedPlan.price}` : "recharge";
    const loggedPhoneDisplay = currentUserPhone ? `+91 ${currentUserPhone}` : "your account";
    const targetGmail = resolveUserGmail(currentUserPhone);

    const recordObj = isSuccess && successRecord
      ? { ...successRecord, type: "SUCCESS" }
      : {
          type: "FAILED",
          kind: selectedPlan?.kind || "PLAN",
          id: selectedPlan?.id || "failed_" + Date.now(),
          phone: currentUserPhone,
          price: selectedPlan?.price || 0,
          days: selectedPlan?.days || 1,
          benefit: selectedPlan?.benefit || "BOTH",
          networkType: selectedPlan?.networkType || "4G",
          totalGb: selectedPlan?.totalGb || 0,
          perDayGb: selectedPlan?.perDayGb || 0,
          rechargedAt: Date.now(),
          failReason: failReason || "Payment verification failed"
        };

    latestResultPayload = {
      isSuccess,
      record: recordObj,
      failReason: failReason || "Payment verification failed"
    };

    pushUserMessage(recordObj);

    const card = document.getElementById("paymentResultCard");
    const circle = document.getElementById("resIconCircle");
    const heading = document.getElementById("resHeading");
    const sub = document.getElementById("resSubText");
    const gmailLine = document.getElementById("resGmailTargetLine");
    const btn = document.getElementById("resActionBtn");
    const sendStatus = document.getElementById("resSendStatus");

    if (sendStatus) sendStatus.innerText = "";
    gmailLine.innerText = targetGmail ? `Gmail ID: ${targetGmail}` : "Gmail ID set nahi hai";

    card.className = isSuccess
      ? "result-card-view result-card-success active"
      : "result-card-view result-card-failed active";

    if (isSuccess) {
      circle.className = "result-circle circle-green";
      circle.innerText = "✓";
      heading.innerText = `Recharge of ${amt} successful!`;
      sub.innerText = `Your ${selectedPlan?.kind === "DATAPACK" ? "Data Pack" : "recharge"} for ${loggedPhoneDisplay} has been verified (UTR: ${successRecord?.utr || "Verified"}). Gmail me message bhejne ke liye neeche Send dabayein.`;
      btn.className = "result-btn-green";
      btn.innerText = successRecord?.benefit === "GAME_ONLY" ? "Open Teer Game" : "Open App";
    } else {
      circle.className = "result-circle circle-red";
      circle.innerText = "✕";
      heading.innerText = `Recharge of ${amt} failed!`;
      sub.innerText = failReason
        ? `Verification Failed for ${loggedPhoneDisplay}: ${failReason}. Gmail me message bhejne ke liye neeche Send dabayein.`
        : `We could not process your payment for ${loggedPhoneDisplay}. Gmail me message bhejne ke liye neeche Send dabayein.`;
      btn.className = "result-btn-blue";
      btn.innerText = "Retry payment";
    }

    card.scrollIntoView({ behavior: "smooth", block: "nearest" });
  }

  function onResultActionClick() {
    document.getElementById("paymentResultCard").classList.remove("active");
    if (lastResultWasSuccess) {
      const acc = getEffectiveAccess();
      if (acc.gameActive && !acc.calActive && !acc.weaActive) {
        switchMainTab("game");
      } else {
        switchMainTab("calendar");
      }
    } else {
      switchMainTab("recharge");
      if (selectedPlan && activeSessionId) {
        openPayMethodsAfterPayClick();
      }
    }
  }

  async function verifyScreenshotAndUnlock() {
    const file = selectedProofFile || document.getElementById("ssInput").files[0] || document.getElementById("ssCameraInput").files[0];
    const report = document.getElementById("ssReport");
    const btn = document.getElementById("verifySsBtn");

    if (pendingSimPurchase) {
      if (!file) {
        alert("Kripya ₹5 payment ka screenshot ya photo upload karein.");
        return;
      }
      btn.disabled = true;
      btn.innerText = "Verifying ₹5 Payment & Activating Number...";

      try {
        const forensic = await inspectScreenshotAuthenticity(file, true);
        const ocr = await Tesseract.recognize(file, "eng");
        const simPendingWrap = { targetPhone: pendingSimPurchase.phone };
        const check = verifyOcrIntegrityAndFields(ocr.data, forensic, simPendingWrap, SIM_REGISTRATION_PRICE, pendingSimPurchase.phone);

        const imgHash = await getImageHash(file);
        let globalLockCheck = { ok: false, reason: "12-digit UTR / Ref ID saaf dikhai nahi diya" };
        if (check.utrOk) {
          globalLockCheck = await checkAndReserveGlobalScreenshot(imgHash, check.utrNumber, pendingSimPurchase.phone);
        }

        const noTamperOrAi = forensic.isAuthentic && !check.localBoxTampered;
        const tamperFailMsg = check.tamperDetailReason || forensic.reasons[0] || "Whitener / AI Edit Detected";
        const uniqueGlobalOk = check.utrOk && globalLockCheck.ok;
        const dateAndTimeOk = check.hasTodayDate && check.hasValidTime;

        report.style.display = "block";
        report.innerHTML = [
          { ok: noTamperOrAi, label: noTamperOrAi ? "Asli Payment Proof Verified (Koi Whitener / AI Edit Nahi)" : `Check Failed: ${tamperFailMsg}` },
          { ok: uniqueGlobalOk, label: uniqueGlobalOk ? `1-Time Valid Global UTR (${check.utrNumber})` : `Duplicate / UTR Check: ${globalLockCheck.reason}` },
          { ok: check.receiverOk, label: "Receiver Sahi Hai (Sumaiyya Khatoon / 7355055313@ibl)" },
          { ok: check.statusOk && check.amountOk && dateAndTimeOk, label: `Success Status, Amount ₹${SIM_REGISTRATION_PRICE}, Aaj Ki Date & Time` }
        ].map(x => `<div class="${x.ok ? 'pass' : 'fail'}">${x.ok ? '✅' : '❌'} ${x.label}</div>`).join("");

        if (noTamperOrAi && uniqueGlobalOk && check.receiverOk && check.statusOk && check.amountOk && dateAndTimeOk) {
          await commitGlobalScreenshotLock(globalLockCheck.safeHashKey, check.utrNumber, pendingSimPurchase.phone, SIM_REGISTRATION_PRICE);

          const regMap = getLocalRegisteredNumbers();
          const newSimObj = {
            phone: pendingSimPurchase.phone,
            ownerName: pendingSimPurchase.ownerName,
            gmail: pendingSimPurchase.gmail || "",
            state: pendingSimPurchase.state,
            active: true,
            welcomeClaimed: false,
            utr: check.utrNumber,
            registeredAt: Date.now()
          };
          regMap[pendingSimPurchase.phone] = newSimObj;
          registeredNumbersCache[pendingSimPurchase.phone] = newSimObj;
          saveLocalRegisteredNumbers(regMap);
          localStorage.setItem(getUserGmailStorageKey(newSimObj.phone), newSimObj.gmail);
          await dbPut(`registered_numbers/${pendingSimPurchase.phone}`, newSimObj);

          closeFullScreenQr();
          selectedProofFile = null;
          document.getElementById("simPayMethodsBox").classList.remove("active");
          document.getElementById("simSuccessSummary").innerHTML = `
            Number: <b>${newSimObj.phone}</b><br>
            Owner Name: <b>${newSimObj.ownerName}</b><br>
            Gmail: <b>${newSimObj.gmail}</b><br>
            State: <b>${newSimObj.state}</b><br>
            UTR: <b>${check.utrNumber}</b>
          `;
          document.getElementById("simSuccessBox").style.display = "block";
        } else {
          alert(`SIM Activation Failed: ${!noTamperOrAi ? tamperFailMsg : (!uniqueGlobalOk ? globalLockCheck.reason : "₹5 payment proof verify nahi hua.")}`);
        }
      } catch (e) {
        alert("Image scan error. Saaf photo upload karein.");
      }

      btn.disabled = false;
      btn.innerText = "Verify Payment & Activate";
      return;
    }

    restoreValid4HrPendingOrder();
    const pendingRaw = localStorage.getItem(getPending4HrKey());
    const pendingData = pendingRaw ? JSON.parse(pendingRaw) : null;
    const within4Hours = Boolean(
      pendingData &&
      pendingData.expiresAt &&
      Date.now() <= pendingData.expiresAt &&
      pendingData.targetPhone === currentUserPhone
    );

    if (!file || !selectedPlan || !within4Hours) {
      showFinalStatus(false, null, "Is login number par koi valid recharge session nahi mila.");
      return;
    }

    if (selectedPlan.kind === "DATAPACK" && !hasActiveBasePlanForDataPack()) {
      showFinalStatus(false, null, "Aapke paas abhi koi active base plan nahi hai, isliye Data Pack activate nahi ho sakta.");
      return;
    }

    btn.disabled = true;
    btn.innerText = "Scanning Whitener, AI Check & UTR...";

    try {
      const allowOtherPhonePhoto = (activePaymentChannel === "QR");

      const forensic = await inspectScreenshotAuthenticity(file, allowOtherPhonePhoto);
      const ocr = await Tesseract.recognize(file, "eng");
      const check = verifyOcrIntegrityAndFields(ocr.data, forensic, pendingData, selectedPlan.price, currentUserPhone);

      const imgHash = await getImageHash(file);
      let globalLockCheck = { ok: false, reason: "12-digit UTR / Ref ID saaf dikhai nahi diya" };
      if (check.utrOk) {
        globalLockCheck = await checkAndReserveGlobalScreenshot(imgHash, check.utrNumber, currentUserPhone);
      }

      const noTamperOrAi = forensic.isAuthentic && !check.localBoxTampered;
      const tamperFailMsg = check.tamperDetailReason || forensic.reasons[0] || "Whitener / AI Edit Detected";
      const uniqueGlobalOk = check.utrOk && globalLockCheck.ok;
      const phoneBoundOk = check.sessionOwnerOk && check.screenshotPhoneMatchOk;
      const dateAndTimeOk = check.hasTodayDate && check.hasValidTime;

      report.style.display = "block";
      report.innerHTML = [
        { ok: noTamperOrAi, label: noTamperOrAi ? (forensic.isExternalPhoto ? "User 2 Ki Saaf Photo Verified (Koi Whitener / AI Edit Nahi)" : "Asli Screenshot Verified (Koi Whitener / AI Edit Nahi)") : `Check Failed: ${tamperFailMsg}` },
        { ok: uniqueGlobalOk, label: uniqueGlobalOk ? `1-Time Valid Global UTR (${check.utrNumber})` : `Duplicate / UTR Check: ${globalLockCheck.reason}` },
        { ok: phoneBoundOk, label: `User 1 Recharge Session (${currentUserPhone})` },
        { ok: within4Hours, label: "4 Ghante Ke Andar Valid Session Hai" },
        { ok: check.receiverOk, label: "Receiver Sahi Hai (Sumaiyya Khatoon / 7355055313@ibl)" },
        { ok: check.statusOk && check.amountOk && dateAndTimeOk, label: `Success Status, Amount ₹${selectedPlan.price}, Aaj Ki Date & Time` }
      ].map(x => `<div class="${x.ok ? 'pass' : 'fail'}">${x.ok ? '✅' : '❌'} ${x.label}</div>`).join("");

      if (
        noTamperOrAi &&
        uniqueGlobalOk &&
        phoneBoundOk &&
        within4Hours &&
        check.receiverOk &&
        check.statusOk &&
        check.amountOk &&
        dateAndTimeOk
      ) {
        await commitGlobalScreenshotLock(globalLockCheck.safeHashKey, check.utrNumber, currentUserPhone, selectedPlan.price);

        processUpcomingQueueIfExpired();
        const cur = getUserAccountData();
        const addMs = selectedPlan.days * 24 * 60 * 60 * 1000;
        const now = Date.now();
        const currentMaxUntil = Math.max(cur.calendarUntil || 0, cur.weatherUntil || 0, cur.gameUntil || 0);

        let newRecord;

        if (selectedPlan.kind === "DATAPACK") {
          const dpTotalMb = Math.round((selectedPlan.totalGb || 0) * MB_PER_GB);
          const dpDailyMb = Math.min(dpTotalMb, Math.round((selectedPlan.perDayGb || 0) * MB_PER_GB));
          const dpExpires = Math.min(currentMaxUntil, now + addMs);

          cur.activeDataPack = {
            id: selectedPlan.id,
            price: selectedPlan.price,
            days: selectedPlan.days,
            totalGb: selectedPlan.totalGb,
            perDayGb: selectedPlan.perDayGb,
            totalRemainingMb: dpTotalMb,
            todayRemainingMb: dpDailyMb,
            lastResetDate: getTodayDateKey(),
            expiresAt: dpExpires
          };
          cur.lastMbTickAt = now;

          newRecord = {
            type: "SUCCESS",
            kind: "DATAPACK",
            id: selectedPlan.id,
            phone: currentUserPhone,
            price: selectedPlan.price,
            days: selectedPlan.days,
            benefit: "DATA_ADDON",
            networkType: "4G",
            totalGb: selectedPlan.totalGb,
            perDayGb: selectedPlan.perDayGb,
            utr: check.utrNumber,
            rechargedAt: now,
            expiresAt: dpExpires
          };
        } else {
          const netType = selectedPlan.networkType || "4G";
          const totalMb = netType === "4G" ? Math.round((selectedPlan.totalGb || 0) * MB_PER_GB) : 0;
          const dailyMb = netType === "4G" ? Math.min(totalMb, Math.round((selectedPlan.perDayGb || 0) * MB_PER_GB)) : 0;

          newRecord = {
            type: "SUCCESS",
            kind: "PLAN",
            id: selectedPlan.id,
            phone: currentUserPhone,
            price: selectedPlan.price,
            days: selectedPlan.days,
            benefit: selectedPlan.benefit,
            networkType: netType,
            totalGb: selectedPlan.totalGb || 0,
            perDayGb: selectedPlan.perDayGb || 0,
            utr: check.utrNumber,
            rechargedAt: now,
            expiresAt: currentMaxUntil > now ? (currentMaxUntil + addMs) : (now + addMs)
          };

          if (currentMaxUntil > now) {
            cur.upcomingPlan = {
              id: selectedPlan.id,
              price: selectedPlan.price,
              days: selectedPlan.days,
              benefit: selectedPlan.benefit,
              networkType: netType,
              totalGb: selectedPlan.totalGb || 0,
              perDayGb: selectedPlan.perDayGb || 0,
              utr: check.utrNumber,
              queuedAt: now
            };
          } else {
            applyBenefitExpiry(cur, selectedPlan.benefit, now + addMs);
            cur.basePlanData = {
              networkType: netType,
              totalGb: selectedPlan.totalGb || 0,
              perDayGb: selectedPlan.perDayGb || 0,
              totalRemainingMb: totalMb,
              todayRemainingMb: dailyMb,
              lastResetDate: getTodayDateKey()
            };
            cur.lastMbTickAt = now;
            cur.lastPlan = newRecord;
            cur.activePlanRecord = newRecord;
          }
          cur.expiredNoticePlan = null;
        }

        saveUserAccountData(cur);

        localStorage.removeItem(getPending4HrKey());
        renderPending4HrBanner(null);
        activeSessionId = null;
        selectedProofFile = null;

        refreshModuleLocks();
        renderMyPlanTab();
        backToPlansList();
        showFinalStatus(true, newRecord);
      } else {
        let reasonMsg = "Payment proof verify nahi ho paaya.";
        if (!noTamperOrAi) {
          reasonMsg = tamperFailMsg;
        } else if (!uniqueGlobalOk) {
          reasonMsg = globalLockCheck.reason || "Yeh photo/screenshot ya UTR pehle hi use ho chuka hai.";
        } else if (!check.receiverOk) {
          reasonMsg = "Photo me receiver (Sumaiyya Khatoon / 7355055313@ibl) saaf dikhai nahi de raha.";
        } else if (!check.amountOk || !check.statusOk) {
          reasonMsg = `Photo me ₹${selectedPlan.price} ka Paid/Successful status saaf dikhai nahi diya.`;
        } else if (!dateAndTimeOk) {
          reasonMsg = "Photo me aaj ki date aur abhi ka samay (4 ghante ke andar) saaf dikhai nahi diya.";
        }
        showFinalStatus(false, null, reasonMsg);
      }
    } catch (e) {
      showFinalStatus(false, null, "Image scan error. Saaf aur seedhi photo ya screenshot upload karein.");
    }

    btn.disabled = false;
    btn.innerText = "Verify Payment & Activate";
  }
</script>

</body>
</html>















