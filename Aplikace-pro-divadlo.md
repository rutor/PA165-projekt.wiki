Dvě možnosti přístupu zákazníků: Zobrazení vstupenky bez nutnosti přihlášení do aplikace. Stačí vyplnit id vstupenky a zobrazí se informace k představení a k rezervaci vstupenky. Možnost vytvoření účtu (e-mail a heslo). Po přihlášení může vidět všechny své vstupenky. Také může rezervovat nové vstupenky apod.

Přístup zaměstnanců: Mohou vytvářet nové rezervace vstupenek (např. jako prodej na místě). Označit použití vstupenky. Zde by byla implementace tak, aby šlo jednoduše nahradit ruční vkládání kódu vstupenky nějakou čtečkou kódu. Mohou zakládat nová představení a přidávat jejich termíny. U zaměstnanců pro jednoduchost neřešíme rozdělení rolí. Všichni mohou všechno.

Základ tvoří webová aplikace, kde na hlavní stránce jsou vypsaná jednotlivá představení. Dále hlavní strana obsahuje menu s možností přihlášení. Kliknutím na představení se otevře nová stránka s detailem představení a možností koupě vstupenky. Pro koupi vstupenky je potřeba nejdříve vybrat představení a následně termín. Neregistrovaný zákazník musí vyplnit formulář s e-mailovou adresou. Po dokončení nákupu musí dojít k zaplacení vstupenky prostřednictvím rozhraní internetového bankovnictví ‘Váš nákup dokončíte kliknutím na následující odkaz pro přesměrování na internetové bankovnictví.’.

Každý zákazník si může zobrazit své vstupenky, a to buď vyhledáním pomocí unikátního kódu vstupenky nebo ve svém přehledu zakoupených vstupenek po přihlášení.

Zaměstnanci pracují s aplikací jen po přihlášení. Vidí všechny zakoupené vstupenky. Mají snadný přístup k aktuálním představením pro kontrolu vstupenek a možnost prodat další vstupenky na toto představení. Zaměstnanci mohou provádět všechny CRUD operace.

Aktuální uživatelské účty:
Users:

login: rober@dudas.cz, heslo: 123456789

login: lukas@tyrychtr.cz, heslo: lukastyrychtr

login: anna@trnkalova.cz, heslo: annatrnkalova

Admin:

login: tomas@rudolf.cz, heslo: Passw0rd


![class diagram](https://user-images.githubusercontent.com/11397298/47686272-90977a80-dbda-11e8-9f28-32949765393e.png)


![usecasediagram](https://user-images.githubusercontent.com/11397298/47684994-347e2780-dbd5-11e8-87cb-3ed62b34e0d9.png)
