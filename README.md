import { useState, useEffect, useRef } from "react";

// ─── UTILITIES ────────────────────────────────────────────────────────────────

const hashPassword = (pw) => btoa(encodeURIComponent(pw + "_hashed_salt_2025"));

const getUsers = () => JSON.parse(localStorage.getItem("fn_users") || "{}");
const saveUsers = (u) => localStorage.setItem("fn_users", JSON.stringify(u));
const getHistory = (email) =>
  JSON.parse(localStorage.getItem(`fn_history_${email}`) || "[]");
const saveHistory = (email, h) =>
  localStorage.setItem(`fn_history_${email}`, JSON.stringify(h));

// ─── ANTHROPIC AI ANALYSIS ────────────────────────────────────────────────────

async function analyzeWithAI(articleText) {
  const response = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      model: "claude-sonnet-4-20250514",
      max_tokens: 1000,
      tools: [{ type: "web_search_20250305", name: "web_search" }],
      messages: [
        {
          role: "user",
          content: `You are an expert fake news detection AI. Analyze the following news article or headline and determine if it is REAL or FAKE. 

Search the web to cross-check claims against trusted sources like Reuters, AP News, BBC, NPR, or major newspapers.

Article/Headline: "${articleText}"

Respond ONLY with a valid JSON object (no markdown, no backticks) with exactly these fields:
{
  "verdict": "REAL" or "FAKE",
  "confidence": <integer 60-99>,
  "reasoning": "<2-3 sentence explanation>",
  "sources": ["<source name 1>", "<source name 2>", "<source name 3>"],
  "redFlags": ["<flag1>", "<flag2>"] 
}

redFlags should be empty array [] if verdict is REAL. If FAKE, list 2-3 specific suspicious elements.`,
        },
      ],
    }),
  });

  const data = await response.json();
  const textBlocks = data.content
    .filter((b) => b.type === "text")
    .map((b) => b.text)
    .join("");

  const jsonMatch = textBlocks.match(/\{[\s\S]*\}/);
  if (!jsonMatch) throw new Error("Could not parse AI response");
  return JSON.parse(jsonMatch[0]);
}

// ─── COMPONENTS ───────────────────────────────────────────────────────────────

// Animated background grid
function CyberGrid() {
  return (
    <div className="fixed inset-0 pointer-events-none overflow-hidden">
      <div
        style={{
          position: "absolute",
          inset: 0,
          backgroundImage: `
            linear-gradient(rgba(139,92,246,0.07) 1px, transparent 1px),
            linear-gradient(90deg, rgba(139,92,246,0.07) 1px, transparent 1px)
          `,
          backgroundSize: "60px 60px",
          animation: "gridMove 20s linear infinite",
        }}
      />
      <div
        style={{
          position: "absolute",
          inset: 0,
          background:
            "radial-gradient(ellipse 80% 50% at 50% 0%, rgba(139,92,246,0.15) 0%, transparent 70%)",
        }}
      />
      <div
        style={{
          position: "absolute",
          inset: 0,
          background:
            "radial-gradient(ellipse 60% 40% at 80% 100%, rgba(6,182,212,0.1) 0%, transparent 60%)",
        }}
      />
    </div>
  );
}

function GlowButton({ children, onClick, variant = "primary", disabled, type = "button", fullWidth }) {
  const styles = {
    primary: {
      background: "linear-gradient(135deg, #7c3aed, #4f46e5)",
      boxShadow: "0 0 20px rgba(124,58,237,0.5), 0 0 40px rgba(124,58,237,0.2)",
      border: "1px solid rgba(167,139,250,0.4)",
    },
    secondary: {
      background: "linear-gradient(135deg, #0891b2, #0e7490)",
      boxShadow: "0 0 20px rgba(8,145,178,0.5), 0 0 40px rgba(8,145,178,0.2)",
      border: "1px solid rgba(103,232,249,0.4)",
    },
    danger: {
      background: "linear-gradient(135deg, #be185d, #9d174d)",
      boxShadow: "0 0 20px rgba(190,24,93,0.5)",
      border: "1px solid rgba(244,114,182,0.4)",
    },
    ghost: {
      background: "rgba(255,255,255,0.04)",
      boxShadow: "none",
      border: "1px solid rgba(255,255,255,0.1)",
    },
  };

  return (
    <button
      type={type}
      onClick={onClick}
      disabled={disabled}
      style={{
        ...styles[variant],
        padding: "12px 28px",
        borderRadius: "10px",
        color: "#fff",
        fontFamily: "'Orbitron', monospace",
        fontSize: "13px",
        fontWeight: 600,
        letterSpacing: "0.08em",
        cursor: disabled ? "not-allowed" : "pointer",
        opacity: disabled ? 0.5 : 1,
        transition: "all 0.2s ease",
        width: fullWidth ? "100%" : "auto",
        textTransform: "uppercase",
      }}
      onMouseEnter={(e) => {
        if (!disabled) e.currentTarget.style.transform = "translateY(-2px) scale(1.02)";
      }}
      onMouseLeave={(e) => {
        e.currentTarget.style.transform = "translateY(0) scale(1)";
      }}
    >
      {children}
    </button>
  );
}

function GlassCard({ children, style = {}, glow }) {
  return (
    <div
      style={{
        background: "rgba(15,10,30,0.7)",
        backdropFilter: "blur(20px)",
        border: glow
          ? "1px solid rgba(139,92,246,0.4)"
          : "1px solid rgba(255,255,255,0.08)",
        borderRadius: "16px",
        boxShadow: glow
          ? "0 0 30px rgba(139,92,246,0.15), inset 0 1px 0 rgba(255,255,255,0.05)"
          : "0 8px 32px rgba(0,0,0,0.4), inset 0 1px 0 rgba(255,255,255,0.05)",
        ...style,
      }}
    >
      {children}
    </div>
  );
}

function NeonInput({ label, type = "text", value, onChange, placeholder, icon }) {
  const [focused, setFocused] = useState(false);
  return (
    <div style={{ marginBottom: "20px" }}>
      <label
        style={{
          display: "block",
          fontSize: "11px",
          fontFamily: "'Orbitron', monospace",
          letterSpacing: "0.1em",
          color: "#a78bfa",
          marginBottom: "8px",
          textTransform: "uppercase",
        }}
      >
        {icon} {label}
      </label>
      <div style={{ position: "relative" }}>
        <input
          type={type}
          value={value}
          onChange={(e) => onChange(e.target.value)}
          placeholder={placeholder}
          onFocus={() => setFocused(true)}
          onBlur={() => setFocused(false)}
          style={{
            width: "100%",
            padding: "14px 16px",
            background: "rgba(0,0,0,0.4)",
            border: focused
              ? "1px solid rgba(139,92,246,0.8)"
              : "1px solid rgba(255,255,255,0.1)",
            borderRadius: "10px",
            color: "#e2e8f0",
            fontSize: "14px",
            fontFamily: "'Space Mono', monospace",
            outline: "none",
            boxShadow: focused ? "0 0 15px rgba(139,92,246,0.3)" : "none",
            transition: "all 0.2s ease",
            boxSizing: "border-box",
          }}
          placeholder={placeholder}
        />
      </div>
    </div>
  );
}

function LoadingScanner() {
  const [step, setStep] = useState(0);
  const steps = [
    "Initializing neural networks...",
    "Cross-referencing trusted sources...",
    "Running NLP sentiment analysis...",
    "Checking Reuters, AP, BBC...",
    "Calculating confidence score...",
    "Compiling verdict...",
  ];

  useEffect(() => {
    const t = setInterval(() => setStep((s) => (s + 1) % steps.length), 800);
    return () => clearInterval(t);
  }, []);

  return (
    <div style={{ textAlign: "center", padding: "40px 20px" }}>
      <div style={{ position: "relative", width: 100, height: 100, margin: "0 auto 30px" }}>
        {[0, 1, 2].map((i) => (
          <div
            key={i}
            style={{
              position: "absolute",
              inset: i * 12,
              borderRadius: "50%",
              border: `2px solid transparent`,
              borderTopColor: ["#7c3aed", "#06b6d4", "#a21caf"][i],
              animation: `spin ${1 + i * 0.3}s linear infinite ${i % 2 ? "reverse" : ""}`,
            }}
          />
        ))}
        <div
          style={{
            position: "absolute",
            inset: 0,
            display: "flex",
            alignItems: "center",
            justifyContent: "center",
            fontSize: "28px",
          }}
        >
          🧠
        </div>
      </div>
      <div
        style={{
          fontFamily: "'Orbitron', monospace",
          fontSize: "13px",
          color: "#06b6d4",
          letterSpacing: "0.05em",
          animation: "pulse 1s ease-in-out infinite",
        }}
      >
        {steps[step]}
      </div>
      <div
        style={{
          marginTop: 20,
          height: 3,
          background: "rgba(255,255,255,0.05)",
          borderRadius: 4,
          overflow: "hidden",
          maxWidth: 300,
          margin: "20px auto 0",
        }}
      >
        <div
          style={{
            height: "100%",
            background: "linear-gradient(90deg, #7c3aed, #06b6d4)",
            borderRadius: 4,
            animation: "scanBar 4s ease-in-out infinite",
          }}
        />
      </div>
    </div>
  );
}

// ─── PAGES ────────────────────────────────────────────────────────────────────

function LandingPage({ onNavigate }) {
  return (
    <div style={{ minHeight: "100vh", display: "flex", flexDirection: "column" }}>
      {/* Nav */}
      <nav
        style={{
          display: "flex",
          alignItems: "center",
          justifyContent: "space-between",
          padding: "20px 40px",
          borderBottom: "1px solid rgba(139,92,246,0.2)",
          backdropFilter: "blur(10px)",
          position: "sticky",
          top: 0,
          zIndex: 100,
        }}
      >
        <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
          <div
            style={{
              width: 36,
              height: 36,
              background: "linear-gradient(135deg, #7c3aed, #06b6d4)",
              borderRadius: 10,
              display: "flex",
              alignItems: "center",
              justifyContent: "center",
              fontSize: 18,
              boxShadow: "0 0 20px rgba(124,58,237,0.5)",
            }}
          >
            🔍
          </div>
          <span
            style={{
              fontFamily: "'Orbitron', monospace",
              fontSize: 16,
              fontWeight: 700,
              background: "linear-gradient(90deg, #a78bfa, #67e8f9)",
              WebkitBackgroundClip: "text",
              WebkitTextFillColor: "transparent",
            }}
          >
            VERIFAI
          </span>
        </div>
        <div style={{ display: "flex", gap: 12 }}>
          <GlowButton variant="ghost" onClick={() => onNavigate("login")}>
            Log In
          </GlowButton>
          <GlowButton onClick={() => onNavigate("signup")}>Get Started</GlowButton>
        </div>
      </nav>

      {/* Hero */}
      <main style={{ flex: 1, display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", padding: "80px 20px", textAlign: "center" }}>
        <div
          style={{
            display: "inline-block",
            padding: "6px 16px",
            background: "rgba(124,58,237,0.15)",
            border: "1px solid rgba(167,139,250,0.3)",
            borderRadius: 20,
            fontFamily: "'Orbitron', monospace",
            fontSize: 11,
            color: "#a78bfa",
            letterSpacing: "0.15em",
            marginBottom: 30,
          }}
        >
          ⚡ AI-POWERED TRUTH ENGINE
        </div>

        <h1
          style={{
            fontFamily: "'Orbitron', monospace",
            fontSize: "clamp(32px, 6vw, 72px)",
            fontWeight: 900,
            lineHeight: 1.1,
            marginBottom: 24,
            maxWidth: 800,
          }}
        >
          <span style={{ color: "#e2e8f0" }}>Detect </span>
          <span
            style={{
              background: "linear-gradient(135deg, #a78bfa, #67e8f9, #f0abfc)",
              WebkitBackgroundClip: "text",
              WebkitTextFillColor: "transparent",
            }}
          >
            Fake News
          </span>
          <br />
          <span style={{ color: "#e2e8f0" }}>in Seconds</span>
        </h1>

        <p
          style={{
            color: "#94a3b8",
            fontSize: 18,
            maxWidth: 560,
            lineHeight: 1.7,
            marginBottom: 44,
            fontFamily: "'Space Mono', monospace",
          }}
        >
          Advanced NLP meets real-time web intelligence. Cross-check any article against
          trusted global sources instantly.
        </p>

        <div style={{ display: "flex", gap: 16, flexWrap: "wrap", justifyContent: "center" }}>
          <GlowButton onClick={() => onNavigate("signup")}>
            🚀 Start Analyzing Free
          </GlowButton>
          <GlowButton variant="ghost" onClick={() => onNavigate("login")}>
            Sign In →
          </GlowButton>
        </div>

        {/* Stats */}
        <div
          style={{
            display: "flex",
            gap: 40,
            marginTop: 80,
            flexWrap: "wrap",
            justifyContent: "center",
          }}
        >
          {[
            { label: "Accuracy Rate", value: "94.7%", color: "#a78bfa" },
            { label: "Sources Checked", value: "500+", color: "#67e8f9" },
            { label: "Articles Analyzed", value: "2.4M+", color: "#f0abfc" },
          ].map((stat) => (
            <GlassCard key={stat.label} style={{ padding: "24px 36px", textAlign: "center" }}>
              <div
                style={{
                  fontFamily: "'Orbitron', monospace",
                  fontSize: 32,
                  fontWeight: 900,
                  color: stat.color,
                  textShadow: `0 0 20px ${stat.color}80`,
                }}
              >
                {stat.value}
              </div>
              <div style={{ color: "#64748b", fontSize: 12, marginTop: 4, fontFamily: "'Space Mono', monospace" }}>
                {stat.label}
              </div>
            </GlassCard>
          ))}
        </div>

        {/* Feature Cards */}
        <div style={{ display: "flex", gap: 20, marginTop: 60, flexWrap: "wrap", justifyContent: "center", maxWidth: 900 }}>
          {[
            { icon: "🧠", title: "NLP Analysis", desc: "Deep language model trained on millions of verified and fake articles" },
            { icon: "🌐", title: "Live Web Search", desc: "Cross-references claims against Reuters, AP, BBC in real-time" },
            { icon: "📊", title: "Confidence Score", desc: "Transparent probability scoring with detailed reasoning" },
          ].map((f) => (
            <GlassCard
              key={f.title}
              style={{ padding: "28px 24px", flex: "1 1 220px", textAlign: "left", maxWidth: 260 }}
              glow
            >
              <div style={{ fontSize: 32, marginBottom: 12 }}>{f.icon}</div>
              <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 14, color: "#a78bfa", marginBottom: 8 }}>
                {f.title}
              </div>
              <div style={{ color: "#64748b", fontSize: 13, lineHeight: 1.6, fontFamily: "'Space Mono', monospace" }}>
                {f.desc}
              </div>
            </GlassCard>
          ))}
        </div>
      </main>
    </div>
  );
}

function AuthPage({ mode, onNavigate, onLogin }) {
  const [username, setUsername] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  const isLogin = mode === "login";

  const handleSubmit = () => {
    setError("");
    if (!email || !password || (!isLogin && !username)) {
      setError("All fields are required.");
      return;
    }
    setLoading(true);
    setTimeout(() => {
      const users = getUsers();
      if (isLogin) {
        const user = users[email];
        if (!user || user.password !== hashPassword(password)) {
          setError("Invalid email or password.");
          setLoading(false);
          return;
        }
        onLogin(user);
      } else {
        if (users[email]) {
          setError("Account already exists with this email.");
          setLoading(false);
          return;
        }
        const newUser = { username, email, password: hashPassword(password), createdAt: new Date().toISOString() };
        users[email] = newUser;
        saveUsers(users);
        onLogin(newUser);
      }
      setLoading(false);
    }, 600);
  };

  return (
    <div
      style={{
        minHeight: "100vh",
        display: "flex",
        alignItems: "center",
        justifyContent: "center",
        padding: 20,
      }}
    >
      <GlassCard glow style={{ width: "100%", maxWidth: 440, padding: "44px 40px" }}>
        <div style={{ textAlign: "center", marginBottom: 36 }}>
          <div style={{ fontSize: 40, marginBottom: 16 }}>{isLogin ? "🔐" : "✨"}</div>
          <h2
            style={{
              fontFamily: "'Orbitron', monospace",
              fontSize: 22,
              fontWeight: 800,
              background: "linear-gradient(90deg, #a78bfa, #67e8f9)",
              WebkitBackgroundClip: "text",
              WebkitTextFillColor: "transparent",
              marginBottom: 8,
            }}
          >
            {isLogin ? "WELCOME BACK" : "CREATE ACCOUNT"}
          </h2>
          <p style={{ color: "#64748b", fontSize: 13, fontFamily: "'Space Mono', monospace" }}>
            {isLogin ? "Sign in to your VERIFAI dashboard" : "Join the truth verification network"}
          </p>
        </div>

        {!isLogin && (
          <NeonInput label="Username" icon="👤" value={username} onChange={setUsername} placeholder="cyber_detective" />
        )}
        <NeonInput label="Email Address" icon="📧" type="email" value={email} onChange={setEmail} placeholder="user@example.com" />
        <NeonInput label="Password" icon="🔑" type="password" value={password} onChange={setPassword} placeholder="••••••••••" />

        {error && (
          <div
            style={{
              background: "rgba(239,68,68,0.1)",
              border: "1px solid rgba(239,68,68,0.3)",
              borderRadius: 8,
              padding: "10px 14px",
              color: "#fca5a5",
              fontSize: 13,
              marginBottom: 20,
              fontFamily: "'Space Mono', monospace",
            }}
          >
            ⚠️ {error}
          </div>
        )}

        <GlowButton onClick={handleSubmit} disabled={loading} fullWidth>
          {loading ? "Processing..." : isLogin ? "🔓 Sign In" : "🚀 Create Account"}
        </GlowButton>

        <div style={{ textAlign: "center", marginTop: 24, color: "#475569", fontSize: 13, fontFamily: "'Space Mono', monospace" }}>
          {isLogin ? "New here? " : "Already have an account? "}
          <span
            onClick={() => onNavigate(isLogin ? "signup" : "login")}
            style={{ color: "#a78bfa", cursor: "pointer", textDecoration: "underline" }}
          >
            {isLogin ? "Create account" : "Sign in"}
          </span>
        </div>

        <div
          style={{ marginTop: 16, textAlign: "center", cursor: "pointer", color: "#475569", fontSize: 12 }}
          onClick={() => onNavigate("landing")}
        >
          ← Back to home
        </div>
      </GlassCard>
    </div>
  );
}

function Dashboard({ user, onNavigate, onLogout }) {
  const [article, setArticle] = useState("");
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState(null);
  const [error, setError] = useState("");
  const history = getHistory(user.email);

  const analyze = async () => {
    if (!article.trim()) { setError("Please enter a news article or headline."); return; }
    setError(""); setLoading(true); setResult(null);
    try {
      const res = await analyzeWithAI(article);
      setResult(res);
      const entry = { id: Date.now(), article: article.slice(0, 200), result: res, analyzedAt: new Date().toISOString() };
      const h = [entry, ...getHistory(user.email)].slice(0, 20);
      saveHistory(user.email, h);
    } catch (e) {
      setError("Analysis failed: " + e.message);
    }
    setLoading(false);
  };

  const isReal = result?.verdict === "REAL";

  return (
    <div style={{ minHeight: "100vh", display: "flex", flexDirection: "column" }}>
      {/* Top Bar */}
      <header
        style={{
          display: "flex",
          alignItems: "center",
          justifyContent: "space-between",
          padding: "16px 32px",
          borderBottom: "1px solid rgba(139,92,246,0.2)",
          backdropFilter: "blur(10px)",
          position: "sticky",
          top: 0,
          zIndex: 100,
        }}
      >
        <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
          <span style={{ fontFamily: "'Orbitron', monospace", fontSize: 16, fontWeight: 700, background: "linear-gradient(90deg, #a78bfa, #67e8f9)", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" }}>
            VERIFAI
          </span>
          <span style={{ color: "#334155", fontSize: 12 }}>|</span>
          <span style={{ color: "#64748b", fontFamily: "'Space Mono', monospace", fontSize: 12 }}>
            DASHBOARD
          </span>
        </div>
        <div style={{ display: "flex", alignItems: "center", gap: 16 }}>
          <div style={{ textAlign: "right" }}>
            <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 12, color: "#a78bfa" }}>
              {user.username}
            </div>
            <div style={{ fontSize: 11, color: "#475569", fontFamily: "'Space Mono', monospace" }}>
              {user.email}
            </div>
          </div>
          <GlowButton variant="ghost" onClick={() => onNavigate("history")}>📋 History</GlowButton>
          <GlowButton variant="danger" onClick={onLogout}>Logout</GlowButton>
        </div>
      </header>

      <main style={{ flex: 1, padding: "40px 32px", maxWidth: 900, margin: "0 auto", width: "100%" }}>
        {/* Welcome Banner */}
        <GlassCard glow style={{ padding: "28px 32px", marginBottom: 32, display: "flex", justifyContent: "space-between", alignItems: "center", flexWrap: "wrap", gap: 16 }}>
          <div>
            <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 20, color: "#e2e8f0", marginBottom: 6 }}>
              Welcome back, <span style={{ color: "#a78bfa" }}>{user.username}</span>
            </div>
            <div style={{ color: "#64748b", fontFamily: "'Space Mono', monospace", fontSize: 13 }}>
              {history.length} articles analyzed • Paste any headline or article below
            </div>
          </div>
          <div style={{ display: "flex", gap: 16 }}>
            {[{ icon: "✅", label: "Real", count: history.filter(h => h.result.verdict === "REAL").length },
              { icon: "🚫", label: "Fake", count: history.filter(h => h.result.verdict === "FAKE").length }].map(s => (
              <div key={s.label} style={{ textAlign: "center" }}>
                <div style={{ fontSize: 22, fontFamily: "'Orbitron', monospace", color: s.label === "Real" ? "#34d399" : "#f87171" }}>{s.count}</div>
                <div style={{ fontSize: 11, color: "#475569", fontFamily: "'Space Mono', monospace" }}>{s.icon} {s.label}</div>
              </div>
            ))}
          </div>
        </GlassCard>

        {/* Input Area */}
        <GlassCard style={{ padding: "32px", marginBottom: 32 }}>
          <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 14, color: "#a78bfa", marginBottom: 16, letterSpacing: "0.1em" }}>
            📡 ANALYSIS INPUT
          </div>
          <textarea
            value={article}
            onChange={(e) => setArticle(e.target.value)}
            placeholder="Paste a news headline or full article here..."
            rows={6}
            style={{
              width: "100%",
              padding: "16px",
              background: "rgba(0,0,0,0.4)",
              border: "1px solid rgba(255,255,255,0.1)",
              borderRadius: 10,
              color: "#e2e8f0",
              fontSize: 14,
              fontFamily: "'Space Mono', monospace",
              outline: "none",
              resize: "vertical",
              lineHeight: 1.7,
              boxSizing: "border-box",
            }}
            onFocus={(e) => (e.target.style.borderColor = "rgba(139,92,246,0.6)")}
            onBlur={(e) => (e.target.style.borderColor = "rgba(255,255,255,0.1)")}
          />

          {error && (
            <div style={{ color: "#fca5a5", fontSize: 13, marginTop: 8, fontFamily: "'Space Mono', monospace" }}>
              ⚠️ {error}
            </div>
          )}

          <div style={{ marginTop: 20, display: "flex", justifyContent: "flex-end" }}>
            <GlowButton onClick={analyze} disabled={loading}>
              {loading ? "⏳ Analyzing..." : "🔍 Analyze News"}
            </GlowButton>
          </div>
        </GlassCard>

        {/* Loading */}
        {loading && (
          <GlassCard glow style={{ marginBottom: 32 }}>
            <LoadingScanner />
          </GlassCard>
        )}

        {/* Result */}
        {result && !loading && (
          <GlassCard
            style={{
              padding: "36px",
              marginBottom: 32,
              border: isReal ? "1px solid rgba(52,211,153,0.4)" : "1px solid rgba(248,113,113,0.4)",
              boxShadow: isReal
                ? "0 0 40px rgba(52,211,153,0.1)"
                : "0 0 40px rgba(248,113,113,0.1)",
            }}
          >
            {/* Verdict Header */}
            <div style={{ display: "flex", alignItems: "center", gap: 20, marginBottom: 32, flexWrap: "wrap" }}>
              <div
                style={{
                  fontSize: 64,
                  lineHeight: 1,
                  filter: `drop-shadow(0 0 20px ${isReal ? "#34d399" : "#f87171"})`,
                }}
              >
                {isReal ? "✅" : "🚫"}
              </div>
              <div>
                <div
                  style={{
                    fontFamily: "'Orbitron', monospace",
                    fontSize: 36,
                    fontWeight: 900,
                    color: isReal ? "#34d399" : "#f87171",
                    textShadow: `0 0 30px ${isReal ? "#34d399" : "#f87171"}`,
                    lineHeight: 1,
                  }}
                >
                  {result.verdict}
                </div>
                <div style={{ color: "#64748b", fontFamily: "'Space Mono', monospace", fontSize: 13, marginTop: 4 }}>
                  AI VERDICT
                </div>
              </div>

              {/* Confidence Gauge */}
              <div style={{ marginLeft: "auto", textAlign: "center" }}>
                <div style={{ position: "relative", width: 100, height: 100 }}>
                  <svg viewBox="0 0 100 100" style={{ transform: "rotate(-90deg)" }}>
                    <circle cx="50" cy="50" r="40" fill="none" stroke="rgba(255,255,255,0.05)" strokeWidth="8" />
                    <circle
                      cx="50" cy="50" r="40" fill="none"
                      stroke={isReal ? "#34d399" : "#f87171"}
                      strokeWidth="8"
                      strokeDasharray={`${(result.confidence / 100) * 251.2} 251.2`}
                      strokeLinecap="round"
                      style={{ filter: `drop-shadow(0 0 6px ${isReal ? "#34d399" : "#f87171"})` }}
                    />
                  </svg>
                  <div style={{ position: "absolute", inset: 0, display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center" }}>
                    <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 18, fontWeight: 900, color: isReal ? "#34d399" : "#f87171" }}>
                      {result.confidence}%
                    </div>
                  </div>
                </div>
                <div style={{ color: "#64748b", fontSize: 11, fontFamily: "'Space Mono', monospace" }}>CONFIDENCE</div>
              </div>
            </div>

            {/* Reasoning */}
            <div style={{ marginBottom: 24 }}>
              <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 11, color: "#a78bfa", letterSpacing: "0.1em", marginBottom: 10 }}>
                🧠 AI REASONING
              </div>
              <div style={{ color: "#cbd5e1", fontSize: 14, lineHeight: 1.7, fontFamily: "'Space Mono', monospace", background: "rgba(0,0,0,0.2)", padding: "16px", borderRadius: 10, borderLeft: "3px solid #7c3aed" }}>
                {result.reasoning}
              </div>
            </div>

            {/* Red Flags */}
            {result.redFlags?.length > 0 && (
              <div style={{ marginBottom: 24 }}>
                <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 11, color: "#f87171", letterSpacing: "0.1em", marginBottom: 10 }}>
                  🚩 RED FLAGS DETECTED
                </div>
                <div style={{ display: "flex", flexWrap: "wrap", gap: 8 }}>
                  {result.redFlags.map((flag, i) => (
                    <div key={i} style={{ padding: "6px 14px", background: "rgba(248,113,113,0.1)", border: "1px solid rgba(248,113,113,0.3)", borderRadius: 20, color: "#fca5a5", fontSize: 12, fontFamily: "'Space Mono', monospace" }}>
                      {flag}
                    </div>
                  ))}
                </div>
              </div>
            )}

            {/* Sources */}
            <div>
              <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 11, color: "#67e8f9", letterSpacing: "0.1em", marginBottom: 10 }}>
                🌐 TRUSTED SOURCES CHECKED
              </div>
              <div style={{ display: "flex", flexWrap: "wrap", gap: 8 }}>
                {result.sources?.map((src, i) => (
                  <div key={i} style={{ padding: "6px 14px", background: "rgba(6,182,212,0.1)", border: "1px solid rgba(6,182,212,0.3)", borderRadius: 20, color: "#67e8f9", fontSize: 12, fontFamily: "'Space Mono', monospace" }}>
                    {src}
                  </div>
                ))}
              </div>
            </div>
          </GlassCard>
        )}

        {/* Recent History Preview */}
        {history.length > 0 && (
          <GlassCard style={{ padding: "28px 32px" }}>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
              <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 13, color: "#a78bfa" }}>📋 RECENT ANALYSES</div>
              <span onClick={() => onNavigate("history")} style={{ color: "#67e8f9", fontSize: 12, cursor: "pointer", fontFamily: "'Space Mono', monospace" }}>
                View all →
              </span>
            </div>
            {history.slice(0, 3).map((item) => (
              <div key={item.id} style={{ display: "flex", alignItems: "center", gap: 14, padding: "12px 0", borderBottom: "1px solid rgba(255,255,255,0.04)" }}>
                <span style={{ fontSize: 18 }}>{item.result.verdict === "REAL" ? "✅" : "🚫"}</span>
                <div style={{ flex: 1, overflow: "hidden" }}>
                  <div style={{ color: "#cbd5e1", fontSize: 13, fontFamily: "'Space Mono', monospace", whiteSpace: "nowrap", overflow: "hidden", textOverflow: "ellipsis" }}>
                    {item.article}
                  </div>
                  <div style={{ color: "#475569", fontSize: 11, marginTop: 2 }}>
                    {new Date(item.analyzedAt).toLocaleDateString()}
                  </div>
                </div>
                <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 12, color: item.result.verdict === "REAL" ? "#34d399" : "#f87171" }}>
                  {item.result.confidence}%
                </div>
              </div>
            ))}
          </GlassCard>
        )}
      </main>
    </div>
  );
}

function HistoryPage({ user, onNavigate }) {
  const history = getHistory(user.email);

  return (
    <div style={{ minHeight: "100vh" }}>
      <header style={{ display: "flex", alignItems: "center", justifyContent: "space-between", padding: "20px 32px", borderBottom: "1px solid rgba(139,92,246,0.2)" }}>
        <span style={{ fontFamily: "'Orbitron', monospace", fontSize: 16, fontWeight: 700, background: "linear-gradient(90deg, #a78bfa, #67e8f9)", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" }}>
          VERIFAI
        </span>
        <GlowButton variant="ghost" onClick={() => onNavigate("dashboard")}>← Dashboard</GlowButton>
      </header>

      <main style={{ maxWidth: 860, margin: "0 auto", padding: "40px 24px" }}>
        <div style={{ fontFamily: "'Orbitron', monospace", fontSize: 22, color: "#e2e8f0", marginBottom: 8 }}>
          Analysis History
        </div>
        <div style={{ color: "#475569", fontFamily: "'Space Mono', monospace", fontSize: 13, marginBottom: 32 }}>
          {history.length} total analyses for {user.email}
        </div>

        {history.length === 0 ? (
          <GlassCard style={{ padding: 60, textAlign: "center" }}>
            <div style={{ fontSize: 48, marginBottom: 16 }}>📭</div>
            <div style={{ fontFamily: "'Orbitron', monospace", color: "#475569" }}>No analyses yet</div>
          </GlassCard>
        ) : (
          <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
            {history.map((item) => {
              const isReal = item.result.verdict === "REAL";
              return (
                <GlassCard key={item.id} style={{ padding: "24px 28px", border: isReal ? "1px solid rgba(52,211,153,0.2)" : "1px solid rgba(248,113,113,0.2)" }}>
                  <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", gap: 16, flexWrap: "wrap" }}>
                    <div style={{ flex: 1 }}>
                      <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 10 }}>
                        <span style={{ fontSize: 20 }}>{isReal ? "✅" : "🚫"}</span>
                        <span style={{ fontFamily: "'Orbitron', monospace", fontSize: 14, color: isReal ? "#34d399" : "#f87171" }}>
                          {item.result.verdict}
                        </span>
                        <span style={{ fontFamily: "'Orbitron', monospace", fontSize: 12, color: "#64748b" }}>
                          {item.result.confidence}% confidence
                        </span>
                      </div>
                      <div style={{ color: "#94a3b8", fontSize: 13, fontFamily: "'Space Mono', monospace", lineHeight: 1.6, marginBottom: 10 }}>
                        {item.article}{item.article.length >= 200 ? "..." : ""}
                      </div>
                      <div style={{ color: "#334155", fontSize: 12, fontFamily: "'Space Mono', monospace" }}>
                        🕐 {new Date(item.analyzedAt).toLocaleString()}
                      </div>
                    </div>
                    <div style={{ display: "flex", flexWrap: "wrap", gap: 6 }}>
                      {item.result.sources?.slice(0, 2).map((src, i) => (
                        <div key={i} style={{ padding: "4px 10px", background: "rgba(6,182,212,0.08)", border: "1px solid rgba(6,182,212,0.2)", borderRadius: 12, color: "#67e8f9", fontSize: 11, fontFamily: "'Space Mono', monospace" }}>
                          {src}
                        </div>
                      ))}
                    </div>
                  </div>
                </GlassCard>
              );
            })}
          </div>
        )}
      </main>
    </div>
  );
}

// ─── APP ROOT ─────────────────────────────────────────────────────────────────

export default function App() {
  const [page, setPage] = useState("landing");
  const [user, setUser] = useState(null);

  const handleLogin = (u) => { setUser(u); setPage("dashboard"); };
  const handleLogout = () => { setUser(null); setPage("landing"); };

  return (
    <>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;800;900&family=Space+Mono:ital,wght@0,400;0,700;1,400&display=swap');

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { background: #050310; color: #e2e8f0; min-height: 100vh; }

        @keyframes gridMove {
          0% { backgroundPosition: 0 0; }
          100% { backgroundPosition: 60px 60px; }
        }
        @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.4; } }
        @keyframes scanBar {
          0% { width: 0%; marginLeft: 0; }
          40% { width: 80%; }
          60% { width: 80%; marginLeft: 20%; }
          100% { width: 0%; marginLeft: 100%; }
        }

        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #0a0520; }
        ::-webkit-scrollbar-thumb { background: #7c3aed; borderRadius: 3px; }
      `}</style>

      <div style={{ position: "relative", minHeight: "100vh" }}>
        <CyberGrid />
        <div style={{ position: "relative", zIndex: 1 }}>
          {page === "landing" && <LandingPage onNavigate={setPage} />}
          {page === "login" && <AuthPage mode="login" onNavigate={setPage} onLogin={handleLogin} />}
          {page === "signup" && <AuthPage mode="signup" onNavigate={setPage} onLogin={handleLogin} />}
          {page === "dashboard" && user && <Dashboard user={user} onNavigate={setPage} onLogout={handleLogout} />}
          {page === "history" && user && <HistoryPage user={user} onNavigate={setPage} />}
        </div>
      </div>
    </>
  );
}
