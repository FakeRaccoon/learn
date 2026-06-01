<template>
  <section id="types" class="types-section">
    <div class="container">
      <div class="section-header">
        <h2 class="text-gradient">Dua Dunia Paus</h2>
        <p>Secara ilmiah, paus dibagi menjadi dua kelompok besar berdasarkan struktur mulut dan cara mereka makan.</p>
      </div>

      <div class="cards-grid">
        <!-- Baleen Whale Card -->
        <div class="type-card glass-panel">
          <div class="card-image">
            <img src="/images/baleen_whale.png" alt="Paus Balin" />
            <div class="image-overlay"></div>
          </div>
          <div class="card-content">
            <h3>Paus Balin <span class="scientific">(Mysticeti)</span></h3>
            <p>
              Kelompok ini tidak memiliki gigi. Sebagai gantinya, mereka memiliki struktur seperti sisir yang disebut <strong>baleen</strong> untuk menyaring plankton dan krill dari air laut.
            </p>
            <ul class="features">
              <li><span class="dot blue"></span> Memiliki dua lubang napas</li>
              <li><span class="dot blue"></span> Ukuran tubuh umumnya lebih besar</li>
              <li><span class="dot blue"></span> Contoh: Paus Biru, Paus Bungkuk</li>
            </ul>
          </div>
        </div>

        <!-- Toothed Whale Card -->
        <div class="type-card glass-panel">
          <div class="card-image">
            <img src="/images/toothed_whale.png" alt="Paus Bergigi" />
            <div class="image-overlay"></div>
          </div>
          <div class="card-content">
            <h3>Paus Bergigi <span class="scientific">(Odontoceti)</span></h3>
            <p>
              Kelompok pemangsa yang dilengkapi dengan gigi tajam. Mereka menggunakan sistem ekolokasi canggih untuk berburu ikan, cumi-cumi raksasa, dan mamalia laut lainnya.
            </p>
            <ul class="features">
              <li><span class="dot cyan"></span> Hanya memiliki satu lubang napas</li>
              <li><span class="dot cyan"></span> Memiliki kemampuan ekolokasi canggih</li>
              <li><span class="dot cyan"></span> Contoh: Paus Sperma, Orca</li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.types-section {
  padding: 8rem 0;
  position: relative;
  background: radial-gradient(circle at right center, rgba(11, 31, 56, 0.8) 0%, transparent 70%);
}

.section-header {
  text-align: center;
  max-width: 800px;
  margin: 0 auto 5rem;
}

.section-header h2 {
  font-size: clamp(2.5rem, 5vw, 4rem);
  margin-bottom: 1.5rem;
}

.section-header p {
  font-size: 1.2rem;
  color: var(--text-muted);
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 3rem;
}

.type-card {
  overflow: hidden;
  transition: transform 0.4s ease, box-shadow 0.4s ease;
  display: flex;
  flex-direction: column;
}

.type-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4), 0 0 20px var(--ocean-cyan-glow);
}

.card-image {
  position: relative;
  height: 300px;
  width: 100%;
  overflow: hidden;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.type-card:hover .card-image img {
  transform: scale(1.1);
}

.image-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 50%;
  background: linear-gradient(to top, rgba(11, 31, 56, 1), transparent);
}

.card-content {
  padding: 2.5rem;
  flex: 1;
  display: flex;
  flex-direction: column;
}

.card-content h3 {
  font-size: 2rem;
  margin-bottom: 1rem;
  display: flex;
  align-items: baseline;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.scientific {
  font-size: 1.1rem;
  color: var(--ocean-cyan);
  font-weight: 400;
  font-style: italic;
}

.card-content p {
  color: var(--text-muted);
  margin-bottom: 2rem;
  flex: 1;
}

.features {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.features li {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-size: 1.05rem;
  color: var(--text-main);
}

.dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  box-shadow: 0 0 10px currentColor;
}

.dot.blue { color: #3b82f6; background: #3b82f6; }
.dot.cyan { color: var(--ocean-cyan); background: var(--ocean-cyan); }

@media (max-width: 768px) {
  .cards-grid {
    grid-template-columns: 1fr;
  }
}
</style>
