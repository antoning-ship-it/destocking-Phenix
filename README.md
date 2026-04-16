import React, { useState, useMemo } from 'react';
import { Search, MapPin, Building2, Calendar, TrendingUp, AlertCircle, Sparkles, X, Mail, Map as MapIcon, List, User, Package, Navigation, Star, ArrowRight, LayoutDashboard, Truck, Clock, AlertTriangle, ExternalLink } from 'lucide-react';

// --- CONFIGURATION CHARTE GRAPHIQUE PHENIX ---
const COLORS = {
  primary: '#E32230',
  bordeaux: '#6A0012',
  lightBg: '#F8F9FA',
  white: '#FFFFFF',
};

// --- BASE DE DONNÉES ÉTENDUE (SUD FRANCE : Bordeaux -> Nice) ---
// Coordonnées X (Longitude simulée 0-100) et Y (Latitude simulée 0-100) pour la carte
const ASSOCIATIONS = [
  // Gironde
  { id: 'a1', name: 'Banque Alimentaire Gironde', type: 'Grand Réseau', statut: 'RUP', email: 'contact@ba33.org', city: 'Bordeaux', x: 15, y: 35 },
  { id: 'a2', name: 'Foyer Fraternel', type: 'Proximité', statut: 'RIG', email: 'don@foyerfraternel.fr', city: 'Bordeaux', x: 16, y: 36 },
  { id: 'a3', name: 'Secours Populaire 33', type: 'Grand Réseau', statut: 'RUP', email: 'contact@spf33.org', city: 'Pessac', x: 14, y: 38 },
  { id: 'a4', name: 'Les Colis Solidaires', type: 'Proximité', statut: 'Association Simple', email: 'colis@solidaires.com', city: 'Mérignac', x: 14, y: 34 },
  { id: 'a5', name: 'Croix-Rouge Bordeaux', type: 'Grand Réseau', statut: 'RUP', email: 'crf.bordeaux@croix-rouge.fr', city: 'Bordeaux', x: 17, y: 35 },
  // Haute-Garonne
  { id: 'a6', name: 'Association Revivre', type: 'Proximité', statut: 'RIG', email: 'equipe@revivre-toulouse.org', city: 'Toulouse', x: 40, y: 65 },
  { id: 'a7', name: 'Secours Catholique Toulouse', type: 'Grand Réseau', statut: 'RUP', email: 'toulouse@secours-catholique.org', city: 'Toulouse', x: 41, y: 64 },
  { id: 'a8', name: 'Restos du Cœur 31', type: 'Grand Réseau', statut: 'RUP', email: 'ad31.siege@restosducoeur.org', city: 'Toulouse', x: 39, y: 66 },
  { id: 'a9', name: 'La Chorba Toulouse', type: 'Proximité', statut: 'RIG', email: 'contact@lachorba31.fr', city: 'Blagnac', x: 38, y: 63 },
  { id: 'a10', name: 'Entraide Minimes', type: 'Proximité', statut: 'Association Simple', email: 'contact@entraide-minimes.org', city: 'Toulouse', x: 40, y: 63 },
  // Hérault / Aude
  { id: 'a11', name: 'Banque Alimentaire Hérault', type: 'Grand Réseau', statut: 'RUP', email: 'ba34@banquealimentaire.org', city: 'Montpellier', x: 62, y: 62 },
  { id: 'a12', name: 'Montpellier Solidarité', type: 'Proximité', statut: 'RIG', email: 'contact@mtp-solidarite.fr', city: 'Montpellier', x: 63, y: 61 },
  { id: 'a13', name: 'Croix-Rouge Narbonne', type: 'Grand Réseau', statut: 'RUP', email: 'ul.narbonne@croix-rouge.fr', city: 'Narbonne', x: 55, y: 70 },
  { id: 'a14', name: 'Secours Populaire Béziers', type: 'Grand Réseau', statut: 'RUP', email: 'contact@spf34.org', city: 'Béziers', x: 58, y: 68 },
  // Bouches-du-Rhône
  { id: 'a15', name: 'Secours Populaire Marseille', type: 'Grand Réseau', statut: 'RUP', email: 'marseille@spf13.org', city: 'Marseille', x: 75, y: 75 },
  { id: 'a16', name: 'Armée du Salut 13', type: 'Grand Réseau', statut: 'RUP', email: 'marseille@armeedusalut.fr', city: 'Marseille', x: 74, y: 76 },
  { id: 'a17', name: 'Les Anges de la Rue', type: 'Proximité', statut: 'Association Simple', email: 'contact@anges-rue.fr', city: 'Marseille', x: 76, y: 75 },
  { id: 'a18', name: 'Banque Alimentaire 13', type: 'Grand Réseau', statut: 'RUP', email: 'ba13@banquealimentaire.org', city: 'Aix-en-Provence', x: 75, y: 70 },
  // Var
  { id: 'a19', name: 'Restos du Cœur Var', type: 'Grand Réseau', statut: 'RUP', email: 'ad83@restosducoeur.org', city: 'Toulon', x: 82, y: 80 },
  { id: 'a20', name: 'Solidarité Toulon', type: 'Proximité', statut: 'RIG', email: 'contact@solidarite-toulon.fr', city: 'Toulon', x: 83, y: 81 },
  // Alpes-Maritimes
  { id: 'a21', name: 'Restos du Cœur Azur', type: 'Grand Réseau', statut: 'RUP', email: 'nice@restosducoeur.org', city: 'Nice', x: 95, y: 70 },
  { id: 'a22', name: 'Solidarité Étudiante 06', type: 'Proximité', statut: 'RIG', email: 'bureau@sol-etu-06.fr', city: 'Nice', x: 94, y: 71 },
  { id: 'a23', name: 'Croix-Rouge Cannes', type: 'Grand Réseau', statut: 'RUP', email: 'ul.cannes@croix-rouge.fr', city: 'Cannes', x: 91, y: 73 },
  { id: 'a24', name: 'Maraude Solidaire Antibes', type: 'Proximité', statut: 'Association Simple', email: 'maraude@antibes-solidaire.fr', city: 'Antibes', x: 93, y: 72 },
];

const STORES = [
  // Gironde
  { id: 'm1', name: 'E.Leclerc Pessac', city: 'Pessac', banner: 'E.Leclerc', x: 14, y: 39 },
  { id: 'm2', name: 'Intermarché Caudéran', city: 'Bordeaux', banner: 'Intermarché', x: 16, y: 35 },
  { id: 'm3', name: 'Carrefour Mérignac', city: 'Mérignac', banner: 'Carrefour', x: 13, y: 34 },
  { id: 'm4', name: 'Super U Talence', city: 'Talence', banner: 'Système U', x: 16, y: 38 },
  // Haute-Garonne
  { id: 'm5', name: 'Carrefour Purpan', city: 'Toulouse', banner: 'Carrefour', x: 39, y: 64 },
  { id: 'm6', name: 'Super U Minimes', city: 'Toulouse', banner: 'Système U', x: 41, y: 63 },
  { id: 'm7', name: 'E.Leclerc Blagnac', city: 'Blagnac', banner: 'E.Leclerc', x: 38, y: 62 },
  { id: 'm8', name: 'Intermarché Ramonville', city: 'Ramonville', banner: 'Intermarché', x: 42, y: 67 },
  // Hérault / Aude
  { id: 'm9', name: 'Hyper U Le Crès', city: 'Le Crès', banner: 'Système U', x: 63, y: 60 },
  { id: 'm10', name: 'Carrefour Lattes', city: 'Lattes', banner: 'Carrefour', x: 62, y: 63 },
  { id: 'm11', name: 'E.Leclerc Béziers', city: 'Béziers', banner: 'E.Leclerc', x: 58, y: 67 },
  // Bouches-du-Rhône
  { id: 'm12', name: 'Carrefour Bonneveine', city: 'Marseille', banner: 'Carrefour', x: 75, y: 77 },
  { id: 'm13', name: 'Intermarché Prado', city: 'Marseille', banner: 'Intermarché', x: 74, y: 75 },
  { id: 'm14', name: 'Super U Aix', city: 'Aix-en-Provence', banner: 'Système U', x: 75, y: 69 },
  // Var
  { id: 'm15', name: 'Carrefour Mayol', city: 'Toulon', banner: 'Carrefour', x: 82, y: 81 },
  { id: 'm16', name: 'E.Leclerc La Seyne', city: 'La Seyne-sur-Mer', banner: 'E.Leclerc', x: 81, y: 82 },
  // Alpes-Maritimes
  { id: 'm17', name: 'E.Leclerc Saint-Isidore', city: 'Nice', banner: 'E.Leclerc', x: 94, y: 69 },
  { id: 'm18', name: 'Carrefour Lingostière', city: 'Nice', banner: 'Carrefour', x: 93, y: 68 },
  { id: 'm19', name: 'Intermarché Cannes', city: 'Cannes', banner: 'Intermarché', x: 91, y: 74 },
  { id: 'm20', name: 'Super U Antibes', city: 'Antibes', banner: 'Système U', x: 93, y: 73 },
];

const HISTORY = [
  // Historique simulé étendu
  { storeId: 'm1', assoId: 'a1', date: '2026-04-10', typeProduit: 'Frais / Ultra-Frais', quantite: '2 palettes', contact: 'Marc (Logistique)', totalPickups: 45 },
  { storeId: 'm1', assoId: 'a3', date: '2026-03-28', typeProduit: 'Fruits & Légumes', quantite: '15 cagettes', contact: 'Sophie (Présidente)', totalPickups: 12 },
  { storeId: 'm2', assoId: 'a5', date: '2026-04-08', typeProduit: 'Mixte (Frais + Sec)', quantite: '3 rolls', contact: 'Hélène (Bénévole)', totalPickups: 32 },
  { storeId: 'm5', assoId: 'a6', date: '2026-04-12', typeProduit: 'Viandes / Charcuterie', quantite: '50 kg', contact: 'Thomas', totalPickups: 28 },
  { storeId: 'm5', assoId: 'a7', date: '2026-03-15', typeProduit: 'Frais divers', quantite: '2 rolls', contact: 'Marie', totalPickups: 22 },
  { storeId: 'm7', assoId: 'a9', date: '2026-04-01', typeProduit: 'Boulangerie', quantite: '1 roll', contact: 'Kader', totalPickups: 15 },
  { storeId: 'm9', assoId: 'a11', date: '2026-04-07', typeProduit: 'Produits Laitiers', quantite: '1.5 palette', contact: 'Béatrice', totalPickups: 60 },
  { storeId: 'm12', assoId: 'a15', date: '2026-04-14', typeProduit: 'Mixte', quantite: '3 palettes', contact: 'Nadia', totalPickups: 42 },
  { storeId: 'm17', assoId: 'a21', date: '2026-04-08', typeProduit: 'Frais / Fruits & Légumes', quantite: '2 rolls', contact: 'Philippe', totalPickups: 38 },
  { storeId: 'm19', assoId: 'a23', date: '2026-03-30', typeProduit: 'Sec', quantite: '1 palette', contact: 'Luc', totalPickups: 8 },
];

// NOUVEAU : Les déstockages en cours (Cases)
const ACTIVE_CASES = [
  { id: 'c1', storeId: 'm5', createdDate: '2026-04-16', typeProduit: 'Frais & Charcuterie (DLC Courte)', quantite: '3 Rolls', urgency: 'Haute' },
  { id: 'c2', storeId: 'm12', createdDate: '2026-04-15', typeProduit: 'Fruits & Légumes abîmés', quantite: '2 Palettes', urgency: 'Moyenne' },
  { id: 'c3', storeId: 'm1', createdDate: '2026-04-16', typeProduit: 'Sec / Épicerie (DLUO dépassée)', quantite: '1 Palette', urgency: 'Basse' },
  { id: 'c4', storeId: 'm17', createdDate: '2026-04-14', typeProduit: 'Produits Laitiers', quantite: '1 Roll', urgency: 'Haute' },
];


export default function App() {
  const [activeTab, setActiveTab] = useState('dashboard'); // 'dashboard', 'search' ou 'map'
  const [searchQuery, setSearchQuery] = useState('');
  const [selectedStore, setSelectedStore] = useState(null);
  
  // États Map
  const [mapSelection, setMapSelection] = useState(null); 

  // États Modal Email
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [selectedAssoForEmail, setSelectedAssoForEmail] = useState(null);
  const [emailDetails, setEmailDetails] = useState({ produits: '' });

  // --- LOGIQUE DE CALCULS ---
  const calculateDistance = (x1, y1, x2, y2) => {
    return Math.sqrt(Math.pow(x2 - x1, 2) + Math.pow(y2 - y1, 2));
  };

  const getRelevanceData = (historyEntry) => {
    const today = new Date('2026-04-16'); 
    const lastPickup = new Date(historyEntry.date);
    const daysSinceLast = Math.ceil(Math.abs(today - lastPickup) / (1000 * 60 * 60 * 24));
    
    const finalScore = (historyEntry.totalPickups * 2.5) - (daysSinceLast * 0.5);

    return { 
      score: finalScore, 
      daysSinceLast,
      pertinenceLabel: finalScore > 50 ? "Très Élevée" : finalScore > 20 ? "Élevée" : "Moyenne",
      pertinenceColor: finalScore > 50 ? "text-green-700 bg-green-100" : finalScore > 20 ? "text-blue-700 bg-blue-100" : "text-yellow-700 bg-yellow-100"
    };
  };

  // --- TRAITEMENT DES DONNÉES DU MAGASIN SÉLECTIONNÉ ---
  const storeAssos = useMemo(() => {
    if (!selectedStore) return { history: [], suggested: null };

    // 1. Historique trié par pertinence
    const historyRaw = HISTORY.filter(h => h.storeId === selectedStore.id);
    const historyEnriched = historyRaw.map(h => {
      const asso = ASSOCIATIONS.find(a => a.id === h.assoId);
      const relevance = getRelevanceData(h);
      return { ...asso, ...h, ...relevance };
    }).sort((a, b) => b.score - a.score);

    // 2. Suggestion Pro-active (Asso la plus proche géographiquement, non présente dans l'historique)
    const historyAssoIds = historyRaw.map(h => h.assoId);
    let bestSuggestion = null;
    let minDistance = Infinity;

    ASSOCIATIONS.forEach(asso => {
      if (!historyAssoIds.includes(asso.id)) {
        const dist = calculateDistance(selectedStore.x, selectedStore.y, asso.x, asso.y);
        // Simulation d'une distance < 30 minutes (seuil arbitraire pour la démo)
        if (dist < 8 && dist < minDistance) {
          minDistance = dist;
          bestSuggestion = { ...asso, distance: dist };
        }
      }
    });

    return { history: historyEnriched, suggested: bestSuggestion };
  }, [selectedStore]);

  // Filtrage recherche
  const filteredStores = useMemo(() => {
    if (!searchQuery.trim()) return [];
    return STORES.filter(store => 
      store.name.toLowerCase().includes(searchQuery.toLowerCase()) ||
      store.city.toLowerCase().includes(searchQuery.toLowerCase())
    );
  }, [searchQuery]);

  // --- ACTIONS ---
  const handleProcessCase = (caseItem) => {
    const store = STORES.find(s => s.id === caseItem.storeId);
    setSelectedStore(store);
    setEmailDetails({ produits: caseItem.typeProduit }); // Pré-remplir le type de produit pour le mail
    setActiveTab('search');
    setSearchQuery('');
  };

  const handleOpenEmail = (asso, store) => {
    setSelectedAssoForEmail(asso);
    setIsModalOpen(true);
  };

  const openGoogleMapsRoute = (originCity, destCity) => {
    const url = `https://www.google.com/maps/dir/?api=1&origin=${encodeURIComponent(originCity + ', France')}&destination=${encodeURIComponent(destCity + ', France')}`;
    window.open(url, '_blank');
  };

  const sendViaGmail = () => {
    const signature = `
Antonin Gueffier
Chargée Des Opérations Sud
Phenix
34 rue du languedoc, 31000 Toulouse
Site. https://wearephenix.com
mail. antonin.g@wearephenix.com
mobile. +33 6 44 60 02 73`;

    const bodyText = `Bonjour,

${selectedStore?.name} a un destockage de ${emailDetails.produits} à donner. 

Est-ce que cela vous intéresse ? Tenez-moi au courant de votre disponibilité pour ce don.

En vous souhaitant une bonne journée,
Bien cordialement,
${signature}`;

    const subject = `Proposition de déstockage ponctuel - ${selectedStore?.name}`;
    const gmailUrl = `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(selectedAssoForEmail.email)}&su=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`;
    
    window.open(gmailUrl, '_blank');
    setIsModalOpen(false);
  };

  const formatDate = (dateStr) => {
    return new Intl.DateTimeFormat('fr-FR', { day: '2-digit', month: 'long', year: 'numeric' }).format(new Date(dateStr));
  };

  // --- COMPOSANT DASHBOARD (Cases en cours) ---
  const DashboardView = () => (
    <div className="animate-in fade-in slide-in-from-bottom-4 duration-500">
      <div className="flex items-center justify-between mb-6">
        <h2 className="text-2xl font-black text-[#6A0012] flex items-center gap-2">
          <LayoutDashboard className="w-6 h-6" /> Mon Tableau de Bord
        </h2>
        <div className="bg-white px-4 py-2 rounded-lg border border-slate-200 shadow-sm flex gap-4 text-sm font-bold">
          <span className="text-slate-600">À traiter : <span className="text-[#E32230]">{ACTIVE_CASES.length}</span></span>
          <span className="text-slate-600">Traités ce jour : <span className="text-green-600">2</span></span>
        </div>
      </div>

      <h3 className="font-bold text-lg mb-4 text-slate-800 flex items-center gap-2">
        <AlertTriangle className="w-5 h-5 text-[#FFB612]" /> Déstockages en attente d'association
      </h3>

      <div className="grid grid-cols-1 lg:grid-cols-2 gap-4">
        {ACTIVE_CASES.map((c) => {
          const store = STORES.find(s => s.id === c.storeId);
          return (
            <div key={c.id} className="bg-white p-5 rounded-xl border border-slate-200 shadow-sm hover:shadow-md transition-shadow relative overflow-hidden group">
              {/* Ligne d'urgence */}
              <div className={`absolute top-0 left-0 w-1 h-full ${c.urgency === 'Haute' ? 'bg-[#E32230]' : c.urgency === 'Moyenne' ? 'bg-[#FFB612]' : 'bg-blue-400'}`}></div>
              
              <div className="flex justify-between items-start mb-3 pl-2">
                <div>
                  <h4 className="font-bold text-lg text-slate-800 group-hover:text-[#E32230] transition-colors">{store.name}</h4>
                  <p className="text-slate-500 text-sm flex items-center gap-1"><MapPin className="w-3.5 h-3.5" /> {store.city}</p>
                </div>
                <span className="text-xs font-bold text-slate-400 bg-slate-100 px-2 py-1 rounded flex items-center gap-1">
                  <Clock className="w-3 h-3" /> Créé le {new Date(c.createdDate).toLocaleDateString('fr-FR')}
                </span>
              </div>

              <div className="pl-2 grid grid-cols-2 gap-3 mb-4">
                <div className="bg-slate-50 p-2 rounded border border-slate-100">
                  <span className="text-[10px] uppercase font-bold text-slate-400 block mb-0.5">Produits</span>
                  <span className="text-sm font-semibold text-slate-700 truncate block" title={c.typeProduit}>{c.typeProduit}</span>
                </div>
                <div className="bg-slate-50 p-2 rounded border border-slate-100">
                  <span className="text-[10px] uppercase font-bold text-slate-400 block mb-0.5">Quantité</span>
                  <span className="text-sm font-semibold text-slate-700">{c.quantite}</span>
                </div>
              </div>

              <div className="pl-2">
                <button 
                  onClick={() => handleProcessCase(c)}
                  className="w-full bg-[#F8F9FA] border border-slate-300 text-slate-700 hover:bg-[#E32230] hover:text-white hover:border-[#E32230] font-bold py-2.5 rounded-lg flex justify-center items-center gap-2 transition-all"
                >
                  Trouver une association <ArrowRight className="w-4 h-4" />
                </button>
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );

  // --- COMPOSANT CARTE INTERACTIVE (SIMULATION SUD FRANCE) ---
  const MapView = () => {
    return (
      <div className="animate-in fade-in slide-in-from-bottom-4 duration-500">
        <div className="flex flex-col md:flex-row gap-6 h-[700px]">
          {/* Carte (Simulation visuelle du Sud de la France) */}
          <div className="flex-1 bg-[#E8F4F8] rounded-xl border border-slate-200 relative overflow-hidden shadow-inner">
            {/* Fond de carte simplifié SVG pour la démo */}
            <svg viewBox="0 0 100 100" className="absolute inset-0 w-full h-full opacity-20" preserveAspectRatio="none">
              <path d="M0,20 Q20,30 40,50 T80,80 L100,100 L0,100 Z" fill="#D1E8E2" />
              <path d="M50,100 L100,100 L100,60 Q80,70 50,100 Z" fill="#D1E8E2" />
            </svg>
            
            <div className="absolute top-4 left-4 bg-white/90 backdrop-blur px-4 py-3 rounded-lg shadow-sm text-xs font-bold text-slate-700 flex flex-col gap-3 border border-slate-200 z-30">
              <span className="border-b border-slate-200 pb-1 uppercase tracking-wider text-[10px]">Légende</span>
              <div className="flex items-center gap-2"><div className="w-3.5 h-3.5 rounded-full bg-[#E32230] border border-white shadow-sm"></div> Magasins</div>
              <div className="flex items-center gap-2"><div className="w-3.5 h-3.5 rounded bg-[#002B49] border border-white shadow-sm"></div> Associations</div>
            </div>

            {/* Repères Villes (Noms sur la carte) */}
            <div className="absolute text-slate-400 font-bold text-sm tracking-wider z-0 pointer-events-none" style={{ left: '16%', top: '32%' }}>BORDEAUX</div>
            <div className="absolute text-slate-400 font-bold text-sm tracking-wider z-0 pointer-events-none" style={{ left: '40%', top: '60%' }}>TOULOUSE</div>
            <div className="absolute text-slate-400 font-bold text-sm tracking-wider z-0 pointer-events-none" style={{ left: '62%', top: '56%' }}>MONTPELLIER</div>
            <div className="absolute text-slate-400 font-bold text-sm tracking-wider z-0 pointer-events-none" style={{ left: '75%', top: '72%' }}>MARSEILLE</div>
            <div className="absolute text-slate-400 font-bold text-sm tracking-wider z-0 pointer-events-none" style={{ left: '94%', top: '65%' }}>NICE</div>

            {/* Plotting Stores */}
            {STORES.map(s => (
              <button 
                key={s.id}
                onClick={() => setMapSelection({ type: 'store', data: s })}
                className={`absolute transform -translate-x-1/2 -translate-y-1/2 z-10 transition-transform hover:scale-125 ${mapSelection?.data.id === s.id ? 'scale-150 z-20' : ''}`}
                style={{ left: `${s.x}%`, top: `${s.y}%` }}
                title={s.name}
              >
                <div className="bg-[#E32230] text-white p-1.5 rounded-full shadow-md border-2 border-white flex items-center justify-center">
                  <Building2 className="w-3.5 h-3.5" />
                </div>
              </button>
            ))}

            {/* Plotting Assos */}
            {ASSOCIATIONS.map(a => (
              <button 
                key={a.id}
                onClick={() => setMapSelection({ type: 'asso', data: a })}
                className={`absolute transform -translate-x-1/2 -translate-y-1/2 z-10 transition-transform hover:scale-125 ${mapSelection?.data.id === a.id ? 'scale-150 z-20' : ''}`}
                style={{ left: `${a.x}%`, top: `${a.y}%` }}
                title={a.name}
              >
                <div className="bg-[#002B49] text-white p-1 rounded shadow-md border-2 border-white flex items-center justify-center">
                  <Star className="w-3.5 h-3.5" />
                </div>
              </button>
            ))}
          </div>

          {/* Panneau latéral de détails de la carte */}
          <div className="w-full md:w-96 bg-white rounded-xl border border-slate-200 shadow-sm overflow-y-auto">
            {mapSelection ? (
              <div className="p-5">
                <div className="flex justify-between items-start mb-4">
                  <div>
                    <span className={`text-xs font-bold px-2 py-1 rounded uppercase tracking-wider ${mapSelection.type === 'store' ? 'bg-red-100 text-red-700' : 'bg-blue-100 text-blue-700'}`}>
                      {mapSelection.type === 'store' ? 'Magasin' : 'Association'}
                    </span>
                    <h3 className="font-bold text-xl text-[#6A0012] mt-2">{mapSelection.data.name}</h3>
                    {mapSelection.type === 'store' ? (
                      <p className="text-slate-500 text-sm flex items-center gap-1 mt-1"><MapPin className="w-4 h-4"/>{mapSelection.data.city}</p>
                    ) : (
                      <div className="mt-1">
                        <p className="text-slate-500 text-sm flex items-center gap-1"><MapPin className="w-4 h-4"/>{mapSelection.data.city}</p>
                        <p className="text-slate-500 text-sm flex flex-col mt-2 bg-slate-50 p-2 rounded border border-slate-100">
                          <span className="font-bold">{mapSelection.data.type} - {mapSelection.data.statut}</span>
                          <span className="text-xs text-blue-600 truncate mt-1">{mapSelection.data.email}</span>
                        </p>
                      </div>
                    )}
                  </div>
                  <button onClick={() => setMapSelection(null)} className="text-slate-400 hover:text-slate-700 bg-slate-100 rounded-full p-1"><X className="w-5 h-5"/></button>
                </div>

                {/* Bouton Google Maps Itinéraire si Asso sélectionnée (on simule le départ du magasin) */}
                {mapSelection.type === 'asso' && (
                   <button 
                     onClick={() => openGoogleMapsRoute('Toulouse', mapSelection.data.city)} // Exemple de départ par défaut ou dynamique
                     className="w-full mb-4 bg-slate-100 hover:bg-slate-200 text-slate-700 border border-slate-300 font-bold py-2 rounded-lg flex justify-center items-center gap-2 transition-colors text-sm"
                   >
                     <ExternalLink className="w-4 h-4" /> Calculer itinéraire (Google Maps)
                   </button>
                )}

                <h4 className="font-bold text-sm text-slate-800 border-b border-slate-100 pb-2 mb-3">
                  Historique des déstockages
                </h4>
                
                <div className="flex flex-col gap-3">
                  {(() => {
                    const relevantHistory = mapSelection.type === 'store' 
                      ? HISTORY.filter(h => h.storeId === mapSelection.data.id)
                      : HISTORY.filter(h => h.assoId === mapSelection.data.id);
                    
                    if (relevantHistory.length === 0) return <p className="text-sm text-slate-500 italic bg-slate-50 p-4 rounded text-center">Aucun historique enregistré.</p>;

                    return relevantHistory.map((h, i) => {
                      const target = mapSelection.type === 'store' 
                        ? ASSOCIATIONS.find(a => a.id === h.assoId)
                        : STORES.find(s => s.id === h.storeId);
                      
                      return (
                        <div key={i} className="bg-white p-3 rounded-lg border border-slate-200 shadow-sm">
                          <p className="font-bold text-sm text-[#002B49] mb-1">{target.name}</p>
                          <div className="grid grid-cols-2 gap-2 text-xs text-slate-600 mt-2">
                            <span className="flex items-center gap-1 bg-slate-50 p-1 rounded"><Calendar className="w-3 h-3 text-slate-400"/> {h.date}</span>
                            <span className="flex items-center gap-1 bg-slate-50 p-1 rounded"><Package className="w-3 h-3 text-slate-400"/> {h.quantite}</span>
                            <span className="flex items-center gap-1 col-span-2 bg-slate-50 p-1 rounded"><User className="w-3 h-3 text-slate-400"/> {h.contact}</span>
                            <span className="col-span-2 mt-1 font-semibold text-slate-700">Type : {h.typeProduit}</span>
                          </div>
                        </div>
                      );
                    });
                  })()}
                </div>

                {mapSelection.type === 'store' && (
                  <button 
                    onClick={() => {
                      setSelectedStore(mapSelection.data);
                      setEmailDetails({ produits: '' });
                      setActiveTab('search');
                    }}
                    className="w-full mt-5 bg-[#E32230] text-white font-bold py-3 rounded-lg flex justify-center items-center gap-2 hover:bg-[#c91d2a] shadow-md transition-all"
                  >
                    Gérer ce déstockage <ArrowRight className="w-4 h-4"/>
                  </button>
                )}
              </div>
            ) : (
              <div className="h-full flex flex-col items-center justify-center text-center p-6 text-slate-400 bg-slate-50">
                <MapIcon className="w-16 h-16 mb-4 text-slate-300" />
                <p className="font-medium text-slate-600">Explorez le réseau SUD</p>
                <p className="text-sm mt-2">Cliquez sur un magasin ou une association sur la carte pour voir son historique croisé et calculer des itinéraires.</p>
              </div>
            )}
          </div>
        </div>
      </div>
    );
  };

  return (
    <div className="min-h-screen bg-[#F8F9FA] font-sans text-slate-800">
      
      {/* HEADER PHENIX */}
      <header className="bg-[#E32230] text-white p-4 shadow-md sticky top-0 z-50">
        <div className="max-w-7xl mx-auto flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div className="flex items-center gap-4">
            <div className="bg-white px-3 py-1.5 rounded flex items-center justify-center shadow-sm">
              <span className="text-[#E32230] font-black text-xl tracking-tight leading-none">Phenix</span>
            </div>
            <div>
              <h1 className="text-xl font-bold flex items-center gap-2">COM Fast-Matching</h1>
              <p className="text-xs text-red-100 font-medium">Secteur SUD (Bordeaux - Nice)</p>
            </div>
          </div>
          
          {/* TABS NAVIGATION */}
          <div className="flex bg-[#6A0012] p-1.5 rounded-xl shadow-inner overflow-x-auto">
            <button 
              onClick={() => setActiveTab('dashboard')}
              className={`flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-bold transition-all whitespace-nowrap ${activeTab === 'dashboard' ? 'bg-white text-[#E32230] shadow' : 'text-white hover:bg-white/10'}`}
            >
              <LayoutDashboard className="w-4 h-4" />
              Dashboard Cases
            </button>
            <button 
              onClick={() => setActiveTab('search')}
              className={`flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-bold transition-all whitespace-nowrap ${activeTab === 'search' ? 'bg-white text-[#E32230] shadow' : 'text-white hover:bg-white/10'}`}
            >
              <List className="w-4 h-4" />
              Recherche & Matching
            </button>
            <button 
              onClick={() => setActiveTab('map')}
              className={`flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-bold transition-all whitespace-nowrap ${activeTab === 'map' ? 'bg-white text-[#E32230] shadow' : 'text-white hover:bg-white/10'}`}
            >
              <MapIcon className="w-4 h-4" />
              Map Interactive
            </button>
          </div>
        </div>
      </header>

      <main className="max-w-7xl mx-auto p-4 md:p-6 mt-2">
        
        {activeTab === 'dashboard' && <DashboardView />}
        {activeTab === 'map' && <MapView />}
        
        {activeTab === 'search' && (
          <div className="animate-in fade-in slide-in-from-bottom-4 duration-500">
            {/* RECHERCHE MAGASIN */}
            <div className="bg-white rounded-xl shadow-sm border border-slate-200 p-6 mb-6 relative z-30">
              <label className="text-sm font-bold text-[#6A0012] uppercase tracking-wider mb-3 flex items-center gap-2">
                <Search className="w-4 h-4" /> 
                Cibler un point de vente pour un déstockage
              </label>
              
              <div className="relative">
                <input
                  type="text"
                  className="w-full pl-11 pr-4 py-3.5 bg-slate-50 rounded-lg border border-slate-300 focus:outline-none focus:ring-2 focus:ring-[#E32230] focus:border-transparent transition-all text-lg font-medium"
                  placeholder="Rechercher par nom ou ville (Ex: Leclerc Pessac, Toulouse, Marseille...)"
                  value={searchQuery}
                  onChange={(e) => setSearchQuery(e.target.value)}
                />
                <Building2 className="w-6 h-6 text-slate-400 absolute left-3 top-3.5" />

                {/* Autocomplétion */}
                {searchQuery && (
                  <div className="absolute w-full mt-2 bg-white border border-slate-200 rounded-xl shadow-2xl max-h-72 overflow-y-auto">
                    {filteredStores.length > 0 ? (
                      filteredStores.map(store => (
                        <button
                          key={store.id}
                          onClick={() => { setSelectedStore(store); setSearchQuery(''); }}
                          className="w-full text-left px-5 py-4 hover:bg-red-50 border-b border-slate-100 transition-colors flex items-center justify-between group"
                        >
                          <div>
                            <span className="font-bold text-slate-800 group-hover:text-[#E32230] transition-colors">{store.name}</span>
                            <div className="text-sm text-slate-500 mt-1 flex items-center gap-3">
                              <span className="flex items-center gap-1"><MapPin className="w-3.5 h-3.5" /> {store.city}</span>
                            </div>
                          </div>
                        </button>
                      ))
                    ) : (
                      <div className="px-5 py-4 text-slate-500">Aucun magasin trouvé.</div>
                    )}
                  </div>
                )}
              </div>
            </div>

            {/* RÉSULTATS POUR LE MAGASIN SÉLECTIONNÉ */}
            {selectedStore && (
              <div className="bg-white rounded-xl shadow-sm border border-slate-200 overflow-hidden">
                <div className="bg-slate-800 p-5 text-white flex justify-between items-center">
                  <div>
                    <h2 className="font-black text-2xl tracking-tight">{selectedStore.name}</h2>
                    <p className="text-slate-300 flex items-center gap-1.5 mt-1 font-medium"><MapPin className="w-4 h-4" /> {selectedStore.city}</p>
                  </div>
                  <button onClick={() => setSelectedStore(null)} className="text-slate-400 hover:text-white transition-colors">
                    <X className="w-6 h-6" />
                  </button>
                </div>

                <div className="p-6 bg-slate-50/50">
                  {/* SECTION SUGGESTION PRO-ACTIVE */}
                  {storeAssos.suggested && (
                    <div className="mb-8 relative bg-gradient-to-r from-blue-50 to-white p-1 rounded-xl border border-blue-200 shadow-md">
                      <div className="absolute -top-3 left-4 bg-blue-600 text-white text-xs font-bold px-3 py-1 rounded-full flex items-center gap-1 shadow-sm">
                        <Sparkles className="w-3 h-3" /> Suggestion Pro-Active
                      </div>
                      <div className="bg-white rounded-lg p-5 flex flex-col lg:flex-row items-start lg:items-center justify-between mt-2">
                        <div>
                          <h4 className="font-bold text-lg text-blue-900 flex items-center gap-2">
                            {storeAssos.suggested.name}
                            <span className="text-[10px] uppercase bg-blue-100 text-blue-800 px-2 py-0.5 rounded font-bold border border-blue-200">{storeAssos.suggested.statut}</span>
                          </h4>
                          <p className="text-sm text-slate-600 mt-2 flex items-center gap-2">
                            <Navigation className="w-4 h-4 text-blue-500" />
                            Située à <strong>moins de 30 min</strong> ({storeAssos.suggested.city}), jamais intervenue sur ce magasin.
                          </p>
                        </div>
                        <div className="flex gap-2 mt-4 lg:mt-0 w-full lg:w-auto">
                          <button 
                            onClick={() => openGoogleMapsRoute(selectedStore.city, storeAssos.suggested.city)}
                            className="flex-1 lg:flex-none bg-white border border-blue-300 hover:bg-blue-50 text-blue-700 px-4 py-2.5 rounded-lg font-bold flex items-center justify-center gap-2 transition-colors text-sm shadow-sm"
                          >
                            <MapIcon className="w-4 h-4" /> Itinéraire
                          </button>
                          <button 
                            onClick={() => handleOpenEmail(storeAssos.suggested, selectedStore)}
                            className="flex-1 lg:flex-none bg-blue-600 hover:bg-blue-700 text-white px-5 py-2.5 rounded-lg font-bold flex items-center justify-center gap-2 transition-colors shadow-sm"
                          >
                            <Mail className="w-4 h-4" /> Contacter
                          </button>
                        </div>
                      </div>
                    </div>
                  )}

                  <div className="flex items-center justify-between mb-5 pb-3 border-b border-slate-200">
                    <h3 className="text-lg font-bold text-[#6A0012] flex items-center gap-2">
                      <TrendingUp className="w-5 h-5" />
                      Historique des ramasses (Tri par pertinence)
                    </h3>
                  </div>

                  {storeAssos.history.length > 0 ? (
                    <div className="grid gap-4">
                      {storeAssos.history.map((asso, index) => (
                        <div key={asso.id} className="relative flex flex-col xl:flex-row xl:items-center justify-between p-5 rounded-xl border border-slate-200 hover:border-[#E32230] hover:shadow-md transition-all group bg-white">
                          
                          <div className="absolute -left-3 -top-3 w-8 h-8 rounded-full bg-slate-800 text-white flex items-center justify-center font-bold border-4 border-white shadow-sm">
                            {index + 1}
                          </div>

                          <div className="flex-1 ml-2">
                            <div className="flex items-center gap-3 mb-3">
                              <h4 className="font-bold text-lg text-slate-800 group-hover:text-[#E32230] transition-colors">{asso.name}</h4>
                              <span className="text-[10px] uppercase font-bold px-2 py-0.5 rounded bg-slate-100 text-slate-600 border border-slate-200">{asso.type}</span>
                            </div>

                            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-3 bg-slate-50 p-3 rounded-lg border border-slate-100">
                              <div className="flex flex-col">
                                <span className="text-[10px] text-slate-400 uppercase font-bold flex items-center gap-1"><Calendar className="w-3 h-3"/> Dernier passage</span>
                                <span className="font-semibold text-sm text-slate-800 mt-0.5">{formatDate(asso.date)}</span>
                              </div>
                              <div className="flex flex-col">
                                <span className="text-[10px] text-slate-400 uppercase font-bold flex items-center gap-1"><Package className="w-3 h-3"/> Quantité / Type</span>
                                <span className="font-semibold text-sm text-slate-800 mt-0.5 truncate" title={`${asso.quantite} (${asso.typeProduit})`}>{asso.quantite} ({asso.typeProduit})</span>
                              </div>
                              <div className="flex flex-col">
                                <span className="text-[10px] text-slate-400 uppercase font-bold flex items-center gap-1"><User className="w-3 h-3"/> Contact</span>
                                <span className="font-semibold text-sm text-slate-800 mt-0.5">{asso.contact}</span>
                              </div>
                              <div className="flex flex-col justify-center">
                                <span className={`inline-flex items-center justify-center gap-1.5 px-2.5 py-1 rounded-md text-[11px] font-bold ${asso.pertinenceColor}`}>
                                  Pertinence {asso.pertinenceLabel} ({asso.totalPickups} passages)
                                </span>
                              </div>
                            </div>
                          </div>

                          <div className="mt-4 xl:mt-0 xl:ml-4 flex-shrink-0 flex gap-2 w-full xl:w-auto">
                            <button 
                              onClick={() => openGoogleMapsRoute(selectedStore.city, asso.city)}
                              className="xl:hidden flex-1 bg-slate-100 text-slate-600 border border-slate-300 hover:bg-slate-200 px-4 py-3 rounded-lg font-bold flex items-center justify-center gap-2 transition-all shadow-sm"
                            >
                              <MapIcon className="w-5 h-5" /> Itinéraire
                            </button>
                            <button 
                              onClick={() => handleOpenEmail(asso, selectedStore)}
                              className="flex-[2] xl:flex-none xl:w-full flex items-center justify-center gap-2 bg-white border-2 border-[#E32230] text-[#E32230] hover:bg-[#E32230] hover:text-white px-6 py-3 rounded-lg font-bold transition-all shadow-sm"
                            >
                              <Mail className="w-5 h-5" /> Proposer par Email
                            </button>
                          </div>
                        </div>
                      ))}
                    </div>
                  ) : (
                    <div className="flex flex-col items-center justify-center py-12 text-center bg-white rounded-xl border-2 border-dashed border-slate-200">
                      <AlertCircle className="w-12 h-12 text-slate-300 mb-3" />
                      <p className="font-bold text-lg text-slate-700">Aucun historique de ramasse</p>
                      <p className="text-slate-500">Sélectionnez la suggestion pro-active ci-dessus ou sourcez de nouvelles assos.</p>
                    </div>
                  )}
                </div>
              </div>
            )}
          </div>
        )}
      </main>

      {/* MODALE PRÉPARATION EMAIL GMAIL */}
      {isModalOpen && (
        <div className="fixed inset-0 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center z-50 p-4">
          <div className="bg-white rounded-2xl shadow-2xl max-w-2xl w-full overflow-hidden flex flex-col animate-in fade-in zoom-in duration-200">
            
            <div className="bg-[#E32230] p-5 text-white flex justify-between items-center">
              <div>
                <h3 className="font-bold text-lg flex items-center gap-2">
                  <Mail className="w-5 h-5"/> Envoi de la proposition
                </h3>
                <p className="text-red-100 text-sm mt-0.5">Destinataire : {selectedAssoForEmail?.name}</p>
              </div>
              <button onClick={() => setIsModalOpen(false)} className="hover:bg-white/20 p-1.5 rounded-full transition-colors">
                <X className="w-6 h-6"/>
              </button>
            </div>
            
            <div className="p-6 flex flex-col gap-4">
              <div className="bg-slate-50 border border-slate-200 p-4 rounded-lg flex flex-col gap-3">
                <div>
                  <label className="text-xs font-bold text-slate-500 uppercase">À :</label>
                  <p className="font-medium text-[#002B49] bg-white border border-slate-200 p-2 rounded">{selectedAssoForEmail?.email}</p>
                </div>
                <div>
                  <label className="text-xs font-bold text-slate-500 uppercase">Type de produits (à ajuster si besoin) :</label>
                  <input 
                    type="text" 
                    value={emailDetails.produits}
                    onChange={(e) => setEmailDetails({...emailDetails, produits: e.target.value})}
                    className="w-full border border-slate-300 p-2 rounded font-medium text-slate-700 focus:ring-2 focus:ring-[#E32230] focus:outline-none"
                    placeholder="Ex: Frais, Sec, Fruits & Légumes..."
                  />
                </div>
              </div>

              <div className="border border-slate-300 rounded-lg overflow-hidden flex flex-col h-64 bg-white relative">
                <div className="bg-slate-100 border-b border-slate-200 p-2 text-xs font-bold text-slate-500 flex items-center gap-2">
                  <Sparkles className="w-3 h-3 text-[#E32230]"/> Aperçu du message
                </div>
                <div className="p-4 overflow-y-auto text-sm text-slate-700 whitespace-pre-wrap leading-relaxed">
                  Bonjour,<br/><br/>
                  <strong>{selectedStore?.name}</strong> a un destockage de <strong>{emailDetails.produits || '[Indiquer le produit]'}</strong> à donner.<br/><br/>
                  Est-ce que cela vous intéresse ? Tenez-moi au courant de votre disponibilité pour ce don.<br/><br/>
                  En vous souhaitant une bonne journée,<br/>
                  Bien cordialement,<br/><br/>
                  <div className="text-slate-500 border-l-2 border-slate-200 pl-3 mt-2">
                    <strong className="text-slate-800">Antonin Gueffier</strong><br/>
                    Chargée Des Opérations Sud<br/>
                    <span className="text-[#E32230] font-black">Phenix</span><br/>
                    34 rue du languedoc, 31000 Toulouse<br/>
                    Site. <a href="#" className="text-blue-600 underline">https://wearephenix.com</a><br/>
                    mail. antonin.g@wearephenix.com<br/>
                    mobile. +33 6 44 60 02 73
                  </div>
                </div>
              </div>
              
              <div className="flex justify-end gap-3 mt-2">
                <button 
                  onClick={() => setIsModalOpen(false)} 
                  className="px-5 py-2.5 rounded-lg font-bold text-slate-600 hover:bg-slate-100 border border-transparent transition-colors"
                >
                  Annuler
                </button>
                <button 
                  onClick={sendViaGmail} 
                  className="flex items-center justify-center gap-2 bg-[#E32230] text-white font-bold py-2.5 px-6 rounded-lg hover:bg-[#c91d2a] transition-colors shadow-md"
                >
                  <svg viewBox="0 0 24 24" className="w-5 h-5 fill-current" xmlns="http://www.w3.org/2000/svg">
                    <path d="M24 5.457v13.909c0 .904-.732 1.636-1.636 1.636h-3.819V11.73L12 16.64l-6.545-4.91v9.273H1.636A1.636 1.636 0 0 1 0 19.366V5.457c0-2.023 2.309-3.178 3.927-1.964L5.455 4.64 12 9.548l6.545-4.91 1.528-1.145C21.69 2.28 24 3.434 24 5.457z"/>
                  </svg>
                  Ouvrir et envoyer avec Gmail
                </button>
              </div>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
