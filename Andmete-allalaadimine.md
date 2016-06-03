##Andmete lingid 

Riigiteenuste andmeid on võimalik masinloetaval kujul alla laadida. Andmed masinloetaval kujul on siin: https://www.riigiteenused.ee/api/et/all (inglise keelde tõlgitud teenuste kirjelduste andmed on siin: https://www.riigiteenused.ee/api/en/all).

- Kui tahad alla laadida ainult ühe ministeeriumi haldusala teenuste andmeid, on link selline: https://www.riigiteenused.ee/api/et/all/haldusala, näiteks MKMi teenuste kirjeldused on siin: https://www.riigiteenused.ee/api/et/all/Majandus-%20ja%20Kommunikatsiooniministeeriumi%20haldusala. Oluline on kasutada nime, mis on iga teenuse kirjelduse JSONis andmeväljal "ministeerium".

- Kui tahad alla laadida ainult ühe asutuse andmeid, on link selline: https://www.riigiteenused.ee/api/et/all/allasutus, näiteks Tarbijakaitseameti teenused on siin: https://www.riigiteenused.ee/api/et/all/tarbijakaitseamet, RIA teenused on siin: https://www.riigiteenused.ee/api/et/all/Riigi%20Infos%C3%BCsteemi%20Amet%20(RIA). Oluline on kasutada nime, mis on iga teenuse kirjelduse JSONis andmeväljal "allasutus". Inglise keeles kirjeldatud teenuse näide RIA puhul on siin: https://www.riigiteenused.ee/api/en/all/Information%20System%20Authority

##Excelina alla laadimine

Kataloogi andmete masinloetaval kujul andmete excelis allalaadimiseks on tee nii: 
- kopeeri API link (https://www.riigiteenused.ee/api/et/all või ainult asutuse/ministeeriumi teenuste kirjelduste link) ning kleebi link siia: http://www.convertcsv.com/json-to-csv.htm ("Option 2 - Enter an URL")
- vajuta nuppu "Load URL"
- oota kuni kasti "Option 3 - paste into Text Box below" tekib tekst, see tähendab, et andmed on sisse loetud 
- et andmed alla laadida, keri alla ("Step 3: Generate output") ja vajuta nupule "JSON To Excel" ning nüüd saad exceli faili alla laadida.

##Ri abil andmete alla laadimine
Kui sa oskad kasutada Ri, võid andmete allalaadimiseks kasutada Ri paketti: https://github.com/RRisto/riigiteenused