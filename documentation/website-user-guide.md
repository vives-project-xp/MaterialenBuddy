# MaterialenBuddy User Guide

**Selecteer taal / Select language**

- [Nederlands](#materialenbuddy-gebruiken)
- [English](#using-materialenbuddy)

## MaterialenBuddy gebruiken

Deze handleiding laat met screenshots zien hoe je de MaterialenBuddy-website gebruikt. Je begint met inloggen. Daarna kies je het deel dat bij jouw rol past.

- **Gewone gebruikers** kunnen de voorraad bekijken, een levering aanvragen en de robotstatus en voorraadmeldingen zien.
- **Admins** kunnen dat ook. Daarnaast kunnen ze de voorraad aanvullen en producten toevoegen, uitfaseren of opnieuw beschikbaar maken.

## Inloggen

![Authentik-inlogscherm met het veld voor e-mail of gebruikersnaam](images/website%20images/Authentik-inlogscherm%20.png)

1. Ga naar de [MaterialenBuddy-website](http://10.20.233.15:8000/).
2. Klik op **Inloggen**. De website stuurt je door naar het Authentik-inlogscherm op `http://10.20.233.15:9000/`.
3. Vul je e-mailadres of gebruikersnaam in en klik op **Inloggen**. Voer daarna het wachtwoord van je bestaande account in. Na het aanmelden keer je terug naar MaterialenBuddy.

## Gewone gebruiker

### Voorraad bekijken

![Gebruikersscherm met de beschikbare medicijnen en hun aantallen](images/website%20images/huidige%20voorraad%20als%20gebruiker.png)

Onder **Huidige voorraad** zie je per medicijn hoeveel stuks er beschikbaar zijn. Controleer hier de aantallen voordat je een levering aanvraagt.

### Een levering aanvragen

![Leveringsformulier zoals een gewone gebruiker het ziet](images/website%20images/medicijn%20aanvragen%20gebruiker.png)

1. Kies bij **Bestemming** het lokaal waar de levering naartoe moet, bijvoorbeeld **B301**.
2. Vul bij **Medicijn** de naam in en geef bij **Aantal** op hoeveel stuks je nodig hebt.
3. Klik op **Voeg medicijn toe**. Herhaal dit voor elk medicijn dat je wilt aanvragen.
4. Controleer de lijst onder **Medicijnen voor deze levering**. Met **Verwijder** haal je een regel uit de lijst voordat je de aanvraag indient.
5. Klik op **Levering aanvragen** om je aanvraag in te dienen.

### Robotstatus en voorraadmeldingen bekijken

Onder het leveringsformulier zie je de **Robotstatus** en de **Voorraadmelding**. **Geen actieve levering** betekent dat er op dat moment geen levering actief is.

## Admin (medewerker met beheerrechten)

### Voorraad bekijken en producten uitfaseren

![Voorraadoverzicht van de admin met de knop Uitfaseren bij elk product](images/website%20images/huidige%20voorraad.png)

Als admin zie je onder **Huidige voorraad** dezelfde aantallen en bij elk product de knop **Uitfaseren**. Gebruik die knop om een product uit de actieve lijst te halen. Bij **Uitgefaseerde producten** kun je het later opnieuw beschikbaar maken.

### Voorraad aanvullen

![Formulier om een medicijn te selecteren en de voorraad aan te vullen](images/website%20images/voorraad%20aanvullen.png)

1. Kies bij **Voorraad aanvullen** het medicijn dat je wilt aanvullen.
2. Vul bij **Aantal** in hoeveel stuks je toevoegt.
3. Klik op **Voorraad aanvullen** en controleer het nieuwe totaal onder **Huidige voorraad**.

### Producten toevoegen of terugzetten

![Formulier voor een nieuw product en de lijst met uitgefaseerde producten](images/website%20images/product%20toevoegen.png)

Ga naar **Nieuw product toevoegen**. Vul de **Productnaam**, de **Minimum voorraad** en de beginvoorraad bij **Voorraad** in. Klik daarna op **Product toevoegen**.

Wil je een uitgefaseerd product opnieuw beschikbaar maken, klik dan onder **Uitgefaseerde producten** naast dat product op **Terug toevoegen**.

### Een levering aanvragen

![Leveringsformulier van de admin met een bestemming en één medicijn op de lijst](images/website%20images/medicijn%20aanvragen.png)

Als admin kun je ook een levering aanvragen. Het formulier staat onder de beheerfuncties. Kies de bestemming, voeg de medicijnen toe en klik op **Levering aanvragen**. De [stappen voor gebruikers](#een-levering-aanvragen) gelden ook hier.

### Robotstatus en voorraadmeldingen bekijken

![Robotstatus en voorraadmelding onder het leveringsformulier](images/website%20images/robot%20status.png)

Onder het formulier zie je de **Robotstatus** en de **Voorraadmelding**.

## Uitloggen

Klik bovenaan de pagina op **Uitloggen** als je klaar bent.

---

## Using MaterialenBuddy

This guide uses screenshots to show how to use the MaterialenBuddy website. Start by signing in, then go to the section for your role. Button and field labels are shown in Dutch to match the website.

- **Regular users** can view stock, request deliveries, and see the robot status and stock alerts.
- **Admins** can also replenish stock and add, phase out, or restore products.

### Sign in

![Authentik sign-in screen with a field for your email address or username](images/website%20images/Authentik-inlogscherm%20.png)

1. Open the [MaterialenBuddy website](http://10.20.233.15:8000/).
2. Click **Inloggen** (Sign in). The website redirects you to the Authentik sign-in screen at `http://10.20.233.15:9000/`.
3. Enter your email address or username and click **Inloggen**. Then enter the password for your existing account. After signing in, you return to MaterialenBuddy.

### Regular users

#### View stock

![Regular user view showing available medicines and quantities](images/website%20images/huidige%20voorraad%20als%20gebruiker.png)

Under **Huidige voorraad** (Current stock), you can see how many units of each medicine are available. Check the quantities before requesting a delivery.

#### Request a delivery

![Delivery form for regular users](images/website%20images/medicijn%20aanvragen%20gebruiker.png)

1. Under **Bestemming** (Destination), select the room that should receive the delivery, such as **B301**.
2. Enter the medicine name in **Medicijn** (Medicine) and the number of units you need in **Aantal** (Quantity).
3. Click **Voeg medicijn toe** (Add medicine). Repeat for each medicine you want to request.
4. Review the list under **Medicijnen voor deze levering** (Medicines for this delivery). Use **Verwijder** (Remove) to remove an item before submitting the request.
5. Click **Levering aanvragen** (Request delivery) to submit your request.

#### View the robot status and stock alerts

Below the delivery form, you can see **Robotstatus** (Robot status) and **Voorraadmelding** (Stock alert). **Geen actieve levering** means there is no active delivery.

### Admins

#### View stock and phase out products

![Admin stock overview with a phase-out button next to each product](images/website%20images/huidige%20voorraad.png)

Under **Huidige voorraad** (Current stock), admins see the same quantities and an **Uitfaseren** (Phase out) button next to each product. Use this button to remove a product from the active list. You can restore it later under **Uitgefaseerde producten** (Phased-out products).

#### Replenish stock

![Form for selecting a medicine and adding stock](images/website%20images/voorraad%20aanvullen.png)

1. Under **Voorraad aanvullen** (Replenish stock), select the medicine you want to restock.
2. In **Aantal** (Quantity), enter the number of units you are adding.
3. Click **Voorraad aanvullen** and check the new total under **Huidige voorraad**.

#### Add or restore products

![New product form and phased-out products list](images/website%20images/product%20toevoegen.png)

Go to **Nieuw product toevoegen** (Add a new product). Enter the **Productnaam** (Product name), **Minimum voorraad** (Minimum stock), and the starting quantity in **Voorraad** (Stock). Then click **Product toevoegen** (Add product).

To restore a phased-out product, click **Terug toevoegen** (Restore) next to it under **Uitgefaseerde producten**.

#### Request a delivery as an admin

![Admin delivery form showing a destination and one medicine in the list](images/website%20images/medicijn%20aanvragen.png)

The delivery form appears below the admin controls. Select the destination, add the medicines, and click **Levering aanvragen** (Request delivery). Follow the same [delivery steps](#request-a-delivery) as a regular user.

#### View the robot status and stock alerts as an admin

![Robot status and stock alert below the delivery form](images/website%20images/robot%20status.png)

Below the form, you can see **Robotstatus** (Robot status) and **Voorraadmelding** (Stock alert).

### Sign out

Click **Uitloggen** (Sign out) at the top of the page when you are finished.



