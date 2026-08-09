[index.html](https://github.com/user-attachments/files/30873132/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Cotta Contabilidade | Contabilidade para PMEs</title>
<meta name="description" content="Contabilidade para PMEs: reduza impostos, elimine as burocracias e foque no crescimento da sua empresa. Mais de 40 anos de experiência em Dom Silvério, MG." />

<script src="https://cdn.tailwindcss.com"></script>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@500;600;700;800&family=Lora:wght@500;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet" />

<script>
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          navy:      '#14213D',
          'navy-800':'#182A4E',
          'navy-900':'#0F1B33',
          red:       '#E23E32',
          'red-600': '#C93226',
          wine:      '#8E1B1B',
          light:     '#F7F8FA',
          card:      '#FFFFFF',
          line:      '#E8EAEF',
          muted:     '#5B6472',
        },
        fontFamily: {
          heading: ['Poppins', 'sans-serif'],
          serif:   ['Lora', 'Georgia', 'serif'],
          body:    ['Inter', 'Arial', 'sans-serif'],
        },
      },
    },
  };
</script>

<style>
  html { scroll-behavior: smooth; }
  body { font-family: 'Inter', Arial, sans-serif; }

  .hero-bg { background: #14213D; }
  .cta-bg  { background: #14213D; }

  .eyebrow {
    display:inline-flex; align-items:center; gap:.4rem;
    font-size:.72rem; font-weight:600; letter-spacing:.16em; text-transform:uppercase;
  }
  .pill {
    background:#FBECEA; color:#B3352B; border-radius:9999px; padding:.45rem 1.1rem;
  }

  .faq-answer { display:none; }
  .faq-item.open .faq-answer { display:block; }
  .faq-item.open .faq-chevron { transform:rotate(180deg); }
  .faq-chevron { transition: transform .2s ease; }

  .tab-panel { display:none; }
  .tab-panel.active { display:block; }
  .tab-btn { border-bottom:2px solid transparent; color:#5B6472; }
  .tab-btn.active { border-bottom-color:#8E1B1B; color:#14213D; font-weight:600; }

  a:focus-visible, button:focus-visible { outline:2px solid #E23E32; outline-offset:3px; border-radius:2px; }

  /* Pulsação moderada nos botões de CTA */
  @keyframes btn-pulse-red {
    0%, 100% { transform: scale(1);     box-shadow: 0 0 0 0   rgba(226,62,50,.55); }
    50%      { transform: scale(1.035); box-shadow: 0 0 0 10px rgba(226,62,50,0); }
  }
  @keyframes btn-pulse-outline {
    0%, 100% { transform: scale(1);     box-shadow: 0 0 0 0   rgba(255,255,255,.35); }
    50%      { transform: scale(1.035); box-shadow: 0 0 0 9px  rgba(255,255,255,0); }
  }
  .btn-pulse         { animation: btn-pulse-red 2.4s ease-in-out infinite; }
  .btn-pulse:hover   { animation-duration: .85s; }
  .btn-pulse-outline       { animation: btn-pulse-outline 2.4s ease-in-out infinite; }
  .btn-pulse-outline:hover { animation-duration: .85s; }

  @media (prefers-reduced-motion: reduce) {
    .btn-pulse, .btn-pulse-outline { animation: none; }
  }
</style>
  <!-- Google tag (gtag.js) -->
  <script async src="https://www.googletagmanager.com/gtag/js?id=AW-18342360524"></script>
  <script>
    window.dataLayer = window.dataLayer || [];
    function gtag(){dataLayer.push(arguments);}
    gtag('js', new Date());
    gtag('config', 'AW-18342360524');
  </script>
</head>

<body class="bg-white text-navy antialiased">

<!-- ============ HEADER ============ -->
<header class="sticky top-0 z-50 bg-white/95 backdrop-blur border-b border-line">
  <div class="mx-auto max-w-6xl px-5 sm:px-8">
    <div class="flex h-16 sm:h-20 items-center justify-between">
      <a href="#topo" class="flex items-center gap-3" aria-label="Cotta Contabilidade">
        <img src="data:image/png;base64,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" alt="Cotta Contabilidade" width="42" height="36" />
        <span class="font-heading font-700 tracking-[0.08em] text-navy text-sm sm:text-base font-bold">COTTA CONTABILIDADE</span>
      </a>
      <nav class="flex items-center gap-6 sm:gap-10 text-sm sm:text-[0.95rem] text-navy/80">
        <a href="#servicos" class="hover:text-navy transition-colors">Serviços</a>
        <a href="#duvidas" class="hover:text-navy transition-colors">Dúvidas</a>
      </nav>
    </div>
  </div>
</header>

<!-- ============ HERO ============ -->
<section id="topo" class="hero-bg text-white">
  <div class="mx-auto max-w-5xl px-5 sm:px-8 pt-16 pb-14 sm:pt-24 sm:pb-20 text-center">
    <h1 class="font-heading font-semibold text-4xl leading-[1.15] sm:text-6xl sm:leading-[1.12]">
      Contabilidade para PMEs: Reduza impostos, elimine as burocracias e foque no crescimento da sua empresa.
    </h1>
    <p class="mt-7 mx-auto max-w-3xl text-base sm:text-lg leading-relaxed text-white/80">
      Da assessoria completa na abertura da sua empresa ao planejamento tributário estratégico. Tenha ao seu lado uma Contabilidade com mais de 40 anos de experiência, que protege a sua empresa contra multas e bitributação.
    </p>
    <div class="mt-9 flex justify-center">
      <a href="#" data-wpp class="inline-flex items-center justify-center rounded-xl bg-red px-8 py-4 font-heading font-semibold text-sm tracking-[0.06em] uppercase text-white hover:bg-red-600 transition-colors shadow-lg shadow-red/25 btn-pulse">
        Falar com o Contador
      </a>
    </div>

    <div class="mt-12 pt-8 border-t border-white/10 grid grid-cols-1 sm:grid-cols-3 gap-5 text-sm text-white/85">
      <div class="flex items-center justify-center gap-2.5">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><path d="M12 3l7 3v5c0 4.5-3 8.5-7 10-4-1.5-7-5.5-7-10V6l7-3z"/><path d="M9 12l2 2 4-4"/></svg>
        Transição Sem Dor de Cabeça
      </div>
      <div class="flex items-center justify-center gap-2.5">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M15 9l-4.5 1.5L9 15l4.5-1.5L15 9z"/></svg>
        Orientação Fiscal Ativa
      </div>
      <div class="flex items-center justify-center gap-2.5">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><circle cx="12" cy="9" r="4"/><path d="M6 21c0-3.3 2.7-6 6-6s6 2.7 6 6"/></svg>
        Atendimento rápido e 100% humanizado
      </div>
    </div>
  </div>
</section>

<!-- ============ DESAFIOS ============ -->
<section class="bg-light py-16 sm:py-24">
  <div class="mx-auto max-w-6xl px-5 sm:px-8">
    <div class="text-center max-w-3xl mx-auto">
      <span class="eyebrow pill">+ Desafios do Empreendedorismo</span>
      <h2 class="mt-6 font-heading font-bold text-3xl sm:text-4xl leading-tight text-navy">
        Empreender no Brasil já é difícil.
      </h2>
      <p class="font-serif font-semibold text-2xl sm:text-3xl text-wine mt-1">
        Sua contabilidade não deve ser mais um problema.
      </p>
      <p class="mt-5 text-muted leading-relaxed">
        Se você se sente desamparado, tem pavor de burocracia e sua contabilidade é apenas uma "emissora de guias", veja se reconhece estas situações:
      </p>
    </div>

    <div class="mt-12 grid gap-6 sm:grid-cols-2">
      <article class="rounded-2xl bg-card border border-line p-7 sm:p-8 shadow-sm text-center flex flex-col items-center">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl bg-[#FBECEA]">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><path d="M12 4l9 16H3l9-16z"/><line x1="12" y1="10" x2="12" y2="14"/><circle cx="12" cy="17" r="0.6" fill="#E23E32"/></svg>
        </div>
        <h3 class="mt-5 font-heading font-semibold text-lg text-navy">Você pode estar pagando impostos a mais</h3>
        <p class="mt-3 text-muted leading-relaxed text-[0.95rem]">
          Mais de 90% das empresas brasileiras pagam impostos indevidos ou acima do que realmente deveriam. Tudo por falta de análise, ou desconhecimento, e de um enquadramento tributário revisado anualmente.
        </p>
      </article>

      <article class="rounded-2xl bg-card border border-line p-7 sm:p-8 shadow-sm text-center flex flex-col items-center">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl bg-[#FBECEA]">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><path d="M12 3l7 3v5c0 4.5-3 8.5-7 10-4-1.5-7-5.5-7-10V6l7-3z"/><line x1="9.5" y1="9.5" x2="14.5" y2="14.5"/><line x1="14.5" y1="9.5" x2="9.5" y2="14.5"/></svg>
        </div>
        <h3 class="mt-5 font-heading font-semibold text-lg text-navy">Atrasos na entrega, multas e autuações da RFB</h3>
        <p class="mt-3 text-muted leading-relaxed text-[0.95rem]">
          Cansado de receber guias de impostos no dia do vencimento? Com a gente, você recebe seus impostos com antecedência e tem tranquilidade para realizar seus pagamentos.
        </p>
      </article>

      <article class="rounded-2xl bg-card border border-line p-7 sm:p-8 shadow-sm text-center flex flex-col items-center">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl bg-[#FBECEA]">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
        </div>
        <h3 class="mt-5 font-heading font-semibold text-lg text-navy">Contador ausente e atendimento robotizado</h3>
        <p class="mt-3 text-muted leading-relaxed text-[0.95rem]">
          Tentou falar com o seu contador e só conversou com robôs ou recebeu respostas dias depois? Uma contabilidade que não atende rápido no WhatsApp te deixa vulnerável diante de problemas.
        </p>
      </article>

      <article class="rounded-2xl bg-card border border-line p-7 sm:p-8 shadow-sm text-center flex flex-col items-center">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl bg-[#FBECEA]">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><path d="M4 4v6h6"/><path d="M20 20v-6h-6"/><path d="M4 10a8 8 0 0 1 14-4l2 2"/><path d="M20 14a8 8 0 0 1-14 4l-2-2"/></svg>
        </div>
        <h3 class="mt-5 font-heading font-semibold text-lg text-navy">Receio de trocar de contador</h3>
        <p class="mt-3 text-muted leading-relaxed text-[0.95rem]">
          Nós assumimos 100% da transição. Fazemos a migração de forma invisível para que sua operação não pare por um segundo.
        </p>
      </article>
    </div>

    <!-- Faixa solução executiva -->
    <div class="mt-10 rounded-2xl bg-navy-900 text-white p-8 sm:p-10 text-center flex flex-col items-center">
      <p class="eyebrow text-red">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><circle cx="12" cy="12" r="3"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M4.9 4.9l2.1 2.1M17 17l2.1 2.1M19.1 4.9L17 7M7 17l-2.1 2.1"/></svg>
        Solução Executiva Cotta Contabilidade
      </p>
      <h3 class="mt-4 font-heading font-bold text-2xl sm:text-3xl leading-snug max-w-3xl">
        A Cotta Contabilidade cuida da burocracia. Você cuida do que coloca dinheiro no seu bolso.
      </h3>
      <p class="mt-3 text-white/70 leading-relaxed max-w-3xl text-[0.95rem]">
        Fazemos a revisão tributária completa na sua empresa. Se você deseja abrir ou migrar de contador, nossa equipe orienta e acompanha cada etapa do processo, com segurança e sem complicação.
      </p>
    </div>
  </div>
</section>

<!-- ============ SERVIÇOS / PILARES ============ -->
<section id="servicos" class="bg-white py-16 sm:py-24">
  <div class="mx-auto max-w-6xl px-5 sm:px-8">
    <div class="text-center max-w-3xl mx-auto">
      <span class="eyebrow pill">+ Nossos Serviços</span>
      <h2 class="mt-6 font-heading font-bold text-3xl sm:text-4xl leading-tight text-navy">
        Pilares estratégicos que sustentam
      </h2>
      <p class="font-serif font-semibold text-2xl sm:text-3xl text-wine mt-1">o sucesso da sua empresa</p>
      <p class="mt-5 text-muted leading-relaxed">
        Seja um profissional abrindo sua primeira empresa ou um negócio maior buscando pagar menos impostos e ter segurança, a Cotta Contabilidade oferece um atendimento próximo de verdade.
      </p>
    </div>

    <!-- Abas -->
    <div class="mt-10 flex flex-wrap justify-center gap-x-8 gap-y-3 border-b border-line text-sm">
      <button class="tab-btn active pb-3 flex items-center gap-2" data-tab="abertura">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M3 21h18"/><path d="M5 21V8l7-4 7 4v13"/><line x1="9.5" y1="12" x2="9.5" y2="16"/><line x1="14.5" y1="12" x2="14.5" y2="16"/></svg>
        ABERTURA
      </button>
      <button class="tab-btn pb-3 flex items-center gap-2" data-tab="trocar">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M4 4v6h6"/><path d="M20 20v-6h-6"/><path d="M4 10a8 8 0 0 1 14-4l2 2"/><path d="M20 14a8 8 0 0 1-14 4l-2-2"/></svg>
        TROCAR CONTADOR
      </button>
      <button class="tab-btn pb-3 flex items-center gap-2" data-tab="assessoria">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><rect x="3" y="7" width="18" height="13" rx="2"/><path d="M8 7V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"/></svg>
        ASSESSORIA INTEGRADA
      </button>
      <button class="tab-btn pb-3 flex items-center gap-2" data-tab="tributario">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M4 19V5"/><path d="M4 19h16"/><polyline points="7 14 11 10 14 13 20 7"/></svg>
        PLAN. TRIBUTÁRIO
      </button>
    </div>

    <!-- Painel: Abertura (conteúdo conforme o site original) -->
    <div class="tab-panel active mt-8" id="panel-abertura">
      <div class="rounded-2xl bg-light border border-line p-7 sm:p-10 max-w-4xl mx-auto">
        <h3 class="font-heading font-bold text-2xl text-navy">Assessoria Completa para Abertura de Empresa</h3>
        <p class="mt-4 text-muted leading-relaxed">
          Abrir uma empresa de qualquer porte pode parecer estressante no Brasil. Na Cotta Contabilidade, orientamos todo o processo de forma simples e organizada, para que sua empresa esteja apta a emitir notas e operar o mais rápido possível.
        </p>
        <ul class="mt-6 space-y-3.5 text-[0.95rem] text-navy/85">
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Orientação contábil completa para a regularização da sua empresa com segurança</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Estudo prévio para adotar o regime tributário mais econômico (Simples Nacional vs Lucro Presumido vs Lucro Real)</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Assessoria no processo de registro na Junta Comercial e nas inscrições Estadual e Municipal</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Consultoria para escolha das atividades da sua empresa (CNAEs) visando a menor carga tributária possível</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Orientação sobre o tipo societário mais adequado (Empresário Individual, Sociedade LTDA, Sociedade Unipessoal, Associações)</li>
        </ul>
      </div>
    </div>

    <!-- Painel: Trocar Contador -->
    <div class="tab-panel mt-8" id="panel-trocar">
      <div class="rounded-2xl bg-light border border-line p-7 sm:p-10 max-w-4xl mx-auto">
        <h3 class="font-heading font-bold text-2xl text-navy">Troca de Contador Sem Estresse</h3>
        <p class="mt-4 text-muted leading-relaxed">
          Mudar de contador não precisa ser um problema. Nós assumimos toda a transição, do contato com o seu contador atual à parametrização completa nos nossos sistemas, sem que a sua operação pare por um segundo.
        </p>
        <ul class="mt-6 space-y-3.5 text-[0.95rem] text-navy/85">
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Nós avisamos o seu contador atual e solicitamos formalmente toda a documentação</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Conferência completa dos documentos e dados da sua empresa</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Migração 100% digital, organizada e sem custo</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Sua rotina fiscal e trabalhista segue em dia durante toda a transição</li>
        </ul>
      </div>
    </div>

    <!-- Painel: Assessoria Integrada -->
    <div class="tab-panel mt-8" id="panel-assessoria">
      <div class="rounded-2xl bg-light border border-line p-7 sm:p-10 max-w-4xl mx-auto">
        <h3 class="font-heading font-bold text-2xl text-navy">Assessoria Contábil Integrada</h3>
        <p class="mt-4 text-muted leading-relaxed">
          Cuidamos da sua empresa nas três frentes que sustentam o negócio: fiscal, trabalhista e contábil. Tudo em um só lugar, com contadores que conhecem a sua operação.
        </p>
        <ul class="mt-6 space-y-3.5 text-[0.95rem] text-navy/85">
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Área Fiscal: auxílio na emissão de NF, apurações mensais e envio das obrigações acessórias</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Área Trabalhista: folha de pagamento, INSS/FGTS, pró-labore e eSocial</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Área Contábil: escrituração, demonstrações contábeis e análise de indicadores</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Atendimento direto com contadores pelo WhatsApp</li>
        </ul>
      </div>
    </div>

    <!-- Painel: Planejamento Tributário -->
    <div class="tab-panel mt-8" id="panel-tributario">
      <div class="rounded-2xl bg-light border border-line p-7 sm:p-10 max-w-4xl mx-auto">
        <h3 class="font-heading font-bold text-2xl text-navy">Planejamento Tributário Estratégico</h3>
        <p class="mt-4 text-muted leading-relaxed">
          Analisamos os números reais da sua empresa para encontrar o enquadramento mais econômico dentro da lei. Menos imposto pago indevidamente é mais margem para o seu negócio crescer.
        </p>
        <ul class="mt-6 space-y-3.5 text-[0.95rem] text-navy/85">
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Comparativo entre Simples Nacional, Lucro Presumido e Lucro Real</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Revisão anual do enquadramento tributário</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Identificação de impostos pagos a mais e caminhos de recuperação</li>
          <li class="flex gap-3"><span class="mt-0.5 text-red">✓</span> Orientação prática em cada decisão que impacta os seus tributos</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- ============ MIGRAÇÃO / ETAPAS ============ -->
<section class="bg-light py-16 sm:py-24">
  <div class="mx-auto max-w-6xl px-5 sm:px-8">
    <div class="text-center max-w-3xl mx-auto">
      <h2 class="font-heading font-bold text-3xl sm:text-4xl leading-tight text-navy">
        Mudar de contador é fácil.
      </h2>
      <p class="font-serif font-semibold text-2xl sm:text-3xl text-wine mt-1">Nós cuidamos de tudo por você.</p>
      <p class="mt-5 font-semibold text-navy">Sem taxas ocultas, sem estresse com seu contador antigo e 100% digital.</p>
      <p class="mt-3 text-muted leading-relaxed">
        Muitos empresários permanecem em escritórios lentos ou desatualizados por medo de burocracia ou multas na transição. Veja como funciona nosso processo de migração, totalmente simples e sem dor de cabeça:
      </p>
    </div>

    <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-4">
      <article class="rounded-2xl bg-card border border-line p-6 sm:p-7 shadow-sm flex flex-col">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl border border-[#EAD3D1]">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#8E1B1B" stroke-width="2" aria-hidden="true"><rect x="4" y="5" width="16" height="16" rx="2"/><line x1="8" y1="3" x2="8" y2="7"/><line x1="16" y1="3" x2="16" y2="7"/><path d="M9 14l2 2 4-4"/></svg>
        </div>
        <h3 class="mt-4 font-heading font-semibold text-[0.95rem] tracking-wide text-navy uppercase">1. Você dá o primeiro passo</h3>
        <p class="mt-3 text-muted leading-relaxed text-sm flex-1">
          Você preenche nosso formulário rápido ou nos chama no WhatsApp. Conversamos sobre a sua empresa, entendemos a sua necessidade e explicamos como funciona a troca, sem compromisso e sem burocracia.
        </p>
        <p class="mt-4 text-[0.7rem] font-semibold tracking-[0.12em] uppercase text-emerald-600">★ Etapa 100% gratuita</p>
      </article>

      <article class="rounded-2xl bg-card border border-line p-6 sm:p-7 shadow-sm flex flex-col">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl border border-[#EAD3D1]">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#8E1B1B" stroke-width="2" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg>
        </div>
        <h3 class="mt-4 font-heading font-semibold text-[0.95rem] tracking-wide text-navy uppercase">2. Falamos com seu contador atual</h3>
        <p class="mt-3 text-muted leading-relaxed text-sm flex-1">
          Você não precisa enfrentar conversas difíceis. Nós entramos em contato com o seu contador atual e solicitamos formalmente a transferência de toda a documentação. A parte desconfortável fica com a gente.
        </p>
        <p class="mt-4 text-[0.7rem] font-semibold tracking-[0.12em] uppercase text-emerald-600">★ Etapa 100% gratuita</p>
      </article>

      <article class="rounded-2xl bg-card border border-line p-6 sm:p-7 shadow-sm flex flex-col">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl border border-[#EAD3D1]">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#8E1B1B" stroke-width="2" aria-hidden="true"><path d="M14 3H6a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9l-6-6z"/><path d="M14 3v6h6"/><path d="M9 15l2 2 4-4"/></svg>
        </div>
        <h3 class="mt-4 font-heading font-semibold text-[0.95rem] tracking-wide text-navy uppercase">3. Recepção e parametrização</h3>
        <p class="mt-3 text-muted leading-relaxed text-sm flex-1">
          Recebemos todos os documentos e dados da sua empresa, conferimos cada informação e fazemos a parametrização completa nos nossos sistemas. Tudo organizado, conferido e 100% digital.
        </p>
        <p class="mt-4 text-[0.7rem] font-semibold tracking-[0.12em] uppercase text-emerald-600">★ Etapa 100% gratuita</p>
      </article>

      <article class="rounded-2xl bg-card border border-line p-6 sm:p-7 shadow-sm flex flex-col">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl border border-[#EAD3D1]">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#8E1B1B" stroke-width="2" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M8.5 12.5l2.5 2.5 4.5-5"/></svg>
        </div>
        <h3 class="mt-4 font-heading font-semibold text-[0.95rem] tracking-wide text-navy uppercase">4. Tudo pronto para começar</h3>
        <p class="mt-3 text-muted leading-relaxed text-sm flex-1">
          Com a migração concluída e os sistemas configurados, liberamos o seu acesso e iniciamos os trabalhos. A partir daqui, é só acompanhar a sua contabilidade sempre em dia.
        </p>
        <p class="mt-4 text-[0.7rem] font-semibold tracking-[0.12em] uppercase text-transparent select-none">.</p>
      </article>
    </div>

    <div class="mt-10 flex justify-center">
      <a href="#" data-wpp class="inline-flex items-center justify-center gap-2.5 rounded-xl bg-red px-7 py-3.5 font-heading font-semibold text-sm tracking-[0.06em] uppercase text-white hover:bg-red-600 transition-colors shadow-lg shadow-red/25 btn-pulse">
        <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
        Conversar no WhatsApp
      </a>
    </div>
  </div>
</section>

<!-- ============ DIFERENCIAIS ============ -->
<section class="bg-white py-16 sm:py-24">
  <div class="mx-auto max-w-6xl px-5 sm:px-8">
    <div class="text-center max-w-3xl mx-auto">
      <span class="eyebrow pill">
        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="#B3352B" stroke-width="2" aria-hidden="true"><circle cx="12" cy="12" r="3"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M4.9 4.9l2.1 2.1M17 17l2.1 2.1M19.1 4.9L17 7M7 17l-2.1 2.1"/></svg>
        Nossos Diferenciais
      </span>
      <h2 class="mt-6 font-heading font-bold text-3xl sm:text-4xl leading-tight text-navy">
        Por que centenas de empresários
      </h2>
      <p class="font-serif font-semibold text-2xl sm:text-3xl text-wine mt-1">confiam na Cotta Contabilidade?</p>
      <p class="mt-5 text-muted leading-relaxed">
        Unimos a rapidez da tecnologia com a segurança de uma equipe de contadores qualificados.
      </p>
    </div>

    <div class="mt-12 grid gap-6 sm:grid-cols-3">
      <article class="rounded-2xl bg-light border border-line p-7 sm:p-8 flex flex-col">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl bg-[#FBECEA]">
          <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="#8E1B1B" stroke-width="2" aria-hidden="true"><circle cx="10" cy="8" r="3.2"/><path d="M4.5 20a5.5 5.5 0 0 1 11 0"/><path d="M16 9.5l1.5 1.5 3-3.5"/></svg>
        </div>
        <h3 class="mt-5 font-heading font-semibold text-[0.95rem] tracking-wide text-navy uppercase">Contabilidade consultiva de verdade</h3>
        <p class="mt-3 text-muted leading-relaxed text-sm flex-1">
          Não enviamos apenas guias de impostos. Nós analisamos toda a sua parte fiscal para evitar pagamentos incorretos, mostrando formas de economizar e te orientando em cada decisão.
        </p>
        <p class="mt-5 text-[0.68rem] font-semibold tracking-[0.14em] uppercase text-navy/60">· Segurança certificada</p>
      </article>

      <article class="rounded-2xl bg-light border border-line p-7 sm:p-8 flex flex-col">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl bg-[#FBECEA]">
          <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="#8E1B1B" stroke-width="2" aria-hidden="true"><circle cx="12" cy="9" r="5"/><path d="M9 13.5 7.5 21l4.5-2.5L16.5 21 15 13.5"/></svg>
        </div>
        <h3 class="mt-5 font-heading font-semibold text-[0.95rem] tracking-wide text-navy uppercase">Solidez e experiência de mercado</h3>
        <p class="mt-3 text-muted leading-relaxed text-sm flex-1">
          Nossa equipe conta com contadores focados em diversos tipos de negócios: prestadores de serviços, médicos, comércios e indústrias. Cuidado total e dentro da lei.
        </p>
        <p class="mt-5 text-[0.68rem] font-semibold tracking-[0.14em] uppercase text-navy/60">· Segurança certificada</p>
      </article>

      <article class="rounded-2xl bg-light border border-line p-7 sm:p-8 flex flex-col">
        <div class="inline-flex h-11 w-11 items-center justify-center rounded-xl bg-[#FBECEA]">
          <svg width="21" height="21" viewBox="0 0 24 24" fill="none" stroke="#8E1B1B" stroke-width="2" aria-hidden="true"><path d="M17 8h1a3 3 0 0 1 0 6h-1"/><path d="M4 8h13v6a5 5 0 0 1-5 5H9a5 5 0 0 1-5-5V8z"/><path d="M8 2v3M12 2v3"/></svg>
        </div>
        <h3 class="mt-5 font-heading font-semibold text-[0.95rem] tracking-wide text-navy uppercase">Atendimento humanizado</h3>
        <p class="mt-3 text-muted leading-relaxed text-sm flex-1">
          Detestamos burocratizar o contato. Fale diretamente com nossos contadores no WhatsApp, sem robôs ou tickets demorados.
        </p>
        <p class="mt-5 text-[0.68rem] font-semibold tracking-[0.14em] uppercase text-navy/60">· Segurança certificada</p>
      </article>
    </div>
  </div>
</section>

<!-- ============ FAQ ============ -->
<section id="duvidas" class="bg-light py-16 sm:py-24">
  <div class="mx-auto max-w-4xl px-5 sm:px-8">
    <div class="text-center">
      <span class="eyebrow pill">+ Dúvidas Frequentes</span>
      <h2 class="mt-6 font-heading font-bold text-3xl sm:text-4xl leading-tight text-navy">
        Perguntas Frequentes &amp;
      </h2>
      <p class="font-serif font-semibold text-2xl sm:text-3xl text-wine mt-1">Esclarecimentos Finais</p>
      <p class="mt-5 text-muted leading-relaxed max-w-2xl mx-auto">
        Ficou com alguma dúvida sobre como a Cotta Contabilidade pode ajudar no dia a dia do seu negócio? Reunimos as perguntas mais comuns de quem quer mudar de contador ou abrir uma empresa:
      </p>
    </div>

    <div class="mt-10 space-y-4">
      <div class="faq-item rounded-xl bg-card border border-line shadow-sm">
        <button class="faq-toggle w-full flex items-center justify-between gap-4 px-6 py-5 text-left">
          <span class="font-heading font-semibold text-navy text-[0.95rem] flex items-center gap-2.5">
            <span class="text-muted" aria-hidden="true">?</span> Como funciona a troca de contador para a Cotta Contabilidade?
          </span>
          <svg class="faq-chevron shrink-0" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#5B6472" stroke-width="2" aria-hidden="true"><polyline points="6 9 12 15 18 9"/></svg>
        </button>
        <div class="faq-answer px-6 pb-6 text-muted leading-relaxed text-[0.95rem]">
          É extremamente simples e totalmente sem estresse! Nós cuidamos de tudo. Após você decidir mudar, nós mesmos avisamos seu antigo contador sobre a saída de forma amigável, pedimos todos os documentos da sua empresa e trazemos tudo para a Cotta. Você não precisa passar por conversas desconfortáveis ou ficar resolvendo burocracia. A mudança é 100% gratuita.
        </div>
      </div>

      <div class="faq-item rounded-xl bg-card border border-line shadow-sm">
        <button class="faq-toggle w-full flex items-center justify-between gap-4 px-6 py-5 text-left">
          <span class="font-heading font-semibold text-navy text-[0.95rem] flex items-center gap-2.5">
            <span class="text-muted" aria-hidden="true">?</span> Vocês atendem empresas do Simples Nacional? E outros regimes?
          </span>
          <svg class="faq-chevron shrink-0" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#5B6472" stroke-width="2" aria-hidden="true"><polyline points="6 9 12 15 18 9"/></svg>
        </button>
        <div class="faq-answer px-6 pb-6 text-muted leading-relaxed text-[0.95rem]">
          Sim, com certeza! O Simples Nacional é o regime que mais atendemos e temos contadores experientes no assunto. Atendemos prestadores de serviços (TI, marketing, advocacia), clínicas médicas, comércio local, lojas virtuais e pequenas indústrias. Também trabalhamos muito bem com o Lucro Presumido e Lucro Real para empresas maiores, fazendo todo o planejamento para que você tenha a maior economia possível.
        </div>
      </div>

      <div class="faq-item rounded-xl bg-card border border-line shadow-sm">
        <button class="faq-toggle w-full flex items-center justify-between gap-4 px-6 py-5 text-left">
          <span class="font-heading font-semibold text-navy text-[0.95rem] flex items-center gap-2.5">
            <span class="text-muted" aria-hidden="true">?</span> Quanto tempo demora para regularizar a empresa e começar a faturar?
          </span>
          <svg class="faq-chevron shrink-0" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#5B6472" stroke-width="2" aria-hidden="true"><polyline points="6 9 12 15 18 9"/></svg>
        </button>
        <div class="faq-answer px-6 pb-6 text-muted leading-relaxed text-[0.95rem]">
          Em média, o processo de abertura de empresa leva de 3 a 7 dias úteis, após envio do contrato social. Nossa equipe faz tudo: cria o contrato da sua empresa do zero, pede a liberação dos registros na prefeitura e no estado, ajuda a escolher o jeito mais barato de pagar seus impostos e te entrega o sistema de notas fiscais pronto para usar.
        </div>
      </div>

      <div class="faq-item rounded-xl bg-card border border-line shadow-sm">
        <button class="faq-toggle w-full flex items-center justify-between gap-4 px-6 py-5 text-left">
          <span class="font-heading font-semibold text-navy text-[0.95rem] flex items-center gap-2.5">
            <span class="text-muted" aria-hidden="true">?</span> Quais serviços estão inclusos no honorário?
          </span>
          <svg class="faq-chevron shrink-0" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#5B6472" stroke-width="2" aria-hidden="true"><polyline points="6 9 12 15 18 9"/></svg>
        </button>
        <div class="faq-answer px-6 pb-6 text-muted leading-relaxed text-[0.95rem]">
          Nosso honorário inclui o serviço completo dividido em 3 partes: 1) Área Fiscal: Auxílio na emissão de NF, apurações mensais e envio das obrigações acessórias, envio das guias mensais de pagamento; 2) Área Trabalhista: cálculo de salário dos funcionários, impostos (INSS/FGTS), pró-labore dos sócios e envio das obrigações acessórias (eSocial); 3) Área Contábil: Escrituração contábil, elaboração de demonstrações contábeis, análise de indicadores e assessoria contábil.
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ CTA FINAL ============ -->
<section class="cta-bg text-white py-16 sm:py-24">
  <div class="mx-auto max-w-4xl px-5 sm:px-8 text-center">
    <p class="eyebrow text-red justify-center">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><circle cx="12" cy="9" r="5"/><path d="M9 13.5 7.5 21l4.5-2.5L16.5 21 15 13.5"/></svg>
      Comece com o pé direito
    </p>
    <h2 class="mt-5 font-heading font-bold text-3xl sm:text-5xl leading-tight">
      O crescimento seguro da sua empresa
    </h2>
    <p class="font-serif font-semibold text-2xl sm:text-4xl text-[#E86A5E] mt-2 leading-snug">
      começa com uma contabilidade competente.
    </p>
    <p class="mt-6 mx-auto max-w-2xl text-white/80 leading-relaxed font-medium">
      Elimine as dores de cabeça do DP, reduza impostos legalmente com planejamento tributário adequado e mude os rumos da sua empresa.
    </p>
    <div class="mt-9 flex flex-col sm:flex-row justify-center gap-4">
      <a href="#" data-wpp class="inline-flex items-center justify-center rounded-xl bg-red px-7 py-4 font-heading font-semibold text-sm tracking-[0.06em] uppercase text-white hover:bg-red-600 transition-colors shadow-lg shadow-red/25 btn-pulse">
        Falar com o Contador
      </a>
      <a href="#" data-wpp-proposta class="inline-flex items-center justify-center rounded-xl border border-white/30 px-7 py-4 font-heading font-semibold text-sm tracking-[0.06em] uppercase text-white hover:bg-white/10 transition-colors btn-pulse-outline">
        Solicitar proposta para minha empresa
      </a>
    </div>
  </div>
</section>

<!-- ============ FOOTER ============ -->
<footer class="bg-navy-900 text-white pt-14 pb-8 border-t border-white/10">
  <div class="mx-auto max-w-6xl px-5 sm:px-8">
    <div class="grid gap-10 md:grid-cols-3">
      <div>
        <div class="flex items-center gap-3">
<img src="data:image/png;base64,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" alt="Cotta Contabilidade" class="h-20 w-auto" />
        </div>
        <p class="mt-4 text-sm text-white/60 leading-relaxed max-w-xs">
          Consultoria fiscal, societária e trabalhista. Orientamos sua empresa na redução legal de tributos e na manutenção da conformidade contábil.
        </p>
        <p class="mt-4 inline-flex items-center gap-2 text-[0.7rem] font-semibold tracking-[0.12em] uppercase text-red">
          <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><path d="M12 3l7 3v5c0 4.5-3 8.5-7 10-4-1.5-7-5.5-7-10V6l7-3z"/></svg>
          Transição 100% segura
        </p>
      </div>

      <div>
        <h4 class="text-[0.72rem] font-semibold tracking-[0.16em] uppercase text-white/70">Contato &amp; Endereço</h4>
        <ul class="mt-4 space-y-3 text-sm text-white/75">
          <li class="flex items-center gap-3">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><path d="M12 21s-7-5.5-7-11a7 7 0 0 1 14 0c0 5.5-7 11-7 11Z"/><circle cx="12" cy="10" r="2.5"/></svg>
            Dom Silvério - MG
          </li>
          <li class="flex items-center gap-3">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><path d="M22 16.9v3a2 2 0 0 1-2.2 2A19.8 19.8 0 0 1 2.1 4.2 2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7c.1 1 .4 2 .7 2.9a2 2 0 0 1-.5 2.1L8 10a16 16 0 0 0 6 6l1.3-1.3a2 2 0 0 1 2.1-.5c.9.3 1.9.6 2.9.7a2 2 0 0 1 1.7 2z"/></svg>
            (31) 9 9966-2226 / (31) 9 8446-4646
          </li>
          <li class="flex items-center gap-3">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg>
            <a href="mailto:contabilidadedecotta@yahoo.com.br" class="hover:text-white transition-colors">contabilidadedecotta@yahoo.com.br</a>
          </li>
          <li class="flex items-center gap-3">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#E23E32" stroke-width="2" aria-hidden="true"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg>
            <a href="mailto:cotta@saoromao.com.br" class="hover:text-white transition-colors">cotta@saoromao.com.br</a>
          </li>
        </ul>
      </div>

      <div>
        <h4 class="text-[0.72rem] font-semibold tracking-[0.16em] uppercase text-white/70">Credenciais Legais</h4>
        <p class="mt-4 text-sm text-white/75">Cotta Contabilidade<br />CNPJ: 35.234.581/0001-00</p>
        <p class="mt-4 inline-flex items-center gap-2 rounded border border-white/20 px-3 py-1.5 text-[0.68rem] font-semibold tracking-[0.1em] uppercase text-white/70">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><rect x="5" y="11" width="14" height="10" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg>
          Conexão criptografada SSL
        </p>
      </div>
    </div>

    <div class="mt-12 pt-6 border-t border-white/10 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-white/45">
      <p>© <span id="ano"></span> Cotta Contabilidade. Todos os direitos reservados.</p>
      <p>LGPD em Conformidade</p>
    </div>
  </div>
</footer>

<script>
  // >>> WhatsApp principal do rodapé do site original
  var WPP = "5531999662226";
  var MSG_PADRAO   = encodeURIComponent("Olá! Vim pelo site da Cotta Contabilidade e gostaria de falar com o contador.");
  var MSG_PROPOSTA = encodeURIComponent("Olá! Vim pelo site e gostaria de solicitar uma proposta para a minha empresa.");

  document.querySelectorAll("[data-wpp]").forEach(function(el){
    el.href = "https://wa.me/" + WPP + "?text=" + MSG_PADRAO;
    el.target = "_blank"; el.rel = "noopener";
    el.addEventListener("click", function(){
      if (typeof gtag === "function") {
        gtag('event', 'conversion', {'send_to': 'AW-18342360524/gWehCLik5NocEMzrqKpE'});
      }
    });
  });
  document.querySelectorAll("[data-wpp-proposta]").forEach(function(el){
    el.href = "https://wa.me/" + WPP + "?text=" + MSG_PROPOSTA;
    el.target = "_blank"; el.rel = "noopener";
    el.addEventListener("click", function(){
      if (typeof gtag === "function") {
        gtag('event', 'conversion', {'send_to': 'AW-18342360524/gWehCLik5NocEMzrqKpE'});
      }
    });
  });

  document.getElementById("ano").textContent = new Date().getFullYear();

  // Abas de serviços
  var tabs = document.querySelectorAll(".tab-btn");
  tabs.forEach(function(btn){
    btn.addEventListener("click", function(){
      tabs.forEach(function(b){ b.classList.remove("active"); });
      document.querySelectorAll(".tab-panel").forEach(function(p){ p.classList.remove("active"); });
      btn.classList.add("active");
      document.getElementById("panel-" + btn.dataset.tab).classList.add("active");
    });
  });

  // FAQ acordeão
  document.querySelectorAll(".faq-toggle").forEach(function(btn){
    btn.addEventListener("click", function(){
      btn.closest(".faq-item").classList.toggle("open");
    });
  });
</script>

</body>
</html>
