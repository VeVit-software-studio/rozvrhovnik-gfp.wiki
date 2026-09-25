# Číselníky

Obrazovka **📇 Číselníky** obsahuje základní údaje o škole. Nový záznam přidáte zadáním nového ID.

| Číselník | Co se nastavuje |
|---|---|
| **Třídy** | název, ročník, typ (8leté / 4leté), kmenová učebna, následník (kam třída postoupí), výchozí limity |
| **Místnosti** | kapacita, zda jde o kmenovou učebnu |
| **Učitelé** | jméno, maximum hodin za den, preferovaná učebna, **📅 volno** |
| **Předměty** | smí se učit v kmenové učebně, odborné učebny |

## Volno učitele

**📅** u učitele otevře klikací mřížku 5 dní × 12 hodin. Označené hodiny učitel neučí (částečný úvazek, jiná práce) a generátor mu do nich nic nedá.

## Kapacity místností

Kapacity jsou důležité – když je skupina větší než učebna, generátor ji tam nedá, nebo [[Report]] nahlásí přeplnění. Například učebny výtvarné a hudební výchovy mají 28 míst, malá jazyková pracovna 14.

## Následník třídy

Určuje, kam žáci postoupí v [[novém roce|Průvodce novým rokem]] (prima → sekunda …). Třída bez následníka je maturitní.
