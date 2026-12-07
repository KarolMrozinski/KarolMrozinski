<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Karol Mrozinski | High-Assurance Systems & Security Portfolio</title>
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Fonts: Fira Code & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  
  <!-- Three.js CDN -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  
  <!-- GSAP & ScrollTrigger -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/ScrollTrigger.min.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['Fira Code', 'monospace'],
          },
          colors: {
            cyber: {
              black: '#030712',
              card: '#0a0f1d',
              border: '#1e293b',
              cyan: '#38bdf8',
              blue: '#2563eb',
              gold: '#cea75d',
              emerald: '#10b981',
              purple: '#8a2be2',
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #030712;
      color: #f8fafc;
      overflow-x: hidden;
    }
    
    #webgl-container {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      z-index: 0;
      pointer-events: none;
    }

    .glass-panel {
      background: rgba(10, 15, 29, 0.75);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(255, 255, 255, 0.08);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
    }

    .glass-card-hover {
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .glass-card-hover:hover {
      border-color: rgba(56, 189, 248, 0.4);
      transform: translateY(-2px);
      box-shadow: 0 10px 30px -10px rgba(56, 189, 248, 0.2);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #030712;
    }
    ::-webkit-scrollbar-thumb {
      background: #1e293b;
      border-radius: 3px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #38bdf8;
    }

    .scanline {
      background: linear-gradient(
        to bottom,
        rgba(255,255,255,0),
        rgba(255,255,255,0) 50%,
        rgba(0, 0, 0, 0.3) 50%,
        rgba(0, 0, 0, 0.3)
      );
      background-size: 100% 4px;
    }

    @keyframes pulseGlow {
      0%, 100% { opacity: 0.4; }
      50% { opacity: 0.8; }
    }
    .glow-pulse {
      animation: pulseGlow 3s infinite ease-in-out;
    }
  </style>
</head>
<body class="relative min-h-screen font-sans selection:bg-cyan-500/30 selection:text-cyan-300">

  <!-- WebGL 3D Canvas Container -->
  <div id="webgl-container"></div>

  <!-- HUD Overlay Controls (Top Right Camera Control) -->
  <div class="fixed top-6 right-6 z-50 hidden md:flex items-center gap-2 glass-panel p-2 rounded-xl text-xs font-mono border-white/10">
    <span class="text-slate-400 px-2">3D CORE FOCUS:</span>
    <button id="cam-reset" class="px-2.5 py-1.5 rounded-lg bg-white/5 hover:bg-cyan-500/20 text-cyan-400 border border-white/10 transition">ORIGIN</button>
    <button id="cam-wire" class="px-2.5 py-1.5 rounded-lg bg-white/5 hover:bg-cyan-500/20 text-slate-300 border border-white/10 transition">WIREFRAME</button>
    <button id="cam-particle" class="px-2.5 py-1.5 rounded-lg bg-white/5 hover:bg-cyan-500/20 text-slate-300 border border-white/10 transition">GRID BURST</button>
  </div>

  <!-- MAIN SCROLLABLE CONTENT -->
  <main class="relative z-10 w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

    <!-- HERO SECTION -->
    <section id="hero" class="min-h-screen flex flex-col justify-center items-center text-center pt-12 pb-20">
      
      <!-- Top Status Pill -->
      <div class="inline-flex items-center gap-3 px-4 py-2 rounded-full glass-panel border-cyan-500/30 text-xs font-mono text-cyan-400 mb-8 glow-pulse">
        <span class="relative flex h-2.5 w-2.5">
          <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
          <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500"></span>
        </span>
        <span>SYSTEM STATUS: ONLINE</span>
        <span class="text-slate-600">|</span>
        <span class="text-slate-400"><i class="fa-solid fa-location-dot text-cyan-400 mr-1"></i> WARSAW, POLAND</span>
      </div>

      <!-- Main Name Heading -->
      <h1 class="text-5xl sm:text-7xl lg:text-8xl font-black tracking-tight text-white mb-4 uppercase">
        KAROL <span class="bg-clip-text text-transparent bg-gradient-to-r from-cyan-400 via-blue-500 to-indigo-500">MROZINSKI</span>
      </h1>

      <!-- Tech Domain Badges -->
      <div class="flex flex-wrap justify-center gap-2 sm:gap-4 my-4 font-mono text-xs sm:text-sm text-slate-300 tracking-wider">
        <span class="px-3 py-1 rounded-md bg-slate-900/80 border border-slate-800 text-cyan-400 font-semibold">SYSTEMS ENGINEERING</span>
        <span class="text-slate-600 self-center hidden sm:inline">•</span>
        <span class="px-3 py-1 rounded-md bg-slate-900/80 border border-slate-800 text-blue-400 font-semibold">OFFENSIVE SECURITY</span>
        <span class="text-slate-600 self-center hidden sm:inline">•</span>
        <span class="px-3 py-1 rounded-md bg-slate-900/80 border border-slate-800 text-amber-400 font-semibold">HARDWARE / FPGA</span>
        <span class="text-slate-600 self-center hidden sm:inline">•</span>
        <span class="px-3 py-1 rounded-md bg-slate-900/80 border border-slate-800 text-emerald-400 font-semibold">FORMAL VERIFICATION</span>
      </div>

      <!-- Dynamic Typing Text Banner -->
      <div class="w-full max-w-2xl mt-6 p-4 rounded-xl glass-panel border-cyan-500/20 font-mono text-sm sm:text-base text-cyan-300 min-h-[60px] flex items-center justify-center shadow-lg">
        <span id="typing-text"></span><span class="animate-pulse text-cyan-400 font-bold ml-1">_</span>
      </div>

      <!-- Scroll Indicator CTA -->
      <div class="mt-20 flex flex-col items-center gap-2 text-slate-500 font-mono text-xs tracking-widest uppercase">
        <span>INSPECT KERNEL &amp; TELEMETRY</span>
        <div class="w-5 h-9 rounded-full border-2 border-slate-700 flex justify-center p-1">
          <div class="w-1 h-2 bg-cyan-400 rounded-full animate-bounce"></div>
        </div>
      </div>
    </section>

    <!-- EXECUTIVE SUMMARY SECTION -->
    <section id="summary" class="min-h-screen flex flex-col justify-center py-20">
      <div class="flex items-center gap-3 mb-8">
        <div class="h-8 w-1 bg-cyan-400 rounded-full"></div>
        <h2 class="text-3xl sm:text-4xl font-bold font-mono text-white tracking-tight">🌌 EXECUTIVE_SUMMARY</h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
        
        <!-- Left Column: Bio Card + Indicator Badges -->
        <div class="lg:col-span-7 space-y-6">
          <div class="glass-panel p-6 sm:p-8 rounded-2xl border-l-4 border-l-cyan-400">
            <h3 class="text-xs font-mono text-cyan-400 uppercase tracking-widest mb-2">// ARCHITECT_PROFILE</h3>
            <p class="font-mono text-sm sm:text-base text-slate-300 leading-relaxed">
              Software Engineer & Security Analyst focused on <b class="text-white">low-level systems engineering</b>, <b class="text-white">hardware description</b>, <b class="text-white">offensive security</b>, <b class="text-white">CTI telemetry</b>, and <b class="text-white">defensive AI architectures</b>.
            </p>
          </div>

          <!-- Feature Metric Grid -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 font-mono text-xs">
            
            <div class="glass-panel glass-card-hover p-4 rounded-xl border-l-4 border-l-cyan-400">
              <div class="flex justify-between items-center mb-1">
                <span class="text-cyan-400 font-bold"><i class="fa-solid fa-shield-halved mr-2"></i>CORE DOMAINS</span>
              </div>
              <p class="text-slate-400">Purple Team • CTI • eBPF</p>
            </div>

            <div class="glass-panel glass-card-hover p-4 rounded-xl border-l-4 border-l-amber-500">
              <div class="flex justify-between items-center mb-1">
                <span class="text-amber-400 font-bold"><i class="fa-solid fa-bolt mr-2"></i>PHILOSOPHY</span>
              </div>
              <p class="text-slate-400">High Assurance • Zero Trust</p>
            </div>

            <div class="glass-panel glass-card-hover p-4 rounded-xl border-l-4 border-l-emerald-500">
              <div class="flex justify-between items-center mb-1">
                <span class="text-emerald-400 font-bold"><i class="fa-solid fa-graduation-cap mr-2"></i>ACADEMIC TRACK</span>
              </div>
              <p class="text-slate-400">Software Eng &amp; Internal Sec</p>
            </div>

            <div class="glass-panel glass-card-hover p-4 rounded-xl border-l-4 border-l-blue-600">
              <div class="flex justify-between items-center mb-1">
                <span class="text-blue-400 font-bold"><i class="fa-solid fa-trophy mr-2"></i>DISTINCTIONS</span>
              </div>
              <p class="text-slate-400">NASA • NASK • CISPA</p>
            </div>

          </div>
        </div>

        <!-- Right Column: Interactive Engineering Focus Visual Widget -->
        <div class="lg:col-span-5 flex items-center justify-center">
          <div class="w-full glass-panel p-6 rounded-2xl relative overflow-hidden border border-white/10">
            <div class="flex items-center justify-between mb-4 border-b border-slate-800 pb-3">
              <span class="font-mono text-xs text-slate-400"><i class="fa-solid fa-chart-pie text-cyan-400 mr-2"></i>ENGINEERING_SPECTRUM</span>
              <span class="font-mono text-[10px] text-emerald-400 bg-emerald-950/60 px-2 py-0.5 rounded border border-emerald-800">TELEMETRY_ACTIVE</span>
            </div>
            
            <div class="space-y-4 font-mono text-xs">
              <div>
                <div class="flex justify-between text-slate-300 mb-1">
                  <span>Low-Level Systems &amp; eBPF</span>
                  <span class="text-cyan-400">95%</span>
                </div>
                <div class="w-full h-2 bg-slate-900 rounded-full overflow-hidden">
                  <div class="h-full bg-cyan-400 rounded-full w-[95%]"></div>
                </div>
              </div>

              <div>
                <div class="flex justify-between text-slate-300 mb-1">
                  <span>Hardware &amp; FPGA (VHDL/APL)</span>
                  <span class="text-amber-400">88%</span>
                </div>
                <div class="w-full h-2 bg-slate-900 rounded-full overflow-hidden">
                  <div class="h-full bg-amber-400 rounded-full w-[88%]"></div>
                </div>
              </div>

              <div>
                <div class="flex justify-between text-slate-300 mb-1">
                  <span>Offensive Sec &amp; ZK-Proofs</span>
                  <span class="text-blue-500">92%</span>
                </div>
                <div class="w-full h-2 bg-slate-900 rounded-full overflow-hidden">
                  <div class="h-full bg-blue-500 rounded-full w-[92%]"></div>
                </div>
              </div>

              <div>
                <div class="flex justify-between text-slate-300 mb-1">
                  <span>Defensive AI &amp; Graph Telemetry</span>
                  <span class="text-emerald-400">85%</span>
                </div>
                <div class="w-full h-2 bg-slate-900 rounded-full overflow-hidden">
                  <div class="h-full bg-emerald-400 rounded-full w-[85%]"></div>
                </div>
              </div>
            </div>

            <div class="mt-6 pt-4 border-t border-slate-800 text-[11px] font-mono text-slate-500 flex justify-between">
              <span>PROVENANCE: HIGH-ASSURANCE</span>
              <span>VERIFIED SPARK/ADA</span>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- FEATURED SYSTEM: SANCTUM SUITE -->
    <section id="sanctum" class="min-h-screen flex flex-col justify-center py-20">
      <div class="flex items-center gap-3 mb-8">
        <div class="h-8 w-1 bg-amber-400 rounded-full"></div>
        <h2 class="text-3xl sm:text-4xl font-bold font-mono text-white tracking-tight">🛡️ FEATURED_SYSTEM: SANCTUM_SUITE</h2>
        <span class="ml-auto text-xs font-mono px-3 py-1 rounded-full bg-amber-500/10 text-amber-400 border border-amber-500/30">Closed-Source</span>
      </div>

      <!-- Field Notes Card -->
      <div class="glass-panel p-6 sm:p-8 rounded-2xl mb-8 border border-amber-500/20">
        <h3 class="text-xs font-mono text-amber-400 uppercase tracking-widest mb-2"><i class="fa-solid fa-quote-left mr-2"></i>Field Notes from the Architect</h3>
        <blockquote class="font-mono text-xs sm:text-sm text-slate-300 italic leading-relaxed">
          "SANCTUM SUITE is my custom-built, high-assurance CTI workspace. I built it to solve a specific problem: ingesting raw threat data from disparate SIEMs and network sensors, verifying its cryptographic provenance on the fly, and running real-time graph telemetry without trusting third-party cloud infrastructure."
        </blockquote>
      </div>

      <!-- Simulated Live Terminal Window -->
      <div class="glass-panel rounded-2xl overflow-hidden border border-slate-700 shadow-2xl">
        <!-- Terminal Header -->
        <div class="bg-slate-900/90 px-4 py-3 flex items-center justify-between border-b border-slate-800">
          <div class="flex items-center gap-2">
            <span class="w-3 h-3 rounded-full bg-red-500 inline-block"></span>
            <span class="w-3 h-3 rounded-full bg-amber-500 inline-block"></span>
            <span class="w-3 h-3 rounded-full bg-emerald-500 inline-block"></span>
            <span class="ml-2 font-mono text-xs text-slate-400">sanctum-kernel-cti-v4.12-x86_64</span>
          </div>
          <span class="font-mono text-[10px] text-cyan-400 animate-pulse">● LIVE TELEMETRY</span>
        </div>

        <!-- Terminal Output Area -->
        <div id="terminal-body" class="p-6 font-mono text-xs space-y-2 max-h-72 overflow-y-auto bg-black/80 text-slate-300 scanline">
          <p class="text-slate-500">[SYSTEM] Initializing SANCTUM telemetry loop...</p>
        </div>
      </div>
    </section>

    <!-- CORE TECHNICAL STACK & ECOSYSTEM -->
    <section id="stack" class="min-h-screen flex flex-col justify-center py-20">
      <div class="flex items-center gap-3 mb-10">
        <div class="h-8 w-1 bg-blue-500 rounded-full"></div>
        <h2 class="text-3xl sm:text-4xl font-bold font-mono text-white tracking-tight">🛠️ TECHNICAL_STACK &amp; ECOSYSTEM</h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        
        <!-- Category 1: Low-Level Languages -->
        <div class="glass-panel glass-card-hover p-6 rounded-2xl border border-white/10">
          <div class="flex items-center gap-3 mb-4">
            <div class="p-2.5 rounded-xl bg-amber-500/10 text-amber-400 border border-amber-500/20">
              <i class="fa-solid fa-code text-lg"></i>
            </div>
            <h3 class="font-mono font-bold text-sm text-white">Low-Level &amp; High-Assurance</h3>
          </div>
          <p class="text-xs text-slate-400 mb-4 font-mono">Systems, FPGA description, and zero-compromise memory-safe runtime targets.</p>
          <div class="flex flex-wrap gap-2">
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-amber-300">Rust</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-blue-300">C++23</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-slate-300">C</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-purple-300">VHDL</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-slate-300">APL</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-cyan-300">Ada / SPARK</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-emerald-300">Assembly (x86/ARM)</span>
          </div>
        </div>

        <!-- Category 2: Security Systems -->
        <div class="glass-panel glass-card-hover p-6 rounded-2xl border border-white/10">
          <div class="flex items-center gap-3 mb-4">
            <div class="p-2.5 rounded-xl bg-cyan-500/10 text-cyan-400 border border-cyan-500/20">
              <i class="fa-solid fa-shield-virus text-lg"></i>
            </div>
            <h3 class="font-mono font-bold text-sm text-white">Kernel &amp; Cryptography</h3>
          </div>
          <p class="text-xs text-slate-400 mb-4 font-mono">Kernel tracing, zero-knowledge proofs, and threat modeling frameworks.</p>
          <div class="flex flex-wrap gap-2">
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-cyan-300">Linux Kernel</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-blue-400">eBPF</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-purple-400">ZK-Proofs (Circom)</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-cyan-300">Wireshark</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-red-400">MITRE ATT&amp;CK</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-indigo-300">OSINT</span>
          </div>
        </div>

        <!-- Category 3: High-Performance Data Engines -->
        <div class="glass-panel glass-card-hover p-6 rounded-2xl border border-white/10">
          <div class="flex items-center gap-3 mb-4">
            <div class="p-2.5 rounded-xl bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">
              <i class="fa-solid fa-database text-lg"></i>
            </div>
            <h3 class="font-mono font-bold text-sm text-white">Engines &amp; Infra</h3>
          </div>
          <p class="text-xs text-slate-400 mb-4 font-mono">Embedded OLAP, Graph DBs, vector search, and build toolchains.</p>
          <div class="flex flex-wrap gap-2">
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-amber-300">DuckDB</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-cyan-300">LanceDB</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-red-400">KùzuDB</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-emerald-400">Bazel</span>
            <span class="px-2.5 py-1 rounded bg-slate-900 border border-slate-700 font-mono text-xs text-blue-400">Docker</span>
          </div>
        </div>

      </div>
    </section>

    <!-- HONORS, AWARDS & HACKATHONS -->
    <section id="awards" class="min-h-screen flex flex-col justify-center py-20">
      <div class="flex items-center gap-3 mb-10">
        <div class="h-8 w-1 bg-purple-500 rounded-full"></div>
        <h2 class="text-3xl sm:text-4xl font-bold font-mono text-white tracking-tight">🏆 HONORS_AWARDS_&amp;_HACKATHONS</h2>
      </div>

      <div class="glass-panel rounded-2xl overflow-hidden border border-white/10">
        <div class="overflow-x-auto">
          <table class="w-full text-left font-mono text-xs sm:text-sm">
            <thead class="bg-slate-900/90 text-cyan-400 uppercase border-b border-slate-800 text-[11px]">
              <tr>
                <th class="p-4 sm:p-5">Event / Institution</th>
                <th class="p-4 sm:p-5">Role &amp; Distinction</th>
                <th class="p-4 sm:p-5">Domain Focus</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-800/60">
              <tr class="hover:bg-slate-900/40 transition">
                <td class="p-4 sm:p-5 font-bold text-white flex items-center gap-2">
                  <i class="fa-solid fa-satellite text-cyan-400"></i> NASA Space Apps Challenge
                </td>
                <td class="p-4 sm:p-5 text-amber-400 font-semibold">Laureate / AeroSec Dev</td>
                <td class="p-4 sm:p-5 text-slate-300">SAR Satellite Telemetry &amp; Spatial Intelligence Platform</td>
              </tr>
              <tr class="hover:bg-slate-900/40 transition">
                <td class="p-4 sm:p-5 font-bold text-white flex items-center gap-2">
                  <i class="fa-solid fa-user-shield text-blue-400"></i> CISPA European Champs
                </td>
                <td class="p-4 sm:p-5 text-cyan-400 font-semibold">Champs Finalist / AI Dev</td>
                <td class="p-4 sm:p-5 text-slate-300">Adversarial Machine Learning &amp; Cyber Defense</td>
              </tr>
              <tr class="hover:bg-slate-900/40 transition">
                <td class="p-4 sm:p-5 font-bold text-white flex items-center gap-2">
                  <i class="fa-solid fa-radar text-emerald-400"></i> NASK DISINFOHACK
                </td>
                <td class="p-4 sm:p-5 text-emerald-400 font-semibold">Finalist / Tech Dev</td>
                <td class="p-4 sm:p-5 text-slate-300">Information Operations &amp; Disinformation Mapping</td>
              </tr>
              <tr class="hover:bg-slate-900/40 transition">
                <td class="p-4 sm:p-5 font-bold text-white flex items-center gap-2">
                  <i class="fa-solid fa-chart-line text-purple-400"></i> Consult IT Competition
                </td>
                <td class="p-4 sm:p-5 text-purple-400 font-semibold">Laureate / ML Developer</td>
                <td class="p-4 sm:p-5 text-slate-300">Sales Forecasting &amp; ML Inventory Optimization</td>
              </tr>
              <tr class="hover:bg-slate-900/40 transition">
                <td class="p-4 sm:p-5 font-bold text-white flex items-center gap-2">
                  <i class="fa-solid fa-leaf text-emerald-500"></i> INNOWO Circular Shift
                </td>
                <td class="p-4 sm:p-5 text-slate-400 font-semibold">Finalist</td>
                <td class="p-4 sm:p-5 text-slate-300">Sustainable Business Model Transformation</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- PUBLICATIONS & RESEARCH -->
    <section id="publications" class="min-h-screen flex flex-col justify-center py-20">
      <div class="flex items-center gap-3 mb-10">
        <div class="h-8 w-1 bg-emerald-400 rounded-full"></div>
        <h2 class="text-3xl sm:text-4xl font-bold font-mono text-white tracking-tight">📝 PUBLICATIONS_&amp;_RESEARCH</h2>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
        
        <!-- Paper 1 -->
        <div class="glass-panel glass-card-hover p-6 sm:p-8 rounded-2xl border-l-4 border-l-cyan-400">
          <span class="text-xs font-mono text-cyan-400 uppercase tracking-widest block mb-2">📡 RESEARCH ARTICLE</span>
          <h3 class="text-lg font-bold text-white mb-3">
            „Wojna algorytmów 2026: Jak wygląda automatyzacja ofensywnych kampanii InfoOps w polskiej cyberprzestrzeni?”
          </h3>
          <p class="text-xs sm:text-sm text-slate-400 font-mono leading-relaxed">
            Research article analyzing algorithmic InfoOps automation, automated botnet campaigns, and defense strategies in the domestic digital sphere.
          </p>
        </div>

        <!-- Paper 2 -->
        <div class="glass-panel glass-card-hover p-6 sm:p-8 rounded-2xl border-l-4 border-l-blue-500">
          <span class="text-xs font-mono text-blue-400 uppercase tracking-widest block mb-2">🛰️ ANALYTICAL PUBLICATION</span>
          <h3 class="text-lg font-bold text-white mb-3">
            „Kiedy algorytm przejmuje stery: Dlaczego bezpieczeństwo systemów AI i dronów w erze InfoOps wymaga zmiany paradygmatu?”
          </h3>
          <p class="text-xs sm:text-sm text-slate-400 font-mono leading-relaxed">
            In-depth analytical publication covering AI flight control integrity, autonomous drone swarm security, and paradigm shifts in InfoOps defense.
          </p>
        </div>

      </div>
    </section>

    <!-- FOOTER & CONTACT -->
    <footer class="py-20 border-t border-slate-800 text-center font-mono">
      <div class="max-w-xl mx-auto glass-panel p-8 rounded-2xl border border-white/10 mb-10">
        <h2 class="text-2xl font-bold text-white mb-3">INITIATE DISPATCH</h2>
        <p class="text-xs text-slate-400 mb-6">Connect for high-assurance security engineering, low-level architecture, or system audits.</p>
        <div class="flex justify-center gap-4">
          <a href="https://github.com/KarolMrozinski" target="_blank" class="px-5 py-2.5 rounded-xl bg-white/5 hover:bg-white/10 text-cyan-400 border border-white/10 text-xs font-bold transition">
            <i class="fa-brands fa-github mr-2"></i>GITHUB PROFILE
          </a>
          <a href="mailto:contact@karolmrozinski.dev" class="px-5 py-2.5 rounded-xl bg-cyan-500 hover:bg-cyan-600 text-slate-950 text-xs font-bold transition">
            <i class="fa-solid fa-paper-plane mr-2"></i>SEND EMAIL
          </a>
        </div>
      </div>
      <p class="text-xs text-slate-600">KAROL MROZINSKI © 2026 • HIGH-ASSURANCE SYSTEMS ENGINEERING</p>
    </footer>

  </main>

  <!-- THREE.JS & INTERACTIVE LOGIC SCRIPT -->
  <script>
    // --- 1. DYNAMIC TYPING SVG SIMULATOR ---
    const typingLines = [
      "Software Engineer & Security Analyst",
      "Creator of SANCTUM SUITE - High-Assurance Security Platform",
      "Specializing in Rust, C++, VHDL, APL, Ada/SPARK & eBPF",
      "NASA Space Apps & CISPA Champs Finalist"
    ];
    let lineIdx = 0, charIdx = 0, isDeleting = false;
    const typingElem = document.getElementById('typing-text');

    function typeLoop() {
      const currentLine = typingLines[lineIdx];
      if (isDeleting) {
        typingElem.textContent = currentLine.substring(0, charIdx - 1);
        charIdx--;
      } else {
        typingElem.textContent = currentLine.substring(0, charIdx + 1);
        charIdx++;
      }

      let speed = isDeleting ? 30 : 60;
      if (!isDeleting && charIdx === currentLine.length) {
        speed = 2000;
        isDeleting = true;
      } else if (isDeleting && charIdx === 0) {
        isDeleting = false;
        lineIdx = (lineIdx + 1) % typingLines.length;
        speed = 500;
      }
      setTimeout(typeLoop, speed);
    }
    typeLoop();

    // --- 2. TERMINAL LOG SIMULATION ---
    const logs = [
      "[INIT] Booting SANCTUM CTI Kernel...",
      "[AUTH] Verifying ZK-Proofs & Attribute-Based Policies (ABE)... PASSED",
      "[CRYPTO] Hybrid Engine Active: Ed25519 + RSA-4096 Timestamping Enabled",
      "[GRAPH] Real-Time Bayesian Threat Inference Loop: ONLINE",
      "[KERNEL] Attached eBPF Probes to trace sys_enter_execve",
      "[DISPATCH] Ingesting threat vectors from isolated sensor network...",
      "[TELEMETRY] 0.00% Zero-Trust policy violations recorded"
    ];
    let logIdx = 0;
    const termBody = document.getElementById('terminal-body');

    setInterval(() => {
      if (logIdx < logs.length) {
        const p = document.createElement('p');
        p.className = 'text-cyan-400 font-mono text-xs';
        p.textContent = `> ${logs[logIdx]}`;
        termBody.appendChild(p);
        termBody.scrollTop = termBody.scrollHeight;
        logIdx++;
      } else {
        logIdx = 0;
      }
    }, 2200);

    // --- 3. THREE.JS 3D SCENE SETUP ---
    const container = document.getElementById('webgl-container');
    const scene = new THREE.Scene();
    scene.fog = new THREE.FogExp2(0x030712, 0.04);

    const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.z = 6;

    const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    container.appendChild(renderer.domElement);

    // Geometry 1: Outer Polyhedron Core
    const coreGeo = new THREE.IcosahedronGeometry(2, 2);
    const coreMat = new THREE.MeshPhysicalMaterial({
      color: 0x38bdf8,
      wireframe: true,
      emissive: 0x0f172a,
      roughness: 0.1,
      metalness: 0.9,
    });
    const coreMesh = new THREE.Mesh(coreGeo, coreMat);
    scene.add(coreMesh);

    // Geometry 2: Inner Glowing Sphere
    const innerGeo = new THREE.OctahedronGeometry(1.2, 0);
    const innerMat = new THREE.MeshStandardMaterial({
      color: 0x2563eb,
      emissive: 0x38bdf8,
      emissiveIntensity: 0.8,
      wireframe: true,
    });
    const innerMesh = new THREE.Mesh(innerGeo, innerMat);
    scene.add(innerMesh);

    // Geometry 3: Background Space Grid
    const gridHelper = new THREE.GridHelper(60, 40, 0x1e293b, 0x0f172a);
    gridHelper.position.y = -5;
    scene.add(gridHelper);

    // Geometry 4: Floating Particles
    const particleCount = 1200;
    const pPositions = new Float32Array(particleCount * 3);
    for (let i = 0; i < particleCount * 3; i++) {
      pPositions[i] = (Math.random() - 0.5) * 25;
    }
    const pGeo = new THREE.BufferGeometry();
    pGeo.setAttribute('position', new THREE.BufferAttribute(pPositions, 3));
    const pMat = new THREE.PointsMaterial({
      size: 0.04,
      color: 0x38bdf8,
      transparent: true,
      opacity: 0.5,
      blending: THREE.AdditiveBlending
    });
    const particleSystem = new THREE.Points(pGeo, pMat);
    scene.add(particleSystem);

    // Lights
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.4);
    scene.add(ambientLight);

    const cyanLight = new THREE.PointLight(0x38bdf8, 3, 50);
    cyanLight.position.set(5, 5, 5);
    scene.add(cyanLight);

    const purpleLight = new THREE.PointLight(0x8a2be2, 3, 50);
    purpleLight.position.set(-5, -5, -2);
    scene.add(purpleLight);

    // Render Loop
    function animate() {
      requestAnimationFrame(animate);

      coreMesh.rotation.x += 0.002;
      coreMesh.rotation.y += 0.004;

      innerMesh.rotation.x -= 0.003;
      innerMesh.rotation.y -= 0.005;

      particleSystem.rotation.y += 0.0003;

      renderer.render(scene, camera);
    }
    animate();

    // Window Resize
    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    // --- 4. GSAP SCROLLTRIGGER ANIMATIONS ---
    gsap.registerPlugin(ScrollTrigger);

    // Scroll Transformation 1: Core grows & rotates on Summary
    gsap.to(coreMesh.rotation, {
      scrollTrigger: {
        trigger: "#summary",
        start: "top bottom",
        end: "bottom top",
        scrub: 1,
      },
      x: Math.PI * 2,
      y: Math.PI,
    });

    gsap.to(coreMesh.scale, {
      scrollTrigger: {
        trigger: "#sanctum",
        start: "top bottom",
        end: "bottom top",
        scrub: 1,
      },
      x: 1.4,
      y: 1.4,
      z: 1.4,
    });

    // Color Transition on Stack Section
    gsap.to(coreMat.color, {
      scrollTrigger: {
        trigger: "#stack",
        start: "top center",
        end: "bottom center",
        scrub: 1,
      },
      r: 0.54, g: 0.17, b: 0.88, // Purple accent
    });

    // Mouse Parallax Effect
    window.addEventListener('mousemove', (e) => {
      const mouseX = (e.clientX / window.innerWidth - 0.5) * 0.6;
      const mouseY = (e.clientY / window.innerHeight - 0.5) * 0.6;

      gsap.to(camera.position, {
        x: mouseX,
        y: -mouseY,
        duration: 1.2,
        ease: "power2.out"
      });
    });

    // Camera HUD Button Controls
    document.getElementById('cam-reset').addEventListener('click', () => {
      gsap.to(camera.position, { x: 0, y: 0, z: 6, duration: 1 });
      coreMat.wireframe = true;
    });
    document.getElementById('cam-wire').addEventListener('click', () => {
      coreMat.wireframe = !coreMat.wireframe;
    });
    document.getElementById('cam-particle').addEventListener('click', () => {
      gsap.to(particleSystem.rotation, { y: particleSystem.rotation.y + Math.PI * 2, duration: 2 });
    });
  </script>
</body>
</html>
