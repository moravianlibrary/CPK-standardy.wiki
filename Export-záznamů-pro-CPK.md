* CPK bude získávat bibliografické záznamy obdobně jako nyní souborný katalog, tj prostřednictvím OAI-PMH (nutnost verze 2!!) nebo ftp. Jako součást bibliografických záznamů musí být dodána i informace o všech exemplářích. 
OAI-PMH je častá cesta, ale je nutné zajistit její trvalé fungování. 
* Při sklízení záznamů prostřednictvím OAI-PMH je nutné umožnit každé knihovně definovat, co má CPK sklízet, OAI-PMH data provider by měl být přiměřeně konfigurovatelný. Je nutné aby byla dobře vyřešena podpora pro smazané záznamy (nemusí být fyzicky smazané ale jen podle různých kritérií a z různých důvodů skryty před uživateli). Dále je nutno ošetřit aktualizace tak, aby se prostřednictvím OAI-PMH stahovaly jen relevantně aktualizované záznamy (např. není nutné posílat záznamy po nepodstatných hromadných nebo automatických úpravách). Aktualizace musí být posílány i při změně v exemplářích!
* Předpokládá se stahování aktualizací 1x denně, pravděpodobně v noci (za předpokladu že OAI data provider knihovního systému zůstává po celou noc v provozu). Možné častější aktualizace by vyžadovaly podporu rozlišení času na sekundy, ne jen na dny. 
* Prostřednictvím OAI-PMH se nepřenáší informace o tom, zda je daný svazek monentálně dostupný! Počítá se s tím, že dostupnost exempláře se zjišťuje prostřednictvím NCIP.


Návrh specifikace pro přenos údajů o exemplářích je rozšířením specifikace pro Virtuální depozitní knihovnu (VDK), která je sama rozšířením specifikace pro Registr digitalizace. Jde o přidání pole 996 do bibliografického záznamu (pro každý svazek se přidává jedno pole 996):

## Exempláře -> pole 996
### Standard pro VDK a RD.cz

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

### Doplnění pro CPK
Jde o další podpole v poli 996.

<table>
  <tr>
    <th>podpole</th>
    <th>popis</th>
  </tr>
  <tr>
    <td>$a</td>
    <td>dostupnost (v hodinách - doba do které je kniha dostupná od objednání. 0 = volný výběr, okamžitě. Pokud má knihovna slovní formulaci, musela by se převádět do číselného tvaru. Údaj má naznačit, jak dlouho se na knihu musí čekat, jestli je dostupná hned, do hodiny nebo dvou, do druhého dne, do týdne apod. Převedené do násobků hodin kvůli jednotnosti.)</td>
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
    <td>druhá signatura, tj. umístění na regále na studovně (např. dle MDT apod. - může být shodná pro více titulů, obvykle bývá nalepena na hřbetě knihy.)</td>
  </tr>
  <tr>
    <td>$q</td>
    <td>pokud obsahuje nulu, tak tento exemplář v portálu nezobrazovat</td>
  </tr>
</table>

Mapování statusů jednotky ($s):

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