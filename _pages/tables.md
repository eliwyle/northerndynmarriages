---
permalink: /tables/
title: "Tables"
author_profile: false
toc: false
---

The tables on this site were created with the use of Microsoft Access and Excel. They compile data on individuals, families, and marriage alliances drawn from funerary epitaphs and official biographies.
## Marriages of Northern Wei Emperors  
<script>
      Papa.parse('marriagerelations^Mperiods_NWemperorspreXW.csv', {
        download: true,
        header: true,
        complete: ({ data }) => {
          const cols = Object.keys(data[0]);
          const tbl = document.getElementById('tbl');

          tbl.innerHTML =
            '<tr>' + cols.map(c => `<th>${c}</th>`).join('') + '</tr>' +
            data.map(row =>
              '<tr>' + cols.map(c => `<td>${row[c] ?? ''}</td>`).join('') + '</tr>'
            ).join('');

          // click a header to sort
          tbl.querySelectorAll('th').forEach((th, i) => {
            th.onclick = () => {
              const asc = th.dataset.asc !== '1';
              th.dataset.asc = asc ? '1' : '0';
              data.sort((a, b) =>
                (a[cols[i]] > b[cols[i]] ? 1 : -1) * (asc ? 1 : -1));
              complete({ data });  // re-render
            };
          });
        }
      });
    </script>
