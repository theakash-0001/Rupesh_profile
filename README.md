<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rupesh Kushwaha – Inventory Manager & ERP Consultant</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;600;700&family=IBM+Plex+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}

:root{
  --navy:#0D1B2A;
  --navy-mid:#162436;
  --navy-light:#1E3148;
  --gold:#C8A96E;
  --gold-light:#E8D5A8;
  --gold-pale:#F7F0E2;
  --white:#FEFCF8;
  --muted:#8A9BB0;
  --border:#D6C9AA;
  --text:#1C2B3A;
}

body{
  font-family:'IBM Plex Sans',sans-serif;
  background:var(--white);
  color:var(--text);
  min-height:100vh;
}

/* HERO */
.hero{
  background:var(--navy);
  color:#fff;
  position:relative;
  overflow:hidden;
  padding:0;
}
.hero-decor{
  position:absolute;top:-60px;right:-60px;
  width:320px;height:320px;border-radius:50%;
  border:60px solid rgba(200,169,110,0.08);pointer-events:none;
}
.hero-decor2{
  position:absolute;bottom:-40px;left:120px;
  width:180px;height:180px;border-radius:50%;
  border:40px solid rgba(200,169,110,0.05);pointer-events:none;
}
.hero-inner{
  max-width:1020px;margin:0 auto;padding:60px 36px 52px;
  display:grid;grid-template-columns:auto 1fr;gap:40px;align-items:center;
  position:relative;z-index:1;
}
.avatar{
  width:120px;height:120px;border-radius:50%;
  background:linear-gradient(135deg,var(--gold) 0%,#8B6820 100%);
  display:flex;align-items:center;justify-content:center;
  font-family:'Cormorant Garamond',serif;font-size:48px;font-weight:700;
  color:var(--navy);flex-shrink:0;
  box-shadow:0 0 0 5px rgba(200,169,110,0.2);
}
.hero-text .tag{
  font-size:10px;letter-spacing:0.22em;text-transform:uppercase;
  color:var(--gold);font-weight:500;margin-bottom:14px;
}
.hero-text h1{
  font-family:'Cormorant Garamond',serif;
  font-size:clamp(2.2rem,5vw,3.2rem);font-weight:700;
  line-height:1.05;margin-bottom:10px;letter-spacing:-0.01em;
}
.hero-text .role{
  font-size:15px;color:rgba(255,255,255,0.6);
  font-weight:300;margin-bottom:28px;
}
.contact-bar{display:flex;flex-wrap:wrap;gap:20px;}
.cpill{display:flex;align-items:center;gap:7px;font-size:13px;color:rgba(255,255,255,0.65);}
.cpill svg{opacity:0.5;flex-shrink:0;}

/* NAV STRIP */
.nav-strip{
  background:var(--navy-mid);
  border-bottom:1px solid rgba(200,169,110,0.15);
}
.nav-strip ul{
  max-width:1020px;margin:0 auto;padding:0 36px;
  display:flex;gap:0;list-style:none;
}
.nav-strip a{
  display:block;padding:14px 20px;font-size:12px;letter-spacing:0.12em;
  text-transform:uppercase;color:rgba(255,255,255,0.45);text-decoration:none;
  border-bottom:2px solid transparent;transition:color 0.2s,border-color 0.2s;
}
.nav-strip a:hover{color:var(--gold);border-bottom-color:var(--gold);}

/* LAYOUT */
.page{
  max-width:1020px;margin:0 auto;padding:52px 36px;
  display:grid;grid-template-columns:1fr 290px;gap:44px;align-items:start;
}

/* SECTION */
.sec{margin-bottom:44px;}
.sec-label{
  font-size:10px;letter-spacing:0.22em;text-transform:uppercase;
  color:var(--gold);font-weight:500;margin-bottom:22px;
  display:flex;align-items:center;gap:12px;
}
.sec-label::after{content:'';flex:1;height:1px;background:var(--border);}

/* ABOUT */
.about-p{font-size:15px;color:#3D5068;line-height:1.9;margin-bottom:0;}
.about-p strong{color:var(--text);font-weight:500;}

/* TIMELINE CARDS */
.tcard{
  background:#fff;border:1px solid var(--border);
  border-left:3px solid var(--gold);border-radius:0 12px 12px 0;
  padding:22px 24px;margin-bottom:16px;transition:box-shadow 0.2s;
}
.tcard:hover{box-shadow:0 4px 20px rgba(13,27,42,0.06);}
.tcard-top{
  display:flex;justify-content:space-between;align-items:flex-start;
  margin-bottom:6px;flex-wrap:wrap;gap:8px;
}
.tcard h3{
  font-family:'Cormorant Garamond',serif;font-size:18px;font-weight:600;
  color:var(--navy);
}
.tcard .org{font-size:13px;font-weight:500;color:var(--gold);margin-bottom:10px;}
.tcard .badge{
  font-size:11px;background:var(--gold-pale);color:#7A5A20;
  padding:4px 12px;border-radius:20px;white-space:nowrap;font-weight:500;
}
.bullet-list{margin-top:10px;padding-left:0;list-style:none;}
.bullet-list li{
  font-size:13.5px;color:#4A6070;line-height:1.7;
  padding:4px 0 4px 16px;position:relative;
}
.bullet-list li::before{
  content:'';position:absolute;left:0;top:12px;
  width:5px;height:5px;border-radius:50%;background:var(--gold);
}

/* ACHIEVEMENTS */
.achieve-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
.achieve-card{
  background:#fff;border:1px solid var(--border);border-radius:12px;
  padding:20px;display:flex;gap:14px;align-items:flex-start;
}
.achieve-icon{
  width:38px;height:38px;border-radius:10px;background:var(--gold-pale);
  display:flex;align-items:center;justify-content:center;flex-shrink:0;
}
.achieve-card p{font-size:13px;color:#4A6070;line-height:1.6;}
.achieve-card strong{font-size:14px;color:var(--navy);font-weight:500;display:block;margin-bottom:4px;}

/* SKILLS */
.skills-wrap{display:flex;flex-wrap:wrap;gap:9px;}
.skill{
  background:#fff;border:1px solid var(--border);border-radius:7px;
  padding:8px 14px;font-size:13px;color:var(--text);display:flex;align-items:center;gap:7px;
}
.skill-dot{width:6px;height:6px;border-radius:50%;background:var(--gold);flex-shrink:0;}

/* SIDEBAR */
.scard{
  background:#fff;border:1px solid var(--border);border-radius:14px;
  padding:22px 20px;margin-bottom:18px;
}
.scard h4{
  font-size:10px;letter-spacing:0.2em;text-transform:uppercase;
  color:var(--gold);font-weight:500;margin-bottom:16px;
}
.info-row{
  display:flex;justify-content:space-between;padding:9px 0;
  border-bottom:1px solid var(--border);font-size:13px;gap:8px;
}
.info-row:last-child{border-bottom:none;}
.il{color:var(--muted);}
.iv{color:var(--text);font-weight:500;text-align:right;}

/* LANG */
.lang-item{margin-bottom:14px;}
.lang-item:last-child{margin-bottom:0;}
.lh{display:flex;justify-content:space-between;font-size:13px;margin-bottom:6px;}
.ln{color:var(--text);font-weight:500;}
.ll{color:var(--muted);font-size:12px;}
.lbar{height:4px;background:var(--gold-pale);border-radius:2px;overflow:hidden;}
.lfill{height:100%;background:var(--gold);border-radius:2px;}

/* CERT */
.cert-item{padding:10px 0;border-bottom:1px solid var(--border);font-size:13px;}
.cert-item:last-child{border-bottom:none;}
.cert-name{color:var(--text);font-weight:500;margin-bottom:3px;}
.cert-sub{color:var(--muted);font-size:12px;}

/* STRENGTH PILLS */
.strength-wrap{display:flex;flex-wrap:wrap;gap:7px;}
.spill{
  background:var(--gold-pale);color:#7A5A20;font-size:11.5px;
  font-weight:500;padding:5px 11px;border-radius:20px;
}

/* STATS STRIP */
.stats-strip{
  background:var(--navy-light);border-top:1px solid rgba(200,169,110,0.12);
}
.stats-inner{
  max-width:1020px;margin:0 auto;padding:28px 36px;
  display:grid;grid-template-columns:repeat(4,1fr);gap:1px;
}
.stat-block{text-align:center;padding:10px 8px;}
.stat-num{font-family:'Cormorant Garamond',serif;font-size:32px;font-weight:700;color:var(--gold);line-height:1;}
.stat-lbl{font-size:11px;color:rgba(255,255,255,0.45);margin-top:5px;letter-spacing:0.05em;}

/* FOOTER */
footer{
  text-align:center;padding:28px 20px;font-size:12px;
  color:var(--muted);border-top:1px solid var(--border);letter-spacing:0.04em;
}

@media(max-width:700px){
  .hero-inner{grid-template-columns:1fr;text-align:center;}
  .avatar{margin:0 auto;}
  .contact-bar{justify-content:center;}
  .page{grid-template-columns:1fr;padding:32px 16px;}
  .achieve-grid{grid-template-columns:1fr;}
  .nav-strip ul{overflow-x:auto;}
  .stats-inner{grid-template-columns:1fr 1fr;}
}
</style>
</head>
<body>

<!-- HERO -->
<header class="hero">
  <div class="hero-decor"></div>
  <div class="hero-decor2"></div>
  <div class="hero-inner">
    <div class="avatar">RK</div>
    <div class="hero-text">
      <p class="tag">Personal Profile</p>
      <h1>Rupesh Kushwaha</h1>
      <p class="role">Inventory Management Specialist &nbsp;·&nbsp; ERP Functional Consultant &nbsp;·&nbsp; Back Office Executive</p>
      <div class="contact-bar">
        <span class="cpill">
          <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.8 19.8 0 01-8.63-3.07A19.5 19.5 0 013.07 10.8a19.8 19.8 0 01-3-8.63A2 2 0 012 0h3a2 2 0 012 1.72 12.8 12.8 0 00.7 2.81 2 2 0 01-.45 2.11L6.09 7.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45 12.8 12.8 0 002.81.7A2 2 0 0122 14v2.92z"/></svg>
          +91-8368744986
        </span>
        <span class="cpill">
          <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><rect x="2" y="4" width="20" height="16" rx="2"/><polyline points="22,6 12,13 2,6"/></svg>
          Thekumars.rupesh001@gmail.com
        </span>
        <span class="cpill">
          <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M21 10c0 7-9 13-9 13S3 17 3 10a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
          Greater Noida, Uttar Pradesh, India
        </span>
        <span class="cpill">
          <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M16 8a6 6 0 016 6v7h-4v-7a2 2 0 00-2-2 2 2 0 00-2 2v7h-4v-7a6 6 0 016-6z"/><rect x="2" y="9" width="4" height="12"/><circle cx="4" cy="4" r="2"/></svg>
          linkedin.com/in/rupeshkushwaha-735b8538a
        </span>
      </div>
    </div>
  </div>
</header>

<!-- STATS STRIP -->
<div class="stats-strip">
  <div class="stats-inner">
    <div class="stat-block">
      <div class="stat-num">3+</div>
      <div class="stat-lbl">Years Experience</div>
    </div>
    <div class="stat-block">
      <div class="stat-num">50+</div>
      <div class="stat-lbl">ERP Users Supported</div>
    </div>
    <div class="stat-block">
      <div class="stat-num">1K+</div>
      <div class="stat-lbl">Records / Month</div>
    </div>
    <div class="stat-block">
      <div class="stat-num">30%</div>
      <div class="stat-lbl">Faster Issue Resolution</div>
    </div>
  </div>
</div>

<!-- NAV -->
<nav class="nav-strip">
  <ul>
    <li><a href="#about">About</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#achievements">Achievements</a></li>
    <li><a href="#certifications">Certifications</a></li>
    <li><a href="#education">Education</a></li>
  </ul>
</nav>

<!-- MAIN -->
<main class="page">
  <div>

    <!-- ABOUT -->
    <div class="sec" id="about">
      <p class="sec-label">Professional Summary</p>
      <p class="about-p">
        Detail-oriented <strong>Inventory Management Specialist and ERP Functional Consultant</strong> with hands-on experience in optimizing stock levels, supporting ERP implementations, data management, MIS reporting, and administrative operations. Proven ability to support <strong>50+ users</strong> across retail, accounts, and supply chain functions, ensuring data accuracy, process efficiency, and timely issue resolution.
      </p>
      <br>
      <p class="about-p">
        Skilled in <strong>Logic ERP, MS Excel, CRM tools</strong>, demand forecasting, ABC analysis, and workflow coordination, with a strong focus on reporting optimization and client support. Recognized for professionalism, confidentiality handling, and the ability to work independently in fast-paced business environments. Passionate about driving <strong>operational excellence</strong> through data-driven strategies and effective cross-functional collaboration.
      </p>
    </div>

    <!-- EXPERIENCE -->
    <div class="sec" id="experience">
      <p class="sec-label">Professional Experience</p>

      <!-- CAO Jewellery -->
      <div class="tcard">
        <div class="tcard-top">
          <div>
            <h3>Inventory Management Specialist</h3>
            <p class="org">CAO Jewellery · Janakpuri West, New Delhi</p>
          </div>
          <span class="badge">April 2026 – Present</span>
        </div>
        <ul class="bullet-list">
          <li>Optimized stock levels and minimized carrying costs through effective <strong>demand forecasting</strong> and <strong>ABC analysis</strong>.</li>
          <li>Reduced stockouts and overstocking, significantly improving overall cash flow for the business.</li>
          <li>Led warehouse team operations and maintained strong supplier relationships for streamlined procurement.</li>
          <li>Enhanced cross-functional collaboration between procurement, sales, and finance departments.</li>
          <li>Implemented real-time inventory tracking systems to ensure accurate stock reporting and decision-making.</li>
        </ul>
      </div>

      <!-- Brijwasi -->
      <div class="tcard">
        <div class="tcard-top">
          <div>
            <h3>IT Manager</h3>
            <p class="org">Brijwasi Food Company · Greater Noida</p>
          </div>
          <span class="badge">January 2025 – April 2026</span>
        </div>
        <ul class="bullet-list">
          <li>Managed IT infrastructure, systems administration, and technology resources across the food processing organization.</li>
          <li>Oversaw ERP system deployment, user onboarding, and ongoing functional support across departments.</li>
          <li>Coordinated technology upgrades and ensured operational continuity through proactive issue resolution.</li>
          <li>Liaised with vendors and internal teams to maintain hardware, software, and network reliability.</li>
        </ul>
      </div>

      <!-- Logic ERP -->
      <div class="tcard">
        <div class="tcard-top">
          <div>
            <h3>ERP Functional Consultant / Back Office Analyst</h3>
            <p class="org">Logic ERP Pvt. Ltd. · Noida</p>
          </div>
          <span class="badge">March 2024 – January 2026</span>
        </div>
        <ul class="bullet-list">
          <li>Provided functional ERP support to <strong>50+ users</strong> across retail, accounts, and inventory modules, resolving daily operational issues.</li>
          <li>Managed high-volume data processing, ERP documentation, and MIS reporting for retail, accounts, and supply chain operations.</li>
          <li>Coordinated ERP issues with cross-functional teams, achieving <strong>30% faster issue resolution</strong>.</li>
          <li>Processed <strong>1,000+ inventory and client data records/month</strong>, ensuring data accuracy and real-time ERP updates.</li>
          <li>Generated daily and monthly MIS reports and stock summaries, reducing manual reporting effort by <strong>20%</strong>.</li>
          <li>Assisted in ERP implementation, configuration, user training, and ongoing technical support.</li>
          <li>Produced consolidated reports (sales + purchases + stock) for management decision-making.</li>
          <li>Managed PO/SO creation, verification, tracking, and compliance from order entry to dispatch.</li>
        </ul>
      </div>
    </div>

    <!-- SKILLS -->
    <div class="sec" id="skills">
      <p class="sec-label">Core Skills</p>
      <div class="skills-wrap">
        <div class="skill"><span class="skill-dot"></span>Logic ERP</div>
        <div class="skill"><span class="skill-dot"></span>Inventory Management</div>
        <div class="skill"><span class="skill-dot"></span>Demand Forecasting</div>
        <div class="skill"><span class="skill-dot"></span>ABC Analysis</div>
        <div class="skill"><span class="skill-dot"></span>MS Excel</div>
        <div class="skill"><span class="skill-dot"></span>Power BI</div>
        <div class="skill"><span class="skill-dot"></span>Power Query</div>
        <div class="skill"><span class="skill-dot"></span>MS Word</div>
        <div class="skill"><span class="skill-dot"></span>PowerPoint</div>
        <div class="skill"><span class="skill-dot"></span>MIS Reporting</div>
        <div class="skill"><span class="skill-dot"></span>CRM Tools</div>
        <div class="skill"><span class="skill-dot"></span>PO / SO Management</div>
        <div class="skill"><span class="skill-dot"></span>Data Entry & Processing</div>
        <div class="skill"><span class="skill-dot"></span>Financial Billing & Invoicing</div>
        <div class="skill"><span class="skill-dot"></span>Back Office Operations</div>
        <div class="skill"><span class="skill-dot"></span>Warehouse Management</div>
        <div class="skill"><span class="skill-dot"></span>Supplier Relationship Mgmt</div>
        <div class="skill"><span class="skill-dot"></span>Market Research</div>
        <div class="skill"><span class="skill-dot"></span>AI Tools (BE10X)</div>
        <div class="skill"><span class="skill-dot"></span>Administrative Support</div>
      </div>
    </div>

    <!-- ACHIEVEMENTS -->
    <div class="sec" id="achievements">
      <p class="sec-label">Achievements</p>
      <div class="achieve-grid">
        <div class="achieve-card">
          <div class="achieve-icon">
            <svg width="18" height="18" fill="none" stroke="#C8A96E" stroke-width="2" viewBox="0 0 24 24"><circle cx="12" cy="8" r="6"/><path d="M15.477 12.89L17 22l-5-3-5 3 1.523-9.11"/></svg>
          </div>
          <div>
            <strong>Best Employee Award</strong>
            <p>Recognized for excellence in ERP functional support, MIS reporting, operational efficiency, and back-office process management.</p>
          </div>
        </div>
        <div class="achieve-card">
          <div class="achieve-icon">
            <svg width="18" height="18" fill="none" stroke="#C8A96E" stroke-width="2" viewBox="0 0 24 24"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
          </div>
          <div>
            <strong>30% Faster Issue Resolution</strong>
            <p>Improved cross-functional ERP issue coordination, cutting resolution time by nearly a third across retail and supply chain users.</p>
          </div>
        </div>
        <div class="achieve-card">
          <div class="achieve-icon">
            <svg width="18" height="18" fill="none" stroke="#C8A96E" stroke-width="2" viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/></svg>
          </div>
          <div>
            <strong>20% Reporting Efficiency Gain</strong>
            <p>Reduced MIS and reporting turnaround time through process improvements and streamlined data handling workflows.</p>
          </div>
        </div>
        <div class="achieve-card">
          <div class="achieve-icon">
            <svg width="18" height="18" fill="none" stroke="#C8A96E" stroke-width="2" viewBox="0 0 24 24"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg>
          </div>
          <div>
            <strong>AI Tools Certification</strong>
            <p>Completed BE10X AI Tools Workshop — certified in leveraging AI for productivity, data analysis, and presentation creation.</p>
          </div>
        </div>
        <div class="achieve-card">
          <div class="achieve-icon">
            <svg width="18" height="18" fill="none" stroke="#C8A96E" stroke-width="2" viewBox="0 0 24 24"><path d="M20 7H4a2 2 0 00-2 2v6a2 2 0 002 2h16a2 2 0 002-2V9a2 2 0 00-2-2z"/><path d="M16 21V5a2 2 0 00-2-2h-4a2 2 0 00-2 2v16"/></svg>
          </div>
          <div>
            <strong>1,000+ Records / Month</strong>
            <p>Consistently processed large volumes of inventory and client data with high accuracy and real-time ERP synchronization.</p>
          </div>
        </div>
        <div class="achieve-card">
          <div class="achieve-icon">
            <svg width="18" height="18" fill="none" stroke="#C8A96E" stroke-width="2" viewBox="0 0 24 24"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87"/><path d="M16 3.13a4 4 0 010 7.75"/></svg>
          </div>
          <div>
            <strong>50+ ERP Users Supported</strong>
            <p>Delivered functional ERP support across retail, accounts, and inventory departments, consistently resolving daily operational issues.</p>
          </div>
        </div>
      </div>
    </div>

  </div>

  <!-- SIDEBAR -->
  <aside>

    <div class="scard">
      <h4>Personal Details</h4>
      <div class="info-row"><span class="il">Name</span><span class="iv">Rupesh Kushwaha</span></div>
      <div class="info-row"><span class="il">Location</span><span class="iv">Greater Noida, India</span></div>
      <div class="info-row"><span class="il">Phone</span><span class="iv">+91-8368744986</span></div>
      <div class="info-row"><span class="il">Email</span><span class="iv" style="font-size:11.5px;word-break:break-all;">theharry229@gmail.com</span></div>
      <div class="info-row"><span class="il">LinkedIn</span><span class="iv" style="font-size:11px;word-break:break-all;">rupeshkushwaha-735b8538a</span></div>
      <div class="info-row"><span class="il">Status</span><span class="iv" style="color:#2E7D32;">Available</span></div>
    </div>

    <div class="scard" id="certifications">
      <h4>Certifications</h4>
      <div class="cert-item">
        <p class="cert-name">Advance Diploma in Computer Applications (ADCA)</p>
        <p class="cert-sub">Shiv Institute, Noida · 2024</p>
      </div>
      <div class="cert-item">
        <p class="cert-name">Logic ERP Training Certificate</p>
        <p class="cert-sub">All ERP Modules · April 2025</p>
      </div>
      <div class="cert-item">
        <p class="cert-name">AI Tools Workshop</p>
        <p class="cert-sub">BE10X · Leveraging AI for Productivity</p>
      </div>
      <div class="cert-item">
        <p class="cert-name">MS Office Suite</p>
        <p class="cert-sub">Word, Excel, PowerPoint, Power BI, Power Query</p>
      </div>
    </div>

    <div class="scard" id="education">
      <h4>Education</h4>
      <div class="cert-item">
        <p class="cert-name">Bachelor of Commerce — Financial Accounting</p>
        <p class="cert-sub">IGNOU · July 2024 – July 2028</p>
      </div>
      <div class="cert-item">
        <p class="cert-name">ADCA — Computer & Information Sciences</p>
        <p class="cert-sub">Shiv Institute, Noida · Jan – Jul 2024</p>
      </div>
      <div class="cert-item">
        <p class="cert-name">Class XII — CBSE</p>
        <p class="cert-sub">2021 – 2023</p>
      </div>
      <div class="cert-item">
        <p class="cert-name">Class X — CBSE</p>
        <p class="cert-sub">2020 – 2023</p>
      </div>
    </div>

    <div class="scard">
      <h4>Languages</h4>
      <div class="lang-item">
        <div class="lh"><span class="ln">Hindi</span><span class="ll">Native</span></div>
        <div class="lbar"><div class="lfill" style="width:100%"></div></div>
      </div>
      <div class="lang-item">
        <div class="lh"><span class="ln">English</span><span class="ll">Professional Proficiency</span></div>
        <div class="lbar"><div class="lfill" style="width:78%"></div></div>
      </div>
    </div>

    <div class="scard">
      <h4>Professional Strengths</h4>
      <div class="strength-wrap">
        <span class="spill">PO / SO Management</span>
        <span class="spill">Order Lifecycle</span>
        <span class="spill">Data Accuracy</span>
        <span class="spill">Confidentiality</span>
        <span class="spill">Time Management</span>
        <span class="spill">Cross-team Coordination</span>
        <span class="spill">Independent Work</span>
        <span class="spill">Client Communication</span>
        <span class="spill">Stock Optimization</span>
        <span class="spill">Supplier Relations</span>
        <span class="spill">Process Improvement</span>
        <span class="spill">Fast-paced Environments</span>
      </div>
    </div>

  </aside>
</main>

<footer>
  &copy; 2026 Rupesh Kushwaha &nbsp;·&nbsp; Inventory Manager & ERP Consultant &nbsp;·&nbsp; Greater Noida, India
</footer>

</body>
</html>
