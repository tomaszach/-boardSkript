###

kod by měl být naprosto modulární ale zatím nevím jak to funguje v powershellu! Chci aby to nebyla žádná špageta a když se za půl roku rozhodnu něco dodělat nebo něco smazat, tak to půjde. 

dokumentace 

Všude bude nějaký error handler! appka bude vytvářet log a bude explicidně říkat co se stal (nebo respektive aspon možnost si domyslet co se stalo)


1. myšlenka je mít veškeré aplikace v yamlu apps [ ]
    
    je potřeba, aby to byl schopný zeditovat kdokoliv kdo vidí yaml poprvé v životě

    popřípadě by bylo pravděpodobně nejlepší udělat nějaký modul, který přes winget najde aktuální idčko appky, ale to asi v budoucnu nebo ho vždycky když něco failne růčo updatenout

2. První co musím zajistit je, aby kód zjistil zdali appka není nainstalovaná [ ]
    
    čili musím zajistit, aby si powershell načetl při každý iteraci idčko a název aplikace do variebls...       

    pravděpodobně udělám k idčku něco jako název app které se pak porovná s hodnotama v registrech... chci jít na to přes registry protože to je nejspolehlivější ověření

    Pak nějaký if statement buď další itinerace smyčky a nebo winget install.



3. 
    

    