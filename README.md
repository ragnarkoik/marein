# Marein OÜ veebileht

Staatiline veebileht, mida saab majutada GitHub Pagesis.

## Avaldamine

GitHub Pages avaldab `main` haru muudatused aadressil https://ragnarkoik.github.io/marein/.
Radicenteri testileht laetakse automaatselt FTP/FTPS-iga üles `test/` kausta, kui muudetakse
`index.html` või `images/` faile.
Live-sait avaldatakse eraldi töövooga ainult käsitsi kinnitamisel või `deploy-live-` algusega
sildi lisamisel. Live-töövoog laadib failid FTP-kasutaja juurkausta, mis peab olema piiratud
Radicenteri `public_html` kaustaga.

Radicenteri üleslaadimiseks lisa hoidlas **Settings → Secrets and variables → Actions** juurde:

- `RADICENTER_FTP_USERNAME`
- `RADICENTER_FTP_PASSWORD`

Paroole ei tohi panna lähtekoodi ega siia vestlusesse. Testitöövoog ei muuda `www` juurkausta DNS-i ega sisu.
Testüleslaadimise saab käivitada hoidla **Actions → Deploy test site to Radicenter → Run workflow** kaudu.
Live'i avaldamiseks vali **Actions → Deploy live site to Radicenter → Run workflow** ja kinnita
`confirm_live`; töövoog kasutab samu Radicenteri Actionsi saladusi.

Hinnapäringu vorm kasutab FormSubmiti teenust. Esimene päring võib vajada `info@marein.ee` aadressile saadetud kinnituse aktsepteerimist.
