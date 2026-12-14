# Prosjekt--Web-database-integrasjon-og-selvstendig-drift-

•	Sjekkpunkt A – helsesjekk 
 Kontroll 1: SERVER01 – IP-konfigurasjon

Jeg kontrollerte nettverksinnstillingene på SERVER01 via Kontrollpanel → Nettverk og Internett → Nettverks- og delingssenter.

Resultat: Serveren har riktig IPv4-adresse: 192.168.1.10.

Vurdering: Nettverkskonfigurasjonen samsvarer med den planlagte infrastrukturen. Serveren er klar for videre kontroll.
 
Kontroll 2: CLIENT01 – Nettverk og DNS

Jeg brukte kommandoen ipconfig /all i Ledetekst for å kontrollere nettverkskonfigurasjonen på CLIENT01.

Resultatet viste:

IPv4-adresse: 192.168.1.100
Nettverksmaske: 255.255.255.0
Standard gateway: 192.168.1.1
DHCP: Aktivert
DHCP-server: 192.168.1.10
DNS-server: 192.168.1.10

Vurdering:

CLIENT01 mottar IP-adresse automatisk fra DHCP-serveren på SERVER01. DNS peker mot SERVER01, og domenesuffikset er kubendata.local. Konfigurasjonen ser riktig ut.
 
•	Sjekkpunkt B – ER-diagram 
<img width="945" height="378" alt="image" src="https://github.com/user-attachments/assets/70ee8337-55d8-4728-af1c-7322d533ad8b" />

1.	Formål

Formålet med databasen er å utvikle en datamodell for FjordTek sitt interne supportsystem. Systemet skal holde oversikt over kunder, ansatte og supportsaker.

2. Valg av entiteter

Jeg har valgt fire hovedtabeller:

Kunde: Lagrer kundenavn, e-post og telefonnummer.
Ansatt: Lagrer navn, avdeling og e-postadresse til ansatte.
Supportsak: Lagrer tittel, beskrivelse, status og opprettelsesdato.
SakAnsatt: Kobler ansatte til supportsaker.

Tabellen SakAnsatt er en koblingstabell som gjør det mulig for flere ansatte å samarbeide om samme supportsak.

3. Primærnøkler og fremmednøkler

Hver hovedtabell har en primærnøkkel som identifiserer hver registrering unikt.

kunde_id er primærnøkkel i Kunde.

ansatt_id er primærnøkkel i Ansatt.

sak_id er primærnøkkel i Supportsak.

sak_id og ansatt_id utgjør en sammensatt primærnøkkel i SakAnsatt.

Fremmednøkler brukes for å koble tabellene sammen og sikre referanseintegritet.

4. Relasjoner og kardinalitet

En kunde kan ha mange supportsaker, men hver supportsak tilhører en kunde. Dette er en 1:M-relasjon.

En ansatt kan behandle flere supportsaker, og en supportsak kan behandles av flere ansatte. Dette er en M:M-relasjon.

M:M-relasjonen løses med koblingstabellen SakAnsatt. Tabellen gjør det mulig å registrere flere ansatte på samme sak uten å lagre flere ansatt-ID-er i en kolonne.

5. Personopplysninger og personvern

Personopplysninger i modellen er blant annet:

Kundens navn.
Kundens e-postadresse.
Kundens telefonnummer.
Den ansattes navn.
Den ansattes e-postadresse.



Jeg har bevisst valgt å ikke lagre personnummer. Dette er ikke nødvendig for et internt supportsystem.

6. Utvidet nivå – samarbeid mellom ansatte

Jeg har valgt utvidelsen der flere ansatte kan samarbeide om samme supportsak.

For å løse dette har jeg opprettet koblingstabellen SakAnsatt.

Dette er en M:M-relasjon mellom Ansatt og Supportsak. Koblingstabellen inneholder fremmednøklene sak_id og ansatt_id.



7. Konklusjon

ER-modellen oppfyller kravene til FjordTek sitt supportsystem. Den inneholder fire tabeller, primærnøkler, fremmednøkler og relasjoner med riktig kardinalitet.

Modellen er strukturert slik at den kan videreutvikles til en fungerende relasjonsdatabase.


•	Sjekkpunkt C -   IIS som ny tjeneste 
Formålet med dette sjekkpunktet var å utvide infrastrukturen med en webserver ved hjelp av Microsoft Internet Information Services (IIS).

•	Installasjon av IIS -
Jeg startet med å åpne serverbehandling på SEREVR01 . Jeg kontrollerte at serveren var tilgjengelig før jeg begynte installasjonen av IIS .
Jeg installerte IIS på serveren gjennom  serverbehandling – legg til Roles and features .
Installasjonen ble  fullført uten feil.

<img width="700" height="581" alt="image" src="https://github.com/user-attachments/assets/444a7f41-4159-4e6e-aa04-9645a0fcc976" />

IIS- manager brukes til å administrere nettstedet, konfigurere innstillinger og kontrollere webserveren .

•	Lokal test av IIS – 
Jeg åpnet nettleseren og skrev inn http://localhost   , men jeg fikk ikke svar .
Men etterpå  testet  jeg http://localhost , og jeg fikk  page . Jeg brukte før feil adresse . 

<img width="845" height="594" alt="image" src="https://github.com/user-attachments/assets/6f325861-8fb7-49bb-8050-1257c7d428b5" />

•	Opprettelse av nettside -
Jeg opprettet en enkel nettside for FjordTek av HTML OG CSS.
Nettsiden består av : 
Index.html – (nettsiden inneholder overskrift , informasjon om bedriften og en footer)
<!DOCTYPE html>
<html lang="no">
<head>
<meta charset="UTF-8">
<title>FjordTek Support</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<header>
<h1>FjordTek Support</h1>
<p>Intern IT-support og brukerstøtte</p>
</header>

<main>
<section class="welcome">
<h2>Velkommen til FjordTek</h2>
<p>
           Dette er FjordTek sitt interne supportsystem.
           Her kan ansatte få informasjon om IT-support
           og teknisk hjelp.
</p>
</section>
</main>

<footer>
<p>FjordTek IT-avdeling</p>
</footer>

</body>
</html>
Style.css – (css styrer design og layout)

body {
   font-family: Arial, sans-serif;
   background-color: #f1f5f9;
   color: #1e293b;
   margin: 0;
}

header {
   background-color: #12345a;
   color: white;
   text-align: center;
   padding: 40px;
}

header h1 {
   font-size: 36px;
}

.welcome {
   max-width: 700px;
   margin: 60px auto;
   padding: 40px;
   background-color: white;
   border-radius: 10px;
   text-align: center;
}

.welcome p {
   line-height: 1.7;
}

footer {
   background-color: #12345a;
   color: white;
   text-align: center;
   padding: 20px;
}

Nettsiden ble testet lokalt på server01 ved hjelp av localhost.Siden ble lastet inn gjennom IIS med HTTP .
Jeg søkte på denne adressen: http://localhost/index.html .  Men jeg åpnet ikke page.  

 Men hvis jeg går i mappen og sjekker, kan jeg se disse filene Index.html og style.css.

 <img width="807" height="591" alt="image" src="https://github.com/user-attachments/assets/e912e85c-17ed-4bb5-8adc-5e3d09f37b8d" />

Jeg sjekket hvilken path det er i SERVER01  – IIS-  i Default Web Site. 

<img width="737" height="408" alt="image" src="https://github.com/user-attachments/assets/033ef049-7877-4b86-aca6-f1b6bffb28a2" />

Etterpå søkte jeg denne siden på nettsiden, og det ga en feil.

<img width="945" height="400" alt="image" src="https://github.com/user-attachments/assets/4a713cf9-9bfc-467e-aaaa-e6f8950083a0" />

Jeg teskete  med SERVER IP v4 også
 http://192.168.1.10
Det fungerte; jeg gikk om Windows Server Page .

•	Kontroller Windows Firewall –
I Windows Defender Firewall with Advanced Security – velg Inbound Rules og finn reglen world wide web services (HTTP Traffic-In)
Kontroller at regelen er Enabled .
Kontroller at regelen tillater tilkoblinger.
Jeg kontrollerte Windows Firewall og innkommende HTTP-regel for IIS. Dette er nødvendig for at klientmaskiner skal kunne koble seg til webserveren via port .

<img width="795" height="584" alt="image" src="https://github.com/user-attachments/assets/c9f75af3-33bd-4126-b113-fc48fa5ce527" />

•	Test nettsiden fra CLIENT01 – 
Nettsiden ble testet fra CLIENT01 ved å bruke SERVER01 sin IP-adresse. Dette  bekrefter at klienten kan kommunisere med IIS-serveren gjennom nettverket .
Jeg søkte i Microsoft Edge – http://192.168.1.10
Men det står som feil , jeg kan ikke se FjordTek-nettsiden på CLIENT01 .

•	Opprett DNS-navn til nettstedet –

Jeg opprettet en DNS A record for www.kubendata.local som peker til serever01 sin IP-adresse. DNS-oppslaget gjør det mulig å nå nettstedet med et navn i stedet for å skrive IP-adressen.
I Server Manager – velg  DNS – kubendata.local – velg New Host (A or AAAA)
Og skrevet 

Navn   - www

IP addrese -  192.168.1.10 

Add Host 

 Etterpå   med client 01 –  nslookup www.kubendata.local
 
Og jeg fikk resulatet IP adresse .

<img width="779" height="510" alt="image" src="https://github.com/user-attachments/assets/05725727-387d-4489-b1ab-808131a16f32" />

Og åpne deretter nettleseren –
http://www.kubendata.local 
 og jeg gikk på nettsiden .
 
Jeg undersøkte sammenhengen mellom nettleser, DNS-navn, IP-adresse, port og IIS.

Når en bruker åpner nettstedet, oversetter DNS domenenavnet til en IP-adresse. Nettleseren oppretter deretter en forbindelse til serveren på riktig port. IIS mottar HTTP- eller HTTPS-forespørselen og leverer nettsiden tilbake til nettleseren.



•	Aktiver Windows Authentication –
På SERVER01 – gå til server roles – utvid Web Server(IIS)

Utvid Security – Windows Authentication 
Og fullfør installasjonen.

Deretter i IIS Manager åpnet Authentication –
 Windows Authentication, 
 
Deaktiver Anonymous Authentication.

Windows Authentication er aktivert for å bruke domenebrukernes identitet ved tilgang til nettstedet . 

Anonymous Authentication er deaktivert for å kreve autentisering.

•	Begrens tilgang med AD-gruppe –

I IIS Manager – Authorization Rules 

Fjern eventuell generell Allow-regel for alle brukere – Add Allow Rules 

Velget roles og skrevet 

Kubendata \ GG-Support 

Tilgangen til nettstedet er begrenset til AD-gruppen GG-Support .

Dette følger prinsippet om minste privilegium ,der brukere kun får tilgang til ressurser de trenger .

Jeg undersøkte Windows Authentication, Anonymous Authentication og tilgangsbegrensning gjennom Active Directory-gruppen GG-Support. 

•	Undersøk- IIS-loggene
Jeg undersøkte IIS-loggene for å kontrollere forespørsler fra klientmaskinen .loggene gir informasjon om tidspunkt, IP-adresse ,forespørsler og statuskoder . 

Jeg åpnet filutforsker  og søkte c:\intepub\logs\ LogFlies

Åpnet mappen w3svc1, den nyeste loggfilen åpnet med Notisblokk.

Her kan jeg se dato og tidspunkt, klientens IP-adresse.
HTTP- methode, URL, HTTP-statuskode.

Sett opp HTTPS/TLS –
HTTPS beskytter kommunikasjonen mellom nettleseren og webserveren ved hjelp av TLS. 

På IIS Manager åpnet Server certificates , velget create self-signed certificate.

Skrivet : 
www.kubendata.local

 Velget personal.
 
Deretter gikk til Sites – Default Web Site – Edit bindings- Add - 

 Type:https 
 
IP address: All unassigned 

Port:443

SSL certificate: velg sertifikatet du opprettet .

Kontroller også at windows Firewall tillater HTTPS-trafikk på port 443.
https://www.kubendata.local

Jeg undersøkte  IIS-loggene og HTTPS/TLS.
Nettsiden ble testet fra både SERVER01 og CLIENT01. DNS, nettverkstilkobling, IIS og nødvendige brannmurregler ble kontrollert.

Om sertifikattillit:
Et selvsignert sertifikat er ikke automatisk betrodd av andre datamaskiner. Nettleseren kan derfor vise en sikkerhetsadvarsel.
For å få en betrodd forbindelse i laben må sertifikatets utsteder være betrodd av klienten. I et domenemiljø kan dette for eksempel løses med en intern sertifikatutsteder og distribusjon av rotsertifikatet til klientene.

Jeg konfigurerte HTTPS i IIS med et selvsignert sertifikat. HTTPS bruker TLS for å beskytte kommunikasjonen. Jeg undersøkte også sertifikattillit og hvorfor klienten må stole på sertifikatets utsteder.

Konklusjon

Sjekkpunktet viser hvordan en webserver kan integreres i et eksisterende Active Directory- og DNS-miljø. Jeg har arbeidet med publisering av nettsider, nettverkskommunikasjon, autentisering, tilgangsstyring, logging og sikker kommunikasjon.


•	Sjekkpunkt D : bygg databasen fra ditt eget ER-diagram.

STEG 1 -Koble til SQL Server og opprett databasen- 
 Kontroller at SQL Server kjører, og at SSMS kan kobles til lokalt .
Åpnet SQL Server Management Studio  
Åpnet programmet, og koblingen til serveren vises .
Brukt disse innstillingene:
Server type: Database Engine 
Server name:    .\SQLEXPRESS,1433
Authentication: Windows authentication 
Connect 

<img width="945" height="495" alt="image" src="https://github.com/user-attachments/assets/27f6f438-c5cc-4f5a-9a00-05efce5710c2" />

Kontroller tilkoblingen :
I SSMS-vinduet finn Object Explorer; jeg fikk SQL Server-instansen   utvidet under Databases.

Steg 2 – Opprett databasen FjordTekDB 
Opprette en database for supportsystemet.
På Databases i Object Explorer velg New Database 
Skriv inn databasenavnet :   FjordTekDB 
Kontroller databasen – Refresh Databasen  og finn FjordTekDB i listen .

<img width="910" height="584" alt="image" src="https://github.com/user-attachments/assets/0108f4aa-80ae-42cc-acbb-e2d56be16025" />

SREG 3 – Legg i testdata 
På Databases , åpnet SSMS  
Finn FjordTekDB  og velg new Query 
Opprett tabellene :  
Kunde
Ansatt 
Sak
Etterpå kontrollerte jeg tabellene.
Nå jeg kan se :
dbo.kunde
dbo.Ansatt
dbo.sak
SQL-koden med ER-diagrammet.

CREATE TABLE Kunde (
    KundeID int PRIMARY KEY,
    Navn varchar(100) NOT NULL,
    Epost varchar(150),
    Telefon varchar(30)
);

CREATE TABLE Ansatt (
    AnsattID int PRIMARY KEY,
    Navn varchar(100) NOT NULL,
    Avdeling varchar(100),
    Epost varchar(150)
);

CREATE TABLE Sak (
    SakID int PRIMARY KEY,
    Tittel varchar(150) NOT NULL,
    Status varchar(50),
    OpprettetDato datetime,
    KundeID int NOT NULL,
    AnsattID int,
    FOREIGN KEY (KundeID) REFERENCES Kunde(KundeID),
    FOREIGN KEY (AnsattID) REFERENCES Ansatt(AnsattID)
);
 Oppretter en tabell, PRIMARY KEY identifiserer hver rad unikt. FOREIGN KEY kobler en rad til en rad i en annen tabell.

Legg inn testdata :
 legg inn noen testdata INSERT legger inn nye rader. Vi starter med noen få kunder og ansatte, slik at resultatet er enkelt å kontrollere manuelt.
INSERT INTO Kunde (KundeID, Navn, Epost, Telefon) 
VALUES (1, 'Kari Hansen', 'kari@example.no', '90000001'),
 (2, 'Per Olsen', 'per@example.no', '90000002');

<img width="759" height="394" alt="image" src="https://github.com/user-attachments/assets/0a0a3c4c-3e3b-4d36-9437-c7f24ea5dcba" />

INSERT INTO Ansatt (AnsattID, Navn, Avdeling, Epost) VALUES
 (1, 'Ola Nordmann', 'Support', 'ola@fjordtek.no'),
 (2, 'Anne Berg', 'Support', 'anne@fjordtek.no');

Lagt deretter inn minst tre saker .
 Bruk KundeID- og AnsattID-verdier som finnes i tabellene. AnsattID kan være NULL, siden kolonnen ikke er definert som NOT NULL.
INSERT INTO Sak (SakID, Tittel, Status, OpprettetDato, KundeID, AnsattID) VALUES
 (1, 'Kan ikke logge inn', 'Åpen', GETDATE(), 1, 1),
 (2, 'Spørsmål om faktura', 'Under arbeid', GETDATE(), 2, 2),
 (3, 'Oppdatering av kontaktinfo', 'Ny', GETDATE(), 1, NULL);

<img width="945" height="411" alt="image" src="https://github.com/user-attachments/assets/a17da882-67b5-4ea8-a23e-55752578f8cc" />

 Kontroller data:
 SELECT brukes til å lese data , jeg kjøre :
 SELECT * FROM Kunde;
 SELECT * FROM Ansatt;
 SELECT * FROM Sak;
Det kontroller at alle Radene vises.

<img width="945" height="811" alt="image" src="https://github.com/user-attachments/assets/833d4f22-7396-4465-8a68-31e58ab64cf3" />

STEG 4 – vis at dataene kan brukes :
Vi  kan også hente bare feltene : 
•	SELECT – vis data fra en tabell 
SELECT *
FROM Kunde;
Det viser kunde , med epost .

<img width="945" height="815" alt="image" src="https://github.com/user-attachments/assets/014bfd3a-3223-4f6d-ab75-7ea6c769bc54" />

•	SELECT and WHERE – filter data 
SELECT  *
FROM Sak 
WHERE Status = ‘Åpen’;
 Det filtrerer rusultatet og viser bare supportsaker som har status Åpen .

<img width="945" height="174" alt="image" src="https://github.com/user-attachments/assets/b4903a5d-5758-462c-8fd7-cf6be282edd7" />

Inner JOIN- Koble sammen tabeller –
Den viser at relasjonene i ER- diagrammet fungerer.
Kjørte Kode :
SELECT
   Sak.SakID,
   Sak.Tittel,
   Sak.Status,
   Kunde.Navn AS Kundenavn,
   Ansatt.Navn AS Ansattnavn
FROM Sak
INNER JOIN Kunde
   ON Sak.KundeID = Kunde.KundeID
INNER JOIN Ansatt
   ON Sak.AnsattID = Ansatt.AnsattID

<img width="848" height="763" alt="image" src="https://github.com/user-attachments/assets/371710c2-2eae-41b9-9b04-d04aca8b1df2" />

4. Kontrollert UPDATE -endre en rad 
Jeg endre først stauts på en supportsak.
Kjører jeg :
SELECT *
FROM Sak
WHERE SakID = 1;

  kontroller hvilken sak jeg skal endre
 Derreter kjøre jeg :
UPDATE Sak 
SET Status = ‘Under arbeid’
WHERE SakID =1;

Det kontroller endingen:
SELECT *
FROM Sak
WHERE SakID =1 ;

<img width="945" height="769" alt="image" src="https://github.com/user-attachments/assets/0ee7a6dc-070d-4e8b-a096-9e02155ae76b" />

WHERE sørger for at bare supportsaken med SakID= 1 blir endret , ikke alle radene i tabellen .

Steg 5- Kontroller Databasen :

Jeg opprettet databasen FjordTekDB i SQL Server Management Studio (SSMS). Databasen ble bygget med tabellene Kunde, Ansatt og Sak.

Jeg opprettet primærnøkler (PK) for å identifisere hver rad unikt og fremmednøkler (FK) for å etablere relasjoner mellom tabellene.

<img width="345" height="595" alt="image" src="https://github.com/user-attachments/assets/b0e98aca-ea4b-4b42-85e4-361637ee50d5" />

Testdata

Jeg registrerte testdata med flere kunder, ansatte og supportsaker. Jeg kontrollerte også at en kunde kunne ha flere supportsaker.

Testing

Jeg gjennomførte følgende tester:

SELECT for å vise data fra tabellene.
SELECT med WHERE for å filtrere supportsaker.
INNER JOIN for å koble sammen kunde, ansatt og supportsak.
UPDATE med WHERE for å endre status på en bestemt supportsak.

Kontroll og resultat

Testene viste at dataene kunne registreres, hentes, filtreres og kobles sammen gjennom relasjonene. Jeg kontrollerte at fremmednøklene refererte til eksisterende rader.

Databasen ble sammenlignet med ER-diagrammet for å kontrollere at tabellene, primærnøklene, fremmednøklene og relasjonene samsvarte.

Konklusjon

Databasen FjordTekDB er implementert og testet lokalt i SQL Server. Den grunnleggende funksjonaliteten er kontrollert ved hjelp av SQL-spørringer.


1-   Kontroller AD- gruppen :

I server manager lagte en OU gruppene og gi navn GG-FjordTek-Database

<img width="419" height="329" alt="image" src="https://github.com/user-attachments/assets/8429fb17-62d7-4e2f-8908-9e8bab04ce94" />


2     -Legg en brukeri gruppen :

Etterpå jeg opprettet en member i GG-FjordTek-Database gi navn Mona Khan

<img width="320" height="283" alt="image" src="https://github.com/user-attachments/assets/8fddcafb-dcb6-458a-85dc-a8bd89eee68d" />

3     -  Åpne SSMS:
Jeg åpnet SQL server management studio gi 

server navn : \SQLEXPRESS
Authentication: Windows Authentication
connect 

4    -    Opprett SQL Server LOGIN 

jeg brukte denne koden  til å oppretter en SQL server login for AD - gruppen .

CREATE LOGIN [KUBENDATA\GG-FjordTek-Database]
FROM WINDOWS;
GO 

  Etterpå jeg Opprettet  user i FjordTek .

  GI lese og Skriverettigheter med denne kommanden :

  USE FjordTekDB;
GO
ALTER ROLE db_datareader
ADD MEMBER [KUBENDATA\GG-FjordTek-Database];
ALTER ROLE db_datawriter
ADD MEMBER [KUBENDATA\GG-FjordTek-Database];
GO

<img width="274" height="281" alt="image" src="https://github.com/user-attachments/assets/01a5d18c-9e88-44c9-9b9b-5f113140d6b2" />


kontroller at alt fungerer:

USE FjordTekDB;
GO
SELECT name
FROM sys.database_principals
WHERE name = 'KUBENDATA\GG-FjordTek-Database';
GO
SELECT
   USER_NAME(member_principal_id) AS UserName,
   USER_NAME(role_principal_id) AS RoleName
FROM sys.database_role_members
WHERE member_principal_id = USER_ID('KUBENDATA\GG-FjordTek-Database');
GO

<img width="430" height="337" alt="image" src="https://github.com/user-attachments/assets/d242c065-249a-4478-b5b0-fa411a1c839f" />

etter execute jeg fikk svar 
db-datareader- kan lese data
db-datawriter- kan legge til,endre og slette data

Test bruker i gruppen  - jeg logg av Administrator og logg inn med domenebrukeren Mona Khan .

Etterpå åpnet SSMS og koblet til SQLEXPRESS med windows Authentication

testet brukeren får tilgang til databasen og gjørte samme stegne om CLIENT01 logget inn med domenebrukeren ,SQLEXPRESS koblet og testet tilkoblingen fungerer med denne kommand :

USE FjordTekDB;
GO
SELECT USER() AS CurrentDatabaseUser;
GO 



sjekkpunkt E :

STEG 1:  Aktiver TCP/IP på serveren :
I SQL server configuration manager med SQL srever network configuration 
Protocol for SQLSERVER - velgte TCP/IP Enable.
velget Properties jeg kan se nå IP addresses 
i seksjonen IPAII Skrivet TCP Port 1433 
og i TCP Dynamic Ports er tømt 

<img width="953" height="605" alt="image" src="https://github.com/user-attachments/assets/0c1d4633-4b9a-4c04-b115-3dd8f306a421" />

steg 2 : Restart SQL Server 

I SQL server configuration Manager - Server services,  restartet SQL Server (SQLEXPRESS) og det ser Running .

<img width="772" height="190" alt="image" src="https://github.com/user-attachments/assets/3b0cc5f3-6a60-4558-af6f-a8bcb2af0e83" />

STEG 3 -   Configure Windows Firewall
Jeg lagte inbound firewall rule denne stegne 

søkte Windows Defender Firewall with Advanced Security 
Inbound Rules  - New Rules - port - TCP - specific local ports - 1433 - Allow connection - Domain and Private 

gi navn til RULE : SQL Serevr TCP 1433

<img width="1042" height="753" alt="image" src="https://github.com/user-attachments/assets/1c046449-2ad0-4ff3-82c7-ad48dd4e3e4f" />


Steg 4 - Test DNS (navneoppslag)

på CLIENT01 kjørte kommand nslookup SERVER01

og jeg fikk IP adress

STEG -5 
Test TCP Port 1433

på CLIENT01 Jeg kjørte  
Test-NetConnection SERVER -Port 1433 

og jeg fikk false det betyr CLIENT01 ikke får opprettet TCP- forbindelse til SQL server 
feilsøker 

SQL Server lytter på Port 1433 

på serveren jeg kjørte denne kommanden 

netstat -ano | findstr :1433

jeg fikk svar TCP  1433 LISTNING 

etterpå jeg sjekket firewall blocking CLIENT01 ,kjørte denne kommand på SERVER01 

Get-NetFirewallRule -DisplayName "SQL Server TCP 1433" |
Select-Object DisplayName, Enabled, Profile, Direction, Action

jeg fikk svar firewall Rule er riktig 

<img width="909" height="502" alt="image" src="https://github.com/user-attachments/assets/27b3cce2-1411-4d9c-8bc0-c2ad3496165f" />

Derretter jeg Temporarily test the  firewall 

Get-NetFirewallProfile | Select-Object Name, Enabled

fikk svar True 

derretter jeg sjekket firewall rule details 
Get-NetFirewallRule -DisplayName "SQL Server TCP 1433" | Get-NetFirewallPortFilter

jeg fikk riktig Protocol og  LocalPort 

<img width="1002" height="616" alt="image" src="https://github.com/user-attachments/assets/65816fe1-0c39-4988-b490-5ba6d0b3cdd3" />

På CLIENT01 jeg sjekket connection med IP address 

Test-NetConnection 192.168.1.10 -Port 1433

fikk svar True , Det fungerer 

<img width="340" height="153" alt="image" src="https://github.com/user-attachments/assets/6e7fa366-f6bf-46fd-a353-bb233aac4472" />


STEG 6  - Connect CLIENT01  to SQL Server med SSMS 

På CLIENT01  - SQL Server Management Studio - Connect to server

derretter jeg skrive 
Server name : WIN-52F85AT5AKP,1433
Authentication: Windows Authentication 

det koblet sammen .

Sjekkpunkt  F : 

 Windows Authentication
jeg installerte windows Authentication OG utvidte Web server (IIS) , utvid Security 

installasjon er ferdig 

 i IIS Manager  Utvid Sites og på nettsiden klikket på Default Web site 

 Authentication - Windows Authentication  - Enable - Anonymous Authentication - Disable 

 <img width="716" height="300" alt="image" src="https://github.com/user-attachments/assets/ddcaa0d1-a5b6-412e-8b57-9dd9d02574d4" />

Opprett AD- gruppe 

jeg Oppretet OU- gruppe med Active Directory Users og gi navn GG-IIS- Access .

derreter legget en brukker til gruppen 
 
<img width="600" height="454" alt="image" src="https://github.com/user-attachments/assets/dacc1ec1-e153-4c25-a8bb-b09e5d295b02" />

Begrens tilgang til AD-gruppen 

I IIS Manager  - Authorizatipon Rules-  Allow ALL users - Add Allow Rule  - Specified roles or user groups - Kubendata/GG-IIS-Access - ADD Deny Rules - all users -ok 
nå får bare medlemmer av gruppen tilgang .

<img width="788" height="271" alt="image" src="https://github.com/user-attachments/assets/8187b331-2875-4913-b0eb-85f8293faa21" />

Derreter jeg kontroller nettsiden 
http://localhost 

Testet med bruke ruten tilgang :
Testet med en Bruker som her tilgang i GG-IIS-Access - sofia  , og får tilgang .

Derreter testet med en bruker Adam som her ikke tilgang med GG-IIS-Access   ,og access denied . .

Windows Authentication og AD-gruppe i IIS- 
Jeg har aktivert Windows Authentication i IIS og deaktivert Anonymous Authentication. 
Jeg opprettet AD-gruppen GG-IIS-Access og la til en bruker i gruppen.
I IIS konfigurerte jeg Authorization Rules slik at bare medlemmer av gruppen får tilgang til nettsiden.
Jeg testet med to brukere:
Bruker i gruppen fikk tilgang.
Bruker utenfor gruppen ble avvist.

Sjekkpunkt G :  Ukjent feilcase 

Nettsiden på SERVER01 fungerer ikke som forventet fra CLIENT01. Jeg må undersøke om feilen skyldes DNS ,nettverk, IIS eller brannmur 

Hypotese : IIS -tjenesten kjører ikke ,eller nettsiden er ikke tilgjengelig .

Testet på CLIENT01 - jeg kjørte 
nslookup SERVER01 
jeg får riktig IP addresee , derretter jeg ping til SREVER01 - jeg får reply betyr kontakt fungerer .

<img width="440" height="366" alt="image" src="https://github.com/user-attachments/assets/cd242784-f485-4dcc-996f-3694bc5fa6bc" />


Test IIS fra CLIENT01 -
 curl http://SERVER01 

 failed conneciton 

 Derretter test Port 80-
 
 Test-NetConnection SREVER01 -Port 80  
 
 forbindelse på Port 80 fungerer ikke 

 Kontroller IIS på SERVER01 -
 jeg Søkte http://localhost

 det åpner ikke nettsiden.

 Sjekkpunkt H : Restart , endringstest og avslutning

 Jeg Restart SERVER01 og logg inn på nytt .
 kontroller DNS  med kommand -
 Get-Service DNS 

status : Running 

Etterpå kontroller Domenekontrolleren med  :

Get-Service NTDS 
 svar : Running 

 Test DNS :
 nslookup kubendata.local
får riktig svar 

kontroller filserver :
Get-smbShare 

 Test Path:
 Test-Path c:\Felles\Support

 result- True 

kontroller IIS : 
Get-Service W3SVC

Resultat : Running 

<img width="2215" height="1789" alt="image" src="https://github.com/user-attachments/assets/38bbef77-0e86-4512-9839-06749b1c37e0" />

Kontroller SQL - Server 
Get-Service *SQL*

kontroller port 1433

netstat -ano | findstr :1433

kontroller GPO :
gpupdate / force 

gpupdate/ r 

og her er resultatet - jeg får  riktig svar .

<img width="2043" height="1870" alt="image" src="https://github.com/user-attachments/assets/89015e12-faeb-4114-b766-ca8552db2631" />

 

 


 




