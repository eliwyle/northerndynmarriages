---
permalink: /tables/
title: "Tables"
author_profile: false
toc: false
---

The tables on this site were created with the use of Microsoft Access and Excel. They compile data on individuals, families, and marriage alliances drawn from funerary epitaphs and official biographies.
## Marriages of Northern Wei Emperors prior to Emperor Xiaowen (r. 471-499 CE)  

<table id="NWEmptbl" style="border-collapse: collapse;">
    <script>
      fetch({{ "/files/marriagerelations^Mperiods_NWemperorspreXW.csv" | relative_url | jsonify }})
        .then(r => {
          if (!r.ok) throw new Error('HTTP ' + r.status);
          return r.text();
        })
        .then(text => {
          const rows = text.trim().split(/\r?\n/).map(row => row.split(','));
          document.getElementById('NWEmptbl').innerHTML =
            '<tr>' + rows[0].map(h => `<th style="background:#f4f4f4">${h}</th>`).join('') + '</tr>'
            + rows.slice(1).map(row =>
                '<tr>' + row.map(c => `<td style="border:1px solid #ccc; padding:6px 10px">${c}</td>`).join('') +
  '</tr>'
              ).join('');
        })
        .catch(e => console.error('CSV load failed:', e));
    </script>
  </table>

  ---
## Marriages of Sixteen Kingdoms (300-450 CE) ruling families
![SixteenKingdomsRulingMarriages]({{"/files/SixteenKingdomsrulingmarriages.pdf" | relative_url }})
