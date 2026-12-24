# Politica de confidențialitate — PRAM – Raport priză de pământ

Ultima actualizare: 24 decembrie 2026

Aplicația **PRAM – Raport priză de pământ** (`ro.cristiancasapu.pram`) face raportul de încercare a prizei de pământ pe telefonul electricianului. Dezvoltator: Cristian Casapu. Aplicația nu are cont și nu are server propriu.

## Datele clienților rămân pe telefon

Numele, adresele, datele de pe actul de identitate, valorile măsurate și rapoartele PDF stau doar pe telefon, într-o bază de date criptată. Aplicația nu le trimite nicăieri: nici dezvoltatorului, nici rețelelor de reclame, nici altor firme.

- **Actul de identitate** se citește cu camera, pe telefon. Poza nu se salvează. CNP-ul citit nu se păstrează.
- **Rapoartele PDF** ajung în altă parte doar când le trimiți tu, prin meniul de partajare al telefonului.
- **Copia Setărilor** (datele firmei, inginerii, semnăturile, ștampila) e un fișier pe care îl salvezi și îl muți tu. Istoricul rapoartelor nu intră în copie.
- **Copia de siguranță Android** e oprită pentru aplicație: datele nu ajung în contul Google.

## Ce pleacă de pe telefon și de ce

| Către | Ce se trimite | Când |
|---|---|---|
| ANM (meteoromania.ro) | O cerere pentru starea vremii, fără date despre tine sau client | La pasul „Obiectiv și vreme”, când se citește vremea |
| Open-Meteo (open-meteo.com) | Coordonatele locului măsurării | La pasul „Obiectiv și vreme”, când se citește vremea, pentru umiditatea și temperatura solului |
| OpenStreetMap Nominatim | Coordonatele locului măsurării | Când ceri adresa din GPS |
| ANAF (webservicesp.anaf.ro) | Codul fiscal (CUI) al firmei beneficiare | Când cauți o firmă după CUI |
| Google Play | Cumpărarea și verificarea abonamentului | Când cumperi sau restaurezi abonamentul |
| Google AdMob | Datele obișnuite pentru reclame: ID-ul de publicitate, informații despre dispozitiv, adresa IP, afișările și atingerile reclamelor | Doar în varianta gratuită, după acordul tău acolo unde legea îl cere |

Locația se citește doar cu aplicația deschisă:

- automat, când deschizi pasul „Obiectiv și vreme” al unui raport care nu are încă vremea completată, pentru vreme și starea solului; la fel când apeși „Reia” sau alegi altă dată;
- când ceri adresa din GPS.

Poți refuza permisiunea pentru locație și poți completa manual adresa și condițiile. Aplicația nu folosește locația în fundal.

## Reclamele

Varianta gratuită arată reclame Google AdMob. În Spațiul Economic European, Regatul Unit și Elveția, aplicația îți cere acordul prin formularul Google înainte de orice reclamă. Acordul se schimbă oricând din **Setări › Confidențialitate și reclame**. Cu abonament, aplicația nu mai cere și nu mai arată reclame; dacă abonamentul e activ la pornire, SDK-ul de reclame nici nu pornește. Politica Google pentru reclame: https://policies.google.com/technologies/ads

Reclamele nu primesc niciun nume, adresă, CNP, valoare măsurată sau raport.

## Ce nu face aplicația

- Nu are SDK de analiză sau de raportare a erorilor.
- Nu vinde date și nu le folosește pentru profilare.
- Nu se adresează copiilor sub 18 ani.

## Ștergerea datelor

Toate datele sunt pe telefon. Se șterg odată cu aplicația sau din **Setări › Aplicații › PRAM › Stocare › Șterge datele**. Abonamentul se anulează din Google Play › Abonamente.

## Contact

Întrebări despre confidențialitate: adresa de contact a dezvoltatorului din fișa aplicației în Google Play.

Dacă politica se schimbă, versiunea nouă apare aici, cu data actualizării.
