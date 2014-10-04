Projekt Standardy pro Centrální portál knihoven vznikl jako místo pro vývoj a koordinaci specifikací, které by měly být pro české knihovny společné. Tyto standardy by měly usnadnit integraci knihovních systémů do portálů a aplikací třetích stran, ať už jde o portály, mobilní aplikace nebo jiné systémy. 

Pro agregaci metadatových záznamů je preferován protokol OAI-PMH, formát MARC21,  variantně pak předávání exportů celé databáze. Součástí předávaných bibliografických záznamů musí být i informace o všech příslušných exemplářích (tuto informaci musí do záznamu přidávat knihovní systém při exportu). [Podrobnější specifikace je umístěna na samostatné stránce.](https://github.com/moravianlibrary/CPK-standardy/wiki/Export-z%C3%A1znam%C5%AF-pro-CPK,-OAI-PMH)

Pro zprostředkování služeb knihovního systému je potřeba zprovoznit některé funkce v souladu s NCIP v.2.02, v případě systému Aleph je možné využít jeho restful API. [Přehled potřebných funkcí NCIP je uveden na samostatné stránce.](https://github.com/moravianlibrary/CPK-standardy/wiki/ANSI-NISO-Z39.83-(NCIP-v.-2.02)---minim%C3%A1ln%C3%AD-po%C5%BEadavky-pro-CPK).

Knihovna by měla být zapojena do eduID, knihovní systém by proto měl podporovat Shibboleth.

Knihovna poskytující online služby využitelné na dálku by měla umožňovat vzdálenou registraci prostřednictvím validovaného účtu MojeID a online platby registračního poplatku. Dále by knihovna měla umožňovat prodloužení registrace na dálku (opět s využitím online úhrady registračního poplatku) a online úhradu závazků čtenáře (zpozdné apod.)