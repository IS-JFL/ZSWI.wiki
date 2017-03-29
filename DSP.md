Nahrazeno Ulozistem souboru na OneDriveu Fandy
 (odkaz vedle)









Zápočtová úloha z předmětu KIV/ZSWI


DOKUMENT SPECIFIKACE POŽADAVKŮ





24. 05. 2017




Tým:  IS-JFL

Členové:
Jiří Bureš			jirbure@studentst.zcu.cz
Lucie Smržová		Smrzoval@students.zcu.cz	
František Šatra		satraf95@students.zcu.cz





8. Generátor čárových kódů v aplikaci DCIx s následným tiskem na Laserovou nebo Termotransferovou (Zebra) tiskárnu

DOKUMENT SPECIFIKACE POŽADAVKŮ
pro Aimtec a.s.


 

Verze 1.0







Historie dokumentu

Datum	Verze	Popis	Autor
27. 3. 2017
	1.0
	Původní
	Jiří Bureš

 
Obsah
1.	Úvod	1
1.1	Předmět specifikace	1
1.2	Typografické konvence,	1
1.3	Cílové publikum, návod ke čtení	1
1.4	Rozsah projektu	1
1.5	Odkazy	1
2.	Obecný popis	1
2.1	Kontext systému	1
2.2	Funkce produktu	2
2.3	Třídy uživatelů	2
2.4	Provozní prostředí	2
2.5	Omezení návrhu a implementace	2
2.6	Uživatelská dokumentace	2
2.7	Předpoklady a závislosti	2
3.	Funkce systému	2
3.1	Funkce systému 1	2
3.2	Funkce systému 2 (atd.)	3
4.	Požadavky na vnější rozhraní	3
4.1	Uživatelská rozhraní	3
4.2	Hardwarová rozhraní	3
4.3	Softwarová rozhraní	3
4.4	Komunikační rozhraní	3
5.	Další parametrické (mimofunkční) požadavky	4
5.1	Výkonnostní požadavky	4
5.2	Bezpečnostní požadavky	4
5.3	Kvalitativní parametry	4
6.	Ostatní požadavky	4


 
1.	Úvod
1.1	Předmět specifikace
Tato specifikace se zabývá softwarem DCIx vyvíjený firmou Aimtec a. s., konkrétně modulu generujícího etiketu s barcody na základě vstupů uživatele a následně výstup poslat na fyzickou tiskárnu  nebo do souboru jako .pdf soubor.
1.2	Typografické konvence,
 
1.3	Cílové publikum, návod ke čtení
Specifikace je určena zadavateli i vykonavateli vývoje SW.
1.4	Rozsah projektu
Modul pro tisk čárových kódů je vyvíjen pro logisticky-výrobní systém DCIx. Aimtec jej konstruuje jako modulární řešení, které lze rozšiřovat a individuálně přizpůsobit pro jednotlivé zaměstnance zákazníka, kteří jej budou využívat například k rozlišení upořádání fyzického rozložení na skladech, pro efektivní plánování další výroby nebo rozšíření spektra produktů.

1.5	Odkazy
Seznam typů čárových kódů je nachází v .java souboru BarcodeType.java, který je přístupný pouze zaměstnancům firmy Aimtec a.s. a týmu IS-JFL přes zabezpečený vzdálený přístup.
Seznam ostatních modulů je v .xml souboru transaction_modules.xml tamtéž. 
Obecný popis
1.6	Kontext systému
Modul pro tisk čárových kódů je jedním z mnoha transakčních modulů z produktu DCIx. Jejich umístění a seznam je k dispozici povolaným osobám přes vzdálený přístup.
1.7	Funkce produktu
Hlavní funkcí modulu je tisk čárových kódů transakce s volitelnými vstupy: 
-	Zadanou hodnotou
-	Z select boxu vybraným typem kódu
-	Velikostí tištěné etikety
1.8	Třídy uživatelů
S modulem a programem obecně budou pracovat zejména skladníci, dispečeři výroby nebo manažeři provozů.
1.9	Provozní prostředí
Uživatelská aplikace je bude běžet na mnoha druzích HW; PC, MAC, ručních skenerech…
Provozní prostředí se bude u každého zákazníka výrazně liši. 
1.10	Omezení návrhu a implementace
Testování funkčnosti je možné pouze v IE a Google Chrome, jiné prohlížeče nejsou na počítačích se vzdáleným přístupem k dispozici. Vývoj možný pouze v prostředí Eclipse Java EE nainstalovaném tamtéž.
1.11	Uživatelská dokumentace 
Zákazník dostává na míru uživatelskou dokumentaci k celému programu.
1.12	Předpoklady a závislosti
Požadavky v dokumentu může ovlivnit rozšíření seznamu čárových kódů, vydání nové verze Jaspersoft Studia společností TIBCO, jenž s DCIx spolupracuje
Rovněž mohou nastat změny v pracovním prostředí Windows Server 2016, docházek k výpadkům, nedostatečným právům nebo odpojením serveru .
2.	Funkce systému
2.1	Generování čárových kódů
Modul za základě uživatelského vstupu (hodnota, typ barcodu, velikost etikety-čárového kódu).
3.1.1	Popis a priorita
	Nejvyšší priorita
3.1.2	Události a odpovědi
	Uživatel si v transakci přidá modul, zadá hodnotu, vybere typ čárového kódu se selectboxu a odpovídající rozměry. Následně vybere tisk do souboru .pdf nebo na odpovídající tiskárnu za pomoci odpovídajícího modulu.
3.1.3	Funkční požadavky
POŽADAVEK-1:funkčnost	
POŽADAVEK-2: snadná rozšiřitelnost o nové typy čárových kódů	
3.	Požadavky na vnější rozhraní
3.1	Uživatelská rozhraní
Modul používá uživatelské rozhraní DCIx spuštěné v prohlížeči.
3.2	Hardwarová rozhraní
Je individuální pro každého zákazníka.
3.3	Softwarová rozhraní
Modul spolupracuje s dalšími moduly v aplikaci, pro generování používá Jaspersoft Studio a knihovny, které umožňují jejich spolupráci.
3.4	Komunikační rozhraní
Systém používá webový browser.
4.	Další parametrické (mimofunkční) požadavky
4.1	Výkonnostní požadavky
Modul nebude nadměrně zpomalovat činnost celého programu.
4.2	Bezpečnostní požadavky
Modul může použít jen autorizovaný uživatel přihlášený svými údaji do systému.
4.3	Kvalitativní parametry
-	Transakční modul musí dodržovat konvence společnosti
-	Musí být uživatelsky podobný podobným transakčním modulům obsaženým v programu.
5.	Ostatní požadavky
Dodatek A: Slovníček
Barcode – čárový kód

Dodatek B: Analytické modely

Dodatek C: Seznam úkolů

