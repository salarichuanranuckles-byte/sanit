# SANIT · versió web

Aquí hi ha només l'app **SANIT** ja compilada per al navegador, publicada amb GitHub Pages:

**https://salarichuanranuckles-byte.github.io/sanit/**

SANIT ajuda els adolescents a dormir millor i està pensada per a les escoles: l'alumne respon un minut al dia, aprèn amb lliçons curtes basades en ciència, i el tutor veu un resum anònim de la classe a partir de codis (o QR) que l'alumnat li entrega.

- Funciona al mòbil i a l'ordinador. Al mòbil es pot afegir a la pantalla d'inici com si fos una app.
- Totes les dades es queden al dispositiu: no hi ha servidor, ni comptes al núvol, ni IA.
- Aquest repositori no conté el codi font, només el resultat compilat. Es genera amb:
  `flutter build web --release --no-web-resources-cdn --base-href /sanit/`
