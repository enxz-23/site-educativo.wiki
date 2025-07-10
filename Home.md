
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <title>Plataforma Educativa Escolar - Modo Escuro</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    * {
      margin: 0; padding: 0; box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background-color: #121212;
      color: #e0e0e0;
      line-height: 1.6;
    }

    header {
      background-color: #0d47a1; /* azul escuro */
      padding: 20px;
      color: #bbdefb;
      text-align: center;
      box-shadow: 0 2px 8px #00000088;
    }

    nav {
      background-color: #000000dd; /* quase preto translúcido */
      display: flex;
      justify-content: center;
      box-shadow: 0 1px 5px #000000aa;
    }

    nav a {
      color: #90caf9; /* azul claro */
      text-decoration: none;
      padding: 15px 20px;
      display: inline-block;
      transition: background-color 0.3s ease;
    }

    nav a:hover {
      background-color: #1565c0; /* azul médio */
      color: #e3f2fd;
    }

    section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }

    .card {
      background-color: #1e1e2f; /* azul bem escuro */
      border-radius: 10px;
      padding: 20px;
      margin-bottom: 20px;
      box-shadow: 0 2px 10px #000000cc;
    }

    h2 {
      margin-bottom: 15px;
      color: #64b5f6; /* azul claro */
    }

    a {
      color: #90caf9;
      transition: color 0.3s ease;
    }

    a:hover {
      color: #bbdefb;
    }

    iframe {
      width: 100%;
      height: 315px;
      border: none;
      border-radius: 10px;
      box-shadow: 0 0 8px #1565c0aa;
    }

    footer {
      text-align: center;
      padding: 20px;
      background-color: #000000cc;
      color: #90caf9;
      margin-top: 50px;
      box-shadow: 0 -2px 8px #000000bb;
    }
  </style>
</head>
<body>

  <header>
    <h1>Estudo Interativo Escolar 📱📘</h1>
    <p>Aprenda de forma divertida com quizzes, vídeos e simuladores!</p>
  </header>

  <nav>
    <a href="#inicio">Início</a>
    <a href="#quizzes">Quizzes</a>
    <a href="#simuladores">Simuladores</a>
    <a href="#conteudos">Conteúdos</a>
  </nav>

  <section id="inicio">
    <div class="card">
      <h2>📢 Sobre o Projeto</h2>
      <p>Este site foi criado com base em uma pesquisa escolar com estudantes do Ensino Médio. A proposta é ajudar nos estudos usando o celular, oferecendo atividades como quizzes, simuladores e vídeos interativos, especialmente nas matérias mais pedidas: Matemática, Física, Química e Biologia.</p>
    </div>
  </section>

  <section id="quizzes">
    <div class="card">
      <h2>❓ Quizzes Educativos</h2>
      <p>Revise conteúdos com perguntas de múltipla escolha. Divertido e eficaz!</p>
      <ul>
        <li><a href="https://pt.quizur.com/tag/or-matematica" target="_blank">Quiz de Matemática</a></li>
        <li><a href="https://pt.quizur.com/tag/PT-quimica" target="_blank">Quiz de Química</a></li>
        <li><a href="https://rachacuca.com.br/quiz/fisica/" target="_blank">Quiz de Física</a></li>
        <li><a href="https://pt.quizur.com/tag/QD-biologia" target="_blank">Quiz de Biologia</a></li>
      </ul>
    </div>
  </section>

  <section id="simuladores">
    <div class="card">
      <h2>⚙️ Simuladores</h2>
      <p>Experimente conceitos da Física e da Química em simulações interativas.</p>
      <ul>
        <li><a href="https://www.laboratoriovirtual.fisica.ufc.br/queda-livre" target="_blank">Simulador de Queda Livre</a></li>
        <li><a href="https://phet.colorado.edu/pt_BR/simulations/reactants-products-and-leftovers" target="_blank">Simulador de Reações Químicas</a></li>
        <li><a href="https://phet.colorado.edu/pt_BR/simulations/energy-forms-and-changes" target="_blank">Simulador de Energia e Movimento</a></li>
      </ul>
    </div>
  </section>

  <section id="conteudos">
    <div class="card">
      <h2>🎥 Vídeos Explicativos</h2>
      <p>Assista a aulas curtas e objetivas. Os vídeos são selecionados com base nos recursos mais usados pelos alunos.</p>
      <iframe src="https://www.youtube.com/embed/IvUMU2rFh74" title="Vídeo Matemática" allowfullscreen></iframe>
    </div>

    <div class="card">
      <h2>📚 Textos e Resumos</h2>
      <p>Links e PDFs com resumos para reforçar seu aprendizado.</p>
      <ul>
        <li><a href="#">Resumo de Biologia - Genética</a></li>
        <li><a href="#">Resumo de Física - Cinemática</a></li>
        <li><a href="#">Resumo de Química - Ligações Químicas</a></li>
      </ul>
    </div>
  </section>

  <footer>
    <p>© 2025 Plataforma Interativa Escolar • Criado por estudantes para estudantes</p>
  </footer>

</body>
</html>
