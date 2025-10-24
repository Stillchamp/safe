<template>
  <div class="landing dark-theme">
    <!-- Navbar -->
    <header class="navbar">
      <div class="nav-inner">
        <div class="brand">SafeKey</div>
        <button class="nav-toggle" @click="mobileOpen" aria-label="Toggle navigation">
          <span :class="{ open: isNavOpen }"></span>
          <span :class="{ open: isNavOpen }"></span>
          <span :class="{ open: isNavOpen }"></span>
        </button>
        <nav :class="{ open: isNavOpen }">
          
            <a href="#" class="nav-link">Features</a>
          <a href="#" class="nav-link">Security</a>
          <a href="#" class="nav-link">Extension</a>
          <a href="#" class="nav-link">Docs</a>
          <div class="space">
          <a href="#" @click.prevent="isModalOpen = true" class="nav-cta">Join waitlist</a>
          </div>
        </nav>
      </div>
    </header>
          

    <!-- Hero + Carousel -->
    <main class="hero">
      <section class="hero-left">
        <div class="space-y-8">
          <h1 className="text-5xl sm:text-6xl lg:text-7xl font-bold leading-tight">
              <span className="text-lime-400">One</span> Vault<br />
              <span className="text-lime-400">All</span> Your Passwords.
            </h1>
            <p className="text-gray-400 text-lg max-w-xl">
              SafeKey is your decentralized password vault - powered by blockchain and encrypted
              by you. Store everything securely, access from anywhere, and recover anytime.
            </p>

            <div className="flex flex-col sm:flex-row gap-4 button-group">
              <button @click="isModalOpen = true" className="cta-primary px-8 py-4 bg-lime-400 text-black rounded-xl hover:bg-lime-500 transition-all transform hover:scale-105 font-semibold text-lg">
                Join Waitlist
              </button>

              <button className="cta-outline px-8 py-4 border-2 border-lime-400 text-lime-400 rounded-xl hover:bg-lime-400 hover:text-black transition-all font-semibold text-lg">
                Explore how it works
              </button>
            </div>

            <p className="text-sm text-gray-500">
              No third-party access. 100% user-owned.
            </p>
        </div>
      </section>
      
      <!-- end of hero left  -->

      <section class="hero-right">
        <div
          class="carousel"
          @mouseenter="pause"
          @mouseleave="play"
          role="region"
          aria-label="Feature carousel"
        >
          <div class="carousel-viewport">
            <div class="carousel-track" :style="trackStyle">
              <div
                class="carousel-slide"
                v-for="(s, idx) in slides"
                :key="idx"
                :aria-hidden="idx !== current"
              >
                <img :src="s.img" :alt="s.alt" />
                <div class="slide-caption">
                  <h3>{{ s.title }}</h3>
                  <p>{{ s.text }}</p>
                </div>
              </div>
            </div>
          </div>

          <!-- <div class="carousel-controls">
            <button class="control prev" @click="prev" aria-label="Previous slide">‹</button>
            <button class="control next" @click="next" aria-label="Next slide">›</button>
          </div> -->

          <!-- <div class="carousel-indicators">
            <button
              v-for="(s, idx) in slides"
              :key="idx"
              :class="{ active: idx === current }"
              @click="goTo(idx)"
              :aria-label="`Go to slide ${idx + 1}`"
            ></button>
          </div> -->
        </div>
      </section>
    </main>
    <ModalComponent :show="isModalOpen" @close="isModalOpen = false" />
   <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 md:py-20">
      <!-- built for Section -->
      <div class="text-center built mb-16 md:mb-24">
        <h1 class="text-4xl builtTitle sm:text-5xl lg:text-6xl font-bold mb-6 bg-gradient-to-r from-lime-400 to-lime-300 bg-clip-text text-transparent">
          Built for Control
        </h1>
        <p class="text-gray-400 builtSubtitle text-lg md:text-xl max-w-2xl mx-auto">
          You own your vault. No company controls your data.
        </p>
      </div>

      <!-- Features Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6 lg:gap-8">
        <div
          v-for="(feature, index) in features"
          :key="index"
          @mouseover="hoveredCard = index"
          @mouseleave="hoveredCard = null"
          class="border featureCard border-lime-500/50 rounded-2xl p-8 hover:border-lime-400 hover:shadow-lg hover:shadow-lime-500/20 transition-all duration-300 backdrop-blur-sm"
        >
          <div class="flex iconContainer justify-center mb-6">
            <div class="w-20 iconCircle h-20 bg-lime-500 rounded-full flex items-center justify-center text-4xl">
              {{ feature.icon }}
            </div>
          </div>
          <h2 class="text-2xl featureTitle font-semibold mb-3 text-center">
            {{ feature.title }}
          </h2>
          <p class="text-gray-400 featureDesc text-center leading-relaxed">
            {{ feature.description }}
          </p>
        </div>
      </div>
    </section>

<section>
      <!-- Section -->
      <div class="section">
        <h1 class="sectionTitle">
          <span style="color: #a3e635;">Security</span> Made Easy in <span style="color: #a3e635;">Three Steps</span>
        </h1>
        <p class="sectionSubtitle">
          Security doesn't have to be complicated. SafeKey makes it effortless to protect everything you own – in three quick steps.
        </p>
      </div>

      <!-- Steps Grid -->
      <div class="stepsGrid">
        <div
        class="stepCard"
          v-for="(step, index) in steps"
          :key="index"
          @mouseover="hoveredStep = index"
          @mouseleave="hoveredStep = null"
        >
          <div class="stepNumber">{{ step.number }}</div>
          <h2 class="stepTitle">{{ step.title }}</h2>
          <p class="stepDesc">{{ step.description }}</p>
        </div>
      </div>
</section>

    <!-- Footer -->
    <footer class="footer">
      <small>© {{ new Date().getFullYear() }} SafeKey Privacy first</small>
    </footer>
    <!-- Footer -->
    
  </div>
</template>

<script lang="ts">
import { defineComponent, ref, onMounted, onBeforeUnmount, computed } from 'vue';
import ModalComponent from '../components/ModalComponent.vue';

export default defineComponent({
  name: 'HomeView',
  components: { ModalComponent },
  setup() {
    const isNavOpen = ref(false);
    const isModalOpen = ref(false);
    const current = ref(0);
    const slides = ref([
      {
        img: 'https://www.crashplan.com/wp-content/uploads/CrashPlan-2024-Blog-How-Data-Resilience-is-Enabled-by-Cyber-Best-Practices.png.webp',
        alt: 'Secure vault graphic',
        title: 'Encrypted Vault',
        text: 'End-to-end encryption for your keys and secrets.',
      },
      {
        img: 'https://primeengineering.pl/public/uploads/2023/03/Devops-To-Improve-Time-To-Market.jpg',
        alt: 'Integrations',
        title: 'Seamless Integrations',
        text: 'Integrates with CI/CD, cloud providers and more.',
      },
      {
        img: 'https://callroute.com/wp-content/uploads/2024/11/Templates-to-use-for-Camtasia-4.png',
        alt: 'Team collaboration',
        title: 'Team Access Controls',
        text: 'Invite teammates and define granular permissions.',
      },
    ]);
    const features = ref([
  {
    icon: '🔒',
    title: 'You own it',
    description: 'Only you can access and control your data.',
  },
  {
    icon: '🌍',
    title: 'Access Anywhere',
    description: 'Log in from any device, instantly.',
  },
  {
    icon: '✉️',
    title: 'Email Recovery',
    description: 'Secure access to your accounts.',
  },
  {
    icon: '🔐',
    title: 'Always Secure',
    description: 'Enterprise-grade encryption.',
  },
])

    
    const hoveredCard = ref<number | null>(null);

    
    const hoveredStep = ref<number | null>(null);

    // steps data used by the steps grid in the template
    const steps = ref([
      {
        number: 1,
        title: 'Create Vault',
        description: 'Create a vault protected by your passphrase and master key.',
      },
      {
        number: 2,
        title: 'Recover Anytime',
        description: 'Recover access using your recovery key or email restore flow.',
      },
      {
        number: 3,
        title: 'Securely Store',
        description: 'Encrypt and store credentials on decentralized storage.',
      },
      
    ]);

    // inline style object used by the steps grid (:style="styles.*")
    const styles = {
      stepCard: {
        display: 'flex',
        flexDirection: 'column',
        alignItems: 'center',
        background: 'rgba(255,255,255,0.02)',
        borderRadius: '12px',
        padding: '20px',
        margin: '10px',
      },
      stepNumber: {
        fontSize: '20px',
        fontWeight: 700,
        marginBottom: '8px',
        color: '#a3e635',
      },
      stepTitle: {
        fontSize: '18px',
        fontWeight: 600,
        marginBottom: '6px',
      },
      stepDesc: {
        color: '#9ca3af',
        textAlign: 'center',
        lineHeight: '1.4',
      },
    };

    let timer: ReturnType<typeof setInterval> | null = null;
    const intervalMs = 4000;

    const trackStyle = computed(() => ({
      transform: `translateX(-${current.value * 100}%)`,
    }));

    function play() {
      stop();
      timer = setInterval(() => {
        current.value = (current.value + 1) % slides.value.length;
      }, intervalMs);
    }
    function stop() {
      if (timer) {
        clearInterval(timer);
        timer = null;
      }
    }
    function pause() {
      stop();
    }
    function next() {
      current.value = (current.value + 1) % slides.value.length;
      play();
    }
    function prev() {
      current.value = (current.value - 1 + slides.value.length) % slides.value.length;
      play();
    }
    function goTo(idx: number) {
      current.value = idx;
      play();
    }

    function mobileOpen() {
      isNavOpen.value = !isNavOpen.value;
    }

    onMounted(() => {
      play();
      const onResize = () => {
        if (window.innerWidth > 800) isNavOpen.value = false;
      };
      window.addEventListener('resize', onResize);
      onBeforeUnmount(() => {
        window.removeEventListener('resize', onResize);
      });
    });

    onBeforeUnmount(() => {
      stop();
    });

    return {
      isNavOpen,
      isModalOpen,
      mobileOpen,
      slides,
      current,
      next,
      prev,
      goTo,
      pause,
      play,
      trackStyle,
      features,
      hoveredCard,
      hoveredStep,
      steps,
      styles,
    };
  },
});
</script>

<style scoped>

.dark-theme {
  color: #e6edf3;
  display: flex;
  flex-direction: column;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  width: 100%;
}

.space {
  padding: 20px;
  margin-left: 100px;
}

/* Navbar */
.navbar {
  padding: 0.5rem 0;
  position: sticky;
  top: 0;
  z-index: 40;
  width: 100%;
}
.nav-inner {
  width: 100%;
  padding: 0 2rem;
  display: flex;
  gap: 1rem;
  align-items: center;
  justify-content: space-between;
}
.brand {
  font-weight: 700;
  letter-spacing: 0.3px;
  font-size: 1.1rem;
}
nav {
  display: flex;
  gap: 0.75rem;
  align-items: center;
}
.nav-link {
  color: #cfe7ff;
  text-decoration: none;
  padding: 0.3rem 0.5rem;
  border-radius: 6px;
}
.nav-link:hover {
  background: rgba(255,255,255,0.03);
}
.nav-cta {
  text-decoration: none;
   padding: 0.60rem;              
  background-color: #a3e635;      
  color: #000;                    
  border-radius: 0.75rem;         
  transition: all 200ms ease;     
  transform: translateZ(0);      
  font-weight: 400;               
  font-size: 1.125rem;            
  cursor: pointer;
  border: none;
}
.nav-toggle {
  display: none;
  gap: 4px;
  flex-direction: column;
  background: transparent;
  border: 0;
  padding: 6px;
  cursor: pointer;
}
.nav-toggle span {
  display: block;
  width: 22px;
  height: 2px;
  background: #cfe7ff;
  transition: transform 0.2s, opacity 0.2s;
}
.nav-toggle span.open:nth-child(1) { transform: translateY(6px) rotate(45deg); }
.nav-toggle span.open:nth-child(2) { opacity: 0; }
.nav-toggle span.open:nth-child(3) { transform: translateY(-6px) rotate(-45deg); }

/* Hero layout */
.hero {
  width: 100%;
  margin: 2rem 0;
  padding: 1rem 1rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  align-items: center;
}
.hero-left {
  padding: 1rem;
}
.lead {
  color: #9fc7ff;
  margin-top: 0.6rem;
}
.hero-actions {
  margin-top: 1rem;
  display: flex;
  gap: 0.7rem;
  flex-wrap: wrap;
}
.btn {
  padding: 0.6rem 0.9rem;
  border-radius: 8px;
  border: 1px solid rgba(255,255,255,0.06);
  background: rgba(255,255,255,0.02);
  color: #e6edf3;
  cursor: pointer;
}
.btn.primary {
  background: linear-gradient(90deg,#2563eb,#7c3aed);
  border: none;
  color: white;
}
.btn.ghost {
  background: transparent;
  border: 1px solid rgba(255,255,255,0.06);
}

/* Carousel */
.carousel {
  background: linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
  border: 1px solid rgba(255,255,255,0.03);
  border-radius: 12px;
  padding: 12px;
  position: relative;
  overflow: hidden;
}
.carousel-viewport {
  overflow: hidden;
  border-radius: 8px;
}
.carousel-track {
  display: flex;
  transition: transform 500ms ease;
  will-change: transform;
}
.carousel-slide {
  min-width: 100%;
  box-sizing: border-box;
  position: relative;
  color: #e6edf3;
}
.carousel-slide img {
  width: 100%;
  height: 320px;
  object-fit: cover;
  display: block;
  border-radius: 8px;
  filter: saturate(0.95) contrast(1.02);
}
.slide-caption {
  position: absolute;
  left: 1rem;
  bottom: 1rem;
  background: linear-gradient(180deg, rgba(2,6,23,0.45), rgba(2,6,23,0.65));
  padding: 0.6rem 0.8rem;
  border-radius: 8px;
  max-width: calc(100% - 2rem);
}
.carousel-controls .control {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 38px;
  height: 44px;
  background: rgba(0,0,0,0.4);
  border: none;
  color: white;
  font-size: 1.6rem;
  border-radius: 8px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}
.carousel-controls .prev { left: 10px; }
.carousel-controls .next { right: 10px; }

.carousel-indicators {
  display: flex;
  gap: 8px;
  justify-content: center;
  padding: 10px 0 0;
}
.carousel-indicators button {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: rgba(255,255,255,0.12);
  border: none;
  cursor: pointer;
}
.carousel-indicators button.active {
  background: linear-gradient(90deg,#60a5fa,#7c3aed);
  box-shadow: 0 0 8px rgba(124,58,237,0.25);
}

/* Footer */
.footer {
  text-align: center;
  padding: 1.5rem;
  opacity: 0.8;
  margin-top: auto;
}



/* Responsive */
@media (max-width: 900px) {
  .hero {
    grid-template-columns: 1fr;
    padding: 1rem;
  }
  .carousel-slide img {
    height: 260px;
  }
  .nav-toggle {
    display: flex;
  }
  .nav-inner {
    padding: 0 1rem;
  }
  nav {
    position: absolute;
    top: 56px;
    right: 12px;
    background: rgba(4,8,18,0.9);
    border-radius: 8px;
    flex-direction: column;
    padding: 8px;
    display: none;
  }
  nav.open {
    display: flex;
  }
  .nav-link {
    padding: 0.6rem;
  }
  .nav-cta {
    margin-top: 6px;
  }
  .space {
  padding: 0;
  margin: 0;
}
}

@media (max-width: 480px) {
  .carousel-slide img {
    height: 200px;
  }
  .brand {
    font-size: 1rem;
  }
  .nav-inner { gap: 0.5rem; }
  .hero-left h1 { font-size: 1.2rem; }
  .lead { font-size: 0.95rem; }
}

/* large screens */
@media (min-width: 1800px) {
  .nav-inner,
  .hero {
    max-width: 1600px;
    margin-left: auto;
    margin-right: auto;
  }
}

.cta-primary {
  padding: 1rem 2rem;              
  background-color: #a3e635;      
  color: #000;                    
  border-radius: 0.75rem;         
  transition: all 200ms ease;     
  transform: translateZ(0);      
  font-weight: 600;               
  font-size: 1.125rem;            
  cursor: pointer;
  border: none;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.cta-primary:hover {
  background-color: #a3e635;      
  transform: scale(1.05);         
}


.cta-outline {
  padding: 1rem 2rem;
  background: transparent;
  color: #a3e635;
  border: 2px solid #a3e635;
  border-radius: 0.75rem;
  transition: all 200ms ease;
  font-weight: 600;
  font-size: 1.125rem;
  cursor: pointer;
}

.cta-outline:hover {
  background-color: #a3e635;
  color: #000;
  transform: scale(1.02);
}

.text-5xl {
  font-size: 3rem;        
  line-height: 1.1;
}

@media (min-width: 640px) {
  .sm\:text-6xl {         
    font-size: 3.75rem;   
  }
}

@media (min-width: 1024px) {
  .lg\:text-7xl {         
    font-size: 4.5rem;    
  }
  .hero{
    margin-top: -40px;
  }
}

.font-bold { font-weight: 700; }
.leading-tight { line-height: 1.1; }


.text-lime-400 { color: #a3e635; }

.button-group {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 0.75rem; 
}

@media (min-width: 640px) {
  .button-group {
    flex-direction: row;
    align-items: center;
  }
}

.max-w-7xl { max-width: 1280px; }
.mx-auto { margin-left: auto; margin-right: auto; }


.text-center { text-align: center; }
.mt-16 { margin-top: 4rem; }
.gap-8 { gap: 2rem; }

.grid { display: grid; }
.gap-8 { gap: 2rem; }
@media (min-width: 768px) {
  .md\:grid-cols-2 { grid-template-columns: repeat(2, 1fr); }
}

.built {
    text-align: center;
    margin-bottom: 40px;
  }
.builtTitle {
    font-size: clamp(25px, 10vw, 50px);
    font-weight: bold;
    color: #a3e635;
    background: linear-gradient(to right, #a3e635, #d4fc79);
    background-blend-mode: text;
    text-decoration-color: transparent;
    background-clip: text;
  }
  .builtSubtitle {
    color: #9ca3af;
    font-size: 18px;
    max-width: 40rem;
    margin: 0 auto;
  }

  .featureCard {
    border: 1px solid rgba(163, 230, 53, 0.5);
    border-radius: 16px;
    padding: 20px;
    margin: 30px;
    transition: all 0.3s;
    cursor: pointer;
    backdrop-filter: blur(10px);
  }
  .iconContainer {
    display: flex;
    justify-content: center;
    margin-bottom: 24px;
  }
  .iconCircle {
    width: 80px;
    height: 80px;
    background-color: #a3e635;
    padding: 35px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 36px;
  }
  .featureTitle {
    font-size: 20px;
    font-weight: 600;
    margin-bottom: 12px;
    text-align: center;
  }
  .featureDesc {
    color: #9ca3af;
    text-align: center;
    line-height: 1.5;
  }


  .section {
    text-align: center;
    margin-bottom: 80px;
  }
  .sectionTitle {
    font-size: clamp(32px, 10vw, 56px);
    font-weight: bold;
    margin-bottom: 24px;
    line-height: 1.2;
    color: #ffffff;
  }
  .sectionSubtitle {
    color: #9ca3af;
    font-size: 16px;
    max-width: 50rem;
    margin: 0 auto;
    line-height: 1.6;
  }
  .stepsGrid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 32px;
    margin-bottom: 80px;
  }
  .stepCard {
    padding: 48px 32px;
    text-align: center;
    border-right: 1px solid #333333;
    transition: all 0.3s;
    position: relative;
  }
  .stepNumber {
    font-size: 64px;
    font-weight: 700;
    color: #a3e635;
    margin-bottom: 24px;
    line-height: 1;
  }
  .stepTitle {
    font-size: 28px;
    font-weight: 600;
    margin-bottom: 16px;
    color: #ffffff;
  }
  .stepDesc {
    color: #9ca3af;
    font-size: 16px;
    line-height: 1.5;
  }

</style>