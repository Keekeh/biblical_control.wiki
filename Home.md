``<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <title>Leitura da Bíblia</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #000000;
      padding: 20px;
      color: #fff;
    }
    h1 {
      text-align: center;
      color: #fff;
    }
    p{
      color: #fff;
    }
    .book {
      background: #5606f8;
      border-radius: 8px;
      padding: 15px;
      margin-bottom: 15px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .chapters {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }
    label {
      font-size: 13px;
      background: #f00404;
      padding: 4px 6px;
      border-radius: 4px;
      cursor: pointer;
    }
  </style>
</head>
<body>

<h1>Leitura da Bíblia 📖</h1>
<p>Marque os capítulos já lidos. O progresso é salvo localmente no navegador.</p>

<div id="bible"></div>

<script>
// Estrutura da Bíblia (livro: capítulos)
const bible = {
  "Gênesis": 50, "Êxodo": 40, "Levítico": 27, "Números": 36, "Deuteronômio": 34,
  "Josué": 24, "Juízes": 21, "Rute": 4, "1 Samuel": 31, "2 Samuel": 24,
  "1 Reis": 22, "2 Reis": 25, "1 Crônicas": 29, "2 Crônicas": 36, "Esdras": 10,
  "Neemias": 13, "Ester": 10, "Jó": 42, "Salmos": 150, "Provérbios": 31,
  "Eclesiastes": 12, "Cantares": 8, "Isaías": 66, "Jeremias": 52, "Lamentações": 5,
  "Ezequiel": 48, "Daniel": 12, "Oséias": 14, "Joel": 3, "Amós": 9,
  "Obadias": 1, "Jonas": 4, "Miquéias": 7, "Naum": 3, "Habacuque": 3,
  "Sofonias": 3, "Ageu": 2, "Zacarias": 14, "Malaquias": 4,
  "Mateus": 28, "Marcos": 16, "Lucas": 24, "João": 21, "Atos": 28,
  "Romanos": 16, "1 Coríntios": 16, "2 Coríntios": 13, "Gálatas": 6,
  "Efésios": 6, "Filipenses": 4, "Colossenses": 4, "1 Tessalonicenses": 5,
  "2 Tessalonicenses": 3, "1 Timóteo": 6, "2 Timóteo": 4, "Tito": 3,
  "Filemom": 1, "Hebreus": 13, "Tiago": 5, "1 Pedro": 5, "2 Pedro": 3,
  "1 João": 5, "2 João": 1, "3 João": 1, "Judas": 1, "Apocalipse": 22
};

const container = document.getElementById('bible');

// Usa localStorage (armazenamento local persistente)
const saved = JSON.parse(localStorage.getItem('bibleProgress') || '{}');

for (const book in bible) {
  const bookDiv = document.createElement('div');
  bookDiv.className = 'book';

  const title = document.createElement('h3');
  title.textContent = book;
  bookDiv.appendChild(title);

  const chaptersDiv = document.createElement('div');
  chaptersDiv.className = 'chapters';

  for (let i = 1; i <= bible[book]; i++) {
    const id = `${book}-${i}`;

    const checkbox = document.createElement('input');
    checkbox.type = 'checkbox';
    checkbox.id = id;
    checkbox.checked = saved[id] || false;

    checkbox.addEventListener('change', () => {
      saved[id] = checkbox.checked;
      localStorage.setItem('bibleProgress', JSON.stringify(saved));
    });

    const label = document.createElement('label');
    label.htmlFor = id;
    label.textContent = i;

    chaptersDiv.appendChild(checkbox);
    chaptersDiv.appendChild(label);
  }

  bookDiv.appendChild(chaptersDiv);
  container.appendChild(bookDiv);
}
</script>

</body>
</html>
