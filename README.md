# Shanti Expert — Sistem de Ticketing IT

Aplicație web de ticketing IT pentru compania **Shanti Expert**, destinată gestionării solicitărilor de suport tehnic și a cererilor de achiziții IT din partea firmelor client.

## Demo rapid

| Rol | Email | Parolă |
|-----|-------|--------|
| Admin Shanti Expert | `admin@shantiexpert.ro` | `Admin2024` |
| Utilizator (creat de tine) | email autorizat de admin | parola aleasă la înregistrare |

---

## Funcționalități

### Autentificare
- Login cu email și parolă
- Creare cont (doar pentru emailuri pre-autorizate de admin)
- Forgot password (simulat)
- Completare profil obligatorie la prima autentificare

### Modul Admin (Shanti Expert)
- **Dashboard** — statistici generale: tichete, utilizatori, firme
- **Firme** — adăugare/ștergere firme client, gestionare emailuri autorizate per firmă, marcare roluri Manager
- **Utilizatori** — vizualizare toți utilizatorii, setare/retragere rol Manager, ștergere conturi
- **Toate tichetele** — vizualizare globală cu filtre: firmă, modul, status, prioritate; schimbare status direct din tichet

### Modul Suport IT (utilizatori)
- Postare tichete cu titlu, descriere, prioritate (Low/Medium/High), categorie
- Date utilizator vizibile automat pe fiecare tichet (nume, firmă, funcție, telefon, AnyDesk)
- Upload fișiere/screenshots atașate
- Zonă comentarii bidirecționale (utilizator ↔ tehnician Shanti)
- Statusuri: Nou/Deschis → În lucru → Rezolvat / În așteptare

### Modul Achiziții IT (utilizatori)
- Cerere de achiziție cu selectare superior validant (Manager marcat de admin)
- Notificare email simulată la trimitere
- Buton **DE ACORD** (verde) / **NU SUNT DE ACORD** (roșu) pentru manager
- Manager primește notificare și validează din aplicație
- Tichet marcat ca „Așteaptă validare" până la decizia managerului

---

## Tehnologie

- **HTML + CSS + JavaScript** pur — fără framework-uri externe
- **localStorage** — stocare date în browser (demo/prototip)
- **Single File App** — totul în `index.html`, nu necesită server

---

## Instalare și rulare locală

```bash
# Clonează repository-ul
git clone https://github.com/USERNAME/shanti-expert-ticketing.git

# Intră în director
cd shanti-expert-ticketing

# Deschide direct în browser
open index.html
# sau dublu-click pe index.html
```

Nu necesită Node.js, npm, sau alt server. Funcționează direct în orice browser modern (Chrome, Firefox, Edge, Safari).

---

## Deploy pe GitHub Pages

1. Mergi la **Settings** → **Pages** în repository
2. La **Source** selectează `main` branch și folder `/ (root)`
3. Apasă **Save**
4. Aplicația va fi disponibilă la `https://USERNAME.github.io/shanti-expert-ticketing/`

---

## Structura datelor (localStorage)

```
se_users          — lista utilizatorilor
se_companies      — firmele înregistrate
se_allowed_emails — emailurile autorizate per firmă
se_tickets        — toate tichetele
se_initialized    — flag inițializare
```

---

## Flux de configurare (pași recomandați)

1. Login ca **Admin** (`admin@shantiexpert.ro` / `Admin2024`)
2. Mergi la **Firme** → adaugă firma client
3. Click pe **Email-uri** la firmă → adaugă emailurile angajaților
4. Marchează cu rol **Manager** utilizatorii care vor valida achizițiile
5. Utilizatorul accesează aplicația → **Creează cont** cu emailul autorizat
6. Completează profilul (nume, funcție, telefon, AnyDesk)
7. Poate posta tichete din **Suport IT** sau **Achiziții IT**

---

## Notă

Aplicația este un **prototip/demo** cu date stocate în browser (localStorage).  
Pentru producție, datele trebuie migrate către un backend real (ex: Firebase, Supabase, sau API REST propriu).  
Notificările email sunt **simulate** (afișate ca mesaje în interfață).

---

**Shanti Expert** · Mentenanță IT · Consultanță IT · Servicii IT  
[shantiexpert.ro](https://www.shantiexpert.ro) · office@shantiexpert.ro · +40 763 814 430
