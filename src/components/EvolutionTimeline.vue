<template>
  <section class="evolution-section">
    <div class="container">
      <div class="section-header">
        <h2 class="text-gradient">Jejak Evolusi</h2>
        <p>Dari daratan ke lautan: sebuah perjalanan epik selama 50 juta tahun yang mengubah mamalia darat kecil menjadi raksasa penguasa samudra.</p>
      </div>

      <div class="timeline">
        <!-- Node 1: Pakicetus -->
        <div class="timeline-item">
          <div class="timeline-marker"></div>
          <div class="timeline-content glass-panel">
            <div class="content-text">
              <span class="era text-gradient">50 Juta Tahun Lalu</span>
              <h3>Pakicetus</h3>
              <p>
                Nenek moyang paus tidak hidup di air, melainkan di darat. Pakicetus menyerupai anjing atau serigala kecil dengan kuku. Mereka mencari makan di pinggir sungai atau perairan dangkal, dan struktur tulang telinganya memiliki kemiripan unik dengan paus modern.
              </p>
            </div>
            <div class="content-image">
              <img src="/images/pakicetus_art.png" alt="Pakicetus" />
            </div>
          </div>
        </div>

        <!-- Node 2: Ambulocetus -->
        <div class="timeline-item alt">
          <div class="timeline-marker"></div>
          <div class="timeline-content glass-panel">
            <div class="content-image">
              <img src="/images/ambulocetus_art.png" alt="Ambulocetus" />
            </div>
            <div class="content-text">
              <span class="era text-gradient">49 Juta Tahun Lalu</span>
              <h3>Ambulocetus</h3>
              <p>
                Dikenal sebagai "paus yang berjalan". Hewan amfibi ini memiliki tubuh mirip buaya dengan kaki berselaput besar. Mereka bisa berenang dengan kuat di air namun masih mampu bergerak merangkak di daratan.
              </p>
            </div>
          </div>
        </div>

        <!-- Node 3: Basilosaurus -->
        <div class="timeline-item">
          <div class="timeline-marker"></div>
          <div class="timeline-content glass-panel">
            <div class="content-text">
              <span class="era text-gradient">40 Juta Tahun Lalu</span>
              <h3>Basilosaurus</h3>
              <p>
                Transisi telah selesai. Basilosaurus adalah mamalia laut raksasa berbentuk seperti ular atau belut sepanjang 18 meter yang sepenuhnya hidup di air. Kaki belakang mereka menyusut drastis menjadi sangat kecil dan tidak lagi digunakan untuk berjalan.
              </p>
            </div>
            <div class="content-image">
              <img src="/images/basilosaurus_art.png" alt="Basilosaurus" />
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<style scoped>
.evolution-section {
  padding: 8rem 0;
  background: linear-gradient(to bottom, var(--ocean-dark) 0%, #061124 100%);
  position: relative;
}

.section-header {
  text-align: center;
  max-width: 800px;
  margin: 0 auto 6rem;
}

.section-header h2 {
  font-size: clamp(2.5rem, 5vw, 4rem);
  margin-bottom: 1.5rem;
}

.section-header p {
  font-size: 1.2rem;
  color: var(--text-muted);
}

.timeline {
  position: relative;
  max-width: 1000px;
  margin: 0 auto;
}

/* Central Line */
.timeline::before {
  content: '';
  position: absolute;
  top: 0;
  bottom: 0;
  left: 50%;
  width: 2px;
  background: linear-gradient(to bottom, transparent, var(--ocean-cyan), transparent);
  transform: translateX(-50%);
}

.timeline-item {
  position: relative;
  margin-bottom: 6rem;
  width: 100%;
  display: flex;
  justify-content: flex-end;
  padding-right: 50%;
}

.timeline-item.alt {
  justify-content: flex-start;
  padding-right: 0;
  padding-left: 50%;
}

.timeline-marker {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 24px;
  height: 24px;
  background: var(--ocean-dark);
  border: 4px solid var(--ocean-cyan);
  border-radius: 50%;
  z-index: 2;
  box-shadow: 0 0 15px var(--ocean-cyan-glow);
}

.timeline-content {
  width: calc(100% - 3rem);
  margin: 0 3rem;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  transition: transform 0.3s ease;
}

.timeline-item:hover .timeline-content {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.4), 0 0 15px rgba(0, 229, 255, 0.1);
}

.content-text {
  padding: 2rem;
}

.era {
  font-size: 0.9rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 2px;
  display: block;
  margin-bottom: 1rem;
}

.content-text h3 {
  font-size: 2rem;
  margin-bottom: 1rem;
  color: var(--text-main);
}

.content-text p {
  color: var(--text-muted);
  line-height: 1.8;
}

.content-image {
  height: 250px;
  width: 100%;
}

.content-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.timeline-item:hover .content-image img {
  transform: scale(1.05);
}

@media (max-width: 768px) {
  .timeline::before {
    left: 2rem;
  }
  
  .timeline-item, .timeline-item.alt {
    padding: 0 0 0 4rem;
    justify-content: flex-start;
  }
  
  .timeline-marker {
    left: 2rem;
  }
  
  .timeline-content {
    width: 100%;
    margin: 0;
  }
}
</style>
