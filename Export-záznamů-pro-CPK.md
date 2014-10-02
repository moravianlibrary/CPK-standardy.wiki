* CPK bude získávat bibliografické záznamy obdobně jako nyní souborný katalog, tj prostřednictvím OAI-PMH (nutnost verze 2!!) nebo ftp. Jako součást bibliografických záznamů musí být dodána i informace o všech exemplářích. 
OAI-PMH je častá cesta, ale je nutné zajistit její trvalé fungování. 
* Při sklízení záznamů prostřednictvím OAI-PMH je nutné umožnit každé knihovně definovat, co má CPK sklízet, OAI-PMH data provider by měl být přiměřeně konfigurovatelný. Je nutné aby byla dobře vyřešena podpora pro smazané záznamy (nemusí být fyzicky smazané ale jen podle různých kritérií a z různých důvodů skryty před uživateli). Dále je nutno ošetřit aktualizace tak, aby se prostřednictvím OAI-PMH stahovaly jen relevantně aktualizované záznamy (např. není nutné posílat záznamy po nepodstatných hromadných nebo automatických úpravách). Aktualizace musí být posílány i při změně v exemplářích!
* Předpokládá se stahování aktualizací 1x denně, pravděpodobně v noci (za předpokladu že OAI data provider knihovního systému zůstává po celou noc v provozu). Možné častější aktualizace by vyžadovaly podporu rozlišení času na sekundy, ne jen na dny. 
* Prostřednictvím OAI-PMH se nepřenáší informace o tom, zda je daný svazek monentálně dostupný - pokud by toto mělo být změněno, je nutné přidat definici dalšího podpole do pole 996!; počítá se s tím, že dostupnost exempláře se zjišťuje prostřednictvím NCIP.


Návrh specifikace pro přenos údajů o exemplářích je rozšířením specifikace pro Virtuální depozitní knihovnu (VDK), která je sama rozšířením specifikace pro Registr digitalizace. Jde o přidání polí do bibliografického záznamu:


## Mapování - pole 990

### Formát záznamu (FMT) - 990

<table>
  <tr><th>kód</th><th>popis</th></tr>
  <tr><th>RP</th><th>Rukopis / starý tisk</th></tr>
  <tr><th>SE</th><th>Periodikum</th></tr>
  <tr><th>BK</th><th>Monografie</th></tr>
  <tr><th>GP</th><th>Grafika</th></tr>
  <tr><th>MP</th><th>Hudebnina</th></tr>
  <tr><th>IZ</th><th>Integrační zdroj</th></tr>
  <tr><th>RS</th><th>RS</th></tr>
</table>

#### Standard pro VDK a RD.cz

<table>
  <tr>
    <th>podpole</th>
    <th>popis</th>
  </tr>
  <tr>
    <td>$b</td>
    <td>čárový kód</td>
  </tr>
  <tr>
    <td>$c</td>
    <td>signatura</td>
  </tr>
  <tr>
    <td>$d</td>
    <td>popis (např. "Díl A-M" pokud je to vícesvazkový slovník)</td>
  </tr>
  <tr>
    <td>$v</td>
    <td>číslo ročníku nebo svazku</td>
  </tr>
  <tr>
    <td>$i</td>
    <td> číslo u periodika</td>
  </tr>
  <tr>
    <td>$y</td>
    <td>rok</td>
  </tr>
  <tr>
    <td>$l</td>
    <td>dílčí knihovna (vychází z údajů v Alephu, pro CPK není nutné)</td>
  </tr>
  <tr>
    <td>$r</td>
    <td>sbírka (vychází z údajů v Alephu, pro CPK není nutné)</td>
  </tr>
  <tr>
    <td>$s</td>
    <td>status jednotky</td>
  </tr>
  <tr>
    <td>$n</td>
    <td>počet výpůjček (vychází z údajů v Alephu, pro CPK není nutné, ale pomohlo by při stanovování relevance, nemusí být aktualizováno příliš často, stačí třeba 1x ročně)</td>
  </tr>
  <tr>
    <td>$p</td>
    <td>poznámka o xerokopii (pro CPK není nutné)</td>
  </tr>
</table>

### Standard pro CPK
Standard pro CPK je rozšířením standardu pro VDK a RD.cz.

<table>
  <tr>
    <th>podpole</th>
    <th>popis</th>
  </tr>
  <tr>
    <td>$a</td>
    <td>dostupnost (v hodinách - doba do které je kniha dostupná od objednání. 0 = volný výběr, okamžitě. Pokud má knihovna slovní formulaci, musela by se převádět do číselného tvaru. Údaj má naznačit, jak dlouho se na knihu musí čekat, jestli je dostupná hned, do hodiny nebo dvou, do druhého dne, do týdne - to jsou asi hlavní kategorie, jen převedené do počtu hodin kvůli jednotnosti. Samozřejmě je to orientační)</td>
  </tr>
  <tr>
    <td>$e</td>
    <td>sigla knihovny nebo pobočky kde je kniha uložena</td>
  </tr>
  <tr>
    <td>$f</td>
    <td>identifikátor oddělení nebo pobočky kde je kniha uložena v rámci jedné knihovny v případech, kdy daná část nemá vlastní siglu a má jinou otevírací dobu nebo adresu než celá knihovna.</td>
  </tr>
  <tr>
    <td>$g</td>
    <td>další určení oddělení nebo pobočky v případě, že dvě úrovně nestačí.</td>
  </tr>
  <tr>
    <td>$h</td>
    <td>druhá signatura (umístění ve volném výběru)</td>
  </tr>
</table>

Mapování statusů jednotky:

<table>
  <tr>
    <th>zkratka</th>
    <th>popis</th>
  </tr>
  <tr>
    <td>AR</td>
    <td>archivní exemplář</td>
  </tr>
  <tr>
    <td>P</td>
    <td>pouze prezenčně</td>
  </tr>
  <tr>
    <td>A</td>
    <td>absenčně</td>
  </tr>
  <tr>
    <td>Z</td>
    <td>ztráta</td>
  </tr>
  <tr>
    <td>V</td>
    <td>vyřazeno</td>
  </tr>
  <tr>
    <td>O</td>
    <td>odpis</td>
  </tr>
  <tr>
    <td>RZ</td>
    <td>rezervni exemplář</td>
  </tr>
  <tr>
    <td>ZP</td>
    <td>ve zpracování</td>
  </tr>
  <tr>
    <td>ZP</td>
    <td>nespecifikováno, jiný status</td>
  </tr>
</table>

Výše uvedené statusy jsou důležité hlavně pro VDK, pro CPK jsou klíčové P a A, ostatní se berou jako nedostupné, ale bylo by lepší je předávat, na straně CPK pak jdou odfiltrovat v případě potřeby. Doba za jakou je kniha dostupná se vyjádří počtem hodin v podpoli $a (dostupnost). 