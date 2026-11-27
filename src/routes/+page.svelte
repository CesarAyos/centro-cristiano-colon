<script>
  import { onMount, onDestroy } from 'svelte';
  import Footer from '../components/Footer.svelte';
  import { setupReveals } from '$lib/reveal.js';
  import '$lib/public.css';

  const slides = [
    {
      img: '/carru2.jpg',
      fallback:
        'https://images.unsplash.com/photo-1509099836639-18ba1795216d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1400&q=80',
      caption: 'Cultos que transforman vidas',
      sub: 'Únete a nuestra familia de fe',
    },
    {
      img: '/carru1.jpg',
      fallback:
        'https://images.unsplash.com/photo-1511795409834-ef04bbd61622?ixlib=rb-4.0.3&auto=format&fit=crop&w=1400&q=80',
      caption: 'Alabanza y adoración',
      sub: 'Un ambiente de encuentro con Dios',
    },
    {
      img: '/carru3.jpg',
      fallback:
        'https://images.unsplash.com/photo-1533174072545-7a4b6ad7a6c3?ixlib=rb-4.0.3&auto=format&fit=crop&w=1400&q=80',
      caption: 'Una comunidad con propósito',
      sub: 'Ganar, edificar y enviar',
    },
  ];

  const anniversaryImages = Array.from({ length: 16 }, (_, idx) => {
    const num = idx + 1;
    let stage = 'celebracion';
    let stageLabel = 'Fiesta y gratitud';

    if (num <= 6) {
      stage = 'cimientos';
      stageLabel = 'Raíces y memoria';
    } else if (num <= 12) {
      stage = 'comunion';
      stageLabel = 'Presencia y familia';
    }

    return {
      index: idx,
      num,
      src: `/aniversario/${num}.jpg`,
      stage,
      stageLabel,
      label: `Recuerdo ${String(num).padStart(2, '0')} · 19.º Aniversario`,
    };
  });

  const chapters = [
    { id: 'all', label: 'Todos (16)' },
    { id: 'cimientos', label: '01–06 · Raíces' },
    { id: 'comunion', label: '07–12 · Familia' },
    { id: 'celebracion', label: '13–16 · Celebración' },
  ];

  const services = [
    {
      day: 'Martes',
      title: 'Visión · Evaluación · Agenda',
      img: '/vea.jpg',
      times: ['5:45 PM'],
    },
    {
      day: 'Miércoles',
      title: 'Culto de Empoderamiento y Gloria',
      img: '/miercoles.jpg',
      times: ['5:45 PM'],
    },
    {
      day: 'Sábados',
      title: 'Ensayos y Culto de Jóvenes',
      img: '/sabado.jpg',
      times: ['2:00 PM', '5:00 PM', '6:00 PM'],
    },
    {
      day: 'Domingos',
      title: 'Devocional y Mañana de Bendición',
      img: '/domingo.jpg',
      times: ['8:45 AM', '9:00 AM', '10:30 AM'],
    },
  ];

  const ministries = [
    {
      icon: 'fa-child-reaching',
      title: 'Ministerio de Niños',
      text: 'Un espacio seguro y lleno de alegría donde los niños aprenden de Jesús de forma creativa y divertida.',
    },
    {
      icon: 'fa-fire-flame-curved',
      title: 'Ministerio de Jóvenes',
      text: 'Una generación apasionada por Dios, con cultos y encuentros que fortalecen la fe de nuestros jóvenes.',
    },
    {
      icon: 'fa-music',
      title: 'Ministerio de Alabanza',
      text: 'Adoración genuina a través de la música y el canto, conduciendo a la congregación a la presencia de Dios.',
    },
    {
      icon: 'fa-drum',
      title: 'Ministerio de Danza',
      text: 'Un ministerio de adoración en movimiento que expresa con gozo la gloria y la libertad de Dios.',
    },
  ];

  let active = 0;
  let timer;

  // Estado del 19.º Aniversario
  let selectedChapter = 'all';
  let spotlightIndex = 0;
  let autoPlayAnniv = true;
  let annivTimer;
  let lightboxIndex = null;
  let pointerX = 50;
  let pointerY = 25;

  $: filteredAnniv =
    selectedChapter === 'all'
      ? anniversaryImages
      : anniversaryImages.filter((item) => item.stage === selectedChapter);

  function selectChapter(id) {
    selectedChapter = id;
    const list =
      id === 'all'
        ? anniversaryImages
        : anniversaryImages.filter((item) => item.stage === id);
    if (list.length > 0 && !list.some((item) => item.index === spotlightIndex)) {
      spotlightIndex = list[0].index;
    }
  }

  function stepSpotlight(delta) {
    const pool = filteredAnniv.length ? filteredAnniv : anniversaryImages;
    const pos = pool.findIndex((item) => item.index === spotlightIndex);
    const nextPos =
      pos === -1 ? 0 : (pos + delta + pool.length) % pool.length;
    spotlightIndex = pool[nextPos].index;
  }

  function startAnnivTimer() {
    clearInterval(annivTimer);
    if (!autoPlayAnniv || lightboxIndex !== null) return;
    annivTimer = setInterval(() => {
      stepSpotlight(1);
    }, 3800);
  }

  function toggleAutoPlay() {
    autoPlayAnniv = !autoPlayAnniv;
    if (autoPlayAnniv) {
      startAnnivTimer();
    } else {
      clearInterval(annivTimer);
    }
  }

  function handleAnnivMouseMove(e) {
    const rect = e.currentTarget.getBoundingClientRect();
    pointerX = ((e.clientX - rect.left) / rect.width) * 100;
    pointerY = ((e.clientY - rect.top) / rect.height) * 100;
  }

  function handleCardTilt(e) {
    const card = e.currentTarget;
    const rect = card.getBoundingClientRect();
    const x = (e.clientX - rect.left) / rect.width - 0.5;
    const y = (e.clientY - rect.top) / rect.height - 0.5;
    card.style.setProperty('--rx', `${(-y * 9).toFixed(2)}deg`);
    card.style.setProperty('--ry', `${(x * 11).toFixed(2)}deg`);
  }

  function resetCardTilt(e) {
    const card = e.currentTarget;
    card.style.setProperty('--rx', '0deg');
    card.style.setProperty('--ry', '0deg');
  }

  function go(n) {
    active = (n + slides.length) % slides.length;
  }

  function next() {
    go(active + 1);
  }

  function prev() {
    go(active - 1);
  }

  function startTimer() {
    timer = setInterval(() => next(), 6500);
  }

  function pause() {
    clearInterval(timer);
  }

  function resume() {
    clearInterval(timer);
    startTimer();
  }

  function openLightbox(index) {
    lightboxIndex = index;
    clearInterval(annivTimer);
  }

  function closeLightbox() {
    lightboxIndex = null;
    startAnnivTimer();
  }

  function nextPhoto(e) {
    e?.stopPropagation();
    if (lightboxIndex === null) return;
    lightboxIndex = (lightboxIndex + 1) % anniversaryImages.length;
    spotlightIndex = lightboxIndex;
  }

  function prevPhoto(e) {
    e?.stopPropagation();
    if (lightboxIndex === null) return;
    lightboxIndex =
      (lightboxIndex - 1 + anniversaryImages.length) % anniversaryImages.length;
    spotlightIndex = lightboxIndex;
  }

  function handleKeydown(e) {
    if (lightboxIndex === null) return;
    if (e.key === 'Escape') closeLightbox();
    if (e.key === 'ArrowRight') nextPhoto();
    if (e.key === 'ArrowLeft') prevPhoto();
  }

  function handleImgFallback(e) {
    if (e.currentTarget.dataset.fallbackApplied) return;
    e.currentTarget.dataset.fallbackApplied = 'true';
    e.currentTarget.src = '/logo.png';
  }

  let destroyReveals = () => {};

  onMount(() => {
    destroyReveals = setupReveals();
    startTimer();
    startAnnivTimer();
    window.addEventListener('keydown', handleKeydown);
  });

  onDestroy(() => {
    clearInterval(timer);
    clearInterval(annivTimer);
    destroyReveals();
    if (typeof window !== 'undefined') {
      window.removeEventListener('keydown', handleKeydown);
    }
  });
</script>

<div class="public-site">
  <!-- ===================== HERO ===================== -->
  <section class="cc-hero">
    <div class="cc-hero__bg">
      <img src="/logo.png" alt="" aria-hidden="true" />
    </div>
    <span class="cc-hero__glow cc-hero__glow--one" aria-hidden="true"></span>
    <span class="cc-hero__glow cc-hero__glow--two" aria-hidden="true"></span>

    <div class="cc-container cc-hero__content">
      <p class="cc-hero__overline">
        <i class="fa-solid fa-cross"></i>
        Bienvenidos a nuestra casa de oración
      </p>
      <h1 class="cc-hero__title">
        Centro Cristiano Misión Global <span>Colón</span>
      </h1>
      <p class="cc-hero__subtitle">Un lugar para un momento espiritual</p>
      <p class="cc-hero__text">
        Somos una comunidad de fe comprometida con el crecimiento espiritual y
        el servicio a nuestra comunidad. Únete a nosotros en este camino de fe.
      </p>
      <div class="cc-hero__actions">
        <a
          class="cc-btn"
          href="https://wa.me/584247187229?&text=Me%20gustar%C3%ADa%20obtener%20m%C3%A1s%20informaci%C3%B3n%20sobre%20la%20iglesia."
          target="_blank"
          rel="noopener"
        >
          <i class="fa-brands fa-whatsapp"></i>Contáctanos
        </a>
        <a class="cc-btn cc-btn--ghost" href="/ubicanos">
          <i class="fa-solid fa-location-dot"></i>Ven a visitarnos
        </a>
      </div>
    </div>

    <a class="cc-hero__scroll" href="#aniversario" aria-label="Bajar">
      <span></span>
    </a>
  </section>

    <!-- ===================== ANIVERSARIO 19 AÑOS ===================== -->
  <section class="cc-anniversary-banner" id="aniversario" aria-label="19.º aniversario">
    <img
      src="/aniversario/19-aniversario.jpg"
      alt="19 aniversario — 19 años caminando en gracia"
      width="1280"
      height="720"
      fetchpriority="high"
    />
  </section>

 

  <!-- ===================== CARROUSEL ===================== -->
  <section class="cc-carousel-wrap" id="carousel">
    <div class="cc-container">
      <div
        class="cc-carousel"
        on:mouseenter={pause}
        on:mouseleave={resume}
        role="region"
        aria-label="Galería de la iglesia"
      >
        {#each slides as slide, i}
          <div class="cc-slide" class:is-active={i === active} aria-hidden={i !== active}>
            <img
              src={slide.img}
              alt={slide.caption}
              on:error={(e) => {
                if (!e.currentTarget.dataset.fb) {
                  e.currentTarget.dataset.fb = '1';
                  e.currentTarget.src = slide.fallback;
                }
              }}
            />
            <div class="cc-slide__shade"></div>
            <div class="cc-slide__caption">
              <p class="cc-slide__sub">{slide.sub}</p>
              <h3 class="cc-slide__title">{slide.caption}</h3>
            </div>
          </div>
        {/each}

        <button class="cc-carousel__arrow cc-carousel__arrow--prev" type="button" on:click={prev} aria-label="Anterior">
          <i class="fa-solid fa-arrow-left"></i>
        </button>
        <button class="cc-carousel__arrow cc-carousel__arrow--next" type="button" on:click={next} aria-label="Siguiente">
          <i class="fa-solid fa-arrow-right"></i>
        </button>

        <div class="cc-carousel__dots">
          {#each slides as _, i}
            <button
              class:is-active={i === active}
              type="button"
              on:click={() => go(i)}
              aria-label={`Ir a la diapositiva ${i + 1}`}
            ></button>
          {/each}
        </div>
      </div>
    </div>
  </section>

  <!-- ===================== SERVICIOS ===================== -->
  <section class="cc-section cc-services">
    <div class="cc-container">
      <div class="cc-head cc-reveal">
        <span class="cc-overline">Ven y adora con nosotros</span>
        <h2 class="cc-section-title">Nuestros Servicios Semanales</h2>
        <p class="cc-section-sub">
          Te esperamos en cualquiera de nuestras reuniones durante la semana para
          crecer juntos en fe.
        </p>
      </div>

      <div class="row g-4">
        {#each services as service, i}
          <div class="col-lg-3 col-md-6">
            <article class="cc-service cc-reveal cc-d{i + 1}">
              <div class="cc-service__media">
                <img src={service.img} alt={`Servicio de ${service.day}`} loading="lazy" />
                <span class="cc-service__day">{service.day}</span>
              </div>
              <div class="cc-service__body">
                <h3>{service.title}</h3>
                <div class="cc-service__times">
                  {#each service.times as t}
                    <span>{t}</span>
                  {/each}
                </div>
              </div>
            </article>
          </div>
        {/each}
      </div>
    </div>
  </section>



  <section
    class="cc-section cc-anniversary"
    aria-label="Memorias del 19.º aniversario"
    style="--px: {pointerX}%; --py: {pointerY}%;"
    on:mousemove={handleAnnivMouseMove}
  >
    <div class="cc-anniversary__ambient" aria-hidden="true"></div>
    <div class="cc-anniversary__ring" aria-hidden="true">19</div>

    <div class="cc-container cc-anniversary__inner">
      <div class="cc-anniversary__header cc-reveal">
        <span class="cc-anniversary__badge">
          <i class="fa-solid fa-crown"></i>
          19.º Aniversario · 16 Memorias
        </span>
        <span class="cc-overline">Nuestra Historia</span>
        <h2 class="cc-section-title">Diecinueve Años Caminando en Gracia</h2>
        <p class="cc-section-sub">
          Explora los momentos especiales de nuestro aniversario: recorre el
          escenario destacado, filtra por etapas o abre cualquier fotografía a
          pantalla completa.
        </p>
      </div>

      <div class="cc-spotlight cc-reveal">
        <div class="cc-spotlight__stage" on:click={() => openLightbox(spotlightIndex)}>
          {#each anniversaryImages as photo}
            <img
              src={photo.src}
              alt={photo.label}
              class="cc-spotlight__img"
              class:is-current={photo.index === spotlightIndex}
              on:error={handleImgFallback}
            />
          {/each}
          <div class="cc-spotlight__scrim"></div>

          <div class="cc-spotlight__meta">
            <span class="cc-spotlight__tag">{anniversaryImages[spotlightIndex].stageLabel}</span>
            <h3 class="cc-spotlight__title">{anniversaryImages[spotlightIndex].label}</h3>
          </div>

          <button
            type="button"
            class="cc-spotlight__expand"
            on:click|stopPropagation={() => openLightbox(spotlightIndex)}
            aria-label="Ampliar foto destacada"
          >
            <i class="fa-solid fa-up-right-and-down-left-from-center"></i>
          </button>
        </div>

        <aside class="cc-spotlight__aside">
          <div class="cc-spotlight__controls">
            <button type="button" class="cc-pill-btn" on:click={() => stepSpotlight(-1)} aria-label="Recuerdo anterior">
              <i class="fa-solid fa-arrow-left"></i>
            </button>
            <button type="button" class="cc-pill-btn" class:is-active={autoPlayAnniv} on:click={toggleAutoPlay}>
              <i class="fa-solid {autoPlayAnniv ? 'fa-pause' : 'fa-play'}"></i>
              <span>{autoPlayAnniv ? 'Pausar pase' : 'Reproducir'}</span>
            </button>
            <button type="button" class="cc-pill-btn" on:click={() => stepSpotlight(1)} aria-label="Siguiente recuerdo">
              <i class="fa-solid fa-arrow-right"></i>
            </button>
          </div>

          <p class="cc-spotlight__counter">
            <strong>{String(spotlightIndex + 1).padStart(2, '0')}</strong>
            <span>/ 16</span>
          </p>

          <div class="cc-filmstrip" role="tablist" aria-label="Tira de fotos del aniversario">
            {#each anniversaryImages as thumb}
              <button
                type="button"
                class="cc-filmstrip__item"
                class:is-selected={thumb.index === spotlightIndex}
                on:click={() => (spotlightIndex = thumb.index)}
                aria-label={`Seleccionar ${thumb.label}`}
              >
                <img src={thumb.src} alt={thumb.label} loading="lazy" on:error={handleImgFallback} />
              </button>
            {/each}
          </div>
        </aside>
      </div>

      <div class="cc-chapters cc-reveal" role="group" aria-label="Filtrar recuerdos por etapa">
        {#each chapters as ch}
          <button
            type="button"
            class="cc-chapter-btn"
            class:is-active={selectedChapter === ch.id}
            on:click={() => selectChapter(ch.id)}
          >
            {ch.label}
          </button>
        {/each}
      </div>

      {#key selectedChapter}
        <div class="cc-anniversary__grid is-entering">
          {#each filteredAnniv as item, idx}
            <button
              type="button"
              class="cc-anniversary-card"
              class:cc-anniversary-card--featured={selectedChapter === 'all' && (idx === 0 || idx === 7)}
              class:is-spotlight={item.index === spotlightIndex}
              style="--stagger: {Math.min(idx * 45, 420)}ms;"
              on:mousemove={handleCardTilt}
              on:mouseleave={resetCardTilt}
              on:mouseenter={() => (spotlightIndex = item.index)}
              on:click={() => openLightbox(item.index)}
              aria-label={`Ver ${item.label}`}
            >
              <div class="cc-anniversary-card__frame">
                <img src={item.src} alt={item.label} loading="lazy" on:error={handleImgFallback} />
                <div class="cc-anniversary-card__sheen" aria-hidden="true"></div>
                <div class="cc-anniversary-card__overlay">
                  <div>
                    <span class="cc-anniversary-card__stage">{item.stageLabel}</span>
                    <span class="cc-anniversary-card__num">#{String(item.num).padStart(2, '0')}</span>
                  </div>
                  <span class="cc-anniversary-card__zoom">
                    <i class="fa-solid fa-expand"></i>
                  </span>
                </div>
              </div>
            </button>
          {/each}
        </div>
      {/key}
    </div>
  </section>

  <!-- ===================== MINISTERIOS ===================== -->
  <section class="cc-section cc-ministries">
    <div class="cc-container">
      <div class="cc-head cc-reveal">
        <span class="cc-overline">Sírvete y sirve</span>
        <h2 class="cc-section-title">Nuestros Ministerios</h2>
        <p class="cc-section-sub">
          Cada persona tiene un lugar en la iglesia. Encuentra el ministerio
          donde Dios quiere que sirvas.
        </p>
      </div>

      <div class="row g-4">
        {#each ministries as m, i}
          <div class="col-lg-3 col-md-6">
            <div class="cc-ministry cc-reveal cc-d{i + 1}">
              <span class="cc-ministry__icon"><i class="fa-solid {m.icon}"></i></span>
              <h3>{m.title}</h3>
              <p>{m.text}</p>
            </div>
          </div>
        {/each}
      </div>
    </div>
  </section>

  <!-- ===================== CITA BÍBLICA ===================== -->
  <section class="cc-verse cc-reveal">
    <div class="cc-container">
      <blockquote>
        Por tanto, id, y haced discípulos a todas las naciones... enseñándoles
        que guarden todas las cosas que os he mandado.
      </blockquote>
      <cite>Mateo 28:19-20</cite>
    </div>
  </section>

  <section class="cc-section cc-sermons">
    <div class="cc-container text-center">
      <div class="cc-head cc-reveal">
        <span class="cc-overline">La Palabra de Dios</span>
        <h2 class="cc-section-title">Prédicas</h2>
        <p class="cc-section-sub">
          Consulta los mensajes disponibles en nuestra sección de prédicas.
        </p>
      </div>
      <a class="cc-btn cc-btn--gold cc-reveal" href="/predica">
        <i class="fa-solid fa-play"></i>Explorar prédicas
      </a>
    </div>
  </section>

  <!-- ===================== DONACIONES ===================== -->
  <section class="cc-section cc-donate">
    <div class="cc-container">
      <div class="cc-donate__card cc-reveal">
        <span class="cc-donate__glow" aria-hidden="true"></span>
        <div class="cc-donate__content">
          <span class="cc-card-icon"><i class="fa-solid fa-hand-holding-heart"></i></span>
          <span class="cc-overline">Siembra de bendición</span>
          <h2 class="cc-section-title">Apoya la obra del Señor</h2>
          <p class="cc-section-sub">
            Tu ofrenda y tu generosidad ayudan a sostener los proyectos del
            ministerio y a llevar el evangelio hasta lo último de la tierra.
            Toda semilla que siembras es una bendición para la iglesia.
          </p>
          <a
            class="cc-btn cc-btn--gold cc-donate__btn"
            href="https://wa.me/584247187229?&text=Hola%2C%20quiero%20realizar%20una%20donaci%C3%B3n%20a%20la%20iglesia."
            target="_blank"
            rel="noopener"
          >
            <i class="fa-brands fa-whatsapp"></i>Quiero donar
          </a>
          <p class="cc-donate__verse">
            «Dad, y se os dará; medida buena, apretada, remecida y rebosando darán
            en vuestro regazo.» <cite>Lucas 6:38</cite>
          </p>
        </div>
      </div>
    </div>
  </section>

  {#if lightboxIndex !== null}
    <div
      class="cc-lightbox"
      role="dialog"
      aria-modal="true"
      aria-label={anniversaryImages[lightboxIndex].label}
      on:click={closeLightbox}
    >
      <div class="cc-lightbox__inner" on:click|stopPropagation>
        <button type="button" class="cc-lightbox__close" on:click={closeLightbox} aria-label="Cerrar imagen">
          <i class="fa-solid fa-xmark"></i>
        </button>
        <button type="button" class="cc-lightbox__nav cc-lightbox__nav--prev" on:click={prevPhoto} aria-label="Foto anterior">
          <i class="fa-solid fa-chevron-left"></i>
        </button>
        {#key lightboxIndex}
          <img
            src={anniversaryImages[lightboxIndex].src}
            alt={anniversaryImages[lightboxIndex].label}
            class="cc-lightbox__photo"
            on:error={handleImgFallback}
          />
        {/key}
        <button type="button" class="cc-lightbox__nav cc-lightbox__nav--next" on:click={nextPhoto} aria-label="Foto siguiente">
          <i class="fa-solid fa-chevron-right"></i>
        </button>
        <p class="cc-lightbox__caption">
          <span>{anniversaryImages[lightboxIndex].stageLabel}</span> ·
          {anniversaryImages[lightboxIndex].label} ({lightboxIndex + 1} / {anniversaryImages.length})
        </p>
      </div>
    </div>
  {/if}

  <Footer />
</div>

<style>
  /* ===================== HERO ===================== */
  .cc-hero {
    position: relative;
    min-height: calc(100vh - 78px);
    display: flex;
    align-items: center;
    padding: 90px 0 100px;
    overflow: hidden;
    background: radial-gradient(ellipse at 75% 20%, rgba(146, 174, 131, 0.16), transparent 55%),
      radial-gradient(ellipse at 15% 85%, rgba(200, 169, 126, 0.12), transparent 50%),
      linear-gradient(165deg, #0e0d06 0%, #191610 60%, #10100c 100%);
  }

  .cc-hero__bg {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: flex-end;
    padding-right: 6%;
    opacity: 0.07;
  }

  .cc-hero__bg img {
    width: 46vw;
    max-width: 560px;
    height: auto;
    animation: heroFloat 9s ease-in-out infinite;
  }

  .cc-hero__glow {
    position: absolute;
    border-radius: 50%;
    filter: blur(70px);
    opacity: 0.5;
    pointer-events: none;
  }

  .cc-hero__glow--one {
    width: 420px;
    height: 420px;
    left: -120px;
    top: 12%;
    background: radial-gradient(circle, rgba(146, 174, 131, 0.5), transparent 70%);
    animation: glowMove 14s ease-in-out infinite;
  }

  .cc-hero__glow--two {
    width: 360px;
    height: 360px;
    right: -100px;
    bottom: 4%;
    background: radial-gradient(circle, rgba(200, 169, 126, 0.4), transparent 70%);
    animation: glowMove 18s ease-in-out infinite reverse;
  }

  .cc-hero__content {
    position: relative;
    z-index: 2;
  }

  .cc-hero__overline {
    display: inline-flex;
    align-items: center;
    gap: 12px;
    color: var(--cc-accent);
    font-weight: 500;
    letter-spacing: 4px;
    text-transform: uppercase;
    font-size: 0.82rem;
    margin-bottom: 26px;
  }

  .cc-hero__overline i {
    color: var(--cc-primary);
  }

  .cc-hero__title {
    font-size: clamp(3.2rem, 8vw, 6rem);
    font-weight: 700;
    line-height: 1.02;
    margin-bottom: 20px;
    max-width: 760px;
  }

  .cc-hero__title span {
    background: linear-gradient(120deg, #92ae83, #c8a97e);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    font-style: italic;
  }

  .cc-hero__subtitle {
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: clamp(1.4rem, 3vw, 1.9rem);
    color: var(--cc-accent);
    margin-bottom: 20px;
  }

  .cc-hero__text {
    color: var(--cc-muted);
    font-size: 1.1rem;
    max-width: 560px;
    margin-bottom: 40px;
  }

  .cc-hero__actions {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;
  }

  .cc-hero__scroll {
    position: absolute;
    bottom: 34px;
    left: 50%;
    transform: translateX(-50%);
    width: 26px;
    height: 44px;
    border: 2px solid rgba(200, 169, 126, 0.5);
    border-radius: 20px;
    display: flex;
    justify-content: center;
    padding-top: 8px;
    z-index: 2;
  }

  .cc-hero__scroll span {
    width: 4px;
    height: 10px;
    border-radius: 4px;
    background: var(--cc-accent);
    animation: scrollDot 1.8s ease-in-out infinite;
  }

  @keyframes heroFloat {
    0%, 100% { transform: translateY(0) rotate(0deg); }
    50% { transform: translateY(-22px) rotate(3deg); }
  }

  @keyframes glowMove {
    0%, 100% { transform: translate(0, 0) scale(1); }
    50% { transform: translate(40px, -30px) scale(1.15); }
  }

  @keyframes scrollDot {
    0% { transform: translateY(0); opacity: 1; }
    70% { transform: translateY(14px); opacity: 0; }
    100% { transform: translateY(0); opacity: 0; }
  }

  /* ===================== BANNER ANIVERSARIO ===================== */
  .cc-anniversary-banner {
    width: 100%;
    overflow: hidden;
    background: #08275a;
  }

  .cc-anniversary-banner img {
    width: 100%;
    height: auto;
    max-height: 560px;
    display: block;
    object-fit: cover;
    object-position: center;
  }

  /* ===================== ANIVERSARIO 19 AÑOS ===================== */
  .cc-anniversary {
    position: relative;
    overflow: hidden;
    background: linear-gradient(180deg, #12100a 0%, #18150f 50%, var(--cc-dark) 100%);
  }

  .cc-anniversary__ambient {
    position: absolute;
    inset: 0;
    pointer-events: none;
    background: radial-gradient(
      640px circle at var(--px, 50%) var(--py, 25%),
      rgba(200, 169, 126, 0.13),
      rgba(146, 174, 131, 0.06) 38%,
      transparent 70%
    );
    transition: background 0.12s ease-out;
  }

  .cc-anniversary__ring {
    position: absolute;
    right: -3%;
    top: 40px;
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(11rem, 22vw, 20rem);
    font-weight: 700;
    line-height: 0.85;
    color: rgba(200, 169, 126, 0.045);
    pointer-events: none;
    user-select: none;
  }

  .cc-anniversary__inner {
    position: relative;
    z-index: 2;
  }

  .cc-anniversary__header {
    text-align: center;
    max-width: 740px;
    margin: 0 auto 48px;
  }

  .cc-anniversary__badge {
    display: inline-flex;
    align-items: center;
    gap: 9px;
    padding: 8px 20px;
    border-radius: 999px;
    font-size: 0.76rem;
    font-weight: 600;
    letter-spacing: 2.2px;
    text-transform: uppercase;
    color: var(--cc-accent);
    background: linear-gradient(120deg, rgba(200, 169, 126, 0.14), rgba(146, 174, 131, 0.1));
    border: 1px solid rgba(200, 169, 126, 0.36);
    margin-bottom: 16px;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
  }

  /* Escenario destacado + tira de miniaturas */
  .cc-spotlight {
    display: grid;
    grid-template-columns: minmax(0, 1.55fr) minmax(0, 1fr);
    gap: 24px;
    align-items: stretch;
    padding: 20px;
    border-radius: 26px;
    background: linear-gradient(155deg, rgba(31, 27, 20, 0.92), rgba(18, 15, 11, 0.96));
    border: 1px solid rgba(200, 169, 126, 0.28);
    box-shadow: 0 28px 70px rgba(0, 0, 0, 0.5);
    margin-bottom: 34px;
  }

  .cc-spotlight__stage {
    position: relative;
    border-radius: 20px;
    overflow: hidden;
    min-height: 360px;
    aspect-ratio: 16 / 10;
    cursor: pointer;
    border: 1px solid rgba(200, 169, 126, 0.2);
  }

  .cc-spotlight__img {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    opacity: 0;
    transform: scale(1.06);
    transition: opacity 0.75s cubic-bezier(0.22, 1, 0.36, 1),
      transform 1.1s cubic-bezier(0.22, 1, 0.36, 1);
  }

  .cc-spotlight__img.is-current {
    opacity: 1;
    transform: scale(1);
    z-index: 1;
  }

  .cc-spotlight__stage:hover .cc-spotlight__img.is-current {
    transform: scale(1.03);
  }

  .cc-spotlight__scrim {
    position: absolute;
    inset: 0;
    z-index: 2;
    background: linear-gradient(
      to top,
      rgba(9, 8, 4, 0.88) 0%,
      rgba(9, 8, 4, 0.22) 52%,
      rgba(9, 8, 4, 0.12) 100%
    );
  }

  .cc-spotlight__meta {
    position: absolute;
    left: 24px;
    right: 68px;
    bottom: 22px;
    z-index: 3;
  }

  .cc-spotlight__tag {
    display: inline-block;
    font-size: 0.72rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--cc-primary, #92ae83);
    font-weight: 600;
    margin-bottom: 6px;
  }

  .cc-spotlight__title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.45rem, 2.5vw, 2.05rem);
    font-weight: 600;
    color: #fff;
    margin: 0;
    line-height: 1.15;
  }

  .cc-spotlight__expand {
    position: absolute;
    right: 18px;
    bottom: 20px;
    z-index: 3;
    width: 42px;
    height: 42px;
    border-radius: 50%;
    border: 1px solid rgba(200, 169, 126, 0.45);
    background: rgba(14, 13, 6, 0.72);
    backdrop-filter: blur(8px);
    color: var(--cc-accent);
    display: inline-flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1),
      background 0.3s ease, color 0.3s ease;
  }

  .cc-spotlight__expand:hover {
    transform: scale(1.12);
    background: var(--cc-gradient-gold, var(--cc-gradient));
    color: #14110b;
  }

  .cc-spotlight__aside {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 16px;
  }

  .cc-spotlight__controls {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
  }

  .cc-pill-btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    height: 40px;
    padding: 0 14px;
    border-radius: 999px;
    border: 1px solid rgba(200, 169, 126, 0.28);
    background: rgba(25, 22, 16, 0.85);
    color: var(--cc-cream);
    font-size: 0.8rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.28s ease;
  }

  .cc-pill-btn:hover,
  .cc-pill-btn.is-active {
    border-color: rgba(200, 169, 126, 0.7);
    background: rgba(200, 169, 126, 0.16);
    color: var(--cc-accent);
  }

  .cc-spotlight__counter {
    margin: 0;
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    color: var(--cc-muted);
    letter-spacing: 2px;
  }

  .cc-spotlight__counter strong {
    color: var(--cc-accent);
    font-size: 2rem;
    font-weight: 700;
  }

  .cc-filmstrip {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 8px;
  }

  .cc-filmstrip__item {
    position: relative;
    padding: 0;
    border-radius: 10px;
    overflow: hidden;
    aspect-ratio: 4 / 3;
    border: 1px solid rgba(200, 169, 126, 0.16);
    background: #14110b;
    cursor: pointer;
    opacity: 0.58;
    transform: scale(0.98);
    transition: opacity 0.28s ease, transform 0.28s cubic-bezier(0.34, 1.56, 0.64, 1),
      border-color 0.28s ease, box-shadow 0.28s ease;
  }

  .cc-filmstrip__item:hover {
    opacity: 0.92;
    transform: scale(1.02);
  }

  .cc-filmstrip__item.is-selected {
    opacity: 1;
    transform: scale(1);
    border-color: var(--cc-accent);
    box-shadow: 0 0 0 2px rgba(200, 169, 126, 0.28);
  }

  .cc-filmstrip__item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }

  /* Botones de capítulo */
  .cc-chapters {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 10px;
    margin-bottom: 28px;
  }

  .cc-chapter-btn {
    padding: 9px 18px;
    border-radius: 999px;
    border: 1px solid rgba(200, 169, 126, 0.24);
    background: rgba(24, 21, 15, 0.75);
    color: var(--cc-muted);
    font-size: 0.82rem;
    font-weight: 500;
    letter-spacing: 0.8px;
    cursor: pointer;
    transition: transform 0.28s cubic-bezier(0.34, 1.56, 0.64, 1),
      background 0.28s ease, color 0.28s ease, border-color 0.28s ease;
  }

  .cc-chapter-btn:hover {
    transform: translateY(-2px);
    color: var(--cc-cream);
    border-color: rgba(200, 169, 126, 0.5);
  }

  .cc-chapter-btn.is-active {
    background: var(--cc-gradient-gold, var(--cc-gradient));
    color: #13100a;
    border-color: transparent;
    font-weight: 600;
    transform: translateY(-2px);
    box-shadow: 0 10px 24px rgba(200, 169, 126, 0.25);
  }

  /* Cuadrícula editorial con profundidad */
  .cc-anniversary__grid {
    display: grid;
    grid-template-columns: repeat(4, minmax(0, 1fr));
    gap: 20px;
    perspective: 1100px;
  }

  .cc-anniversary__grid.is-entering .cc-anniversary-card {
    animation: cardPopIn 0.55s cubic-bezier(0.22, 1, 0.36, 1) var(--stagger, 0ms) both;
  }

  @keyframes cardPopIn {
    0% {
      opacity: 0;
      transform: translateY(22px) scale(0.96);
    }
    100% {
      opacity: 1;
      transform: translateY(0) scale(1);
    }
  }

  .cc-anniversary-card {
    --rx: 0deg;
    --ry: 0deg;
    position: relative;
    padding: 0;
    border: none;
    background: transparent;
    aspect-ratio: 4 / 3;
    cursor: pointer;
    text-align: left;
    transform-style: preserve-3d;
    transform: rotateX(var(--rx)) rotateY(var(--ry));
    transition: transform 0.22s ease-out;
  }

  .cc-anniversary-card--featured {
    grid-column: span 2;
    aspect-ratio: 16 / 9;
  }

  .cc-anniversary-card__frame {
    position: relative;
    width: 100%;
    height: 100%;
    border-radius: 18px;
    overflow: hidden;
    border: 1px solid rgba(200, 169, 126, 0.22);
    background: var(--cc-card, #191610);
    box-shadow: 0 14px 34px rgba(0, 0, 0, 0.42);
    transition: border-color 0.35s ease, box-shadow 0.35s ease;
  }

  .cc-anniversary-card:hover .cc-anniversary-card__frame,
  .cc-anniversary-card.is-spotlight .cc-anniversary-card__frame {
    border-color: rgba(200, 169, 126, 0.65);
    box-shadow: 0 24px 52px rgba(0, 0, 0, 0.62), 0 0 0 1px rgba(200, 169, 126, 0.22);
  }

  .cc-anniversary-card__frame img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: transform 0.7s cubic-bezier(0.22, 1, 0.36, 1), filter 0.45s ease;
  }

  .cc-anniversary-card:hover .cc-anniversary-card__frame img {
    transform: scale(1.08);
    filter: brightness(1.06);
  }

  .cc-anniversary-card__sheen {
    position: absolute;
    inset: 0;
    pointer-events: none;
    background: linear-gradient(
      115deg,
      transparent 20%,
      rgba(255, 244, 214, 0.14) 48%,
      transparent 75%
    );
    transform: translateX(-110%);
    transition: transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);
  }

  .cc-anniversary-card:hover .cc-anniversary-card__sheen {
    transform: translateX(110%);
  }

  .cc-anniversary-card__overlay {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: flex-end;
    justify-content: space-between;
    padding: 16px 18px;
    background: linear-gradient(
      to top,
      rgba(9, 8, 4, 0.84) 0%,
      rgba(9, 8, 4, 0.14) 55%,
      transparent 100%
    );
  }

  .cc-anniversary-card__stage {
    display: block;
    font-size: 0.68rem;
    letter-spacing: 1.6px;
    text-transform: uppercase;
    color: var(--cc-primary, #92ae83);
    margin-bottom: 2px;
  }

  .cc-anniversary-card__num {
    display: block;
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.25rem;
    font-weight: 700;
    letter-spacing: 1px;
    color: var(--cc-accent);
  }

  .cc-anniversary-card__zoom {
    width: 36px;
    height: 36px;
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 0.82rem;
    color: var(--cc-cream);
    background: rgba(14, 13, 6, 0.72);
    border: 1px solid rgba(200, 169, 126, 0.35);
    transform: translateY(4px);
    opacity: 0.85;
    transition: transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1),
      opacity 0.35s ease, background 0.35s ease, color 0.35s ease;
  }

  .cc-anniversary-card:hover .cc-anniversary-card__zoom {
    transform: translateY(0) scale(1.08);
    opacity: 1;
    background: var(--cc-gradient-gold, var(--cc-gradient));
    color: #13100a;
  }

  /* ===================== LIGHTBOX ===================== */
  .cc-lightbox {
    position: fixed;
    inset: 0;
    z-index: 1050;
    background: rgba(7, 6, 3, 0.92);
    backdrop-filter: blur(12px);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
    animation: fadeBackdrop 0.28s ease;
  }

  @keyframes fadeBackdrop {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  .cc-lightbox__inner {
    position: relative;
    max-width: 980px;
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .cc-lightbox__photo {
    max-height: 78vh;
    max-width: 100%;
    border-radius: 18px;
    border: 1px solid rgba(200, 169, 126, 0.38);
    box-shadow: 0 32px 85px rgba(0, 0, 0, 0.8);
    object-fit: contain;
    animation: photoZoomIn 0.38s cubic-bezier(0.22, 1, 0.36, 1);
  }

  @keyframes photoZoomIn {
    from {
      opacity: 0;
      transform: scale(0.95);
    }
    to {
      opacity: 1;
      transform: scale(1);
    }
  }

  .cc-lightbox__caption {
    margin-top: 14px;
    color: var(--cc-accent);
    font-size: 0.92rem;
    letter-spacing: 1px;
    text-align: center;
  }

  .cc-lightbox__caption span {
    color: var(--cc-primary, #92ae83);
  }

  .cc-lightbox__close,
  .cc-lightbox__nav {
    position: absolute;
    width: 46px;
    height: 46px;
    border-radius: 50%;
    border: 1px solid rgba(200, 169, 126, 0.42);
    background: rgba(20, 17, 12, 0.85);
    color: var(--cc-cream);
    display: inline-flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: background 0.25s ease, transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
  }

  .cc-lightbox__close:hover,
  .cc-lightbox__nav:hover {
    background: var(--cc-gradient);
    color: #fff;
  }

  .cc-lightbox__close {
    top: -16px;
    right: -12px;
  }

  .cc-lightbox__nav {
    top: 50%;
    transform: translateY(-50%);
  }

  .cc-lightbox__nav:hover {
    transform: translateY(-50%) scale(1.08);
  }

  .cc-lightbox__nav--prev { left: 14px; }
  .cc-lightbox__nav--next { right: 14px; }

  /* ===================== CARRUSEL ===================== */
  .cc-carousel-wrap {
    padding: 100px 0;
    background: var(--cc-dark);
  }

  .cc-carousel {
    position: relative;
    height: clamp(380px, 56vw, 640px);
    border-radius: 28px;
    overflow: hidden;
    box-shadow: 0 40px 100px rgba(0, 0, 0, 0.6);
    border: 1px solid var(--cc-border);
  }

  .cc-slide {
    position: absolute;
    inset: 0;
    opacity: 0;
    visibility: hidden;
    transition: opacity 1.1s ease, visibility 1.1s;
  }

  .cc-slide.is-active {
    opacity: 1;
    visibility: visible;
    z-index: 1;
  }

  .cc-slide img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transform: scale(1.08);
    transition: transform 7s linear;
  }

  .cc-slide.is-active img {
    transform: scale(1);
  }

  .cc-slide__shade {
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(10, 9, 4, 0.85) 0%, rgba(10, 9, 4, 0.1) 55%, rgba(10, 9, 4, 0.3) 100%);
  }

  .cc-slide__caption {
    position: absolute;
    left: 0;
    right: 0;
    bottom: 0;
    padding: 46px;
    z-index: 2;
    transform: translateY(24px);
    opacity: 0;
    transition: transform 0.9s ease 0.4s, opacity 0.9s ease 0.4s;
  }

  .cc-slide.is-active .cc-slide__caption {
    transform: translateY(0);
    opacity: 1;
  }

  .cc-slide__sub {
    color: var(--cc-accent);
    font-weight: 500;
    letter-spacing: 3px;
    text-transform: uppercase;
    font-size: 0.8rem;
    margin-bottom: 8px;
  }

  .cc-slide__title {
    font-family: 'Cormorant Garamond', serif;
    font-size: clamp(1.6rem, 4vw, 2.6rem);
    font-weight: 600;
    color: #fff;
    margin: 0;
  }

  .cc-carousel__arrow {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    z-index: 3;
    width: 56px;
    height: 56px;
    border-radius: 50%;
    border: 1px solid var(--cc-border);
    background: rgba(14, 13, 6, 0.55);
    backdrop-filter: blur(8px);
    color: var(--cc-cream);
    font-size: 1rem;
    cursor: pointer;
    transition: background 0.3s ease, color 0.3s ease, transform 0.3s ease;
  }

  .cc-carousel__arrow:hover {
    background: var(--cc-gradient);
    color: #fff;
    transform: translateY(-50%) scale(1.08);
  }

  .cc-carousel__arrow--prev { left: 22px; }
  .cc-carousel__arrow--next { right: 22px; }

  .cc-carousel__dots {
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 3;
    display: flex;
    gap: 10px;
  }

  .cc-carousel__dots button {
    width: 34px;
    height: 4px;
    border: none;
    border-radius: 4px;
    background: rgba(255, 255, 255, 0.35);
    cursor: pointer;
    transition: background 0.3s ease, width 0.3s ease;
    padding: 0;
  }

  .cc-carousel__dots button.is-active {
    background: var(--cc-accent);
    width: 54px;
  }

  /* ===================== SERVICIOS ===================== */
  .cc-services {
    background: linear-gradient(180deg, var(--cc-dark) 0%, #17140f 100%);
  }

  .cc-head {
    text-align: center;
    margin-bottom: 64px;
  }

  .cc-service {
    background: linear-gradient(160deg, #1d1a15 0%, #16130e 100%);
    border: 1px solid var(--cc-border);
    border-radius: 20px;
    overflow: hidden;
    height: 100%;
    transition: transform 0.4s ease, box-shadow 0.4s ease, border-color 0.4s ease;
  }

  .cc-service:hover {
    transform: translateY(-10px);
    border-color: rgba(200, 169, 126, 0.4);
    box-shadow: var(--cc-shadow);
  }

  .cc-service__media {
    position: relative;
    height: 230px;
    overflow: hidden;
  }

  .cc-service__media img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.7s ease;
  }

  .cc-service:hover .cc-service__media img {
    transform: scale(1.1);
  }

  .cc-service__media::after {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(to top, rgba(14, 13, 6, 0.65), transparent 55%);
  }

  .cc-service__day {
    position: absolute;
    left: 18px;
    top: 18px;
    z-index: 2;
    background: rgba(14, 13, 6, 0.7);
    backdrop-filter: blur(8px);
    border: 1px solid var(--cc-border);
    color: var(--cc-accent);
    font-weight: 600;
    letter-spacing: 2px;
    font-size: 0.82rem;
    text-transform: uppercase;
    padding: 8px 16px;
    border-radius: 999px;
  }

  .cc-service__body {
    padding: 26px 24px 30px;
  }

  .cc-service__body h3 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight: 600;
    margin-bottom: 16px;
    min-height: 56px;
    line-height: 1.25;
  }

  .cc-service__times {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  .cc-service__times span {
    border: 1px solid rgba(146, 174, 131, 0.5);
    color: var(--cc-primary);
    font-weight: 500;
    font-size: 0.82rem;
    letter-spacing: 0.5px;
    padding: 7px 14px;
    border-radius: 999px;
    transition: background 0.3s ease, color 0.3s ease;
  }

  .cc-service:hover .cc-service__times span {
    background: var(--cc-gradient);
    border-color: transparent;
    color: #fff;
  }

  /* ===================== MINISTERIOS ===================== */
  .cc-ministries {
    background: linear-gradient(180deg, #17140f 0%, var(--cc-dark) 100%);
  }

  .cc-ministry {
    background: linear-gradient(160deg, #1d1a15 0%, #16130e 100%);
    border: 1px solid var(--cc-border);
    border-radius: 20px;
    padding: 34px 28px;
    height: 100%;
    text-align: center;
    transition: transform 0.4s ease, border-color 0.4s ease, box-shadow 0.4s ease;
  }

  .cc-ministry:hover {
    transform: translateY(-8px);
    border-color: rgba(200, 169, 126, 0.4);
    box-shadow: var(--cc-shadow);
  }

  .cc-ministry__icon {
    width: 68px;
    height: 68px;
    margin: 0 auto 20px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    border-radius: 20px;
    background: var(--cc-gradient);
    color: #fff;
    font-size: 1.5rem;
    box-shadow: 0 10px 26px rgba(95, 125, 82, 0.4);
    transition: transform 0.4s ease;
  }

  .cc-ministry:hover .cc-ministry__icon {
    transform: scale(1.1) rotate(-6deg);
  }

  .cc-ministry h3 {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.45rem;
    font-weight: 600;
    margin-bottom: 12px;
  }

  .cc-ministry p {
    color: var(--cc-muted);
    font-size: 0.95rem;
    margin: 0;
  }

  /* ===================== SERMONES ===================== */
  .cc-sermons {
    background: var(--cc-dark);
  }

  /* ===================== DONACIONES ===================== */
  .cc-donate {
    background: linear-gradient(180deg, var(--cc-dark) 0%, #17140f 100%);
  }

  .cc-donate__card {
    position: relative;
    background: linear-gradient(160deg, #1d1a15 0%, #16130e 100%);
    border: 1px solid rgba(200, 169, 126, 0.3);
    border-radius: 26px;
    padding: 64px 48px;
    text-align: center;
    overflow: hidden;
    box-shadow: var(--cc-shadow);
  }

  .cc-donate__card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 3px;
    background: var(--cc-gradient-gold);
  }

  .cc-donate__glow {
    position: absolute;
    width: 420px;
    height: 420px;
    border-radius: 50%;
    filter: blur(80px);
    opacity: 0.4;
    background: radial-gradient(circle, rgba(200, 169, 126, 0.35), transparent 70%);
    top: -140px;
    left: 50%;
    transform: translateX(-50%);
    pointer-events: none;
  }

  .cc-donate__content {
    position: relative;
    z-index: 2;
  }

  .cc-donate__content .cc-overline {
    justify-content: center;
    margin-top: 18px;
  }

  .cc-donate__content .cc-section-sub {
    margin-bottom: 34px;
  }

  .cc-donate__btn {
    padding: 1.05rem 2.6rem;
    font-size: 1.02rem;
  }

  .cc-donate__verse {
    margin-top: 34px;
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 1.15rem;
    color: var(--cc-accent-soft);
    max-width: 560px;
    margin-left: auto;
    margin-right: auto;
  }

  .cc-donate__verse cite {
    display: block;
    margin-top: 6px;
    font-style: normal;
    font-family: 'Jost', sans-serif;
    font-weight: 600;
    font-size: 0.8rem;
    letter-spacing: 2.5px;
    text-transform: uppercase;
    color: var(--cc-primary);
  }

  /* ===================== RESPONSIVE ===================== */
  @media (max-width: 992px) {
    .cc-hero {
      padding: 70px 0 90px;
    }

    .cc-hero__bg {
      opacity: 0.05;
      justify-content: center;
      padding-right: 0;
    }

    .cc-spotlight {
      grid-template-columns: 1fr;
    }

    .cc-anniversary__grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
  }

  @media (max-width: 576px) {
    .cc-spotlight {
      padding: 14px;
      gap: 16px;
    }

    .cc-spotlight__stage {
      min-height: 250px;
    }

    .cc-anniversary-poster__center {
      width: 135px;
    }

    .cc-anniversary-poster__center strong {
      font-size: 4.7rem;
    }

    .cc-anniversary-poster__center small {
      margin-top: 10px;
      letter-spacing: 3px;
    }

    .cc-anniversary-poster__copy {
      bottom: 8px;
      width: 92%;
    }

    .cc-anniversary-poster__copy strong {
      font-size: 1rem;
    }

    .cc-anniversary-poster__copy small {
      letter-spacing: 1.2px;
    }

    .cc-anniversary__grid {
      grid-template-columns: 1fr;
      gap: 14px;
    }

    .cc-anniversary-card--featured {
      grid-column: span 1;
      aspect-ratio: 4 / 3;
    }

    .cc-donate__card {
      padding: 44px 24px;
    }

    .cc-carousel-wrap {
      padding: 64px 0;
    }

    .cc-slide__caption {
      padding: 26px;
    }

    .cc-carousel__arrow {
      width: 44px;
      height: 44px;
      font-size: 0.85rem;
    }

    .cc-carousel__arrow--prev { left: 12px; }
    .cc-carousel__arrow--next { right: 12px; }
  }
</style>