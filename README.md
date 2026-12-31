<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SM Assessoria Previdenciária — Samuel Muniz | Catálogo 70 Modelos</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Source+Serif+4:wght@600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --navy-deep: #0b192e;
      --navy: #0f1e36;
      --navy-2: #162b4c;
      --gold: #c8a24a;
      --gold-bright: #e5be67;
      --gold-soft: #f7f1e1;
      --bg: #f6f8fb;
      --card: #ffffff;
      --ink: #0f1e36;
      --muted: #526074;
      --line: #dde3ec;
    }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg);
      color: var(--ink);
      margin: 0;
    }
    .font-serif-brand {
      font-family: 'Source Serif 4', Georgia, serif;
    }
    .gold-gradient-text {
      background: linear-gradient(135deg, #f3d488 0%, #c8a24a 55%, #e5be67 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    .ficha-card {
      background: var(--card);
      border: 1px solid var(--line);
      border-top: 4px solid var(--navy);
      border-radius: 16px;
      transition: transform .18s ease, box-shadow .18s ease, border-color .18s ease;
    }
    .ficha-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 14px 30px -12px rgba(11, 25, 46, 0.2);
      border-top-color: var(--gold);
    }
    .chip {
      border: 1px solid var(--line);
      background: #ffffff;
      color: var(--navy);
      transition: all .15s ease;
    }
    .chip:hover {
      border-color: var(--gold);
    }
    .chip.active {
      background: var(--gold);
      color: var(--navy-deep);
      border-color: var(--gold-bright);
      box-shadow: 0 4px 12px rgba(200, 162, 74, 0.28);
    }
    .chip.active .chip-gold {
      color: var(--navy-deep);
    }
    .timeline-node {
      cursor: pointer;
      transition: all .16s ease;
    }
    .timeline-node.active {
      border-color: var(--gold);
      background: #fffdf7;
      box-shadow: 0 0 0 2px rgba(200, 162, 74, 0.28);
    }
    .toast-msg {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      opacity: 0;
      pointer-events: none;
      transition: all .22s ease;
      z-index: 80;
    }
    .toast-msg.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }
    .drawer-scroll::-webkit-scrollbar { width: 8px; }
    .drawer-scroll::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 999px; }
  </style>
</head>
<body class="min-h-screen flex flex-col overflow-x-hidden">

  <!-- 1) HEADER STICKY PERSONALIZADO -->
  <header class="sticky top-0 z-30 bg-[#0b192e]/95 backdrop-blur border-b border-[#c8a24a]/35 text-white shadow-md">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between gap-3">
      <!-- Logo SVG SM + Nome -->
      <a href="#topo" class="flex items-center gap-3 min-w-0">
        <div class="w-11 h-11 sm:w-12 sm:h-12 shrink-0 flex items-center justify-center">
          <svg viewBox="0 0 120 120" class="w-full h-full" xmlns="http://www.w3.org/2000/svg" aria-label="Logo SM Assessoria Previdenciária">
            <defs>
              <linearGradient id="smGoldHeader" x1="0%" y1="0%" x2="100%" y2="100%">
                <stop offset="0%" stop-color="#f3d488" />
                <stop offset="50%" stop-color="#c8a24a" />
                <stop offset="100%" stop-color="#a67c24" />
              </linearGradient>
            </defs>
            <circle cx="60" cy="60" r="54" fill="#0f1e36" stroke="url(#smGoldHeader)" stroke-width="4" />
            <circle cx="60" cy="60" r="47" fill="none" stroke="url(#smGoldHeader)" stroke-width="1" stroke-dasharray="2 2" opacity="0.65" />
            <text x="60" y="66" text-anchor="middle" fill="url(#smGoldHeader)" font-family="Source Serif 4, Georgia, serif" font-weight="700" font-size="44" letter-spacing="-2">SM</text>
            <path d="M40 84 Q60 76 80 84" fill="none" stroke="url(#smGoldHeader)" stroke-width="2.2" stroke-linecap="round" />
            <circle cx="60" cy="88" r="2.2" fill="url(#smGoldHeader)" />
          </svg>
        </div>
        <div class="truncate">
          <p class="font-serif-brand text-base sm:text-lg font-bold tracking-tight text-white leading-tight truncate">
            Samuel Muniz
          </p>
          <p class="text-[10px] sm:text-[11px] uppercase tracking-[0.16em] text-[#e5be67] font-semibold truncate">
            Assessoria Previdenciária
          </p>
        </div>
      </a>

      <!-- Navegação desktop -->
      <nav class="hidden lg:flex items-center gap-7 text-xs font-semibold uppercase tracking-wider text-slate-200">
        <a href="#sobre" class="hover:text-[#e5be67] transition">Sobre</a>
        <a href="#linha-do-tempo" class="hover:text-[#e5be67] transition">Linha do Tempo</a>
        <a href="#catalogo" class="hover:text-[#e5be67] transition">Catálogo (70)</a>
        <a href="#contato" class="hover:text-[#e5be67] transition">Contato</a>
      </nav>

      <!-- Ações -->
      <div class="flex items-center gap-2 shrink-0">
        <button id="btnLimparTopo" type="button" class="hidden sm:inline-flex px-3 py-2 rounded-xl text-xs font-semibold border border-[#c8a24a]/45 text-[#f3d488] hover:bg-[#c8a24a]/15 transition">
          Limpar filtros
        </button>
        <a href="https://wa.me/5511941890406?text=Ol%C3%A1%2C%20Samuel%20Muniz!%20Gostaria%20de%20uma%20orienta%C3%A7%C3%A3o%20previdenci%C3%A1ria." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-3.5 sm:px-4 py-2 sm:py-2.5 rounded-xl bg-[#c8a24a] hover:bg-[#e5be67] text-[#0b192e] text-xs font-bold shadow-lg transition">
          <svg class="w-4 h-4 shrink-0" fill="currentColor" viewBox="0 0 24 24">
            <path d="M20.52 3.48A11.86 11.86 0 0012.06 0C5.47 0 .1 5.37.1 11.96c0 2.11.55 4.17 1.6 5.99L0 24l6.2-1.62a11.9 11.9 0 005.86 1.5h.01c6.59 0 11.96-5.37 11.96-11.96 0-3.2-1.24-6.2-3.51-8.44zM12.07 21.86h-.01a9.87 9.87 0 01-5.03-1.38l-.36-.21-3.68.96.98-3.59-.24-.37a9.86 9.86 0 01-1.51-5.26c0-5.45 4.44-9.89 9.9-9.89 2.64 0 5.13 1.03 7 2.9a9.83 9.83 0 012.9 7c0 5.45-4.44 9.84-9.95 9.84zm5.43-7.42c-.3-.15-1.76-.87-2.03-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.17-.17.2-.35.22-.65.07-.3-.15-1.26-.46-2.4-1.48-.89-.79-1.49-1.77-1.66-2.07-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.07-.15-.67-1.62-.92-2.22-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.79.37-.27.3-1.04 1.02-1.04 2.48 0 1.46 1.07 2.88 1.22 3.08.15.2 2.1 3.2 5.08 4.49.71.31 1.26.49 1.69.63.71.23 1.36.2 1.87.12.57-.08 1.76-.72 2.01-1.41.25-.69.25-1.29.17-1.41-.07-.13-.27-.2-.57-.35z"/>
          </svg>
          <span>WhatsApp</span>
        </a>
      </div>
    </div>
  </header>

  <!-- 2) HERO / PERFIL SM ASSESSORIA PREVIDENCIÁRIA + BUSCA E FILTROS -->
  <section id="topo" class="relative bg-gradient-to-br from-[#0b192e] via-[#0f1e36] to-[#162b4c] text-white border-b-4 border-[#c8a24a] overflow-hidden">
    <!-- Marca d'água sutil SM no fundo -->
    <div class="pointer-events-none select-none absolute -right-10 -top-12 font-serif-brand font-bold text-[16rem] sm:text-[24rem] leading-none text-white/[0.03]">
      SM
    </div>

    <div id="sobre" class="relative max-w-7xl mx-auto px-4 sm:px-6 pt-10 sm:pt-14 pb-10">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
        <!-- Coluna esquerda: Apresentação -->
        <div class="lg:col-span-7">
          <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-semibold bg-[#c8a24a]/15 text-[#f3d488] border border-[#c8a24a]/40 mb-4">
            <span class="w-2 h-2 rounded-full bg-[#e5be67]"></span>
            SM Assessoria Previdenciária • Presencial em SP &amp; Online Brasil
          </span>

          <p class="text-xs sm:text-sm font-bold uppercase tracking-[0.2em] text-[#e5be67]">Olá, eu sou</p>
          <h1 class="font-serif-brand text-4xl sm:text-6xl font-bold leading-[1.06] tracking-tight mt-1">
            Samuel <span class="gold-gradient-text">Muniz</span>
          </h1>
          <p class="mt-2 text-xs sm:text-sm font-bold uppercase tracking-[0.24em] text-slate-300">
            Assessor Previdenciário
          </p>

          <p class="mt-5 text-base sm:text-lg text-slate-100 leading-relaxed max-w-2xl">
            “Meu propósito é <strong class="text-[#f3d488]">transformar informação em segurança</strong> e garantir que você tenha acesso ao que é <strong class="text-[#f3d488]">seu por direito</strong>.”
          </p>

          <!-- CTAs principais -->
          <div class="mt-6 flex flex-wrap gap-3">
            <a href="https://wa.me/5511941890406?text=Ol%C3%A1%2C%20Samuel%20Muniz!%20Quero%20saber%20como%20voc%C3%AA%20pode%20me%20ajudar." target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2.5 px-5 py-3.5 rounded-xl bg-gradient-to-r from-[#c8a24a] to-[#e5be67] text-[#0b192e] font-extrabold text-sm shadow-lg hover:brightness-105 transition">
              <span>Fale comigo e saiba como posso te ajudar!</span>
              <span aria-hidden="true">→</span>
            </a>
            <a href="#catalogo" class="inline-flex items-center gap-2 px-5 py-3.5 rounded-xl border border-[#c8a24a]/50 bg-white/5 hover:bg-white/10 text-white font-semibold text-sm transition">
              Explorar os 70 Modelos
            </a>
          </div>
        </div>

        <!-- Coluna direita: Brasão SVG + Serviços -->
        <div class="lg:col-span-5">
          <div class="rounded-2xl bg-[#0b192e]/80 border border-[#c8a24a]/40 p-5 sm:p-6 shadow-2xl backdrop-blur">
            <!-- Brasão/Logo completo SM -->
            <div class="flex flex-col items-center text-center pb-5 border-b border-white/10">
              <div class="w-24 h-24 sm:w-28 sm:h-28 mb-2">
                <svg viewBox="0 0 180 180" class="w-full h-full" xmlns="http://www.w3.org/2000/svg" aria-label="Brasão SM Samuel Muniz Assessoria Previdenciária">
                  <defs>
                    <linearGradient id="smGoldSeal" x1="0%" y1="0%" x2="100%" y2="100%">
                      <stop offset="0%" stop-color="#f7e2a8" />
                      <stop offset="45%" stop-color="#c8a24a" />
                      <stop offset="100%" stop-color="#9e741f" />
                    </linearGradient>
                  </defs>
                  <circle cx="90" cy="90" r="82" fill="#0f1e36" stroke="url(#smGoldSeal)" stroke-width="4.5" />
                  <circle cx="90" cy="90" r="73" fill="none" stroke="url(#smGoldSeal)" stroke-width="1.2" opacity="0.7" />
                  <text x="90" y="96" text-anchor="middle" fill="url(#smGoldSeal)" font-family="Source Serif 4, Georgia, serif" font-weight="700" font-size="64" letter-spacing="-3">SM</text>
                  <!-- Elemento simbólico de proteção/apoio -->
                  <path d="M56 120 Q90 106 124 120" fill="none" stroke="url(#smGoldSeal)" stroke-width="3" stroke-linecap="round" />
                  <path d="M68 128 Q90 119 112 128" fill="none" stroke="url(#smGoldSeal)" stroke-width="2" stroke-linecap="round" opacity="0.85" />
                  <circle cx="90" cy="136" r="3" fill="url(#smGoldSeal)" />
                </svg>
              </div>
              <p class="font-serif-brand text-xl font-bold text-white tracking-wide">SAMUEL MUNIZ</p>
              <p class="text-[11px] uppercase tracking-[0.22em] text-[#e5be67] font-semibold mt-0.5">
                — Assessoria Previdenciária —
              </p>
            </div>

            <!-- Lista de Serviços -->
            <div class="pt-5">
              <p class="text-[11px] font-bold uppercase tracking-[0.18em] text-[#e5be67] mb-3">
                Como posso te ajudar:
              </p>
              <ul class="space-y-2.5 text-sm text-slate-100">
                <li class="flex items-center gap-3">
                  <span class="w-8 h-8 rounded-full bg-[#c8a24a]/15 border border-[#c8a24a]/50 flex items-center justify-center text-[#f3d488] shrink-0">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                  </span>
                  <span class="font-medium">Aposentadorias</span>
                </li>
                <li class="flex items-center gap-3">
                  <span class="w-8 h-8 rounded-full bg-[#c8a24a]/15 border border-[#c8a24a]/50 flex items-center justify-center text-[#f3d488] shrink-0">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/></svg>
                  </span>
                  <span class="font-medium">LOAS / BPC</span>
                </li>
                <li class="flex items-center gap-3">
                  <span class="w-8 h-8 rounded-full bg-[#c8a24a]/15 border border-[#c8a24a]/50 flex items-center justify-center text-[#f3d488] shrink-0">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"/></svg>
                  </span>
                  <span class="font-medium">Auxílios Previdenciários</span>
                </li>
                <li class="flex items-center gap-3">
                  <span class="w-8 h-8 rounded-full bg-[#c8a24a]/15 border border-[#c8a24a]/50 flex items-center justify-center text-[#f3d488] shrink-0">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
                  </span>
                  <span class="font-medium">Revisão de Benefícios</span>
                </li>
                <li class="flex items-center gap-3">
                  <span class="w-8 h-8 rounded-full bg-[#c8a24a]/15 border border-[#c8a24a]/50 flex items-center justify-center text-[#f3d488] shrink-0">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"/></svg>
                  </span>
                  <span class="font-medium">Planejamento Previdenciário</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>

      <!-- 3 Diferenciais -->
      <div class="mt-9 grid grid-cols-1 md:grid-cols-3 gap-3 rounded-2xl border border-[#c8a24a]/45 bg-[#0b192e]/70 p-4 sm:p-5">
        <div class="flex items-center gap-3.5 md:border-r md:border-[#c8a24a]/25 md:pr-4">
          <div class="w-11 h-11 rounded-xl bg-[#c8a24a]/15 border border-[#c8a24a]/45 flex items-center justify-center text-[#e5be67] shrink-0">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
          </div>
          <p class="text-sm text-slate-100 leading-snug">
            Atendimento <strong class="text-[#f3d488]">humanizado</strong> e personalizado.
          </p>
        </div>
        <div class="flex items-center gap-3.5 md:border-r md:border-[#c8a24a]/25 md:px-4">
          <div class="w-11 h-11 rounded-xl bg-[#c8a24a]/15 border border-[#c8a24a]/45 flex items-center justify-center text-[#e5be67] shrink-0">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z"/></svg>
          </div>
          <p class="text-sm text-slate-100 leading-snug">
            Transparência, <strong class="text-[#f3d488]">ética e compromisso</strong> com você.
          </p>
        </div>
        <div class="flex items-center gap-3.5 md:pl-4">
          <div class="w-11 h-11 rounded-xl bg-[#c8a24a]/15 border border-[#c8a24a]/45 flex items-center justify-center text-[#e5be67] shrink-0">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
          </div>
          <p class="text-sm text-slate-100 leading-snug">
            Soluções seguras para o seu <strong class="text-[#f3d488]">presente e futuro</strong>.
          </p>
        </div>
      </div>

      <!-- Busca instantânea do catálogo -->
      <div class="mt-8 bg-white rounded-2xl p-2 sm:p-2.5 shadow-xl border border-[#c8a24a]/45 flex flex-col sm:flex-row gap-2">
        <div class="relative flex-1 flex items-center">
          <svg class="w-5 h-5 text-slate-400 ml-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 104.5 4.5a7.5 7.5 0 0012.15 12.15z" />
          </svg>
          <input
            id="buscaInput"
            type="search"
            autocomplete="off"
            placeholder="Buscar nos 70 modelos: 21, rural, pedágio, tema 995, ruído, LOAS, união estável, PPP..."
            class="w-full px-3.5 py-3 text-sm sm:text-base text-[#0f1e36] placeholder:text-slate-400 focus:outline-none rounded-xl bg-transparent"
          />
          <button id="btnLimparBusca" type="button" class="hidden mr-2 px-2.5 py-1 text-xs font-semibold text-slate-500 hover:text-[#0f1e36] rounded-md bg-slate-100">
            Limpar
          </button>
        </div>
        <div class="flex items-center justify-between sm:justify-end gap-2 px-2 sm:px-0">
          <span id="contadorHero" class="text-xs font-bold text-[#0b192e] bg-[#f7f1e1] border border-[#c8a24a]/60 px-3.5 py-2.5 rounded-xl whitespace-nowrap">
            70 de 70 modelos
          </span>
        </div>
      </div>

      <!-- Filtros por Área (01-10 até 61-70) -->
      <div class="mt-6">
        <p class="text-[11px] uppercase tracking-wider font-bold text-[#e5be67] mb-2">Filtrar por Área / Faixa do Catálogo</p>
        <div id="filtrosArea" class="flex flex-wrap gap-2"></div>
      </div>

      <!-- Filtro Temporal / Regime -->
      <div class="mt-4 pt-4 border-t border-white/15 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <p class="text-[11px] uppercase tracking-wider font-bold text-[#e5be67] mb-2">Recorte Temporal / Regime Jurídico</p>
          <div id="filtrosTempo" class="flex flex-wrap gap-2"></div>
        </div>
        <div class="text-xs text-slate-300 flex items-center gap-2">
          <span class="inline-block w-2.5 h-2.5 rounded-full bg-[#c8a24a]"></span>
          <span>Clique em qualquer ficha para abrir o checklist e copiar formatado.</span>
        </div>
      </div>
    </div>
  </section>

  <!-- 3) LINHA DO TEMPO / MARCO TEMPORAL -->
  <section id="linha-do-tempo" class="max-w-7xl mx-auto px-4 sm:px-6 pt-9 pb-4 w-full">
    <div class="bg-white border border-[#dde3ec] rounded-2xl p-5 sm:p-6 shadow-sm">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-2 mb-5">
        <div>
          <p class="text-xs font-bold uppercase tracking-wider text-[#9c7824]">Marco Temporal &amp; Vigência</p>
          <h2 class="font-serif-brand text-2xl font-bold text-[#0f1e36]">Linha do tempo para situar cada peça</h2>
        </div>
        <p class="text-xs text-[#526074]">Selecione um marco para filtrar os modelos correspondentes ou clique em "Todos os marcos".</p>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
        <button type="button" data-marco="ALL" class="timeline-node active text-left p-4 rounded-xl border border-[#dde3ec] bg-white">
          <span class="text-[11px] font-bold uppercase tracking-wider text-[#9c7824]">Visão Geral</span>
          <h3 class="text-sm font-bold text-[#0f1e36] mt-1">Todos os marcos</h3>
          <p class="text-xs text-[#526074] mt-1">Exibe os 70 modelos sem restrição de data de corte.</p>
        </button>

        <button type="button" data-marco="PRE" class="timeline-node text-left p-4 rounded-xl border border-[#dde3ec] bg-white">
          <span class="text-[11px] font-bold uppercase tracking-wider text-[#0f1e36]">Até 12/11/2019</span>
          <h3 class="text-sm font-bold text-[#0f1e36] mt-1">Pré-EC 103/2019</h3>
          <p class="text-xs text-[#526074] mt-1">Direito adquirido, conversão de tempo especial e regras anteriores.</p>
        </button>

        <button type="button" data-marco="EC103" class="timeline-node text-left p-4 rounded-xl border border-[#dde3ec] bg-white">
          <span class="text-[11px] font-bold uppercase tracking-wider text-[#9c7824]">13/11/2019</span>
          <h3 class="text-sm font-bold text-[#0f1e36] mt-1">EC 103/2019 (Reforma)</h3>
          <p class="text-xs text-[#526074] mt-1">Pontos, idade progressiva, pedágios 50%/100% e médias.</p>
        </button>

        <button type="button" data-marco="IN128" class="timeline-node text-left p-4 rounded-xl border border-[#dde3ec] bg-white">
          <span class="text-[11px] font-bold uppercase tracking-wider text-[#0f1e36]">2022 • IN 128</span>
          <h3 class="text-sm font-bold text-[#0f1e36] mt-1">IN INSS nº 128/2022</h3>
          <p class="text-xs text-[#526074] mt-1">Padronização de PPP, profissiografia, DER e rotinas administrativas.</p>
        </button>

        <button type="button" data-marco="ATUAL" class="timeline-node text-left p-4 rounded-xl border border-[#dde3ec] bg-white">
          <span class="text-[11px] font-bold uppercase tracking-wider text-[#0f766e]">Contínuo / Atual</span>
          <h3 class="text-sm font-bold text-[#0f1e36] mt-1">Vigência &amp; Processual</h3>
          <p class="text-xs text-[#526074] mt-1">Incapacidade, BPC/LOAS, pensões, revisões, MS e tutelas.</p>
        </button>
      </div>
    </div>
  </section>

  <!-- 4) GRADE / LISTA PESQUISÁVEL DOS 70 MODELOS -->
  <section id="catalogo" class="max-w-7xl mx-auto px-4 sm:px-6 py-6 flex-1 w-full">
    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
      <div>
        <h2 class="font-serif-brand text-2xl font-bold text-[#0f1e36]">Catálogo Completo (Modelos 01 a 70)</h2>
        <p id="resumoFiltro" class="text-sm text-[#526074]">Mostrando 70 de 70 modelos</p>
      </div>
      <div class="flex items-center gap-2">
        <label for="ordenarSelect" class="text-xs font-semibold text-[#526074]">Ordenar:</label>
        <select id="ordenarSelect" class="text-xs font-semibold text-[#0f1e36] bg-white border border-[#dde3ec] rounded-lg px-3 py-2 focus:outline-none focus:border-[#c8a24a]">
          <option value="num-asc">Número (01 → 70)</option>
          <option value="num-desc">Número (70 → 01)</option>
          <option value="area">Área / Faixa do PDF</option>
          <option value="titulo">Título (A–Z)</option>
        </select>
      </div>
    </div>

    <div id="gridModelos" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-5"></div>

    <!-- Estado vazio -->
    <div id="estadoVazio" class="hidden bg-white border border-dashed border-[#cbd5e1] rounded-2xl p-10 text-center mt-4">
      <p class="font-serif-brand text-xl font-bold text-[#0f1e36]">Nenhum modelo encontrado</p>
      <p class="text-sm text-[#526074] mt-1">Tente outro termo de busca (ex.: "rural", "LOAS", "pedágio") ou limpe os filtros ativos.</p>
      <button id="btnResetVazio" type="button" class="mt-4 px-4 py-2 rounded-xl bg-[#0f1e36] text-white text-xs font-semibold hover:bg-[#162b4c] transition">
        Restaurar todos os 70 modelos
      </button>
    </div>
  </section>

  <!-- 5) SEÇÃO DE CONTATO & RODAPÉ SM ASSESSORIA PREVIDENCIÁRIA -->
  <footer id="contato" class="bg-[#0b192e] text-slate-200 border-t-4 border-[#c8a24a] mt-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-10">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
        <!-- WhatsApp -->
        <a href="https://wa.me/5511941890406?text=Ol%C3%A1%2C%20Samuel%20Muniz!%20Gostaria%20de%20uma%20assessoria%20previdenci%C3%A1ria." target="_blank" rel="noopener noreferrer" class="flex items-center gap-4 p-4 rounded-2xl bg-white/5 border border-[#c8a24a]/35 hover:border-[#e5be67] hover:bg-white/10 transition">
          <div class="w-12 h-12 rounded-full bg-[#c8a24a] text-[#0b192e] flex items-center justify-center shrink-0">
            <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M20.52 3.48A11.86 11.86 0 0012.06 0C5.47 0 .1 5.37.1 11.96c0 2.11.55 4.17 1.6 5.99L0 24l6.2-1.62a11.9 11.9 0 005.86 1.5h.01c6.59 0 11.96-5.37 11.96-11.96 0-3.2-1.24-6.2-3.51-8.44zM12.07 21.86h-.01a9.87 9.87 0 01-5.03-1.38l-.36-.21-3.68.96.98-3.59-.24-.37a9.86 9.86 0 01-1.51-5.26c0-5.45 4.44-9.89 9.9-9.89 2.64 0 5.13 1.03 7 2.9a9.83 9.83 0 012.9 7c0 5.45-4.44 9.84-9.95 9.84zm5.43-7.42c-.3-.15-1.76-.87-2.03-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.17-.17.2-.35.22-.65.07-.3-.15-1.26-.46-2.4-1.48-.89-.79-1.49-1.77-1.66-2.07-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.07-.15-.67-1.62-.92-2.22-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.79.37-.27.3-1.04 1.02-1.04 2.48 0 1.46 1.07 2.88 1.22 3.08.15.2 2.1 3.2 5.08 4.49.71.31 1.26.49 1.69.63.71.23 1.36.2 1.87.12.57-.08 1.76-.72 2.01-1.41.25-.69.25-1.29.17-1.41-.07-.13-.27-.2-.57-.35z"/></svg>
          </div>
          <div>
            <p class="text-[11px] uppercase tracking-wider font-bold text-[#e5be67]">WhatsApp</p>
            <p class="text-base font-bold text-white">11 94189-0406</p>
          </div>
        </a>

        <!-- E-mail -->
        <a href="mailto:ap.previsassessoria@gmail.com" class="flex items-center gap-4 p-4 rounded-2xl bg-white/5 border border-[#c8a24a]/35 hover:border-[#e5be67] hover:bg-white/10 transition">
          <div class="w-12 h-12 rounded-full bg-[#c8a24a] text-[#0b192e] flex items-center justify-center shrink-0">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
          </div>
          <div class="min-w-0">
            <p class="text-[11px] uppercase tracking-wider font-bold text-[#e5be67]">E-mail</p>
            <p class="text-sm font-semibold text-white truncate">ap.previsassessoria@gmail.com</p>
          </div>
        </a>

        <!-- Instagram -->
        <a href="https://instagram.com/previdencia.sm" target="_blank" rel="noopener noreferrer" class="flex items-center gap-4 p-4 rounded-2xl bg-white/5 border border-[#c8a24a]/35 hover:border-[#e5be67] hover:bg-white/10 transition">
          <div class="w-12 h-12 rounded-full bg-[#c8a24a] text-[#0b192e] flex items-center justify-center shrink-0">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg>
          </div>
          <div>
            <p class="text-[11px] uppercase tracking-wider font-bold text-[#e5be67]">Instagram</p>
            <p class="text-base font-bold text-white">@previdencia.sm</p>
          </div>
        </a>
      </div>

      <!-- Locais de atendimento -->
      <div class="flex flex-col sm:flex-row items-center justify-center gap-4 sm:gap-10 py-4 border-y border-white/10 text-xs sm:text-sm">
        <div class="flex items-center gap-2">
          <svg class="w-4 h-4 text-[#e5be67]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
          <span><strong class="text-[#f3d488]">Atendimento presencial</strong> em São Paulo</span>
        </div>
        <div class="hidden sm:block h-4 w-px bg-[#c8a24a]/40"></div>
        <div class="flex items-center gap-2">
          <svg class="w-4 h-4 text-[#e5be67]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"/></svg>
          <span><strong class="text-[#f3d488]">Atendimento online</strong> em todo o Brasil</span>
        </div>
      </div>

      <!-- Aviso legal discreto -->
      <div class="mt-6 flex flex-col md:flex-row items-start md:items-center justify-between gap-4 text-xs text-slate-400">
        <div class="max-w-3xl leading-relaxed">
          <p class="font-semibold text-[#f3d488] mb-1">Aviso de Apoio Administrativo e Documental</p>
          <p>
            Este catálogo interativo tem finalidade exclusivamente organizacional, documental e de apoio ao estudo/triagem das 70 fichas previdenciárias. Não substitui a análise jurídica individualizada, o cálculo atuarial/previdenciário nem a atuação de advogado regularmente inscrito na OAB quando cabível.
          </p>
        </div>
        <div class="shrink-0 text-right">
          <p class="font-semibold text-slate-300">SM Assessoria Previdenciária</p>
          <p>Samuel Muniz • Base EC 103/2019 &amp; IN 128/2022</p>
        </div>
      </div>
    </div>
  </footer>

  <!-- MODAL / GAVETA DE DETALHES -->
  <div id="modalBackdrop" class="fixed inset-0 z-50 hidden bg-[#0b192e]/70 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div id="modalPanel" role="dialog" aria-modal="true" aria-labelledby="modalTitulo" class="bg-[#f6f8fb] w-full sm:max-w-3xl max-h-[92vh] sm:rounded-2xl rounded-t-2xl border border-[#c8a24a]/50 shadow-2xl flex flex-col overflow-hidden">
      <div class="bg-[#0b192e] text-white px-5 py-4 flex items-start justify-between gap-4 border-b-2 border-[#c8a24a]">
        <div>
          <div class="flex flex-wrap items-center gap-2 mb-1">
            <span id="modalBadgeNum" class="px-2.5 py-0.5 rounded bg-[#c8a24a] text-[#0b192e] text-xs font-extrabold">MODELO 01</span>
            <span id="modalBadgeArea" class="px-2.5 py-0.5 rounded bg-white/10 text-[#f3d488] text-xs font-semibold">01–10 Incapacidade</span>
            <span id="modalBadgeTempo" class="px-2.5 py-0.5 rounded bg-white/10 text-slate-200 text-xs font-medium">Contínuo / Processual</span>
          </div>
          <h3 id="modalTitulo" class="font-serif-brand text-xl sm:text-2xl font-bold leading-snug">Título do Modelo</h3>
        </div>
        <button id="btnFecharModal" type="button" aria-label="Fechar" class="p-2 rounded-lg text-slate-300 hover:text-white hover:bg-white/10 transition shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <div id="modalBody" class="drawer-scroll p-5 sm:p-6 overflow-y-auto space-y-5 text-sm"></div>

      <div class="bg-white border-t border-[#dde3ec] px-5 py-3.5 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-2">
          <button id="btnPrevModelo" type="button" class="px-3 py-2 rounded-lg border border-[#dde3ec] text-xs font-semibold text-[#0f1e36] hover:bg-slate-50">← Anterior</button>
          <button id="btnNextModelo" type="button" class="px-3 py-2 rounded-lg border border-[#dde3ec] text-xs font-semibold text-[#0f1e36] hover:bg-slate-50">Próximo →</button>
        </div>
        <div class="flex items-center gap-2">
          <button id="btnLimparChecklist" type="button" class="px-3 py-2 rounded-lg border border-[#dde3ec] text-xs font-semibold text-[#526074] hover:text-[#0f1e36]">Desmarcar docs</button>
          <button id="btnCopiarFicha" type="button" class="px-4 py-2 rounded-lg bg-[#0b192e] text-white text-xs font-semibold hover:bg-[#162b4c] border border-[#c8a24a]/60 transition">
            Copiar ficha formatada
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Toast -->
  <div id="toast" class="toast-msg bg-[#0b192e] text-[#f3d488] border border-[#c8a24a] px-4 py-2.5 rounded-xl text-xs font-semibold shadow-lg">
    Ficha copiada para a área de transferência.
  </div>

  <script>
    const AREAS = [
      { id: 'ALL', label: 'Todas', range: '01–70' },
      { id: 'INCAP', label: 'Incapacidade', range: '01–10' },
      { id: 'IDADE', label: 'Idade e Tempo', range: '11–20' },
      { id: 'RURAL', label: 'Rural', range: '21–30' },
      { id: 'ESPEC', label: 'Especial', range: '31–40' },
      { id: 'PENS', label: 'Pensão e Família', range: '41–50' },
      { id: 'BPC', label: 'BPC/LOAS', range: '51–60' },
      { id: 'REV', label: 'Revisões, Processo e Custeio', range: '61–70' }
    ];

    const TEMPOS = [
      { id: 'ALL', label: 'Todos os regimes' },
      { id: 'PRE', label: 'Pré-EC 103/2019' },
      { id: 'TRANS', label: 'Transição / Pós-EC 103/2019' },
      { id: 'CONT', label: 'Contínuo / Processual' }
    ];

    const MODELOS = [
      { n: 1, area: 'INCAP', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Auxílio por Incapacidade Temporária (Comum)', base: 'Lei 8.213/91, arts. 15, 25, I, 26, II e 59–63 • Súmula 47/TNU',
        quando: 'Segurado impedido de exercer sua atividade habitual por mais de 15 dias por doença ou acidente comum, após indeferimento.',
        req: ['Qualidade de segurado na DII', 'Carência de 12 meses (salvo art. 151/acidente)', 'Incapacidade temporária > 15 dias'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: profissão, doença e indeferimento', 'Direito: arts. 59–63', 'Quesitos na atividade habitual', 'Tutela de urgência', 'Valor da causa'],
        docs: ['Laudos atualizados com CID', 'Exames e receitas', 'CNIS e CTPS', 'Carta de indeferimento (NB/DER)', 'Comprovante de residência e foto'],
        teses: ['Incapacidade aferida frente à atividade habitual (Súmula 47/TNU)', 'Período de graça estendido até 36 meses'],
        pedidos: ['Concessão desde a DER/DII', 'Tutela de urgência', 'Atrasados corrigidos', 'Justiça gratuita e perícia'],
        erro: 'Ajuizar apenas com atestados antigos ou sem quesitos específicos para a profissão do segurado.' },
      { n: 2, area: 'INCAP', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Auxílio por Incapacidade Temporária Acidentário (B91)', base: 'CF/88, art. 109, I • Lei 8.213/91, arts. 19–21-A • Súmula 501/STF',
        quando: 'Acidente de trabalho, trajeto ou doença ocupacional negado ou concedido como espécie comum (B31).',
        req: ['Qualidade de segurado (sem carência)', 'Incapacidade temporária', 'Nexo causal ou NTEP'],
        roteiro: ['Endereçamento: Justiça Estadual', 'Fatos: acidente/rotina e lesão', 'Direito: arts. 19–21 e 59', 'Demonstração do NTEP/concausa', 'Quesitos médicos', 'Valor da causa'],
        docs: ['CAT (se emitida)', 'Laudos e prontuário inicial', 'CTPS, holerites e CNIS', 'Indeferimento ou concessão B31', 'PPP/descrição de atividades'],
        teses: ['NTEP inverte ônus da prova', 'Concausa laboral garante natureza acidentária'],
        pedidos: ['Concessão ou conversão B31 → B91', 'Nexo causal/concausal', 'Atrasados', 'Justiça gratuita e perícia'],
        erro: 'Protocolar ação acidentária na Justiça Federal em vez da Justiça Estadual.' },
      { n: 3, area: 'INCAP', tempo: 'TRANS', marco: ['EC103', 'IN128', 'ATUAL'], titulo: 'Aposentadoria por Incapacidade Permanente (Invalidez)', base: 'Lei 8.213/91, art. 42 • EC 103/2019, art. 26 • Súmula 47/TNU',
        quando: 'Segurado incapaz de forma total e permanente para qualquer atividade, sem reabilitação viável.',
        req: ['Qualidade de segurado na DII', 'Carência de 12 meses (salvo exceções)', 'Incapacidade total e permanente'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: clínica, idade e escolaridade', 'Direito: art. 42 e art. 26 EC 103', 'Condições biopsicossociais', 'Quesitos de irreversibilidade', 'Valor da causa'],
        docs: ['Relatórios de irreversibilidade', 'Exames e internações', 'Escolaridade e CTPS', 'Indeferimento/cessação', 'CNIS atualizado'],
        teses: ['Idade e baixa escolaridade afastam reabilitação', 'Pedido subsidiário de auxílio-doença'],
        pedidos: ['Invalidez permanente', 'Subsidiário: auxílio-doença', 'Atrasados', 'Tutela e justiça gratuita'],
        erro: 'Não formular pedido subsidiário de auxílio-doença caso o perito aponte caráter temporário.' },
      { n: 4, area: 'INCAP', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Adicional de 25% na Aposentadoria por Invalidez', base: 'Lei 8.213/91, art. 45 • Dec. 3.048/99, Anexo I • Tema 1.095/STF',
        quando: 'Aposentado por invalidez que necessita de assistência permanente de outra pessoa.',
        req: ['Titular de aposentadoria por invalidez', 'Dependência de terceiros', 'Pode ultrapassar o teto'],
        roteiro: ['Endereçamento: JEF', 'Fatos: rotina e dependência', 'Direito: art. 45 e Anexo I', 'Atividades básicas comprometidas', 'Perícia médica e social', 'Valor da causa'],
        docs: ['Carta de concessão da invalidez', 'Laudo de necessidade de cuidador', 'Exames e receitas', 'Indeferimento do 25%', 'Declaração de cuidador'],
        teses: ['Rol do Anexo I é exemplificativo', 'Auxílio familiar dispensa cuidador pago'],
        pedidos: ['Acréscimo de 25% na RMI', 'Diferenças desde a DER', 'Tutela de urgência', 'Justiça gratuita'],
        erro: 'Pedir o adicional de 25% em aposentadoria por idade ou tempo de contribuição (Tema 1.095/STF).' },
      { n: 5, area: 'INCAP', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Auxílio-Acidente (B94)', base: 'Lei 8.213/91, art. 86 • Tema 416/STJ • Súmula 507/STJ',
        quando: 'Sequela definitiva após consolidação de lesões que reduz a capacidade para o trabalho habitual.',
        req: ['Qualidade de segurado (sem carência)', 'Acidente de qualquer natureza', 'Sequela redutora permanente'],
        roteiro: ['Endereçamento: Estadual/Federal', 'Fatos: acidente e sequela', 'Direito: art. 86 e Tema 416/STJ', 'Esforço antes vs. depois', 'Quesitos de redução', 'Valor da causa'],
        docs: ['BO ou CAT', 'Laudos, imagens e cirurgia', 'Histórico do auxílio anterior', 'CNIS e CTPS', 'Indeferimento'],
        teses: ['Grau mínimo de redução já garante o benefício', 'Cumulável com salário da ativa'],
        pedidos: ['Concessão (50% do SB)', 'Desde o dia seguinte à cessação', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ajuizar para contribuinte individual ou facultativo (vedado pelo art. 18, § 1º).' },
      { n: 6, area: 'INCAP', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Restabelecimento de Auxílio-Doença (Alta Programada)', base: 'Lei 8.213/91, art. 60, §§ 8º–9º • Tema 350/STF',
        quando: 'Benefício cessado automaticamente pela DCB (alta programada) enquanto persiste a incapacidade.',
        req: ['Qualidade de segurado', 'Continuidade após a DCB', 'Prorrogação ou recurso prévio'],
        roteiro: ['Endereçamento: JEF', 'Fatos: NB anterior e quadro atual', 'Direito: arts. 59 e 60', 'Laudos contemporâneos à DCB', 'Tutela e perícia', 'Valor da causa'],
        docs: ['Concessão e extrato do NB', 'Protocolo de prorrogação', 'Laudo na DCB e atual', 'Receitas e exames', 'CNIS e CTPS'],
        teses: ['Cessação sem perícia efetiva viola devido processo', 'Retroação à DCB'],
        pedidos: ['Restabelecimento desde a DCB', 'Tutela de urgência', 'Subsidiário: invalidez', 'Atrasados e justiça gratuita'],
        erro: 'Deixar de juntar o protocolo do pedido administrativo de prorrogação.' },
      { n: 7, area: 'INCAP', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Conversão de Auxílio-Doença em Invalidez', base: 'Lei 8.213/91, arts. 42 e 62 • Súmula 47/TNU',
        quando: 'Segurado em auxílio temporário prolongado cujo quadro evoluiu para incapacidade permanente.',
        req: ['Benefício temporário ativo/cessado', 'Agravamento definitivo', 'Sem reabilitação possível'],
        roteiro: ['Endereçamento: JEF', 'Fatos: tempo em gozo e piora', 'Direito: arts. 42 e 62', 'Inviabilidade de reabilitação', 'Quesitos de prognóstico', 'Valor da causa'],
        docs: ['Histórico e concessão do NB', 'Laudos cronológicos', 'Exames e pareceres', 'Escolaridade e idade', 'CNIS atualizado'],
        teses: ['Art. 62 impõe conversão sem recuperação', 'Cumulável com pedido de 25%'],
        pedidos: ['Conversão em invalidez', 'Diferenças desde DER/laudo', 'Adicional 25% (se cabível)', 'Justiça gratuita'],
        erro: 'Não comprovar esgotamento terapêutico quando ainda há procedimento indicado.' },
      { n: 8, area: 'INCAP', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Auxílio-Doença com Período de Graça Estendido', base: 'Lei 8.213/91, art. 15, II, §§ 1º, 2º e 4º • Súmula 27/TNU',
        quando: 'Indeferimento por perda da qualidade de segurado em desempregado com direito à prorrogação.',
        req: ['12 meses base', '+12 meses (>120 contribuições)', '+12 meses (desemprego)'],
        roteiro: ['Endereçamento: JEF', 'Fatos: última contribuição e DII', 'Direito: art. 15 e §§', 'Cálculo do fim da graça', 'Prova de incapacidade/desemprego', 'Valor da causa'],
        docs: ['CNIS com 120 contribuições', 'CTPS com baixa', 'Seguro-desemprego/SINE', 'Laudos fixando DII', 'Indeferimento'],
        teses: ['Desemprego provado por testemunhas (Súmula 27/TNU)', 'Margem até dia 15 do 2º mês'],
        pedidos: ['Qualidade de segurado na DII', 'Auxílio temporário', 'Oitiva de testemunhas', 'Atrasados e justiça gratuita'],
        erro: 'Esquecer a contagem do art. 15, § 4º (dia 16 do 2º mês seguinte).' },
      { n: 9, area: 'INCAP', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Invalidez com Dispensa de Carência (Doença Grave)', base: 'Lei 8.213/91, arts. 26, II e 151 • Súmula 53/TNU',
        quando: 'Segurado com menos de 12 contribuições acometido por doença grave negada por carência.',
        req: ['Qualidade de segurado no início da doença', 'Doença grave/equiparada', 'Incapacidade laboral'],
        roteiro: ['Endereçamento: JEF', 'Fatos: filiação e diagnóstico', 'Direito: arts. 26, II e 151', 'Ausência de preexistência', 'Quesitos sobre DII', 'Valor da causa'],
        docs: ['Biópsia/laudo oncológico/especializado', 'Exames datando início', 'CNIS e GPS', 'Indeferimento por carência', 'Prontuário'],
        teses: ['Rol de doenças graves é exemplificativo', 'Ônus da preexistência é do INSS'],
        pedidos: ['Dispensa de carência', 'Invalidez (ou auxílio-doença)', 'Tutela e atrasados', 'Justiça gratuita'],
        erro: 'Confundir data do diagnóstico com data de início da incapacidade por agravamento.' },
      { n: 10, area: 'INCAP', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Reabilitação Profissional e Manutenção do Benefício', base: 'Lei 8.213/91, arts. 62, § 1º e 89–92',
        quando: 'Benefício cessado sem conclusão da reabilitação profissional para função compatível.',
        req: ['Incapacidade habitual', 'Aptidão residual', 'Ausência de reabilitação concluída'],
        roteiro: ['Endereçamento: JEF', 'Fatos: função, limite e alta', 'Direito: arts. 62 e 89–92', 'Necessidade de readaptação', 'Quesitos de restrição', 'Valor da causa'],
        docs: ['Laudos com restrições', 'CTPS e escolaridade', 'Negativa/cessação', 'CNIS', 'Prontuário INSS'],
        teses: ['Vedada cessação antes do término da reabilitação', 'Conversão se inviável'],
        pedidos: ['Manutenção até reabilitação', 'Inclusão no programa', 'Subsidiário: invalidez', 'Atrasados e justiça gratuita'],
        erro: 'Deixar de pedir conversão subsidiária em invalidez caso reabilitação seja inviável.' },

      { n: 11, area: 'IDADE', tempo: 'TRANS', marco: ['EC103', 'IN128', 'ATUAL'], titulo: 'Aposentadoria por Idade Urbana (Regra Permanente)', base: 'EC 103/2019, arts. 19 e 26 • Lei 8.213/91, art. 48',
        quando: 'Filiado após 13/11/2019 (ou regra mais vantajosa) com idade e carência mínimas.',
        req: ['H: 65 anos + 20a contrib.', 'M: 62 anos + 15a contrib.', 'Carência 180 meses'],
        roteiro: ['Endereçamento: JEF', 'Fatos: nascimento e vínculos', 'Direito: arts. 19 e 26 EC 103', 'Planilha carência mês a mês', 'Reafirmação DER', 'Valor da causa'],
        docs: ['CNIS conferido', 'CTPS', 'Carnês/GPS', 'Documento de nascimento', 'Indeferimento'],
        teses: ['CTPS fora do CNIS vale como prova (Súmula 75/TNU)', 'Descarte de contribuições baixas'],
        pedidos: ['Concessão desde a DER', 'Averbação de vínculos', 'Atrasados', 'Justiça gratuita'],
        erro: 'Exigir 20 anos de contribuição do homem filiado antes de 13/11/2019.' },
      { n: 12, area: 'IDADE', tempo: 'TRANS', marco: ['EC103', 'IN128', 'ATUAL'], titulo: 'Aposentadoria por Idade na Regra de Transição', base: 'EC 103/2019, arts. 18 e 26 • Lei 8.213/91, art. 25, II',
        quando: 'Segurado já filiado antes de 13/11/2019 buscando aposentadoria por idade na transição.',
        req: ['H: 65 anos / M: 62 anos (progressiva)', '15 anos de contribuição', 'Filiado até 13/11/2019'],
        roteiro: ['Endereçamento: JEF', 'Fatos: idade e vínculos', 'Direito: art. 18 EC 103', 'Conta da carência mês a mês', 'Reafirmação DER', 'Valor da causa'],
        docs: ['CNIS conferido', 'CTPS', 'Carnês/GPS', 'Documento de nascimento', 'Indeferimento', 'Extrato de benefícios'],
        teses: ['Incapacidade intercalada conta como carência', 'CTPS supre omissão do CNIS'],
        pedidos: ['Concessão desde a DER', 'Averbação', 'Atrasados', 'Justiça gratuita'],
        erro: 'Pedir sem a planilha de carência mês a mês.' },
      { n: 13, area: 'IDADE', tempo: 'PRE', marco: ['PRE', 'EC103'], titulo: 'Aposentadoria por Tempo – Direito Adquirido', base: 'EC 103/2019, art. 3º • CF/88, art. 5º, XXXVI • Lei 8.213/91, art. 52',
        quando: 'Completou 35a (H) ou 30a (M) de contribuição até 13/11/2019, mesmo com pedido posterior.',
        req: ['Tempo: 35a H / 30a M até 13/11/2019', 'Carência 180 meses', 'Sem idade mínima'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: histórico até 13/11/2019', 'Direito: art. 3º EC 103', 'Planilha de tempo', 'Cálculo RMI/fator', 'Valor da causa'],
        docs: ['CNIS e CTPS', 'PPP/LTCAT', 'CTC', 'GPS/carnês', 'Indeferimento'],
        teses: ['Fator afastado na pontuação 86/96', 'Conversão especial até 13/11/2019'],
        pedidos: ['Direito adquirido', 'Averbação', 'Concessão desde DER', 'Justiça gratuita'],
        erro: 'Incluir salários posteriores a 13/11/2019 na média do direito adquirido.' },
      { n: 14, area: 'IDADE', tempo: 'TRANS', marco: ['EC103', 'ATUAL'], titulo: 'Aposentadoria pela Regra de Transição dos Pontos', base: 'EC 103/2019, arts. 15 e 26',
        quando: 'Filiado pré-Reforma que soma idade + tempo de contribuição suficiente na tabela anual.',
        req: ['Tempo: 35a H / 30a M', 'Soma progressiva anual', 'Carência 180 meses'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: idade e soma de vínculos', 'Direito: arts. 15 e 26 EC 103', 'Planilha de pontos na DER', 'Reafirmação DER', 'Valor da causa'],
        docs: ['CNIS e CTPS', 'Carnês/CTC', 'PPPs pré-2019', 'Documento nascimento', 'Indeferimento'],
        teses: ['Frações de meses/dias somam', 'Conversão especial pré-2019 ajuda'],
        pedidos: ['Reconhecimento de pontos', 'Concessão desde DER', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ignorar o acréscimo anual de +1 ponto em 1º de janeiro.' },
      { n: 15, area: 'IDADE', tempo: 'TRANS', marco: ['EC103', 'ATUAL'], titulo: 'Transição: Idade Mínima Progressiva', base: 'EC 103/2019, arts. 16 e 26, § 6º',
        quando: 'Filiado pré-Reforma com tempo mínimo e idade progressiva do ano corrente.',
        req: ['Tempo: 35a H / 30a M', 'Idade progressiva (+6m/ano)', 'Filiado até 13/11/2019'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: tempo e idade na DER', 'Direito: arts. 16 e 26', 'Planilha tempo/idade', 'Descarte facultativo', 'Valor da causa'],
        docs: ['CNIS e CTPS', 'Documento nascimento', 'GPS/microfichas', 'Indeferimento', 'Planilha prévia'],
        teses: ['Descarte de contribuições excedentes baixas', 'Reafirmação DER'],
        pedidos: ['Concessão art. 16', 'Descarte facultativo', 'Atrasados', 'Justiça gratuita'],
        erro: 'Deixar de aplicar o descarte facultativo de contribuições excedentes.' },
      { n: 16, area: 'IDADE', tempo: 'TRANS', marco: ['PRE', 'EC103'], titulo: 'Transição: Pedágio de 50% (Art. 17)', base: 'EC 103/2019, art. 17 • Lei 8.213/91, art. 29',
        quando: 'Em 13/11/2019 faltavam menos de 2 anos para 35a (H) ou 30a (M).',
        req: ['Mínimo 33a H / 28a M em 13/11/2019', 'Tempo faltante + 50%', 'Sem idade mínima'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: tempo em 13/11/2019', 'Direito: art. 17 EC 103', 'Planilha pedágio 50%', 'Fator previdenciário', 'Valor da causa'],
        docs: ['CNIS e CTPS', 'PPPs pré-2019', 'Provas rurais pré-11/1991', 'Indeferimento', 'Simulação'],
        teses: ['Conversão especial pré-2019 completa 28/33a', 'Fator vantajoso para mais velhos'],
        pedidos: ['Tempo em 13/11/2019', 'Concessão art. 17', 'Atrasados', 'Justiça gratuita'],
        erro: 'Tentar usar o pedágio de 50% sem os 28a/33a completos na data da Reforma.' },
      { n: 17, area: 'IDADE', tempo: 'TRANS', marco: ['EC103', 'ATUAL'], titulo: 'Transição: Pedágio de 100% (Art. 20)', base: 'EC 103/2019, arts. 20 e 26, § 3º, I',
        quando: 'Busca 100% da média salarial cumprindo o dobro do tempo faltante em 13/11/2019.',
        req: ['Idade: 60a H / 57a M', 'Tempo: 35a H / 30a M', 'Pedágio 100%'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: idade e tempo na Reforma', 'Direito: arts. 20 e 26, § 3º, I', 'Planilha 100% e média', 'Reafirmação DER', 'Valor da causa'],
        docs: ['CNIS e CTPS', 'Documento', 'PPPs/CTCs', 'Indeferimento', 'Cálculo RMI'],
        teses: ['Coeficiente de 100% da média', 'Descarte de salários excedentes'],
        pedidos: ['Reconhecimento pedágio', 'RMI 100% da média', 'Atrasados', 'Justiça gratuita'],
        erro: 'Aplicar redutor de 60% na RMI do pedágio de 100%.' },
      { n: 18, area: 'IDADE', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Aposentadoria por Idade Híbrida (Rural + Urbano)', base: 'Lei 8.213/91, art. 48, § 3º • Tema 1.007/STJ',
        quando: 'Soma tempo rural e urbano para atingir 180 meses na idade urbana.',
        req: ['Idade: 65a H / 62a M', 'Carência 180m (rural+urbano)', 'Qualquer atividade por último'],
        roteiro: ['Endereçamento: JEF', 'Fatos: trajetória rural/urbana', 'Direito: art. 48, § 3º e Tema 1.007', 'Prova material rural', 'Soma carência', 'Valor da causa'],
        docs: ['Início prova rural', 'Autodeclaração rural', 'CNIS/CTPS urbanos', 'Documento nascimento', 'Indeferimento'],
        teses: ['Tempo rural remoto conta (Tema 1.007/STJ)', 'Sem indenização pré-11/1991'],
        pedidos: ['Reconhecimento rural', 'Soma urbana', 'Concessão desde DER', 'Testemunhas e justiça gratuita'],
        erro: 'Ajuizar com idade rural reduzida (60H/55M) em vez da urbana (65H/62M).' },
      { n: 19, area: 'IDADE', tempo: 'TRANS', marco: ['EC103', 'ATUAL'], titulo: 'Aposentadoria do Professor (Regra de Transição)', base: 'CF/88, art. 201, § 8º • EC 103/2019, arts. 15, 16 e 20 • ADI 3.772/STF',
        quando: 'Magistério infantil, fundamental ou médio com redução de 5 anos.',
        req: ['Magistério: 30a H / 25a M', 'Carência 180m', 'Pontos/idade reduzidos em 5a'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: escolas e períodos', 'Direito: EC 103 e ADI 3.772', 'Planilha magistério', 'Regra mais vantajosa', 'Valor da causa'],
        docs: ['CTPS professor', 'Declaração escolar', 'Diploma/habilitação', 'CNIS/CTC', 'Indeferimento'],
        teses: ['Direção, coordenação e assessoramento contam (ADI 3.772)'],
        pedidos: ['Tempo de magistério', 'Concessão desde DER', 'Atrasados', 'Justiça gratuita'],
        erro: 'Incluir ensino superior na redução constitucional de 5 anos.' },
      { n: 20, area: 'IDADE', tempo: 'TRANS', marco: ['EC103', 'ATUAL'], titulo: 'Aposentadoria da PcD por Idade (LC 142/2013)', base: 'LC 142/2013, arts. 3º, IV e 8º, II • EC 103/2019, art. 22',
        quando: 'Pessoa com deficiência que contribuiu 15 anos nessa condição e atingiu 60a (H) / 55a (M).',
        req: ['Idade: 60a H / 55a M', '15 anos como PcD', 'Perícia biopsicossocial'],
        roteiro: ['Endereçamento: JEF', 'Fatos: deficiência e barreiras', 'Direito: LC 142/2013', 'Planilha PcD', 'Quesitos IFBrA', 'Valor da causa'],
        docs: ['Laudos cronológicos', 'Exames e terapias', 'CNIS/CTPS', 'Documento nascimento', 'Indeferimento'],
        teses: ['Renda 70% + 1%/ano preservada', 'Deficiência leve já dá direito'],
        pedidos: ['Condição PcD', 'Cálculo LC 142', 'Perícia médica/social', 'Atrasados e justiça gratuita'],
        erro: 'Usar a fórmula de 60% da EC 103 em vez da LC 142/2013.' },

      { n: 21, area: 'RURAL', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Aposentadoria por Idade Rural: Segurado Especial', base: 'Lei 8.213/91, arts. 11, VII, 39 e 48 • Súmulas 149 e 577/STJ',
        quando: 'Agricultor familiar negado por falta de prova da atividade rural.',
        req: ['Idade: 60a H / 55a M', '15 anos de roça (descontínuos)', 'Economia familiar'],
        roteiro: ['Endereçamento: JEF', 'Fatos: terra, família e cultivo', 'Direito: arts. 11, 39 e 48', 'Prova material ano a ano', 'Audiência testemunhas', 'Valor da causa'],
        docs: ['Certidões civis lavrador', 'ITR/CCIR/comodato', 'Notas de produtor', 'Escolar/posto rural', 'Autodeclaração e indeferimento'],
        teses: ['Documento do cônjuge/pai serve (Súmula 6/TNU)', 'Testemunhas antes do doc. antigo (Súmula 577/STJ)'],
        pedidos: ['Tempo rural', 'Concessão desde DER', 'Testemunhas', 'Atrasados e justiça gratuita'],
        erro: 'Só prova testemunhal sem início de prova material (Súmula 149/STJ).' },
      { n: 22, area: 'RURAL', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Aposentadoria por Idade Rural: Boia-Fria', base: 'Lei 8.213/91, arts. 11, I, 48, § 1º e 143 • Tema 554/STJ',
        quando: 'Trabalhador rural diarista/volante sem carteira em fazendas de terceiros.',
        req: ['Idade: 60a H / 55a M', '15 anos rurais', 'Prova material mitigada + testemunhas'],
        roteiro: ['Endereçamento: JEF', 'Fatos: safras e fazendas', 'Direito: art. 48 e Tema 554', 'Prova mitigada', 'Audiência colegas', 'Valor da causa'],
        docs: ['Certidões rurícola', 'Título/sindicato', 'CTPS curtas', 'Rol testemunhas', 'Indeferimento'],
        teses: ['Prova material mitigada (Tema 554/STJ)'],
        pedidos: ['Labor rural', '1 SM desde DER', 'Testemunhas', 'Atrasados e justiça gratuita'],
        erro: 'Testemunhas que não participaram das mesmas safras ou região.' },
      { n: 23, area: 'RURAL', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Salário-Maternidade Rural (Segurada Especial)', base: 'Lei 8.213/91, arts. 39, par. único e 71–73',
        quando: 'Agricultora ou pescadora artesanal com salário-maternidade de 4 parcelas negado.',
        req: ['Atividade rural nos 10m pré-parto', 'Início de prova material', 'Parto/adoção/natimorto'],
        roteiro: ['Endereçamento: JEF', 'Fatos: gestação e roça', 'Direito: arts. 39 e 71', 'Prova 10 meses', 'Audiência', 'Valor da causa (4 SM)'],
        docs: ['Certidão nascimento', 'Autodeclaração rural', 'Docs terra/notas', 'Pré-natal rural', 'Indeferimento'],
        teses: ['Sem recolhimento em dinheiro', 'Prescrição quinquenal (até 5 anos)'],
        pedidos: ['Segurada especial', '4 SM corrigidos', 'Testemunhas', 'Justiça gratuita'],
        erro: 'Apresentar apenas documentos urbanos nos 10 meses anteriores ao parto.' },
      { n: 24, area: 'RURAL', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Auxílio por Incapacidade Temporária Rural', base: 'Lei 8.213/91, arts. 11, VII, 39, I e 59',
        quando: 'Segurado especial afastado do trabalho agrícola por doença ou acidente.',
        req: ['Atividade rural nos 12m anteriores', 'Incapacidade para roça', 'Sem carência em acidente/doença grave'],
        roteiro: ['Endereçamento: JEF', 'Fatos: rotina e limites', 'Direito: arts. 11, 39 e 59', 'Provas rurais recentes', 'Quesitos esforço rural', 'Valor da causa'],
        docs: ['Laudos e exames', 'Autodeclaração rural', 'Notas/ITR/arrendamento', 'CNIS e indeferimento', 'Docs família'],
        teses: ['Esforço físico intenso rural agrava incapacidade', 'Extensão documental familiar'],
        pedidos: ['Segurado especial', 'Auxílio desde DER', 'Perícia + testemunhas', 'Tutela e justiça gratuita'],
        erro: 'Não destacar nos quesitos o esforço físico habitual do campo.' },
      { n: 25, area: 'RURAL', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Pensão por Morte Rural (Segurado Especial)', base: 'Lei 8.213/91, arts. 16, 26, I, 39 e 74',
        quando: 'Dependentes de trabalhador rural falecido com pensão negada por falta de prova rural.',
        req: ['Óbito do rural', 'Atividade na data do óbito/graça', 'Qualidade de dependente'],
        roteiro: ['Endereçamento: JEF', 'Fatos: vida rural e família', 'Direito: arts. 16, 39 e 74', 'Prova contemporânea', 'Audiência vizinhos', 'Valor da causa'],
        docs: ['Certidão óbito', 'Casamento/união estável', 'Docs terra/DAP', 'Autodeclaração', 'Indeferimento'],
        teses: ['Sem carência (art. 26, I)', 'Documentos do cônjuge provam labor'],
        pedidos: ['Segurado especial', 'Pensão desde óbito/DER', 'Testemunhas', 'Justiça gratuita'],
        erro: 'Perder o prazo de 90/180 dias e perder retroativos desde o óbito.' },
      { n: 26, area: 'RURAL', tempo: 'PRE', marco: ['PRE', 'IN128'], titulo: 'Averbação de Tempo Rural para Aposentadoria Urbana', base: 'Lei 8.213/91, art. 55, §§ 2º–3º • Súmula 6/TNU',
        quando: 'Trabalho rural na infância/juventude antes de 31/10/1991 somado a tempo urbano.',
        req: ['Anterior a 31/10/1991', 'Prova material + testemunhas', 'Tempo de contribuição'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: infância no campo', 'Direito: art. 55, § 2º', 'Prova da família', 'Audiência', 'Valor da causa'],
        docs: ['Nascimento/batismo pais', 'Docs terra pai/avô', 'Histórico escolar', 'CNIS/CTPS urbanos', 'Indeferimento'],
        teses: ['Dispensa indenização pré-10/1991'],
        pedidos: ['Averbação no CNIS', 'Concessão/revisão', 'Testemunhas', 'Justiça gratuita'],
        erro: 'Pedir sem indenização para tempo rural posterior a 31/10/1991.' },
      { n: 27, area: 'RURAL', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Aposentadoria Rural com Vínculo Urbano Intercalado', base: 'Lei 8.213/91, arts. 11, § 9º, III e 48, § 2º',
        quando: 'Agricultor com curtos vínculos urbanos (≤ 120 dias/ano civil) negado como rural.',
        req: ['Idade rural', 'Vínculos urbanos ≤ 120 dias/ano', 'Núcleo familiar rural'],
        roteiro: ['Endereçamento: JEF', 'Fatos: safras e vínculos', 'Direito: art. 11, § 9º, III', 'Planilha dias/ano', 'Audiência', 'Valor da causa'],
        docs: ['CNIS/CTPS datas exatas', 'Autodeclaração', 'Provas rurais', 'Indeferimento'],
        teses: ['Até 120 dias/ano não descaracteriza segurado especial'],
        pedidos: ['Não descaracterização', 'Concessão desde DER', 'Testemunhas', 'Justiça gratuita'],
        erro: 'Não provar em planilha que os dias urbanos não superaram 120 no ano civil.' },
      { n: 28, area: 'RURAL', tempo: 'PRE', marco: ['PRE'], titulo: 'Tempo Rural Antes dos 12 Anos (Trabalho Infantil)', base: 'Lei 8.213/91, art. 55, § 2º • STJ (REsp 1.320.223)',
        quando: 'Averbação de trabalho efetivo na lavoura antes dos 12 anos (pré-10/1991).',
        req: ['Prova material dos pais', 'Trabalho efetivo', 'Anterior a 31/10/1991'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: rotina roça/escola', 'Direito: jurisprudência STJ', 'Prova da terra', 'Audiência', 'Valor da causa'],
        docs: ['Certidões autor/irmãos', 'ITR/CCIR/escritura', 'Escolar rural', 'Testemunhas infância', 'Indeferimento'],
        teses: ['Proteção constitucional não pune o trabalhador'],
        pedidos: ['Reconhecimento desde idade', 'Averbação/revisão', 'Testemunhas', 'Justiça gratuita'],
        erro: 'Argumentos genéricos sem demonstrar jornada real.' },
      { n: 29, area: 'RURAL', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Aposentadoria Rural com Reafirmação da DER', base: 'Tema 995/STJ • CPC, art. 493 • Lei 8.213/91, art. 48',
        quando: 'Segurado completou idade ou 15 anos rurais após a DER inicial, durante o processo.',
        req: ['Implemento pós-DER', 'Pedido de reafirmação', 'Manutenção rural'],
        roteiro: ['Endereçamento: JEF', 'Fatos: DER e implemento', 'Direito: Tema 995/STJ', 'Prova pós-DER', 'Audiência', 'Valor da causa'],
        docs: ['Autodeclaração atualizada', 'Notas/docs recentes', 'Documento', 'Indeferimento inicial'],
        teses: ['Reafirmação evita novo processo administrativo'],
        pedidos: ['Reafirmação da DER', 'Concessão nova data', 'Atrasados', 'Justiça gratuita'],
        erro: 'Deixar de pedir a reafirmação antes do julgamento.' },
      { n: 30, area: 'RURAL', tempo: 'TRANS', marco: ['EC103', 'ATUAL'], titulo: 'Aposentadoria da PcD por Tempo (LC 142/2013)', base: 'LC 142/2013, arts. 3º e 8º • EC 103/2019, art. 22',
        quando: 'PcD com tempo reduzido conforme grau (grave: 25H/20M; moderada: 29H/24M; leve: 33H/28M).',
        req: ['Tempo por grau', 'Perícia biopsicossocial', 'Sem idade mínima'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: deficiência e vínculos', 'Direito: LC 142/2013', 'Conversão de graus', 'Quesitos IFBrA', 'Valor da causa'],
        docs: ['Laudos cronológicos', 'CNIS/CTPS', 'Relatórios multi', 'Indeferimento'],
        teses: ['RMI 100% da média preservada'],
        pedidos: ['Grau de deficiência', 'Concessão LC 142', 'Perícia', 'Atrasados e justiça gratuita'],
        erro: 'Não pedir conversão proporcional quando há agravamento do grau.' },

      { n: 31, area: 'ESPEC', tempo: 'TRANS', marco: ['PRE', 'EC103', 'IN128'], titulo: 'Aposentadoria Especial por Ruído', base: 'Lei 8.213/91, arts. 57–58 • Tema 555/STF • Temas 694 e 1.083/STJ',
        quando: 'Exposição a ruído acima dos limites legais (80/90/85 dB) por 25 anos.',
        req: ['Até 05/03/97: >80 dB', '06/03/97–18/11/03: >90 dB', 'Desde 19/11/03: >85 dB'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: setores e dB(A)', 'Direito: arts. 57–58', 'Tabela dB e técnica', 'Afastamento EPI', 'Valor da causa'],
        docs: ['PPP assinado/responsável', 'LTCAT', 'CNIS/CTPS', 'Indeferimento'],
        teses: ['EPI eficaz não afasta ruído (Tema 555/STF)', 'NEN após 2004 (Tema 1.083/STJ)'],
        pedidos: ['Especialidade ruído', 'Concessão/conversão', 'Atrasados', 'Justiça gratuita'],
        erro: 'Aplicar 85 dB para o período de 1997 a 2003 (Tema 694/STJ).' },
      { n: 32, area: 'ESPEC', tempo: 'TRANS', marco: ['EC103', 'IN128'], titulo: 'Aposentadoria Especial: Agentes Químicos', base: 'Lei 8.213/91, art. 57 • Dec. 3.048/99, Anexo IV • NR-15, Anexo 13',
        quando: 'Exposição a solventes, tintas, hidrocarbonetos, benzeno, sílica ou agrotóxicos.',
        req: ['25 anos habitual/permanente', 'Qualitativa para cancerígenos', '86 pts transição'],
        roteiro: ['Endereçamento: Vara Federal/JEF', 'Fatos: produtos e rotina', 'Direito: Anexo IV/NR-15', 'Enquadramento', 'Pedidos', 'Valor da causa'],
        docs: ['PPP/LTCAT com CAS', 'FISPQ', 'CNIS/CTPS', 'Indeferimento'],
        teses: ['LINACH tem avaliação qualitativa'],
        pedidos: ['Especialidade química', 'Concessão/conversão', 'Atrasados', 'Justiça gratuita'],
        erro: 'PPP genérico sem nome químico exato ou CAS.' },
      { n: 33, area: 'ESPEC', tempo: 'TRANS', marco: ['EC103', 'IN128'], titulo: 'Aposentadoria Especial: Agentes Biológicos', base: 'Lei 8.213/91, art. 57 • Dec. 3.048/99, Anexo IV, 3.0.1 • Tema 211/TNU',
        quando: 'Profissionais de saúde, limpeza hospitalar, garis e expostos a vírus/bactérias/esgoto.',
        req: ['25 anos exposição', 'Avaliação qualitativa', 'Habitualidade (Tema 211/TNU)'],
        roteiro: ['Endereçamento: Vara Federal/JEF', 'Fatos: setor e risco', 'Direito: item 3.0.1', 'Habitualidade', 'Pedidos', 'Valor da causa'],
        docs: ['PPP/LTCAT', 'CTPS e conselho', 'CNIS', 'Indeferimento'],
        teses: ['Risco biológico não neutralizado por EPI comum'],
        pedidos: ['Especialidade biológica', 'Concessão/conversão', 'Atrasados', 'Justiça gratuita'],
        erro: 'Aceitar negativa por EPI eficaz em ambiente hospitalar.' },
      { n: 34, area: 'ESPEC', tempo: 'PRE', marco: ['PRE', 'EC103', 'IN128'], titulo: 'Aposentadoria Especial: Vigilante', base: 'Lei 8.213/91, art. 57 • Tema 1.031/STJ',
        quando: 'Vigilante ou guarda exposto a risco de integridade física (com ou sem arma).',
        req: ['Função vigilante', 'Até 28/04/95: categoria', 'Após: periculosidade'],
        roteiro: ['Endereçamento: Vara Federal/JEF', 'Fatos: postos e risco', 'Direito: Tema 1.031/STJ', 'Planilha e conversão', 'Pedidos', 'Valor da causa'],
        docs: ['PPP/LTCAT', 'CTPS e reciclagem', 'Porte de arma (se houver)', 'CNIS/indeferimento'],
        teses: ['Admite sem arma de fogo provado risco (Tema 1.031/STJ)'],
        pedidos: ['Especialidade vigilante', 'Conversão pré-2019', 'Atrasados', 'Justiça gratuita'],
        erro: 'Confundir vigilante com porteiro predial simples.' },
      { n: 35, area: 'ESPEC', tempo: 'PRE', marco: ['PRE', 'EC103', 'IN128'], titulo: 'Aposentadoria Especial: Eletricista (Alta Tensão)', base: 'Lei 8.213/91, art. 57 • Tema 534/STJ • Dec. 53.831/64',
        quando: 'Exposição habitual acima de 250 volts com risco de choque elétrico.',
        req: ['Tensão > 250V', 'Até 05/03/97: cod. 1.1.8', 'Após: prova técnica'],
        roteiro: ['Endereçamento: Vara Federal/JEF', 'Fatos: redes e voltagem', 'Direito: Tema 534/STJ', 'Planilha conversão', 'Pedidos', 'Valor da causa'],
        docs: ['PPP/LTCAT > 250V', 'Certificados NR-10', 'CTPS/periculosidade', 'CNIS/indeferimento'],
        teses: ['Rol do Dec. 2.172/97 é exemplificativo (Tema 534/STJ)'],
        pedidos: ['Especialidade eletricidade', 'Conversão pré-2019', 'Atrasados', 'Justiça gratuita'],
        erro: 'Não apontar voltagem superior a 250V no PPP ou laudo.' },
      { n: 36, area: 'ESPEC', tempo: 'PRE', marco: ['PRE', 'EC103'], titulo: 'Conversão de Tempo Especial em Comum', base: 'Lei 8.213/91, art. 57, § 5º • EC 103/2019, art. 25, § 2º',
        quando: 'Multiplicar tempo especial pré-13/11/2019 (fator 1,4 H / 1,2 M) para tempo/fator.',
        req: ['Período até 13/11/2019', 'Prova da especialidade', 'Fator aplicável'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: períodos nocivos', 'Direito: art. 57, § 5º e EC 103', 'Planilha fatores', 'Pedidos', 'Valor da causa'],
        docs: ['PPPs/LTCATs pré-2019', 'CNIS/CTPS', 'Indeferimento'],
        teses: ['Válido para todo tempo especial até 13/11/2019'],
        pedidos: ['Conversão em comum', 'Concessão/revisão', 'Atrasados', 'Justiça gratuita'],
        erro: 'Tentar converter tempo especial posterior a 13/11/2019.' },
      { n: 37, area: 'ESPEC', tempo: 'TRANS', marco: ['EC103', 'IN128'], titulo: 'Tempo Especial do Contribuinte Individual', base: 'Lei 8.213/91, art. 57 • Tema 188/TNU',
        quando: 'Profissional autônomo (médico, dentista, engenheiro) sem PPP patronal.',
        req: ['Recolhimentos autônomo', 'LTCAT particular', 'Exposição habitual'],
        roteiro: ['Endereçamento: Vara Federal/JEF', 'Fatos: consultório/exposição', 'Direito: Tema 188/TNU', 'LTCAT assinado', 'Pedidos', 'Valor da causa'],
        docs: ['LTCAT próprio', 'Conselho e alvará', 'CNIS autônomo', 'Indeferimento'],
        teses: ['Contribuinte individual tem direito ao especial (Tema 188/TNU)'],
        pedidos: ['Especialidade autônomo', 'Concessão/conversão', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ajuizar sem LTCAT assinado por engenheiro ou médico do trabalho.' },
      { n: 38, area: 'ESPEC', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Aposentadoria Especial com PPP Retificado', base: 'Lei 8.213/91, art. 58 • IN INSS nº 128/2022',
        quando: 'PPP original continha omissões ou erro sobre EPI e foi retificado após a negativa.',
        req: ['PPP retificado assinado', 'Responsável técnico', 'Coerência com LTCAT'],
        roteiro: ['Endereçamento: Vara Federal/JEF', 'Fatos: divergência', 'Direito: art. 58 e IN 128', 'Comparativo técnico', 'Pedidos', 'Valor da causa'],
        docs: ['PPP original e retificado', 'LTCAT', 'CTPS/CNIS', 'Indeferimento'],
        teses: ['Prova nova judicial dispensa novo requerimento'],
        pedidos: ['Validade do PPP retificado', 'Concessão', 'Atrasados', 'Justiça gratuita'],
        erro: 'Juntar PPP retificado sem assinatura ou campo do responsável técnico.' },
      { n: 39, area: 'ESPEC', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Tempo Especial: Laudo Indireto (Empresa Fechada)', base: 'CPC, art. 372 • Lei 8.213/91, art. 58',
        quando: 'Empresa fechou/faliu ou não fornece PPP, exigindo perícia similar ou emprestada.',
        req: ['Encerramento comprovado', 'Laudo por similaridade', 'Identidade de função'],
        roteiro: ['Endereçamento: Vara Federal/JEF', 'Fatos: fechamento e buscas', 'Direito: art. 372 CPC', 'Empresa paradigma', 'Pedidos', 'Valor da causa'],
        docs: ['CNPJ baixado/falência', 'AR devolvido', 'Laudo similar/trabalhista', 'CTPS/CNIS'],
        teses: ['Prova emprestada e perícia indireta admitidas'],
        pedidos: ['Perícia indireta', 'Especialidade', 'Atrasados', 'Justiça gratuita'],
        erro: 'Pedir perícia indireta sem comprovar tentativa frustrada de obter o PPP.' },
      { n: 40, area: 'ESPEC', tempo: 'PRE', marco: ['PRE', 'EC103'], titulo: 'Tempo Especial do Servidor Público (RPPS)', base: 'SV 33/STF • Tema 942/STF • CF/88, art. 40, § 4º-C',
        quando: 'Servidor estatutário em atividade insalubre buscando especial ou conversão pré-EC 103.',
        req: ['25 anos exposição', 'Regras RGPS (SV 33)', 'Conversão até 13/11/2019'],
        roteiro: ['Endereçamento: Fazenda Pública', 'Fatos: cargo e lotação', 'Direito: SV 33 e Tema 942', 'Planilha conversão', 'Pedidos', 'Valor da causa'],
        docs: ['PPP/LTCAT órgão', 'Contracheques insalubridade', 'Portaria/ficha', 'Indeferimento'],
        teses: ['Tema 942/STF autoriza conversão até EC 103/2019'],
        pedidos: ['Especial/conversão', 'Averbamento/concessão', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ajuizar na Justiça Federal contra Estado ou Município.' },

      { n: 41, area: 'PENS', tempo: 'TRANS', marco: ['EC103', 'IN128', 'ATUAL'], titulo: 'Pensão por Morte para Cônjuge', base: 'Lei 8.213/91, arts. 16, I, 74 e 77 • EC 103, art. 23 • Súmula 416/STJ',
        quando: 'Viúvo(a) casado(a) com pensão negada por qualidade de segurado ou cota.',
        req: ['Óbito', 'Qualidade/aposentadoria', 'Dependência presumida'],
        roteiro: ['Endereçamento: JEF', 'Fatos: casamento e óbito', 'Direito: arts. 16, 74 e 77', 'Cálculo cotas', 'Pedidos', 'Valor da causa'],
        docs: ['Óbito e casamento', 'CNIS/CTPS falecido', 'Docs viúvo(a)', 'Indeferimento'],
        teses: ['Direito adquirido à aposentadoria afasta perda (Súmula 416/STJ)'],
        pedidos: ['Pensão desde óbito/DER', 'Cotas corretas', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ignorar direito adquirido do falecido quando o INSS alega perda de qualidade.' },
      { n: 42, area: 'PENS', tempo: 'TRANS', marco: ['EC103', 'IN128', 'ATUAL'], titulo: 'Pensão por Morte na União Estável', base: 'Lei 8.213/91, arts. 16, § 5º, 74 e 77, § 2º, V',
        quando: 'Companheiro(a) negado por falta de prova da união estável com o falecido.',
        req: ['Qualidade do falecido', 'Prova material dos 24m pré-óbito', 'Dependência presumida'],
        roteiro: ['Endereçamento: JEF', 'Fatos: vida comum e óbito', 'Direito: arts. 16, 74 e 77', 'Prova 24 meses', 'Audiência', 'Valor da causa'],
        docs: ['Certidão óbito', 'Mesmo endereço', 'Conta/plano saúde', 'Fotos/declarações', 'Indeferimento', 'CNIS falecido'],
        teses: ['Mesmo endereço e plano provam união', 'Separação de fato não impede'],
        pedidos: ['Reconhecer união estável', 'Pensão desde óbito/DER', 'Testemunhas', 'Atrasados e justiça gratuita'],
        erro: 'Apenas testemunhas sem prova material dos 24 meses anteriores ao óbito.' },
      { n: 43, area: 'PENS', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Pensão por Morte para Filho Menor de 21 Anos', base: 'Lei 8.213/91, arts. 16, I, 74, I e 79',
        quando: 'Filho, enteado ou menor tutelado < 21 anos com benefício indeferido ou atrasado.',
        req: ['< 21 anos no óbito', 'Qualidade do genitor', 'Dependência presumida'],
        roteiro: ['Endereçamento: JEF', 'Fatos: filiação e óbito', 'Direito: arts. 16, 74 e 79', 'Cotas e atrasados', 'Pedidos', 'Valor da causa'],
        docs: ['Nascimento menor', 'Óbito genitor', 'Docs representante', 'CNIS/indeferimento'],
        teses: ['Não corre prescrição contra menor de 16 anos'],
        pedidos: ['Pensão ao menor', 'Atrasados integrais', 'Justiça gratuita'],
        erro: 'Esquecer intimação do Ministério Público quando há incapaz.' },
      { n: 44, area: 'PENS', tempo: 'TRANS', marco: ['EC103', 'ATUAL'], titulo: 'Pensão por Morte: Filho Inválido ou PcD', base: 'Lei 8.213/91, art. 16, I • EC 103/2019, art. 23, § 2º',
        quando: 'Filho maior de 21 anos inválido ou com deficiência grave anterior ao óbito.',
        req: ['Invalidez/deficiência pré-óbito', 'Qualidade do genitor', 'Dependência presumida'],
        roteiro: ['Endereçamento: JEF', 'Fatos: clínica pré-óbito', 'Direito: art. 16 e EC 103', 'Quesitos DII', 'Pedidos', 'Valor da causa'],
        docs: ['Laudos pré-óbito', 'Curatela (se houver)', 'Óbito e nascimento', 'CNIS/indeferimento'],
        teses: ['Cálculo de 100% para dependente inválido (art. 23, § 2º)'],
        pedidos: ['Pensão vitalícia', 'Cota 100%', 'Perícia', 'Atrasados e justiça gratuita'],
        erro: 'Deixar de pedir o cálculo integral de 100% da EC 103.' },
      { n: 45, area: 'PENS', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Pensão por Morte para Pais', base: 'Lei 8.213/91, art. 16, II • Súmula 229/TFR',
        quando: 'Pais de segurado sem dependentes de 1ª classe que dependiam financeiramente dele.',
        req: ['Sem cônjuge/filhos', 'Qualidade do filho', 'Dependência econômica'],
        roteiro: ['Endereçamento: JEF', 'Fatos: ajuda financeira', 'Direito: art. 16, II', 'Prova material', 'Audiência e pedidos'],
        docs: ['Óbito e endereço', 'Extratos/PIX', 'Contas pagas', 'Indeferimento'],
        teses: ['Dependência não precisa ser exclusiva (Súmula 229/TFR)'],
        pedidos: ['Dependência econômica', 'Pensão aos pais', 'Testemunhas', 'Justiça gratuita'],
        erro: 'Alegar dependência sem extratos, PIX ou comprovantes de sustento.' },
      { n: 46, area: 'PENS', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Pensão por Morte para Ex-Cônjuge com Alimentos', base: 'Lei 8.213/91, art. 76, § 2º • Súmula 336/STJ',
        quando: 'Ex-cônjuge que recebia alimentos ou provou necessidade superveniente.',
        req: ['Divórcio/separação', 'Alimentos ou necessidade', 'Rateio com dependentes'],
        roteiro: ['Endereçamento: JEF', 'Fatos: divórcio e alimentos', 'Direito: art. 76, § 2º', 'Rateio', 'Pedidos', 'Valor da causa'],
        docs: ['Sentença/escritura alimentos', 'Comprovantes', 'Óbito', 'Indeferimento'],
        teses: ['Necessidade superveniente dispensa alimentos prévios (Súmula 336/STJ)'],
        pedidos: ['Inclusão no rateio', 'Diferenças', 'Justiça gratuita'],
        erro: 'Não incluir atual cônjuge/filhos como litisconsortes.' },
      { n: 47, area: 'PENS', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Pensão por Morte em Período de Graça', base: 'Lei 8.213/91, art. 15, §§ 1º, 2º e 4º • Súmula 27/TNU',
        quando: 'Óbito ocorrido durante prorrogação do período de graça (até 36 meses).',
        req: ['>120 contribuições/desemprego', 'Óbito no prazo estendido', 'Dependente'],
        roteiro: ['Endereçamento: JEF', 'Fatos: último vínculo e óbito', 'Direito: art. 15', 'Contagem exata', 'Pedidos', 'Valor da causa'],
        docs: ['CNIS/CTPS falecido', 'Óbito/casamento', 'Seguro-desemprego', 'Indeferimento'],
        teses: ['Desemprego provado por testemunhas'],
        pedidos: ['Qualidade no óbito', 'Pensão desde DER', 'Atrasados', 'Justiça gratuita'],
        erro: 'Esquecer a margem do art. 15, § 4º.' },
      { n: 48, area: 'PENS', tempo: 'TRANS', marco: ['EC103', 'IN128', 'ATUAL'], titulo: 'Auxílio-Reclusão (Regime Fechado)', base: 'Lei 8.213/91, art. 80 • EC 103, art. 27 • Tema 896/STJ',
        quando: 'Dependentes de segurado de baixa renda recolhido em regime fechado.',
        req: ['Regime fechado', 'Carência 24m', 'Média baixa renda'],
        roteiro: ['Endereçamento: JEF', 'Fatos: cárcere e família', 'Direito: art. 80', 'Média 12 meses', 'Pedidos', 'Valor da causa'],
        docs: ['Declaração cárcere', 'CNIS/CTPS preso', 'Docs dependentes', 'Indeferimento'],
        teses: ['Desempregado tem renda zero para baixa renda (Tema 896/STJ)'],
        pedidos: ['Auxílio-reclusão', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ajuizar para regime semiaberto após 18/01/2019.' },
      { n: 49, area: 'PENS', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Salário-Maternidade Urbano', base: 'Lei 8.213/91, arts. 71–73 • STF, ADI 2.110',
        quando: 'Empregada, desempregada em graça, autônoma ou MEI com benefício negado.',
        req: ['Qualidade no parto', 'Sem carência (empregada)', 'Regras ADI 2.110'],
        roteiro: ['Endereçamento: JEF', 'Fatos: parto e negativa', 'Direito: arts. 71–73', '4 parcelas', 'Pedidos', 'Valor da causa'],
        docs: ['Certidão nascimento', 'CNIS/CTPS/DAS-MEI', 'Documento mãe', 'Indeferimento'],
        teses: ['Desempregada recebe direto do INSS', 'ADI 2.110/STF'],
        pedidos: ['120 dias corrigidos', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ignorar a tese da ADI 2.110 para autônomas e MEIs.' },
      { n: 50, area: 'PENS', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Salário-Maternidade na Adoção ou Guarda', base: 'Lei 8.213/91, art. 71-A • ECA',
        quando: 'Adoção ou guarda judicial para fins de adoção (até 12 anos) negada.',
        req: ['Termo de guarda/certidão', 'Qualidade do adotante', '120 dias'],
        roteiro: ['Endereçamento: JEF', 'Fatos: adoção e negativa', 'Direito: art. 71-A', '4 meses', 'Pedidos', 'Valor da causa'],
        docs: ['Termo guarda adoção', 'Nova certidão', 'CNIS/CTPS', 'Indeferimento'],
        teses: ['Abrange casais homoafetivos e heteroafetivos'],
        pedidos: ['Salário-maternidade', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ajuizar com guarda simples sem finalidade de adoção.' },

      { n: 51, area: 'BPC', tempo: 'CONT', marco: ['ATUAL'], titulo: 'BPC/LOAS ao Idoso (65 Anos ou Mais)', base: 'CF/88, art. 203, V • Lei 8.742/93, art. 20 • Tema 27/STF',
        quando: 'Idoso 65+ em vulnerabilidade socioeconômica sem contribuição prévia.',
        req: ['≥ 65 anos', 'CadÚnico atualizado', 'Renda per capita ≤ 1/4 SM (flexível)'],
        roteiro: ['Endereçamento: JEF', 'Fatos: família e gastos', 'Direito: art. 20 LOAS', 'Planilha renda/despesas', 'Estudo social', 'Valor da causa'],
        docs: ['CadÚnico atualizado', 'Docs família', 'Despesas básicas', 'Indeferimento'],
        teses: ['Critério de 1/4 SM é relativo (Tema 27/STF)'],
        pedidos: ['BPC idoso 1 SM', 'Estudo social', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ajuizar sem CadÚnico atualizado (NIS vencido > 24 meses).' },
      { n: 52, area: 'BPC', tempo: 'CONT', marco: ['ATUAL'], titulo: 'BPC/LOAS à Pessoa com Deficiência', base: 'Lei 8.742/93, art. 20, § 2º • Súmula 48/TNU',
        quando: 'Impedimento de longo prazo (≥ 2 anos) em vulnerabilidade socioeconômica.',
        req: ['Impedimento ≥ 2 anos', 'Barreiras sociais', 'Miserabilidade + CadÚnico'],
        roteiro: ['Endereçamento: JEF', 'Fatos: clínica e renda', 'Direito: art. 20, § 2º', 'Quesitos médicos/sociais', 'Pedidos', 'Valor da causa'],
        docs: ['Laudos ≥ 2 anos', 'Exames/receitas', 'CadÚnico/despesas', 'Indeferimento'],
        teses: ['Deficiência não exige incapacidade absoluta (Súmula 48/TNU)'],
        pedidos: ['BPC PcD', 'Dupla perícia', 'Atrasados', 'Justiça gratuita'],
        erro: 'Omitir recibos de saúde e fraldas quando renda passa de 1/4 SM.' },
      { n: 53, area: 'BPC', tempo: 'CONT', marco: ['ATUAL'], titulo: 'BPC/LOAS com Dedução de Despesas Médicas', base: 'Lei 8.742/93, art. 20-B • Dec. 6.214/2007',
        quando: 'Renda bruta supera 1/4 SM, mas gastos com remédios/fraldas/dietas reduzem a renda.',
        req: ['Comprovação gastos SUS', 'Renda líquida ≤ limite'],
        roteiro: ['Endereçamento: JEF', 'Fatos: bruta vs. despesas', 'Direito: art. 20-B', 'Planilha renda líquida', 'Pedidos', 'Valor da causa'],
        docs: ['Notas/recibos farmácia', 'Receitas médicas', 'Negativa SUS', 'CadÚnico/indeferimento'],
        teses: ['Dedução legal expressa no art. 20-B da LOAS'],
        pedidos: ['Deduzir despesas', 'Conceder BPC', 'Atrasados', 'Justiça gratuita'],
        erro: 'Estimativa verbal sem notas fiscais e receitas.' },
      { n: 54, area: 'BPC', tempo: 'CONT', marco: ['ATUAL'], titulo: 'BPC/LOAS: Exclusão de Outro Benefício de 1 SM', base: 'Lei 8.742/93, art. 20, § 14 • Estatuto do Idoso, art. 34',
        quando: 'INSS somou na renda familiar benefício de 1 SM de outro idoso ou PcD.',
        req: ['Familiar recebe ≤ 1 SM', 'Exclusão do cálculo per capita'],
        roteiro: ['Endereçamento: JEF', 'Fatos: erro de cálculo', 'Direito: art. 20, § 14', 'Planilha sem 1 SM', 'Pedidos', 'Valor da causa'],
        docs: ['HISCRE familiar', 'CadÚnico', 'Indeferimento'],
        teses: ['Lei 13.982/2020 exclui benefício de 1 SM de idoso/PcD'],
        pedidos: ['Excluir 1 SM', 'Conceder BPC', 'Atrasados', 'Justiça gratuita'],
        erro: 'Tentar excluir benefício superior a 1 salário mínimo.' },
      { n: 55, area: 'BPC', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Restabelecimento de BPC Cessado (CadÚnico)', base: 'CF/88, art. 5º, LV • Lei 8.742/93, art. 21',
        quando: 'BPC suspenso/cessado por falta de atualização do CadÚnico sem defesa prévia.',
        req: ['Vulnerabilidade mantida', 'CadÚnico regularizado', 'Ausência de notificação'],
        roteiro: ['Endereçamento: JEF', 'Fatos: bloqueio e CRAS', 'Direito: art. 5º, LV', 'Tutela urgência', 'Pedidos', 'Valor da causa'],
        docs: ['Folha resumo CadÚnico', 'Concessão/HISCRE', 'Notificação bloqueio'],
        teses: ['Nulidade de cessação abrupta sem contraditório'],
        pedidos: ['Restabelecer BPC', 'Retroagir suspensão', 'Tutela', 'Justiça gratuita'],
        erro: 'Ajuizar antes de atualizar o CadÚnico no CRAS.' },
      { n: 56, area: 'BPC', tempo: 'CONT', marco: ['ATUAL'], titulo: 'BPC/LOAS à Criança ou Adolescente com TEA', base: 'Lei 12.764/2012 • Lei 8.742/93, art. 20',
        quando: 'Criança/adolescente com TEA em família de baixa renda.',
        req: ['Laudo TEA', 'Impedimento longo prazo', 'Vulnerabilidade + CadÚnico'],
        roteiro: ['Endereçamento: JEF', 'Fatos: laudo, escola e terapias', 'Direito: Lei 12.764/12', 'Quesitos neuroped', 'Pedidos', 'Valor da causa'],
        docs: ['Laudo CID F84/6A02', 'Relatório escolar/terapias', 'CadÚnico/recibos', 'Indeferimento'],
        teses: ['Equiparação legal a PcD (Lei Berenice Piana)'],
        pedidos: ['BPC criança/adolescente', 'Dedução terapias', 'Perícia', 'Justiça gratuita'],
        erro: 'Ausência de relatórios escolares e terapêuticos.' },
      { n: 57, area: 'BPC', tempo: 'CONT', marco: ['ATUAL'], titulo: 'BPC/LOAS: Impedimento de Longo Prazo', base: 'Lei 8.742/93, art. 20, § 10 • Súmula 48/TNU',
        quando: 'Pobreza reconhecida, mas INSS negou por suposta duração inferior a 2 anos.',
        req: ['Duração ≥ 2 anos', 'Obstrução participação social'],
        roteiro: ['Endereçamento: JEF', 'Fatos: cronicidade', 'Direito: art. 20, § 10', 'Quesitos prognóstico', 'Pedidos', 'Valor da causa'],
        docs: ['Laudos antigos/atuais', 'Cirurgias/internações', 'CadÚnico/indeferimento'],
        teses: ['Condições tratáveis crônicas podem configurar impedimento'],
        pedidos: ['Reconhecer impedimento', 'Conceder BPC', 'Atrasados', 'Justiça gratuita'],
        erro: 'Atestado curto de 60/90 dias sem demonstrar cronicidade.' },
      { n: 58, area: 'BPC', tempo: 'CONT', marco: ['ATUAL'], titulo: 'BPC/LOAS com Perícia Biopsicossocial', base: 'Lei 13.146/2015 (LBI), art. 2º • Lei 8.742/93, art. 20, § 6º',
        quando: 'Casos em que perícia apenas médica não capta barreiras socioambientais.',
        req: ['Avaliação médica + social', 'Barreiras ambientais/econômicas'],
        roteiro: ['Endereçamento: JEF', 'Fatos: clínica e contexto', 'Direito: LBI e LOAS', 'Dupla perícia', 'Pedidos', 'Valor da causa'],
        docs: ['Laudos médicos/psico', 'Fotos/despesas', 'CadÚnico/indeferimento'],
        teses: ['Obrigatoriedade de equipe multiprofissional'],
        pedidos: ['Perícia médica e social', 'Conceder BPC', 'Atrasados', 'Justiça gratuita'],
        erro: 'Concordar com dispensa da perícia social em deficiência leve/moderada.' },
      { n: 59, area: 'BPC', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Auxílio-Inclusão (PcD no Mercado de Trabalho)', base: 'Lei 8.742/93, arts. 26-A–26-H (Lei 14.176/2021)',
        quando: 'Beneficiário do BPC moderado/grave que ingressa no trabalho até 2 SM.',
        req: ['Titular BPC (atual ou 5a)', 'Remuneração ≤ 2 SM', 'CadÚnico'],
        roteiro: ['Endereçamento: JEF', 'Fatos: BPC e contrato', 'Direito: arts. 26-A ss.', 'Cálculo 1/2 SM', 'Pedidos', 'Valor da causa'],
        docs: ['CTPS novo vínculo', 'Contracheques', 'Extrato BPC/CadÚnico', 'Indeferimento'],
        teses: ['50% do BPC somado ao salário'],
        pedidos: ['Auxílio-inclusão', 'Atrasados', 'Justiça gratuita'],
        erro: 'Achar que acumula BPC integral com auxílio-inclusão.' },
      { n: 60, area: 'BPC', tempo: 'CONT', marco: ['ATUAL'], titulo: 'BPC/LOAS para Estrangeiro Residente', base: 'STF, RE 587.970 (Tema 173) • CF/88, arts. 5º e 203, V',
        quando: 'Estrangeiro residente negado por critério de nacionalidade.',
        req: ['Residência legal/habitual', '65+ ou PcD', 'Vulnerabilidade + CadÚnico'],
        roteiro: ['Endereçamento: JEF', 'Fatos: residência e negativa', 'Direito: Tema 173/STF', 'Prova residência', 'Pedidos', 'Valor da causa'],
        docs: ['CRNM/RNE', 'CPF/CadÚnico', 'Laudos/endereço', 'Indeferimento'],
        teses: ['Igualdade de direitos a estrangeiros residentes (Tema 173/STF)'],
        pedidos: ['Conceder BPC', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ausência de comprovante de residência regular no Brasil.' },

      { n: 61, area: 'REV', tempo: 'PRE', marco: ['PRE', 'EC103'], titulo: 'Revisão da Vida Toda (Art. 29 da Lei 8.213/91)', base: 'Lei 8.213/91, arts. 29 e 103 • STF, ADIs 2.110 e 2.111',
        quando: 'Análise de salários pré-07/1994 conforme vigência e modulação vinculante do STF.',
        req: ['Concessão pré-EC 103/direito adquirido', 'Decadência 10 anos', 'Prejuízo'],
        roteiro: ['Endereçamento: Vara Federal/JEF', 'Fatos: pré-1994', 'Direito: art. 29', 'Planilha comparativa', 'Pedidos', 'Valor da causa'],
        docs: ['Concessão/memória', 'CNIS/microfichas', 'CTPS', 'Cálculo prévio'],
        teses: ['Observar modulação e teses vigentes nas ADIs 2.110/2.111'],
        pedidos: ['Revisão RMI', 'Diferenças (respeitada decadência)', 'Justiça gratuita'],
        erro: 'Ajuizar sem cálculo prévio ou ignorando decadência de 10 anos.' },
      { n: 62, area: 'REV', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Revisão de Erro de Cálculo no CNIS', base: 'Lei 8.213/91, arts. 29 e 103 • Súmula 75/TNU',
        quando: 'Vínculos da CTPS omitidos ou salários inferiores aos pagos na concessão.',
        req: ['Decadência 10 anos', 'Prova documental', 'Aumento de RMI'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: omissões', 'Direito: arts. 29 e 103', 'Diferenças 5 anos', 'Pedidos', 'Valor da causa'],
        docs: ['Concessão/PA', 'CTPS e holerites', 'Planilha revisional'],
        teses: ['CTPS tem presunção relativa (Súmula 75/TNU)'],
        pedidos: ['Recálculo RMI', 'Diferenças quinquenais', 'Justiça gratuita'],
        erro: 'Esquecer prescrição quinquenal das parcelas vencidas.' },
      { n: 63, area: 'REV', tempo: 'PRE', marco: ['PRE'], titulo: 'Revisão do Teto (EC 20/98 e EC 41/03)', base: 'EC 20/98 • EC 41/03 • STF, RE 564.354 (Tema 76)',
        quando: 'Benefício concedido entre 05/04/1991 e 31/12/2003 limitado ao teto na origem.',
        req: ['Média superior ao teto na origem', 'Sem decadência (Tema 76/STF)'],
        roteiro: ['Endereçamento: Vara Federal/JEF', 'Fatos: limitação ao teto', 'Direito: Tema 76/STF', 'Planilha readequação', 'Pedidos', 'Valor da causa'],
        docs: ['Concessão/memória', 'HISCRE', 'Planilha revisional'],
        teses: ['Readequação imediata aos tetos das emendas'],
        pedidos: ['Readequar RMI', 'Atrasados', 'Justiça gratuita'],
        erro: 'Ajuizar para benefício que não sofreu corte de teto na concessão.' },
      { n: 64, area: 'REV', tempo: 'PRE', marco: ['PRE', 'ATUAL'], titulo: 'Revisão do Melhor Benefício', base: 'STF, RE 630.501 (Tema 334) • Lei 8.213/91, art. 122',
        quando: 'Requisitos preenchidos antes da DER com RMI anterior mais vantajosa.',
        req: ['Requisitos pré-DER', 'RMI anterior maior', 'Decadência 10 anos'],
        roteiro: ['Endereçamento: Vara Federal/JEF', 'Fatos: comparativo DER', 'Direito: Tema 334/STF', 'Planilha maior RMI', 'Pedidos', 'Valor da causa'],
        docs: ['Concessão/PA', 'CNIS', 'Comparativo cenários'],
        teses: ['Dever do INSS de conceder benefício mais vantajoso'],
        pedidos: ['Alterar DIB/RMI', 'Diferenças', 'Justiça gratuita'],
        erro: 'Não demonstrar matematicamente a vantagem após correção.' },
      { n: 65, area: 'REV', tempo: 'PRE', marco: ['PRE', 'EC103'], titulo: 'Revisão de Atividades Concomitantes', base: 'STJ, Tema 1.070 • Lei 8.213/91, art. 32 • Lei 13.846/2019',
        quando: 'Salários simultâneos pré-18/06/2019 somados parcialmente.',
        req: ['Concomitância pré-Lei 13.846', 'Decadência 10 anos', 'Soma até o teto'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: vínculos simultâneos', 'Direito: Tema 1.070/STJ', 'Soma integral', 'Pedidos', 'Valor da causa'],
        docs: ['Concessão/memória', 'CNIS/CTPS', 'Planilha revisional'],
        teses: ['Soma integral das concomitâncias (Tema 1.070/STJ)'],
        pedidos: ['Recálculo art. 32', 'Diferenças', 'Justiça gratuita'],
        erro: 'Deixar de observar o teto do RGPS em cada competência.' },
      { n: 66, area: 'REV', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Mandado de Segurança: Demora do INSS', base: 'CF/88, art. 5º, LXIX e LXXVIII • Lei 12.016/09 • Tema 1.066/STF',
        quando: 'Processo administrativo parado além do prazo legal sem decisão.',
        req: ['Prazo excedido', 'Direito líquido e certo', 'Autoridade coatora'],
        roteiro: ['Endereçamento: Vara Federal', 'Fatos: protocolo e espera', 'Direito: Lei 12.016/09', 'Liminar e astreintes', 'Pedidos e MPF'],
        docs: ['Protocolo Meu INSS', 'Print em análise', 'Sem exigências'],
        teses: ['Violação da duração razoável do processo'],
        pedidos: ['Decisão em 10/15 dias', 'Multa diária', 'Justiça gratuita'],
        erro: 'Impetrar Mandado de Segurança no JEF (incompetência).' },
      { n: 67, area: 'REV', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Ação de Reafirmação da DER (Tema 995/STJ)', base: 'STJ, Tema 995 • CPC, art. 493',
        quando: 'Implemento de idade/contribuição ocorrido após a DER durante o processo.',
        req: ['Pedido expresso pré-2º grau', 'Implemento na lide', 'Contribuições pós-DER'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: DER e pós-DER', 'Direito: Tema 995/STJ', 'Nova data', 'Pedidos', 'Valor da causa'],
        docs: ['CNIS atualizado', 'GPS pós-DER', 'Planilha tempo'],
        teses: ['Economia processual e concessão na nova data'],
        pedidos: ['Reafirmar DER', 'Conceder benefício', 'Atrasados', 'Justiça gratuita'],
        erro: 'Não juntar CNIS atualizado ou guias posteriores à DER.' },
      { n: 68, area: 'REV', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Averbação de Tempo Especial no CNIS', base: 'CPC, art. 19, I • Lei 8.213/91, arts. 55 e 57',
        quando: 'Reconhecimento declaratório de tempo especial/rural para futuro benefício.',
        req: ['Interesse/negativa', 'Prova documental', 'Ação declaratória'],
        roteiro: ['Endereçamento: JEF/Vara Federal', 'Fatos: períodos e negativa', 'Direito: art. 19, I CPC', 'Agentes nocivos', 'Pedidos', 'Valor da causa'],
        docs: ['PPP/LTCAT ou rural', 'CTPS/CNIS', 'Acerto negado'],
        teses: ['Preservação de prova contra fechamento de empresa'],
        pedidos: ['Declarar e averbar', 'Atualizar CNIS', 'Justiça gratuita'],
        erro: 'Ajuizar sem prévio pedido de acerto de vínculos no Meu INSS.' },
      { n: 69, area: 'REV', tempo: 'CONT', marco: ['ATUAL'], titulo: 'Desconto Indevido em Benefício (RMC / Empréstimo)', base: 'CDC, arts. 14 e 42 • Súmula 479/STJ',
        quando: 'Descontos não autorizados de consignado, RMC ou associação no benefício.',
        req: ['Desconto no HISCON', 'Ausência de contratação', 'Devolução em dobro'],
        roteiro: ['Endereçamento: JEF/Vara Cível', 'Fatos: descontos', 'Direito: CDC e Súmula 479', 'Tutela suspensão', 'Repetição e danos'],
        docs: ['HISCON', 'HISCRE', 'Extrato bancário'],
        teses: ['Inversão do ônus da prova sobre contratação válida'],
        pedidos: ['Suspender descontos', 'Repetição em dobro', 'Danos morais', 'Justiça gratuita'],
        erro: 'Acionar apenas o INSS sem incluir banco ou associação.' },
      { n: 70, area: 'REV', tempo: 'CONT', marco: ['IN128', 'ATUAL'], titulo: 'Recurso Administrativo à JRPS (CRPS)', base: 'Dec. 3.048/99, art. 305 • Regimento Interno CRPS',
        quando: 'Reversão administrativa de indeferimento com prova forte em até 30 dias.',
        req: ['Prazo de 30 dias da ciência', 'Impugnação específica', 'Documentos novos'],
        roteiro: ['Endereçamento: JRPS/CRPS', 'Fatos: pedido e negativa', 'Direito: Enunciados CRPS', 'Diligência/perícia', 'Reforma desde DER'],
        docs: ['Indeferimento/ciência', 'PA completo', 'Docs novos', 'Procuração'],
        teses: ['Preserva DER original para atrasados'],
        pedidos: ['Reformar decisão', 'Implantar desde DER'],
        erro: 'Perder o prazo de 30 dias contados da ciência.' }
    ];

    const AREA_META = {
      INCAP: { label: '01–10 Incapacidade', badge: 'bg-orange-50 text-orange-900 border-orange-200' },
      IDADE: { label: '11–20 Idade e Tempo', badge: 'bg-emerald-50 text-emerald-900 border-emerald-200' },
      RURAL: { label: '21–30 Rural', badge: 'bg-amber-50 text-amber-900 border-amber-200' },
      ESPEC: { label: '31–40 Especial', badge: 'bg-violet-50 text-violet-900 border-violet-200' },
      PENS:  { label: '41–50 Pensão e Família', badge: 'bg-teal-50 text-teal-900 border-teal-200' },
      BPC:   { label: '51–60 BPC/LOAS', badge: 'bg-blue-50 text-blue-900 border-blue-200' },
      REV:   { label: '61–70 Revisões, Proc. e Custeio', badge: 'bg-rose-50 text-rose-900 border-rose-200' }
    };

    const TEMPO_LABEL = {
      PRE: 'Pré-EC 103/2019',
      TRANS: 'Transição / Pós-EC 103',
      CONT: 'Contínuo / Processual'
    };

    const state = {
      query: '',
      area: 'ALL',
      tempo: 'ALL',
      marco: 'ALL',
      sort: 'num-asc',
      activeModelNum: null,
      checks: JSON.parse(localStorage.getItem('prev_docs_checks_v1') || '{}')
    };

    const el = {
      buscaInput: document.getElementById('buscaInput'),
      btnLimparBusca: document.getElementById('btnLimparBusca'),
      btnLimparTopo: document.getElementById('btnLimparTopo'),
      btnResetVazio: document.getElementById('btnResetVazio'),
      contadorHero: document.getElementById('contadorHero'),
      filtrosArea: document.getElementById('filtrosArea'),
      filtrosTempo: document.getElementById('filtrosTempo'),
      gridModelos: document.getElementById('gridModelos'),
      resumoFiltro: document.getElementById('resumoFiltro'),
      estadoVazio: document.getElementById('estadoVazio'),
      ordenarSelect: document.getElementById('ordenarSelect'),
      modalBackdrop: document.getElementById('modalBackdrop'),
      modalBadgeNum: document.getElementById('modalBadgeNum'),
      modalBadgeArea: document.getElementById('modalBadgeArea'),
      modalBadgeTempo: document.getElementById('modalBadgeTempo'),
      modalTitulo: document.getElementById('modalTitulo'),
      modalBody: document.getElementById('modalBody'),
      btnFecharModal: document.getElementById('btnFecharModal'),
      btnPrevModelo: document.getElementById('btnPrevModelo'),
      btnNextModelo: document.getElementById('btnNextModelo'),
      btnLimparChecklist: document.getElementById('btnLimparChecklist'),
      btnCopiarFicha: document.getElementById('btnCopiarFicha'),
      toast: document.getElementById('toast')
    };

    const pad2 = (n) => String(n).padStart(2, '0');

    function renderFilters() {
      el.filtrosArea.innerHTML = AREAS.map(a => {
        const active = state.area === a.id ? 'active' : '';
        return `<button type="button" data-area="${a.id}" class="chip ${active} px-3 py-1.5 rounded-xl text-xs font-semibold inline-flex items-center gap-1.5">
          <span class="chip-gold font-bold text-[#9c7824]">${a.range}</span>
          <span>${a.label}</span>
        </button>`;
      }).join('');

      el.filtrosTempo.innerHTML = TEMPOS.map(t => {
        const active = state.tempo === t.id ? 'active' : '';
        return `<button type="button" data-tempo="${t.id}" class="chip ${active} px-3 py-1.5 rounded-xl text-xs font-semibold">${t.label}</button>`;
      }).join('');
    }

    function getFilteredModelos() {
      const q = state.query.trim().toLowerCase();
      let list = MODELOS.filter(m => {
        if (state.area !== 'ALL' && m.area !== state.area) return false;
        if (state.tempo !== 'ALL' && m.tempo !== state.tempo) return false;
        if (state.marco !== 'ALL' && !m.marco.includes(state.marco)) return false;
        if (!q) return true;
        const numStr = pad2(m.n);
        const hay = [
          String(m.n), numStr, `modelo ${m.n}`, `modelo ${numStr}`,
          m.titulo, m.base, m.quando, m.erro,
          AREA_META[m.area].label, TEMPO_LABEL[m.tempo],
          ...m.req, ...m.roteiro, ...m.docs, ...m.teses, ...m.pedidos
        ].join(' ').toLowerCase();
        return hay.includes(q);
      });

      if (state.sort === 'num-desc') list = [...list].reverse();
      if (state.sort === 'titulo') list = [...list].sort((a, b) => a.titulo.localeCompare(b.titulo, 'pt-BR'));
      if (state.sort === 'area') {
        const order = ['INCAP', 'IDADE', 'RURAL', 'ESPEC', 'PENS', 'BPC', 'REV'];
        list = [...list].sort((a, b) => order.indexOf(a.area) - order.indexOf(b.area) || a.n - b.n);
      }
      return list;
    }

    function renderGrid() {
      const list = getFilteredModelos();
      el.contadorHero.textContent = `${list.length} de 70 modelos`;
      el.resumoFiltro.textContent = `Mostrando ${list.length} de 70 modelos` +
        (state.marco !== 'ALL' ? ` • Marco: ${document.querySelector(`[data-marco="${state.marco}"] h3`).textContent}` : '');

      el.btnLimparBusca.classList.toggle('hidden', !state.query.trim());

      if (!list.length) {
        el.gridModelos.innerHTML = '';
        el.estadoVazio.classList.remove('hidden');
        return;
      }
      el.estadoVazio.classList.add('hidden');

      el.gridModelos.innerHTML = list.map(m => {
        const meta = AREA_META[m.area];
        const checkedCount = m.docs.reduce((acc, _, idx) => acc + (state.checks[`${m.n}_${idx}`] ? 1 : 0), 0);
        return `
          <article class="ficha-card p-5 flex flex-col justify-between">
            <div>
              <div class="flex items-start justify-between gap-2 mb-2.5">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="px-2.5 py-0.5 rounded-md bg-[#0b192e] text-[#f3d488] text-xs font-extrabold tracking-wide">MOD. ${pad2(m.n)}</span>
                  <span class="px-2 py-0.5 rounded-md border text-[11px] font-semibold ${meta.badge}">${meta.label}</span>
                </div>
                <span class="text-[11px] font-semibold text-[#526074] whitespace-nowrap">${TEMPO_LABEL[m.tempo]}</span>
              </div>

              <h3 class="font-serif-brand text-lg font-bold text-[#0f1e36] leading-snug">${m.titulo}</h3>
              <p class="text-[11px] text-[#9c7824] font-semibold mt-1">${m.base}</p>

              <div class="mt-3 space-y-2.5 text-xs text-[#334155]">
                <div>
                  <span class="font-bold text-[#0f1e36] uppercase text-[10px] tracking-wider">Quando usar:</span>
                  <p class="mt-0.5 leading-relaxed">${m.quando}</p>
                </div>
                <div>
                  <span class="font-bold text-[#0f1e36] uppercase text-[10px] tracking-wider">Requisitos legais:</span>
                  <ul class="mt-0.5 list-disc list-inside space-y-0.5">
                    ${m.req.map(r => `<li>${r}</li>`).join('')}
                  </ul>
                </div>
                <div>
                  <span class="font-bold text-[#0f1e36] uppercase text-[10px] tracking-wider">Roteiro da peça:</span>
                  <p class="mt-0.5 text-[#475569]">${m.roteiro.join(' • ')}</p>
                </div>
                <div>
                  <span class="font-bold text-[#0f1e36] uppercase text-[10px] tracking-wider">Documentos essenciais (${checkedCount}/${m.docs.length}):</span>
                  <p class="mt-0.5 text-[#475569]">${m.docs.join(', ')}</p>
                </div>
                <div>
                  <span class="font-bold text-[#0f1e36] uppercase text-[10px] tracking-wider">Teses &amp; Pedidos:</span>
                  <p class="mt-0.5 text-[#475569]"><strong>Teses:</strong> ${m.teses.join('; ')}.</p>
                  <p class="mt-0.5 text-[#475569]"><strong>Pedidos:</strong> ${m.pedidos.join(', ')}.</p>
                </div>
              </div>
            </div>

            <div class="mt-4 pt-3 border-t border-[#e2e8f0] space-y-3">
              <div class="bg-red-50/90 border border-red-200 rounded-lg px-3 py-2 text-[11px] text-red-900">
                <strong class="uppercase tracking-wider text-[10px] text-red-700">Erro comum:</strong> ${m.erro}
              </div>
              <button type="button" data-open="${m.n}" class="w-full py-2.5 px-4 rounded-xl bg-[#0b192e] hover:bg-[#162b4c] text-white text-xs font-semibold flex items-center justify-between transition">
                <span>Abrir ficha, checklist &amp; copiar</span>
                <span class="text-[#f3d488]">→</span>
              </button>
            </div>
          </article>
        `;
      }).join('');
    }

    function openModal(num) {
      const m = MODELOS.find(item => item.n === Number(num));
      if (!m) return;
      state.activeModelNum = m.n;
      const meta = AREA_META[m.area];

      el.modalBadgeNum.textContent = `MODELO ${pad2(m.n)}`;
      el.modalBadgeArea.textContent = meta.label;
      el.modalBadgeTempo.textContent = TEMPO_LABEL[m.tempo];
      el.modalTitulo.textContent = m.titulo;

      el.modalBody.innerHTML = `
        <div class="bg-white border border-[#dde3ec] rounded-xl p-4">
          <p class="text-[11px] font-bold uppercase tracking-wider text-[#9c7824]">Base Legal &amp; Referências</p>
          <p class="text-sm font-semibold text-[#0f1e36] mt-1">${m.base}</p>
          <p class="text-sm text-[#334155] mt-2.5"><strong>Quando usar:</strong> ${m.quando}</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="bg-white border border-[#dde3ec] rounded-xl p-4">
            <h4 class="text-xs font-extrabold uppercase tracking-wider text-[#0f1e36] mb-2">Requisitos Legais</h4>
            <ol class="list-decimal list-inside space-y-1 text-sm text-[#334155]">
              ${m.req.map(r => `<li>${r}</li>`).join('')}
            </ol>
          </div>
          <div class="bg-white border border-[#dde3ec] rounded-xl p-4">
            <h4 class="text-xs font-extrabold uppercase tracking-wider text-[#0f1e36] mb-2">Roteiro da Peça</h4>
            <ol class="list-decimal list-inside space-y-1 text-sm text-[#334155]">
              ${m.roteiro.map(r => `<li>${r}</li>`).join('')}
            </ol>
          </div>
        </div>

        <div class="bg-white border-2 border-[#c8a24a]/60 rounded-xl p-4">
          <div class="flex items-center justify-between mb-2.5">
            <h4 class="text-xs font-extrabold uppercase tracking-wider text-[#0f1e36]">Checklist Interativo de Documentos</h4>
            <span id="modalCheckCount" class="text-xs font-bold text-[#9c7824]"></span>
          </div>
          <div class="space-y-2">
            ${m.docs.map((d, idx) => {
              const key = `${m.n}_${idx}`;
              const checked = !!state.checks[key];
              return `
                <label class="flex items-start gap-2.5 p-2 rounded-lg hover:bg-[#f6f8fb] cursor-pointer border border-transparent hover:border-[#dde3ec]">
                  <input type="checkbox" data-check-key="${key}" ${checked ? 'checked' : ''} class="mt-0.5 w-4 h-4 accent-[#0b192e] rounded cursor-pointer" />
                  <span class="text-sm ${checked ? 'line-through text-slate-400' : 'text-[#0f1e36]'}">${d}</span>
                </label>
              `;
            }).join('')}
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="bg-white border border-[#dde3ec] rounded-xl p-4">
            <h4 class="text-xs font-extrabold uppercase tracking-wider text-[#0f1e36] mb-2">Teses que Viram o Jogo</h4>
            <ul class="list-disc list-inside space-y-1 text-sm text-[#334155]">
              ${m.teses.map(t => `<li>${t}</li>`).join('')}
            </ul>
          </div>
          <div class="bg-white border border-[#dde3ec] rounded-xl p-4">
            <h4 class="text-xs font-extrabold uppercase tracking-wider text-[#0f1e36] mb-2">Pedidos Principais</h4>
            <ul class="list-disc list-inside space-y-1 text-sm text-[#334155]">
              ${m.pedidos.map(p => `<li>${p}</li>`).join('')}
            </ul>
          </div>
        </div>

        <div class="bg-red-50 border border-red-200 rounded-xl p-4 text-sm text-red-950">
          <p class="text-xs font-extrabold uppercase tracking-wider text-red-700 mb-1">Erro que Faz Voltar</p>
          <p>${m.erro}</p>
        </div>
      `;

      updateModalCheckCount();
      el.modalBackdrop.classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function updateModalCheckCount() {
      const m = MODELOS.find(item => item.n === state.activeModelNum);
      const countEl = document.getElementById('modalCheckCount');
      if (!m || !countEl) return;
      const done = m.docs.reduce((acc, _, i) => acc + (state.checks[`${m.n}_${i}`] ? 1 : 0), 0);
      countEl.textContent = `${done} / ${m.docs.length} reunidos`;
    }

    function closeModal() {
      el.modalBackdrop.classList.add('hidden');
      document.body.style.overflow = '';
      state.activeModelNum = null;
    }

    function showToast(msg) {
      el.toast.textContent = msg;
      el.toast.classList.add('show');
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => el.toast.classList.remove('show'), 2300);
    }

    function copyFormattedSheet(m) {
      const docsLines = m.docs.map((d, i) => `${state.checks[`${m.n}_${i}`] ? '[x]' : '[ ]'} ${d}`).join('\n');
      const text = [
        `SM ASSESSORIA PREVIDENCIÁRIA — SAMUEL MUNIZ`,
        `MODELO ${pad2(m.n)} — ${m.titulo.toUpperCase()}`,
        `Área: ${AREA_META[m.area].label} | Regime: ${TEMPO_LABEL[m.tempo]}`,
        `Base legal: ${m.base}`,
        ``,
        `QUANDO USAR: ${m.quando}`,
        ``,
        `REQUISITOS:`,
        ...m.req.map((r, i) => `${i + 1}. ${r}`),
        ``,
        `ROTEIRO DA PEÇA:`,
        ...m.roteiro.map((r, i) => `${i + 1}. ${r}`),
        ``,
        `CHECKLIST DE DOCUMENTOS:`,
        docsLines,
        ``,
        `TESES ESTRATÉGICAS:`,
        ...m.teses.map(t => `- ${t}`),
        ``,
        `PEDIDOS:`,
        ...m.pedidos.map(p => `- ${p}`),
        ``,
        `ERRO COMUM: ${m.erro}`,
        ``,
        `Contato: WhatsApp (11) 94189-0406 | @previdencia.sm`
      ].join('\n');

      const fallbackCopy = () => {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        try { document.execCommand('copy'); } catch (e) {}
        ta.remove();
        showToast(`Ficha do Modelo ${pad2(m.n)} copiada.`);
      };

      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => showToast(`Ficha do Modelo ${pad2(m.n)} copiada.`)).catch(fallbackCopy);
      } else {
        fallbackCopy();
      }
    }

    function resetAllFilters() {
      state.query = '';
      state.area = 'ALL';
      state.tempo = 'ALL';
      state.marco = 'ALL';
      el.buscaInput.value = '';
      document.querySelectorAll('.timeline-node').forEach(node => {
        node.classList.toggle('active', node.dataset.marco === 'ALL');
      });
      renderFilters();
      renderGrid();
    }

    // Eventos
    el.buscaInput.addEventListener('input', (e) => {
      state.query = e.target.value;
      renderGrid();
    });
    el.btnLimparBusca.addEventListener('click', () => {
      state.query = '';
      el.buscaInput.value = '';
      renderGrid();
      el.buscaInput.focus();
    });
    el.btnLimparTopo.addEventListener('click', resetAllFilters);
    el.btnResetVazio.addEventListener('click', resetAllFilters);

    el.filtrosArea.addEventListener('click', (e) => {
      const btn = e.target.closest('[data-area]');
      if (!btn) return;
      state.area = btn.dataset.area;
      renderFilters();
      renderGrid();
    });

    el.filtrosTempo.addEventListener('click', (e) => {
      const btn = e.target.closest('[data-tempo]');
      if (!btn) return;
      state.tempo = btn.dataset.tempo;
      renderFilters();
      renderGrid();
    });

    document.querySelectorAll('.timeline-node').forEach(node => {
      node.addEventListener('click', () => {
        state.marco = node.dataset.marco;
        document.querySelectorAll('.timeline-node').forEach(n => n.classList.toggle('active', n === node));
        renderGrid();
      });
    });

    el.ordenarSelect.addEventListener('change', (e) => {
      state.sort = e.target.value;
      renderGrid();
    });

    el.gridModelos.addEventListener('click', (e) => {
      const btn = e.target.closest('[data-open]');
      if (!btn) return;
      openModal(btn.dataset.open);
    });

    el.modalBody.addEventListener('change', (e) => {
      const input = e.target.closest('[data-check-key]');
      if (!input) return;
      const key = input.dataset.checkKey;
      state.checks[key] = input.checked;
      localStorage.setItem('prev_docs_checks_v1', JSON.stringify(state.checks));
      const span = input.nextElementSibling;
      if (span) span.classList.toggle('line-through', input.checked);
      if (span) span.classList.toggle('text-slate-400', input.checked);
      updateModalCheckCount();
      renderGrid();
    });

    el.btnLimparChecklist.addEventListener('click', () => {
      const m = MODELOS.find(item => item.n === state.activeModelNum);
      if (!m) return;
      m.docs.forEach((_, i) => delete state.checks[`${m.n}_${i}`]);
      localStorage.setItem('prev_docs_checks_v1', JSON.stringify(state.checks));
      openModal(m.n);
      renderGrid();
      showToast('Checklist desmarcado.');
    });

    el.btnCopiarFicha.addEventListener('click', () => {
      const m = MODELOS.find(item => item.n === state.activeModelNum);
      if (m) copyFormattedSheet(m);
    });

    el.btnPrevModelo.addEventListener('click', () => {
      if (state.activeModelNum === null) return;
      const prev = state.activeModelNum > 1 ? state.activeModelNum - 1 : 70;
      openModal(prev);
    });

    el.btnNextModelo.addEventListener('click', () => {
      if (state.activeModelNum === null) return;
      const next = state.activeModelNum < 70 ? state.activeModelNum + 1 : 1;
      openModal(next);
    });

    el.btnFecharModal.addEventListener('click', closeModal);
    el.modalBackdrop.addEventListener('click', (e) => {
      if (e.target === el.modalBackdrop) closeModal();
    });
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && !el.modalBackdrop.classList.contains('hidden')) closeModal();
    });

    // Inicialização
    renderFilters();
    renderGrid();
  </script>
</body>
</html>
