<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>ELECTROBOT RUMBLE - 3RD EDITION</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800;900&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'system-ui', 'sans-serif'] },
          colors: {
            brand: {
              bg: '#090A0D',
              panel: '#12141A',
              card: '#1B1F27',
              border: '#2B313D',
              red: '#DC2626',
              rose: '#E11D48',
              yellow: '#FACC15',
              amber: '#EAB308',
              green: '#22C55E',
              light: '#F8FAFC'
            }
          }
        }
      }
    };
  </script>
  <style>
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      background:
        radial-gradient(circle at 12% 8%, rgba(220,38,38,0.14), transparent 38%),
        radial-gradient(circle at 88% 92%, rgba(250,204,21,0.10), transparent 40%),
        #090A0D;
      color: #F8FAFC;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      min-height: 100vh;
      overflow-x: hidden;
    }
    .glow-red { box-shadow: 0 0 24px rgba(220,38,38,0.40); }
    .glow-yellow { box-shadow: 0 0 22px rgba(250,204,21,0.34); }
    .glow-green { box-shadow: 0 0 20px rgba(34,197,94,0.30); }

    @keyframes pulseLive {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(0.92); }
    }
    .pulse-live { animation: pulseLive 1.4s ease-in-out infinite; }

    .bracket-scroll::-webkit-scrollbar { height: 8px; width: 8px; }
    .bracket-scroll::-webkit-scrollbar-track { background: #0D0F14; border-radius: 99px; }
    .bracket-scroll::-webkit-scrollbar-thumb { background: #363E4D; border-radius: 99px; }
    .bracket-scroll::-webkit-scrollbar-thumb:hover { background: #DC2626; }

    body.display-mode #admin-root { display: none !important; }
    body.display-mode #display-root { display: block !important; }
    #display-root { display: none; }

    @media (max-width: 767px) {
      #admin-root { padding-bottom: 88px; }
    }
    .tabular { font-variant-numeric: tabular-nums; }
  </style>
</head>
<body class="antialiased selection:bg-brand-yellow selection:text-brand-bg">

  <div id="toast-container" class="fixed top-4 right-4 z-[9999] flex flex-col gap-2 max-w-[90vw] sm:max-w-sm pointer-events-none"></div>
  <div id="modal-root"></div>

  <!-- ===================================================================== -->
  <!-- ADMIN VIEW (Mobile-First Phone Control)                               -->
  <!-- ===================================================================== -->
  <div id="admin-root" class="max-w-7xl mx-auto px-3 sm:px-5 pt-3 sm:pt-5">

    <!-- Top Header with Official Logos & Room Join Input -->
    <header class="bg-brand-panel/95 backdrop-blur border border-brand-border rounded-2xl p-3 sm:p-4 mb-4 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
      <div class="flex items-center justify-between gap-3">
        <div class="flex items-center gap-3">
          <!-- Logo 1: Club CE Emblem -->
          <div class="w-12 h-12 rounded-xl bg-brand-bg border border-brand-red/60 flex items-center justify-center glow-red shrink-0 overflow-hidden p-1">
            <img id="hdr-logo-club" src="" alt="Logo Club CE" class="w-full h-full object-contain" />
          </div>
          <div>
            <h1 class="text-base sm:text-xl font-black tracking-wide leading-tight uppercase">
              <span class="text-brand-yellow">ELECTROBOT</span> <span class="text-white">RUMBLE</span>
            </h1>
            <p class="text-[11px] uppercase tracking-widest text-brand-red font-extrabold">
              3RD EDITION • 5+2 MIN
            </p>
          </div>
        </div>
        <!-- Logo 2 (Mobile visible beside title) -->
        <div class="flex items-center gap-2 lg:hidden">
          <div class="w-11 h-11 rounded-xl bg-white/95 border border-brand-yellow/70 flex items-center justify-center p-1 shrink-0 overflow-hidden relative">
            <img id="hdr-logo-event-m" src="./electrobot-logo.png" alt="ELECTROBOT RUMBLE" class="w-full h-full object-contain" />
            <button type="button" data-event-logo-trigger onclick="triggerEventLogoUpload()" title="Importer electrobot-logo.png"
              class="hidden w-full h-full text-[8px] font-black leading-tight text-brand-bg uppercase flex items-center justify-center text-center px-0.5">
              electrobot-logo.png
            </button>
          </div>
        </div>
      </div>

      <!-- Room Join Bar + Mode Switch + Desktop Event Logo -->
      <div class="flex flex-wrap items-center gap-2">
        <div id="sync-status-pill-d" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-brand-bg border border-brand-border text-[11px] font-bold text-slate-300">
          <span id="sync-dot" class="w-2 h-2 rounded-full bg-brand-yellow"></span>
          <span id="sync-label">Connexion...</span>
        </div>

        <form onsubmit="handleQuickJoin(event, 'hdr-room-input')" class="flex items-center gap-1.5 bg-brand-bg border border-brand-border rounded-xl p-1 flex-1 sm:flex-none">
          <span class="text-[10px] font-black text-slate-400 pl-2 hidden sm:inline">SALLE:</span>
          <input id="hdr-room-input" type="text" maxlength="16" placeholder="ROBO-123456"
            class="w-28 sm:w-32 px-2 py-1 rounded-lg bg-transparent text-brand-yellow font-black text-xs tracking-wider uppercase outline-none" />
          <button type="submit" class="px-2.5 py-1.5 rounded-lg bg-brand-red/20 border border-brand-red/60 text-white text-[11px] font-extrabold hover:bg-brand-red transition">
            Rejoindre
          </button>
        </form>

        <button onclick="openPublicDisplayWindow()" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-gradient-to-r from-brand-red to-brand-rose text-white text-xs font-black hover:brightness-110 transition glow-red">
          Écran Public
        </button>

        <!-- Logo 2: Electrobot Rumble Badge (Desktop right side) -->
        <div class="hidden lg:flex w-12 h-12 rounded-xl bg-white/95 border border-brand-yellow/80 items-center justify-center p-1 shrink-0 overflow-hidden glow-yellow relative">
          <img id="hdr-logo-event" src="./electrobot-logo.png" alt="ELECTROBOT RUMBLE" class="w-full h-full object-contain" />
          <button type="button" data-event-logo-trigger onclick="triggerEventLogoUpload()" title="Importer electrobot-logo.png"
            class="hidden w-full h-full text-[8px] font-black leading-tight text-brand-bg uppercase flex items-center justify-center text-center px-0.5">
            electrobot-logo.png
          </button>
        </div>
      </div>
    </header>

    <!-- Desktop Tabs -->
    <nav class="hidden md:grid grid-cols-5 gap-2 mb-5">
      <button data-tab="teams" onclick="switchTab('teams')" class="nav-tab py-3 px-2 rounded-xl border text-xs lg:text-sm font-extrabold transition">1. Équipes & Logos</button>
      <button data-tab="draw" onclick="switchTab('draw')" class="nav-tab py-3 px-2 rounded-xl border text-xs lg:text-sm font-extrabold transition">2. Tirage & 2ème Chance</button>
      <button data-tab="arena" onclick="switchTab('arena')" class="nav-tab py-3 px-2 rounded-xl border text-xs lg:text-sm font-extrabold transition">3. Arène Live</button>
      <button data-tab="bracket" onclick="switchTab('bracket')" class="nav-tab py-3 px-2 rounded-xl border text-xs lg:text-sm font-extrabold transition">4. Arbre Complet</button>
      <button data-tab="share" onclick="switchTab('share')" class="nav-tab py-3 px-2 rounded-xl border text-xs lg:text-sm font-extrabold transition">5. Lien PC & Logos</button>
    </nav>

    <!-- TAB 1: ÉQUIPES & LOGOS -->
    <section id="tab-teams" class="tab-section space-y-4">
      <div class="bg-brand-panel border border-brand-border rounded-2xl p-4">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <div>
            <div class="flex items-center gap-2 flex-wrap">
              <h2 class="text-base sm:text-lg font-black">Inscrire une Équipe</h2>
              <span id="teams-count-badge" class="px-2.5 py-0.5 rounded-full bg-brand-red/20 border border-brand-red/50 text-brand-yellow text-xs font-extrabold">0 / 32 équipes</span>
            </div>
            <p class="text-xs text-slate-400 mt-0.5">Ajoutez un nom et un logo (compressé 96×96 automatiquement).</p>
          </div>
          <div class="flex flex-wrap gap-1.5">
            <button onclick="addTestTeams(4)" class="px-2.5 py-1.5 rounded-lg bg-brand-card border border-brand-border hover:border-brand-yellow text-xs font-bold">+ 4 Test</button>
            <button onclick="addTestTeams(8)" class="px-2.5 py-1.5 rounded-lg bg-brand-card border border-brand-border hover:border-brand-yellow text-xs font-bold">+ 8 Test</button>
            <button onclick="addTestTeams(16)" class="px-2.5 py-1.5 rounded-lg bg-brand-card border border-brand-border hover:border-brand-yellow text-xs font-bold">+ 16 Test</button>
            <button onclick="addTestTeams(32)" class="px-2.5 py-1.5 rounded-lg bg-brand-card border border-brand-border hover:border-brand-yellow text-xs font-bold">+ 32 Test</button>
          </div>
        </div>

        <form onsubmit="handleAddTeam(event)" class="grid grid-cols-1 sm:grid-cols-[1fr_auto_auto] gap-2.5">
          <input id="input-team-name" type="text" maxlength="30" required placeholder="Nom de l'équipe (ex: IRON TITAN)"
            class="w-full px-4 py-3 rounded-xl bg-brand-bg border border-brand-border focus:border-brand-red outline-none text-sm font-semibold placeholder:text-slate-500" />
          <label class="flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-brand-card border border-brand-border hover:border-brand-yellow text-sm font-bold cursor-pointer transition">
            <span>Logo</span>
            <input id="input-team-logo" type="file" accept="image/*" class="hidden" onchange="handleNewLogoSelect(event)" />
          </label>
          <button type="submit" class="px-5 py-3 rounded-xl bg-gradient-to-r from-brand-red to-brand-rose text-white font-black text-sm hover:brightness-110 active:scale-95 transition">
            + Ajouter
          </button>
        </form>

        <div id="new-logo-preview" class="hidden mt-3 flex items-center gap-3 text-xs text-slate-300 bg-brand-bg p-2 rounded-xl border border-brand-border">
          <img id="new-logo-img" src="" alt="Logo" class="w-10 h-10 rounded-lg object-cover border border-brand-yellow" />
          <span class="font-semibold flex-1">Logo prêt à être ajouté</span>
          <button type="button" onclick="clearPendingLogo()" class="px-2.5 py-1 rounded-lg bg-brand-red/20 text-red-400 font-bold">Retirer</button>
        </div>
      </div>

      <div class="bg-brand-panel border border-brand-border rounded-2xl p-4">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <div>
            <h2 class="text-base sm:text-lg font-black">Équipes Inscrites</h2>
            <p class="text-xs text-slate-400">🟥 = Carte Rouge (pénalité 3 matchs). Elle diminue de 1 après chaque match joué.</p>
          </div>
          <button onclick="confirmResetModal()" class="px-3 py-1.5 rounded-xl bg-brand-red/15 border border-brand-red/50 text-red-400 text-xs font-extrabold hover:bg-brand-red/25">
            Réinitialiser Tournoi
          </button>
        </div>
        <div id="teams-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-3"></div>
      </div>
    </section>

    <!-- TAB 2: TIRAGE AU SORT -->
    <section id="tab-draw" class="tab-section hidden space-y-4">
      <div class="bg-brand-panel border border-brand-border rounded-2xl p-4 flex flex-wrap items-center justify-between gap-3">
        <div>
          <h2 class="text-base sm:text-lg font-black">Tirage au Sort — Double Élimination</h2>
          <p class="text-xs text-slate-400 mt-0.5">Arbre gauche → droite. Chaque perdant du Tableau Principal obtient une <strong class="text-brand-yellow">2ème Chance (Repêchage)</strong>.</p>
        </div>
        <button onclick="startAnimatedDraw()" class="w-full sm:w-auto px-5 py-3 rounded-xl bg-gradient-to-r from-brand-red to-brand-rose text-white font-black text-sm glow-red active:scale-95 transition">
          Mélanger & Générer l'Arbre
        </button>
      </div>

      <div id="shuffle-banner" class="hidden bg-brand-red/10 border-2 border-brand-red rounded-2xl p-8 text-center glow-red">
        <div class="text-xs font-black tracking-widest text-brand-yellow uppercase mb-2">Tirage en cours...</div>
        <div id="shuffle-names" class="text-2xl sm:text-3xl font-black text-white">--- VS ---</div>
      </div>

      <div class="bg-brand-panel border border-brand-border rounded-2xl p-4">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <h3 class="text-sm sm:text-base font-black">Matchs Prêts à Lancer</h3>
          <div class="flex gap-1.5 text-[11px] font-bold">
            <span class="px-2 py-0.5 rounded-full bg-brand-red/15 text-red-400 border border-brand-red/40">Principal</span>
            <span class="px-2 py-0.5 rounded-full bg-brand-yellow/15 text-brand-yellow border border-brand-yellow/40">2ème Chance</span>
            <span class="px-2 py-0.5 rounded-full bg-brand-green/15 text-brand-green border border-brand-green/40">Finale</span>
          </div>
        </div>
        <div id="draw-matches-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3"></div>
      </div>
    </section>

    <!-- TAB 3: ARÈNE LIVE -->
    <section id="tab-arena" class="tab-section hidden space-y-4">
      <div id="arena-container"></div>
    </section>

    <!-- TAB 4: ARBRE COMPLET -->
    <section id="tab-bracket" class="tab-section hidden space-y-4">
      <div class="bg-brand-panel border border-brand-border rounded-2xl p-3 sm:p-4 flex flex-wrap items-center justify-between gap-2">
        <div>
          <h2 class="text-base font-black">Arbre Principal & Repêchage (2ème Chance)</h2>
          <p class="text-xs text-slate-400">Touchez un match prêt pour le lancer dans l'Arène Live.</p>
        </div>
        <button onclick="openPublicDisplayWindow()" class="px-3.5 py-2 rounded-xl bg-brand-yellow/15 border border-brand-yellow text-brand-yellow text-xs font-extrabold">
          Ouvrir Écran Public
        </button>
      </div>
      <div id="admin-bracket-container" class="space-y-4"></div>
    </section>

    <!-- TAB 5: LIEN ÉCRAN PC & LOGOS PERSONNALISÉS -->
    <section id="tab-share" class="tab-section hidden space-y-4">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
        <!-- Sync Card -->
        <div class="bg-brand-panel border border-brand-border rounded-2xl p-5 text-center space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-brand-red/15 border border-brand-red/50 text-brand-yellow text-xs font-extrabold">
            SYNCHRONISATION TÉLÉPHONE ↔ PC
          </div>
          <h2 class="text-xl font-black">Connecter le 2ème Écran (PC)</h2>
          <p class="text-xs text-slate-400">
            Ouvrez ce site sur votre PC, tapez simplement le <strong class="text-white">Code de Salle</strong> ci-dessous dans la barre du haut et cliquez sur <strong class="text-brand-yellow">Rejoindre</strong>.
          </p>

          <div class="bg-brand-bg border border-brand-yellow/50 rounded-2xl p-4 inline-block glow-yellow">
            <div class="text-[11px] uppercase tracking-widest text-slate-400 font-bold mb-1">Code de Session (Room)</div>
            <div id="share-room-code" class="text-3xl sm:text-4xl font-black tracking-widest text-brand-yellow tabular">ROBO-000000</div>
          </div>

          <form onsubmit="handleQuickJoin(event, 'share-room-input')" class="max-w-sm mx-auto flex gap-2">
            <input id="share-room-input" type="text" maxlength="16" placeholder="Ex: ROBO-424022"
              class="flex-1 px-4 py-2.5 rounded-xl bg-brand-bg border border-brand-border focus:border-brand-yellow outline-none text-sm font-black tracking-wider uppercase text-center text-brand-yellow" />
            <button type="submit" class="px-4 py-2.5 rounded-xl bg-brand-red text-white font-black text-xs active:scale-95 transition">
              Rejoindre
            </button>
          </form>

          <div class="flex justify-center pt-1">
            <div class="bg-white p-3 rounded-2xl inline-block">
              <img id="share-qr-img" src="" alt="QR Code Écran PC" class="w-32 h-32 object-contain"
                onerror="this.parentElement.innerHTML='<div class=\'text-slate-900 text-xs font-bold p-3\'>QR hors-ligne.<br>Utilisez le Code de Salle.</div>'" />
            </div>
          </div>

          <div class="bg-brand-bg border border-brand-border rounded-xl p-3 text-xs text-slate-300 break-all font-mono" id="share-url-text"></div>

          <div class="flex flex-wrap justify-center gap-2.5">
            <button onclick="copyDisplayUrl()" class="px-5 py-3 rounded-xl bg-gradient-to-r from-brand-red to-brand-rose text-white font-black text-sm active:scale-95 transition">
              Copier le lien
            </button>
            <button onclick="openPublicDisplayWindow()" class="px-5 py-3 rounded-xl bg-brand-card border border-brand-yellow/60 text-brand-yellow font-extrabold text-sm">
              Mode Écran Public
            </button>
          </div>
        </div>

        <!-- Branding / Custom Logo Upload Overrides -->
        <div class="bg-brand-panel border border-brand-border rounded-2xl p-5 space-y-4">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-brand-yellow/15 border border-brand-yellow/40 text-brand-yellow text-xs font-extrabold">
            IDENTITÉ VISUELLE OFFICIELLE
          </div>
          <h2 class="text-xl font-black">Logos du Club & Compétition</h2>
          <p class="text-xs text-slate-400">
            Les logos officiels vectoriels sont déjà intégrés. Vous pouvez importer vos fichiers originaux (PNG/JPG) ci-dessous pour les afficher partout et les synchroniser sur l'Écran PC.
          </p>

          <div class="space-y-3">
            <!-- Club Logo Override -->
            <div class="bg-brand-bg border border-brand-border rounded-xl p-3.5 flex items-center gap-3">
              <div class="w-16 h-16 rounded-xl bg-brand-panel border border-brand-red/60 p-1 flex items-center justify-center shrink-0 overflow-hidden">
                <img id="brand-preview-club" src="" alt="Club Logo" class="w-full h-full object-contain" />
              </div>
              <div class="flex-1 min-w-0">
                <div class="text-sm font-black">Logo 1 — Club (CE)</div>
                <div class="text-[11px] text-slate-400">Affiché à gauche dans tous les en-têtes.</div>
                <div class="flex flex-wrap gap-2 mt-2">
                  <label class="px-3 py-1.5 rounded-lg bg-brand-red text-white text-[11px] font-extrabold cursor-pointer">
                    Importer PNG/JPG
                    <input type="file" accept="image/*" class="hidden" onchange="handleBrandLogoUpload(event, 'club')" />
                  </label>
                  <button onclick="resetBrandLogo('club')" class="px-2.5 py-1.5 rounded-lg bg-brand-card border border-brand-border text-[11px] font-bold text-slate-300">Défaut</button>
                </div>
              </div>
            </div>

            <!-- Event Logo Override -->
            <div class="bg-brand-bg border border-brand-border rounded-xl p-3.5 flex items-center gap-3">
              <div class="w-16 h-16 rounded-xl bg-white p-1 flex items-center justify-center shrink-0 overflow-hidden border border-brand-yellow relative">
                <img id="brand-preview-event" src="./electrobot-logo.png" alt="ELECTROBOT RUMBLE" class="w-full h-full object-contain" />
                <button type="button" data-event-logo-trigger onclick="triggerEventLogoUpload()"
                  class="hidden w-full h-full text-[9px] font-black leading-tight text-brand-bg uppercase flex items-center justify-center text-center px-1">
                  electrobot-logo.png
                </button>
              </div>
              <div class="flex-1 min-w-0">
                <div class="text-sm font-black">Logo 2 — Electrobot Rumble</div>
                <div class="text-[11px] text-slate-400">Affiché sur le côté et dans l'Arène Live.</div>
                <div class="flex flex-wrap gap-2 mt-2">
                  <label class="px-3 py-1.5 rounded-lg bg-brand-yellow text-brand-bg text-[11px] font-black cursor-pointer">
                    Importer PNG/JPG
                    <input id="input-event-logo-override" type="file" accept="image/*" class="hidden" onchange="handleBrandLogoUpload(event, 'event')" />
                  </label>
                  <button onclick="resetBrandLogo('event')" class="px-2.5 py-1.5 rounded-lg bg-brand-card border border-brand-border text-[11px] font-bold text-slate-300">Défaut</button>
                </div>
              </div>
            </div>
          </div>

          <div class="bg-brand-yellow/10 border border-brand-yellow/40 rounded-xl p-3 text-[11px] text-yellow-100">
            <strong>Astuce Hébergement :</strong> Pour éviter toute erreur 404 entre votre téléphone et votre PC, hébergez ce fichier <code class="font-bold">index.html</code> gratuitement sur <strong>Netlify Drop</strong> ou <strong>GitHub Pages</strong>, puis entrez le même Code de Salle sur les deux appareils.
          </div>
        </div>
      </div>
    </section>

    <!-- Mobile Fixed Bottom Navigation -->
    <nav class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-brand-panel/95 backdrop-blur border-t border-brand-border px-2 py-2 grid grid-cols-5 gap-1">
      <button data-tab="teams" onclick="switchTab('teams')" class="nav-tab-m py-2 rounded-xl text-[10px] font-extrabold flex flex-col items-center gap-0.5">
        <span class="text-sm">🤖</span><span>Équipes</span>
      </button>
      <button data-tab="draw" onclick="switchTab('draw')" class="nav-tab-m py-2 rounded-xl text-[10px] font-extrabold flex flex-col items-center gap-0.5">
        <span class="text-sm">🎲</span><span>Tirage</span>
      </button>
      <button data-tab="arena" onclick="switchTab('arena')" class="nav-tab-m py-2 rounded-xl text-[10px] font-extrabold flex flex-col items-center gap-0.5">
        <span class="text-sm">⚔️</span><span>Live</span>
      </button>
      <button data-tab="bracket" onclick="switchTab('bracket')" class="nav-tab-m py-2 rounded-xl text-[10px] font-extrabold flex flex-col items-center gap-0.5">
        <span class="text-sm">🏆</span><span>Arbre</span>
      </button>
      <button data-tab="share" onclick="switchTab('share')" class="nav-tab-m py-2 rounded-xl text-[10px] font-extrabold flex flex-col items-center gap-0.5">
        <span class="text-sm">📺</span><span>PC</span>
      </button>
    </nav>
  </div>

  <!-- ===================================================================== -->
  <!-- PUBLIC DISPLAY VIEW (2ème Écran PC / Projecteur)                      -->
  <!-- ===================================================================== -->
  <div id="display-root" class="min-h-screen p-3 sm:p-5 flex flex-col gap-4">
    <header class="bg-brand-panel/95 border border-brand-border rounded-2xl px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <!-- Logo 1: Club CE -->
        <div class="w-11 h-11 rounded-xl bg-brand-bg border border-brand-red/70 p-1 flex items-center justify-center glow-red shrink-0 overflow-hidden">
          <img id="pub-logo-club" src="" alt="Club CE" class="w-full h-full object-contain" />
        </div>
        <div>
          <h1 class="text-lg sm:text-xl font-black tracking-wide uppercase">
            <span class="text-brand-yellow">ELECTROBOT</span> <span class="text-white">RUMBLE</span>
            <span class="text-brand-red font-extrabold text-xs sm:text-sm ml-1">— 3RD EDITION</span>
          </h1>
          <div class="flex items-center gap-2 text-[11px] font-bold text-slate-400">
            <span class="inline-flex items-center gap-1 text-brand-yellow"><span class="w-2 h-2 rounded-full bg-brand-yellow pulse-live"></span> LIVE</span>
            <span>•</span>
            <span>SALLE: <strong id="pub-room-code" class="text-brand-yellow">----</strong></span>
            <span id="pub-sync-badge" class="px-2 py-0.5 rounded bg-brand-bg border border-brand-border text-[10px]">Sync</span>
          </div>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <form onsubmit="handleQuickJoin(event, 'pub-room-input')" class="flex items-center gap-1.5 bg-brand-bg border border-brand-border rounded-xl p-1">
          <input id="pub-room-input" type="text" maxlength="16" placeholder="Code (ROBO-...)"
            class="w-32 px-2 py-1 rounded-lg bg-transparent text-brand-yellow font-black text-xs tracking-wider uppercase outline-none" />
          <button type="submit" class="px-2.5 py-1.5 rounded-lg bg-brand-red text-white text-[11px] font-black">Rejoindre</button>
        </form>

        <div class="inline-flex bg-brand-bg border border-brand-border rounded-xl p-1 gap-1">
          <button onclick="setDisplayLayout('split')" id="dl-split" class="px-3 py-1.5 rounded-lg text-xs font-extrabold transition">Split</button>
          <button onclick="setDisplayLayout('bracket')" id="dl-bracket" class="px-3 py-1.5 rounded-lg text-xs font-extrabold transition">Arbre</button>
          <button onclick="setDisplayLayout('live')" id="dl-live" class="px-3 py-1.5 rounded-lg text-xs font-extrabold transition">Live</button>
        </div>
        <button onclick="toggleFullscreen()" class="px-3 py-1.5 rounded-xl bg-brand-card border border-brand-border hover:border-brand-yellow text-xs font-bold">Plein Écran</button>
        <button onclick="exitPublicDisplay()" class="px-3 py-1.5 rounded-xl bg-brand-red/20 border border-brand-red/60 text-white text-xs font-extrabold hover:bg-brand-red transition">← Retour Admin</button>

        <!-- Logo 2: Electrobot Rumble Side Badge -->
        <div class="w-11 h-11 rounded-xl bg-white/95 border border-brand-yellow p-1 flex items-center justify-center shrink-0 overflow-hidden glow-yellow relative">
          <img id="pub-logo-event" src="./electrobot-logo.png" alt="ELECTROBOT RUMBLE" class="w-full h-full object-contain" />
          <button type="button" data-event-logo-trigger onclick="triggerEventLogoUpload()" title="Importer electrobot-logo.png"
            class="hidden w-full h-full text-[8px] font-black leading-tight text-brand-bg uppercase flex items-center justify-center text-center px-0.5">
            electrobot-logo.png
          </button>
        </div>
      </div>
    </header>

    <div id="pub-live-section"></div>
    <div id="pub-bracket-section" class="space-y-4"></div>
  </div>

  <!-- ===================================================================== -->
  <!-- APPLICATION LOGIC + FIREBASE REAL-TIME SYNC                           -->
  <!-- ===================================================================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    const MAX_TEAMS = 32;
    const DEFAULT_DURATION = 300; // 5:00 default
    const EXTRA_DURATION = 120;   // +2:00 prolongation
    const LOCAL_KEY_PREFIX = 'electrobot_v1_';
    const ROOM_KEY = 'electrobot_last_room';
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'electrobot-rumble-3rd';

    // Default inline SVG Logo 1: Club CE Emblem (Dark Slate & Crimson Red)
    const DEFAULT_CLUB_LOGO = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(`
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 160">
        <rect width="200" height="160" rx="24" fill="#12141A"/>
        <path d="M52 28 H150 L132 52 H72 L56 112 H102 L88 134 H28 L52 28 Z" fill="#1F2937" stroke="#F8FAFC" stroke-width="2"/>
        <path d="M98 58 H124 L106 112 H152 L140 134 H78 L98 58 Z" fill="#DC2626"/>
        <polygon points="134,76 168,76 158,104 124,104" fill="#1F2937" stroke="#F8FAFC" stroke-width="1.5"/>
      </svg>
    `);

    const DEFAULT_EVENT_LOGO = './electrobot-logo.png';

    let db = null;
    let auth = null;
    let user = null;
    let unsubRoom = null;
    let roomCode = '';
    let localTimerInterval = null;
    let pendingLogo = '';
    let displayLayout = 'split';
    let currentTab = 'teams';
    let lastPushTimestamp = 0;

    let syncChannel = null;
    try {
      if (typeof BroadcastChannel !== 'undefined') {
        syncChannel = new BroadcastChannel('electrobot_v1_sync');
        syncChannel.onmessage = (ev) => {
          if (ev.data && ev.data.room === roomCode) {
            loadLocalState();
            renderCurrentUI();
          }
        };
      }
    } catch (e) { syncChannel = null; }

    function createDefaultState() {
      return {
        teams: [],
        matches: [],
        bracketSize: 0,
        activeMatchId: null,
        timerDuration: DEFAULT_DURATION,
        timerSeconds: DEFAULT_DURATION,
        timerRunning: false,
        timerStartedAt: null,
        extraTimeActive: false,
        extraTimeAddedCount: 0,
        clubLogo: '',
        eventLogo: '',
        updatedAt: Date.now()
      };
    }

    let state = createDefaultState();

    // --- BRAND LOGOS ---
    function getClubLogo() { return state.clubLogo || DEFAULT_CLUB_LOGO; }
    function getEventLogo() { return state.eventLogo || DEFAULT_EVENT_LOGO; }

    window.triggerEventLogoUpload = function() {
      const input = document.getElementById('input-event-logo-override');
      if (input) {
        input.click();
        return;
      }
      switchTab('share');
    };

    function syncEventSlotFallback(img, broken) {
      if (!img) return;
      const trigger = img.parentElement?.querySelector('[data-event-logo-trigger]');
      if (broken) {
        img.classList.add('hidden');
        if (trigger) trigger.classList.remove('hidden');
      } else {
        img.classList.remove('hidden');
        if (trigger) trigger.classList.add('hidden');
      }
    }

    function applyBrandLogos() {
      const clubSrc = getClubLogo();
      const eventSrc = getEventLogo();
      ['hdr-logo-club', 'pub-logo-club', 'brand-preview-club'].forEach(id => {
        const el = document.getElementById(id); if (el) el.src = clubSrc;
      });
      ['hdr-logo-event', 'hdr-logo-event-m', 'pub-logo-event', 'brand-preview-event'].forEach(id => {
        const el = document.getElementById(id);
        if (el) {
          el.onload = () => syncEventSlotFallback(el, false);
          el.onerror = () => syncEventSlotFallback(el, true);
          el.src = eventSrc;
        }
      });
      document.querySelectorAll('[data-event-logo-state]').forEach(el => {
        const img = el.querySelector('img');
        const btn = el.querySelector('[data-event-logo-trigger]');
        if (!img) return;
        img.onload = () => {
          img.classList.remove('hidden');
          if (btn) btn.classList.add('hidden');
        };
        img.onerror = () => {
          img.classList.add('hidden');
          if (btn) btn.classList.remove('hidden');
        };
        img.src = eventSrc;
      });
    }

    window.handleBrandLogoUpload = function(e, kind) {
      const file = e.target.files?.[0];
      if (!file) return;
      compressLogoFile(file, 160, (dataUrl) => {
        if (!dataUrl) return showToast('Image invalide.', 'err');
        if (kind === 'club') state.clubLogo = dataUrl;
        else state.eventLogo = dataUrl;
        applyBrandLogos();
        persistState(true);
        showToast('Logo mis à jour & synchronisé !', 'ok');
      });
    };

    window.resetBrandLogo = function(kind) {
      if (kind === 'club') state.clubLogo = '';
      else state.eventLogo = '';
      applyBrandLogos();
      persistState(true);
      showToast('Logo officiel rétabli.', 'ok');
    };

    // --- SOUND ALERT AT 00:00 (Web Audio API) ---
    function playBuzzer() {
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtx) return;
        const ctx = new AudioCtx();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sawtooth';
        osc.frequency.setValueAtTime(440, ctx.currentTime);
        osc.frequency.linearRampToValueAtTime(220, ctx.currentTime + 0.65);
        gain.gain.setValueAtTime(0.18, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.7);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.72);
      } catch (e) {}
    }

    // --- ROOM CODE HELPERS ---
    function generateRoomCode() {
      const n = Math.floor(100000 + Math.random() * 900000);
      return 'ROBO-' + n;
    }

    function getUrlParam(name) {
      try { return new URLSearchParams(window.location.search).get(name); }
      catch (e) { return null; }
    }

    function sanitizeRoomCode(raw) {
      return String(raw || '').trim().toUpperCase().replace(/[^A-Z0-9_-]/g, '').slice(0, 16);
    }

    function initRoomCode() {
      const fromUrl = getUrlParam('room');
      if (fromUrl) {
        roomCode = sanitizeRoomCode(fromUrl) || generateRoomCode();
      } else {
        try { roomCode = localStorage.getItem(ROOM_KEY) || generateRoomCode(); }
        catch (e) { roomCode = generateRoomCode(); }
      }
      try { localStorage.setItem(ROOM_KEY, roomCode); } catch (e) {}
      updateRoomUI();
    }

    function getDisplayUrl() {
      const base = window.location.href.split('?')[0].split('#')[0];
      return `${base}?mode=display&room=${encodeURIComponent(roomCode)}`;
    }

    function updateRoomUI() {
      ['pub-room-code', 'share-room-code'].forEach(id => {
        const el = document.getElementById(id); if (el) el.textContent = roomCode;
      });
      ['hdr-room-input', 'share-room-input', 'pub-room-input'].forEach(id => {
        const el = document.getElementById(id); if (el && document.activeElement !== el) el.value = roomCode;
      });
      const url = getDisplayUrl();
      const u = document.getElementById('share-url-text');
      const qr = document.getElementById('share-qr-img');
      if (u) u.textContent = url;
      if (qr) qr.src = `https://api.qrserver.com/v1/create-qr-code/?size=160x160&data=${encodeURIComponent(url)}`;
    }

    window.handleQuickJoin = function(e, inputId) {
      e.preventDefault();
      const inp = document.getElementById(inputId);
      const val = sanitizeRoomCode(inp?.value);
      if (!val) return showToast('Entrez un code valide (ex: ROBO-424022).', 'err');
      roomCode = val;
      try { localStorage.setItem(ROOM_KEY, roomCode); } catch (err) {}
      updateRoomUI();
      if (!loadLocalState()) state = createDefaultState();
      applyBrandLogos();
      if (db && user) subscribeToRoom();
      renderCurrentUI();
      showToast('Connecté à la salle : ' + roomCode, 'ok');
    };

    // --- SYNC STATUS ---
    function setSyncStatus(mode, text) {
      ['sync-label', 'pub-sync-badge'].forEach(id => {
        const el = document.getElementById(id); if (el) el.textContent = text;
      });
      const dotClass = 'w-2 h-2 rounded-full ' + (
        mode === 'online' ? 'bg-brand-green pulse-live' :
        mode === 'syncing' ? 'bg-brand-yellow pulse-live' : 'bg-brand-red'
      );
      const dot = document.getElementById('sync-dot');
      if (dot) dot.className = dotClass;
    }

    // --- LOCAL STORAGE ---
    function saveLocalState() {
      try { localStorage.setItem(LOCAL_KEY_PREFIX + roomCode, JSON.stringify(state)); } catch (e) {}
      try { if (syncChannel) syncChannel.postMessage({ room: roomCode, t: Date.now() }); } catch (e) {}
    }

    function loadLocalState() {
      try {
        const raw = localStorage.getItem(LOCAL_KEY_PREFIX + roomCode);
        if (!raw) return false;
        const parsed = JSON.parse(raw);
        if (parsed && Array.isArray(parsed.teams) && Array.isArray(parsed.matches)) {
          state = Object.assign(createDefaultState(), parsed);
          return true;
        }
      } catch (e) {}
      return false;
    }

    // --- FIREBASE ---
    async function initFirebase() {
      try {
        if (typeof __firebase_config === 'undefined' || !__firebase_config) {
          setSyncStatus('offline', 'Local (Hors-ligne)');
          return;
        }
        const firebaseConfig = JSON.parse(__firebase_config);
        const app = initializeApp(firebaseConfig);
        auth = getAuth(app);
        db = getFirestore(app);
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
        user = auth.currentUser;
        if (!user) return setSyncStatus('offline', 'Local');
        subscribeToRoom();
      } catch (err) {
        setSyncStatus('offline', 'Local (Hors-ligne)');
      }
    }

    function getRoomDocRef() {
      return doc(db, 'artifacts', appId, 'public', 'data', 'electrobot_rooms', roomCode);
    }

    function subscribeToRoom() {
      if (!db || !user) return;
      if (unsubRoom) { try { unsubRoom(); } catch (e) {} }
      setSyncStatus('syncing', 'Sync...');
      try {
        unsubRoom = onSnapshot(getRoomDocRef(), (snap) => {
          setSyncStatus('online', 'En ligne');
          if (snap.exists()) {
            const data = snap.data();
            if (data && data.payload) {
              try {
                const remote = JSON.parse(data.payload);
                if (remote && (remote.updatedAt || 0) >= lastPushTimestamp) {
                  state = Object.assign(createDefaultState(), remote);
                  saveLocalState();
                  applyBrandLogos();
                  renderCurrentUI();
                }
              } catch (e) {}
            }
          }
        }, () => setSyncStatus('offline', 'Local (Hors-ligne)'));
      } catch (e) { setSyncStatus('offline', 'Local'); }
    }

    async function persistState(pushRemote = true) {
      state.updatedAt = Date.now();
      saveLocalState();
      if (!pushRemote || !db || !user) return;
      lastPushTimestamp = state.updatedAt;
      try {
        setSyncStatus('syncing', 'Sync...');
        await setDoc(getRoomDocRef(), { payload: JSON.stringify(state), updatedAt: state.updatedAt });
        setSyncStatus('online', 'En ligne');
      } catch (e) {
        setSyncStatus('offline', 'Local (Hors-ligne)');
      }
    }

    // --- UTILITIES ---
    function esc(str) {
      return String(str || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#39;');
    }

    function showToast(msg, type = 'info') {
      const c = document.getElementById('toast-container');
      if (!c) return;
      const el = document.createElement('div');
      const colors = type === 'err' ? 'border-brand-red text-red-200' : type === 'ok' ? 'border-brand-yellow text-yellow-100' : 'border-brand-border text-white';
      el.className = `pointer-events-auto px-4 py-2.5 rounded-xl bg-brand-panel/95 border text-xs font-extrabold shadow-xl ${colors}`;
      el.textContent = msg;
      c.appendChild(el);
      setTimeout(() => el.remove(), 3000);
    }

    function makeAvatarSvg(name, color = '#DC2626') {
      const initials = (name || 'ER').trim().split(/\s+/).slice(0, 2).map(w => w[0] || '').join('').toUpperCase() || 'ER';
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 80 80"><rect width="80" height="80" rx="16" fill="#090A0D"/><rect x="4" y="4" width="72" height="72" rx="13" fill="none" stroke="${color}" stroke-width="4"/><text x="40" y="49" font-family="Inter,Arial,sans-serif" font-size="26" font-weight="900" fill="${color}" text-anchor="middle">${esc(initials)}</text></svg>`;
      return 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
    }

    function compressLogoFile(file, size, cb) {
      try {
        const reader = new FileReader();
        reader.onload = (ev) => {
          const img = new Image();
          img.onload = () => {
            try {
              const canvas = document.createElement('canvas');
              canvas.width = size; canvas.height = size;
              const ctx = canvas.getContext('2d');
              ctx.clearRect(0, 0, size, size);
              const ratio = Math.min(size / img.width, size / img.height);
              const w = img.width * ratio, h = img.height * ratio;
              ctx.drawImage(img, (size - w) / 2, (size - h) / 2, w, h);
              let out = canvas.toDataURL('image/webp', 0.78);
              if (!out.startsWith('data:image/webp')) out = canvas.toDataURL('image/png');
              cb(out);
            } catch (e) { cb(''); }
          };
          img.onerror = () => cb('');
          img.src = ev.target.result;
        };
        reader.onerror = () => cb('');
        reader.readAsDataURL(file);
      } catch (e) { cb(''); }
    }

    function getTeam(id) { return id ? state.teams.find(t => t.id === id) || null : null; }
    function getActiveMatch() { return state.activeMatchId ? state.matches.find(m => m.id === state.activeMatchId) || null : null; }

    function formatTime(sec) {
      const s = Math.max(0, Math.floor(sec));
      return String(Math.floor(s / 60)).padStart(2, '0') + ':' + String(s % 60).padStart(2, '0');
    }

    function getCurrentTimerSeconds() {
      if (!state.timerRunning || !state.timerStartedAt) return state.timerSeconds;
      const elapsed = Math.floor((Date.now() - state.timerStartedAt) / 1000);
      return Math.max(0, state.timerSeconds - elapsed);
    }

    function ensureTimerTick() {
      if (localTimerInterval) return;
      localTimerInterval = setInterval(() => {
        if (state.timerRunning) {
          const sec = getCurrentTimerSeconds();
          const a = document.getElementById('arena-timer-display');
          const p = document.getElementById('pub-timer-display');
          if (a) a.textContent = formatTime(sec);
          if (p) p.textContent = formatTime(sec);
          if (sec === 0) {
            state.timerSeconds = 0;
            state.timerRunning = false;
            state.timerStartedAt = null;
            playBuzzer();
            persistState(true);
            showToast('⏰ Temps écoulé (00:00) !', 'err');
            renderCurrentUI();
          }
        }
      }, 250);
    }

    // --- NAVIGATION & DISPLAY ---
    window.switchTab = function(tab) {
      currentTab = tab;
      document.querySelectorAll('.tab-section').forEach(el => el.classList.add('hidden'));
      const target = document.getElementById('tab-' + tab);
      if (target) target.classList.remove('hidden');

      document.querySelectorAll('.nav-tab').forEach(btn => {
        const active = btn.dataset.tab === tab;
        btn.className = 'nav-tab py-3 px-2 rounded-xl border text-xs lg:text-sm font-extrabold transition ' +
          (active ? 'bg-brand-red border-brand-red text-white glow-red' : 'bg-brand-panel border-brand-border text-slate-400 hover:text-white hover:border-brand-yellow/50');
      });
      document.querySelectorAll('.nav-tab-m').forEach(btn => {
        const active = btn.dataset.tab === tab;
        btn.className = 'nav-tab-m py-2 rounded-xl text-[10px] font-extrabold flex flex-col items-center gap-0.5 ' +
          (active ? 'bg-brand-red text-white border border-brand-yellow/60' : 'text-slate-400');
      });
      renderCurrentUI();
    };

    window.openPublicDisplayWindow = function() {
      document.body.classList.add('display-mode');
      setDisplayLayout(displayLayout);
      applyBrandLogos();
      renderPublicDisplay();
    };

    window.exitPublicDisplay = function() {
      document.body.classList.remove('display-mode');
      try {
        const clean = window.location.href.split('?')[0].split('#')[0];
        if (window.history && window.history.replaceState) window.history.replaceState({}, '', clean);
      } catch (e) {}
      switchTab(currentTab);
    };

    window.setDisplayLayout = function(mode) {
      displayLayout = mode;
      ['split', 'bracket', 'live'].forEach(m => {
        const btn = document.getElementById('dl-' + m);
        if (btn) btn.className = 'px-3 py-1.5 rounded-lg text-xs font-extrabold transition ' + (m === mode ? 'bg-brand-yellow text-brand-bg' : 'text-slate-400 hover:text-white');
      });
      const liveSec = document.getElementById('pub-live-section');
      const brkSec = document.getElementById('pub-bracket-section');
      if (liveSec) liveSec.classList.toggle('hidden', mode === 'bracket');
      if (brkSec) brkSec.classList.toggle('hidden', mode === 'live');
    };

    window.toggleFullscreen = function() {
      try {
        if (!document.fullscreenElement) document.documentElement.requestFullscreen();
        else document.exitFullscreen();
      } catch (e) {}
    };

    window.copyDisplayUrl = function() {
      const url = getDisplayUrl();
      const fallback = () => {
        try {
          const ta = document.createElement('textarea');
          ta.value = url;
          ta.style.position = 'fixed';
          ta.style.opacity = '0';
          document.body.appendChild(ta);
          ta.select();
          document.execCommand('copy');
          ta.remove();
          showToast('Lien copié !', 'ok');
        } catch (e) { showToast('Copiez le Code de Salle manuellement.', 'err'); }
      };
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(url).then(() => showToast('Lien copié !', 'ok')).catch(fallback);
      } else {
        fallback();
      }
    };

    window.closeModal = function() { document.getElementById('modal-root').innerHTML = ''; };

    window.confirmResetModal = function() {
      document.getElementById('modal-root').innerHTML = `
        <div class="fixed inset-0 bg-black/80 backdrop-blur-sm z-[9000] flex items-center justify-center p-4">
          <div class="bg-brand-panel border border-brand-red/70 rounded-2xl p-5 w-full max-w-sm space-y-4">
            <h3 class="text-lg font-black text-brand-yellow">Réinitialiser le tournoi ?</h3>
            <p class="text-xs text-slate-300">Toutes les équipes, logos, scores et l'arbre seront effacés pour la salle <strong>${esc(roomCode)}</strong>.</p>
            <div class="flex gap-2 justify-end">
              <button onclick="closeModal()" class="px-4 py-2 rounded-xl bg-brand-card text-xs font-bold">Annuler</button>
              <button onclick="executeReset()" class="px-4 py-2 rounded-xl bg-brand-red text-white text-xs font-black">Oui, Réinitialiser</button>
            </div>
          </div>
        </div>`;
    };

    window.executeReset = function() {
      const keepClub = state.clubLogo;
      const keepEvent = state.eventLogo;
      state = createDefaultState();
      state.clubLogo = keepClub;
      state.eventLogo = keepEvent;
      persistState(true);
      closeModal();
      renderCurrentUI();
      showToast('Tournoi réinitialisé.', 'ok');
    };

    // --- TAB 1: TEAMS ---
    window.handleNewLogoSelect = function(e) {
      const file = e.target.files?.[0];
      if (!file) return;
      compressLogoFile(file, 96, (dataUrl) => {
        if (!dataUrl) return showToast('Image invalide.', 'err');
        pendingLogo = dataUrl;
        document.getElementById('new-logo-img').src = dataUrl;
        document.getElementById('new-logo-preview').classList.remove('hidden');
      });
    };

    window.clearPendingLogo = function() {
      pendingLogo = '';
      const f = document.getElementById('input-team-logo');
      if (f) f.value = '';
      document.getElementById('new-logo-preview').classList.add('hidden');
    };

    window.handleAddTeam = function(e) {
      e.preventDefault();
      if (state.teams.length >= MAX_TEAMS) return showToast('Limite de 32 équipes atteinte !', 'err');
      const inp = document.getElementById('input-team-name');
      const name = (inp.value || '').trim();
      if (!name) return;
      const palette = ['#DC2626', '#FACC15', '#E11D48', '#F8FAFC', '#EAB308'];
      state.teams.push({
        id: 't_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
        name,
        logo: pendingLogo || makeAvatarSvg(name, palette[state.teams.length % palette.length]),
        wins: 0, losses: 0, redCardMatches: 0
      });
      inp.value = '';
      clearPendingLogo();
      persistState(true);
      renderTeams();
      showToast('Équipe ajoutée : ' + name, 'ok');
    };

    window.addTestTeams = function(target) {
      const palette = ['#DC2626', '#FACC15', '#E11D48', '#F8FAFC', '#EAB308'];
      const p = ['IRON', 'VOLT', 'RED', 'APEX', 'TITAN', 'SPARK', 'NOVA', 'MECHA'];
      const s = ['VIPERS', 'CORE', 'BOTS', 'REX', 'GUARD', 'BLADE', 'FURY', 'PRIME'];
      let added = 0;
      const cap = Math.min(target, MAX_TEAMS);
      for (let i = 0; i < cap && state.teams.length < MAX_TEAMS; i++) {
        const name = `${p[i % p.length]} ${s[Math.floor(i / p.length) % s.length]} ${i + 1}`;
        if (!state.teams.some(t => t.name === name)) {
          state.teams.push({
            id: `ts_${i}_${Date.now()}_${Math.random().toString(36).slice(2, 5)}`,
            name, logo: makeAvatarSvg(name, palette[i % palette.length]),
            wins: 0, losses: 0, redCardMatches: 0
          });
          added++;
        }
      }
      persistState(true);
      renderTeams();
      showToast(`${added} équipe(s) test ajoutée(s) !`, 'ok');
    };

    window.toggleRedCard = function(teamId) {
      const t = getTeam(teamId);
      if (!t) return;
      t.redCardMatches = t.redCardMatches > 0 ? 0 : 3;
      persistState(true);
      renderCurrentUI();
      showToast(t.redCardMatches > 0 ? `🟥 Carte Rouge (3 matchs) → ${t.name}` : `Carte Rouge retirée → ${t.name}`, t.redCardMatches > 0 ? 'err' : 'ok');
    };

    window.removeTeam = function(teamId) {
      state.teams = state.teams.filter(t => t.id !== teamId);
      persistState(true);
      renderTeams();
    };

    function renderTeams() {
      const badge = document.getElementById('teams-count-badge');
      if (badge) badge.textContent = `${state.teams.length} / ${MAX_TEAMS} équipes`;
      const grid = document.getElementById('teams-grid');
      if (!grid) return;
      if (state.teams.length === 0) {
        grid.innerHTML = `<div class="col-span-full text-center py-10 border border-dashed border-brand-border rounded-xl text-slate-400 text-sm">Aucune équipe. Ajoutez-en ci-dessus ou cliquez sur <strong>+ 8 Test</strong>.</div>`;
        return;
      }
      grid.innerHTML = state.teams.map(t => `
        <div class="bg-brand-card border ${t.redCardMatches > 0 ? 'border-brand-red glow-red' : 'border-brand-border'} rounded-xl p-3 flex flex-col gap-2.5">
          <div class="flex items-center gap-3">
            <img src="${t.logo}" alt="${esc(t.name)}" class="w-12 h-12 rounded-xl object-cover bg-brand-bg border border-brand-border shrink-0" />
            <div class="min-w-0 flex-1">
              <div class="font-extrabold text-sm truncate">${esc(t.name)}</div>
              <div class="flex items-center gap-2 mt-0.5 text-[11px] font-bold text-slate-400">
                <span class="text-brand-yellow">${t.wins}V</span>
                <span class="text-red-400">${t.losses}D</span>
                ${t.redCardMatches > 0 ? `<span class="px-1.5 py-0.5 rounded bg-brand-red text-white text-[10px] font-black">🟥 ${t.redCardMatches}m</span>` : ''}
              </div>
            </div>
          </div>
          <div class="flex gap-1.5">
            <button onclick="toggleRedCard('${t.id}')" class="flex-1 py-1.5 rounded-lg text-[11px] font-extrabold border ${t.redCardMatches > 0 ? 'bg-brand-red text-white border-brand-red' : 'bg-brand-yellow/15 border-brand-yellow/50 text-brand-yellow'}">
              ${t.redCardMatches > 0 ? 'Retirer 🟥' : '🟥 Carte Rouge'}
            </button>
            <button onclick="removeTeam('${t.id}')" class="px-2.5 py-1.5 rounded-lg bg-brand-bg border border-brand-border text-slate-400 hover:text-red-400 text-[11px] font-bold">✕</button>
          </div>
        </div>`).join('');
    }

    // --- TAB 2: DOUBLE ELIMINATION ---
    function shuffle(arr) {
      const a = arr.slice();
      for (let i = a.length - 1; i > 0; i--) { const j = Math.floor(Math.random() * (i + 1)); [a[i], a[j]] = [a[j], a[i]]; }
      return a;
    }

    function wbRoundLabel(rIdx, totalWbRounds) {
      const rem = totalWbRounds - rIdx;
      if (rem === 1) return 'Finale Principal';
      if (rem === 2) return 'Demi-finales';
      if (rem === 3) return 'Quarts';
      if (rem === 4) return '8e de finale';
      return 'Tour 1 (16e)';
    }

    window.startAnimatedDraw = function() {
      if (state.teams.length < 2) return showToast('Ajoutez au moins 2 équipes.', 'err');
      const banner = document.getElementById('shuffle-banner');
      const names = document.getElementById('shuffle-names');
      banner.classList.remove('hidden');
      let ticks = 0;
      const iv = setInterval(() => {
        const a = state.teams[Math.floor(Math.random() * state.teams.length)];
        const b = state.teams[Math.floor(Math.random() * state.teams.length)];
        names.textContent = `${a.name}  VS  ${b.name}`;
        if (++ticks >= 10) { clearInterval(iv); banner.classList.add('hidden'); generateDoubleElimination(state.teams); }
      }, 80);
    };

    function generateDoubleElimination(pool) {
      let size = 4;
      while (size < pool.length && size < 32) size *= 2;
      const wbRounds = Math.log2(size);
      const shuffled = shuffle(pool);
      while (shuffled.length < size) shuffled.push(null);
      state.teams.forEach(t => { t.wins = 0; t.losses = 0; });

      const matches = [];
      const mkMatch = (id, bracket, roundIndex, matchIndex, label) => ({
        id, bracket, roundIndex, matchIndex, label,
        teamAId: null, teamBId: null, winnerId: null, loserId: null,
        status: 'upcoming', isBye: false,
        nextWinMatchId: null, nextWinSlot: null, nextLoseMatchId: null, nextLoseSlot: null,
        rounds: { r1: { a: 0, b: 0 }, r2: { a: 0, b: 0 }, r3: { a: 0, b: 0 } }
      });

      for (let r = 0; r < wbRounds; r++) {
        const count = size / Math.pow(2, r + 1);
        for (let m = 0; m < count; m++) {
          const match = mkMatch(`wb_r${r}_m${m}`, 'winners', r, m, `${wbRoundLabel(r, wbRounds)}${count > 1 ? ' #' + (m + 1) : ''}`);
          if (r < wbRounds - 1) { match.nextWinMatchId = `wb_r${r + 1}_m${Math.floor(m / 2)}`; match.nextWinSlot = m % 2 === 0 ? 'A' : 'B'; }
          else { match.nextWinMatchId = 'gf_0'; match.nextWinSlot = 'A'; }
          matches.push(match);
        }
      }

      const lbRounds = 2 * (wbRounds - 1);
      for (let lr = 0; lr < lbRounds; lr++) {
        const count = Math.pow(2, Math.floor((lbRounds - 1 - lr) / 2));
        for (let m = 0; m < count; m++) {
          const match = mkMatch(`lb_r${lr}_m${m}`, 'losers', lr, m, `2e Chance T${lr + 1}${count > 1 ? ' #' + (m + 1) : ''}`);
          if (lr < lbRounds - 1) {
            if (lr % 2 === 0) { match.nextWinMatchId = `lb_r${lr + 1}_m${m}`; match.nextWinSlot = 'A'; }
            else { match.nextWinMatchId = `lb_r${lr + 1}_m${Math.floor(m / 2)}`; match.nextWinSlot = m % 2 === 0 ? 'A' : 'B'; }
          } else { match.nextWinMatchId = 'gf_0'; match.nextWinSlot = 'B'; }
          matches.push(match);
        }
      }

      matches.push(mkMatch('gf_0', 'grand', 0, 0, 'GRANDE FINALE'));

      const wbR0 = matches.filter(m => m.bracket === 'winners' && m.roundIndex === 0);
      wbR0.forEach((m, idx) => { m.nextLoseMatchId = `lb_r0_m${Math.floor(idx / 2)}`; m.nextLoseSlot = idx % 2 === 0 ? 'A' : 'B'; });
      for (let r = 1; r < wbRounds; r++) {
        const wbR = matches.filter(m => m.bracket === 'winners' && m.roundIndex === r);
        const targetLr = 2 * r - 1;
        wbR.forEach((m, idx) => { m.nextLoseMatchId = `lb_r${targetLr}_m${idx}`; m.nextLoseSlot = 'B'; });
      }

      wbR0.forEach((m, idx) => { m.teamAId = shuffled[idx * 2]?.id || null; m.teamBId = shuffled[idx * 2 + 1]?.id || null; });
      resolveAutoByes(matches);

      state.bracketSize = size;
      state.matches = matches;
      state.activeMatchId = null;
      state.timerSeconds = state.timerDuration;
      state.timerRunning = false;
      state.timerStartedAt = null;
      state.extraTimeActive = false;
      state.extraTimeAddedCount = 0;
      persistState(true);
      renderDrawMatches();
      showToast(`Arbre Double Élimination (${size} places) généré !`, 'ok');
    }

    function assignSlot(matches, matchId, slot, teamId) {
      if (!matchId || !teamId) return;
      const target = matches.find(m => m.id === matchId);
      if (!target) return;
      if (slot === 'A') target.teamAId = teamId; else target.teamBId = teamId;
    }

    function resolveAutoByes(matches) {
      matches.forEach(m => {
        if (m.status === 'finished' || m.bracket !== 'winners' || m.roundIndex !== 0) return;
        if (m.teamAId && !m.teamBId) { m.status = 'finished'; m.isBye = true; m.winnerId = m.teamAId; assignSlot(matches, m.nextWinMatchId, m.nextWinSlot, m.teamAId); }
        else if (!m.teamAId && m.teamBId) { m.status = 'finished'; m.isBye = true; m.winnerId = m.teamBId; assignSlot(matches, m.nextWinMatchId, m.nextWinSlot, m.teamBId); }
        else if (!m.teamAId && !m.teamBId) { m.status = 'finished'; m.isBye = true; }
      });
    }

    function renderDrawMatches() {
      const grid = document.getElementById('draw-matches-grid');
      if (!grid) return;
      const ready = state.matches.filter(m => m.teamAId && m.teamBId && m.status !== 'finished');
      if (!ready.length) {
        grid.innerHTML = `<div class="col-span-full text-center py-10 border border-dashed border-brand-border rounded-xl text-slate-400 text-sm">Cliquez sur <strong>Mélanger & Générer l'Arbre</strong> pour créer les combats 1v1.</div>`;
        return;
      }
      grid.innerHTML = ready.map(m => {
        const a = getTeam(m.teamAId), b = getTeam(m.teamBId);
        const isLive = state.activeMatchId === m.id;
        const tagClass = m.bracket === 'grand' ? 'bg-brand-green/15 text-brand-green border-brand-green/40' :
                         m.bracket === 'losers' ? 'bg-brand-yellow/15 text-brand-yellow border-brand-yellow/40' :
                         'bg-brand-red/15 text-red-400 border-brand-red/40';
        return `
          <div class="bg-brand-card border ${isLive ? 'border-brand-yellow glow-yellow' : 'border-brand-border'} rounded-xl p-3.5 flex flex-col gap-3">
            <div class="flex items-center justify-between">
              <span class="px-2 py-0.5 rounded-full border text-[10px] font-black ${tagClass}">${esc(m.label)}</span>
              ${isLive ? '<span class="text-[10px] font-black text-brand-yellow pulse-live">● EN DIRECT</span>' : ''}
            </div>
            <div class="grid grid-cols-[1fr_auto_1fr] items-center gap-2 text-center">
              <div class="flex flex-col items-center gap-1 min-w-0">
                <img src="${a?.logo || ''}" class="w-10 h-10 rounded-lg object-cover bg-brand-bg border border-brand-red/40" />
                <div class="font-extrabold text-xs truncate w-full">${esc(a?.name || '?')}</div>
                ${a?.redCardMatches > 0 ? `<span class="px-1.5 py-0.5 rounded bg-brand-red text-white text-[9px] font-black">🟥 ${a.redCardMatches}m</span>` : ''}
              </div>
              <div class="font-black text-brand-yellow text-sm">VS</div>
              <div class="flex flex-col items-center gap-1 min-w-0">
                <img src="${b?.logo || ''}" class="w-10 h-10 rounded-lg object-cover bg-brand-bg border border-brand-yellow/40" />
                <div class="font-extrabold text-xs truncate w-full">${esc(b?.name || '?')}</div>
                ${b?.redCardMatches > 0 ? `<span class="px-1.5 py-0.5 rounded bg-brand-red text-white text-[9px] font-black">🟥 ${b.redCardMatches}m</span>` : ''}
              </div>
            </div>
            <button onclick="selectMatch('${m.id}')" class="w-full py-2.5 rounded-xl bg-gradient-to-r from-brand-red to-brand-rose text-white font-black text-xs active:scale-95 transition">
              Lancer dans l'Arène Live
            </button>
          </div>`;
      }).join('');
    }

    // --- TAB 3: LIVE ARENA & 5+2 MIN TIMER ---
    function computeMatchResult(m) {
      const r1w = m.rounds.r1.a > m.rounds.r1.b ? 'A' : m.rounds.r1.b > m.rounds.r1.a ? 'B' : 'D';
      const r2w = m.rounds.r2.a > m.rounds.r2.b ? 'A' : m.rounds.r2.b > m.rounds.r2.a ? 'B' : 'D';
      let winsA = (r1w === 'A' ? 1 : 0) + (r2w === 'A' ? 1 : 0);
      let winsB = (r1w === 'B' ? 1 : 0) + (r2w === 'B' ? 1 : 0);
      const needR3 = (winsA === winsB);
      let r3w = 'D';
      if (needR3) {
        r3w = m.rounds.r3.a > m.rounds.r3.b ? 'A' : m.rounds.r3.b > m.rounds.r3.a ? 'B' : 'D';
        if (r3w === 'A') winsA++;
        if (r3w === 'B') winsB++;
      }
      return { r1w, r2w, r3w, needR3, winsA, winsB, winnerSide: winsA > winsB ? 'A' : winsB > winsA ? 'B' : null };
    }

    window.selectMatch = function(matchId) {
      const m = state.matches.find(x => x.id === matchId);
      if (!m || !m.teamAId || !m.teamBId || m.status === 'finished') return;
      state.activeMatchId = matchId;
      m.status = 'live';
      state.timerSeconds = state.timerDuration || DEFAULT_DURATION;
      state.timerRunning = false;
      state.timerStartedAt = null;
      state.extraTimeActive = false;
      state.extraTimeAddedCount = 0;
      persistState(true);
      switchTab('arena');
    };

    window.adjustScore = function(rKey, side, delta) {
      const m = getActiveMatch();
      if (!m) return;
      m.rounds[rKey][side] = Math.max(0, (m.rounds[rKey][side] || 0) + delta);
      persistState(true);
      renderArena();
    };

    window.toggleTimer = function() {
      if (state.timerRunning) {
        state.timerSeconds = getCurrentTimerSeconds();
        state.timerRunning = false;
        state.timerStartedAt = null;
      } else {
        if (state.timerSeconds <= 0) state.timerSeconds = state.timerDuration || DEFAULT_DURATION;
        state.timerRunning = true;
        state.timerStartedAt = Date.now();
      }
      persistState(true);
      renderArena();
    };

    window.addExtraTwoMinutes = function() {
      if (state.timerRunning) {
        state.timerSeconds = getCurrentTimerSeconds() + EXTRA_DURATION;
        state.timerStartedAt = Date.now();
      } else {
        state.timerSeconds = Math.max(0, state.timerSeconds) + EXTRA_DURATION;
      }
      state.extraTimeActive = true;
      state.extraTimeAddedCount = (state.extraTimeAddedCount || 0) + 1;
      persistState(true);
      renderArena();
      showToast('+2:00 Prolongation ajoutée !', 'ok');
    };

    window.resetTimer = function() {
      state.timerRunning = false;
      state.timerStartedAt = null;
      state.timerSeconds = state.timerDuration || DEFAULT_DURATION;
      state.extraTimeActive = false;
      state.extraTimeAddedCount = 0;
      persistState(true);
      renderArena();
    };

    window.setTimerPreset = function(sec, isExtra = false) {
      state.timerDuration = sec;
      state.timerSeconds = sec;
      state.timerRunning = false;
      state.timerStartedAt = null;
      state.extraTimeActive = isExtra;
      state.extraTimeAddedCount = isExtra ? 1 : 0;
      persistState(true);
      renderArena();
    };

    window.applyCustomTimer = function(e) {
      e.preventDefault();
      const raw = (document.getElementById('custom-timer-input')?.value || '').trim();
      const parts = raw.split(':');
      if (parts.length !== 2) return showToast('Format attendu : MM:SS (ex: 05:00)', 'err');
      const mm = parseInt(parts[0], 10);
      const ss = parseInt(parts[1], 10);
      if (isNaN(mm) || isNaN(ss) || mm < 0 || ss < 0 || ss > 59 || (mm === 0 && ss === 0)) {
        return showToast('Durée invalide.', 'err');
      }
      setTimerPreset(mm * 60 + ss, false);
      showToast(`Chrono réglé sur ${formatTime(mm * 60 + ss)}`, 'ok');
    };

    window.finishActiveMatch = function() {
      const m = getActiveMatch();
      if (!m) return;
      const res = computeMatchResult(m);
      if (!res.winnerSide) return showToast('Égalité ! Départagez au Round 3 Décisif.', 'err');
      const tA = getTeam(m.teamAId), tB = getTeam(m.teamBId);
      const winner = res.winnerSide === 'A' ? tA : tB;
      const loser = res.winnerSide === 'A' ? tB : tA;

      m.status = 'finished'; m.winnerId = winner?.id || null; m.loserId = loser?.id || null;
      if (winner) winner.wins++;
      if (loser) loser.losses++;
      [tA, tB].forEach(t => { if (t && t.redCardMatches > 0) t.redCardMatches = Math.max(0, t.redCardMatches - 1); });
      assignSlot(state.matches, m.nextWinMatchId, m.nextWinSlot, m.winnerId);
      if (m.bracket === 'winners' && m.nextLoseMatchId) assignSlot(state.matches, m.nextLoseMatchId, m.nextLoseSlot, m.loserId);

      state.activeMatchId = null;
      state.timerRunning = false;
      state.timerStartedAt = null;
      state.timerSeconds = state.timerDuration;
      state.extraTimeActive = false;
      state.extraTimeAddedCount = 0;
      persistState(true);
      showToast(`Vainqueur : ${winner?.name || ''} !` + (m.bracket === 'winners' ? ` ${loser?.name || ''} → 2ème Chance.` : ''), 'ok');
      switchTab('bracket');
    };

    function renderArena() {
      const c = document.getElementById('arena-container');
      if (!c) return;
      const m = getActiveMatch();
      if (!m) {
        const ready = state.matches.filter(x => x.teamAId && x.teamBId && x.status !== 'finished');
        c.innerHTML = `
          <div class="bg-brand-panel border border-brand-border rounded-2xl p-6 text-center space-y-4">
            <div data-event-logo-state class="w-20 h-20 rounded-2xl bg-white p-1.5 mx-auto border border-brand-yellow flex items-center justify-center overflow-hidden">
              <img src="${esc(getEventLogo())}" alt="ELECTROBOT RUMBLE" class="w-full h-full object-contain" />
              <button type="button" data-event-logo-trigger onclick="triggerEventLogoUpload()" class="hidden text-[9px] font-black text-brand-bg uppercase leading-tight px-1">electrobot-logo.png</button>
            </div>
            <h2 class="text-lg font-black">Aucun match en direct</h2>
            <p class="text-xs text-slate-400">Choisissez un match prêt ci-dessous pour le contrôler depuis votre téléphone.</p>
            <div class="flex flex-wrap justify-center gap-2">
              ${ready.slice(0, 8).map(r => {
                const a = getTeam(r.teamAId), b = getTeam(r.teamBId);
                return `<button onclick="selectMatch('${r.id}')" class="px-3.5 py-2.5 rounded-xl bg-brand-red/15 border border-brand-red/60 text-white text-xs font-extrabold hover:bg-brand-red transition">${esc(a?.name || '?')} vs ${esc(b?.name || '?')}</button>`;
              }).join('') || `<button onclick="switchTab('draw')" class="px-5 py-2.5 rounded-xl bg-brand-red text-white font-black text-xs">Aller au Tirage au Sort</button>`}
            </div>
          </div>`;
        return;
      }

      const tA = getTeam(m.teamAId), tB = getTeam(m.teamBId);
      const res = computeMatchResult(m);
      const roundBadge = (code) => code === 'A' ? `<span class="text-[11px] font-black text-red-400">${esc(tA?.name)}</span>` :
                                   code === 'B' ? `<span class="text-[11px] font-black text-brand-yellow">${esc(tB?.name)}</span>` :
                                   `<span class="text-[11px] font-bold text-slate-400">Égalité</span>`;

      c.innerHTML = `
        <div class="bg-brand-panel border border-brand-border rounded-2xl p-3 sm:p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="px-3 py-1 rounded-full bg-brand-red/20 border border-brand-red/60 text-brand-yellow text-xs font-black">${esc(m.label)}</span>
            <div class="flex flex-wrap items-center gap-1.5">
              <button onclick="setTimerPreset(300,false)" class="px-2.5 py-1 rounded-lg bg-brand-bg border ${state.timerDuration===300 && !state.extraTimeActive ? 'border-brand-red text-white' : 'border-brand-border'} text-xs font-bold">5:00</button>
              <button onclick="setTimerPreset(420,true)" class="px-2.5 py-1 rounded-lg bg-brand-bg border ${state.timerDuration===420 ? 'border-brand-yellow text-brand-yellow' : 'border-brand-border'} text-xs font-bold">5+2 (7:00)</button>
              <button onclick="setTimerPreset(180,false)" class="px-2.5 py-1 rounded-lg bg-brand-bg border ${state.timerDuration===180 ? 'border-brand-red text-white' : 'border-brand-border'} text-xs font-bold">3:00</button>
              <button onclick="setTimerPreset(120,false)" class="px-2.5 py-1 rounded-lg bg-brand-bg border ${state.timerDuration===120 ? 'border-brand-red text-white' : 'border-brand-border'} text-xs font-bold">2:00</button>
              <form onsubmit="applyCustomTimer(event)" class="flex items-center gap-1">
                <input id="custom-timer-input" type="text" placeholder="MM:SS" class="w-16 px-2 py-1 rounded-lg bg-brand-bg border border-brand-border text-[11px] font-bold text-center outline-none focus:border-brand-yellow" />
                <button type="submit" class="px-2 py-1 rounded-lg bg-brand-card border border-brand-border text-[11px] font-bold">OK</button>
              </form>
            </div>
          </div>

          <!-- Big Touch Timer + +2 min Prolongation -->
          <div class="bg-brand-bg border ${state.extraTimeActive ? 'border-2 border-brand-yellow glow-yellow' : 'border-brand-border'} rounded-2xl py-3.5 px-4 flex flex-col items-center gap-2.5">
            ${state.extraTimeActive ? `<span class="px-3 py-0.5 rounded-full bg-brand-yellow text-brand-bg text-[10px] font-black uppercase tracking-wider">⏱ PROLONGATION +${state.extraTimeAddedCount * 2} MIN</span>` : ''}
            <div id="arena-timer-display" class="text-5xl sm:text-6xl font-black tracking-wider tabular ${state.extraTimeActive ? 'text-brand-yellow' : 'text-white'}">${formatTime(getCurrentTimerSeconds())}</div>
            <div class="flex flex-wrap justify-center gap-2">
              <button onclick="toggleTimer()" class="px-5 py-2.5 rounded-xl ${state.timerRunning ? 'bg-brand-yellow text-brand-bg' : 'bg-brand-red text-white'} font-black text-xs active:scale-95 transition">
                ${state.timerRunning ? 'Pause' : 'Démarrer'}
              </button>
              <button onclick="addExtraTwoMinutes()" class="px-4 py-2.5 rounded-xl bg-brand-yellow/15 border-2 border-brand-yellow text-brand-yellow font-black text-xs active:scale-95 transition">
                +2 min (Prolongation)
              </button>
              <button onclick="resetTimer()" class="px-4 py-2.5 rounded-xl bg-brand-card border border-brand-border text-xs font-bold">Reset</button>
            </div>
          </div>

          <!-- Teams Faceoff -->
          <div class="grid grid-cols-2 gap-2.5 sm:gap-4">
            <div class="bg-brand-bg border-2 border-brand-red/70 rounded-2xl p-3 flex flex-col items-center text-center gap-1.5">
              ${tA?.redCardMatches > 0 ? `<span class="px-2 py-0.5 rounded-full bg-brand-red text-white text-[10px] font-black">🟥 ${tA.redCardMatches}m</span>` : ''}
              <img src="${tA?.logo || ''}" class="w-14 h-14 sm:w-16 sm:h-16 rounded-xl object-cover bg-brand-card" />
              <div class="font-black text-xs sm:text-sm truncate w-full">${esc(tA?.name)}</div>
              <button onclick="toggleRedCard('${tA?.id}')" class="px-2.5 py-1 rounded-lg bg-brand-red/20 border border-brand-red/60 text-red-300 text-[10px] font-extrabold">
                ${tA?.redCardMatches > 0 ? 'Retirer 🟥' : '🟥 Carton'}
              </button>
            </div>
            <div class="bg-brand-bg border-2 border-brand-yellow/70 rounded-2xl p-3 flex flex-col items-center text-center gap-1.5">
              ${tB?.redCardMatches > 0 ? `<span class="px-2 py-0.5 rounded-full bg-brand-red text-white text-[10px] font-black">🟥 ${tB.redCardMatches}m</span>` : ''}
              <img src="${tB?.logo || ''}" class="w-14 h-14 sm:w-16 sm:h-16 rounded-xl object-cover bg-brand-card" />
              <div class="font-black text-xs sm:text-sm truncate w-full">${esc(tB?.name)}</div>
              <button onclick="toggleRedCard('${tB?.id}')" class="px-2.5 py-1 rounded-lg bg-brand-red/20 border border-brand-red/60 text-red-300 text-[10px] font-extrabold">
                ${tB?.redCardMatches > 0 ? 'Retirer 🟥' : '🟥 Carton'}
              </button>
            </div>
          </div>

          <!-- Round 1, Round 2, Automatic Round 3 -->
          <div class="space-y-3">
            ${['r1', 'r2', 'r3'].map((rk, i) => {
              const locked = rk === 'r3' && !res.needR3;
              const isR3Active = rk === 'r3' && res.needR3;
              const wCode = rk === 'r1' ? res.r1w : rk === 'r2' ? res.r2w : res.r3w;
              return `
                <div class="bg-brand-bg rounded-2xl p-3 border ${isR3Active ? 'border-2 border-brand-red glow-red' : 'border-brand-border'} ${locked ? 'opacity-40 pointer-events-none' : ''}">
                  <div class="flex items-center justify-between mb-2">
                    <span class="text-xs font-black ${isR3Active ? 'text-brand-yellow' : 'text-slate-200'}">
                      ${rk === 'r3' ? (res.needR3 ? '🔥 ROUND 3 DÉCISIF' : 'ROUND 3 (Si égalité)') : `ROUND ${i + 1}`}
                    </span>
                    ${!locked ? roundBadge(wCode) : ''}
                  </div>
                  <div class="grid grid-cols-[1fr_auto_1fr] items-center gap-2 text-center">
                    <div class="flex items-center justify-center gap-2">
                      <button onclick="adjustScore('${rk}','a',-1)" class="w-11 h-11 rounded-xl bg-brand-card border border-brand-border font-black text-lg active:scale-95">-</button>
                      <span class="text-2xl font-black tabular w-8 text-red-400">${m.rounds[rk].a}</span>
                      <button onclick="adjustScore('${rk}','a',1)" class="w-11 h-11 rounded-xl bg-brand-red text-white font-black text-lg active:scale-95">+</button>
                    </div>
                    <span class="text-slate-500 font-black text-xs">—</span>
                    <div class="flex items-center justify-center gap-2">
                      <button onclick="adjustScore('${rk}','b',-1)" class="w-11 h-11 rounded-xl bg-brand-card border border-brand-border font-black text-lg active:scale-95">-</button>
                      <span class="text-2xl font-black tabular w-8 text-brand-yellow">${m.rounds[rk].b}</span>
                      <button onclick="adjustScore('${rk}','b',1)" class="w-11 h-11 rounded-xl bg-brand-yellow text-brand-bg font-black text-lg active:scale-95">+</button>
                    </div>
                  </div>
                </div>`;
            }).join('')}
          </div>

          <button onclick="finishActiveMatch()" class="w-full py-4 rounded-2xl bg-gradient-to-r from-brand-green to-emerald-500 text-brand-bg font-black text-sm sm:text-base glow-green active:scale-95 transition">
            Valider & Terminer le Match
          </button>
        </div>`;
    }

    // --- ONE-SIDED BRACKET RENDERER ---
    function renderMatchNode(m, interactive) {
      const a = getTeam(m.teamAId), b = getTeam(m.teamBId);
      const isLive = state.activeMatchId === m.id;
      const playable = interactive && a && b && m.status !== 'finished';
      const border = isLive ? 'border-2 border-brand-yellow glow-yellow' : m.bracket === 'grand' ? 'border-brand-green/70' : m.bracket === 'losers' ? 'border-brand-yellow/40' : 'border-brand-border';
      const slot = (team, isA) => {
        const win = m.status === 'finished' && team && m.winnerId === team.id;
        const lose = m.status === 'finished' && team && m.winnerId && m.winnerId !== team.id;
        const pts = m.rounds.r1[isA ? 'a' : 'b'] + m.rounds.r2[isA ? 'a' : 'b'] + m.rounds.r3[isA ? 'a' : 'b'];
        return `
          <div class="flex items-center justify-between gap-1.5 px-2 py-1.5 text-[11px] ${win ? 'bg-brand-yellow/15 text-brand-yellow font-extrabold' : lose ? 'opacity-45' : ''}">
            <div class="flex items-center gap-1.5 min-w-0">
              ${team ? `<img src="${team.logo}" class="w-4 h-4 rounded object-cover bg-brand-bg shrink-0" />` : `<div class="w-4 h-4 rounded bg-brand-bg shrink-0"></div>`}
              <span class="truncate">${team ? esc(team.name) : (m.isBye ? 'BYE' : '---')}</span>
              ${team?.redCardMatches > 0 ? `<span class="text-[9px] shrink-0">🟥</span>` : ''}
            </div>
            <span class="font-black tabular ${win ? 'text-brand-yellow' : 'text-red-400'}">${team && (isLive || m.status === 'finished') ? pts : ''}</span>
          </div>`;
      };
      return `<div ${playable ? `onclick="selectMatch('${m.id}')"` : ''} class="bg-brand-card ${border} border rounded-xl overflow-hidden ${playable ? 'cursor-pointer hover:border-brand-red transition' : ''}">${slot(a, true)}<div class="h-px bg-brand-border/70"></div>${slot(b, false)}</div>`;
    }

    function renderBracketHTML(interactive) {
      if (!state.matches.length) {
        return `<div class="bg-brand-panel border border-dashed border-brand-border rounded-2xl p-10 text-center text-slate-400 text-sm">Aucun arbre généré. Allez dans <strong>2. Tirage & 2ème Chance</strong>.</div>`;
      }
      const wbMatches = state.matches.filter(m => m.bracket === 'winners');
      const lbMatches = state.matches.filter(m => m.bracket === 'losers');
      const gf = state.matches.find(m => m.bracket === 'grand');
      const wbMaxR = Math.max(...wbMatches.map(m => m.roundIndex));
      const lbMaxR = lbMatches.length ? Math.max(...lbMatches.map(m => m.roundIndex)) : -1;

      const buildCols = (list, maxR, labelFn) => {
        let html = '';
        for (let r = 0; r <= maxR; r++) {
          const col = list.filter(m => m.roundIndex === r).sort((a, b) => a.matchIndex - b.matchIndex);
          html += `<div class="min-w-[175px] flex-1 flex flex-col gap-2"><div class="text-[10px] font-black uppercase tracking-wider text-slate-400 text-center pb-1 border-b border-brand-border/60">${labelFn(r)}</div><div class="flex flex-col justify-around gap-2.5 flex-1">${col.map(m => renderMatchNode(m, interactive)).join('')}</div></div>`;
        }
        return html;
      };

      return `
        <div class="bg-brand-panel border border-brand-border rounded-2xl p-3 sm:p-4 space-y-2">
          <div class="flex items-center justify-between"><h3 class="text-xs sm:text-sm font-black text-red-400 uppercase tracking-wider">Tableau Principal (Winners)</h3><span class="text-[10px] font-bold text-slate-400">Gauche → Droite</span></div>
          <div class="bracket-scroll flex gap-3 overflow-x-auto pb-2">
            ${buildCols(wbMatches, wbMaxR, r => wbRoundLabel(r, wbMaxR + 1))}
            ${gf ? `<div class="min-w-[185px] flex flex-col gap-2"><div class="text-[10px] font-black uppercase tracking-wider text-brand-yellow text-center pb-1 border-b border-brand-yellow/40">GRANDE FINALE</div><div class="flex flex-col justify-center flex-1">${renderMatchNode(gf, interactive)}</div></div>` : ''}
          </div>
        </div>
        ${lbMatches.length ? `
          <div class="bg-brand-panel border border-brand-yellow/35 rounded-2xl p-3 sm:p-4 space-y-2">
            <div class="flex items-center justify-between"><h3 class="text-xs sm:text-sm font-black text-brand-yellow uppercase tracking-wider">Tableau Repêchage — 2ème Chance</h3><span class="text-[10px] font-bold text-brand-yellow/80">2ème défaite = Élimination</span></div>
            <div class="bracket-scroll flex gap-3 overflow-x-auto pb-2">${buildCols(lbMatches, lbMaxR, r => `2e Chance T${r + 1}`)}</div>
          </div>` : ''}`;
    }

    // --- PUBLIC DISPLAY RENDERER ---
    function renderPublicDisplay() {
      const liveSec = document.getElementById('pub-live-section');
      const brkSec = document.getElementById('pub-bracket-section');
      if (!liveSec || !brkSec) return;

      const m = getActiveMatch();
      if (!m) {
        const gf = state.matches.find(x => x.bracket === 'grand');
        const champ = gf && gf.status === 'finished' ? getTeam(gf.winnerId) : null;
        liveSec.innerHTML = champ ? `
          <div class="bg-brand-panel border-2 border-brand-yellow rounded-3xl p-8 text-center glow-yellow">
            <div class="inline-block px-4 py-1 rounded-full bg-brand-yellow/20 text-brand-yellow text-xs font-black mb-3">CHAMPION — ELECTROBOT RUMBLE 3RD EDITION</div>
            <img src="${champ.logo}" class="w-28 h-28 rounded-2xl object-cover mx-auto mb-3 border-2 border-brand-yellow" />
            <div class="text-3xl sm:text-5xl font-black text-brand-yellow">🏆 ${esc(champ.name)}</div>
          </div>` : `
          <div class="bg-brand-panel border border-dashed border-brand-border rounded-3xl p-8 text-center space-y-2">
            <div data-event-logo-state class="w-24 h-24 rounded-2xl bg-white p-1.5 mx-auto border border-brand-yellow flex items-center justify-center overflow-hidden">
              <img src="${esc(getEventLogo())}" alt="ELECTROBOT RUMBLE" class="w-full h-full object-contain" />
              <button type="button" data-event-logo-trigger onclick="triggerEventLogoUpload()" class="hidden text-[10px] font-black text-brand-bg uppercase leading-tight px-1">electrobot-logo.png</button>
            </div>
            <div class="text-lg sm:text-2xl font-black text-white">EN ATTENTE DU PROCHAIN MATCH</div>
            <p class="text-xs sm:text-sm text-slate-400">Lancez un match depuis votre téléphone (Salle : <strong class="text-brand-yellow">${esc(roomCode)}</strong>).</p>
          </div>`;
      } else {
        const tA = getTeam(m.teamAId), tB = getTeam(m.teamBId);
        const res = computeMatchResult(m);
        liveSec.innerHTML = `
          <div class="bg-gradient-to-b from-[#1B1F27] to-[#0E1015] border-2 ${state.extraTimeActive ? 'border-brand-yellow glow-yellow' : 'border-brand-red glow-red'} rounded-3xl p-4 sm:p-6">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
              <span class="px-3 py-1 rounded-full bg-brand-red/20 border border-brand-red/60 text-brand-yellow text-xs font-black uppercase">${esc(m.label)}</span>
              <div class="flex flex-col items-center">
                ${state.extraTimeActive ? `<span class="px-2.5 py-0.5 rounded-full bg-brand-yellow text-brand-bg text-[10px] font-black mb-1">PROLONGATION +${state.extraTimeAddedCount * 2} MIN</span>` : ''}
                <div id="pub-timer-display" class="text-4xl sm:text-6xl font-black tabular tracking-wider ${state.extraTimeActive ? 'text-brand-yellow' : 'text-white'}">${formatTime(getCurrentTimerSeconds())}</div>
              </div>
              <span class="px-3 py-1 rounded-full bg-brand-red text-white text-xs font-black inline-flex items-center gap-1.5"><span class="w-2 h-2 rounded-full bg-brand-yellow pulse-live"></span> LIVE</span>
            </div>

            <div class="grid grid-cols-[1fr_auto_1fr] items-center gap-3 sm:gap-8 text-center my-3">
              <div class="flex flex-col items-center gap-2">
                ${tA?.redCardMatches > 0 ? `<span class="px-3 py-0.5 rounded-full bg-brand-red text-white text-xs font-black glow-red">🟥 CARTE ROUGE (${tA.redCardMatches}m)</span>` : ''}
                <img src="${tA?.logo || ''}" class="w-20 h-20 sm:w-28 sm:h-28 rounded-2xl object-cover border-2 border-brand-red bg-brand-bg" />
                <div class="text-base sm:text-2xl font-black uppercase truncate max-w-full">${esc(tA?.name)}</div>
              </div>
              <div class="text-2xl sm:text-4xl font-black text-brand-yellow">VS</div>
              <div class="flex flex-col items-center gap-2">
                ${tB?.redCardMatches > 0 ? `<span class="px-3 py-0.5 rounded-full bg-brand-red text-white text-xs font-black glow-red">🟥 CARTE ROUGE (${tB.redCardMatches}m)</span>` : ''}
                <img src="${tB?.logo || ''}" class="w-20 h-20 sm:w-28 sm:h-28 rounded-2xl object-cover border-2 border-brand-yellow bg-brand-bg" />
                <div class="text-base sm:text-2xl font-black uppercase truncate max-w-full">${esc(tB?.name)}</div>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-${res.needR3 ? '3' : '2'} gap-2.5 mt-4">
              <div class="bg-brand-bg/90 border border-brand-border rounded-2xl px-4 py-2.5 flex items-center justify-between">
                <span class="text-xs font-black text-slate-400">ROUND 1</span>
                <span class="text-xl font-black tabular"><span class="text-red-400">${m.rounds.r1.a}</span> - <span class="text-brand-yellow">${m.rounds.r1.b}</span></span>
              </div>
              <div class="bg-brand-bg/90 border border-brand-border rounded-2xl px-4 py-2.5 flex items-center justify-between">
                <span class="text-xs font-black text-slate-400">ROUND 2</span>
                <span class="text-xl font-black tabular"><span class="text-red-400">${m.rounds.r2.a}</span> - <span class="text-brand-yellow">${m.rounds.r2.b}</span></span>
              </div>
              ${res.needR3 ? `
                <div class="bg-brand-red/20 border-2 border-brand-red rounded-2xl px-4 py-2.5 flex items-center justify-between glow-red">
                  <span class="text-xs font-black text-brand-yellow">ROUND 3 DÉCISIF</span>
                  <span class="text-xl font-black tabular text-white">${m.rounds.r3.a} - ${m.rounds.r3.b}</span>
                </div>` : ''}
            </div>
          </div>`;
      }
      brkSec.innerHTML = renderBracketHTML(false);
    }

    function renderCurrentUI() {
      applyBrandLogos();
      if (document.body.classList.contains('display-mode')) { renderPublicDisplay(); return; }
      if (currentTab === 'teams') renderTeams();
      if (currentTab === 'draw') renderDrawMatches();
      if (currentTab === 'arena') renderArena();
      if (currentTab === 'bracket') { const bc = document.getElementById('admin-bracket-container'); if (bc) bc.innerHTML = renderBracketHTML(true); }
      if (currentTab === 'share') updateRoomUI();
    }

    window.addEventListener('storage', (e) => {
      if (e.key === LOCAL_KEY_PREFIX + roomCode) { loadLocalState(); renderCurrentUI(); }
    });

    window.addEventListener('DOMContentLoaded', () => {
      initRoomCode();
      loadLocalState();
      applyBrandLogos();
      ensureTimerTick();
      if (getUrlParam('mode') === 'display') {
        document.body.classList.add('display-mode');
        setDisplayLayout('split');
        renderPublicDisplay();
      } else {
        document.body.classList.remove('display-mode');
        switchTab('teams');
      }
      initFirebase();
    });
  </script>
</body>
</html>
