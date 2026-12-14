[HEM](https://github.com/WEBD26JON/TUC-Sweden/blob/main/README.md)


# SQL Server och Entity Framework Core – Utvecklingsmiljö - Notepad++ , sqlcmd osv

## 1. Syfte

Det här dokumentet beskriver hur utvecklingsmiljön för laborationen med SQL och Entity Framework Core (.NET 10) har installerats och konfigurerats.

Målet är att kunna genomföra laborationen med enkla verktyg:

- **Notepad++** – för att skriva och redigera C#-kod.
- **PowerShell** – för att köra kommandon och hantera projektet.
- **SQL Server Express LocalDB** – för att hantera databaser.
- **sqlcmd** – för att köra SQL-kommandon direkt från terminalen.
- **.NET SDK 10** – för att utveckla och köra .NET-applikationer.

Microsoft Visual Studio Community används inte i detta arbetsflöde.

## 2. Installerad programvara

Följande komponenter finns installerade:

| Komponent | Version / status |
|---|---|
| .NET SDK | 10.0.403 |
| SQL Server Express LocalDB | 17.0.4025.3 |
| SQL Server Edition | Express Edition (64-bit) |
| sqlcmd | 1.10.0 |
| Windows Package Manager (winget) | 1.30.320 |
| Texteditor | Notepad++ |

### 2.1 SQL Server LocalDB

LocalDB är en lättare version av SQL Server som körs lokalt på datorn.

Den används för att skapa och hantera databaser utan att behöva installera eller konfigurera en separat SQL Server-instans.

Den aktuella instansen heter:

`MSSQLLocalDB`

Kontrollera instansens status med:

```powershell
sqllocaldb info MSSQLLocalDB
```

Starta instansen vid behov:

```powershell
sqllocaldb start MSSQLLocalDB
```

## 3. Installation av sqlcmd

`sqlcmd` är ett kommandoradsverktyg som gör det möjligt att ansluta till SQL Server och köra SQL-frågor direkt från terminalen.

Verktyget installerades med Windows Package Manager:

```powershell
winget install --id Microsoft.Sqlcmd -e
```

Installerad version:

`1.10.0`

## 4. Kontroll av SQL Server-anslutningen

För att kontrollera att SQL Server fungerar användes följande kommando:

```powershell
sqlcmd -S "(localdb)\MSSQLLocalDB" -E -Q "SELECT @@VERSION"
```

Resultatet bekräftade att anslutningen fungerar.

SQL Server-version:

`Microsoft SQL Server 2025 (RTM-CU3)`

Anslutningsparametrar:

- `-S` – anger SQL Server-instansen.
- `-E` – använder Windows-autentisering.
- `-Q` – kör en SQL-fråga och avslutar anslutningen.

## 5. Ansluta till SQL Server från terminalen

För att öppna en interaktiv SQL-session används:

```powershell
sqlcmd -S "(localdb)\MSSQLLocalDB" -E
```

När anslutningen fungerar visas prompten:

```text
1>
```

Här kan SQL-kommandon skrivas och köras.

För att avsluta SQL-sessionen:

```text
EXIT
```

## 6. Viktigt: installation kontra projektkonfiguration

Det är viktigt att skilja mellan programvaran som installeras på datorn och inställningarna som görs för varje enskilt projekt.

### Installeras en gång

Följande komponenter är gemensamma för alla projekt:

- .NET SDK
- SQL Server Express LocalDB
- sqlcmd

De behöver normalt inte installeras igen när ett nytt projekt skapas.

### Konfigureras för varje projekt

Varje nytt projekt kan ha sin egen:

- Databas.
- Databasstruktur och tabeller.
- Connection String.
- Entity Framework Core-konfiguration.
- NuGet-paket.

Exempelvis kan ett projekt använda databasen `UserDatabase`, medan ett annat använder `LibraryDatabase`.

## 7. Projektets aktuella status

<text>Arbetskatalog:</text>

```text
E:\_TUC\_GRUND-PROG\GRU25\lab03-npp
```

<text>Genomförda steg:</text>

- [x] .NET SDK 10 installerat.
- [x] SQL Server Express LocalDB installerat.
- [x] LocalDB-instansen `MSSQLLocalDB` identifierad.
- [x] sqlcmd installerat.
- [x] SQL Server-instansen startad.
- [x] Anslutningen till SQL Server testad.
- [x] SQL Server-versionen verifierad.

<text>Återstående steg:</text>

- [ ] Skapa databasen `UserDatabase`.
- [ ] Skapa tabellen `Users` med SQL-kommandon.
- [ ] Testa SQL-kommandon: INSERT, SELECT, UPDATE och DELETE.
- [ ] Skapa ett .NET 10 Console-projekt.
- [ ] Installera Entity Framework Core och SQL Server-paketen.
- [ ] Skapa modellen `User`.
- [ ] Skapa `UserContext` och konfigurera anslutningen.
- [ ] Implementera funktionerna för registrering, inloggning och användarhantering.

## 8. Nästa steg

Utvecklingsmiljön är nu installerad och verifierad.

Nästa steg är att skapa databasen `UserDatabase` i SQL Server LocalDB och därefter skapa tabellen `Users` med vanliga SQL-kommandon.

Först när den grundläggande databasen fungerar går vi vidare till Entity Framework Core och kopplar ihop databasen med ett C#-projekt.
