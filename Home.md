<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Synthèse Visuelle : Initiation à la Gestion de l'Entreprise</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    
    <style>
        /* Importation de la police Roboto */
        @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700;900&display=swap');

        body {
            font-family: 'Roboto', sans-serif;
            background-color: #F3F4F6;
            color: #1F2937;
            -webkit-tap-highlight-color: transparent;
        }

        /* Style des conteneurs de graphiques */
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 280px;
            max-height: 400px;
        }

        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }

        /* Variables de palette */
        :root {
            --color-primary: #1E3A8A;
            --color-secondary: #F97316;
            --color-accent: #14B8A6;
        }

        /* Navigation mobile défilante */
        .nav-scroll {
            overflow-x: auto;
            white-space: nowrap;
            -webkit-overflow-scrolling: touch;
        }
        .nav-scroll::-webkit-scrollbar {
            display: none;
        }

        /* Animation des cartes */
        .hover-card {
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }
        .hover-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
        }

        /* Pyramid Specific Label Styling */
        .pyramid-label {
            font-size: 9px;
            font-weight: 900;
            text-transform: uppercase;
            color: white;
            padding: 2px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-shadow: 0 1px 2px rgba(0,0,0,0.2);
            text-align: center;
        }
    </style>
</head>
<body class="bg-gray-100 antialiased">

    <!-- En-tête -->
    <header class="bg-[#1E3A8A] text-white sticky top-0 z-50 shadow-lg">
        <div class="container mx-auto px-4 py-3">
            <div class="flex flex-col md:flex-row md:justify-between md:items-center gap-2">
                <div>
                    <h1 class="text-xl md:text-2xl font-black tracking-tight">INFOGRAPHIE GESTION</h1>
                    <p class="text-[10px] uppercase tracking-widest text-blue-200 font-bold">Révisions Partiel L1 AES (2024-2025)</p>
                </div>
                <nav class="nav-scroll">
                    <ul class="flex space-x-4 md:space-x-6 py-1 text-sm font-medium">
                        <li><a href="#typologie" class="px-2 py-1 hover:text-[#F97316] transition-colors">Typologie</a></li>
                        <li><a href="#theories" class="px-2 py-1 hover:text-[#F97316] transition-colors">Théories</a></li>
                        <li><a href="#marketing" class="px-2 py-1 hover:text-[#F97316] transition-colors">Marketing</a></li>
                        <li><a href="#production" class="px-2 py-1 hover:text-[#F97316] transition-colors">Production</a></li>
                        <li><a href="#lexique" class="px-2 py-1 hover:text-[#F97316] transition-colors">Lexique</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <main class="container mx-auto px-4 py-8 space-y-12">

        <!-- SECTION 1: TYPOLOGIE -->
        <section id="typologie" class="scroll-mt-24">
            <div class="flex items-center gap-3 mb-6">
                <div class="w-1.5 h-8 bg-[#F97316] rounded-full"></div>
                <h2 class="text-2xl font-bold text-[#1E3A8A]">I. Typologie & Structure du Marché</h2>
            </div>
            
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                <div class="bg-white rounded-2xl p-6 shadow-sm border border-gray-100 hover-card">
                    <h3 class="font-bold text-gray-800 mb-4 text-center md:text-left">Analyse des Secteurs (France)</h3>
                    <div class="chart-container">
                        <canvas id="sectorChart"></canvas>
                    </div>
                    <p class="text-xs text-gray-500 mt-4 italic text-center">Note : Les Services dominent en nombre, mais le Commerce domine souvent en Chiffre d'Affaires.</p>
                </div>

                <div class="space-y-4">
                    <!-- Carte PME -->
                    <div class="bg-white p-5 rounded-2xl border-l-8 border-[#1E3A8A] shadow-sm hover-card">
                        <div class="flex justify-between items-center mb-2">
                            <span class="font-black text-[#1E3A8A]">DÉFINITION PME</span>
                            <span class="text-[10px] font-bold text-blue-500 italic">CRITÈRE "OU"</span>
                        </div>
                        <ul class="text-xs space-y-1 text-gray-700">
                            <li>👥 Effectif &lt; <strong>250</strong> salariés</li>
                            <li>💰 CA &le; <strong>50M€</strong> OU Bilan &le; <strong>43M€</strong></li>
                        </ul>
                    </div>
                    <!-- Carte GE -->
                    <div class="bg-white p-5 rounded-2xl border-l-8 border-[#F97316] shadow-sm hover-card">
                        <div class="flex justify-between items-center mb-2">
                            <span class="font-black text-[#F97316]">DÉFINITION GE</span>
                            <span class="text-[10px] font-bold text-orange-500 italic">CRITÈRE "ET"</span>
                        </div>
                        <ul class="text-xs space-y-1 text-gray-700">
                            <li>👥 Effectif &ge; <strong>5000</strong> salariés</li>
                            <li>💰 CA &gt; <strong>1.5Md€</strong> ET Bilan &gt; <strong>2Md€</strong></li>
                        </ul>
                    </div>
                    <!-- Boîte ESS -->
                    <div class="bg-teal-50 p-4 rounded-2xl border border-teal-100">
                        <h4 class="text-xs font-black text-teal-800 uppercase mb-2 italic text-center">L'Économie Sociale (ESS)</h4>
                        <div class="flex flex-wrap gap-2 text-center justify-center">
                            <span class="bg-white px-3 py-1 rounded-md text-[10px] shadow-sm font-bold border border-teal-200">Associations</span>
                            <span class="bg-white px-3 py-1 rounded-md text-[10px] shadow-sm font-bold border border-teal-200">Mutuelles</span>
                            <span class="bg-white px-3 py-1 rounded-md text-[10px] shadow-sm font-bold border border-teal-200">Coopératives</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 2: THEORIES & MASLOW -->
        <section id="theories" class="scroll-mt-24">
            <div class="flex items-center gap-3 mb-6">
                <div class="w-1.5 h-8 bg-[#14B8A6] rounded-full"></div>
                <h2 class="text-2xl font-bold text-[#1E3A8A]">II. Théories & Facteur Humain</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <!-- Maslow avec 5 niveaux réels -->
                <div class="bg-white rounded-2xl p-6 shadow-sm border border-gray-100 hover-card">
                    <h3 class="font-bold text-gray-800 mb-6 text-center">Pyramide de Maslow (5 Niveaux)</h3>
                    <div class="flex flex-col items-center space-y-1">
                        <!-- Niveau 5 -->
                        <div class="w-1/4 h-10 bg-[#1E3A8A] rounded-t-lg shadow-sm pyramid-label">Accomplissement</div>
                        <!-- Niveau 4 -->
                        <div class="w-2/4 h-10 bg-[#2563EB] shadow-sm pyramid-label">Estime</div>
                        <!-- Niveau 3 -->
                        <div class="w-3/4 h-10 bg-[#3B82F6] shadow-sm pyramid-label">Appartenance</div>
                        <!-- Niveau 2 -->
                        <div class="w-4/5 h-10 bg-[#60A5FA] shadow-sm pyramid-label text-blue-900">Sécurité</div>
                        <!-- Niveau 1 -->
                        <div class="w-full h-10 bg-[#93C5FD] rounded-b-lg shadow-sm pyramid-label text-blue-900">Physiologiques</div>
                    </div>
                    <p class="text-[10px] text-gray-400 mt-4 text-center italic">Le moteur de la motivation humaine selon Abraham Maslow.</p>
                </div>

                <!-- Théories Contractuelles -->
                <div class="bg-white rounded-2xl p-6 shadow-sm border border-gray-100 hover-card">
                    <h3 class="font-bold text-gray-800 mb-4 italic text-center md:text-left">Théories Contractuelles & Agence</h3>
                    <div class="space-y-4">
                        <div class="p-3 bg-blue-50 rounded-xl border border-blue-100 text-[11px]">
                            <p class="font-black text-[#1E3A8A]">Ronald Coase :</p>
                            <p class="mt-1">La firme existe si le coût d'organisation interne est <strong>inférieur</strong> au coût de transaction sur le marché.</p>
                        </div>
                        <div class="grid grid-cols-2 gap-4">
                            <div class="p-3 bg-gray-50 rounded-xl text-[10px]">
                                <p class="font-bold text-gray-800 uppercase">Williamson :</p>
                                <p>Choix entre le <strong>Marché</strong> ou la <strong>Hiérarchie</strong> pour coordonner.</p>
                            </div>
                            <div class="p-3 bg-gray-50 rounded-xl text-[10px]">
                                <p class="font-bold text-gray-800 uppercase">Agence :</p>
                                <p>Relation contractuelle entre <strong>Principal</strong> et <strong>Agent</strong>.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 3: MARKETING MIX -->
        <section id="marketing" class="scroll-mt-24">
            <div class="flex items-center gap-3 mb-6">
                <div class="w-1.5 h-8 bg-[#8B5CF6] rounded-full"></div>
                <h2 class="text-2xl font-bold text-[#1E3A8A]">III. Marketing Opérationnel (4P)</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                <div class="bg-white rounded-2xl p-6 shadow-sm border border-gray-100 hover-card">
                    <h3 class="font-bold text-gray-800 mb-2">Cycle de Vie du Produit</h3>
                    <div class="chart-container">
                        <canvas id="lifecycleChart"></canvas>
                    </div>
                    <p class="text-xs text-gray-500 mt-2 text-center italic">Les ventes progressent tandis que le profit décline en phase finale.</p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <!-- Marques -->
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-gray-100 hover-card">
                        <h4 class="text-xs font-black text-purple-600 uppercase mb-3 italic tracking-wider">Politique de Marque</h4>
                        <div class="space-y-2 text-[11px]">
                            <div class="flex justify-between border-b border-gray-50 pb-1"><span>Ombrelle</span> <span class="font-bold text-purple-700">Multi-produits</span></div>
                            <div class="flex justify-between border-b border-gray-50 pb-1"><span>Produit</span> <span class="font-bold text-purple-700">Ciblée</span></div>
                            <div class="flex justify-between border-b border-gray-50 pb-1"><span>Co-branding</span> <span class="font-bold text-purple-700">Alliance</span></div>
                        </div>
                    </div>
                    <!-- Prix -->
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-gray-100 hover-card">
                        <h4 class="text-xs font-black text-purple-600 uppercase mb-3 italic tracking-wider">Politique de Prix</h4>
                        <div class="space-y-2 text-[11px]">
                            <p><strong>Acceptabilité :</strong> Le prix d'équilibre psychologique.</p>
                            <p><strong>Discrimination :</strong> Prix variable selon l'élasticité de la demande.</p>
                        </div>
                    </div>
                    <!-- Gamme -->
                    <div class="bg-purple-50 p-5 rounded-2xl col-span-1 sm:col-span-2 text-xs shadow-inner">
                        <div class="flex justify-around items-center text-center gap-2">
                            <div><p class="font-black text-purple-700 uppercase text-[10px]">Largeur</p><p class="text-[9px]">Lignes distinctes</p></div>
                            <div class="h-10 w-[1px] bg-purple-200"></div>
                            <div><p class="font-black text-purple-700 uppercase text-[10px]">Profondeur</p><p class="text-[9px]">Modèles par ligne</p></div>
                            <div class="h-10 w-[1px] bg-purple-200"></div>
                            <div><p class="font-black text-purple-700 uppercase text-[10px]">Étendue</p><p class="text-[9px]">Total catalogue</p></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 4: PRODUCTION -->
        <section id="production" class="scroll-mt-24">
            <div class="flex items-center gap-3 mb-6">
                <div class="w-1.5 h-8 bg-gray-800 rounded-full"></div>
                <h2 class="text-2xl font-bold text-[#1E3A8A]">IV. Production & Logistique</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100 col-span-1 md:col-span-2 hover-card">
                    <h3 class="font-bold text-gray-800 mb-4 text-center sm:text-left">Flux de Production</h3>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                        <div class="p-4 bg-gray-50 rounded-xl border border-gray-100">
                            <h4 class="text-xs font-black text-blue-800 uppercase mb-1">Flux Poussés</h4>
                            <p class="text-[10px] text-gray-500 italic">Production anticipée selon les <strong>prévisions</strong>.</p>
                        </div>
                        <div class="p-4 bg-orange-50 rounded-xl border border-orange-100">
                            <h4 class="text-xs font-black text-orange-800 uppercase mb-1">Flux Tirés</h4>
                            <p class="text-[10px] text-gray-500 italic">Déclenchement par la <strong>commande</strong> client réelle.</p>
                        </div>
                    </div>
                </div>
                <div class="bg-gray-800 text-white p-6 rounded-2xl shadow-lg flex flex-col justify-center">
                    <h3 class="font-black text-sm uppercase tracking-widest text-[#F97316] mb-2">Lean Management</h3>
                    <p class="text-[11px]">Élimination des <strong>gaspillages</strong> pour maximiser la valeur ajoutée.</p>
                </div>
            </div>
        </section>

        <!-- SECTION 5: LEXIQUE -->
        <section id="lexique" class="scroll-mt-24 mb-12">
            <div class="flex items-center gap-3 mb-6 border-b border-gray-200 pb-2">
                <div class="w-2 h-8 bg-[#1E3A8A] rounded-full"></div>
                <h2 class="text-2xl font-bold text-[#1E3A8A]">V. Lexique & Définitions Clés</h2>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                <!-- ESS -->
                <div class="bg-white p-5 rounded-2xl shadow-sm border border-teal-100 hover-card">
                    <h3 class="text-xs font-black text-teal-600 uppercase mb-3 tracking-widest border-b pb-1">Économie Sociale (ESS)</h3>
                    <div class="space-y-4 text-[11px]">
                        <div>
                            <p class="font-black text-teal-800 uppercase italic">Association :</p>
                            <p class="text-gray-600">Groupement de personnes pour un but <strong>non-lucratif</strong>. Partage de connaissances/activités.</p>
                        </div>
                        <div>
                            <p class="font-black text-teal-800 uppercase italic">Coopérative :</p>
                            <p class="text-gray-600">Société où les membres sont associés. Règle : <strong>"1 personne = 1 voix"</strong>.</p>
                        </div>
                        <div>
                            <p class="font-black text-teal-800 uppercase italic">Mutuelle :</p>
                            <p class="text-gray-600">Organisme sans but lucratif de <strong>prévoyance</strong> et d'entraide entre membres.</p>
                        </div>
                    </div>
                </div>

                <!-- Juridique -->
                <div class="bg-white p-5 rounded-2xl shadow-sm border border-blue-100 hover-card">
                    <h3 class="text-xs font-black text-blue-600 uppercase mb-3 tracking-widest border-b pb-1">Structures Juridiques</h3>
                    <div class="space-y-4 text-[11px]">
                        <div>
                            <p class="font-black text-blue-800 uppercase italic">SARL / EURL :</p>
                            <p class="text-gray-600">La responsabilité des associés est <strong>limitée</strong> au montant de leurs apports.</p>
                        </div>
                        <div>
                            <p class="font-black text-blue-800 uppercase italic">EPIC :</p>
                            <p class="text-gray-600">Établissement Public gérant un <strong>service public</strong> marchand (ex: SNCF).</p>
                        </div>
                        <div>
                            <p class="font-black text-blue-800 uppercase italic">Personnalité Morale :</p>
                            <p class="text-gray-600">L'entreprise existe légalement avec son propre <strong>patrimoine</strong> distinct.</p>
                        </div>
                    </div>
                </div>

                <!-- Management -->
                <div class="bg-white p-5 rounded-2xl shadow-sm border border-orange-100 hover-card">
                    <h3 class="text-xs font-black text-orange-600 uppercase mb-3 tracking-widest border-b pb-1">Concepts Management</h3>
                    <div class="space-y-4 text-[11px]">
                        <div>
                            <p class="font-black text-orange-800 uppercase italic">Partie Prenante :</p>
                            <p class="text-gray-600">Acteur (interne ou externe) impacté par l'activité de l'entreprise (Stakeholder).</p>
                        </div>
                        <div>
                            <p class="font-black text-orange-800 uppercase italic">Segmentation :</p>
                            <p class="text-gray-600">Division du marché en <strong>groupes homogènes</strong> de consommateurs.</p>
                        </div>
                        <div>
                            <p class="font-black text-orange-800 uppercase italic">Contingence :</p>
                            <p class="text-gray-600">Facteur (taille, âge, environnement) dictant la structure de l'organisation.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <footer class="bg-gray-900 text-white py-12">
        <div class="container mx-auto px-4 text-center">
            <p class="text-sm font-bold text-blue-400 mb-2 italic">Synthèse de Révisions L1 AES - Paris 1 Panthéon-Sorbonne</p>
            <p class="text-[10px] text-gray-500 uppercase tracking-widest">Couvre les partiels 2024 et 2025</p>
            <p class="text-[9px] text-gray-600 mt-6 italic underline">Réalisé sans SVG ni Mermaid JS</p>
        </div>
    </footer>

    <script>
        const formatLabel = (label) => {
            if (typeof label === 'string' && label.length > 16) {
                const words = label.split(' ');
                const lines = [];
                let current = words[0];
                for (let i = 1; i < words.length; i++) {
                    if ((current + " " + words[i]).length <= 16) current += " " + words[i];
                    else { lines.push(current); current = words[i]; }
                }
                lines.push(current);
                return lines;
            }
            return label;
        };

        const tooltipConfig = {
            plugins: {
                tooltip: {
                    callbacks: {
                        title: function(tooltipItems) {
                            const item = tooltipItems[0];
                            let label = item.chart.data.labels[item.dataIndex];
                            return Array.isArray(label) ? label.join(' ') : label;
                        }
                    }
                }
            }
        };

        const ctxSector = document.getElementById('sectorChart').getContext('2d');
        new Chart(ctxSector, {
            type: 'bar',
            data: {
                labels: ['Industrie', 'Services Marchands', 'Commerce', 'Construction'].map(formatLabel),
                datasets: [
                    { label: 'Nombre (%)', data: [15, 55, 20, 10], backgroundColor: '#1E3A8A', borderRadius: 8 },
                    { label: 'Valeur (CA) (%)', data: [25, 30, 40, 5], backgroundColor: '#F97316', borderRadius: 8 }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                ...tooltipConfig,
                scales: { 
                    y: { beginAtZero: true, ticks: { font: { size: 10 } } }, 
                    x: { ticks: { font: { size: 9 } } } 
                }
            }
        });

        const ctxLife = document.getElementById('lifecycleChart').getContext('2d');
        new Chart(ctxLife, {
            type: 'line',
            data: {
                labels: ['Lancement', 'Développement', 'Maturité', 'Déclin'].map(formatLabel),
                datasets: [
                    { label: 'Ventes', data: [10, 65, 95, 45], borderColor: '#14B8A6', backgroundColor: 'rgba(20, 184, 166, 0.1)', fill: true, tension: 0.4 },
                    { label: 'Profit', data: [-20, 35, 85, 25], borderColor: '#F97316', borderDash: [5, 5], tension: 0.4 }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                ...tooltipConfig,
                scales: { 
                    y: { 
                        ticks: { font: { size: 10 } },
                        grid: { color: (c) => c.tick.value === 0 ? '#1F2937' : '#E5E7EB' }
                    },
                    x: { ticks: { font: { size: 9 } } }
                }
            }
        });
    </script>
</body>
</html>
