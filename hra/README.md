# Schulte Table Test

Autor: Ondřej Roszkowski

## 1. Herní logika

Cílem hry je otestovat rychlost reflexů hráče, jeho pozornost a schopnost orientace mezi náhodně rozmístěnými čísly.

- Na začátku hry se na herní ploše o velikosti 3 × 3 náhodně rozmístí čísla od 1 do 9.
- Hráč postupně kliká na čísla v pořadí od 1 do 9 a snaží se dosáhnout co nejkratšího času.
- Po kliknutí na správné číslo se příslušné políčko zbarví zeleně. Při kliknutí na nesprávné číslo hra končí neúspěchem.
- Časovač nad herní plochou se spustí při zahájení hry a průběžně zobrazuje uplynulý čas.
- Po správném kliknutí na poslední číslo se časovač zastaví a hráči se zobrazí jeho výsledný čas.
- Tlačítko **Nová hra** vynuluje časovač, obnoví původní vzhled políček a znovu náhodně rozmístí všech devět čísel. (Pokud se jednalo o rekordně krátký čas, uloží ho do pole "Personal best")

### Pravidla

Klikni bezchybně na všechna čísla od 1 do 9 ve správném pořadí a v co nejkratším čase. Kliknutí na nesprávné číslo ukončí hru.

## 2. Uživatelské rozhraní

Uživatelské rozhraní bude minimalistické a intuitivní. Pro rozložení jednotlivých prvků využiji Bootstrap Grid a Buttons. Herní plocha bude tvořena devíti tlačítky s náhodně rozmístěnými čísly. Dále využiji digitální časovač (Stopwatch) vytvořený pomocí JavaScriptu, tlačítko pro restart hry a ukazatel nejlepšího dosaženého času (Personal Best).

- **Desktop:** Herní plocha bude tvořena větší mřížkou 3 × 3 umístěnou v levé části. Napravo od ní bude výrazný digitální časovač a pod ním podlouhlé tlačítko pro restart hry. Pod oběma částmi bude ukazatel nejlepšího dosaženého času.

- **Mobil:** Herní plocha si zachová rozložení 3 × 3, ale její velikost se přizpůsobí šířce displeje. Časovač bude umístěn nad herní plochou, tlačítko pro restart pod ní a ukazatel nejlepšího dosaženého času úplně dole. Jednotlivé prvky tedy budou uspořádány vertikálně pod sebou.

### Wireframe – desktop

![Wireframe desktop](wireframe-desktop.jpg)

### Wireframe – mobil

Bude vložen ve škole - momentálně nemám přístup k obrázku uloženému na školním počítači.

<!-- ![Wireframe mobil](wireframe-mobil.jpg) -->

## 3. Assets
<!-- | Soubor | Co to je | Zdroj | -->
<!-- |---|---|---| -->
<!-- | | | | -->

Žádné - veškeré herní prvky budou vytvořeny pomocí HTML, CSS, Bootstrapu a JavaScriptu.

## 4. Zdroje

- Návody, kód:
    > BOOTSTRAP. Button. In: *Bootstrap v6.0*. Online. Dostupné z: https://getbootstrap.com/docs/6.0/components/button/. [cit. 2026-12-10].
    > BOOTSTRAP. Grid. In: *Bootstrap v6.0*. Online. Dostupné z: https://getbootstrap.com/docs/6.0/utilities/grid/. [cit. 2026-12-10].

- AI nástroje: ---
