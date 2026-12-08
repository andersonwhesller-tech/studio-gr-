<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Studio GR | Gabriela Rozario Trancista</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cormorant Garamond, Great Vibes (caligrafia da logo) & Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Great+Vibes&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
                        script: ['"Great Vibes"', 'cursive'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    colors: {
                        obsidian: {
                            DEFAULT: '#0E0D0C',
                            card: '#171513',
                            elevated: '#221F1C'
                        },
                        creme: '#FAF6F0',
                        areia: '#F1E8DC',
                        terracota: {
                            DEFAULT: '#B85D3B',
                            dark: '#9A482A',
                            light: '#D97C5A'
                        },
                        dourado: {
                            DEFAULT: '#C8A252',
                            light: '#E6C87D',
                            dark: '#9B7830'
                        },
                        cacau: {
                            DEFAULT: '#241912',
                            light: '#433024',
                            muted: '#6D5647'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #FAF6F0;
            color: #241912;
            overflow-x: hidden;
        }

        .braid-card-hover {
            transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.35s ease;
        }
        .braid-card-hover:hover {
            transform: translateY(-6px);
            box-shadow: 0 22px 40px -12px rgba(14, 13, 12, 0.16);
        }

        /* Acordeão de cuidados */
        .accordion-content {
            transition: max-height 0.35s ease-in-out, opacity 0.3s ease-in-out;
            max-height: 0;
            opacity: 0;
            overflow: hidden;
        }
        .accordion-item.active .accordion-content {
            max-height: 450px;
            opacity: 1;
        }
        .accordion-item.active .accordion-icon {
            transform: rotate(180deg);
        }

        /* Scrollbar elegante */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #171513;
        }
        ::-webkit-scrollbar-thumb {
            background: #C8A252;
            border-radius: 9999px;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-dourado selection:text-obsidian">

    <!-- ==================== HEADER ESCURO PREMIUM (COMBINANDO COM A LOGO) ==================== -->
    <header class="fixed top-0 left-0 right-0 z-40 bg-obsidian/95 backdrop-blur-md border-b border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <!-- Logo Fiel ao Studio GR -->
                <a href="#inicio" class="flex items-center gap-3 group">
                    <div class="bg-black border border-white/15 rounded-2xl px-3.5 py-1.5 flex flex-col items-center justify-center shadow-lg group-hover:border-dourado/50 transition-colors">
                        <div class="flex items-center gap-1 leading-none">
                            <span class="font-serif text-[10px] tracking-[0.22em] text-stone-300 uppercase -mt-2">STUDIO</span>
                            <span class="font-script text-2xl sm:text-3xl text-stone-100 leading-none">gr</span>
                            <svg class="w-4 h-4 text-stone-200 -ml-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                                <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                            </svg>
                        </div>
                        <span class="font-serif text-[11px] sm:text-xs font-semibold tracking-wide text-stone-200 -mt-1">Gabriela Rozario</span>
                    </div>
                </a>

                <!-- Links Desktop -->
                <nav class="hidden md:flex items-center space-x-7 text-sm font-medium text-stone-300">
                    <a href="#inicio" class="hover:text-dourado-light transition-colors">Início</a>
                    <a href="#catalogo" class="hover:text-dourado-light transition-colors">Catálogo & Preços</a>
                    <a href="#agenda" class="hover:text-dourado-light transition-colors flex items-center gap-1.5">
                        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                        <span>Agendar Horário</span>
                    </a>
                    <a href="#cuidados" class="hover:text-dourado-light transition-colors">Cuidados</a>
                </nav>

                <!-- Botões de Ação (Agendar + Área da Gabriela) -->
                <div class="flex items-center gap-2.5">
                    <button type="button" id="open-admin-btn" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-full bg-white/10 hover:bg-white/20 text-dourado-light text-xs font-semibold border border-dourado/30 transition-all" title="Painel exclusivo da Gabriela Rozario">
                        <i class="fa-solid fa-lock text-[11px]"></i>
                        <span class="hidden sm:inline">Área da Gabriela</span>
                        <span class="sm:hidden">Admin</span>
                    </button>

                    <a href="#agenda" class="hidden sm:inline-flex items-center gap-2 bg-dourado hover:bg-dourado-light text-obsidian text-xs sm:text-sm font-bold px-5 py-2.5 rounded-full shadow-lg shadow-dourado/20 transition-all">
                        <i class="fa-regular fa-calendar-check"></i>
                        <span>Marcar Horário</span>
                    </a>

                    <button id="mobile-menu-btn" aria-label="Menu" class="md:hidden p-2.5 rounded-xl text-stone-200 hover:bg-white/10">
                        <i class="fa-solid fa-bars text-lg"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Menu Mobile -->
        <div id="mobile-menu" class="hidden md:hidden bg-obsidian-card border-b border-white/10 px-4 pt-2 pb-5 space-y-2">
            <a href="#inicio" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-medium text-stone-200 hover:bg-white/10">Início</a>
            <a href="#catalogo" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-medium text-stone-200 hover:bg-white/10">Catálogo & Preços</a>
            <a href="#agenda" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-medium text-dourado-light hover:bg-white/10">Agendar Horário Online</a>
            <a href="#cuidados" class="mobile-link block px-4 py-2.5 rounded-xl text-sm font-medium text-stone-200 hover:bg-white/10">Guia de Cuidados</a>
        </div>
    </header>

    <!-- ==================== HERO SECTION (IDENTIDADE STUDIO GR) ==================== -->
    <section id="inicio" class="relative pt-28 pb-20 lg:pt-36 lg:pb-28 bg-obsidian text-stone-100 overflow-hidden">
        <!-- Brilhos sutis dourados e terracota -->
        <div class="absolute top-10 right-0 w-96 h-96 bg-dourado/15 rounded-full blur-3xl -z-0"></div>
        <div class="absolute bottom-0 left-0 w-80 h-80 bg-terracota/15 rounded-full blur-3xl -z-0"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                <!-- Coluna Esquerda -->
                <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                    <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/5 border border-dourado/30 text-dourado-light text-xs sm:text-sm font-medium">
                        <i class="fa-brands fa-instagram"></i>
                        <a href="https://instagram.com/gaby_rozario_trancas" target="_blank" rel="noopener noreferrer" class="hover:underline">@gaby_rozario_trancas</a>
                        <span class="text-white/30">•</span>
                        <span>Somente com hora marcada</span>
                    </div>

                    <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold text-white leading-[1.12]">
                        Beleza, Ancestralidade e <span class="text-dourado-light italic">Acabamento Impecável</span>
                    </h1>

                    <p class="text-stone-300 text-base sm:text-lg max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                        Bem-vinda ao <strong class="text-white">Studio GR — Gabriela Rozario Trancista</strong>. Escolha o seu estilo favorito, consulte os horários disponíveis em tempo real e garanta sua vaga diretamente pela nossa agenda online.
                    </p>

                    <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                        <a href="#agenda" class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 bg-dourado hover:bg-dourado-light text-obsidian font-bold px-8 py-4 rounded-full shadow-xl shadow-dourado/20 transition-all transform hover:-translate-y-0.5">
                            <i class="fa-regular fa-calendar-check text-lg"></i>
                            <span>Agendar Horário Online</span>
                        </a>
                        <a href="#catalogo" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white/10 hover:bg-white/15 text-white font-semibold px-7 py-4 rounded-full border border-white/15 transition-all">
                            <span>Ver Modelos & Valores</span>
                            <i class="fa-solid fa-arrow-down text-xs text-dourado-light"></i>
                        </a>
                    </div>

                    <!-- Informações rápidas de atendimento -->
                    <div class="grid grid-cols-3 gap-4 pt-6 border-t border-white/10 max-w-lg mx-auto lg:mx-0">
                        <div>
                            <p class="font-serif text-xl sm:text-2xl font-bold text-dourado-light">Seg a Sáb</p>
                            <p class="text-xs text-stone-400">Com hora marcada</p>
                        </div>
                        <div>
                            <p class="font-serif text-xl sm:text-2xl font-bold text-dourado-light">Online 24h</p>
                            <p class="text-xs text-stone-400">Agenda em tempo real</p>
                        </div>
                        <div>
                            <p class="font-serif text-xl sm:text-2xl font-bold text-dourado-light">5 Estilos</p>
                            <p class="text-xs text-stone-400">Feminino & Masculino</p>
                        </div>
                    </div>
                </div>

                <!-- Coluna Direita: Cartão Oficial da Marca Studio GR -->
                <div class="lg:col-span-5">
                    <div class="max-w-md mx-auto bg-black rounded-[2.25rem] p-8 sm:p-10 border border-dourado/30 shadow-2xl relative overflow-hidden">
                        <div class="absolute -top-12 -right-12 w-40 h-40 rounded-full bg-dourado/10 blur-2xl"></div>
                        <div class="absolute -bottom-12 -left-12 w-40 h-40 rounded-full bg-terracota/10 blur-2xl"></div>

                        <!-- Reprodução Fiel da Logo Enviada -->
                        <div class="py-8 flex flex-col items-center justify-center text-center select-none">
                            <div class="relative flex items-center justify-center">
                                <span class="font-serif text-base sm:text-lg tracking-[0.28em] text-stone-300 uppercase mr-2 -mt-6">STUDIO</span>
                                <span class="font-script text-7xl sm:text-8xl text-stone-100 drop-shadow-[0_4px_12px_rgba(255,255,255,0.15)] leading-none">gr</span>
                                <!-- Coração contínuo da logo -->
                                <svg class="w-16 h-16 sm:w-20 sm:h-20 text-stone-200 -ml-1 -mt-2 drop-shadow" viewBox="0 0 100 90" fill="none">
                                    <path d="M12 58 C28 58, 42 44, 48 26 C53 10, 32 6, 26 22 C20 38, 44 66, 68 74 C82 78, 92 66, 86 52 C80 38, 60 44, 52 58" stroke="currentColor" stroke-width="3.2" stroke-linecap="round"/>
                                </svg>
                            </div>
                            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-wide text-stone-200 mt-1">
                                Gabriela Rozario
                            </h2>
                            <p class="font-serif text-lg sm:text-xl tracking-[0.18em] text-stone-400 mt-0.5">
                                Trancista
                            </p>
                        </div>

                        <!-- Horários de Funcionamento do Print -->
                        <div class="mt-4 bg-obsidian-card rounded-2xl p-4 border border-white/10 text-xs space-y-2">
                            <div class="flex items-center justify-between text-stone-300">
                                <span class="font-semibold text-dourado-light"><i class="fa-regular fa-clock mr-1.5"></i>Funcionamento</span>
                                <span class="text-emerald-400 font-medium">Agenda Aberta</span>
                            </div>
                            <div class="flex justify-between text-stone-400 pt-1 border-t border-white/5">
                                <span>Segunda a Sábado:</span>
                                <span class="text-stone-200 font-medium">Somente com hora marcada</span>
                            </div>
                            <div class="flex justify-between text-stone-400">
                                <span>Domingo:</span>
                                <span class="text-terracota-light font-medium">Fechada</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== CATÁLOGO OFICIAL DE TRANÇAS & PREÇOS ==================== -->
    <section id="catalogo" class="py-20 bg-creme">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
                <span class="text-xs font-bold uppercase tracking-[0.22em] text-terracota">Catálogo Oficial</span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-cacau">Modelos & Tabela de Valores</h2>
                <p class="text-cacau-muted text-sm sm:text-base">
                    Confira os trabalhos reais realizados no Studio GR. Clique em <strong>"Agendar este modelo"</strong> para escolher seu dia e horário.
                </p>
            </div>

            <!-- Filtros -->
            <div id="category-filters" class="flex flex-wrap items-center justify-center gap-2.5 mb-12">
                <button data-filter="todos" class="filter-btn active px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-obsidian text-dourado-light shadow-md">
                    Todos os Modelos (5)
                </button>
                <button data-filter="box-braids" class="filter-btn px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-white text-cacau hover:bg-areia border border-cacau/10">
                    Box Braids
                </button>
                <button data-filter="nago" class="filter-btn px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-white text-cacau hover:bg-areia border border-cacau/10">
                    Nagô & Raiz
                </button>
                <button data-filter="boxeadora" class="filter-btn px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-white text-cacau hover:bg-areia border border-cacau/10">
                    Boxeadora
                </button>
                <button data-filter="masculino" class="filter-btn px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-white text-cacau hover:bg-areia border border-cacau/10">
                    Masculino
                </button>
            </div>

            <!-- Grid de Serviços -->
            <div id="catalog-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Preenchido via JS -->
            </div>
        </div>
    </section>

    <!-- ==================== SISTEMA DE AGENDAMENTO ONLINE EM TEMPO REAL ==================== -->
    <section id="agenda" class="py-20 lg:py-28 bg-areia/70 border-y border-cacau/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-3 mb-14">
                <div class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-emerald-900/10 text-emerald-800 text-xs font-bold">
                    <span class="w-2 h-2 rounded-full bg-emerald-600 animate-ping"></span>
                    <span>Sincronização em Tempo Real</span>
                </div>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-cacau">Agende Seu Horário Online</h2>
                <p class="text-cacau-muted text-sm sm:text-base">
                    Os horários marcados por outras clientes ou pela Gabriela aparecem bloqueados automaticamente na hora.
                </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                <!-- Passo 1, 2 e 3: Seleção de Serviço, Data e Horários (7 colunas) -->
                <div class="lg:col-span-7 bg-white rounded-3xl p-6 sm:p-8 shadow-xl shadow-cacau/5 border border-cacau/10 space-y-7">
                    <!-- Passo 1: Serviço -->
                    <div>
                        <div class="flex items-center gap-2.5 mb-3">
                            <span class="w-7 h-7 rounded-full bg-obsidian text-dourado-light text-xs font-bold flex items-center justify-center">1</span>
                            <h3 class="font-serif text-2xl font-bold text-cacau">Escolha o Modelo de Trança</h3>
                        </div>
                        <select id="booking-service-select" class="w-full bg-creme border border-cacau/15 rounded-2xl px-4 py-3.5 text-cacau font-semibold text-sm focus:outline-none focus:ring-2 focus:ring-dourado">
                            <!-- Preenchido via JS -->
                        </select>
                    </div>

                    <!-- Passo 2: Data -->
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-obsidian text-dourado-light text-xs font-bold flex items-center justify-center">2</span>
                                <h3 class="font-serif text-2xl font-bold text-cacau">Escolha o Dia</h3>
                            </div>
                            <span id="selected-date-weekday" class="text-xs font-bold uppercase tracking-wider text-terracota"></span>
                        </div>

                        <!-- Atalhos rápidos dos próximos dias úteis -->
                        <div id="quick-days-strip" class="grid grid-cols-3 sm:grid-cols-6 gap-2 mb-3">
                            <!-- Preenchido via JS -->
                        </div>

                        <div class="flex flex-col sm:flex-row sm:items-center gap-3">
                            <label for="booking-date-input" class="text-xs font-semibold text-cacau-muted">Ou selecione outra data no calendário:</label>
                            <input type="date" id="booking-date-input" class="bg-creme border border-cacau/15 rounded-xl px-3.5 py-2 text-sm font-semibold text-cacau focus:outline-none focus:ring-2 focus:ring-dourado">
                        </div>

                        <!-- Aviso de Domingo Fechado -->
                        <div id="sunday-closed-alert" class="hidden mt-3 p-4 rounded-2xl bg-terracota/10 border border-terracota/30 text-terracota-dark text-sm flex items-center gap-3">
                            <i class="fa-solid fa-calendar-xmark text-lg"></i>
                            <div>
                                <p class="font-bold">Domingo: Studio Fechado</p>
                                <p class="text-xs">Atendemos de Segunda a Sábado somente com hora marcada. Por favor, selecione outro dia.</p>
                            </div>
                        </div>
                    </div>

                    <!-- Passo 3: Grade de Horários em Tempo Real -->
                    <div id="slots-section">
                        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-obsidian text-dourado-light text-xs font-bold flex items-center justify-center">3</span>
                                <h3 class="font-serif text-2xl font-bold text-cacau">Horários Disponíveis</h3>
                            </div>
                            <!-- Legenda -->
                            <div class="flex items-center gap-3 text-[11px] font-medium">
                                <span class="flex items-center gap-1 text-emerald-700"><span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span> Livre</span>
                                <span class="flex items-center gap-1 text-rose-700"><span class="w-2.5 h-2.5 rounded-full bg-rose-500"></span> Ocupado</span>
                                <span class="flex items-center gap-1 text-dourado-dark"><span class="w-2.5 h-2.5 rounded-full bg-dourado"></span> Selecionado</span>
                            </div>
                        </div>

                        <div id="time-slots-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                            <!-- Slots gerados dinamicamente com status do Firestore -->
                        </div>
                    </div>
                </div>

                <!-- Passo 4: Formulário de Confirmação do Cliente (5 colunas) -->
                <div class="lg:col-span-5 lg:sticky lg:top-28">
                    <form id="client-booking-form" class="bg-obsidian text-stone-100 rounded-3xl p-6 sm:p-8 shadow-2xl border border-dourado/30 space-y-5">
                        <div class="border-b border-white/10 pb-4">
                            <span class="text-xs uppercase tracking-widest text-dourado-light font-semibold">Passo 4 • Finalizar Reserva</span>
                            <h3 class="font-serif text-2xl font-bold text-white mt-0.5">Seus Dados para Agendar</h3>
                        </div>

                        <!-- Resumo do que foi escolhido -->
                        <div class="bg-obsidian-card rounded-2xl p-4 border border-white/10 space-y-2 text-xs">
                            <div class="flex justify-between">
                                <span class="text-stone-400">Serviço:</span>
                                <span id="recap-service" class="font-bold text-dourado-light text-right">Box braids com cachos</span>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-stone-400">Valor:</span>
                                <span id="recap-price" class="font-bold text-white">R$ 300,00</span>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-stone-400">Data:</span>
                                <span id="recap-date" class="font-bold text-white">--/--/----</span>
                            </div>
                            <div class="flex justify-between">
                                <span class="text-stone-400">Horário:</span>
                                <span id="recap-time" class="font-bold text-emerald-400">Selecione um horário ao lado</span>
                            </div>
                        </div>

                        <div>
                            <label for="booking-client-name" class="block text-xs font-semibold text-stone-300 mb-1.5">Seu Nome Completo *</label>
                            <input type="text" id="booking-client-name" required placeholder="Digite seu nome e sobrenome" class="w-full bg-obsidian-card border border-white/15 rounded-xl px-4 py-3 text-sm text-white placeholder-stone-500 focus:outline-none focus:border-dourado">
                        </div>

                        <div>
                            <label for="booking-client-phone" class="block text-xs font-semibold text-stone-300 mb-1.5">Seu WhatsApp / Telefone *</label>
                            <input type="tel" id="booking-client-phone" required placeholder="(00) 00000-0000" class="w-full bg-obsidian-card border border-white/15 rounded-xl px-4 py-3 text-sm text-white placeholder-stone-500 focus:outline-none focus:border-dourado">
                        </div>

                        <div>
                            <label for="booking-client-notes" class="block text-xs font-semibold text-stone-300 mb-1.5">Observações (cor da fibra, dúvidas, etc.)</label>
                            <input type="text" id="booking-client-notes" placeholder="Ex: Cor 1B, vou levar o jumbo..." class="w-full bg-obsidian-card border border-white/15 rounded-xl px-4 py-3 text-sm text-white placeholder-stone-500 focus:outline-none focus:border-dourado">
                        </div>

                        <div id="booking-error-msg" class="hidden p-3 rounded-xl bg-rose-500/20 border border-rose-500/40 text-rose-200 text-xs"></div>

                        <button type="submit" id="submit-booking-btn" class="w-full bg-dourado hover:bg-dourado-light text-obsidian font-bold py-4 px-6 rounded-full shadow-lg shadow-dourado/20 transition-all flex items-center justify-center gap-2 text-sm sm:text-base">
                            <i class="fa-solid fa-check-circle"></i>
                            <span>Confirmar Agendamento Agora</span>
                        </button>

                        <p class="text-[11px] text-stone-400 text-center leading-relaxed">
                            Ao confirmar, seu horário fica reservado imediatamente na agenda oficial do <strong class="text-stone-200">Studio GR</strong>.
                        </p>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== GUIA DE PRÉ-ATENDIMENTO & CUIDADOS ==================== -->
    <section id="cuidados" class="py-20 bg-creme">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center space-y-3 mb-12">
                <span class="text-xs font-bold uppercase tracking-[0.22em] text-terracota">Dicas da Trancista</span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-cacau">Pré-Atendimento & Cuidados</h2>
                <p class="text-cacau-muted text-sm sm:text-base">
                    Orientações essenciais da Gabriela Rozario para suas tranças ficarem impecáveis por muito mais tempo.
                </p>
            </div>

            <div class="space-y-4">
                <div class="accordion-item active bg-white rounded-2xl border border-cacau/10 shadow-sm overflow-hidden">
                    <button type="button" class="accordion-header w-full px-6 py-5 text-left flex items-center justify-between gap-4 hover:bg-areia/40 transition-colors">
                        <span class="font-serif text-xl font-bold text-cacau flex items-center gap-3">
                            <i class="fa-solid fa-sparkles text-dourado-dark"></i>
                            Como vir preparada no dia do atendimento?
                        </span>
                        <i class="fa-solid fa-chevron-down accordion-icon text-cacau-muted transition-transform"></i>
                    </button>
                    <div class="accordion-content px-6">
                        <div class="pb-5 pt-2 text-sm text-cacau-light space-y-2 border-t border-cacau/5">
                            <p>• Venha com o cabelo <strong>lavado, limpo e totalmente seco</strong> (sem excesso de creme, óleo ou gel na raiz).</p>
                            <p>• Traga os fios desembaraçados para agilizar o início das divisões e garantir maior conforto.</p>
                            <p>• Como atendemos <strong>somente com hora marcada</strong>, pedimos pontualidade para dedicar 100% de atenção à sua coroa.</p>
                        </div>
                    </div>
                </div>

                <div class="accordion-item bg-white rounded-2xl border border-cacau/10 shadow-sm overflow-hidden">
                    <button type="button" class="accordion-header w-full px-6 py-5 text-left flex items-center justify-between gap-4 hover:bg-areia/40 transition-colors">
                        <span class="font-serif text-xl font-bold text-cacau flex items-center gap-3">
                            <i class="fa-solid fa-moon text-terracota"></i>
                            Cuidados diários e rotina noturna com cachos e jumbo
                        </span>
                        <i class="fa-solid fa-chevron-down accordion-icon text-cacau-muted transition-transform"></i>
                    </button>
                    <div class="accordion-content px-6">
                        <div class="pb-5 pt-2 text-sm text-cacau-light space-y-2 border-t border-cacau/5">
                            <p>• Use <strong>touca ou fronha de cetim</strong> todas as noites para evitar frizz e manter os cachos definidos (no caso de Box Braids com cachos e Nagô com cachos).</p>
                            <p>• Lave o couro cabeludo com shampoo diluído em água e seque completamente a raiz antes de dormir.</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ==================== FOOTER ==================== -->
    <footer class="bg-obsidian text-stone-300 pt-16 pb-10 border-t border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-10 pb-12 border-b border-white/10">
                <!-- Logo Footer -->
                <div class="space-y-4">
                    <div class="inline-block bg-black border border-white/15 rounded-2xl px-5 py-3">
                        <div class="flex items-center gap-1 leading-none">
                            <span class="font-serif text-xs tracking-[0.25em] text-stone-400 uppercase -mt-3">STUDIO</span>
                            <span class="font-script text-4xl text-white">gr</span>
                            <svg class="w-6 h-6 text-stone-200 -ml-0.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
                                <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"/>
                            </svg>
                        </div>
                        <p class="font-serif text-lg font-bold text-stone-100 -mt-1">Gabriela Rozario</p>
                        <p class="font-serif text-xs tracking-[0.2em] text-stone-400 text-center">Trancista</p>
                    </div>
                    <p class="text-xs text-stone-400 leading-relaxed max-w-xs">
                        Salão de beleza especializado em tranças artísticas, autoestima e cuidado capilar.
                    </p>
                </div>

                <!-- Horários -->
                <div>
                    <h4 class="font-serif text-xl font-bold text-dourado-light mb-4">Horários de Atendimento</h4>
                    <ul class="space-y-2 text-xs text-stone-300">
                        <li class="flex justify-between max-w-xs"><span>Segunda a Sábado:</span><span class="font-semibold text-white">Somente com hora marcada</span></li>
                        <li class="flex justify-between max-w-xs"><span>Domingo:</span><span class="font-semibold text-terracota-light">Fechada</span></li>
                    </ul>
                </div>

                <!-- Redes & Contato -->
                <div>
                    <h4 class="font-serif text-xl font-bold text-dourado-light mb-4">Redes Sociais & Contato</h4>
                    <div class="space-y-3 text-sm">
                        <a href="https://instagram.com/gaby_rozario_trancas" target="_blank" rel="noopener noreferrer" class="flex items-center gap-2.5 text-stone-200 hover:text-dourado-light transition-colors">
                            <i class="fa-brands fa-instagram text-lg text-dourado"></i>
                            <span>@gaby_rozario_trancas</span>
                        </a>
                        <a href="#agenda" class="flex items-center gap-2.5 text-stone-200 hover:text-dourado-light transition-colors">
                            <i class="fa-regular fa-calendar-check text-lg text-dourado"></i>
                            <span>Agendamento Online 24h</span>
                        </a>
                    </div>
                </div>
            </div>

            <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
                <p>© 2026 Studio GR — Gabriela Rozario Trancista. Todos os direitos reservados.</p>
                <button type="button" id="footer-admin-trigger" class="text-stone-400 hover:text-dourado-light underline">
                    Acesso Administrativo (Gabriela)
                </button>
            </div>
        </div>
    </footer>

    <!-- ==================== MODAL DE DETALHES DO SERVIÇO ==================== -->
    <div id="service-detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="bg-creme rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl border border-dourado/40 relative">
            <button id="close-detail-modal" class="absolute top-4 right-4 z-10 w-10 h-10 rounded-full bg-black/70 text-white hover:bg-terracota flex items-center justify-center transition-colors">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detail-modal-content"></div>
        </div>
    </div>

    <!-- ==================== MODAL DE SUCESSO APÓS AGENDAR ==================== -->
    <div id="booking-success-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/80 backdrop-blur-sm">
        <div class="bg-creme rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl border border-dourado/50 relative text-center space-y-4">
            <div class="w-16 h-16 rounded-full bg-emerald-600/15 text-emerald-700 flex items-center justify-center mx-auto text-3xl">
                <i class="fa-solid fa-circle-check"></i>
            </div>
            <h3 class="font-serif text-3xl font-bold text-cacau">Horário Reservado!</h3>
            <p class="text-sm text-cacau-muted">
                Seu horário já está bloqueado e garantido na agenda do <strong class="text-cacau">Studio GR</strong>!
            </p>
            <div id="success-booking-details" class="bg-white rounded-2xl p-4 border border-cacau/10 text-left text-xs space-y-2 text-cacau"></div>

            <div class="pt-2 space-y-2.5">
                <a id="success-whatsapp-btn" href="#" target="_blank" rel="noopener noreferrer" class="w-full bg-[#25D366] hover:bg-[#1EBE5D] text-white font-bold py-3.5 px-5 rounded-full shadow-lg flex items-center justify-center gap-2 text-sm transition-all">
                    <i class="fa-brands fa-whatsapp text-lg"></i>
                    <span>Enviar Comprovante no WhatsApp</span>
                </a>
                <button type="button" id="close-success-modal" class="w-full bg-cacau text-creme font-semibold py-3 px-5 rounded-full text-xs hover:bg-cacau-light transition-colors">
                    Voltar para o site
                </button>
            </div>
        </div>
    </div>

    <!-- ==================== MODAL: ÁREA DA GABRIELA (PAINEL ADMINISTRATIVO) ==================== -->
    <div id="admin-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-5 bg-black/85 backdrop-blur-md overflow-y-auto">
        <div class="bg-obsidian text-stone-100 rounded-3xl max-w-4xl w-full p-6 sm:p-8 shadow-2xl border border-dourado/40 relative my-auto max-h-[92vh] overflow-y-auto">
            <button id="close-admin-modal" class="absolute top-5 right-5 w-10 h-10 rounded-full bg-white/10 hover:bg-terracota text-white flex items-center justify-center transition-colors">
                <i class="fa-solid fa-xmark"></i>
            </button>

            <!-- Tela de Login (PIN) -->
            <div id="admin-login-view" class="max-w-sm mx-auto py-8 text-center space-y-5">
                <div class="w-16 h-16 rounded-2xl bg-dourado/20 text-dourado-light flex items-center justify-center mx-auto text-2xl border border-dourado/30">
                    <i class="fa-solid fa-crown"></i>
                </div>
                <div>
                    <h3 class="font-serif text-3xl font-bold text-white">Área da Gabriela</h3>
                    <p class="text-xs text-stone-400 mt-1">Digite o PIN de acesso para gerenciar a agenda do Studio GR</p>
                </div>
                <form id="admin-pin-form" class="space-y-4">
                    <input type="password" id="admin-pin-input" maxlength="8" placeholder="••••" class="w-full text-center tracking-[0.5em] text-xl font-bold bg-obsidian-card border border-white/20 rounded-2xl px-4 py-3.5 text-dourado-light focus:outline-none focus:border-dourado">
                    <p id="admin-pin-error" class="hidden text-xs text-rose-400">PIN incorreto. Tente novamente.</p>
                    <button type="submit" class="w-full bg-dourado hover:bg-dourado-light text-obsidian font-bold py-3.5 rounded-full transition-colors">
                        Entrar no Painel
                    </button>
                </form>
                <p class="text-[11px] text-stone-500 bg-white/5 py-2 px-3 rounded-xl">
                    PIN padrão inicial: <strong class="text-dourado-light">1234</strong> (você pode alterar dentro do painel)
                </p>
            </div>

            <!-- Painel Logado da Gabriela -->
            <div id="admin-dashboard-view" class="hidden space-y-6">
                <div class="flex flex-wrap items-center justify-between gap-4 border-b border-white/10 pb-4 pr-10">
                    <div>
                        <span class="text-xs uppercase tracking-widest text-dourado-light font-semibold">Gestão Studio GR</span>
                        <h3 class="font-serif text-2xl sm:text-3xl font-bold text-white">Agenda & Controle de Horários</h3>
                    </div>
                    <div class="flex items-center gap-3">
                        <div class="bg-obsidian-card px-4 py-2 rounded-2xl border border-white/10 text-right">
                            <span class="text-[10px] text-stone-400 block">Agendamentos Ativos</span>
                            <span id="admin-total-bookings" class="font-serif text-xl font-bold text-dourado-light">0</span>
                        </div>
                        <div class="bg-obsidian-card px-4 py-2 rounded-2xl border border-white/10 text-right">
                            <span class="text-[10px] text-stone-400 block">Previsão de Caixa</span>
                            <span id="admin-total-revenue" class="font-serif text-xl font-bold text-emerald-400">R$ 0,00</span>
                        </div>
                    </div>
                </div>

                <!-- Abas do Painel -->
                <div class="flex flex-wrap gap-2 border-b border-white/10 pb-3">
                    <button type="button" data-admin-tab="lista" class="admin-tab-btn px-4 py-2 rounded-full text-xs font-bold bg-dourado text-obsidian">
                        <i class="fa-solid fa-list-check mr-1.5"></i>Horários Marcados
                    </button>
                    <button type="button" data-admin-tab="novo" class="admin-tab-btn px-4 py-2 rounded-full text-xs font-bold bg-white/10 text-stone-200 hover:bg-white/20">
                        <i class="fa-solid fa-plus mr-1.5"></i>Marcar Cliente Manualmente / Bloquear
                    </button>
                    <button type="button" data-admin-tab="config" class="admin-tab-btn px-4 py-2 rounded-full text-xs font-bold bg-white/10 text-stone-200 hover:bg-white/20">
                        <i class="fa-solid fa-sliders mr-1.5"></i>WhatsApp, Preços & Senha
                    </button>
                </div>

                <!-- ABA 1: Lista de Agendamentos -->
                <div id="admin-tab-lista" class="space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <p class="text-xs text-stone-400">Todos os horários reservados pelo site ou adicionados por você aparecem aqui em tempo real:</p>
                        <input type="date" id="admin-filter-date" class="bg-obsidian-card border border-white/15 rounded-xl px-3 py-1.5 text-xs text-white">
                    </div>

                    <div id="admin-bookings-list" class="space-y-3 max-h-[380px] overflow-y-auto pr-1">
                        <!-- Lista dinâmica de agendamentos -->
                    </div>
                </div>

                <!-- ABA 2: Adicionar Agendamento Manual ou Bloquear Horário -->
                <div id="admin-tab-novo" class="hidden">
                    <form id="admin-manual-booking-form" class="bg-obsidian-card rounded-2xl p-5 border border-white/10 space-y-4">
                        <h4 class="font-serif text-xl font-bold text-dourado-light">Lançar Agendamento Externo (WhatsApp/Presencial) ou Bloquear Horário</h4>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs text-stone-300 mb-1">Tipo de Registro</label>
                                <select id="admin-entry-type" class="w-full bg-obsidian border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white">
                                    <option value="cliente">Cliente Agendada (WhatsApp / Direto)</option>
                                    <option value="bloqueio">Bloquear Horário (Folga / Compromisso)</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs text-stone-300 mb-1">Serviço Escolhido</label>
                                <select id="admin-manual-service" class="w-full bg-obsidian border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white">
                                    <!-- Preenchido via JS -->
                                </select>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs text-stone-300 mb-1">Data *</label>
                                <input type="date" id="admin-manual-date" required class="w-full bg-obsidian border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white">
                            </div>
                            <div>
                                <label class="block text-xs text-stone-300 mb-1">Horário *</label>
                                <select id="admin-manual-time" class="w-full bg-obsidian border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white">
                                    <option value="08:00">08:00</option>
                                    <option value="10:00">10:00</option>
                                    <option value="13:00">13:00</option>
                                    <option value="15:00">15:00</option>
                                    <option value="17:00">17:00</option>
                                    <option value="19:00">19:00</option>
                                </select>
                            </div>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs text-stone-300 mb-1">Nome da Cliente (ou Motivo do Bloqueio) *</label>
                                <input type="text" id="admin-manual-name" required placeholder="Ex: Mariane (WhatsApp) ou Compromisso" class="w-full bg-obsidian border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white">
                            </div>
                            <div>
                                <label class="block text-xs text-stone-300 mb-1">Telefone / WhatsApp (opcional)</label>
                                <input type="tel" id="admin-manual-phone" placeholder="(00) 00000-0000" class="w-full bg-obsidian border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white">
                            </div>
                        </div>

                        <div id="admin-manual-feedback" class="hidden text-xs p-3 rounded-xl"></div>

                        <button type="submit" class="bg-dourado hover:bg-dourado-light text-obsidian font-bold py-3 px-6 rounded-full text-sm transition-colors">
                            Salvar na Agenda Oficial
                        </button>
                    </form>
                </div>

                <!-- ABA 3: Configurações (WhatsApp, Preço Boxeadora e PIN) -->
                <div id="admin-tab-config" class="hidden">
                    <form id="admin-settings-form" class="bg-obsidian-card rounded-2xl p-5 border border-white/10 space-y-4">
                        <h4 class="font-serif text-xl font-bold text-dourado-light">Configurações do Studio GR</h4>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                            <div>
                                <label class="block text-xs text-stone-300 mb-1">WhatsApp do Studio (com DDD)</label>
                                <input type="text" id="config-whatsapp" placeholder="5511999999999" class="w-full bg-obsidian border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white">
                                <span class="text-[10px] text-stone-500">Ex: 55 + DDD + Número</span>
                            </div>
                            <div>
                                <label class="block text-xs text-stone-300 mb-1">Valor "Boxeadora com jumbo" (R$)</label>
                                <input type="number" id="config-boxeadora-price" min="0" step="5" placeholder="100" class="w-full bg-obsidian border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white">
                                <span class="text-[10px] text-stone-500">Deixe 0 para exibir "Sob consulta"</span>
                            </div>
                            <div>
                                <label class="block text-xs text-stone-300 mb-1">Novo PIN da Área da Gabriela</label>
                                <input type="text" id="config-admin-pin" maxlength="8" placeholder="1234" class="w-full bg-obsidian border border-white/15 rounded-xl px-3.5 py-2.5 text-sm text-white">
                            </div>
                        </div>
                        <div id="config-feedback" class="hidden text-xs text-emerald-400">Configurações atualizadas com sucesso!</div>
                        <button type="submit" class="bg-dourado hover:bg-dourado-light text-obsidian font-bold py-3 px-6 rounded-full text-sm transition-colors">
                            Salvar Configurações
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== FIREBASE & LÓGICA DO APLICATIVO ==================== -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, doc, addDoc, setDoc, deleteDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Configuração do Ambiente Firebase
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'studio-gr-gabriela-rozario';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;

        let db = null;
        let auth = null;
        let currentUser = null;

        // Estado reativo da aplicação
        let allBookings = [];
        let studioSettings = {
            whatsapp: "5511999999999",
            boxeadoraPrice: 0, // 0 = Sob consulta
            adminPin: "1234"
        };

        // Horários padrão disponíveis de Segunda a Sábado
        const DAILY_SLOTS = ["08:00", "10:00", "13:00", "15:00", "17:00", "19:00"];

        // Catálogo oficial com os dados exatos e ilustrações/fotos estilizadas fiéis às imagens enviadas
        function getServicesList() {
            const boxPrice = Number(studioSettings.boxeadoraPrice) || 0;
            return [
                {
                    id: "box-braids-cachos",
                    name: "Box braids com cachos",
                    category: "box-braids",
                    categoryLabel: "Box Braids • Goddess",
                    price: 300,
                    priceDisplay: "R$ 300,00",
                    shortDesc: "Combina a elegância das box braids com a leveza e o volume dos cachos soltos.",
                    fullDesc: "Também conhecida como Trança Solta e, em alguns contextos, como Goddess Braids (Tranças de Deusa). Combina a elegância das box braids com a leveza e o volume dos cachos. As box braids têm raízes profundas na cultura africana, representando ancestralidade, força e resistência.",
                    badge: "Destaque",
                    visualTheme: "from-amber-900/90 via-stone-900 to-black",
                    accent: "#E6C87D",
                    artType: "box-cachos"
                },
                {
                    id: "nago-raiz-cachos",
                    name: "Tranças Nagô Raiz com cachos",
                    category: "nago",
                    categoryLabel: "Nagô & Cachos",
                    price: 200,
                    priceDisplay: "R$ 200,00",
                    shortDesc: "Feitas desde a raiz com alimentação de fios e acabamento cacheado cheio de movimento.",
                    fullDesc: "São feitas desde a raiz, alimentando-se com fios adicionais ao longo do caminho para manter a estrutura. Vantagem: evita o visual pesado e mantém o cabelo organizado com cachos vibrantes. Têm um forte significado cultural, sendo símbolos de resistência e conexão com tradições ancestrais.",
                    badge: "Super Leve",
                    visualTheme: "from-blue-950 via-slate-900 to-black",
                    accent: "#60A5FA",
                    artType: "nago-cachos"
                },
                {
                    id: "nago-masculino",
                    name: "Tranças Nagô masculino",
                    category: "masculino",
                    categoryLabel: "Nagô Masculino",
                    price: 120,
                    priceDisplay: "R$ 120,00",
                    shortDesc: "Desenhos exclusivos que destacam o formato do rosto e economizam tempo no dia a dia.",
                    fullDesc: "Ideais para cabelos de diferentes comprimentos, desde curtos até longos. Podem durar várias semanas seguidas, economizando tempo no dia a dia. Versatilidade Visual: permite criar desenhos exclusivos que destacam o formato do rosto e combinam com diferentes estilos pessoais, transmitindo ordem, disciplina e identidade cultural.",
                    badge: "Masculino",
                    visualTheme: "from-red-950 via-neutral-900 to-black",
                    accent: "#F87171",
                    artType: "nago-masc"
                },
                {
                    id: "boxeadora-jumbo",
                    name: "Boxeadora com jumbo",
                    category: "boxeadora",
                    categoryLabel: "Boxeadora",
                    price: boxPrice,
                    priceDisplay: boxPrice > 0 ? formatBRL(boxPrice) : "Consulte valor",
                    shortDesc: "Duas tranças embutidas bem firmes alimentadas com fibra sintética jumbo para volume e comprimento.",
                    fullDesc: "A trança boxeadora com jumbo é uma variação do penteado tradicional, que consiste em duas tranças embutidas bem firmes (uma de cada lado), com a inclusão de fibra sintética jumbo. Proporciona aumento de volume, comprimento extra e opção de escolher cores específicas (preto, loiro ou colorido) sem comprometer seus próprios fios.",
                    badge: "Com Jumbo",
                    visualTheme: "from-stone-800 via-zinc-900 to-black",
                    accent: "#D97C5A",
                    artType: "boxeadora"
                },
                {
                    id: "nago-raiz-lateral",
                    name: "Tranças Raiz Lateral (3 tranças)",
                    category: "nago",
                    categoryLabel: "Penteado Lateral",
                    price: 70,
                    priceDisplay: "R$ 70,00",
                    shortDesc: "3 tranças de raiz laterais delicadas com acessórios metálicos. Pode ser feita no cabelo natural.",
                    fullDesc: "Uma opção linda e prática que une 3 tranças de raiz laterais com acessórios metálicos (anéis). É um penteado versátil que pode ser feito diretamente com o próprio cabelo natural, trazendo charme imediato ao visual.",
                    badge: "Cabelo Natural",
                    visualTheme: "from-amber-950 via-stone-900 to-black",
                    accent: "#C8A252",
                    artType: "lateral"
                }
            ];
        }

        function formatBRL(val) {
            return Number(val || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
        }

        function formatDateBR(isoDate) {
            if (!isoDate) return "--/--/----";
            const [y, m, d] = isoDate.split("-");
            return `${d}/${m}/${y}`;
        }

        function getWeekdayName(isoDate) {
            if (!isoDate) return "";
            const [y, m, d] = isoDate.split("-").map(Number);
            const dt = new Date(y, m - 1, d);
            const names = ["Domingo", "Segunda-feira", "Terça-feira", "Quarta-feira", "Quinta-feira", "Sexta-feira", "Sábado"];
            return names[dt.getDay()];
        }

        function isSunday(isoDate) {
            if (!isoDate) return false;
            const [y, m, d] = isoDate.split("-").map(Number);
            return new Date(y, m - 1, d).getDay() === 0;
        }

        // Ilustrações SVG editoriais representando cada foto enviada
        function renderServiceArtwork(artType, accent) {
            if (artType === "box-cachos") {
                return `<svg class="w-32 h-32" viewBox="0 0 120 120" fill="none">
                    <path d="M42 18C38 42 36 58 34 72" stroke="#E5E7EB" stroke-width="4.5" stroke-linecap="round"/>
                    <path d="M60 15C60 40 60 58 60 74" stroke="${accent}" stroke-width="5" stroke-linecap="round"/>
                    <path d="M78 18C82 42 84 58 86 72" stroke="#E5E7EB" stroke-width="4.5" stroke-linecap="round"/>
                    <path d="M34 72C26 80 42 88 32 96C24 102 38 110 30 115" stroke="${accent}" stroke-width="3" stroke-linecap="round"/>
                    <path d="M60 74C52 82 68 90 58 98C50 104 64 112 56 116" stroke="#FDE68A" stroke-width="3.2" stroke-linecap="round"/>
                    <path d="M86 72C78 80 94 88 84 96C76 102 90 110 82 115" stroke="${accent}" stroke-width="3" stroke-linecap="round"/>
                </svg>`;
            }
            if (artType === "nago-cachos") {
                return `<svg class="w-32 h-32" viewBox="0 0 120 120" fill="none">
                    <path d="M44 16L40 62" stroke="#E5E7EB" stroke-width="4.5" stroke-linecap="round"/>
                    <path d="M60 14L60 64" stroke="${accent}" stroke-width="5" stroke-linecap="round"/>
                    <path d="M76 16L80 62" stroke="#E5E7EB" stroke-width="4.5" stroke-linecap="round"/>
                    <path d="M40 62C30 72 48 82 36 92C26 100 44 108 35 115" stroke="#3B82F6" stroke-width="3.5" stroke-linecap="round"/>
                    <path d="M60 64C50 74 68 84 56 94C46 102 64 110 55 116" stroke="${accent}" stroke-width="3.5" stroke-linecap="round"/>
                    <path d="M80 62C70 72 88 82 76 92C66 100 84 108 75 115" stroke="#3B82F6" stroke-width="3.5" stroke-linecap="round"/>
                </svg>`;
            }
            if (artType === "nago-masc") {
                return `<svg class="w-32 h-32" viewBox="0 0 120 120" fill="none">
                    <path d="M32 38C50 26 70 26 88 38" stroke="#F3F4F6" stroke-width="5" stroke-linecap="round"/>
                    <path d="M28 58C50 46 70 46 92 58" stroke="${accent}" stroke-width="5" stroke-linecap="round"/>
                    <path d="M32 78C50 66 70 66 88 78" stroke="#F3F4F6" stroke-width="5" stroke-linecap="round"/>
                    <rect x="56" y="45" width="8" height="6" rx="2" fill="#E6C87D"/>
                    <rect x="74" y="65" width="8" height="6" rx="2" fill="#E6C87D"/>
                </svg>`;
            }
            if (artType === "boxeadora") {
                return `<svg class="w-32 h-32" viewBox="0 0 120 120" fill="none">
                    <path d="M48 18C36 42 34 75 40 112" stroke="#F3F4F6" stroke-width="7" stroke-linecap="round"/>
                    <path d="M72 18C84 42 86 75 80 112" stroke="${accent}" stroke-width="7" stroke-linecap="round"/>
                    <path d="M60 15V45" stroke="#9CA3AF" stroke-width="1.5" stroke-dasharray="3 3"/>
                </svg>`;
            }
            return `<svg class="w-32 h-32" viewBox="0 0 120 120" fill="none">
                <path d="M26 36C52 34 74 44 88 96" stroke="#F3F4F6" stroke-width="4.5" stroke-linecap="round"/>
                <path d="M24 52C48 50 68 60 80 104" stroke="${accent}" stroke-width="4.5" stroke-linecap="round"/>
                <path d="M26 68C44 68 60 76 70 110" stroke="#F3F4F6" stroke-width="4.5" stroke-linecap="round"/>
                <circle cx="66" cy="54" r="3.5" fill="#E6C87D"/>
                <circle cx="58" cy="68" r="3.5" fill="#E6C87D"/>
                <circle cx="48" cy="80" r="3.5" fill="#E6C87D"/>
            </svg>`;
        }

        // Renderiza o Catálogo
        function renderCatalog(filter = "todos") {
            const grid = document.getElementById("catalog-grid");
            const services = getServicesList();
            const filtered = filter === "todos" ? services : services.filter(s => s.category === filter);

            grid.innerHTML = filtered.map(service => `
                <article class="bg-white rounded-3xl border border-cacau/10 overflow-hidden braid-card-hover flex flex-col justify-between">
                    <div>
                        <div class="relative h-48 bg-gradient-to-br ${service.visualTheme} flex items-center justify-center p-6">
                            <span class="absolute top-4 left-4 bg-black/60 backdrop-blur-md text-stone-200 text-[11px] font-semibold px-3 py-1 rounded-full border border-white/10">
                                ${service.categoryLabel}
                            </span>
                            <span class="absolute top-4 right-4 bg-dourado text-obsidian text-[11px] font-bold px-3 py-1 rounded-full">
                                ${service.badge}
                            </span>
                            ${renderServiceArtwork(service.artType, service.accent)}
                        </div>

                        <div class="p-6 space-y-3">
                            <h3 class="font-serif text-2xl font-bold text-cacau leading-tight">${service.name}</h3>
                            <p class="text-sm text-cacau-muted leading-relaxed line-clamp-3">${service.shortDesc}</p>
                            <button type="button" onclick="openServiceDetails('${service.id}')" class="text-xs font-bold text-terracota hover:text-terracota-dark inline-flex items-center gap-1 pt-1">
                                <span>Ver detalhes completos</span>
                                <i class="fa-solid fa-circle-info"></i>
                            </button>
                        </div>
                    </div>

                    <div class="px-6 pb-6 pt-3 border-t border-cacau/10 flex items-center justify-between gap-3">
                        <div>
                            <span class="text-[11px] text-cacau-muted block">Valor</span>
                            <span class="font-serif text-2xl font-bold text-cacau">${service.priceDisplay}</span>
                        </div>
                        <button type="button" onclick="chooseServiceToBook('${service.id}')" class="bg-obsidian hover:bg-dourado hover:text-obsidian text-dourado-light text-xs font-bold px-4 py-3 rounded-full transition-all flex items-center gap-2 shadow">
                            <span>Agendar este modelo</span>
                            <i class="fa-solid fa-arrow-right"></i>
                        </button>
                    </div>
                </article>
            `).join("");
        }

        // Preenche os selects de serviços (Cliente e Admin)
        function populateServiceDropdowns() {
            const services = getServicesList();
            const optionsHTML = services.map(s =>
                `<option value="${s.id}">${s.name} — ${s.priceDisplay}</option>`
            ).join("");

            const clientSelect = document.getElementById("booking-service-select");
            const prevVal = clientSelect.value;
            clientSelect.innerHTML = optionsHTML;
            if (prevVal) clientSelect.value = prevVal;

            const adminSelect = document.getElementById("admin-manual-service");
            adminSelect.innerHTML = optionsHTML;
        }

        // Estado da seleção do agendamento do cliente
        let selectedDate = "";
        let selectedTime = "";

        // Gera atalhos dos próximos 6 dias (excluindo domingos)
        function renderQuickDaysStrip() {
            const strip = document.getElementById("quick-days-strip");
            const days = [];
            let cursor = new Date();

            while (days.length < 6) {
                if (cursor.getDay() !== 0) { // Pula domingo
                    const iso = cursor.toISOString().split("T")[0];
                    const dayNum = String(cursor.getDate()).padStart(2, "0");
                    const monthNum = String(cursor.getMonth() + 1).padStart(2, "0");
                    const shortWeek = ["Dom", "Seg", "Ter", "Qua", "Qui", "Sex", "Sáb"][cursor.getDay()];
                    days.push({ iso, label: `${dayNum}/${monthNum}`, week: shortWeek });
                }
                cursor.setDate(cursor.getDate() + 1);
            }

            strip.innerHTML = days.map(d => {
                const isSelected = d.iso === selectedDate;
                return `
                    <button type="button" onclick="setBookingDate('${d.iso}')" class="p-2.5 rounded-2xl border text-center transition-all ${isSelected ? 'bg-obsidian text-dourado-light border-obsidian shadow-md' : 'bg-creme text-cacau border-cacau/10 hover:border-dourado'}">
                        <span class="block text-[10px] uppercase tracking-wider opacity-75">${d.week}</span>
                        <span class="block text-sm font-bold">${d.label}</span>
                    </button>
                `;
            }).join("");
        }

        // Atualiza a grade de horários com base nos agendamentos do Firestore em tempo real
        function renderTimeSlots() {
            const grid = document.getElementById("time-slots-grid");
            const sundayAlert = document.getElementById("sunday-closed-alert");
            const slotsSection = document.getElementById("slots-section");

            document.getElementById("selected-date-weekday").textContent = getWeekdayName(selectedDate);
            document.getElementById("recap-date").textContent = formatDateBR(selectedDate);

            if (isSunday(selectedDate)) {
                sundayAlert.classList.remove("hidden");
                slotsSection.classList.add("opacity-40", "pointer-events-none");
                selectedTime = "";
                updateBookingRecap();
                return;
            } else {
                sundayAlert.classList.add("hidden");
                slotsSection.classList.remove("opacity-40", "pointer-events-none");
            }

            // Filtra horários já ocupados nesta data
            const bookedTimesOnDate = allBookings
                .filter(b => b.date === selectedDate)
                .map(b => b.time);

            // Se o horário que estava selecionado acabou de ser ocupado por outra pessoa, limpa seleção
            if (selectedTime && bookedTimesOnDate.includes(selectedTime)) {
                selectedTime = "";
            }

            grid.innerHTML = DAILY_SLOTS.map(slot => {
                const isBooked = bookedTimesOnDate.includes(slot);
                const isChosen = selectedTime === slot;

                if (isBooked) {
                    return `
                        <div class="p-3.5 rounded-2xl bg-rose-50 border border-rose-200 text-rose-800/70 flex flex-col items-center justify-center cursor-not-allowed select-none">
                            <span class="text-base font-bold line-through">${slot}</span>
                            <span class="text-[11px] font-semibold mt-0.5 flex items-center gap-1">
                                <i class="fa-solid fa-lock text-[9px]"></i> Ocupado
                            </span>
                        </div>
                    `;
                }

                return `
                    <button type="button" onclick="selectBookingTime('${slot}')" class="p-3.5 rounded-2xl border transition-all flex flex-col items-center justify-center ${isChosen ? 'bg-dourado text-obsidian border-dourado-dark shadow-lg scale-[1.02]' : 'bg-emerald-50/70 hover:bg-emerald-100/80 border-emerald-200 text-emerald-950'}">
                        <span class="text-base font-bold">${slot}</span>
                        <span class="text-[11px] font-semibold mt-0.5 ${isChosen ? 'text-obsidian' : 'text-emerald-700'}">
                            ${isChosen ? '✓ Selecionado' : 'Disponível'}
                        </span>
                    </button>
                `;
            }).join("");

            updateBookingRecap();
        }

        function updateBookingRecap() {
            const serviceId = document.getElementById("booking-service-select").value;
            const serviceObj = getServicesList().find(s => s.id === serviceId) || getServicesList()[0];

            document.getElementById("recap-service").textContent = serviceObj.name;
            document.getElementById("recap-price").textContent = serviceObj.priceDisplay;
            document.getElementById("recap-date").textContent = formatDateBR(selectedDate);

            const timeEl = document.getElementById("recap-time");
            if (selectedTime) {
                timeEl.textContent = selectedTime;
                timeEl.className = "font-bold text-dourado-light";
            } else {
                timeEl.textContent = "Selecione um horário ao lado";
                timeEl.className = "font-bold text-stone-400";
            }
        }

        window.setBookingDate = function(isoDate) {
            selectedDate = isoDate;
            document.getElementById("booking-date-input").value = isoDate;
            selectedTime = "";
            renderQuickDaysStrip();
            renderTimeSlots();
        };

        window.selectBookingTime = function(slot) {
            selectedTime = slot;
            renderTimeSlots();
        };

        window.chooseServiceToBook = function(serviceId) {
            document.getElementById("booking-service-select").value = serviceId;
            updateBookingRecap();
            document.getElementById("agenda").scrollIntoView({ behavior: "smooth" });
        };

        window.openServiceDetails = function(serviceId) {
            const service = getServicesList().find(s => s.id === serviceId);
            if (!service) return;

            const modal = document.getElementById("service-detail-modal");
            const content = document.getElementById("detail-modal-content");

            content.innerHTML = `
                <div class="bg-gradient-to-br ${service.visualTheme} p-8 flex flex-col items-center justify-center text-center">
                    ${renderServiceArtwork(service.artType, service.accent)}
                    <span class="mt-3 bg-dourado text-obsidian text-xs font-bold px-3.5 py-1 rounded-full">${service.categoryLabel}</span>
                </div>
                <div class="p-6 sm:p-8 space-y-4">
                    <div class="flex items-baseline justify-between gap-3">
                        <h3 class="font-serif text-3xl font-bold text-cacau">${service.name}</h3>
                        <span class="font-serif text-2xl font-bold text-terracota shrink-0">${service.priceDisplay}</span>
                    </div>
                    <p class="text-sm text-cacau-light leading-relaxed">${service.fullDesc}</p>
                    <div class="pt-3">
                        <button type="button" onclick="document.getElementById('service-detail-modal').classList.add('hidden'); chooseServiceToBook('${service.id}')" class="w-full bg-obsidian hover:bg-dourado hover:text-obsidian text-dourado-light font-bold py-3.5 rounded-full transition-colors">
                            Agendar ${service.name}
                        </button>
                    </div>
                </div>
            `;

            modal.classList.remove("hidden");
            modal.classList.add("flex");
        };

        // ==================== RENDERIZAÇÃO DO PAINEL DA GABRIELA ====================
        function renderAdminDashboard() {
            const filterDate = document.getElementById("admin-filter-date").value;
            const listEl = document.getElementById("admin-bookings-list");

            // Ordena agendamentos por data e horário
            const sorted = [...allBookings].sort((a, b) => {
                const keyA = `${a.date} ${a.time}`;
                const keyB = `${b.date} ${b.time}`;
                return keyA.localeCompare(keyB);
            });

            // Atualiza métricas gerais
            const clientBookings = sorted.filter(b => b.type !== "bloqueio");
            const totalRevenue = clientBookings.reduce((acc, item) => acc + (Number(item.price) || 0), 0);
            document.getElementById("admin-total-bookings").textContent = clientBookings.length;
            document.getElementById("admin-total-revenue").textContent = formatBRL(totalRevenue);

            const visibleList = filterDate ? sorted.filter(b => b.date === filterDate) : sorted;

            if (visibleList.length === 0) {
                listEl.innerHTML = `
                    <div class="text-center py-8 bg-obsidian-card rounded-2xl border border-white/5 text-stone-400 text-sm">
                        Nenhum horário marcado encontrado ${filterDate ? 'para esta data' : ''}.
                    </div>
                `;
                return;
            }

            listEl.innerHTML = visibleList.map(item => {
                const isBlock = item.type === "bloqueio";
                return `
                    <div class="bg-obsidian-card rounded-2xl p-4 border ${isBlock ? 'border-terracota/40' : 'border-white/10'} flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                        <div class="space-y-1">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="bg-dourado/20 text-dourado-light text-xs font-bold px-2.5 py-0.5 rounded-lg">
                                    ${formatDateBR(item.date)} às ${item.time}
                                </span>
                                <span class="text-[11px] px-2 py-0.5 rounded-md ${isBlock ? 'bg-terracota/20 text-terracota-light' : (item.source === 'admin' ? 'bg-sky-500/20 text-sky-300' : 'bg-emerald-500/20 text-emerald-300')}">
                                    ${isBlock ? 'Bloqueio de Agenda' : (item.source === 'admin' ? 'Lançado pela Gabriela' : 'Agendado pelo Site')}
                                </span>
                            </div>
                            <p class="font-bold text-white text-sm">${item.clientName}</p>
                            <p class="text-xs text-stone-400">
                                ${isBlock ? 'Horário indisponível para clientes' : `${item.serviceName} • <strong class="text-stone-200">${formatBRL(item.price)}</strong>`}
                                ${item.clientPhone ? ` • WhatsApp: ${item.clientPhone}` : ''}
                            </p>
                            ${item.notes ? `<p class="text-[11px] text-dourado-light/80 italic">Obs: ${item.notes}</p>` : ''}
                        </div>

                        <button type="button" onclick="deleteBookingRecord('${item.id}')" class="self-start sm:self-center bg-rose-500/15 hover:bg-rose-600 text-rose-300 hover:text-white text-xs font-semibold px-3.5 py-2 rounded-xl transition-colors flex items-center gap-1.5 shrink-0">
                            <i class="fa-solid fa-trash-can"></i>
                            <span>${isBlock ? 'Liberar Horário' : 'Cancelar'}</span>
                        </button>
                    </div>
                `;
            }).join("");
        }

        // Excluir/Liberar horário no Firestore
        window.deleteBookingRecord = async function(docId) {
            if (!db || !currentUser) return;
            try {
                await deleteDoc(doc(db, 'artifacts', appId, 'public', 'data', 'bookings', docId));
            } catch (err) {
                console.error("Erro ao remover agendamento:", err);
            }
        };

        // ==================== INICIALIZAÇÃO FIREBASE & LISTENERS ====================
        async function initApp() {
            // Data inicial = hoje (ou segunda se hoje for domingo)
            const today = new Date();
            if (today.getDay() === 0) today.setDate(today.getDate() + 1);
            selectedDate = today.toISOString().split("T")[0];

            document.getElementById("booking-date-input").min = new Date().toISOString().split("T")[0];
            document.getElementById("booking-date-input").value = selectedDate;
            document.getElementById("admin-manual-date").value = selectedDate;

            populateServiceDropdowns();
            renderCatalog("todos");
            renderQuickDaysStrip();
            renderTimeSlots();

            if (!firebaseConfig) {
                console.warn("Firebase config não encontrada.");
                return;
            }

            try {
                const app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);

                // Autenticação obrigatória antes das queries
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }

                onAuthStateChanged(auth, (user) => {
                    if (!user) return;
                    currentUser = user;

                    // Listener em tempo real para todos os agendamentos públicos
                    const bookingsCol = collection(db, 'artifacts', appId, 'public', 'data', 'bookings');
                    onSnapshot(bookingsCol, (snapshot) => {
                        allBookings = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
                        renderTimeSlots();
                        renderAdminDashboard();
                    }, (error) => {
                        console.error("Erro ao sincronizar agenda:", error);
                    });

                    // Listener em tempo real para configurações do Studio GR
                    const settingsDoc = doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'studio_config');
                    onSnapshot(settingsDoc, (docSnap) => {
                        if (docSnap.exists()) {
                            studioSettings = { ...studioSettings, ...docSnap.data() };
                            document.getElementById("config-whatsapp").value = studioSettings.whatsapp || "";
                            document.getElementById("config-boxeadora-price").value = studioSettings.boxeadoraPrice || 0;
                            document.getElementById("config-admin-pin").value = studioSettings.adminPin || "1234";
                            populateServiceDropdowns();
                            renderCatalog("todos");
                            updateBookingRecap();
                        }
                    }, (error) => {
                        console.error("Erro ao carregar configurações:", error);
                    });
                });
            } catch (err) {
                console.error("Erro na inicialização do Firebase:", err);
            }
        }

        // ==================== EVENTOS DA INTERFACE ====================
        document.addEventListener("DOMContentLoaded", () => {
            initApp();

            // Filtros do catálogo
            document.querySelectorAll(".filter-btn").forEach(btn => {
                btn.addEventListener("click", () => {
                    document.querySelectorAll(".filter-btn").forEach(b => {
                        b.classList.remove("bg-obsidian", "text-dourado-light", "shadow-md");
                        b.classList.add("bg-white", "text-cacau");
                    });
                    btn.classList.remove("bg-white", "text-cacau");
                    btn.classList.add("bg-obsidian", "text-dourado-light", "shadow-md");
                    renderCatalog(btn.dataset.filter);
                });
            });

            // Alterações de serviço e data
            document.getElementById("booking-service-select").addEventListener("change", updateBookingRecap);
            document.getElementById("booking-date-input").addEventListener("change", (e) => {
                if (e.target.value) setBookingDate(e.target.value);
            });

            // Submissão do Agendamento Online pelo Cliente
            document.getElementById("client-booking-form").addEventListener("submit", async (e) => {
                e.preventDefault();
                const errorBox = document.getElementById("booking-error-msg");
                errorBox.classList.add("hidden");

                if (isSunday(selectedDate)) {
                    errorBox.textContent = "O Studio GR não abre aos domingos. Escolha uma data de Segunda a Sábado.";
                    errorBox.classList.remove("hidden");
                    return;
                }

                if (!selectedTime) {
                    errorBox.textContent = "Por favor, clique em um dos horários disponíveis antes de confirmar.";
                    errorBox.classList.remove("hidden");
                    return;
                }

                // Verificação dupla contra conflito simultâneo
                const alreadyTaken = allBookings.some(b => b.date === selectedDate && b.time === selectedTime);
                if (alreadyTaken) {
                    errorBox.textContent = "Ops! Esse horário acabou de ser reservado. Escolha outro horário livre.";
                    errorBox.classList.remove("hidden");
                    renderTimeSlots();
                    return;
                }

                const serviceId = document.getElementById("booking-service-select").value;
                const serviceObj = getServicesList().find(s => s.id === serviceId);
                const clientName = document.getElementById("booking-client-name").value.trim();
                const clientPhone = document.getElementById("booking-client-phone").value.trim();
                const notes = document.getElementById("booking-client-notes").value.trim();

                const submitBtn = document.getElementById("submit-booking-btn");
                submitBtn.disabled = true;
                submitBtn.innerHTML = `<i class="fa-solid fa-spinner fa-spin"></i><span>Reservando horário...</span>`;

                try {
                    const bookingPayload = {
                        type: "cliente",
                        source: "site",
                        serviceId: serviceObj.id,
                        serviceName: serviceObj.name,
                        price: serviceObj.price,
                        date: selectedDate,
                        time: selectedTime,
                        clientName,
                        clientPhone,
                        notes,
                        createdAt: new Date().toISOString()
                    };

                    if (db && currentUser) {
                        await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'bookings'), bookingPayload);
                    } else {
                        allBookings.push({ id: String(Date.now()), ...bookingPayload });
                        renderTimeSlots();
                    }

                    // Preenche modal de sucesso
                    document.getElementById("success-booking-details").innerHTML = `
                        <div class="flex justify-between"><span class="text-cacau-muted">Cliente:</span><strong>${clientName}</strong></div>
                        <div class="flex justify-between"><span class="text-cacau-muted">Modelo:</span><strong>${serviceObj.name}</strong></div>
                        <div class="flex justify-between"><span class="text-cacau-muted">Valor:</span><strong>${serviceObj.priceDisplay}</strong></div>
                        <div class="flex justify-between"><span class="text-cacau-muted">Data & Hora:</span><strong>${formatDateBR(selectedDate)} às ${selectedTime}</strong></div>
                    `;

                    const zapMsg = encodeURIComponent(
`Olá, Gabriela! Acabei de reservar um horário pelo site do *Studio GR* ✨

👩🏾 *Nome:* ${clientName}
💫 *Serviço:* ${serviceObj.name} (${serviceObj.priceDisplay})
📅 *Data:* ${formatDateBR(selectedDate)}
⏰ *Horário:* ${selectedTime}
${notes ? `📝 *Obs:* ${notes}` : ''}`
                    );
                    const cleanPhone = (studioSettings.whatsapp || "5511999999999").replace(/\D/g, "");
                    document.getElementById("success-whatsapp-btn").href = `https://wa.me/${cleanPhone}?text=${zapMsg}`;

                    document.getElementById("booking-success-modal").classList.remove("hidden");
                    document.getElementById("booking-success-modal").classList.add("flex");

                    // Limpa formulário
                    selectedTime = "";
                    document.getElementById("client-booking-form").reset();
                    renderTimeSlots();
                } catch (err) {
                    console.error("Erro ao salvar agendamento:", err);
                    errorBox.textContent = "Não foi possível concluir o agendamento agora. Tente novamente.";
                    errorBox.classList.remove("hidden");
                } finally {
                    submitBtn.disabled = false;
                    submitBtn.innerHTML = `<i class="fa-solid fa-check-circle"></i><span>Confirmar Agendamento Agora</span>`;
                }
            });

            // ==================== CONTROLES DO PAINEL DA GABRIELA ====================
            const adminModal = document.getElementById("admin-modal");
            const openAdmin = () => {
                adminModal.classList.remove("hidden");
                adminModal.classList.add("flex");
            };
            document.getElementById("open-admin-btn").addEventListener("click", openAdmin);
            document.getElementById("footer-admin-trigger").addEventListener("click", openAdmin);
            document.getElementById("close-admin-modal").addEventListener("click", () => {
                adminModal.classList.add("hidden");
                adminModal.classList.remove("flex");
            });

            // Login com PIN
            document.getElementById("admin-pin-form").addEventListener("submit", (e) => {
                e.preventDefault();
                const typedPin = document.getElementById("admin-pin-input").value.trim();
                const validPin = studioSettings.adminPin || "1234";

                if (typedPin === validPin) {
                    document.getElementById("admin-pin-error").classList.add("hidden");
                    document.getElementById("admin-login-view").classList.add("hidden");
                    document.getElementById("admin-dashboard-view").classList.remove("hidden");
                    renderAdminDashboard();
                } else {
                    document.getElementById("admin-pin-error").classList.remove("hidden");
                }
            });

            // Navegação entre abas do Admin
            document.querySelectorAll(".admin-tab-btn").forEach(btn => {
                btn.addEventListener("click", () => {
                    document.querySelectorAll(".admin-tab-btn").forEach(b => {
                        b.classList.remove("bg-dourado", "text-obsidian");
                        b.classList.add("bg-white/10", "text-stone-200");
                    });
                    btn.classList.remove("bg-white/10", "text-stone-200");
                    btn.classList.add("bg-dourado", "text-obsidian");

                    const target = btn.dataset.adminTab;
                    ["lista", "novo", "config"].forEach(tab => {
                        document.getElementById(`admin-tab-${tab}`).classList.toggle("hidden", tab !== target);
                    });
                });
            });

            document.getElementById("admin-filter-date").addEventListener("change", renderAdminDashboard);

            // Lançamento manual pela Gabriela (ou bloqueio de horário)
            document.getElementById("admin-manual-booking-form").addEventListener("submit", async (e) => {
                e.preventDefault();
                const feedback = document.getElementById("admin-manual-feedback");
                const type = document.getElementById("admin-entry-type").value;
                const serviceId = document.getElementById("admin-manual-service").value;
                const serviceObj = getServicesList().find(s => s.id === serviceId);
                const date = document.getElementById("admin-manual-date").value;
                const time = document.getElementById("admin-manual-time").value;
                const clientName = document.getElementById("admin-manual-name").value.trim();
                const clientPhone = document.getElementById("admin-manual-phone").value.trim();

                // Verifica se já existe agendamento nesse horário
                const conflict = allBookings.some(b => b.date === date && b.time === time);
                if (conflict) {
                    feedback.textContent = "Já existe um agendamento ou bloqueio neste dia e horário.";
                    feedback.className = "text-xs p-3 rounded-xl bg-rose-500/20 text-rose-200 border border-rose-500/30";
                    feedback.classList.remove("hidden");
                    return;
                }

                const payload = {
                    type,
                    source: "admin",
                    serviceId: type === "bloqueio" ? "bloqueio" : serviceObj.id,
                    serviceName: type === "bloqueio" ? "Horário Bloqueado" : serviceObj.name,
                    price: type === "bloqueio" ? 0 : serviceObj.price,
                    date,
                    time,
                    clientName,
                    clientPhone,
                    notes: "",
                    createdAt: new Date().toISOString()
                };

                try {
                    if (db && currentUser) {
                        await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'bookings'), payload);
                    } else {
                        allBookings.push({ id: String(Date.now()), ...payload });
                        renderTimeSlots();
                        renderAdminDashboard();
                    }

                    feedback.textContent = "Salvo com sucesso! O horário já aparece ocupado na agenda pública.";
                    feedback.className = "text-xs p-3 rounded-xl bg-emerald-500/20 text-emerald-200 border border-emerald-500/30";
                    feedback.classList.remove("hidden");
                    document.getElementById("admin-manual-name").value = "";
                    document.getElementById("admin-manual-phone").value = "";
                } catch (err) {
                    console.error(err);
                }
            });

            // Salvar Configurações do Studio (WhatsApp, Preço Boxeadora, PIN)
            document.getElementById("admin-settings-form").addEventListener("submit", async (e) => {
                e.preventDefault();
                const newWhatsapp = document.getElementById("config-whatsapp").value.trim();
                const newBoxPrice = Number(document.getElementById("config-boxeadora-price").value) || 0;
                const newPin = document.getElementById("config-admin-pin").value.trim() || "1234";

                studioSettings = {
                    whatsapp: newWhatsapp,
                    boxeadoraPrice: newBoxPrice,
                    adminPin: newPin
                };

                if (db && currentUser) {
                    await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'settings', 'studio_config'), studioSettings);
                }

                populateServiceDropdowns();
                renderCatalog("todos");
                updateBookingRecap();

                const cfgFeedback = document.getElementById("config-feedback");
                cfgFeedback.classList.remove("hidden");
                setTimeout(() => cfgFeedback.classList.add("hidden"), 3000);
            });

            // Fechar modais auxiliares e acordeão
            document.getElementById("close-detail-modal").addEventListener("click", () => {
                document.getElementById("service-detail-modal").classList.add("hidden");
                document.getElementById("service-detail-modal").classList.remove("flex");
            });

            document.getElementById("close-success-modal").addEventListener("click", () => {
                document.getElementById("booking-success-modal").classList.add("hidden");
                document.getElementById("booking-success-modal").classList.remove("flex");
            });

            document.querySelectorAll(".accordion-header").forEach(header => {
                header.addEventListener("click", () => {
                    const item = header.parentElement;
                    const active = item.classList.contains("active");
                    document.querySelectorAll(".accordion-item").forEach(i => i.classList.remove("active"));
                    if (!active) item.classList.add("active");
                });
            });

            document.getElementById("mobile-menu-btn").addEventListener("click", () => {
                document.getElementById("mobile-menu").classList.toggle("hidden");
            });
            document.querySelectorAll(".mobile-link").forEach(link => {
                link.addEventListener("click", () => {
                    document.getElementById("mobile-menu").classList.add("hidden");
                });
            });
        });
    </script>
</body>
</html>