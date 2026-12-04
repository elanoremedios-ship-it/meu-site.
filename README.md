<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Currículo - Elano Ramires dos Remédios Oliveira</title>
  <style>
    :root {
      --accent: #b94d2d;
      --ink: #262626;
      --muted: #666;
      --paper: #f7f3ee;
      --card: #fff;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      padding: 32px 16px;
      background: var(--paper);
      color: var(--ink);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.5;
    }
    main {
      width: min(900px, 100%);
      margin: 0 auto;
    }
    .accent {
      width: 38px;
      height: 5px;
      margin-bottom: 24px;
      border-radius: 5px;
      background: var(--accent);
    }
    h1 {
      margin: 0;
      font-size: clamp(2rem, 5vw, 3rem);
      line-height: 1.08;
      letter-spacing: -1px;
    }
    .subtitle { margin: 8px 0 26px; color: var(--muted); }
    .card {
      margin-bottom: 18px;
      padding: 24px;
      background: var(--card);
      border-radius: 3px;
    }
    h2 {
      margin: 0 0 14px;
      font-size: 1.35rem;
      font-weight: 500;
    }
    p { margin: 6px 0; }
    .contact-grid, .columns {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 18px;
    }
    .columns .card { margin: 0; }
    .label { font-weight: 700; }
    .muted { color: var(--muted); }
    ul { margin: 0; padding-left: 22px; }
    li { margin: 5px 0; }
    .bottom { margin-top: 18px; }
    @media (max-width: 620px) {
      body { padding: 22px 12px; }
      .card { padding: 19px; }
      .contact-grid, .columns { grid-template-columns: 1fr; gap: 0; }
      .columns .card + .card { margin-top: 18px; }
    }
    @media print {
      body { padding: 0; background: #fff; }
      main { width: 100%; }
      .card { break-inside: avoid; border: 1px solid #eee; }
    }
  </style>
</head>
<body>
  <main>
    <div class="accent" aria-hidden="true"></div>
    <header>
      <h1>Elano Ramires dos Remédios Oliveira</h1>
      <p class="subtitle">Currículo Profissional</p>
    </header>

    <section class="card" aria-label="Informações de contato">
      <div class="contact-grid">
        <div>
          <p><span class="label">Telefone:</span> (55) 47 98800-6820</p>
          <p><span class="label">E-mail:</span> elanoramires3@gmail.com</p>
          <p><span class="label">Endereço:</span> Rua Ribeirão do Ouro, bairro Divineia, Rio dos Cedros</p>
        </div>
        <div>
          <p><span class="label">CPF:</span> 065.980.392-58</p>
          <p><span class="label">Data de nascimento:</span> 11/04/2011</p>
        </div>
      </div>
    </section>

    <section class="card">
      <h2>Objetivo</h2>
      <p>Busco uma oportunidade para desenvolver minhas habilidades, adquirir experiência profissional e contribuir com dedicação, responsabilidade e vontade de aprender.</p>
    </section>

    <div class="columns">
      <section class="card">
        <h2>Experiência profissional</h2>
        <p><strong>Jovem Aprendiz – Carisma</strong></p>
        <p>Cursando Automação</p>
        <p class="muted">Período: 22 de janeiro de 2026 a 11 de dezembro de 2026</p>
      </section>

      <section class="card">
        <h2>Escolaridade</h2>
        <p><strong>Ensino Fundamental – 9º ano</strong></p>
        <p>9º ano</p>
        <p><span class="label">Escola:</span> Escola Giovani Trentini</p>
        <p><span class="label">Turno:</span> matutino</p>
      </section>
    </div>

    <div class="columns bottom">
      <section class="card">
        <h2>Cursos concluídos</h2>
        <ul>
          <li>Robótica</li>
          <li>IA na Prática</li>
        </ul>
      </section>

      <section class="card">
        <h2>Habilidades</h2>
        <ul>
          <li>Organização</li>
          <li>Responsabilidade</li>
          <li>Facilidade para aprender</li>
          <li>Trabalho em equipe</li>
          <li>Conhecimentos básicos de informática</li>
        </ul>
      </section>
    </div>
  </main>
</body>
</html>
