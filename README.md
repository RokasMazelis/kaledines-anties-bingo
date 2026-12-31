# Kalėdinės anties bingo

Lietuviškos muzikos bingo vakarėliui: 90 dainų, 20 žaidėjų, 3 raundai.
Kompiuteris groja dainų ištraukas, o žaidėjai žymi jas atspausdintose kortelėse.

## Kaip atsisiųsti

Paspausk žalią mygtuką **Code → Download ZIP** ir išskleisk failą.

## Kaip paleisti

Reikia interneto (dainos groja iš YouTube) ir [Python](https://www.python.org/downloads/).
Tiesiog atidarius `index.html` dainos negros, todėl:

1. Atidaryk terminalą išskleistame aplanke.
2. Paleisk `python3 -m http.server 8000` (Windows: `py -m http.server 8000`).
3. Naršyklėje atidaryk <http://localhost:8000>.

Prieš vakarėlį skiltyje „Nustatymai“ paspausk „Patikrinti visus 90 vaizdo įrašus“: pamatysi, ar visos
dainos veikia. Žaidimo metu laikyk šį naršyklės langą priekyje.

## Kortelės

Atspausdink PDF iš aplanko `print/`: A4, vienpusis, 100 % dydis. Perkirpk kiekvieną
lapą per vidurį. Viena juostelė – vienas žaidėjas, po kortelę kiekvienam raundui.

## Kaip žaisti

1. Paspausk „Pradėti“. Groja 30 sekundžių ištrauka, tada kita daina.
2. Atpažinai dainą? Pažymėk ją savo kortelėje.
3. Surinkai raundo figūrą? Šauk BINGO!
4. Vedėjas spaudžia BINGO!, pasirenka žaidėjo numerį, ir žaidimas patikrina kortelę.

Raundai: linija, keturi kampai, didysis X. Figūras galima pakeisti nustatymuose.

Klavišai: tarpas – groti / pauzė, N – kita daina, M – į vidurį, R – kartoti,
T – rodyti pavadinimą, B – tikrinti bingo.
