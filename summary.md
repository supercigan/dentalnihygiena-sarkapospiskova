# Dentální hygiena – Šárka Pospíšková | Progress

## Stav projektu
Hotovo: první verze kompletního jednostránkového webu.

## Zdroje informací
- Facebook stránka: screenshot `dentalnihygienauh.png`
- Název: Dentální hygiena Uherské Hradiště
- Hygienistka: Šárka Pospíšková, DiS.
- Adresa: V Teničkách 640, 686 01 Uherské Hradiště
- Tel: 733 543 967
- Služby: AIRFLOW (pískování), Bělení zubů (White Dental Beauty), Dentální hygiena, Prevence

## Design rozhodnutí

### Fonty
- **Nadpisy:** Plus Jakarta Sans (800w) — moderní geometrický, zdravotnictví, wellness
- **Text:** Inter (400/500/600w) — maximální čitelnost, standard UI

### Paleta
| Proměnná | Hex | Použití |
|---|---|---|
| --teal-dark | #0A6E6E | Primary brand, CTA buttons, links |
| --teal | #0D8C8C | Hover stavy |
| --teal-mid | #2CC4C4 | Accenty, ikony |
| --teal-light | #EFF9F9 | Sekce pozadí, badges |
| --text-dark | #1A2E35 | Hlavní text |
| --text-mid | #4A6572 | Popisky |
| --white | #FFFFFF | Pozadí |

### Sekce (shora dolů)
1. **Nav** – sticky, blur backdrop, hamburger menu na mobilu
2. **Hero** – full-height gradient, float animace karet
3. **Služby** – grid karet (AIRFLOW, Bělení, DH, Prevence)
4. **O mně** – teal sekce, highlight boxy
5. **Proč já** – 6 karet s ikonami
6. **CTA band** – horizontální lišta s telefonním tlačítkem
7. **Kontakt** – adresa + Google Maps embed
8. **Footer** – kompaktní, tmavý

## Soubory
- `index.html` – struktura a obsah
- `style.css` – design systém + full responsive
- `script.js` – hamburger, animace, nav highlight

## Responsivita
- 1024px: collapse hero visual, 2-col gridy
- 768px: hamburger menu, single column
- 428px: zmenšené padding a fonty
- 375px: logo subtitle skryt, menší nadpisy
- 320px: minimum font sizes, kompaktní layout
- Všechna tlačítka ≥ 44px height ✓
- Body font nikdy neklesá pod 16px ✓
- overflow-x: hidden na html + body ✓
