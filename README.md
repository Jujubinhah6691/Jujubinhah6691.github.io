<!DOCTYPE html><html lang="pt-BR"><head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Wireframe — Avaliação Barra Mel e Chia</title>
  <script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
  <script id="tailwind-config">/** @type {import('tailwindcss').Config} */
globalThis.tailwind = globalThis.tailwind || {};
globalThis.tailwind.config = {
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        'light-primary': '#835100',
        'light-on-primary': '#FFFFFF',
        'light-primary-container': '#A46700',
        'light-on-primary-container': '#FFFBFF',
        'light-secondary': '#46664A',
        'light-on-secondary': '#FFFFFF',
        'light-secondary-container': '#C5E9C6',
        'light-on-secondary-container': '#4A6A4E',
        'light-tertiary': '#7A5438',
        'light-on-tertiary': '#FFFFFF',
        'light-tertiary-container': '#956C4E',
        'light-on-tertiary-container': '#FFFBFF',
        'light-error': '#BA1A1A',
        'light-on-error': '#FFFFFF',
        'light-error-container': '#FFDAD6',
        'light-on-error-container': '#93000A',
        'light-background': '#FFF8F4',
        'light-on-background': '#211A13',
        'light-surface': '#FFF8F4',
        'light-surface-dim': '#E6D8CC',
        'light-surface-bright': '#FFF8F4',
        'light-surface-container-lowest': '#FFFFFF',
        'light-surface-container-low': '#FFF1E6',
        'light-surface-container': '#FAEBDF',
        'light-surface-container-high': '#F4E6D9',
        'light-surface-container-highest': '#EEE0D4',
        'light-on-surface': '#211A13',
        'light-surface-variant': '#F4DFCB',
        'light-on-surface-variant': '#524436',
        'light-outline': '#857463',
        'light-outline-variant': '#D7C3B0',
        'light-inverse-surface': '#372F27',
        'light-inverse-on-surface': '#FDEEE2',
        'light-inverse-primary': '#FFB962',
      },
      borderRadius: {
        'sm': '4px',
        'DEFAULT': '8px',
        'md': '8px',
        'lg': '12px',
        'xl': '16px',
        'full': '9999px',
      },
      spacing: {
        'gutter-xs': '4px',
        'gutter-sm': '8px',
        'gutter-md': '16px',
        'gutter-lg': '24px',
        'gutter-xl': '32px',
        'section': '24px',
        'page-margin': '16px',
      },
      fontFamily: {
        'display': ['"Archivo"', 'sans-serif'],
        'headline': ['"Archivo"', 'sans-serif'],
        'title': ['"Archivo"', 'sans-serif'],
        'body': ['"Commissioner"', 'sans-serif'],
        'label': ['"Archivo"', 'sans-serif'],
      },
      fontSize: {
        'display-lg': ['36px', { lineHeight: '44px', letterSpacing: '-0.5px', fontWeight: '700' }],
        'display-lg-mobile': ['28px', { lineHeight: '34px', letterSpacing: '-0.25px', fontWeight: '700' }],
        'headline-lg': ['24px', { lineHeight: '30px', letterSpacing: '-0.25px', fontWeight: '700' }],
        'headline-md': ['20px', { lineHeight: '26px', letterSpacing: '0px', fontWeight: '600' }],
        'title-md': ['16px', { lineHeight: '22px', letterSpacing: '0px', fontWeight: '600' }],
        'body-lg': ['16px', { lineHeight: '24px', letterSpacing: '0px', fontWeight: '400' }],
        'body-md': ['14px', { lineHeight: '20px', letterSpacing: '0px', fontWeight: '400' }],
        'label-lg': ['15px', { lineHeight: '20px', letterSpacing: '0.1px', fontWeight: '600' }],
        'label-md': ['13px', { lineHeight: '18px', letterSpacing: '0.1px', fontWeight: '500' }],
        'label-sm': ['11px', { lineHeight: '16px', letterSpacing: '0.25px', fontWeight: '500' }],
      },
      transitionDuration: {
        'state-change': '100ms',
        'surface-enter': '200ms',
      },
      transitionDelay: {
        'state-change': '0ms',
        'surface-enter': '0ms',
      },
      transitionTimingFunction: {
        'state-change': 'ease-out',
        'surface-enter': 'cubic-bezier(0.2, 0, 0, 1)',
      },
    },
  },
};
if (typeof module !== 'undefined') module.exports = globalThis.tailwind.config;
</script>
  <link href="https://fonts.googleapis.com/css2?family=Archivo:wght@500;600;700&amp;family=Commissioner:wght@400;500;600&amp;family=Source+Code+Pro:wght@500&amp;display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=block" rel="stylesheet">
  <style>
    .material-symbols-outlined {
      display: inline-block;
      width: 1em;
      height: 1em;
      line-height: 1 !important;
      box-sizing: content-box;
      overflow: hidden;
      white-space: nowrap;
      direction: ltr;
      vertical-align: middle;
    }
  </style>
</head>
<body class="bg-light-surface text-light-on-surface font-body antialiased">
  <div class="min-h-[884px] w-full max-w-[390px] mx-auto bg-light-surface flex flex-col justify-between border-x border-light-outline-variant" data-stitch-vh="min-h-[884px]===min-h-screen">

    <!-- Top App Bar (Task Flow) -->
    <header class="px-4 py-3 bg-light-surface-container-lowest border-b border-light-outline-variant flex items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <!-- COMPONENT: button-icon -->
        <button data-component-id="button-icon" data-component-type="button" data-component-variant="icon" type="button" aria-label="Voltar" class="inline-flex items-center justify-center w-10 h-10 rounded bg-light-surface-container-lowest text-light-on-surface border border-light-outline-variant hover:bg-light-surface-container transition-colors duration-state-change">
          <span class="material-symbols-outlined text-[20px]" aria-hidden="true">arrow_back</span>
        </button>
        <h1 data-design-text-token="title-md" class="font-title text-title-md text-light-on-surface">Avaliar entrega</h1>
      </div>
    </header>

    <!-- Main Review Form -->
    <main id="review-form-view" class="flex-1 px-4 py-5 flex flex-col gap-5">

      <!-- Delivered Product Context Card -->
      <!-- COMPONENT: card-outlined -->
      <article data-component-id="card-outlined" data-component-type="card" data-component-variant="outlined" class="w-full p-3.5 rounded-lg bg-light-surface-container-low border border-light-outline-variant flex items-center gap-3.5">
        <div class="w-16 h-16 rounded-md bg-light-surface-container-lowest border border-dashed border-light-outline flex flex-col items-center justify-center shrink-0 text-light-primary gap-0.5">
          <span class="material-symbols-outlined text-[22px]" aria-hidden="true">hive</span>
          <span data-design-text-token="label-sm" class="text-label-sm text-light-on-surface-variant">FOTO</span>
        </div>
        <div class="flex flex-col gap-0.5 min-w-0">
          <span data-design-text-token="label-sm" class="text-label-sm text-light-secondary">CAMC • PEDIDO #1042</span>
          <h2 data-design-text-token="title-md" class="font-title text-title-md text-light-on-surface text-balance">Barra Energética Mel &amp; Chia</h2>
          <p data-design-text-token="body-md" class="font-body text-body-md text-light-on-surface-variant">Entregue hoje • 45g</p>
        </div>
      </article>

      <!-- Step 1: Star Rating (1st Click) -->
      <section aria-labelledby="step-1-heading" class="flex flex-col gap-2.5">
        <h2 id="step-1-heading" data-design-text-token="headline-md" class="font-headline text-headline-md text-light-on-surface">Como foi a barra?</h2>

        <div role="radiogroup" aria-label="Nota de 1 a 5 estrelas" class="grid grid-cols-5 gap-2">
          <button type="button" data-rating="1" aria-label="1 estrela" aria-checked="false" role="radio" class="star-btn min-h-[52px] rounded bg-light-surface-container-lowest border border-light-outline-variant flex flex-col items-center justify-center gap-0.5 text-light-on-surface-variant hover:bg-light-surface-container transition-colors duration-state-change">
            <span class="material-symbols-outlined text-[22px]" aria-hidden="true">star</span>
            <span data-design-text-token="label-sm" class="text-label-sm tabular-nums">1</span>
          </button>
          <button type="button" data-rating="2" aria-label="2 estrelas" aria-checked="false" role="radio" class="star-btn min-h-[52px] rounded bg-light-surface-container-lowest border border-light-outline-variant flex flex-col items-center justify-center gap-0.5 text-light-on-surface-variant hover:bg-light-surface-container transition-colors duration-state-change">
            <span class="material-symbols-outlined text-[22px]" aria-hidden="true">star</span>
            <span data-design-text-token="label-sm" class="text-label-sm tabular-nums">2</span>
          </button>
          <button type="button" data-rating="3" aria-label="3 estrelas" aria-checked="false" role="radio" class="star-btn min-h-[52px] rounded bg-light-surface-container-lowest border border-light-outline-variant flex flex-col items-center justify-center gap-0.5 text-light-on-surface-variant hover:bg-light-surface-container transition-colors duration-state-change">
            <span class="material-symbols-outlined text-[22px]" aria-hidden="true">star</span>
            <span data-design-text-token="label-sm" class="text-label-sm tabular-nums">3</span>
          </button>
          <button type="button" data-rating="4" aria-label="4 estrelas" aria-checked="false" role="radio" class="star-btn min-h-[52px] rounded bg-light-surface-container-lowest border border-light-outline-variant flex flex-col items-center justify-center gap-0.5 text-light-on-surface-variant hover:bg-light-surface-container transition-colors duration-state-change">
            <span class="material-symbols-outlined text-[22px]" aria-hidden="true">star</span>
            <span data-design-text-token="label-sm" class="text-label-sm tabular-nums">4</span>
          </button>
          <button type="button" data-rating="5" aria-label="5 estrelas" aria-checked="false" role="radio" class="star-btn min-h-[52px] rounded bg-light-surface-container-lowest border border-light-outline-variant flex flex-col items-center justify-center gap-0.5 text-light-on-surface-variant hover:bg-light-surface-container transition-colors duration-state-change">
            <span class="material-symbols-outlined text-[22px]" aria-hidden="true">star</span>
            <span data-design-text-token="label-sm" class="text-label-sm tabular-nums">5</span>
          </button>
        </div>

        <p id="rating-feedback" data-design-text-token="body-md" class="font-body text-body-md text-light-on-surface-variant">
          Toque em uma nota de 1 a 5.
        </p>
      </section>

      <!-- Step 2: Quick Tags & Optional Comment (2nd Click) -->
      <section aria-labelledby="step-2-heading" class="flex flex-col gap-3">
        <h2 id="step-2-heading" data-design-text-token="title-md" class="font-title text-title-md text-light-on-surface">O que você achou?</h2>

        <div class="flex flex-wrap gap-2">
          <!-- COMPONENT: chip-filter -->
          <button data-component-id="chip-filter" data-component-type="chip" data-component-variant="filter" aria-pressed="false" type="button" class="tag-chip inline-flex items-center justify-center gap-1.5 min-h-[40px] px-3.5 py-2 rounded-full bg-light-surface-container-lowest text-light-on-surface border border-light-outline-variant hover:bg-light-surface-container transition-colors duration-state-change">
            <span data-design-text-token="label-md" class="font-label text-label-md">Sabor natural</span>
          </button>

          <button data-component-id="chip-filter" data-component-type="chip" data-component-variant="filter" aria-pressed="false" type="button" class="tag-chip inline-flex items-center justify-center gap-1.5 min-h-[40px] px-3.5 py-2 rounded-full bg-light-surface-container-lowest text-light-on-surface border border-light-outline-variant hover:bg-light-surface-container transition-colors duration-state-change">
            <span data-design-text-token="label-md" class="font-label text-label-md">Textura crocante</span>
          </button>

          <button data-component-id="chip-filter" data-component-type="chip" data-component-variant="filter" aria-pressed="false" type="button" class="tag-chip inline-flex items-center justify-center gap-1.5 min-h-[40px] px-3.5 py-2 rounded-full bg-light-surface-container-lowest text-light-on-surface border border-light-outline-variant hover:bg-light-surface-container transition-colors duration-state-change">
            <span data-design-text-token="label-md" class="font-label text-label-md">Entrega rápida</span>
          </button>

          <button data-component-id="chip-filter" data-component-type="chip" data-component-variant="filter" aria-pressed="false" type="button" class="tag-chip inline-flex items-center justify-center gap-1.5 min-h-[40px] px-3.5 py-2 rounded-full bg-light-surface-container-lowest text-light-on-surface border border-light-outline-variant hover:bg-light-surface-container transition-colors duration-state-change">
            <span data-design-text-token="label-md" class="font-label text-label-md">Embalagem íntegra</span>
          </button>
        </div>

        <!-- COMPONENT: input-field-textarea -->
        <label data-component-id="input-field-textarea" data-component-type="input-field" data-component-variant="text" class="flex flex-col gap-1.5 w-full">
          <span data-design-text-token="label-md" class="font-label text-label-md text-light-on-surface-variant">Comentário (opcional)</span>
          <textarea id="comment-input" rows="2" placeholder="Escreva se quiser detalhar sua nota..." class="w-full rounded bg-light-surface-container-lowest border border-light-outline text-light-on-surface placeholder:text-light-on-surface-variant font-body text-body-md p-3 focus:border-light-primary focus:ring-1 focus:ring-light-primary"></textarea>
        </label>
      </section>

    </main>

    <!-- Confirmation State (shown after 3rd click) -->
    <main id="confirmation-view" class="hidden flex-1 px-4 py-8 flex flex-col items-center justify-center text-center gap-5">
      <div class="w-16 h-16 rounded-full bg-light-secondary-container border border-light-secondary flex items-center justify-center text-light-on-secondary-container">
        <span class="material-symbols-outlined text-[32px]" aria-hidden="true">check</span>
      </div>

      <div class="flex flex-col gap-2 max-w-xs">
        <h2 data-design-text-token="headline-lg" class="font-headline text-headline-lg text-light-on-surface">Avaliação enviada!</h2>
        <p data-design-text-token="body-md" class="font-body text-body-md text-light-on-surface-variant text-pretty">
          Obrigado por avaliar a Barra Mel &amp; Chia. Sua opinião ajuda a produção familiar da CAMC.
        </p>
      </div>

      <!-- COMPONENT: card-filled -->
      <article data-component-id="card-filled" data-component-type="card" data-component-variant="filled" class="w-full p-4 rounded-lg bg-light-surface-container-low border border-light-outline-variant flex flex-col gap-1.5 text-left">
        <span data-design-text-token="label-sm" class="text-label-sm text-light-on-surface-variant">RESUMO REGISTRADO</span>
        <p id="summary-rating" data-design-text-token="title-md" class="font-title text-title-md text-light-on-surface"></p>
        <p id="summary-tags" data-design-text-token="body-md" class="font-body text-body-md text-light-on-surface-variant"></p>
      </article>

      <button id="reset-btn" data-component-id="button-tertiary" data-component-type="button" data-component-variant="tertiary" type="button" class="inline-flex items-center justify-center min-h-[48px] px-5 py-3 rounded-full bg-transparent text-light-primary font-label border border-light-outline-variant hover:bg-light-surface-container transition-colors duration-state-change">
        <span data-design-text-token="label-md" class="text-label-md">Testar fluxo novamente</span>
      </button>
    </main>

    <!-- Footer Action (3rd Click) -->
    <footer id="review-footer" class="px-4 py-4 bg-light-surface-container-lowest border-t border-light-outline-variant flex flex-col gap-2">
      <span id="click-status" data-design-text-token="label-sm" class="text-center text-label-sm text-light-on-surface-variant">Selecione uma nota para enviar</span>

      <!-- COMPONENT: button-primary -->
      <button id="submit-btn" data-component-id="button-primary" data-component-type="button" data-component-variant="primary" type="button" disabled class="w-full inline-flex items-center justify-center min-h-[48px] px-6 py-3 rounded-full bg-light-primary text-light-on-primary font-label border border-light-primary hover:bg-light-primary-container transition-colors duration-state-change focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-light-primary disabled:bg-light-surface-container-high disabled:text-light-on-surface-variant disabled:border-light-outline-variant disabled:cursor-not-allowed">
        <span data-design-text-token="label-lg" class="text-label-lg">Enviar avaliação</span>
      </button>

      <!-- COMPONENT: button-tertiary -->
      <button data-component-id="button-tertiary" data-component-type="button" data-component-variant="tertiary" type="button" class="w-full inline-flex items-center justify-center min-h-[40px] px-4 py-2 rounded bg-transparent text-light-on-surface-variant font-label hover:bg-light-surface-container transition-colors duration-state-change">
        <span data-design-text-token="label-md" class="text-label-md">Avaliar depois</span>
      </button>
    </footer>

  </div>

  <script>
    (function () {
      var selectedRating = 0;
      var ratingLabels = {
        1: '1/5 — Precisa melhorar',
        2: '2/5 — Abaixo do esperado',
        3: '3/5 — Razoável',
        4: '4/5 — Muito boa',
        5: '5/5 — Excelente!'
      };

      var starButtons = document.querySelectorAll('.star-btn');
      var ratingFeedback = document.getElementById('rating-feedback');
      var submitBtn = document.getElementById('submit-btn');
      var clickStatus = document.getElementById('click-status');
      var tagChips = document.querySelectorAll('.tag-chip');
      var commentInput = document.getElementById('comment-input');

      var formView = document.getElementById('review-form-view');
      var footerView = document.getElementById('review-footer');
      var confirmationView = document.getElementById('confirmation-view');
      var summaryRating = document.getElementById('summary-rating');
      var summaryTags = document.getElementById('summary-tags');
      var resetBtn = document.getElementById('reset-btn');

      function updateStars(rating) {
        selectedRating = rating;
        starButtons.forEach(function (btn) {
          var val = Number(btn.getAttribute('data-rating'));
          var icon = btn.querySelector('.material-symbols-outlined');
          var active = val <= rating;
          btn.setAttribute('aria-checked', val === rating ? 'true' : 'false');
          if (active) {
            btn.classList.remove('bg-light-surface-container-lowest', 'text-light-on-surface-variant', 'border-light-outline-variant');
            btn.classList.add('bg-light-primary', 'text-light-on-primary', 'border-light-primary');
            if (icon) icon.style.fontVariationSettings = "'FILL' 1";
          } else {
            btn.classList.add('bg-light-surface-container-lowest', 'text-light-on-surface-variant', 'border-light-outline-variant');
            btn.classList.remove('bg-light-primary', 'text-light-on-primary', 'border-light-primary');
            if (icon) icon.style.fontVariationSettings = "'FILL' 0";
          }
        });

        if (rating > 0) {
          ratingFeedback.textContent = ratingLabels[rating];
          submitBtn.disabled = false;
          clickStatus.textContent = 'Pronto para enviar';
        } else {
          ratingFeedback.textContent = 'Toque em uma nota de 1 a 5.';
          submitBtn.disabled = true;
          clickStatus.textContent = 'Selecione uma nota para enviar';
        }
      }

      starButtons.forEach(function (btn) {
        btn.addEventListener('click', function () {
          updateStars(Number(btn.getAttribute('data-rating')));
        });
      });

      tagChips.forEach(function (chip) {
        chip.addEventListener('click', function () {
          var pressed = chip.getAttribute('aria-pressed') === 'true';
          var next = !pressed;
          chip.setAttribute('aria-pressed', next ? 'true' : 'false');
          if (next) {
            chip.classList.remove('bg-light-surface-container-lowest', 'text-light-on-surface', 'border-light-outline-variant');
            chip.classList.add('bg-light-primary', 'text-light-on-primary', 'border-light-primary');
          } else {
            chip.classList.add('bg-light-surface-container-lowest', 'text-light-on-surface', 'border-light-outline-variant');
            chip.classList.remove('bg-light-primary', 'text-light-on-primary', 'border-light-primary');
          }
        });
      });

      submitBtn.addEventListener('click', function () {
        if (selectedRating === 0) return;
        var chosenTags = [];
        tagChips.forEach(function (chip) {
          if (chip.getAttribute('aria-pressed') === 'true') {
            chosenTags.push(chip.textContent.trim());
          }
        });
        var commentText = commentInput.value.trim();
        summaryRating.textContent = 'Nota: ' + ratingLabels[selectedRating];
        var parts = [];
        if (chosenTags.length > 0) parts.push('Tags: ' + chosenTags.join(', '));
        if (commentText) parts.push('Comentário: "' + commentText + '"');
        summaryTags.textContent = parts.length > 0 ? parts.join(' • ') : 'Sem comentário adicional.';

        formView.classList.add('hidden');
        footerView.classList.add('hidden');
        confirmationView.classList.remove('hidden');
      });

      resetBtn.addEventListener('click', function () {
        updateStars(0);
        tagChips.forEach(function (chip) {
          chip.setAttribute('aria-pressed', 'false');
          chip.classList.add('bg-light-surface-container-lowest', 'text-light-on-surface', 'border-light-outline-variant');
          chip.classList.remove('bg-light-primary', 'text-light-on-primary', 'border-light-primary');
        });
        commentInput.value = '';
        confirmationView.classList.add('hidden');
        formView.classList.remove('hidden');
        footerView.classList.remove('hidden');
      });
    })();
  </script>


</body></html>
