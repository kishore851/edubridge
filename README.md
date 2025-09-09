<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>EDUBRIDGE — Learning for All</title>
  <meta name="description" content="EDUBRIDGE - AI + human mentors connecting underprivileged students with learning and scholarships.">
  <style>
    /* ========== Basic reset & variables ========== */
    :root{
      --bg:#f6f8fb;
      --card:#ffffff;
      --accent:#0b6cff;
      --muted:#5b6675;
      --success:#00a86b;
      --danger:#e24b4b;
      --glass: rgba(255,255,255,0.6);
      --radius:14px;
      --maxw:1100px;
      --shadow: 0 6px 20px rgba(11,108,255,0.08);
      --tiny-shadow: 0 3px 10px rgba(15,20,30,0.05);
      font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      background: linear-gradient(180deg, #f6f8fb 0%, #eef3ff 100%);
      color:#1f2933;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.45;
    }
    a{color:var(--accent); text-decoration:none;}
    .wrap{max-width:var(--maxw); margin:32px auto; padding:24px;}
    header{
      display:flex; align-items:center; justify-content:space-between;
      gap:12px; background:transparent; padding:12px 24px; border-radius:12px;
    }

    /* ========== Top nav / hero ========== */
    .brand {
      display:flex; align-items:center; gap:12px;
    }
    .logo{
      width:56px; height:56px; border-radius:12px;
      background:linear-gradient(135deg,#0b6cff,#3ab0ff);
      display:flex; align-items:center; justify-content:center;
      color:white; font-weight:700; font-size:20px; box-shadow:var(--shadow);
    }
    nav{
      display:flex; gap:16px; align-items:center; font-weight:600;
    }
    .cta{
      background:var(--accent); color:#fff; padding:10px 16px; border-radius:10px;
      box-shadow:var(--tiny-shadow); font-weight:700;
    }

    .hero{
      display:grid; grid-template-columns:1fr 420px; gap:28px; align-items:center;
      margin-top:18px;
    }
    .hero-card{
      background:var(--card); padding:28px; border-radius:var(--radius); box-shadow:var(--shadow);
    }
    .hero h1{margin:0 0 8px; font-size:28px}
    .hero p{color:var(--muted); margin:0 0 18px}

    .features{
      display:grid; grid-template-columns:repeat(3,1fr); gap:16px; margin-top:18px;
    }
    .feature{
      background:linear-gradient(180deg,#fff,#fbfdff); padding:16px; border-radius:12px;
      box-shadow:var(--tiny-shadow);
    }
    .feature h4{margin:6px 0 0}

    /* ========== Forms & panels ========== */
    .panel{background:var(--card); padding:18px; border-radius:12px; box-shadow:var(--tiny-shadow)}
    label{display:block; font-size:13px; margin-bottom:6px; color:#30363a}
    input[type="text"], input[type="email"], input[type="number"], select, textarea {
      width:100%; padding:10px 12px; border-radius:10px; border:1px solid #e6edf6;
      background:linear-gradient(180deg,#fff,#fbfdff); outline:none;
      font-size:14px; color:#0b1a2b;
    }
    textarea{min-height:100px; resize:vertical; padding-top:12px}
    .row{display:flex; gap:12px}
    .row > *{flex:1}

    .btn{
      display:inline-block; padding:10px 14px; border-radius:10px; font-weight:700; cursor:pointer;
      border:0;
    }
    .btn-primary{background:var(--accent); color:white}
    .btn-ghost{background:transparent; border:1px solid #dbe8ff; color:var(--accent)}

    /* ========== Mentor login/signup (CSS-only modal using :target) ========== */
    .modal {
      position:fixed; inset:0; display:flex; align-items:center; justify-content:center;
      background:rgba(10,15,30,0.45); visibility:hidden; opacity:0; transition:all .18s;
      z-index:80;
    }
    .modal:target{visibility:visible; opacity:1}
    .modal-card{width:420px; max-width:94%; background:var(--card); padding:20px; border-radius:12px; box-shadow:var(--shadow)}
    .modal h3{margin:0 0 10px}

    .close-link{float:right; font-size:18px; color:var(--muted); text-decoration:none; margin-top:-6px}

    /* ========== Sponsor / Scholarship ========== */
    .sponsor-grid{display:grid; grid-template-columns:1fr 380px; gap:18px; margin-top:18px}
    .small{font-size:13px; color:var(--muted)}

    /* ========== AI Tutor card (visual only) ========== */
    .ai-box{background:linear-gradient(180deg,#fbfdff,#fff); padding:14px; border-radius:12px; border:1px dashed #e6f0ff}
    .chat-preview{height:160px; overflow:auto; padding:8px; border-radius:10px; background:#f7fbff; border:1px solid #eef6ff}

    /* ========== Footer ========== */
    footer{margin-top:28px; text-align:center; color:var(--muted); font-size:13px; padding:18px 0}

    /* ========== Responsiveness ========== */
    @media (max-width:980px){
      .hero{grid-template-columns:1fr}
      .sponsor-grid{grid-template-columns:1fr}
      .features{grid-template-columns:repeat(2,1fr)}
    }
    @media (max-width:560px){
      nav{display:none}
      .brand{gap:8px}
      .features{grid-template-columns:1fr}
    }

    /* ========== tiny accessible focus styles ========== */
    a:focus, button:focus, input:focus, select:focus, textarea:focus{outline:3px solid rgba(11,108,255,0.14); outline-offset:2px}
  </style>
</head>
<body>
  <div class="wrap" role="document">
    <header>
      <div class="brand" aria-label="EDUBRIDGE brand">
        <div class="logo" aria-hidden="true">EB</div>
        <div>
          <div style="font-weight:800">EDUBRIDGE</div>
          <div style="font-size:12px;color:var(--muted)">AI + human mentors • Scholarships for the underserved</div>
        </div>
      </div>

      <nav>
        <a href="#about">About</a>
        <a href="#mentors">Mentors</a>
        <a href="#sponsor">Sponsorship</a>
        <a href="#safety">Safety</a>
        <a class="cta" href="#get-started">Get Started</a>
      </nav>
    </header>

    <!-- HERO -->
    <section class="hero">
      <div class="hero-card">
        <h1>Education that reaches everyone</h1>
        <p>EDUBRIDGE brings AI tutors and verified human mentors together with sponsorship & scholarship opportunities to help students from financially unstable and backward backgrounds access high-quality learning.</p>

        <div class="features" aria-hidden="false">
          <div class="feature">
            <strong>AI Tutor</strong>
            <div class="small">Personalized practice, adaptive quizzes and instant help — works 24/7.</div>
          </div>
          <div class="feature">
            <strong>Verified Mentors</strong>
            <div class="small">Volunteer and paid mentors can register, verify credentials and host sessions.</div>
          </div>
          <div class="feature">
            <strong>Sponsorships & Scholarships</strong>
            <div class="small">Sponsors fund full or partial courses; students can qualify via our scholar exam.</div>
          </div>
        </div>

        <div style="margin-top:16px;display:flex;gap:10px;flex-wrap:wrap">
          <a class="btn btn-primary" href="#get-started">Start Learning</a>
          <a class="btn btn-ghost" href="#mentors">Become a Mentor</a>
          <a class="btn btn-ghost" href="#sponsor">Sponsor a Student</a>
        </div>
      </div>

      <!-- Right column: quick panels -->
      <aside style="display:flex;flex-direction:column;gap:14px;">
        <div class="panel">
          <h3 style="margin:0 0 8px">AI Tutor (preview)</h3>
          <div class="ai-box">
            <div class="chat-preview" aria-live="polite">
              <div style="font-size:13px;color:var(--muted)">AI tutor ready — ask a question or start a practice quiz.</div>
            </div>
            <div style="display:flex;gap:8px;margin-top:12px">
              <a class="btn btn-primary" href="#ai">Open AI Chat</a>
              <a class="btn btn-ghost" href="#ai">Start Quiz</a>
            </div>
            <div style="font-size:12px;color:var(--muted);margin-top:8px">Note: This is UI only. Connect to your AI backend (OpenAI/other) to enable chat.</div>
          </div>
        </div>

        <div class="panel" id="mentors">
          <h3 style="margin:0 0 8px">Mentors & Live Sessions</h3>
          <div class="small">Mentors can register and sign in to host chat or video sessions with students. Video-links are generated per-session (server required).</div>
          <div style="margin-top:10px;display:flex;gap:8px">
            <a class="btn btn-primary" href="#mentor-login">Mentor Login</a>
            <a class="btn btn-ghost" href="#mentor-signup">Sign up</a>
          </div>
        </div>
      </aside>
    </section>

    <!-- ABOUT -->
    <section id="about" style="margin-top:22px;">
      <div class="hero-card panel">
        <h2 style="margin-top:0">How EDUBRIDGE works</h2>
        <ol style="padding-left:18px; color:var(--muted)">
          <li><strong>Students</strong> register for free accounts and can use AI tutoring tools immediately for practice and instant help.</li>
          <li><strong>Scholar Exam</strong> — students may take a short online exam (administered by EDUBRIDGE) that determines scholarship eligibility for mentor-led courses.</li>
          <li><strong>Mentors</strong> sign up, get verified, and list courses. They can run chat & video classes. Mentors receive stipends or donations depending on sponsorship rules.</li>
          <li><strong>Sponsors</strong> create sponsorships and fund selected students or full courses. The scholarship allocation is transparent and recorded.</li>
        </ol>
        <p class="small">Transparency & safety: IDs are anonymized for scholarship selection; payment & audit logs are stored securely (see Safety section below).</p>
      </div>
    </section>

    <!-- Sponsor & Scholarship -->
    <section id="sponsor" style="margin-top:18px;">
      <div class="sponsor-grid">
        <div class="panel">
          <h3 style="margin:0 0 8px">Sponsor / Scholarship Entry</h3>
          <p class="small">Sponsors can submit scholarship criteria and students can enter their Scholar Exam marks here. (This form is a front-end template — server processing required.)</p>

          <!-- Sponsor form (client-side validation only) -->
          <form id="sponsorForm" method="post" action="/api/sponsorship/submit" novalidate>
            <!-- NOTE: replace action with your real endpoint, use HTTPS -->
            <label for="sponsorName">Sponsor / Organization name</label>
            <input id="sponsorName" name="sponsorName" type="text" placeholder="e.g., BrightFuture Foundation" required>

            <label for="course">Course to sponsor</label>
            <select id="course" name="course" required>
              <option value="">Select a course</option>
              <option>Basic Digital Literacy</option>
              <option>Mathematics Foundations</option>
              <option>English Communication</option>
              <option>Science & Critical Thinking</option>
              <option>Vocational Skills</option>
            </select>

            <label for="amount">Sponsorship amount (INR / USD)</label>
            <input id="amount" name="amount" type="number" min="1" placeholder="Enter amount" required>

            <label for="scholar_marks">Scholar Exam marks (student entry)</label>
            <input id="scholar_marks" name="scholar_marks" type="number" min="0" max="100" placeholder="0 - 100">

            <div style="display:flex;gap:8px;margin-top:12px">
              <button class="btn btn-primary" type="submit">Submit Sponsorship</button>
              <a class="btn btn-ghost" href="#sponsor-logs">View Logs</a>
            </div>

            <p class="small" style="margin-top:10px">Server note: on submit, validate sponsor identity, store blockchain/audit trail record if you want immutable transparency, and run scholarship allocation logic on the server (not client-side).</p>
          </form>
        </div>

        <aside class="panel">
          <h4 style="margin:0 0 8px">Scholar Exam (for students)</h4>
          <p class="small">Students enter their scholar exam marks to be considered for scholarships. The allocation is decided by admin rules and sponsor criteria.</p>

          <form method="post" action="/api/student/scholar" novalidate>
            <label for="studentName">Student name</label>
            <input id="studentName" name="studentName" type="text" placeholder="Full name" required>

            <label for="studentEmail">Email</label>
            <input id="studentEmail" name="studentEmail" type="email" placeholder="student@example.com" required>

            <label for="marks">Scholar Exam marks</label>
            <input id="marks" name="marks" type="number" min="0" max="100" placeholder="Enter marks" required>

            <label for="note">Short note (optional)</label>
            <textarea id="note" name="note" placeholder="Tell us about your background or goals"></textarea>

            <div style="margin-top:10px">
              <button class="btn btn-primary" type="submit">Submit for Scholarship</button>
            </div>

            <p class="small" style="margin-top:10px">Server note: store student ID encrypted; only share anonymized metrics with sponsors. Use secure auth for students and mentors.</p>
          </form>
        </aside>
      </div>
    </section>

    <!-- Mentor login/signup modals (CSS-only using anchors) -->
    <div id="mentor-login" class="modal" aria-hidden="true">
      <div class="modal-card" role="dialog" aria-modal="true" aria-labelledby="mentor-login-title">
        <a class="close-link" href="#" title="Close">&times;</a>
        <h3 id="mentor-login-title">Mentor Login</h3>
        <form method="post" action="/api/mentor/login">
          <label for="mentorEmail">Email</label>
          <input id="mentorEmail" name="email" type="email" placeholder="mentor@example.com" required>
          <label for="mentorPass">Password</label>
          <input id="mentorPass" name="password" type="password" placeholder="••••••" required>
          <div style="margin-top:12px;display:flex;gap:8px">
            <button class="btn btn-primary" type="submit">Sign in</button>
            <a class="btn btn-ghost" href="#mentor-signup">Create account</a>
          </div>
          <p class="small" style="margin-top:10px">Server note: implement secure authentication (bcrypt/argon2 for password hashing), rate-limiting, and email verification.</p>
        </form>
      </div>
    </div>

    <div id="mentor-signup" class="modal" aria-hidden="true">
      <div class="modal-card" role="dialog" aria-modal="true" aria-labelledby="mentor-signup-title">
        <a class="close-link" href="#" title="Close">&times;</a>
        <h3 id="mentor-signup-title">Mentor Sign Up</h3>
        <form method="post" action="/api/mentor/signup" enctype="multipart/form-data">
          <label for="mname">Full name</label>
          <input id="mname" name="name" type="text" placeholder="Priya Kumar" required>
          <label for="memail">Email</label>
          <input id="memail" name="email" type="email" required>
          <label for="mphone">Phone (optional)</label>
          <input id="mphone" name="phone" type="text" placeholder="+91 ...">
          <label for="mcv">Upload credentials (pdf)</label>
          <input id="mcv" name="cv" type="file" accept=".pdf,image/*">
          <div style="margin-top:12px;display:flex;gap:8px">
            <button class="btn btn-primary" type="submit">Create Account</button>
            <a class="btn btn-ghost" href="#mentor-login">Back to login</a>
          </div>
          <p class="small" style="margin-top:10px">Server note: verify credentials manually or via automated checks; use secure file storage and virus scanning.</p>
        </form>
      </div>
    </div>

    <!-- Safety & transparency -->
    <section id="safety" style="margin-top:20px">
      <div class="panel">
        <h3 style="margin:0 0 8px">Safety, Privacy & Transparency</h3>
        <ul style="color:var(--muted)">
          <li><strong>Data privacy:</strong> store student PII encrypted; share only anonymized metrics with sponsors.</li>
          <li><strong>Mentor verification:</strong> manual + automated checks; rating & feedback visible to users.</li>
          <li><strong>Financial transparency:</strong> sponsorship receipts, allocation dashboards, and optional blockchain audit trail.</li>
          <li><strong>Child safety:</strong> mandatory guardian consent, session recording policies, and moderation tools.</li>
        </ul>
      </div>
    </section>

    <!-- Get started -->
    <section id="get-started" style="margin-top:20px">
      <div class="hero-card panel">
        <h3 style="margin-top:0">Ready to help or learn?</h3>
        <div style="display:flex;gap:12px;flex-wrap:wrap;margin-top:8px">
          <a class="btn btn-primary" href="#mentor-signup">I'm a Mentor</a>
          <a class="btn btn-ghost" href="#sponsor">I want to Sponsor</a>
          <a class="btn btn-ghost" href="#sponsor">I'm a Student</a>
        </div>
        <p class="small" style="margin-top:10px">For production: host on HTTPS, enable CSP headers, use secure cookies, enable server-side validation and rate-limiting.</p>
      </div>
    </section>

    <footer>
      <div>© <strong>EDUBRIDGE</strong> · Built for learning equity · <span style="color:var(--muted)">2025</span></div>
      <div style="margin-top:8px" class="small">This prototype is front-end only. Connect the forms to your server endpoints and AI/video providers to make it fully functional.</div>
    </footer>
  </div>

  <!-- ========== NOTES (no JS included to keep pure HTML/CSS) ==========
    What you need in backend to make features live:
      - Authentication endpoints (/api/mentor/login, /api/mentor/signup, student login/signup)
      - AI integration (OpenAI or local model) for /ai/chat endpoints
      - Video/meet integration (Jitsi/Zoom/WebRTC) to create per-session links
      - Sponsorship processing (secure payment processor like Stripe/Paytm), store audit logs
      - Scholar exam: server-side exam scoring & scholarship allocation algorithm
      - Security: HTTPS, CSP, secure cookies, server-side validation, rate limiting
      - Optional: blockchain audit trail for transparency (record sponsorship allocations)
    ================================================================= -->
</body>
</html>
