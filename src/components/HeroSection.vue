<template>
  <section class="hero">
    <div class="hero-bg">
      <img src="/images/hero_whale_bg.png" alt="Majestic Blue Whale" />
      <div class="overlay"></div>
    </div>
    
    <div class="container hero-content">
      <h1 class="title text-gradient">Keajaiban Paus</h1>
      <p class="subtitle">Mengenal Raksasa Lautan dan Evolusinya</p>
      
      <a href="#types" class="scroll-btn glass-panel">
        Mulai Menjelajah
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m6 9 6 6 6-6"/></svg>
      </a>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
}

.hero-bg img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transform: scale(1.05);
  animation: slowZoom 20s infinite alternate linear;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(
    to bottom,
    rgba(2, 8, 19, 0.3) 0%,
    rgba(2, 8, 19, 0.8) 80%,
    var(--ocean-dark) 100%
  );
}

.hero-content {
  position: relative;
  z-index: 2;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  margin-top: 10vh;
}

.title {
  font-size: clamp(3rem, 8vw, 6rem);
  letter-spacing: -2px;
  margin: 0;
  text-shadow: 0 0 40px rgba(0, 229, 255, 0.3);
  animation: fadeUp 1s ease-out;
}

.subtitle {
  font-size: clamp(1.2rem, 3vw, 1.8rem);
  color: var(--text-muted);
  max-width: 600px;
  font-weight: 300;
  animation: fadeUp 1s ease-out 0.2s both;
}

.scroll-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem 2rem;
  color: var(--ocean-cyan);
  text-decoration: none;
  font-weight: 600;
  font-size: 1.1rem;
  border-radius: 30px;
  transition: all 0.3s ease;
  animation: fadeUp 1s ease-out 0.4s both, float 3s ease-in-out infinite;
  margin-top: 2rem;
}

.scroll-btn:hover {
  background: rgba(0, 229, 255, 0.1);
  box-shadow: 0 0 20px rgba(0, 229, 255, 0.2);
  transform: translateY(-2px);
}

@keyframes slowZoom {
  0% { transform: scale(1); }
  100% { transform: scale(1.1); }
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
</style>
