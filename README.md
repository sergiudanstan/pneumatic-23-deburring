# 23 Deburring: debavurarea pieselor turnate

> Model CAD 3D la mărime reală, după un exemplu din cartea Festo *99 examples of pneumatic applications*. Desenele din carte nu sunt incluse; geometria și dimensiunile sunt refăcute de la zero, iar componentele cumpărate sunt simplificate, nu modele Festo oficiale.
>
> Este un concept. Nu a fost construit sau certificat. O persoană calificată trebuie să verifice proiectul înainte de orice utilizare.

![Cadru din simulare](images/overview.png)

Brațul pivotant ia piesa turnată de la capătul benzii și o pune pe placa cu decupaj. Presa o împinge prin decupaj, bavura rămâne sus, iar piesa curată alunecă pe jgheab în ladă.

**[Film MP4](https://github.com/sergiudanstan/pneumatic-23-deburring/releases/download/film-1/23-deburring.mp4)**, înregistrat din simularea interactivă.

![Vederi](images/views.png)

## Date principale

| Mărime | Valoare |
|---|---|
| Cursa presei | 150 mm |
| Ridicarea brațului | 70 mm |
| Pivotarea | 90° |
| Masa modelului | aprox. 1285 kg, 27 de corpuri |

Cartea nu dă dimensiuni. Toate cotele de aici sunt alese.

## Ce s-a verificat

- Poziția de pornire: fără suprapuneri între piese (verificare exactă a nucleului CAD).
- Poziții intermediare cu brațul ridicat și presa coborâtă, fără suprapuneri între piesele mașinii (verificare rapidă).
- Ciclul a rulat complet în simularea fizică.

Prinderea în clește este ilustrată, iar desprinderea bavurii nu este simulată. Forța de debavurare nu a fost calculată.

Nu s-au verificat rezistența, sudurile, șuruburile, ancorarea, vibrațiile, debitul de aer și toate combinațiile de mișcări.

## Pericole nerezolvate în model

- **Zona presei este deschisă.** Poate strivi sau tăia. Este nevoie de îngrădire interblocată ori barieră optică și de oprirea sigură a presei.
- **Interblocare obligatorie:** brațul se rotește numai ridicat, iar presa coboară numai cu brațul plecat. Altfel piesele se lovesc.
- **Muchii tăioase** la bavuri și posibile piese fierbinți.

## Fișiere

- `deburring.step`: ansamblul complet, în mm
- `model/`: sursa parametrică Partdown (`main.asm.txt` este ansamblul)
