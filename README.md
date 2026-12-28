# Marein OÜ veebileht

Staatiline veebileht, mida saab majutada GitHub Pagesis.

## Avaldamine

GitHub Pages avaldab `main` haru muudatused aadressil https://ragnarkoik.github.io/marein/.
Radicenteri testileht laetakse automaatselt FTP/FTPS-iga üles `test/` kausta, kui muudetakse
`index.html` või `images/` faile.

Radicenteri üleslaadimiseks lisa hoidlas **Settings → Secrets and variables → Actions** juurde:

- `RADICENTER_FTP_USERNAME`
- `RADICENTER_FTP_PASSWORD`

Paroole ei tohi panna lähtekoodi ega siia vestlusesse. `www` juurkausta DNS-i ega sisu see töövoog ei muuda.
Testüleslaadimise saab käivitada hoidla **Actions → Deploy test site to Radicenter → Run workflow** kaudu.

Hinnapäringu vorm kasutab FormSubmiti teenust. Esimene päring võib vajada `info@marein.ee` aadressile saadetud kinnituse aktsepteerimist.
