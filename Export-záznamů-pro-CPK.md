## Mapování polí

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
