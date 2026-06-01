<script setup lang="ts">
import { ref, onMounted } from 'vue';

const isLoaded = ref(false);

onMounted(() => {
  setTimeout(() => {
    isLoaded.value = true;
  }, 100);
});

const tableFacts = [
  { 
    id: 1, 
    number: '01',
    symbol: 'Md',
    title: 'Sejarah Penemuan', 
    desc: 'Diciptakan oleh ilmuwan Rusia Dmitri Mendeleev pada tahun 1869 untuk menyusun unsur-unsur kimia berdasarkan massa atom.' 
  },
  { 
    id: 2, 
    number: '118',
    symbol: 'Og',
    title: 'Total Unsur', 
    desc: 'Saat ini terdapat 118 unsur yang telah dikonfirmasi, dari Hidrogen (H) hingga Oganesson (Og).' 
  },
  { 
    id: 3, 
    number: '18',
    symbol: 'Gr',
    title: 'Golongan & Periode', 
    desc: 'Tabel memiliki 18 kolom vertikal (Golongan) yang memiliki sifat kimia serupa, dan 7 baris horizontal (Periode).' 
  },
  { 
    id: 4, 
    number: '04',
    symbol: 'Bl',
    title: 'Blok S, P, D, F', 
    desc: 'Unsur dibagi menjadi 4 blok berdasarkan subkulit elektron valensi mereka, yang menentukan sifat reaktivitasnya.' 
  }
];

const categories = [
  { name: 'Logam Alkali', color: '#ef4444' },
  { name: 'Logam Transisi', color: '#eab308' },
  { name: 'Halogen', color: '#22c55e' },
  { name: 'Gas Mulia', color: '#3b82f6' }
];

const elementList = [
  "1,H,Hidrogen", "2,He,Helium", "3,Li,Litium", "4,Be,Berilium", "5,B,Boron", "6,C,Karbon", "7,N,Nitrogen", "8,O,Oksigen", "9,F,Fluor", "10,Ne,Neon",
  "11,Na,Natrium", "12,Mg,Magnesium", "13,Al,Aluminium", "14,Si,Silikon", "15,P,Fosfor", "16,S,Belerang", "17,Cl,Klor", "18,Ar,Argon",
  "19,K,Kalium", "20,Ca,Kalsium", "21,Sc,Skandium", "22,Ti,Titanium", "23,V,Vanadium", "24,Cr,Kromium", "25,Mn,Mangan", "26,Fe,Besi", "27,Co,Kobalt", "28,Ni,Nikel", "29,Cu,Tembaga", "30,Zn,Seng", "31,Ga,Galium", "32,Ge,Germanium", "33,As,Arsen", "34,Se,Selenium", "35,Br,Brom", "36,Kr,Kripton",
  "37,Rb,Rubidium", "38,Sr,Stronsium", "39,Y,Itrium", "40,Zr,Zirkonium", "41,Nb,Niobium", "42,Mo,Molibdenum", "43,Tc,Teknesium", "44,Ru,Rutenium", "45,Rh,Rodium", "46,Pd,Paladium", "47,Ag,Perak", "48,Cd,Kadmium", "49,In,Indium", "50,Sn,Timah", "51,Sb,Antimon", "52,Te,Telurium", "53,I,Yodium", "54,Xe,Xenon",
  "55,Cs,Sesium", "56,Ba,Barium", "57,La,Lantanum", "58,Ce,Serium", "59,Pr,Praseodimium", "60,Nd,Neodimium", "61,Pm,Prometium", "62,Sm,Samarium", "63,Eu,Europium", "64,Gd,Gadolinium", "65,Tb,Terbium", "66,Dy,Disprosium", "67,Ho,Holmium", "68,Er,Erbium", "69,Tm,Tulium", "70,Yb,Iterbium", "71,Lu,Lutetium", "72,Hf,Hafnium", "73,Ta,Tantalum", "74,W,Tungsten", "75,Re,Renium", "76,Os,Osmium", "77,Ir,Iridium", "78,Pt,Platina", "79,Au,Emas", "80,Hg,Raksa", "81,Tl,Talium", "82,Pb,Timbal", "83,Bi,Bismut", "84,Po,Polonium", "85,At,Astatin", "86,Rn,Radon",
  "87,Fr,Fransium", "88,Ra,Radium", "89,Ac,Aktinium", "90,Th,Torium", "91,Pa,Protaktinium", "92,U,Uranium", "93,Np,Neptunium", "94,Pu,Plutonium", "95,Am,Amerisium", "96,Cm,Kurium", "97,Bk,Berkelium", "98,Cf,Kalifornium", "99,Es,Einsteinium", "100,Fm,Fermium", "101,Md,Mendelevium", "102,No,Nobelium", "103,Lr,Lawrensium", "104,Rf,Rutherfordium", "105,Db,Dubnium", "106,Sg,Seaborgium", "107,Bh,Bohrium", "108,Hs,Hasium", "109,Mt,Meitnerium", "110,Ds,Darmstadtium", "111,Rg,Roentgenium", "112,Cn,Kopernisium", "113,Nh,Nihonium", "114,Fl,Flerovium", "115,Mc,Moskovium", "116,Lv,Livermorium", "117,Ts,Tenesin", "118,Og,Oganeson"
];

const getCategory = (num: string) => {
  const n = parseInt(num);
  const nonMetals = [1, 2, 6, 7, 8, 9, 10, 15, 16, 17, 18, 34, 35, 36, 53, 54, 85, 86, 117, 118];
  const metalloids = [5, 14, 32, 33, 51, 52, 84];
  
  if (nonMetals.includes(n)) return 'Nonlogam';
  if (metalloids.includes(n)) return 'Metaloid';
  return 'Logam';
};

const elements = elementList.map(e => {
  const [num, sym, name] = e.split(',');
  return { num, sym, name, category: getCategory(num) };
});

const logamElements = elements.filter(e => e.category === 'Logam');
const nonlogamElements = elements.filter(e => e.category === 'Nonlogam');
const metaloidElements = elements.filter(e => e.category === 'Metaloid');

const selectedElement = ref(null);

const specialDetails = {
  1: "Hidrogen adalah unsur paling ringan dan paling melimpah di alam semesta. Ini adalah gas yang sangat mudah terbakar dan merupakan bahan bakar utama bintang.",
  2: "Helium adalah gas mulia yang sangat ringan, tidak berwarna, dan tidak berbau. Sering digunakan untuk mengisi balon cuaca dan balon udara.",
  6: "Karbon adalah dasar dari kehidupan di Bumi, mampu membentuk ikatan organik kompleks. Ditemukan dalam bentuk grafit (pensil) hingga berlian.",
  8: "Oksigen sangat penting untuk pernapasan sebagian besar makhluk hidup dan pembakaran. Merupakan gas penyusun sekitar 21% atmosfer bumi.",
  26: "Besi adalah logam yang sangat umum, menjadi bahan utama untuk membuat baja dan tulang punggung infrastruktur peradaban manusia.",
  79: "Emas adalah logam mulia yang sangat tidak reaktif, berharga, dan sering digunakan dalam perhiasan, koin, serta komponen elektronik kelas atas.",
  92: "Uranium adalah logam radioaktif berat yang utamanya digunakan sebagai bahan bakar dalam reaktor nuklir pembangkit listrik."
};

const selectElement = (el: any) => {
  const detailText = specialDetails[el.num as keyof typeof specialDetails] || `${el.name} (${el.sym}) adalah unsur kimia dengan nomor atom ${el.num}. Unsur ini merupakan bagian penting dari sistem periodik yang mengelompokkan blok bangunan dasar materi di alam semesta.`;
  selectedElement.value = { ...el, detail: detailText };
};

const closeElement = () => {
  selectedElement.value = null;
};

// Drag and Drop Reactions
const reactionResult = ref<any>(null);

const knownReactions = {
  "1,8": { eq: "H + O", formula: "H₂O", name: "Air (Water)", desc: "Reaksi hidrogen dan oksigen menghasilkan air, molekul esensial bagi kehidupan." },
  "11,17": { eq: "Na + Cl", formula: "NaCl", name: "Garam Dapur (Natrium Klorida)", desc: "Logam natrium reaktif dan gas klorin beracun membentuk garam dapur yang aman dikonsumsi." },
  "6,8": { eq: "C + O", formula: "CO₂", name: "Karbon Dioksida", desc: "Reaksi pembakaran karbon dengan oksigen menghasilkan gas karbon dioksida." },
  "8,26": { eq: "Fe + O", formula: "Fe₂O₃", name: "Karat Besi (Besi(III) Oksida)", desc: "Besi yang teroksidasi oleh oksigen menghasilkan karat." },
  "1,17": { eq: "H + Cl", formula: "HCl", name: "Asam Klorida", desc: "Senyawa asam kuat yang digunakan di industri dan ada di dalam lambung." },
  "1,6": { eq: "C + H", formula: "CH₄", name: "Metana", desc: "Senyawa hidrokarbon paling sederhana, komponen utama gas alam." },
  "1,7": { eq: "N + H", formula: "NH₃", name: "Amonia", desc: "Gas berbau tajam yang banyak digunakan dalam pupuk pertanian." },
  "8,79": { eq: "Au + O", formula: "Tidak Bereaksi", name: "Emas Tahan Oksidasi", desc: "Emas sangat tidak reaktif. Ia tidak berkarat atau bereaksi dengan oksigen." },
};

const startDrag = (event: DragEvent, el: any) => {
  if (event.dataTransfer) {
    event.dataTransfer.dropEffect = 'move';
    event.dataTransfer.effectAllowed = 'move';
    event.dataTransfer.setData('element', JSON.stringify(el));
  }
};

const onDrop = (event: DragEvent, targetEl: any) => {
  if (event.dataTransfer) {
    const data = event.dataTransfer.getData('element');
    if (data) {
      try {
        const sourceEl = JSON.parse(data);
        if (sourceEl.num !== targetEl.num) {
          processReaction(sourceEl, targetEl);
        }
      } catch (e) {
        console.error("Drag data error", e);
      }
    }
  }
};

const processReaction = (el1: any, el2: any) => {
  const n1 = parseInt(el1.num);
  const n2 = parseInt(el2.num);
  const key = n1 < n2 ? `${n1},${n2}` : `${n2},${n1}`;
  
  const reaction = knownReactions[key as keyof typeof knownReactions];
  if (reaction) {
    reactionResult.value = {
      isSuccess: true,
      title: "Reaksi Berhasil!",
      el1, el2,
      ...reaction
    };
  } else {
    reactionResult.value = {
      isSuccess: false,
      title: "Reaksi Tidak Spesifik",
      el1, el2,
      formula: "?",
      name: "Tidak Ada Reaksi Utama",
      desc: "Kombinasi kedua unsur ini mungkin tidak bereaksi pada kondisi standar, atau membentuk berbagai senyawa kompleks yang memerlukan katalis."
    };
  }
};

const closeReaction = () => {
  reactionResult.value = null;
};
</script>

<template>
  <div class="science-page">
    <div class="hex-background"></div>
    
    <main class="content-wrapper" :class="{ 'fade-in': isLoaded }">
      <header class="hero">
        <div class="element-icon">
          <span class="atomic-num">1</span>
          <span class="symbol">H</span>
          <span class="name">Hidrogen</span>
        </div>
        <div class="hero-text">
          <h1>Tabel Periodik</h1>
          <p class="subtitle">Sistem Periodik Unsur Kimia</p>
        </div>
      </header>

      <!-- Modal Pop-up -->
      <Transition name="fade-scale">
        <div v-if="selectedElement" class="modal-overlay" @click="closeElement">
          <div class="modal-content" @click.stop>
            <button class="close-btn" @click="closeElement">&times;</button>
            <div class="modal-header">
              <span class="m-num">{{ selectedElement.num }}</span>
              <span class="m-sym">{{ selectedElement.sym }}</span>
            </div>
            <h2 class="m-name">{{ selectedElement.name }}</h2>
            <p class="m-desc">{{ selectedElement.detail }}</p>
          </div>
        </div>
      </Transition>

      <!-- Reaction Pop-up -->
      <Transition name="fade-scale">
        <div v-if="reactionResult" class="modal-overlay reaction-overlay" @click="closeReaction">
          <div class="modal-content reaction-content" :class="{'success': reactionResult.isSuccess}" @click.stop>
            <button class="close-btn" @click="closeReaction">&times;</button>
            <h3 class="reaction-title">{{ reactionResult.title }}</h3>
            
            <div class="reaction-equation">
              <span class="r-elem">{{ reactionResult.el1.sym }}</span>
              <span class="r-plus">+</span>
              <span class="r-elem">{{ reactionResult.el2.sym }}</span>
              <span class="r-arrow">➔</span>
              <span class="r-result">{{ reactionResult.formula }}</span>
            </div>
            
            <h2 class="m-name">{{ reactionResult.name }}</h2>
            <p class="m-desc">{{ reactionResult.desc }}</p>
          </div>
        </div>
      </Transition>

      <div class="category-section">
        <h2 class="cat-title" style="color: #3b82f6;">Logam (Metals)</h2>
        <section class="full-periodic-grid">
          <div v-for="el in logamElements" :key="el.num" class="tiny-element logam" 
               draggable="true" @dragstart="startDrag($event, el)" @dragover.prevent @dragenter.prevent @drop="onDrop($event, el)"
               @click="selectElement(el)" :title="el.name">
            <span class="t-num">{{ el.num }}</span>
            <span class="t-sym">{{ el.sym }}</span>
          </div>
        </section>
      </div>

      <div class="category-section">
        <h2 class="cat-title" style="color: #22c55e;">Nonlogam (Nonmetals)</h2>
        <section class="full-periodic-grid">
          <div v-for="el in nonlogamElements" :key="el.num" class="tiny-element nonlogam" 
               draggable="true" @dragstart="startDrag($event, el)" @dragover.prevent @dragenter.prevent @drop="onDrop($event, el)"
               @click="selectElement(el)" :title="el.name">
            <span class="t-num">{{ el.num }}</span>
            <span class="t-sym">{{ el.sym }}</span>
          </div>
        </section>
      </div>

      <div class="category-section">
        <h2 class="cat-title" style="color: #eab308;">Metaloid (Semilogam)</h2>
        <section class="full-periodic-grid">
          <div v-for="el in metaloidElements" :key="el.num" class="tiny-element metaloid" 
               draggable="true" @dragstart="startDrag($event, el)" @dragover.prevent @dragenter.prevent @drop="onDrop($event, el)"
               @click="selectElement(el)" :title="el.name">
            <span class="t-num">{{ el.num }}</span>
            <span class="t-sym">{{ el.sym }}</span>
          </div>
        </section>
      </div>

      <section class="intro-section">
        <p>
          Tabel periodik adalah tampilan tabular dari unsur-unsur kimia. Ini adalah alat pemersatu dalam ilmu kimia, 
          fisika, dan biologi. Unsur-unsur disusun berdasarkan nomor atom (jumlah proton), konfigurasi elektron, dan sifat kimia berulang.
        </p>
        <div class="category-badges">
          <span v-for="cat in categories" :key="cat.name" class="badge" :style="{ borderColor: cat.color, color: cat.color }">
            {{ cat.name }}
          </span>
        </div>
      </section>

      <section class="element-grid">
        <div 
          v-for="(fact, index) in tableFacts" 
          :key="fact.id" 
          class="element-card"
          :style="{ animationDelay: `${index * 0.15 + 0.3}s` }"
        >
          <div class="element-header">
            <span class="number">{{ fact.number }}</span>
            <span class="element-symbol">{{ fact.symbol }}</span>
          </div>
          <div class="element-body">
            <h3>{{ fact.title }}</h3>
            <p>{{ fact.desc }}</p>
          </div>
        </div>
      </section>
      
      <section class="recipe-section">
        <div class="element-card recipe-card">
          <h2 class="section-title">Resep Fisika Nuklir: Membuat Unsur Baru</h2>
          <div class="recipe-content">
            <div class="recipe-step">
              <div class="step-num">1</div>
              <div class="step-text">
                <h4>Siapkan Target & Proyektil</h4>
                <p>Pilih atom target berat yang stabil (seperti Amerisium atau Berkelium) dan proyektil atom yang lebih ringan (seperti ion Kalsium-48).</p>
              </div>
            </div>
            <div class="recipe-step">
              <div class="step-num">2</div>
              <div class="step-text">
                <h4>Akselerasi Kecepatan Tinggi</h4>
                <p>Masukkan proyektil ke dalam akselerator partikel (siklotron). Gunakan magnet raksasa untuk mempercepat ion hingga 10% kecepatan cahaya.</p>
              </div>
            </div>
            <div class="recipe-step">
              <div class="step-num">3</div>
              <div class="step-text">
                <h4>Tabrakan Fusi Nuklir</h4>
                <p>Tembakkan proyektil tepat sasaran ke lempengan target. Dalam kondisi langka, gaya tolak Coulomb akan tertembus dan kedua inti atom akan melebur (fusi).</p>
              </div>
            </div>
            <div class="recipe-step">
              <div class="step-num">4</div>
              <div class="step-text">
                <h4>Deteksi Unsur Superberat</h4>
                <p>Inti gabungan ini sangat tidak stabil dan akan meluruh dalam hitungan milidetik. Detektor merekam jejak radiasi peluruhannya sebagai bukti penemuan.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="reaction-list-section">
        <h2 class="section-title">Kamus Resep Reaksi Kimia</h2>
        <p class="section-desc">Panduan: Seret (drag) unsur pertama ke unsur kedua di tabel periodik atas untuk menghasilkan senyawa berikut.</p>
        <div class="element-grid">
          <div v-for="(reaction, key) in knownReactions" :key="key" class="element-card reaction-card">
            <div class="r-item-eq">
              <span class="eq-text">{{ reaction.eq }} ➔ </span>
              <span class="r-item-res">{{ reaction.formula }}</span>
            </div>
            <h3>{{ reaction.name }}</h3>
            <p>{{ reaction.desc }}</p>
          </div>
        </div>
      </section>
      
      <footer class="footer">
        <p>Mendeskripsikan Blok Bangunan Alam Semesta</p>
      </footer>
    </main>
  </div>
</template>

<style>
/* Reset and base styles */
:root {
  --text-primary: #f8fafc;
  --text-secondary: #94a3b8;
  --bg-primary: #0f172a;
  --card-bg: #1e293b;
  --border-color: #334155;
  --accent-cyan: #06b6d4;
  --accent-blue: #3b82f6;
}

body {
  margin: 0;
  padding: 0;
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  background-color: var(--bg-primary);
  color: var(--text-primary);
  overflow-x: hidden;
}

.science-page {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

/* Hexagon background pattern */
.hex-background {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background-image: radial-gradient(var(--border-color) 1px, transparent 1px);
  background-size: 30px 30px;
  opacity: 0.2;
  z-index: -1;
}

.content-wrapper {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 1s ease, transform 1s ease;
  max-width: 1000px;
  margin: 0 auto;
  padding: 2rem;
  z-index: 10;
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 100vh;
}

.content-wrapper.fade-in {
  opacity: 1;
  transform: translateY(0);
}

/* Hero Section */
.hero {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 5vh;
  margin-bottom: 2rem;
  text-align: center;
}

.element-icon {
  width: 100px;
  height: 100px;
  border: 2px solid var(--accent-cyan);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  margin-bottom: 2rem;
  background: rgba(6, 182, 212, 0.1);
  box-shadow: 0 0 20px rgba(6, 182, 212, 0.3);
  position: relative;
}

.element-icon .atomic-num {
  position: absolute;
  top: 4px;
  left: 6px;
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.element-icon .symbol {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--accent-cyan);
  line-height: 1;
}

.element-icon .name {
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-top: 4px;
}

.hero-text h1 {
  font-size: 3.5rem;
  font-weight: 800;
  margin: 0;
  background: linear-gradient(135deg, #fff, var(--accent-cyan));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: -1px;
}

.hero-text .subtitle {
  font-size: 1.25rem;
  color: var(--accent-cyan);
  margin-top: 0.5rem;
  font-weight: 500;
  letter-spacing: 2px;
  text-transform: uppercase;
}

/* Intro Section */
.intro-section {
  text-align: center;
  max-width: 800px;
  margin-bottom: 4rem;
  font-size: 1.1rem;
  line-height: 1.7;
  color: var(--text-secondary);
}

.category-badges {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
  margin-top: 1.5rem;
}

.badge {
  padding: 0.25rem 1rem;
  border: 1px solid;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  background: rgba(15, 23, 42, 0.5);
}

/* Info Grid */
.element-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
  width: 100%;
}

.element-card {
  background: var(--card-bg);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 1.5rem;
  transition: all 0.3s ease;
  opacity: 0;
  animation: card-appear 0.6s ease forwards;
  display: flex;
  flex-direction: column;
}

.element-card:hover {
  transform: translateY(-5px);
  border-color: var(--accent-cyan);
  box-shadow: 0 10px 30px rgba(6, 182, 212, 0.15);
}

@keyframes card-appear {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.element-header {
  display: flex;
  align-items: baseline;
  margin-bottom: 1rem;
  border-bottom: 1px solid var(--border-color);
  padding-bottom: 0.5rem;
}

.element-header .number {
  font-size: 0.875rem;
  color: var(--text-secondary);
  margin-right: 0.5rem;
}

.element-header .element-symbol {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-primary);
}

.element-card:hover .element-symbol {
  color: var(--accent-cyan);
}

.element-body h3 {
  color: var(--text-primary);
  margin-top: 0;
  font-size: 1.1rem;
  font-weight: 600;
  margin-bottom: 0.75rem;
}

.element-body p {
  color: var(--text-secondary);
  line-height: 1.5;
  margin-bottom: 0;
  font-size: 0.95rem;
}

.footer {
  margin-top: 5rem;
  padding: 3rem 0 1rem;
  color: var(--text-secondary);
  font-size: 0.875rem;
  text-align: center;
  border-top: 1px solid var(--border-color);
  width: 100%;
}

/* Full Element Grid */
.full-periodic-grid {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 4px;
  max-width: 900px;
  margin: 0 auto 3rem auto;
}

.tiny-element {
  width: 42px;
  height: 42px;
  background: rgba(30, 41, 59, 0.7);
  border: 1px solid var(--border-color);
  border-radius: 4px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
  cursor: pointer;
}

.tiny-element:hover {
  background: rgba(6, 182, 212, 0.2);
  border-color: var(--accent-cyan);
  transform: scale(1.2);
  z-index: 2;
}

.t-num {
  font-size: 0.55rem;
  color: var(--text-secondary);
}

.t-sym {
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--text-primary);
}

.tiny-element:hover .t-sym {
  color: var(--accent-cyan);
}

/* Category Specific Styles */
.category-section {
  width: 100%;
  max-width: 900px;
  margin: 0 auto;
}

.cat-title {
  text-align: left;
  font-size: 1.25rem;
  margin-bottom: 0.5rem;
  border-bottom: 1px solid var(--border-color);
  padding-bottom: 0.5rem;
}

.tiny-element.logam { border-bottom: 2px solid #3b82f6; }
.tiny-element.nonlogam { border-bottom: 2px solid #22c55e; }
.tiny-element.metaloid { border-bottom: 2px solid #eab308; }

.tiny-element.logam:hover { border-color: #3b82f6; box-shadow: 0 5px 15px rgba(59, 130, 246, 0.3); }
.tiny-element.nonlogam:hover { border-color: #22c55e; box-shadow: 0 5px 15px rgba(34, 197, 94, 0.3); }
.tiny-element.metaloid:hover { border-color: #eab308; box-shadow: 0 5px 15px rgba(234, 179, 8, 0.3); }

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0; left: 0; width: 100%; height: 100%;
  background: rgba(15, 23, 42, 0.85);
  backdrop-filter: blur(5px);
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-content {
  background: var(--card-bg);
  border: 1px solid var(--accent-cyan);
  border-radius: 12px;
  padding: 2.5rem;
  max-width: 450px;
  width: 90%;
  position: relative;
  text-align: center;
  box-shadow: 0 15px 40px rgba(6, 182, 212, 0.2);
}

.close-btn {
  position: absolute;
  top: 15px; right: 20px;
  background: none;
  border: none;
  color: var(--text-secondary);
  font-size: 2rem;
  cursor: pointer;
  transition: color 0.2s;
}

.close-btn:hover {
  color: #ef4444;
}

.modal-header {
  display: flex;
  align-items: baseline;
  justify-content: center;
  margin-bottom: 0.5rem;
}

.m-num {
  font-size: 1.5rem;
  color: var(--text-secondary);
  margin-right: 0.5rem;
}

.m-sym {
  font-size: 4rem;
  font-weight: 800;
  color: var(--accent-cyan);
}

.m-name {
  font-size: 1.5rem;
  color: var(--text-primary);
  margin-top: 0;
  margin-bottom: 1.5rem;
  letter-spacing: 1px;
}

.m-desc {
  color: var(--text-secondary);
  line-height: 1.6;
  font-size: 1.05rem;
}

/* Modal Animation */
.fade-scale-enter-active,
.fade-scale-leave-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.fade-scale-enter-from,
.fade-scale-leave-to {
  opacity: 0;
  transform: scale(0.95);
}

/* Reaction Styles */
.reaction-overlay {
  background: rgba(10, 10, 10, 0.9);
}

.reaction-content {
  border-color: #ef4444;
  box-shadow: 0 15px 40px rgba(239, 68, 68, 0.2);
}

.reaction-content.success {
  border-color: #22c55e;
  box-shadow: 0 15px 40px rgba(34, 197, 94, 0.2);
}

.reaction-title {
  color: var(--text-secondary);
  font-size: 1rem;
  text-transform: uppercase;
  letter-spacing: 2px;
  margin-top: 0;
  margin-bottom: 2rem;
}

.reaction-equation {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 2rem;
}

.r-elem {
  width: 60px;
  height: 60px;
  background: var(--bg-primary);
  border: 2px solid var(--border-color);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5rem;
  font-weight: bold;
  color: #fff;
}

.r-plus, .r-arrow {
  font-size: 1.5rem;
  color: var(--text-secondary);
  font-weight: bold;
}

.r-result {
  font-size: 2.5rem;
  font-weight: 800;
  color: var(--accent-cyan);
}

.reaction-content.success .r-result {
  color: #22c55e;
}

.reaction-content:not(.success) .r-result {
  color: #ef4444;
}

/* Recipe Section */
.recipe-section {
  width: 100%;
  max-width: 800px;
  margin: 2rem auto 4rem auto;
}

.recipe-card {
  padding: 2.5rem;
  border-color: var(--accent-cyan);
}

.recipe-card .section-title {
  color: #fff;
  margin-top: 0;
  margin-bottom: 2rem;
  text-align: center;
  font-size: 1.8rem;
  letter-spacing: 1px;
}

.recipe-step {
  display: flex;
  margin-bottom: 1.5rem;
  align-items: flex-start;
}

.recipe-step:last-child {
  margin-bottom: 0;
}

.step-num {
  background: rgba(6, 182, 212, 0.15);
  color: var(--accent-cyan);
  min-width: 40px;
  height: 40px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 800;
  font-size: 1.25rem;
  margin-right: 1.5rem;
  border: 1px solid var(--accent-cyan);
}

.step-text h4 {
  margin: 0 0 0.5rem 0;
  color: var(--text-primary);
  font-size: 1.15rem;
}

.step-text p {
  margin: 0;
  color: var(--text-secondary);
  line-height: 1.6;
  font-size: 0.95rem;
}

/* Reaction List */
.reaction-list-section {
  width: 100%;
  max-width: 1000px;
  margin: 2rem auto 4rem auto;
}

.section-desc {
  text-align: center;
  color: var(--text-secondary);
  margin-bottom: 2rem;
  font-size: 1.1rem;
}

.reaction-card {
  border-top: 3px solid var(--accent-cyan);
}

.r-item-eq {
  display: flex;
  align-items: baseline;
  margin-bottom: 1rem;
  border-bottom: 1px solid var(--border-color);
  padding-bottom: 0.5rem;
}

.eq-text {
  font-size: 1.25rem;
  font-weight: 600;
  color: var(--text-secondary);
  margin-right: 0.5rem;
}

.r-item-res {
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--accent-cyan);
}

/* Responsive */
@media (max-width: 768px) {
  .hero-text h1 {
    font-size: 2.5rem;
  }
}
</style>

