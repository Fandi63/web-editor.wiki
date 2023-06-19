# PeroutkaScript - Dokumentace

## Úvod

PeroutkaScript je jednoduchý a snadno srozumitelný programovací jazyk, který byl navržen pro zjednodušení a usnadnění psaní kódu. Jeho syntaxe je přehledná a intuitivní, což umožňuje rychlý vývoj a snadnou údržbu programů.


## Varování

Jazyk je stále ve vývoji a tedy je třeba tuto dokumentaci nepovažovat za návod!

## Funkce jazyka

PeroutkaScript nabízí několik základních funkcí, které umožňují manipulaci s daty, řízení toku programu a výstup výsledků. Mezi klíčové vlastnosti patří:

1. Datové typy: PeroutkaScript podporuje několik základních datových typů, včetně celých čísel, řetězců a logických hodnot. Tím umožňuje práci s různými druhy dat a jejich manipulaci.

2. Proměnné: Jazyk umožňuje definování proměnných, do kterých lze ukládat a přistupovat k hodnotám. Proměnné mohou být různých datových typů a mohou být přiřazeny pomocí přiřazovacího operátoru.

3. Instrukce: PeroutkaScript obsahuje širokou škálu instrukcí pro řízení toku programu. Patří sem podmínky, smyčky, skoky a další. Tyto instrukce umožňují programátorovi ovládat, jak program vykonává jednotlivé části kódu.

4. Funkce a knihovny: Jazyk podporuje definici funkcí, které umožňují programátorovi strukturovat a znovu používat kód. Navíc, PeroutkaScript poskytuje možnost použití knihoven, které rozšiřují funkcionalitu jazyka a nabízejí předem definované funkce a procedury.

5. Výstup: Pro zobrazování výsledků a komunikaci s uživatelem jazyk poskytuje instrukce pro výpis na konzoli nebo do souboru. Tím umožňuje zobrazení výsledků v průběhu provádění programu.


Poznámka: Většina překladačů a IDE nebyla dosud vydána a existují pouze pro testovací účely! Jako webové IDE můžete využít např. tento
editor na adrese [https://fandi63.github.io/web-editor/](https://fandi63.github.io/web-editor/)

## Příklad kódu

```peroutka
# Příklad programu v PeroutkaScriptu

var name = "Peroutka";
var age = 25;

func greet(name) {
  print("Ahoj, " + name + "!");
}

greet(name);

if (age >= 18) {
  print("Jsi dospělý.");
} else {
  print("Jsi ještě dítě.");
}

