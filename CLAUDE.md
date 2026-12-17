# M0485 Programació — materials del curs

Web de materials del mòdul **M0485 Programació** (1r de DAW, Institut La Mercè). L'alumnat aprèn Java (JDK 21, NetBeans, Maven) des dels fonaments fins a la persistència de dades.

- Web publicada: https://josep-merce.github.io/M0485/public_html/index.html
- L'`index.html` de l'arrel només redirigeix a `public_html/index.html`.
- Tot el contingut i els missatges de commit són **en català**.

## Estructura

- `public_html/index.html`: portada amb una targeta per a cada AEA.
- `public_html/aeaN.html`: pàgina hub de cada AEA, amb targetes de les activitats.
- `public_html/aeaN/`: activitats de l'AEA. Noms del tipus `A3_5_assercions_depuracio.html` (activitat i subapartat).
- L'AEA4 no té carpeta pròpia: les seves activitats són a `public_html/entrada-sortida/` i `public_html/gui/`.
- `public_html/aea1/docs/`: PDFs (instal·lació de l'entorn, enunciats i solucionaris de proves).
- `public_html/aea1/proves.html`: exemples de proves (versions A, B i C), amb una parella de targetes enunciat/solució per prova.
- `nbproject/`: projecte HTML5 de NetBeans (no s'ha de tocar).

| AEA | Tema | RA |
|---|---|---|
| AEA1 | Programació estructurada | RA1 · RA3 |
| AEA2 | Programació orientada a objectes | RA2 · RA4 · RA7 |
| AEA3 | Tipus avançats de dades | RA6 |
| AEA4 | Entrada/Sortida i GUI | RA5 |
| AEA5 | BD relacionals (JDBC) | RA9 |
| AEA6 | Persistència d'objectes (ObjectDB, JPQL) | RA8 |

## Convencions de les pàgines

- Cada pàgina és **autocontinguda**: HTML amb el CSS i el JS dins del mateix fitxer. No hi ha fulls d'estil ni scripts compartits ni cap pas de build.
- Mateix aspecte a tot el web: capçalera `hero` fosca amb línia vermella, `breadcrumb`, targetes (`card`), peu fosc. Tipografies Playfair Display (títols) i Inter (text) de Google Fonts.
- Quan es crea una pàgina nova, cal copiar l'estructura d'una pàgina germana i afegir-ne la targeta a la pàgina hub corresponent.
- El codi Java es ressalta a mà amb `<span>`: `kw` (paraules clau), `cls` (classes), `fn` (mètodes), `str`, `num`, `cmt`.
- Altres blocs habituals: `console` (sortida per pantalla), `exemple`, `box`, i desplegables `<details class="mes"><summary>Per saber-ne més: …`.
- Targeta desactivada (per exemple, una solució encara no publicada): `<div class="card solucio disabled" aria-disabled="true">` amb el text «No disponible». El PDF es pot deixar igualment a `docs/`.
- Cal que funcioni en mòbil: hi ha un `@media (max-width: 640px)` a cada pàgina.

## Proves i exercicis de Java

Les proves i els exercicis han de fer servir **només el que s'ha vist a classe**:

- Classes i mètodes permesos a l'AEA1: `Scanner` (`nextInt`, `nextDouble`, `next`, `nextLine`, `close`), `Integer.parseInt`, `Double.parseDouble`, `equals`, `equalsIgnoreCase`, `Math.round`, `Integer.MIN_VALUE`, `getMessage`. No s'han de fer servir `Math.ceil`, `trim`, `toUpperCase`, `switch` sobre `String`, etc.
- **No** es poden fer servir `break` ni `continue`. Els `switch` s'escriuen amb fletxa (`->`).
- Un sol `try` per programa: cap `try` dins d'un altre `try`.
- Excepcions: `NumberFormatException` i `IllegalArgumentException` llançada amb `throw` (els `catch` en aquest ordre).
- Bones pràctiques que es valoren: constants `final` (cap número màgic), Javadoc de la classe (`@author`, `@version`), comentaris a cada bloc, `sc.close()`.
- Les solucions van al paquet `cat.merce.prova`, amb tot el codi dins de `main` (a l'AEA1 encara no hi ha mètodes propis).
- Perfil de l'alumnat: les proves de 1 h 50 min han de ser curtes. Les últimes proves de l'AEA1 són d'un únic exercici de 10 punts.
- Les proves es preparen en Word amb la plantilla de l'institut (capçalera amb el logo de La Mercè). Al web es publiquen com a PDF.

## Flux de treball

- La web es publica amb GitHub Pages des de la branca `main`.
- Els canvis es fan en una branca `claude/...`, es puja la branca, s'obre una pull request cap a `main` i se'n fa el merge quan l'usuari ho demana.
- Abans de pujar una pàgina, cal comprovar-ne l'aspecte amb una captura (Playwright).
