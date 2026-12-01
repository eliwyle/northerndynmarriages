---
permalink: /tables/
title: "Tables"
author_profile: false
toc: false
---

The tables on this site were created with the use of Microsoft Access and Excel. They compile data on individuals, families, and marriage alliances drawn from funerary epitaphs and official biographies.
## Marriages of Northern Wei Emperors  
 <!DOCTYPE html>
  <html>
  <head>
    <meta charset="utf-8">
    <title>Data</title>
    <style>
      table { border-collapse: collapse; font-family: sans-serif; }
      th, td { border: 1px solid #ccc; padding: 6px 10px; }
      th { background: #f4f4f4; }
    </style>
  </head>
  <body>
    <table id="NWemp"></table>

    <script>
      fetch('marriagerelations^Mperiods_NWemperorspreXW.csv')          // path relative to index.html
        .then(r => r.text())
        .then(text => {
          // naive parse: assumes no commas inside quoted fields
          const rows = text.trim().split('\n').map(r => r.split(','));
          const header = rows[0];
          const tbl = document.getElementById('tbl');

          tbl.innerHTML =
            '<tr>' + header.map(h => `<th>${h}</th>`).join('') + '</tr>' +
            rows.slice(1).map(row =>
              '<tr>' + row.map(c => `<td>${c}</td>`).join('') + '</tr>'
            ).join('');
        });
    </script>
  </body>
  </html>
