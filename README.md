<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>VUP-19 Career Development Report — FY-26</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.5.1/dist/chart.umd.min.js"></script>
<style>
*{margin:0;padding:0;box-sizing:border-box}
:root{--navy:#0a0e27;--dark-bg:#050816;--neon-red:#ff2040;--neon-red-glow:rgba(255,32,64,0.4);--accent-white:#f0f4ff;--text-muted:#94a0c0;--card-bg:rgba(12,16,45,0.92);--card-border:rgba(255,32,64,0.2);--green:#10b981;--gold:#f59e0b;--blue:#3b82f6;--font-header:'Segoe UI','Arial Black',Arial,sans-serif;--font-body:'Segoe UI',Arial,sans-serif}
html,body{width:100%;height:100%;background:var(--dark-bg);color:var(--accent-white);font-family:var(--font-body);overflow:hidden;user-select:none}
#slideshow{position:relative;width:100vw;height:100vh;overflow:hidden}
.slide{position:absolute;top:0;left:0;width:100%;height:100%;display:flex;flex-direction:column;justify-content:center;align-items:center;padding:15px 30px 75px 30px;opacity:0;visibility:hidden;pointer-events:none;transform:scale(0.96) translateY(20px);transition:opacity 0.4s ease,transform 0.4s ease,visibility 0.4s ease;overflow-y:auto;overflow-x:hidden;background:var(--dark-bg)}
.slide.active{opacity:1;visibility:visible;pointer-events:auto;transform:scale(1) translateY(0);z-index:10}
.slide.exit-left{opacity:0;transform:translateX(-100%) scale(0.94)}
.slide.exit-right{opacity:0;transform:translateX(100%) scale(0.94)}
.slide.enter-left{opacity:0;transform:translateX(-100%) scale(0.94)}
.slide.enter-right{opacity:0;transform:translateX(100%) scale(0.94)}
.global-ember-layer{position:fixed;inset:0;pointer-events:none;z-index:9999;overflow:hidden}
.g-ember{position:absolute;border-radius:50%;background:radial-gradient(circle,#ff6b35,#ff2040);opacity:0;box-shadow:0 0 10px rgba(255,32,64,0.7);animation:gEmberFloat 8s ease-in-out infinite}
@keyframes gEmberFloat{0%{opacity:0;transform:translateY(0) scale(0.4)}15%{opacity:0.8}70%{opacity:0.5}100%{opacity:0;transform:translateY(-500px) translateX(80px) scale(2)}}
#nav-dots{position:fixed;right:14px;top:50%;transform:translateY(-50%);z-index:1000;display:flex;flex-direction:column;gap:8px}
#nav-dots button{width:11px;height:11px;border-radius:50%;border:2px solid var(--neon-red);background:transparent;cursor:pointer;transition:all 0.3s ease;position:relative}
#nav-dots button:hover,#nav-dots button.active{background:var(--neon-red);box-shadow:0 0 14px var(--neon-red-glow);transform:scale(1.3)}
#nav-dots button .dot-label{display:none;position:absolute;right:20px;top:50%;transform:translateY(-50%);white-space:nowrap;font-size:10px;color:var(--accent-white);background:rgba(0,0,0,0.85);padding:2px 8px;border-radius:4px;border:1px solid var(--neon-red);pointer-events:none}
#nav-dots button:hover .dot-label{display:block}
#nav-arrows{position:fixed;bottom:14px;left:50%;transform:translateX(-50%);z-index:1000;display:flex;gap:18px;align-items:center}
#nav-arrows button{background:rgba(255,32,64,0.2);border:1px solid var(--neon-red);color:var(--accent-white);font-size:18px;width:40px;height:40px;border-radius:50%;cursor:pointer;transition:all 0.3s ease;display:flex;align-items:center;justify-content:center;backdrop-filter:blur(6px)}
#nav-arrows button:hover{background:var(--neon-red);box-shadow:0 0 24px var(--neon-red-glow);transform:scale(1.1)}
#slide-counter{font-size:13px;color:var(--text-muted);letter-spacing:1px;min-width:56px;text-align:center;font-weight:700}
.slide-title{font-family:var(--font-header);font-size:clamp(1.3rem,2.2vw,1.8rem);color:var(--accent-white);text-transform:uppercase;letter-spacing:2px;margin-bottom:2px;text-shadow:0 0 30px rgba(255,32,64,0.2);text-align:center}
.section-accent{width:50px;height:3px;background:var(--neon-red);margin:0 auto 12px auto;box-shadow:0 0 12px var(--neon-red-glow);flex-shrink:0}
.content-area{width:100%;max-width:1180px;display:flex;flex-direction:column;align-items:center;flex:1;justify-content:center}

/* COVER */
#slide-0{background:linear-gradient(135deg,#050816 0%,#0a0e27 30%,#1a1040 70%,#0d0a2a 100%);overflow:hidden}
.phoenix-container{position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none;overflow:hidden;z-index:1}
.phoenix-bird{position:absolute;width:300px;height:auto;top:6%;left:-340px;opacity:0;animation:phoenixFlightPath 5.5s cubic-bezier(0.42,0.0,0.58,1.0) forwards,phoenixGlow 2.5s ease-in-out 5s infinite alternate;filter:drop-shadow(0 0 50px rgba(255,60,30,0.7))}
@keyframes phoenixFlightPath{0%{opacity:0;transform:translate(0,80px) scale(0.3) rotate(-12deg)}15%{opacity:1;transform:translate(120px,10px) scale(0.7) rotate(2deg)}35%{transform:translate(320px,-30px) scale(0.95) rotate(-1deg)}55%{transform:translate(520px,5px) scale(1.05) rotate(1deg)}75%{transform:translate(720px,-15px) scale(1.08) rotate(-0.5deg)}100%{opacity:1;transform:translate(900px,0px) scale(1.1) rotate(0deg)}}
@keyframes phoenixGlow{0%{filter:drop-shadow(0 0 30px rgba(255,60,30,0.5));opacity:0.9}100%{filter:drop-shadow(0 0 60px rgba(255,32,64,0.9));opacity:1}}
.phoenix-wing-up{transform-origin:160px 90px;animation:wingFlapUp 0.3s ease-in-out infinite alternate}
.phoenix-wing-down{transform-origin:160px 90px;animation:wingFlapDown 0.3s ease-in-out infinite alternate}
@keyframes wingFlapUp{0%{transform:rotate(-8deg)}100%{transform:rotate(18deg)}}
@keyframes wingFlapDown{0%{transform:rotate(8deg)}100%{transform:rotate(-18deg)}}
.phoenix-tail{transform-origin:180px 200px;animation:tailSway 1.2s ease-in-out infinite alternate}
@keyframes tailSway{0%{transform:rotate(-3deg)}100%{transform:rotate(3deg)}}
.phoenix-body-group{animation:bodyBob 0.6s ease-in-out infinite alternate}
@keyframes bodyBob{0%{transform:translateY(0)}100%{transform:translateY(-4px)}}
.cover-title{font-family:var(--font-header);font-size:clamp(1.8rem,4.5vw,3.8rem);text-align:center;text-transform:uppercase;letter-spacing:3px;color:var(--accent-white);text-shadow:0 0 40px rgba(255,32,64,0.4);position:relative;z-index:2;line-height:1.2;animation:fadeInUp 1.2s ease 0.8s both}
.cover-sub{font-size:clamp(1.2rem,2vw,1.8rem);color:var(--accent-white);letter-spacing:4px;text-transform:uppercase;margin-top:10px;position:relative;z-index:2;animation:fadeInUp 1.2s ease 1.4s both;font-family:var(--font-header)}
.cover-divider{width:200px;height:2px;background:linear-gradient(90deg,transparent,var(--neon-red),transparent);margin:16px 0;position:relative;z-index:2;animation:fadeInUp 1.2s ease 1.8s both;box-shadow:0 0 20px var(--neon-red-glow)}
.cover-footer{font-size:0.7rem;color:var(--text-muted);position:absolute;bottom:80px;z-index:2;letter-spacing:3px;text-transform:uppercase;animation:fadeInUp 1.2s ease 2.2s both}
@keyframes fadeInUp{0%{opacity:0;transform:translateY(30px)}100%{opacity:1;transform:translateY(0)}}

/* REFERENCES */
#slide-1,#slide-2{background:linear-gradient(180deg,#050816 0%,#0a0e27 100%)}
.ref-list{list-style:none;max-width:850px;width:100%}
.ref-list li{padding:10px 14px;margin:6px 0;border-left:3px solid var(--neon-red);background:var(--card-bg);border-radius:0 8px 8px 0;font-size:clamp(0.8rem,1.05vw,0.95rem);color:var(--accent-white);transition:all 0.3s ease}
.ref-list li:hover{border-left-width:6px;background:rgba(255,32,64,0.12);transform:translateX(4px)}

/* AGENDA */
.agenda-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;max-width:1000px;width:100%}
.agenda-item{background:var(--card-bg);border:1px solid var(--card-border);border-radius:10px;padding:12px 16px;font-size:clamp(0.8rem,1vw,0.9rem);color:var(--accent-white);display:flex;align-items:center;gap:10px;transition:all 0.3s ease;cursor:pointer}
.agenda-item .num{font-family:var(--font-header);color:var(--neon-red);font-size:1.05rem;min-width:24px}
.agenda-item:hover{border-color:var(--neon-red);transform:translateX(4px);background:rgba(255,32,64,0.1);box-shadow:0 0 16px rgba(255,32,64,0.15)}
.agenda-item .click-icon{font-size:0.7rem;color:var(--text-muted);margin-left:auto;opacity:0;transition:opacity 0.3s ease}
.agenda-item:hover .click-icon{opacity:1;color:var(--neon-red)}

/* BENCHMARKS */
#slide-3{background:linear-gradient(180deg,#0a0e27 0%,#1a1040 100%)}
.benchmark-grid{display:grid;grid-template-columns:1fr 1fr;gap:20px;max-width:960px;width:100%}
.benchmark-card{background:var(--card-bg);border:1px solid var(--card-border);border-radius:12px;padding:18px 22px;text-align:center;position:relative}
.benchmark-card.legacy-active{border:2px solid var(--neon-red);box-shadow:0 0 25px var(--neon-red-glow);background:rgba(20,15,45,0.95)}
.benchmark-card h3{font-family:var(--font-header);color:var(--neon-red);font-size:1.05rem;margin-bottom:10px;letter-spacing:1px}
.benchmark-row{display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px solid rgba(255,255,255,0.06);font-size:0.95rem}
.benchmark-row:last-child{border-bottom:none}
.benchmark-row .label{color:var(--text-muted)}
.benchmark-row .value{font-family:var(--font-header);color:var(--accent-white);font-size:1.05rem}
.benchmark-row .value.high{color:var(--green)}.benchmark-row .value.bic{color:var(--gold)}
.rea-note-box{max-width:960px;width:100%;margin-top:14px;background:rgba(12,16,45,0.95);border:1px solid rgba(255,32,64,0.4);border-radius:12px;padding:14px 18px;text-align:left;box-shadow:0 8px 25px rgba(0,0,0,0.5)}
.rea-note-header{font-family:var(--font-header);font-size:0.95rem;color:#f59e0b;letter-spacing:1px;margin-bottom:8px;display:flex;align-items:center;gap:8px}
.rea-note-list{list-style:none;display:flex;flex-direction:column;gap:6px;font-size:clamp(0.78rem,0.9vw,0.85rem);color:var(--accent-white);line-height:1.4}
.rea-note-list li{padding-left:16px;position:relative}
.rea-note-list li::before{content:'•';position:absolute;left:0;color:var(--neon-red);font-weight:bold;font-size:1.1rem;line-height:1}
.vup-callout-pill{display:inline-flex;align-items:center;gap:6px;background:rgba(255,32,64,0.15);border:1px solid var(--neon-red);color:#fff;padding:4px 14px;border-radius:18px;font-size:0.78rem;font-weight:700;margin-top:10px;box-shadow:0 0 12px var(--neon-red-glow)}

/* RETENTION / ATTRITION / CDB */
#slide-4,#slide-5,#slide-6{background:linear-gradient(180deg,#050816 0%,#0a0e27 100%)}
#slide-4 .content-area,#slide-5 .content-area,#slide-6 .content-area{justify-content:center}
.retention-toggle-container{display:flex;justify-content:center;gap:12px;margin-bottom:12px}
.retention-toggle-btn{padding:7px 22px;border:1px solid rgba(255,32,64,0.4);background:rgba(12,16,45,0.85);color:var(--accent-white);font-family:var(--font-header);font-size:0.78rem;border-radius:20px;cursor:pointer;transition:all 0.3s ease;letter-spacing:1px;text-transform:uppercase}
.retention-toggle-btn.active,.retention-toggle-btn:hover{background:var(--neon-red);box-shadow:0 0 20px var(--neon-red-glow);color:#fff;border-color:var(--neon-red)}
.ppt-chart-card{background:#0b0f19;border:1px solid rgba(255,255,255,0.08);border-radius:14px;padding:14px 20px;max-width:1120px;width:100%;box-shadow:0 10px 30px rgba(0,0,0,0.6)}
.ppt-chart-header{text-align:center;margin-bottom:6px}
.ppt-chart-header h2{font-family:var(--font-header);font-size:clamp(1.1rem,1.8vw,1.5rem);color:#f59e0b;text-shadow:0 0 15px rgba(245,158,11,0.3);letter-spacing:1px}
.ppt-chart-header p{font-size:0.8rem;color:#8892b0;margin-top:2px;font-weight:600;min-height:18px}
.ppt-chart-header p.warning{color:#ff2040;text-shadow:0 0 12px rgba(255,32,64,0.5)}
.ppt-chart-container{position:relative;width:100%;height:36vh;min-height:240px;max-height:320px}
.ppt-legend{display:flex;justify-content:center;gap:20px;margin-top:6px;font-size:0.8rem;font-weight:600}
.ppt-legend .item{display:flex;align-items:center;gap:6px}
.ppt-legend .box{width:12px;height:12px;border-radius:3px;box-shadow:0 0 6px rgba(0,0,0,0.5)}
.status-pill-badge{display:inline-flex;align-items:center;gap:6px;background:rgba(16,185,129,0.15);border:1px solid #10b981;color:#10b981;padding:3px 14px;border-radius:16px;font-size:0.8rem;font-weight:700;margin-top:4px;box-shadow:0 0 12px rgba(16,185,129,0.2)}

/* PIE CHARTS */
#slide-7,#slide-8{background:linear-gradient(135deg,#050816 0%,#0a0e27 50%,#1a1040 100%)}
#slide-7 .content-area,#slide-8 .content-area{justify-content:center}
.pie-split-layout{display:grid;grid-template-columns:1.1fr 0.9fr;gap:20px;width:100%;max-width:1120px;align-items:center}
.pie-chart-card{background:var(--card-bg);border:1px solid var(--card-border);border-radius:14px;padding:16px;display:flex;flex-direction:column;align-items:center;position:relative;box-shadow:0 10px 30px rgba(0,0,0,0.5)}
.pie-chart-wrapper{position:relative;width:100%;height:38vh;min-height:240px;max-height:300px;filter:drop-shadow(0 14px 20px rgba(0,0,0,0.85))}
.pie-legend-grid{display:flex;flex-direction:column;gap:8px;width:100%}
.pie-legend-item{background:rgba(12,16,45,0.85);border:1px solid rgba(255,255,255,0.08);border-radius:8px;padding:10px 14px;display:flex;justify-content:space-between;align-items:center;transition:all 0.3s ease}
.pie-legend-item:hover{border-color:var(--neon-red);transform:translateX(4px);background:rgba(255,32,64,0.08)}
.pie-legend-left{display:flex;align-items:center;gap:10px}
.pie-color-dot{width:12px;height:12px;border-radius:3px;box-shadow:0 0 8px rgba(255,255,255,0.2)}
.pie-legend-title{font-size:0.82rem;color:var(--accent-white);font-weight:600}
.pie-legend-val{font-family:var(--font-header);font-size:1.1rem;color:#f59e0b;font-weight:700}

/* SLIDE 9 — PRD & SEAOS TABLES */
#slide-9{background:linear-gradient(180deg,#050816 0%,#0a0e27 100%)}
#slide-9 .content-area{justify-content:center;align-items:center}
.prd-card-container{background:rgba(10,14,35,0.85);border:1px solid rgba(255,32,64,0.25);border-radius:16px;padding:22px 28px;width:100%;max-width:1100px;box-shadow:0 15px 40px rgba(0,0,0,0.7);display:flex;flex-direction:column;align-items:center}
.tbl-section{width:100%;display:none;margin-top:10px}
.tbl-section.active-table{display:block}
.tbl-wrap{width:100%;max-height:48vh;overflow-y:auto;border-radius:12px;border:1px solid rgba(255,32,64,0.3);box-shadow:0 10px 30px rgba(0,0,0,0.6);background:var(--card-bg)}
.tbl{width:100%;table-layout:fixed;border-collapse:collapse;font-size:clamp(0.72rem,0.85vw,0.8rem)}
.tbl th{background:#b91c1c;color:#ffffff;padding:10px 14px;text-align:left;font-family:var(--font-header);font-size:0.75rem;letter-spacing:1px;text-transform:uppercase;position:sticky;top:0;z-index:2}
.tbl td{padding:8px 14px;border-bottom:1px solid rgba(255,255,255,0.06);color:#ffffff;font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;vertical-align:middle}
.tbl tr:last-child td{border-bottom:none}
.tbl tr:hover td{background:rgba(255,32,64,0.08)}
.tbl th:nth-child(1), .tbl td:nth-child(1) { width: 14%; }
.tbl th:nth-child(2), .tbl td:nth-child(2) { width: 36%; }
.tbl th:nth-child(3), .tbl td:nth-child(3) { width: 18%; }
.tbl th:nth-child(4), .tbl td:nth-child(4) { width: 32%; }
.status-pill{display:inline-block;padding:4px 12px;border-radius:12px;font-size:0.72rem;font-weight:700;letter-spacing:0.4px;text-align:center}
.status-pill.orders{background:rgba(37,99,235,0.25);color:#60a5fa;border:1px solid rgba(96,165,250,0.5)}
.status-pill.med-sep,.status-pill.sep{background:rgba(185,28,28,0.25);color:#f87171;border:1px solid rgba(248,113,113,0.5)}
.status-pill.fleet-res{background:rgba(245,158,11,0.25);color:#fbbf24;border:1px solid rgba(251,191,36,0.5)}
.status-pill.limdu{background:rgba(147,51,234,0.25);color:#c084fc;border:1px solid rgba(192,132,252,0.5)}
.status-pill.reenlist{background:rgba(16,185,129,0.25);color:#34d399;border:1px solid rgba(52,211,153,0.5)}

/* SLIDE 10 — VOW (CENTERED CHECKLIST ITEMS) */
#slide-10{background:linear-gradient(180deg,#050816 0%,#0a0e27 100%)}
#slide-10 .content-area{justify-content:center;align-items:center}
.vow-single-container{display:flex;flex-direction:column;align-items:center;max-width:800px;width:100%}
.vow-single-circle{position:relative;width:130px;height:130px;margin-bottom:14px}
.vow-single-circle svg{transform:rotate(-90deg);width:100%;height:100%}
.circle-bg-single{fill:none;stroke:rgba(255,255,255,0.08);stroke-width:8}
.circle-progress-single{fill:none;stroke:#10b981;stroke-width:8;stroke-linecap:round;stroke-dasharray:560;stroke-dashoffset:560;filter:drop-shadow(0 0 12px rgba(16,185,129,0.7))}
.vow-circle-text{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-family:var(--font-header);font-size:2.2rem;color:#10b981;font-weight:800;text-shadow:0 0 20px rgba(16,185,129,0.6)}
.vow-checklist{display:flex;flex-direction:column;gap:8px;width:100%;max-width:520px;margin-bottom:14px;align-items:center;text-align:center}
.vow-check-item{display:flex;align-items:center;justify-content:center;gap:10px;font-size:0.9rem;color:#10b981;font-weight:600;text-align:center}
.vow-check-icon{width:18px;height:18px;border-radius:50%;border:2px solid #10b981;display:flex;align-items:center;justify-content:center;font-size:0.65rem;flex-shrink:0;box-shadow:0 0 8px rgba(16,185,129,0.3)}
.vow-goal-card{background:rgba(12,16,45,0.95);border:1px solid rgba(245,158,11,0.3);border-radius:12px;padding:10px 18px;width:100%;max-width:720px;box-shadow:0 6px 20px rgba(0,0,0,0.5);margin-top:4px;text-align:center}
.vow-goal-title{font-size:0.85rem;color:#f59e0b;font-weight:700;margin-bottom:4px;display:flex;align-items:center;justify-content:center;gap:6px}
.vow-goal-desc{font-size:0.78rem;color:var(--text-muted);line-height:1.4}

/* NAVADMIN CARDS */
#slide-11{background:linear-gradient(180deg,#0a0e27 0%,#050816 100%)}
#slide-11 .content-area{justify-content:center}
.nav-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;max-width:1120px;width:100%}
.nav-card{background:var(--card-bg);border:1px solid var(--card-border);border-radius:12px;padding:16px;transition:all 0.3s ease;cursor:pointer;position:relative;display:flex;flex-direction:column;justify-content:space-between}
.nav-card:hover{transform:translateY(-3px) scale(1.01);border-color:var(--neon-red);box-shadow:0 8px 30px rgba(255,32,64,0.25)}
.nav-card .nn{font-family:var(--font-header);font-size:1.25rem;color:var(--neon-red);letter-spacing:1px}
.nav-card .nt{font-size:0.8rem;margin:6px 0;color:var(--accent-white);line-height:1.3;flex:1}
.nav-card .nd{font-size:0.68rem;color:var(--text-muted);letter-spacing:1px}
.nav-card .click-hint{font-size:0.65rem;color:#f59e0b;margin-top:8px;font-weight:700;display:inline-block;border-bottom:1px dashed #f59e0b}
.navadmin-modal-overlay{position:fixed;inset:0;background:rgba(5,8,22,0.85);backdrop-filter:blur(8px);z-index:10000;display:flex;align-items:center;justify-content:center;padding:20px;opacity:0;visibility:hidden;transition:all 0.3s ease}
.navadmin-modal-overlay.active{opacity:1;visibility:visible}
.navadmin-modal-body{background:rgba(12,16,45,0.98);border:1px solid var(--neon-red);box-shadow:0 0 50px rgba(255,32,64,0.4);border-radius:16px;max-width:820px;width:100%;max-height:85vh;overflow-y:auto;padding:28px 32px;position:relative;color:var(--accent-white)}
.navadmin-modal-close{position:absolute;top:18px;right:22px;background:rgba(255,32,64,0.2);border:1px solid var(--neon-red);color:#fff;width:32px;height:32px;border-radius:50%;font-size:1.1rem;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all 0.3s ease}
.navadmin-modal-close:hover{background:var(--neon-red);box-shadow:0 0 15px var(--neon-red-glow)}
.navadmin-modal-header h3{font-family:var(--font-header);font-size:1.3rem;color:var(--neon-red);letter-spacing:1px;margin-bottom:4px}
.navadmin-modal-header .date-badge{font-size:0.8rem;color:#f59e0b;font-weight:700;margin-bottom:16px;display:inline-block}
.modal-section-title{font-family:var(--font-header);font-size:0.95rem;color:#60a5fa;margin-top:16px;margin-bottom:8px;letter-spacing:1px;text-transform:uppercase;border-bottom:1px solid rgba(255,255,255,0.08);padding-bottom:4px}
.modal-bullet-list{list-style:none;display:flex;flex-direction:column;gap:8px;font-size:0.88rem;line-height:1.5;color:var(--accent-white)}
.modal-bullet-list li{padding-left:18px;position:relative}
.modal-bullet-list li::before{content:'•';position:absolute;left:0;color:var(--neon-red);font-weight:bold}
.fast-takeaway-box{margin-top:22px;background:linear-gradient(135deg,rgba(255,32,64,0.18) 0%,rgba(245,158,11,0.18) 100%);border:2px solid #f59e0b;box-shadow:0 0 25px rgba(245,158,11,0.3);border-radius:12px;padding:16px 20px}
.fast-takeaway-title{font-family:var(--font-header);font-size:1.05rem;color:#f59e0b;letter-spacing:1px;margin-bottom:6px;display:flex;align-items:center;gap:8px}
.fast-takeaway-text{font-size:0.92rem;color:#ffffff;font-weight:700;line-height:1.5}

/* SLIDE 13 — FINAL */
#slide-12{background:radial-gradient(ellipse at center,#1a1040 0%,#0a0e27 60%,#050816 100%);overflow:hidden;display:flex;flex-direction:column;align-items:center;justify-content:center}
.spotlight-glow-s13{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);width:800px;height:450px;background:radial-gradient(ellipse at center,rgba(255,32,64,0.3) 0%,rgba(245,158,11,0.15) 50%,transparent 75%);border-radius:50%;pointer-events:none;filter:blur(40px);z-index:1}
.s13-main-container{position:relative;z-index:2;display:flex;align-items:center;justify-content:center;gap:30px;width:100%;max-width:1100px;padding:0 20px}
.s13-phoenix-left{width:280px;height:280px;flex-shrink:0;display:flex;align-items:center;justify-content:center}
.s13-phoenix-svg{width:100%;height:auto;filter:drop-shadow(0 0 50px rgba(255,60,30,0.9));animation:s13PhoenixFly 6s cubic-bezier(0.4,0,0.2,1) infinite alternate}
@keyframes s13PhoenixFly{0%{transform:translate(-20px,20px) scale(0.85) rotate(-6deg);opacity:0.85}50%{transform:translate(10px,-15px) scale(1.05) rotate(3deg);opacity:1}100%{transform:translate(30px,-35px) scale(0.75) rotate(-10deg);opacity:0.9}}
.s13-text-card{flex:1;text-align:center;padding:32px 40px;background:rgba(12,16,45,0.92);border:2px solid var(--neon-red);border-radius:20px;box-shadow:0 0 50px rgba(255,32,64,0.4);backdrop-filter:blur(12px)}
.s13-title{font-family:var(--font-header);font-size:clamp(1.6rem,3.2vw,2.5rem);color:#ffffff;text-transform:uppercase;letter-spacing:2px;text-shadow:0 0 30px rgba(255,32,64,0.7);line-height:1.3;margin-bottom:14px}
.s13-subtitle{font-size:clamp(0.95rem,1.4vw,1.2rem);color:#f59e0b;font-weight:700;letter-spacing:1px;line-height:1.5;text-shadow:0 0 15px rgba(245,158,11,0.4)}
.s13-export-row{display:flex;gap:16px;justify-content:center;margin-top:22px}
.s13-export-btn{padding:10px 28px;border:2px solid var(--neon-red);background:rgba(255,32,64,0.12);color:var(--accent-white);font-family:var(--font-header);font-size:0.85rem;border-radius:24px;cursor:pointer;transition:all 0.3s ease;letter-spacing:1px;text-transform:uppercase;box-shadow:0 0 10px rgba(255,32,64,0.2)}
.s13-export-btn:hover{background:var(--neon-red);box-shadow:0 0 25px var(--neon-red-glow);color:#fff;transform:scale(1.04)}

@media(max-width:1024px){.slide{padding:20px 20px 75px 20px}.agenda-grid,.benchmark-grid{grid-template-columns:1fr}.pie-split-layout{grid-template-columns:1fr;gap:16px}.phoenix-bird{width:220px}.nav-grid{grid-template-columns:1fr 1fr}.s13-main-container{flex-direction:column;gap:15px}.s13-phoenix-left{width:180px;height:180px}.s13-text-card{padding:20px}}
@media(max-width:768px){.phoenix-bird{width:160px;top:10%}}
@media(max-width:640px){.slide{padding:14px 10px 70px 10px;padding-top:30px}.phoenix-bird{width:110px;top:14%}#nav-dots{right:6px;gap:5px}#nav-dots button{width:7px;height:7px}#nav-arrows{bottom:12px;gap:10px}#nav-arrows button{width:32px;height:32px;font-size:14px}.nav-grid{grid-template-columns:1fr}.cover-title{font-size:clamp(1.4rem,6vw,2rem);letter-spacing:2px}.tbl{font-size:0.65rem}.tbl th,.tbl td{padding:6px 8px}}
@media(max-width:480px){.slide{padding:10px 6px 70px 6px;padding-top:28px}.slide-title{font-size:clamp(1rem,4.2vw,1.2rem);letter-spacing:1px}.phoenix-bird{width:85px;top:16%}.benchmark-card{padding:14px}#nav-dots{display:none}}
</style>
</head>
<body>
<div class="global-ember-layer" id="globalEmbers"></div>
<div id="slideshow">

<!-- SLIDE 0 — COVER -->
<div class="slide active" id="slide-0" data-slide="0">
<div class="phoenix-container">
<svg class="phoenix-bird" viewBox="0 0 400 300" fill="none" xmlns="http://www.w3.org/2000/svg">
<defs>
<linearGradient id="bg" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#ff6b35"/><stop offset="40%" stop-color="#ff2040"/><stop offset="100%" stop-color="#ffd700"/></linearGradient>
<linearGradient id="wg" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#ff4500"/><stop offset="50%" stop-color="#ff2040"/><stop offset="100%" stop-color="#ff8c00"/></linearGradient>
<linearGradient id="tg" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#ff2040"/><stop offset="50%" stop-color="#ff6b35"/><stop offset="100%" stop-color="#ffd700"/></linearGradient>
<radialGradient id="gg" cx="50%" cy="50%" r="50%"><stop offset="0%" stop-color="#ff2040" stop-opacity="0.3"/><stop offset="100%" stop-color="#ff2040" stop-opacity="0"/></radialGradient>
<filter id="gl"><feGaussianBlur stdDeviation="3"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
<filter id="sg"><feGaussianBlur stdDeviation="6"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
</defs>
<ellipse class="phoenix-fire-aura" cx="200" cy="130" rx="140" ry="110" fill="url(#gg)" opacity="0.5" filter="url(#sg)"/>
<g class="phoenix-tail" filter="url(#gl)">
<path d="M180 210 Q160 260 120 290 Q140 270 155 240 Q150 250 130 275 Q155 255 170 225 Z" fill="url(#tg)" opacity="0.9"/>
<path d="M190 215 Q185 270 160 305 Q172 285 178 255 Q175 265 165 290 Q178 270 185 240 Z" fill="url(#tg)" opacity="0.8"/>
<path d="M200 215 Q205 250 200 275 Q210 255 210 235 Z" fill="url(#tg)" opacity="0.7"/>
</g>
<g class="phoenix-body-group">
<ellipse cx="200" cy="130" rx="65" ry="45" fill="url(#bg)" filter="url(#gl)"/><ellipse cx="205" cy="138" rx="40" ry="25" fill="#ff8c00" opacity="0.4"/>
<circle cx="250" cy="92" r="28" fill="url(#bg)" filter="url(#gl)"/><circle cx="260" cy="87" r="5" fill="#fff"/><circle cx="262" cy="86" r="2.5" fill="#111"/>
<path d="M275 90 L298 85 L275 96 Z" fill="#ffd700" filter="url(#gl)"/>
<path d="M240 68 Q235 48 225 35 Q238 45 242 60 Q245 50 248 38 Q250 50 248 65 Z" fill="url(#wg)" opacity="0.9"/>
<path d="M248 70 Q250 52 255 40 Q256 52 253 66 Z" fill="url(#wg)" opacity="0.8"/>
<path d="M230 105 Q240 85 245 95 Q242 108 232 115 Z" fill="url(#bg)"/>
<g class="phoenix-wing-up" filter="url(#gl)">
<path d="M170 100 Q120 50 60 30 Q110 55 145 80 Q120 65 75 50 Q115 75 150 95 Q130 80 95 65 Q135 88 160 105 Z" fill="url(#wg)" opacity="0.95"/>
</g>
<g class="phoenix-wing-down" filter="url(#gl)">
<path d="M165 130 Q110 160 50 185 Q100 165 140 145 Q115 155 70 170 Q110 152 148 138 Q125 148 88 160 Q130 145 160 130 Z" fill="url(#wg)" opacity="0.85"/>
</g>
</g>
</svg>
</div>
<div class="cover-title">VUP-19 (SHORE)<br/>CAREER DEVELOPMENT REPORT</div>
<div class="cover-sub">Quarter 3</div>
<div class="cover-divider"></div>
<div class="cover-footer">Quarterly Retention Fiscal Year 2026</div>
</div>

<!-- SLIDE 1 — REFERENCES (NO EMOJIS) -->
<div class="slide" id="slide-1" data-slide="1">
<div class="content-area">
<h2 class="slide-title">References</h2>
<div class="section-accent"></div>
<ul class="ref-list">
<li>Career Counselor Handbook, NAVPERS 15878O</li>
<li>Navy Enlisted Retention and Career Development Program</li>
<li>OPNAVINST 1040.11G — Retention Excellence Award</li>
<li>NAVADMIN 046/26</li>
<li>VOW (Veterans Opportunity to Work) Compliance Guidelines</li>
<li>DMDC / Transition Compliance Standards</li>
</ul>
</div>
</div>

<!-- SLIDE 2 — AGENDA -->
<div class="slide" id="slide-2" data-slide="2">
<div class="content-area">
<h2 class="slide-title">Agenda</h2>
<div class="section-accent"></div>
<div class="agenda-grid">
<div class="agenda-item" onclick="goToSlide(3)"><span class="num">01</span> FY-26 Benchmarks &amp; REA Criteria<span class="click-icon">→</span></div>
<div class="agenda-item" onclick="goToSlide(4)"><span class="num">02</span> Command Retention (Q3 &amp; FY-26)<span class="click-icon">→</span></div>
<div class="agenda-item" onclick="goToSlide(5)"><span class="num">03</span> Command Attrition (Q3 &amp; FY-26)<span class="click-icon">→</span></div>
<div class="agenda-item" onclick="goToSlide(6)"><span class="num">04</span> Career Development Board Statistics<span class="click-icon">→</span></div>
<div class="agenda-item" onclick="goToSlide(7)"><span class="num">05</span> Command Master Transactions Breakdown<span class="click-icon">→</span></div>
<div class="agenda-item" onclick="goToSlide(8)"><span class="num">06</span> Gains, Transfers &amp; Separations Statistics<span class="click-icon">→</span></div>
<div class="agenda-item" onclick="goToSlide(9)"><span class="num">07</span> Upcoming PRD's &amp; SEAOS's (Q4)<span class="click-icon">→</span></div>
<div class="agenda-item" onclick="goToSlide(10)"><span class="num">08</span> Transition Compliance (VOW)<span class="click-icon">→</span></div>
<div class="agenda-item" onclick="goToSlide(11)"><span class="num">09</span> Recent NAVADMIN Updates<span class="click-icon">→</span></div>
<div class="agenda-item" onclick="goToSlide(12)"><span class="num">10</span> Questions &amp; Wrap-Up<span class="click-icon">→</span></div>
</div>
</div>
</div>

<!-- SLIDE 3 — BENCHMARKS -->
<div class="slide" id="slide-3" data-slide="3">
<div class="content-area">
<h2 class="slide-title">FY-26 Benchmarks &amp; REA Criteria</h2>
<div class="section-accent"></div>
<div class="benchmark-grid">
<div class="benchmark-card legacy-active"><h3>REA Legacy Benchmarks</h3>
<div class="benchmark-row"><span class="label">Zone A</span><span class="value high">70%</span></div>
<div class="benchmark-row"><span class="label">Zone B</span><span class="value">67%</span></div>
<div class="benchmark-row"><span class="label">Zone C</span><span class="value high">82%</span></div></div>
<div class="benchmark-card"><h3>Best in Class (BIC)</h3>
<div class="benchmark-row"><span class="label">Zone A</span><span class="value bic">71%</span></div>
<div class="benchmark-row"><span class="label">Zone B</span><span class="value bic">75%</span></div>
<div class="benchmark-row"><span class="label">Zone C</span><span class="value bic">95%</span></div></div>
</div>
<div class="rea-note-box">
<div class="rea-note-header">📋 REA Legacy / REA BIC Notes:</div>
<ul class="rea-note-list">
<li><strong>1.</strong> All calculations of annual retention for Fiscal Year 2026 (FY-26) shall be derived exclusively from pure retention (RET) data. Data pertaining to Reserve Affiliation (RA) is not to be included in these official metrics.</li>
<li><strong>2.</strong> Must obtain a "Compliant" FY-26 CIPR to gain eligibility.</li>
</ul>
<div class="vup-callout-pill">📌 <span><strong>VUP-19 (SHORE)</strong> falls under the <strong>REA Legacy Criteria</strong> standards.</span></div>
</div>
</div>
</div>

<!-- SLIDE 4 — RETENTION -->
<div class="slide" id="slide-4" data-slide="4">
<div class="content-area">
<div class="retention-toggle-container">
<button class="retention-toggle-btn active" id="btnQ3View" onclick="switchRetentionView('q3')">Quarter 3 View</button>
<button class="retention-toggle-btn" id="btnFY26View" onclick="switchRetentionView('fy26')">FY 26 to Date View</button>
</div>
<div class="ppt-chart-card">
<div class="ppt-chart-header"><h2 id="retentionChartTitle">(Q3) Command Retention Apr – Jun 2026</h2><p id="retentionChartSub">Grouped by Zone — VUP-19 SHORE vs All Navy vs REA vs BIC</p></div>
<div class="ppt-chart-container"><canvas id="pptRetentionChart"></canvas></div>
<div class="ppt-legend">
<div class="item"><span class="box" style="background:#3b82f6"></span><span style="color:#f0f4ff">Zone A</span></div>
<div class="item"><span class="box" style="background:#f59e0b"></span><span style="color:#f0f4ff">Zone B</span></div>
<div class="item"><span class="box" style="background:#10b981"></span><span style="color:#f0f4ff">Zone C</span></div>
</div>
</div>
</div>
</div>

<!-- SLIDE 5 — ATTRITION -->
<div class="slide" id="slide-5" data-slide="5">
<div class="content-area">
<div class="retention-toggle-container">
<button class="retention-toggle-btn active" id="btnQ3AttView" onclick="switchAttritionView('q3')">Quarter 3 View</button>
<button class="retention-toggle-btn" id="btnFY26AttView" onclick="switchAttritionView('fy26')">FY 26 to Date View</button>
</div>
<div class="ppt-chart-card">
<div class="ppt-chart-header"><h2 id="attritionChartTitle">(Q3) Command Attrition Apr – Jun 2026</h2><p id="attritionChartSub">Goal: Below 4%</p><div id="attritionBadge" class="status-pill-badge"><span>✔ VUP-19: BELOW GOAL (0%)</span></div></div>
<div class="ppt-chart-container"><canvas id="pptAttritionChart"></canvas></div>
</div>
</div>
</div>

<!-- SLIDE 6 — CDB -->
<div class="slide" id="slide-6" data-slide="6">
<div class="content-area">
<div class="retention-toggle-container">
<button class="retention-toggle-btn active" id="btnQ3CdbView" onclick="switchCdbView('q3')">Quarter 3 View</button>
<button class="retention-toggle-btn" id="btnFY26CdbView" onclick="switchCdbView('fy26')">FY 26 to Date View</button>
</div>
<div class="ppt-chart-card">
<div class="ppt-chart-header"><h2 id="cdbChartTitle">(Q3) Career Development Board Statistics</h2><p id="cdbChartSub">Apr – Jun 2026</p><div class="status-pill-badge"><span>✔ 100% CDB COMPLETION RATE (Q3 &amp; FY26 YTD)</span></div></div>
<div class="ppt-chart-container" style="height:36vh;min-height:220px;max-height:290px"><canvas id="pptCdbChart"></canvas></div>
</div>
</div>
</div>

<!-- SLIDE 7 — MASTER TRANSACTIONS -->
<div class="slide" id="slide-7" data-slide="7">
<div class="content-area">
<h2 class="slide-title">Command Master Transactions Breakdown FY to Date</h2>
<div class="section-accent"></div>
<div class="pie-split-layout">
<div class="pie-chart-card"><div class="pie-chart-wrapper"><canvas id="cmdMasterPieChart"></canvas></div></div>
<div class="pie-legend-grid">
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#b91c1c"></span><span class="pie-legend-title">Retention towards REA</span></div><span class="pie-legend-val">26</span></div>
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#f59e0b"></span><span class="pie-legend-title">Non-Qual EXT</span></div><span class="pie-legend-val">10</span></div>
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#84cc16"></span><span class="pie-legend-title">Retirements</span></div><span class="pie-legend-val">3</span></div>
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#f97316"></span><span class="pie-legend-title">Reserve Affiliation</span></div><span class="pie-legend-val">2</span></div>
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#14b8a6"></span><span class="pie-legend-title">Misconduct</span></div><span class="pie-legend-val">2</span></div>
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#0ea5e9"></span><span class="pie-legend-title">Officer Selections</span></div><span class="pie-legend-val">1</span></div>
</div>
</div>
</div>
</div>

<!-- SLIDE 8 — GAINS/TRANSFERS -->
<div class="slide" id="slide-8" data-slide="8">
<div class="content-area">
<h2 class="slide-title">Gains, Transfers &amp; Separations Statistics</h2>
<div class="section-accent"></div>
<div class="pie-split-layout">
<div class="pie-chart-card"><div class="pie-chart-wrapper"><canvas id="gainsLossesPieChart"></canvas></div></div>
<div class="pie-legend-grid">
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#2563eb"></span><span class="pie-legend-title">Gains Q3</span></div><span class="pie-legend-val">25</span></div>
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#60a5fa"></span><span class="pie-legend-title">Gains Q4</span></div><span class="pie-legend-val">61</span></div>
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#f59e0b"></span><span class="pie-legend-title">Transfers Q3</span></div><span class="pie-legend-val">12</span></div>
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#fbbf24"></span><span class="pie-legend-title">Transfers Q4</span></div><span class="pie-legend-val">53</span></div>
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#ef4444"></span><span class="pie-legend-title">Separations Q3</span></div><span class="pie-legend-val">5</span></div>
<div class="pie-legend-item"><div class="pie-legend-left"><span class="pie-color-dot" style="background:#f87171"></span><span class="pie-legend-title">Separations Q4</span></div><span class="pie-legend-val">2</span></div>
</div>
</div>
</div>
</div>

<!-- SLIDE 9 — PRD & SEAOS TABLES -->
<div class="slide" id="slide-9" data-slide="9">
<div class="content-area">
<div class="prd-card-container">
<h2 class="slide-title">UPCOMING PRD'S AND SEAOS'S - QUARTER 4</h2>
<div class="section-accent"></div>
<div class="retention-toggle-container">
<button class="retention-toggle-btn" id="btnPrdView" onclick="switchTableContainer('prd')">UPCOMING PRD'S VIEW</button>
<button class="retention-toggle-btn active" id="btnSeaosView" onclick="switchTableContainer('seaos')">UPCOMING SEAOS'S VIEW</button>
</div>
<div class="tbl-section" id="prdTableSection"><div class="tbl-wrap"><table class="tbl">
<thead><tr><th>RANK/RATE</th><th>NAME</th><th>PRD</th><th>TRANSFER STATUS</th></tr></thead>
<tbody>
<tr><td>ITC</td><td>THOMPSON, DERRICK ALLEN</td><td>8/1/2026</td><td><span class="status-pill orders">Orders on file – EDD AUG 2026</span></td></tr>
<tr><td>AT2</td><td>SOBCZAK, NATALIE ROSE</td><td>8/1/2026</td><td><span class="status-pill med-sep">Medical Separation</span></td></tr>
<tr><td>YNCS</td><td>COOPER, ASHLEY CLARISSA</td><td>8/1/2026</td><td><span class="status-pill fleet-res">Fleet Reserve Approved</span></td></tr>
<tr><td>IS1</td><td>BRYANT, JORDAN ROBERT</td><td>8/1/2026</td><td><span class="status-pill med-sep">Medical Separation</span></td></tr>
<tr><td>AWO2</td><td>HYDE, REBECCA LYNN</td><td>8/1/2026</td><td><span class="status-pill med-sep">Medical Separation</span></td></tr>
<tr><td>ITC</td><td>MANSELL, AMIE E</td><td>9/1/2026</td><td><span class="status-pill limdu">LIMDU</span></td></tr>
<tr><td>AT1</td><td>SETTLE, BRANDON MICHAEL</td><td>9/1/2026</td><td><span class="status-pill fleet-res">Fleet Reserve Approved</span></td></tr>
<tr><td>AWO2</td><td>QUICK, MICHAEL JOSEPH</td><td>10/1/2026</td><td><span class="status-pill reenlist">Reenlistment</span></td></tr>
<tr><td>AWO1</td><td>CHAPMAN, BLAKEDANIEL T</td><td>10/1/2026</td><td><span class="status-pill orders">Orders on file – EDD SEP 2026</span></td></tr>
<tr><td>AWO1</td><td>MCCROREY, AARON TYLER</td><td>10/1/2026</td><td><span class="status-pill orders">Orders on file – EDD JAN 2027</span></td></tr>
</tbody>
</table></div></div>
<div class="tbl-section active-table" id="seaosTableSection"><div class="tbl-wrap"><table class="tbl">
<thead><tr><th>RANK/RATE</th><th>NAME</th><th>SEAOS</th><th>CAREER INTENTION</th></tr></thead>
<tbody>
<tr><td>AWO2</td><td>ATTARAN, TAEYA MARIANNA</td><td>8/19/2026</td><td><span class="status-pill med-sep">Medical Separation</span></td></tr>
<tr><td>AT1</td><td>SETTLE, BRANDON MICHAEL</td><td>9/8/2026</td><td><span class="status-pill fleet-res">Fleet Reserve Approved</span></td></tr>
<tr><td>LS1</td><td>SACDAL, DAVID JOHN</td><td>9/23/2026</td><td><span class="status-pill sep">Separation</span></td></tr>
<tr><td>YNCS</td><td>COOPER, ASHLEY CLARISSA</td><td>9/26/2026</td><td><span class="status-pill fleet-res">Fleet Reserve Approved</span></td></tr>
<tr><td>AWO1</td><td>MCCROREY, AARON TYLER</td><td>10/6/2026</td><td><span class="status-pill reenlist">Reenlistment</span></td></tr>
<tr><td>AWO2</td><td>QUICK, MICHAEL JOSEPH</td><td>10/13/2026</td><td><span class="status-pill reenlist">Reenlistment</span></td></tr>
<tr><td>IT2</td><td>FABRE, CLARA MARQUET</td><td>11/7/2026</td><td><span class="status-pill reenlist">Reenlistment with SRB</span></td></tr>
</tbody>
</table></div></div>
</div>
</div>
</div>

<!-- SLIDE 10 — VOW (GREEN TEXT FULLY CENTERED) -->
<div class="slide" id="slide-10" data-slide="10">
<div class="content-area">
<div class="prd-card-container">
<h2 class="slide-title">Transition Compliance (VOW)</h2>
<div class="section-accent"></div>
<div class="vow-single-container">
<div class="vow-single-circle">
<svg viewBox="0 0 200 200"><circle class="circle-bg-single" cx="100" cy="100" r="88"/><circle class="circle-progress-single" id="vowSingleCircle" cx="100" cy="100" r="88"/></svg>
<div class="vow-circle-text" id="vowSingleText">100%</div>
</div>
<div class="vow-checklist">
<div class="vow-check-item"><span class="vow-check-icon">✓</span> DMDC-documented Initial Counseling</div>
<div class="vow-check-item"><span class="vow-check-icon">✓</span> Pre-Separation Counseling</div>
<div class="vow-check-item"><span class="vow-check-icon">✓</span> Department of Labor Workshop</div>
<div class="vow-check-item"><span class="vow-check-icon">✓</span> VA Benefits Briefing Attendance</div>
<div class="vow-check-item"><span class="vow-check-icon">✓</span> Capstone Completion</div>
</div>
<div class="vow-goal-card"><div class="vow-goal-title">🎯 Q4 Goal: On time Zone A/B Initial Counseling and Pre-Separation Counseling</div><div class="vow-goal-desc">LIMDU Sailors and undecided Sailors continue to receive pre-separation counseling to maintain compliance.</div></div>
</div>
</div>
</div>
</div>

<!-- SLIDE 11 — NAVADMIN -->
<div class="slide" id="slide-11" data-slide="11">
<div class="content-area">
<h2 class="slide-title">Recent NAVADMIN Updates</h2>
<div class="section-accent"></div>
<div class="nav-grid">
<div class="nav-card" onclick="openNavadminModal('101-26')"><div class="nn">101/26</div><div class="nt">NAVY UNIFORM UPDATES TO NWU AND SERVICE DRESS BLUES</div><div class="nd">04/29/2026</div><div class="click-hint">🔍 Click for Full Details</div></div>
<div class="nav-card" onclick="openNavadminModal('134-26')"><div class="nn">134/26</div><div class="nt">EXPANDED OPERATIONAL STRESS CONTROL AND WARRIOR TOUGHNESS</div><div class="nd">06/04/2026</div><div class="click-hint">🔍 Click for Full Details</div></div>
<div class="nav-card" onclick="openNavadminModal('136-26')"><div class="nn">136/26</div><div class="nt">NAVY COOL PROGRAM EXPANSION ANNOUNCEMENT</div><div class="nd">06/04/2026</div><div class="click-hint">🔍 Click for Full Details</div></div>
<div class="nav-card" onclick="openNavadminModal('148-26')"><div class="nn">148/26</div><div class="nt">BLENDED RETIREMENT SYSTEM CY-2027 CONTINUATION PAY RATES</div><div class="nd">06/22/2026</div><div class="click-hint">🔍 Click for Full Details</div></div>
</div>
</div>
</div>

<!-- SLIDE 12 (FINAL) -->
<div class="slide" id="slide-12" data-slide="12">
<div class="spotlight-glow-s13"></div>
<div class="s13-main-container">
<div class="s13-phoenix-left">
<svg class="s13-phoenix-svg" viewBox="0 0 400 300" fill="none" xmlns="http://www.w3.org/2000/svg">
<defs>
<linearGradient id="bg13" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#ff6b35"/><stop offset="40%" stop-color="#ff2040"/><stop offset="100%" stop-color="#ffd700"/></linearGradient>
<linearGradient id="wg13" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#ff4500"/><stop offset="50%" stop-color="#ff2040"/><stop offset="100%" stop-color="#ff8c00"/></linearGradient>
<linearGradient id="tg13" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#ff2040"/><stop offset="50%" stop-color="#ff6b35"/><stop offset="100%" stop-color="#ffd700"/></linearGradient>
<radialGradient id="gg13" cx="50%" cy="50%" r="50%"><stop offset="0%" stop-color="#ff2040" stop-opacity="0.5"/><stop offset="100%" stop-color="#ff2040" stop-opacity="0"/></radialGradient>
<filter id="gl13"><feGaussianBlur stdDeviation="3"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
<filter id="sg13"><feGaussianBlur stdDeviation="6"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
</defs>
<ellipse cx="200" cy="130" rx="140" ry="110" fill="url(#gg13)" opacity="0.6" filter="url(#sg13)"/>
<g class="phoenix-tail" filter="url(#gl13)">
<path d="M180 210 Q160 260 120 290 Q140 270 155 240 Q150 250 130 275 Q155 255 170 225 Z" fill="url(#tg13)" opacity="0.9"/>
<path d="M190 215 Q185 270 160 305 Q172 285 178 255 Q175 265 165 290 Q178 270 185 240 Z" fill="url(#tg13)" opacity="0.8"/>
<path d="M200 215 Q205 250 200 275 Q210 255 210 235 Z" fill="url(#tg13)" opacity="0.7"/>
</g>
<g class="phoenix-body-group">
<ellipse cx="200" cy="130" rx="65" ry="45" fill="url(#bg13)" filter="url(#gl13)"/><ellipse cx="205" cy="138" rx="40" ry="25" fill="#ff8c00" opacity="0.4"/>
<circle cx="250" cy="92" r="28" fill="url(#bg13)" filter="url(#gl13)"/><circle cx="260" cy="87" r="5" fill="#fff"/><circle cx="262" cy="86" r="2.5" fill="#111"/>
<path d="M275 90 L298 85 L275 96 Z" fill="#ffd700" filter="url(#gl13)"/>
<path d="M240 68 Q235 48 225 35 Q238 45 242 60 Q245 50 248 38 Q250 50 248 65 Z" fill="url(#wg13)" opacity="0.9"/>
<path d="M248 70 Q250 52 255 40 Q256 52 253 66 Z" fill="url(#wg13)" opacity="0.8"/>
<path d="M230 105 Q240 85 245 95 Q242 108 232 115 Z" fill="url(#bg13)"/>
<g class="phoenix-wing-up" filter="url(#gl13)">
<path d="M170 100 Q120 50 60 30 Q110 55 145 80 Q120 65 75 50 Q115 75 150 95 Q130 80 95 65 Q135 88 160 105 Z" fill="url(#wg13)" opacity="0.95"/>
</g>
<g class="phoenix-wing-down" filter="url(#gl13)">
<path d="M165 130 Q110 160 50 185 Q100 165 140 145 Q115 155 70 170 Q110 152 148 138 Q125 148 88 160 Q130 145 160 130 Z" fill="url(#wg13)" opacity="0.85"/>
</g>
</g>
</svg>
</div>
<div class="s13-text-card">
<h2 class="s13-title">Thank You for Reviewing This Quarter's Career Development Report</h2>
<div class="s13-subtitle">For any questions, please reach out to the Command Career Counselor (CCC).</div>
<div class="s13-export-row">
<button class="s13-export-btn" onclick="exportOutline()">📄 Export Data as PDF Outline</button>
</div>
</div>
</div>
</div>

</div>

<!-- MODAL -->
<div class="navadmin-modal-overlay" id="navadminModal">
<div class="navadmin-modal-body" id="navadminModalBody">
<button class="navadmin-modal-close" onclick="closeNavadminModal()">✕</button>
<div id="modalDynamicContent"></div>
</div>
</div>

<!-- CONTROLS -->
<div id="nav-dots"></div>
<div id="nav-arrows">
<button id="prev-slide" aria-label="Previous slide">◀</button>
<span id="slide-counter">1 / 13</span>
<button id="next-slide" aria-label="Next slide">▶</button>
</div>

<script>
// EMBERS
(function(){var c=document.getElementById('globalEmbers');for(var i=0;i<45;i++){var e=document.createElement('div');e.className='g-ember';e.style.left=(Math.random()*100)+'%';e.style.top=(30+Math.random()*65)+'%';var s=2+Math.random()*5;e.style.width=s+'px';e.style.height=s+'px';e.style.animationDelay=(Math.random()*8)+'s';e.style.animationDuration=(5+Math.random()*5)+'s';c.appendChild(e);}})();

// NAVIGATION
var slides=document.querySelectorAll('.slide'),total=slides.length,cur=0,busy=false;
var nd=document.getElementById('nav-dots'),ct=document.getElementById('slide-counter');
var pb=document.getElementById('prev-slide'),nb=document.getElementById('next-slide');

function goToSlide(idx){go(idx);}
window.goToSlide=goToSlide;

slides.forEach(function(_,i){
var d=document.createElement('button');
d.dataset.index=i;
var l=document.createElement('span');l.className='dot-label';l.textContent='Slide '+(i+1);
d.appendChild(l);
d.addEventListener('click',function(){go(i);});
nd.appendChild(d);
});
var dots=nd.querySelectorAll('button');

function upd(){dots.forEach(function(d,i){d.classList.toggle('active',i===cur);});ct.textContent=(cur+1)+' / '+total;}

function refreshSlideData(idx){
if(idx===4){initPptRetentionChart();}
if(idx===5){initPptAttritionChart();}
if(idx===6){initPptCdbChart();}
if(idx===7){initCmdMasterPieChart();}
if(idx===8){initGainsLossesPieChart();}
if(idx===10){animateVowSingleRing();}
}

function go(idx,dir){
if(busy||idx===cur||idx<0||idx>=total)return;
busy=true;
var old=slides[cur],nxt=slides[idx];
if(dir===undefined)dir=idx>cur?'right':'left';
slides.forEach(function(s){s.classList.remove('active','exit-left','exit-right','enter-left','enter-right');});
old.classList.add(dir==='right'?'exit-left':'exit-right');
nxt.classList.add('active',dir==='right'?'enter-right':'enter-left');
void nxt.offsetWidth;
nxt.classList.remove('enter-left','enter-right');
cur=idx;upd();refreshSlideData(cur);
setTimeout(function(){old.classList.remove('exit-left','exit-right');busy=false;},400);
}

pb.addEventListener('click',function(){go(cur-1,'left');});
nb.addEventListener('click',function(){go(cur+1,'right');});
document.addEventListener('keydown',function(e){
if(e.key==='ArrowLeft')go(cur-1,'left');
if(e.key==='ArrowRight')go(cur+1,'right');
});
var tx=0;
document.addEventListener('touchstart',function(e){tx=e.changedTouches[0].screenX;});
document.addEventListener('touchend',function(e){
var d=tx-e.changedTouches[0].screenX;
if(Math.abs(d)>60){if(d>0)go(cur+1,'right');else go(cur-1,'left');}
});
upd();

function switchTableContainer(type){
document.getElementById('btnPrdView').classList.toggle('active',type==='prd');
document.getElementById('btnSeaosView').classList.toggle('active',type==='seaos');
document.getElementById('prdTableSection').classList.toggle('active-table',type==='prd');
document.getElementById('seaosTableSection').classList.toggle('active-table',type==='seaos');
}
window.switchTableContainer=switchTableContainer;

const retentionViewData={q3:{title:'(Q3) Command Retention Apr – Jun 2026',subtitle:'Grouped by Zone — VUP-19 SHORE vs All Navy vs REA vs BIC',isWarning:false,datasets:[{label:'Zone A',data:[100,76.5,70,71]},{label:'Zone B',data:[100,68.9,67,75]},{label:'Zone C',data:[100,82.8,82,95]}],vupZoneAColor:'blue'},fy26:{title:'Command Retention FY 26 to Date',subtitle:'⚠ Zone A at 66.7% — BELOW REA (70%)',isWarning:true,datasets:[{label:'Zone A',data:[66.7,73.5,70,71]},{label:'Zone B',data:[100,68.8,67,75]},{label:'Zone C',data:[100,83,82,95]}],vupZoneAColor:'red'}};
let activeRetentionView='q3',pptChartInstance=null;
function initPptRetentionChart(){var ctx=document.getElementById('pptRetentionChart');if(!ctx)return;if(pptChartInstance){pptChartInstance.destroy();pptChartInstance=null;}var c=ctx.getContext('2d');var b=c.createLinearGradient(0,0,0,300);b.addColorStop(0,'#60a5fa');b.addColorStop(1,'#1d4ed8');var r=c.createLinearGradient(0,0,0,300);r.addColorStop(0,'#f87171');r.addColorStop(1,'#b91c1c');var o=c.createLinearGradient(0,0,0,300);o.addColorStop(0,'#fbbf24');o.addColorStop(1,'#b45309');var g=c.createLinearGradient(0,0,0,300);g.addColorStop(0,'#34d399');g.addColorStop(1,'#047857');var d=retentionViewData[activeRetentionView];pptChartInstance=new Chart(ctx,{type:'bar',data:{labels:['VUP-19 SHORE','ALL NAVY','REA LEGACY','BIC'],datasets:[{label:'Zone A',data:d.datasets[0].data,backgroundColor:[d.vupZoneAColor==='red'?r:b,b,b,b],borderRadius:4,borderSkipped:false},{label:'Zone B',data:d.datasets[1].data,backgroundColor:o,borderRadius:4,borderSkipped:false},{label:'Zone C',data:d.datasets[2].data,backgroundColor:g,borderRadius:4,borderSkipped:false}]},options:{responsive:true,maintainAspectRatio:false,animation:false,plugins:{legend:{display:false}},scales:{x:{grid:{display:false},ticks:{color:'#f0f4ff',font:{size:12,weight:'bold'}}},y:{min:0,max:115,grid:{color:'rgba(255,255,255,0.06)'},ticks:{color:'#8892b0',callback:function(v){return v+'%'}}}}}});}
function switchRetentionView(v){activeRetentionView=v;document.getElementById('btnQ3View').classList.toggle('active',v==='q3');document.getElementById('btnFY26View').classList.toggle('active',v==='fy26');var r=retentionViewData[v];document.getElementById('retentionChartTitle').textContent=r.title;var s=document.getElementById('retentionChartSub');s.textContent=r.subtitle;s.className=r.isWarning?'warning':'';initPptRetentionChart();}
window.switchRetentionView=switchRetentionView;

const attritionViewData={q3:{title:'(Q3) Command Attrition Apr – Jun 2026',subtitle:'Goal: Below 4%',badgeText:'✔ VUP-19: BELOW GOAL (0%)',data:[0,8.6,4]},fy26:{title:'Command Attrition FY 26 to Date',subtitle:'Goal: Below 4%',badgeText:'✔ VUP-19: BELOW GOAL (3.4%)',data:[3.4,7.7,4]}};
let activeAttritionView='q3',pptAttritionChartInstance=null;
const pptAttritionPlugin={id:'pptAttritionPlugin',afterDatasetsDraw:function(chart){var ctx=chart.ctx,x=chart.scales.x,y=chart.scales.y;var y4=y.getPixelForValue(4);ctx.save();ctx.beginPath();ctx.setLineDash([5,5]);ctx.strokeStyle='#f59e0b';ctx.lineWidth=2;ctx.moveTo(x.left,y4);ctx.lineTo(x.right,y4);ctx.stroke();ctx.font='bold 11px "Segoe UI",Arial';ctx.fillStyle='#f59e0b';ctx.textAlign='right';ctx.textBaseline='bottom';ctx.fillText('4% Goal',x.right-8,y4-4);ctx.restore();chart.data.datasets.forEach(function(ds){var meta=chart.getDatasetMeta(0);meta.data.forEach(function(bar,idx){var val=ds.data[idx];ctx.save();ctx.font='bold 13px "Segoe UI",Arial';ctx.fillStyle='#ffffff';ctx.textAlign='center';ctx.textBaseline='bottom';ctx.fillText(val+'%',bar.x,bar.y-6);ctx.restore();});});}};
function initPptAttritionChart(){var ctx=document.getElementById('pptAttritionChart');if(!ctx)return;if(pptAttritionChartInstance){pptAttritionChartInstance.destroy();pptAttritionChartInstance=null;}var c=ctx.getContext('2d');var g=c.createLinearGradient(0,0,0,300);g.addColorStop(0,'#34d399');g.addColorStop(1,'#047857');var r=c.createLinearGradient(0,0,0,300);r.addColorStop(0,'#f87171');r.addColorStop(1,'#b91c1c');var o=c.createLinearGradient(0,0,0,300);o.addColorStop(0,'#fbbf24');o.addColorStop(1,'#b45309');var d=attritionViewData[activeAttritionView];pptAttritionChartInstance=new Chart(ctx,{type:'bar',data:{labels:['VUP-19 SHORE','ALL NAVY','REA GOAL'],datasets:[{data:d.data,backgroundColor:[g,r,o],borderRadius:6,borderSkipped:false,barThickness:110}]},options:{responsive:true,maintainAspectRatio:false,animation:false,plugins:{legend:{display:false}},scales:{x:{grid:{display:false},ticks:{color:'#f0f4ff',font:{size:12,weight:'bold'}}},y:{min:0,max:15,grid:{color:'rgba(255,255,255,0.06)'},ticks:{color:'#8892b0',callback:function(v){return v+'%'}}}}},plugins:[pptAttritionPlugin]});}
function switchAttritionView(v){activeAttritionView=v;document.getElementById('btnQ3AttView').classList.toggle('active',v==='q3');document.getElementById('btnFY26AttView').classList.toggle('active',v==='fy26');var r=attritionViewData[v];document.getElementById('attritionChartTitle').textContent=r.title;document.getElementById('attritionChartSub').textContent=r.subtitle;document.getElementById('attritionBadge').innerHTML='<span>'+r.badgeText+'</span>';initPptAttritionChart();}
window.switchAttritionView=switchAttritionView;

const cdbViewData={q3:{title:'(Q3) Career Development Board Statistics',subtitle:'Apr – Jun 2026',maxScale:8,data:[6,7,1,0,0]},fy26:{title:'Career Development Board Statistics FY 26 to Date',subtitle:'Fiscal Year 2026',maxScale:30,data:[27,25,9,0,1]}};
let activeCdbView='q3',pptCdbChartInstance=null;
const pptCdbPlugin={id:'pptCdbPlugin',afterDatasetsDraw:function(chart){var ctx=chart.ctx,ds=chart.data.datasets[0],meta=chart.getDatasetMeta(0);meta.data.forEach(function(bar,idx){var val=ds.data[idx];ctx.save();ctx.font='bold 13px "Segoe UI",Arial';ctx.fillStyle='#ffffff';ctx.textAlign='left';ctx.textBaseline='middle';ctx.fillText(val,bar.x+8,bar.y);ctx.restore();});}};
function initPptCdbChart(){var ctx=document.getElementById('pptCdbChart');if(!ctx)return;if(pptCdbChartInstance){pptCdbChartInstance.destroy();pptCdbChartInstance=null;}var c=ctx.getContext('2d');var b=c.createLinearGradient(0,0,600,0);b.addColorStop(0,'#2563eb');b.addColorStop(1,'#60a5fa');var g=c.createLinearGradient(0,0,600,0);g.addColorStop(0,'#d97706');g.addColorStop(1,'#fbbf24');var gr=c.createLinearGradient(0,0,600,0);gr.addColorStop(0,'#059669');gr.addColorStop(1,'#34d399');var gy=c.createLinearGradient(0,0,600,0);gy.addColorStop(0,'#4b5563');gy.addColorStop(1,'#9ca3af');var r=c.createLinearGradient(0,0,600,0);r.addColorStop(0,'#dc2626');r.addColorStop(1,'#f87171');var d=cdbViewData[activeCdbView];pptCdbChartInstance=new Chart(ctx,{type:'bar',data:{labels:['Reporting','Career Decision','24 Month','48 Month','Separation'],datasets:[{data:d.data,backgroundColor:[b,g,gr,gy,r],borderRadius:6,borderSkipped:false,barThickness:22}]},options:{indexAxis:'y',responsive:true,maintainAspectRatio:false,animation:false,plugins:{legend:{display:false}},scales:{x:{min:0,max:d.maxScale,grid:{color:'rgba(255,255,255,0.06)'},ticks:{color:'#8892b0'}},y:{grid:{display:false},ticks:{color:'#f0f4ff',font:{size:12,weight:'bold'}}}}},plugins:[pptCdbPlugin]});}
function switchCdbView(v){activeCdbView=v;document.getElementById('btnQ3CdbView').classList.toggle('active',v==='q3');document.getElementById('btnFY26CdbView').classList.toggle('active',v==='fy26');var d=cdbViewData[v];document.getElementById('cdbChartTitle').textContent=d.title;document.getElementById('cdbChartSub').textContent=d.subtitle;initPptCdbChart();}
window.switchCdbView=switchCdbView;

let cmdMasterPieInstance=null;
function initCmdMasterPieChart(){var ctx=document.getElementById('cmdMasterPieChart');if(!ctx)return;if(cmdMasterPieInstance){cmdMasterPieInstance.destroy();cmdMasterPieInstance=null;}cmdMasterPieInstance=new Chart(ctx,{type:'pie',data:{labels:['Retention towards REA','Non-Qual EXT','Retirements','Reserve Affiliation','Misconduct','Officer Selections'],datasets:[{data:[26,10,3,2,2,1],backgroundColor:['#b91c1c','#f59e0b','#84cc16','#f97316','#14b8a6','#0ea5e9'],borderColor:'#0b0f19',borderWidth:3}]},options:{responsive:true,maintainAspectRatio:false,animation:false,plugins:{legend:{display:false},tooltip:{callbacks:{label:function(c){return' '+c.label+': '+c.parsed;}}}}}});}

let gainsLossesPieInstance=null;
function initGainsLossesPieChart(){var ctx=document.getElementById('gainsLossesPieChart');if(!ctx)return;if(gainsLossesPieInstance){gainsLossesPieInstance.destroy();gainsLossesPieInstance=null;}gainsLossesPieInstance=new Chart(ctx,{type:'pie',data:{labels:['Gains Q3','Gains Q4','Transfers Q3','Transfers Q4','Separations Q3','Separations Q4'],datasets:[{data:[25,61,12,53,5,2],backgroundColor:['#2563eb','#60a5fa','#f59e0b','#fbbf24','#ef4444','#f87171'],borderColor:'#0b0f19',borderWidth:3}]},options:{responsive:true,maintainAspectRatio:false,animation:false,plugins:{legend:{display:false},tooltip:{callbacks:{label:function(c){return' '+c.label+': '+c.parsed;}}}}}});}

function animateVowSingleRing(){var circle=document.getElementById('vowSingleCircle');var text=document.getElementById('vowSingleText');if(!circle)return;circle.style.transition='none';circle.style.strokeDashoffset='560';text.textContent='0%';setTimeout(function(){circle.style.transition='stroke-dashoffset 2s cubic-bezier(0.22,1,0.36,1)';circle.style.strokeDashoffset='0';},50);var cnt=0;var timer=setInterval(function(){cnt+=2;if(cnt>=100){cnt=100;clearInterval(timer);}text.textContent=cnt+'%';},30);}

const navadminDataMap={'101-26':'<div class="navadmin-modal-header"><h3>NAVADMIN 101/26 — NAVY UNIFORM UPDATES TO NAVY WORKING UNIFORM AND SERVICE DRESS BLUES</h3><span class="date-badge">📅 Date: 04/29/2026</span></div><div class="modal-section-title">Uniform Authorizations</div><ul class="modal-bullet-list"><li><strong>Service Dress Blue Updates:</strong> E‑7 and above may now wear the SDB jacket or Eisenhower jacket inside office buildings fleet‑wide.</li><li><strong>Black Garrison Cap Authorization:</strong> Approved as an optional alternative to the combination cover.</li></ul><div class="modal-section-title">NWU Type III Changes</div><ul class="modal-bullet-list"><li><strong>Pentagon Wear Authorization:</strong> Starting 4 May 2026, NWU Type III is authorized inside the Pentagon for commuting and office work.</li><li><strong>Uniform Condition Requirement:</strong> NWUs must be clean, serviceable, and within standards.</li><li><strong>Flight Suit Exclusion:</strong> Flight suits are not included in this expanded authorization.</li></ul><div class="modal-section-title">Restrictions &amp; Reminders</div><ul class="modal-bullet-list"><li><strong>NCR Rules Unchanged:</strong> Outside the Pentagon, National Capital Region uniform policies remain the same.</li><li><strong>Official Duties Requirement:</strong> Service Dress Uniforms still required for meetings, conferences, and Capitol Hill engagements.</li></ul><div class="fast-takeaway-box"><div class="fast-takeaway-title">⚡ FAST TAKEAWAY</div><div class="fast-takeaway-text">NAVADMIN 101/26 expands SDB and NWU Type III wear options—but only in specific contexts, with Pentagon rules loosening and NCR rules staying firm.</div></div>','134-26':'<div class="navadmin-modal-header"><h3>NAVADMIN 134/26 — EXPANDED OPERATIONAL STRESS CONTROL AND WARRIOR TOUGHNESS</h3><span class="date-badge">📅 Date: 06/04/2026</span></div><div class="modal-section-title">Program Expansion</div><ul class="modal-bullet-list"><li><strong>Operational Stress Control Expansion:</strong> OSC is broadened across the Fleet with updated training requirements.</li><li><strong>Warrior Toughness Integration:</strong> WT principles embedded into command training pipelines.</li></ul><div class="modal-section-title">Training Requirements</div><ul class="modal-bullet-list"><li><strong>Mandatory OSC/WT Training:</strong> Commands must incorporate OSC and WT modules into GMT and Sailor 360.</li><li><strong>Leader‑Focused Training:</strong> Chiefs, LPOs, and LCPOs receive enhanced training.</li></ul><div class="fast-takeaway-box"><div class="fast-takeaway-title">⚡ FAST TAKEAWAY</div><div class="fast-takeaway-text">NAVADMIN 134/26 expands Operational Stress Control and Warrior Toughness, making resilience training mandatory and fully integrated.</div></div>','136-26':'<div class="navadmin-modal-header"><h3>NAVADMIN 136/26 — NAVY COOL PROGRAM EXPANSION ANNOUNCEMENT</h3><span class="date-badge">📅 Date: 06/04/2026</span></div><div class="modal-section-title">Program Expansion</div><ul class="modal-bullet-list"><li><strong>Expanded Credential Eligibility:</strong> More ratings and NECs eligible for Navy COOL-funded certifications.</li><li><strong>New Credentials Added:</strong> Additional industry-recognized certifications added.</li></ul><div class="modal-section-title">Funding &amp; Access</div><ul class="modal-bullet-list"><li><strong>Improved Funding Availability:</strong> COOL funding processes streamlined.</li><li><strong>Broader Sailor Access:</strong> More commands now have improved access.</li></ul><div class="fast-takeaway-box"><div class="fast-takeaway-title">⚡ FAST TAKEAWAY</div><div class="fast-takeaway-text">NAVADMIN 136/26 significantly expands Navy COOL, adding more credentials and widening eligibility.</div></div>','148-26':'<div class="navadmin-modal-header"><h3>NAVADMIN 148/26 — BLENDED RETIREMENT SYSTEM CY-2027 CONTINUATION PAY RATES</h3><span class="date-badge">📅 Date: 06/22/2026</span></div><div class="modal-section-title">Continuation Pay Overview</div><ul class="modal-bullet-list"><li><strong>BRS Continuation Pay Basics:</strong> Mid‑career bonus for BRS participants.</li><li><strong>CY27 Rate Announcement:</strong> Official Continuation Pay multipliers for CY 2027.</li></ul><div class="modal-section-title">Active Component Rates</div><ul class="modal-bullet-list"><li><strong>AC Multiplier:</strong> 2.5× to 13× monthly basic pay.</li></ul><div class="modal-section-title">Reserve Component Rates</div><ul class="modal-bullet-list"><li><strong>SELRES Multiplier:</strong> 0.5× to 6× monthly basic pay.</li></ul><div class="fast-takeaway-box"><div class="fast-takeaway-title">⚡ FAST TAKEAWAY</div><div class="fast-takeaway-text">NAVADMIN 148/26 sets official CY27 Continuation Pay multipliers for BRS Sailors.</div></div>'};
function openNavadminModal(id){var c=document.getElementById('modalDynamicContent');if(navadminDataMap[id]){c.innerHTML=navadminDataMap[id];document.getElementById('navadminModal').classList.add('active');}}
function closeNavadminModal(){document.getElementById('navadminModal').classList.remove('active');}
window.openNavadminModal=openNavadminModal;window.closeNavadminModal=closeNavadminModal;

// EXPORT DATA AS PDF OUTLINE
function exportOutline(){
  var now = new Date();
  var dstr = now.toISOString().slice(0,10);
  var html = '<!DOCTYPE html><html><head><meta charset="UTF-8"><title>VUP-19 Data Outline</title><style>' +
    'body{font-family:"Segoe UI",Arial,sans-serif;background:#fff;color:#111;padding:30px;max-width:1000px;margin:auto}' +
    'h1{font-size:22px;border-bottom:2px solid #b91c1c;padding-bottom:8px;margin-top:30px;color:#b91c1c}' +
    'h2{font-size:16px;margin-top:16px;color:#333}' +
    'p,li{font-size:13px;line-height:1.5;color:#222}' +
    'table{border-collapse:collapse;width:100%;font-size:12px;margin:8px 0}' +
    'th{background:#b91c1c;color:#fff;padding:6px 8px;text-align:left}' +
    'td{padding:5px 8px;border:1px solid #ddd}' +
    '.section{margin-bottom:24px}' +
  '</style></head><body><h2 style="color:#b91c1c;margin:0">VUP-19 (SHORE) — Career Development Report — Data Outline</h2>' +
  '<p style="color:#666;font-size:12px">Generated: ' + dstr + ' | Quarter 3 — FY-26</p>' +
  '<div class="section"><h1>1. Benchmarks & REA Criteria</h1>' +
  '<p><strong>REA Legacy:</strong> Zone A: 70%, Zone B: 67%, Zone C: 82%</p>' +
  '<p><strong>Best in Class:</strong> Zone A: 71%, Zone B: 75%, Zone C: 95%</p>' +
  '<p><em>Note:</em> VUP-19 (SHORE) falls under REA Legacy Criteria. Pure retention (RET) data only; Reserve Affiliation excluded. Must obtain "Compliant" FY-26 CIPR.</p></div>' +
  '<div class="section"><h1>2. Command Retention (Q3 & FY-26)</h1>' +
  '<p><strong>Quarter 3 (Apr–Jun):</strong></p><table><tr><th>Group</th><th>Zone A</th><th>Zone B</th><th>Zone C</th></tr>' +
  '<tr><td>VUP-19 SHORE</td><td>100%</td><td>100%</td><td>100%</td></tr>' +
  '<tr><td>ALL NAVY</td><td>76.5%</td><td>68.9%</td><td>82.8%</td></tr>' +
  '<tr><td>REA LEGACY</td><td>70%</td><td>67%</td><td>82%</td></tr>' +
  '<tr><td>BIC</td><td>71%</td><td>75%</td><td>95%</td></tr></table>' +
  '<p><strong>FY-26 to Date:</strong></p><table><tr><th>Group</th><th>Zone A</th><th>Zone B</th><th>Zone C</th></tr>' +
  '<tr><td>VUP-19 SHORE</td><td>66.7% (⚠ Below REA)</td><td>100%</td><td>100%</td></tr>' +
  '<tr><td>ALL NAVY</td><td>73.5%</td><td>68.8%</td><td>83%</td></tr>' +
  '<tr><td>REA LEGACY</td><td>70%</td><td>67%</td><td>82%</td></tr>' +
  '<tr><td>BIC</td><td>71%</td><td>75%</td><td>95%</td></tr></table></div>' +
  '<div class="section"><h1>3. Command Attrition (Q3 & FY-26)</h1>' +
  '<p><strong>Q3:</strong> VUP-19 SHORE: 0%, ALL NAVY: 8.6%, Goal: 4% (Below Goal ✓)</p>' +
  '<p><strong>FY-26 to Date:</strong> VUP-19 SHORE: 3.4%, ALL NAVY: 7.7%, Goal: 4% (Below Goal ✓)</p></div>' +
  '<div class="section"><h1>4. Career Development Board (CDB) Statistics</h1>' +
  '<p><strong>Q3 (Apr–Jun):</strong> Reporting: 6, Career Decision: 7, 24 Month: 1, 48 Month: 0, Separation: 0</p>' +
  '<p><strong>FY-26 to Date:</strong> Reporting: 27, Career Decision: 25, 24 Month: 9, 48 Month: 0, Separation: 1</p>' +
  '<p><strong>CDB Completion Rate:</strong> 100% (Q3 & FY26 YTD)</p></div>' +
  '<div class="section"><h1>5. Command Master Transactions (FY to Date)</h1><table><tr><th>Category</th><th>Count</th></tr>' +
  '<tr><td>Retention towards REA</td><td>26</td></tr><tr><td>Non-Qual EXT</td><td>10</td></tr>' +
  '<tr><td>Retirements</td><td>3</td></tr><tr><td>Reserve Affiliation</td><td>2</td></tr>' +
  '<tr><td>Misconduct</td><td>2</td></tr><tr><td>Officer Selections</td><td>1</td></tr>' +
  '<tr><th>Total</th><th>44</th></tr></table></div>' +
  '<div class="section"><h1>6. Gains, Transfers & Separations</h1><table><tr><th>Category</th><th>Q3</th><th>Q4</th></tr>' +
  '<tr><td>Gains</td><td>25</td><td>61</td></tr><tr><td>Transfers</td><td>12</td><td>53</td></tr>' +
  '<tr><td>Separations</td><td>5</td><td>2</td></tr></table></div>' +
  '<div class="section"><h1>7. Upcoming PRD & SEAOS (Quarter 4)</h1>' +
  '<p><strong>PRD View:</strong></p><table><tr><th>Rate</th><th>Name</th><th>PRD</th><th>Status</th></tr>' +
  '<tr><td>ITC</td><td>THOMPSON, DERRICK ALLEN</td><td>8/1/2026</td><td>Orders on file – EDD AUG 2026</td></tr>' +
  '<tr><td>AT2</td><td>SOBCZAK, NATALIE ROSE</td><td>8/1/2026</td><td>Medical Separation</td></tr>' +
  '<tr><td>YNCS</td><td>COOPER, ASHLEY CLARISSA</td><td>8/1/2026</td><td>Fleet Reserve Approved</td></tr>' +
  '<tr><td>IS1</td><td>BRYANT, JORDAN ROBERT</td><td>8/1/2026</td><td>Medical Separation</td></tr>' +
  '<tr><td>AWO2</td><td>HYDE, REBECCA LYNN</td><td>8/1/2026</td><td>Medical Separation</td></tr>' +
  '<tr><td>ITC</td><td>MANSELL, AMIE E</td><td>9/1/2026</td><td>LIMDU</td></tr>' +
  '<tr><td>AT1</td><td>SETTLE, BRANDON MICHAEL</td><td>9/1/2026</td><td>Fleet Reserve Approved</td></tr>' +
  '<tr><td>AWO2</td><td>QUICK, MICHAEL JOSEPH</td><td>10/1/2026</td><td>Reenlistment</td></tr>' +
  '<tr><td>AWO1</td><td>CHAPMAN, BLAKEDANIEL T</td><td>10/1/2026</td><td>Orders on file – EDD SEP 2026</td></tr>' +
  '<tr><td>AWO1</td><td>MCCROREY, AARON TYLER</td><td>10/1/2026</td><td>Orders on file – EDD JAN 2027</td></tr></table>' +
  '<p><strong>SEAOS View:</strong></p><table><tr><th>Rate</th><th>Name</th><th>SEAOS</th><th>Career Intention</th></tr>' +
  '<tr><td>AWO2</td><td>ATTARAN, TAEYA MARIANNA</td><td>8/19/2026</td><td>Medical Separation</td></tr>' +
  '<tr><td>AT1</td><td>SETTLE, BRANDON MICHAEL</td><td>9/8/2026</td><td>Fleet Reserve Approved</td></tr>' +
  '<tr><td>LS1</td><td>SACDAL, DAVID JOHN</td><td>9/23/2026</td><td>Separation</td></tr>' +
  '<tr><td>YNCS</td><td>COOPER, ASHLEY CLARISSA</td><td>9/26/2026</td><td>Fleet Reserve Approved</td></tr>' +
  '<tr><td>AWO1</td><td>MCCROREY, AARON TYLER</td><td>10/6/2026</td><td>Reenlistment</td></tr>' +
  '<tr><td>AWO2</td><td>QUICK, MICHAEL JOSEPH</td><td>10/13/2026</td><td>Reenlistment</td></tr>' +
  '<tr><td>IT2</td><td>FABRE, CLARA MARQUET</td><td>11/7/2026</td><td>Reenlistment with SRB</td></tr></table></div>' +
  '<div class="section"><h1>8. Transition Compliance (VOW)</h1>' +
  '<p><strong>Compliance Rate:</strong> 100%</p>' +
  '<p><strong>Checklist:</strong></p><ul>' +
  '<li>DMDC-documented Initial Counseling ✓</li><li>Pre-Separation Counseling ✓</li>' +
  '<li>Department of Labor Workshop ✓</li><li>VA Benefits Briefing Attendance ✓</li>' +
  '<li>Capstone Completion ✓</li></ul>' +
  '<p><strong>Q4 Goal:</strong> On time Zone A/B Initial Counseling and Pre-Separation Counseling.</p></div>' +
  '<div class="section"><h1>9. Recent NAVADMIN Updates</h1>' +
  '<p><strong>101/26</strong> (04/29/2026) — Navy Uniform Updates: SDB/Eisenhower jacket for E-7+, Black Garrison Cap, NWU Type III in Pentagon (from 4 May 2026). NCR rules unchanged.</p>' +
  '<p><strong>134/26</strong> (06/04/2026) — Expanded Operational Stress Control & Warrior Toughness: mandatory training modules in GMT and Sailor 360.</p>' +
  '<p><strong>136/26</strong> (06/04/2026) — Navy COOL Expansion: more credentials, wider eligibility, streamlined funding.</p>' +
  '<p><strong>148/26</strong> (06/22/2026) — BRS CY27 Continuation Pay: AC 2.5×–13×, SELRES 0.5×–6× monthly basic pay.</p></div>' +
  '<hr><p style="font-size:11px;color:#999;text-align:center;margin-top:30px">VUP-19 (SHORE) Career Development Report — FY-26</p>' +
  '</body></html>';
  var win = window.open('','_blank');
  if(win){
    win.document.write(html);
    win.document.close();
    win.focus();
    setTimeout(function(){ win.print(); }, 500);
  } else {
    alert('Please allow pop-ups to export the PDF outline.');
  }
}

refreshSlideData(0);
console.log('VUP-19 Report — Complete 13-slide deck ready.');
</script>
</body>
</html>
