# Schulte Table Test

Autor: Ondřej Roszkowski

## 1. Herní logika

Cílem hry je otestovat rychlost reflexů hráče, jeho pozornost a schopnost orientace mezi náhodně rozmístěnými čísly.

- Na začátku hry se na herní ploše o velikosti 3 × 3 náhodně rozmístí čísla od 1 do 9.
- Hráč postupně kliká na čísla v pořadí od 1 do 9 a snaží se dosáhnout co nejkratšího času.
- Po kliknutí na správné číslo se příslušné políčko zbarví zeleně. Při kliknutí na nesprávné číslo se zbarví červeně a hra končí.
- Časovač se spustí při zahájení hry a průběžně zobrazuje uplynulý čas.
- Po správném kliknutí na poslední číslo se časovač zastaví a hráči se zobrazí jeho výsledný čas.
- Tlačítko **Restartovat** vynuluje časovač a obnoví původní vzhled políček. Tlačítko **Nová hra** znovu náhodně rozmístí všech devět čísel a spustí časovač.
- Pokud hráč překoná svůj rekord, nový Personal Best se uloží pomocí localStorage.

### Pravidla

Klikni bezchybně na všechna čísla od 1 do 9 ve správném pořadí a v co nejkratším čase. Kliknutí na nesprávné číslo ukončí hru.

## 2. Uživatelské rozhraní

Uživatelské rozhraní je minimalistické a intuitivní. Herní plocha je tvořena devíti tlačítky s náhodně rozmístěnými čísly. Dále využívám digitální časovač (Stopwatch) vytvořený pomocí JavaScriptu, tlačítko pro restart hry a ukazatel nejlepšího dosaženého času.

- **Desktop:** Herní plocha je tvořena větší mřížkou 3 × 3 umístěnou v levé části. Napravo od ní je digitální časovač a pod ním podlouhlé tlačítko pro restart hry. Pod tlačítkem je ukazatel nejlepšího dosaženého času.

- **Mobil:** Herní plocha má rozložení 3 × 3, ale její velikost se přizpůsobuje šířce displeje. Časovač je umístěn nad herní plochou, tlačítko pro restart pod ní a ukazatel nejlepšího dosaženého času úplně dole.

### Wireframe – desktop

![Wireframe desktop](wireframe-desktop.jpg)

### Wireframe – mobil

![Wireframe mobil](wireframe-mobil.jpg)

## 3. Assets

Žádné – veškeré herní prvky jsou vytvořeny pomocí HTML, CSS, Bootstrapu a JavaScriptu.

## 4. Zdroje

- Návody, kód:

    > BOOTSTRAP. Button. In: *Bootstrap v6.0*. Online. Dostupné z: https://getbootstrap.com/docs/6.0/components/button/. [cit. 2026-12-10].

    > BOOTSTRAP. Grid system. In: *Bootstrap v6.0*. Online. Dostupné z: https://getbootstrap.com/docs/6.0/layout/grid/. [cit. 2026-12-16].

    > BOOTSTRAP. Display property, Margin and Position. In: *Bootstrap v6.0*. Online. Dostupné z:
    > https://getbootstrap.com/docs/6.0/utilities/display/
    > https://getbootstrap.com/docs/6.0/utilities/margin/
    > https://getbootstrap.com/docs/6.0/helpers/position/
    > [cit. 2026-12-16].

    > RUTVIJ07. Generating a Random Number for HTML. In: *Stack Overflow*. Online. Dostupné z: https://stackoverflow.com/a/47835033. [cit. 2026-12-10].

    > STACK OVERFLOW. Does Bootstrap 4 have a built-in horizontal divider? Online. Dostupné z: https://stackoverflow.com/questions/41411155/does-bootstrap-4-have-a-built-in-horizontal-divider. [cit. 2026-12-16].

    > W3SCHOOLS. How TO – Zoom on Hover. Online. Dostupné z: https://www.w3schools.com/howto/howto_css_zoom_hover.asp. [cit. 2026-12-16].

    > W3SCHOOLS. HTML DOM – createElement(), appendChild(), addEventListener() a textContent. Online. Dostupné z:
    > https://www.w3schools.com/jsref/met_document_createelement.asp
    > https://www.w3schools.com/jsref/met_node_appendchild.asp
    > https://www.w3schools.com/jsref/met_element_addeventlistener.asp
    > https://www.w3schools.com/jsref/prop_node_textcontent.asp
    > [cit. 2026-12-16].

    > MDN WEB DOCS. Date.now(), setInterval() a clearInterval(). Online. Dostupné z:
    > https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now
    > https://developer.mozilla.org/en-US/docs/Web/API/Window/setInterval
    > https://developer.mozilla.org/en-US/docs/Web/API/Window/clearInterval
    > [cit. 2026-12-16].

    > MDN WEB DOCS. Element: classList property a HTMLDialogElement: showModal() method. Online. Dostupné z:
    > https://developer.mozilla.org/en-US/docs/Web/API/Element/classList
    > https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/showModal
    > [cit. 2026-12-16].

    > W3SCHOOLS. Window localStorage Property. Online. Dostupné z: https://www.w3schools.com/jsref/prop_win_localstorage.asp. [cit. 2026-12-16].

- AI nástroje:

    ChatGPT – pomoc s implementací a úpravami částikódu - dynamické vytváření herních tlačítek z pole náhodně vygenerovaných čísel.

     Zadaný původní prompt:

    > I already have a function that generates nine different random numbers and stores them in an array. My idea is to use a loop that creates a new button for each number and places it inside my Bootstrap grid. Each button should display its number and call my existing function for checking the answer when clicked. I have to implement this part in JavaScript. Could you help me find a simple solution using beginner-level JavaScript and provide links to relevant community examples and Bootstrap documentation?