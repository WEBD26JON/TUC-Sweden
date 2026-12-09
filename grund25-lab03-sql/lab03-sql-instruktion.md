[HEM](https://github.com/WEBD26JON/TUC-Sweden/blob/main/README.md)

# Lab 3 – SQL och Entity Framework Core (.NET 10): steg för steg

Den här instruktionen följer laborationen *Laboration SQL och Entity Framework Core (.NET 10)* och visar varje steg med kommandon och skärmdumpar. NuGet-paketen installeras via terminalen, databasen skapas i Visual Studio 2026 och koden skrivs i separata filer.

Stegen kommer i en annan ordning än i labbinstruktionen: projektet och paketen (Steg 2) skapas först, databasen (Steg 1) därefter. Resultatet blir detsamma.

**Miljö:** Windows, Visual Studio 2026, .NET SDK 10/11, SQL Server Express LocalDB.

## Innehåll

- [Förberedelse: kontrollera miljön](#förberedelse-kontrollera-miljön)
- [Steg 2: projekt och NuGet-paket](#steg-2-projekt-och-nuget-paket)
- [Steg 1: databasen UserDatabase](#steg-1-databasen-userdatabase)
- [Steg 3: klasserna User och UserContext](#steg-3-klasserna-user-och-usercontext)
- [Steg 4: metoder och konsolmeny](#steg-4-metoder-och-konsolmeny)
- [Steg 5: testa programmet](#steg-5-testa-programmet)
- [Vanliga fel](#vanliga-fel)
- [Git: vad ska in i repot](#git-vad-ska-in-i-repot)

---

## Förberedelse: kontrollera miljön

Tre kommandon i CMD visar att allt som behövs är installerat.

```cmd
dotnet --list-sdks
dotnet --list-runtimes
sqllocaldb info
```

Exempel på utdata:

```text
>dotnet --list-sdks
10.0.403 [C:\Program Files\dotnet\sdk]
11.0.100 [C:\Program Files\dotnet\sdk]

>dotnet --list-runtimes
...
Microsoft.NETCore.App 10.0.15 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
Microsoft.NETCore.App 11.0.0 [C:\Program Files\dotnet\shared\Microsoft.NETCore.App]
...

>sqllocaldb info
MSSQLLocalDB
```

| Kommando | Måste finnas i utdata | Om det saknas |
| --- | --- | --- |
| `dotnet --list-sdks` | En SDK version 10.x eller 11.x | Installera .NET SDK |
| `dotnet --list-runtimes` | `Microsoft.NETCore.App 10.0.x` | Projektet byggs men startar inte |
| `sqllocaldb info` | `MSSQLLocalDB` | Visual Studio Installer → **Modify** → **Individual components** → **SQL Server Express LocalDB** och **SQL Server Data Tools** |

SDK 11 bygger projekt för `net10.0` utan problem. Projektet behöver inte flyttas till .NET 11.

---

## Steg 2: projekt och NuGet-paket

Projektet skapas och paketen installeras med kommandon i CMD. Versionen `10.0.15` anges uttryckligen: utan den hämtar NuGet den senaste versionen 11.x, som inte fungerar med `net10.0`.

```cmd
cd /d E:\_TUC\inlamningar-git\csharp-grund25\lab03-sql
dotnet new console -n lab03-sql-app -f net10.0
cd lab03-sql-app

dotnet add package Microsoft.EntityFrameworkCore --version 10.0.15
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 10.0.15
dotnet add package Microsoft.EntityFrameworkCore.Tools --version 10.0.15

dotnet list package
```

Förväntat resultat av `dotnet list package`:

```text
Project 'lab03-sql-app' has the following package references
   [net10.0]:
   Top-level Package                              Requested   Resolved
   > Microsoft.EntityFrameworkCore                10.0.15     10.0.15
   > Microsoft.EntityFrameworkCore.SqlServer      10.0.15     10.0.15
   > Microsoft.EntityFrameworkCore.Tools          10.0.15     10.0.15
```

### Varför inte via Visual Studio?

I **Manage NuGet Packages** söker sökfältet bara på paketnamn: skriver man `10.0.15` hittas ingenting. Standardvalet är *Latest stable 11.0.x*, och versionen måste ändras manuellt i listrutan **Version** för vart och ett av de tre paketen. Missar man ett paket blir det fel:

```text
Package Microsoft.EntityFrameworkCore 11.0.1 is not compatible with net10.0 (.NETCoreApp,Version=v10.0).
Package restore failed. Rolling back package changes for 'lab03-sql-app'.
```

I terminalen anges versionen uttryckligen, och samma kommandon kan återanvändas i nästa projekt.

Har paket i version 11.x redan hamnat i projektet: ta bort dem med `dotnet remove package <namn>` och installera om med `--version 10.0.15`.

---

## Steg 1: databasen UserDatabase

I det här steget skrivs ingen C#-kod. Alla kommandon är T-SQL, databasens eget språk. Visual Studio skickar dem bara vidare till LocalDB-servern, C#-kompilatorn är inte inblandad.

### 1.1 Öppna SQL Server Object Explorer

Menyn **View → SQL Server Object Explorer** (eller Ctrl+\, Ctrl+S). Fäll ut **SQL Server → (localdb)\MSSQLLocalDB → Databases**.

### 1.2 Skapa databasen

Högerklicka på **Databases → Add New Database**.

![Add New Database](img/steg1-01-add-new-database.png)

Ange namnet `UserDatabase`. Låt **Database Location** stå kvar på standardsökvägen (`C:\Users\<namn>\AppData\Local\Microsoft\Microsoft SQL Server Local DB\Instances\MSSQLLocalDB`).

![Create Database](img/steg1-02-create-database.png)

> **Lägg inte databasen i projektmappen.** Programmet hittar databasen via servernamn och databasnamn, inte via filsökvägen. Filerna `.mdf` och `.ldf` i ett Git-repo är låsta medan LocalDB körs, är binära och fungerar inte efter en ny kloning.

### 1.3 Öppna ett frågefönster

Högerklicka på **UserDatabase → New Query...**

![New Query](img/steg1-03-new-query.png)

### 1.4 Kör SQL-skriptet

Kontrollera listrutan i frågefönstrets verktygsfält: där ska **UserDatabase** vara vald, inte `master`. Står det `master` skapas tabellen i fel databas, och programmet hittar den inte senare.

Klistra in skriptet och kör det med **Execute** (▶) eller Ctrl+Shift+E. Markerar man bara några rader körs bara de.

```sql
-- 1. Skapa tabellen
CREATE TABLE Users
(
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Username NVARCHAR(50) NOT NULL,
    Password NVARCHAR(50) NOT NULL
);

-- 2. Lägg till två användare
INSERT INTO Users (Username, Password) VALUES ('Anna', '1234');
INSERT INTO Users (Username, Password) VALUES ('Erik', 'abcd');

-- 3. Läs data
SELECT * FROM Users;

-- 4. Uppdatera data
UPDATE Users SET Password = 'nyttlosenord' WHERE Username = 'Anna';

-- 5. Radera data
DELETE FROM Users WHERE Username = 'Erik';

-- 6. Kontrollera resultatet
SELECT * FROM Users;
```

![Skriptet i frågefönstret med UserDatabase vald](img/steg1-04-kor-skript.png)

Skriptet körs uppifrån och ned, en gång. Körs det igen stoppar `CREATE TABLE` med felet *There is already an object named 'Users'*.

### 1.5 Kontrollera resultatet

Högerklicka på mappen **Tables → Refresh**. Tabellen `dbo.Users` ska visas.

![Refresh och resultat](img/steg1-05-refresh-och-resultat.png)

Fliken **Results** visar två tabeller, en för varje `SELECT`:

| Resultat | När | Innehåll |
| --- | --- | --- |
| Första tabellen | Efter `INSERT`, före `UPDATE` och `DELETE` | Anna / `1234`, Erik / `abcd` |
| Andra tabellen | Efter hela skriptet | Endast Anna / `nyttlosenord` |

**Varje resultattabell är en ögonblicksbild från sin egen `SELECT`, inte databasens aktuella innehåll.** Den första tabellen ligger kvar på skärmen, men Erik finns inte längre i databasen och Annas lösenord är redan ändrat. Det som gäller är den andra tabellen.

`IDENTITY(1,1)` återanvänder inte nummer från raderade rader. Anna har `Id` 1, Erik hade 2, och nästa användare får 3.

### 1.6 Spara skriptet (rekommendation)

Labbinstruktionen kräver inte att skriptet sparas. Med skriptet i repot går databasen att återskapa på vilken dator som helst, och det syns att Steg 1 är gjort. Spara det som `lab03-sql\sql\steg1.sql`, inte som `SQLQuery1.sql` i projektmappen.

### T-SQL jämfört med C#

| | C# | T-SQL |
| --- | --- | --- |
| Strängar | `"Anna"` | `'Anna'`, bara enkla citattecken |
| Jämförelse | `==` | `=` |
| Semikolon | Obligatoriskt | Rekommenderat, oftast inte obligatoriskt |
| Skiftläge i nyckelord | Spelar roll | Spelar ingen roll: `select` = `SELECT` |
| Kommentar | `//` | `--` |

`GO` mellan kommandon är ingen SQL-sats utan en avgränsare för Visual Studio och `sqlcmd`.

---

## Steg 3: klasserna User och UserContext

`User` beskriver en rad i tabellen `Users`. `UserContext` öppnar anslutningen till databasen. Varje klass ligger i en egen fil bredvid `Program.cs`.

### 3.1 Skapa filerna

Högerklicka på projektet i Solution Explorer → **Add → Class...** (Shift+Alt+C).

![Add → Class](img/steg3-01-add-class.png)

Ange `User.cs` och klicka **Add**. Upprepa för `UserContext.cs`.

![Add New Item: User.cs](img/steg3-02-user-cs.png)

**Ersätt hela innehållet** i de nya filerna med koden nedan. Visual Studios mall lägger till `namespace lab03_sql_app`, och utan den raden ser `Program.cs` klasserna utan extra `using`.

### 3.2 User.cs

```csharp
// Entitet: ett objekt motsvarar en rad i tabellen Users
public class User
{
    // Primärnyckel – EF Core känner igen namnet Id automatiskt
    public int Id { get; set; }
    public string Username { get; set; } = "";
    public string Password { get; set; } = "";
}
```

### 3.3 UserContext.cs

```csharp
using Microsoft.EntityFrameworkCore;

// Bryggan mellan programmet och databasen
public class UserContext : DbContext
{
    // Motsvarar tabellen Users i databasen
    public DbSet<User> Users => Set<User>();

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        // Connection string till LocalDB –
        // kontrollera servernamnet i SQL Server Object Explorer
        optionsBuilder.UseSqlServer(
            @"Server=(localdb)\MSSQLLocalDB;Database=UserDatabase;Trusted_Connection=True;TrustServerCertificate=True");
    }
}
```

![UserContext.cs och de tre filerna i Solution Explorer](img/steg3-03-usercontext-cs.png)

Connection string står på en rad, till skillnad från labbinstruktionen. Den blir lättare att läsa och påverkas inte av radbrytningar i strängen.

### 3.4 Kontrollera connection string

I SQL Server Object Explorer: högerklicka på **UserDatabase → Properties**, fältet **Connection string**. Där står den i formen `Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=UserDatabase;...`. `Data Source` betyder samma sak som `Server`, och `Initial Catalog` samma sak som `Database`. Servernamnet ska stämma med `Server=` i koden.

![Connection string i UserDatabase → Propertiesr](img/steg34.png)

### 3.5 Bygg projektet

```cmd
dotnet build
```

```text
Restore complete (0,0s)
  lab03-sql-app net10.0 succeeded (0,1s) → bin\Debug\net10.0\lab03-sql-app.dll

Build succeeded in 0,1s
```

---

## Steg 4: metoder och konsolmeny

Programmet har tre menyval: skapa konto, logga in, avsluta. Metoderna `AddUser` och `GetUser` kommer från labbinstruktionen, menyn och kontrollerna är tillagda.

Ersätt hela innehållet i `Program.cs`:

```csharp
// Huvudmeny – körs tills användaren väljer Avsluta
while (true)
{
    Console.WriteLine();
    Console.WriteLine("1. Skapa konto");
    Console.WriteLine("2. Logga in");
    Console.WriteLine("3. Avsluta");
    Console.Write("Val: ");

    switch (Console.ReadLine())
    {
        case "1": SkapaKonto(); break;
        case "2": LoggaIn(); break;
        case "3": return;
        default: Console.WriteLine("Ogiltigt val."); break;
    }
}

// Läser in uppgifter och sparar ett nytt konto i databasen
void SkapaKonto()
{
    Console.Write("Användarnamn: ");
    string username = (Console.ReadLine() ?? "").Trim();
    Console.Write("Lösenord: ");
    string password = Console.ReadLine() ?? "";

    // Kolumnerna är NVARCHAR(50) NOT NULL – kontrollera innan vi sparar
    if (username.Length == 0 || password.Length == 0)
    {
        Console.WriteLine("Användarnamn och lösenord får inte vara tomma.");
        return;
    }
    if (username.Length > 50 || password.Length > 50)
    {
        Console.WriteLine("Max 50 tecken.");
        return;
    }

    // Två konton med samma namn skulle göra inloggningen tvetydig
    if (GetUser(username) != null)
    {
        Console.WriteLine("Användarnamnet är upptaget.");
        return;
    }

    AddUser(username, password);
    Console.WriteLine("Kontot har skapats.");
}

// Hämtar användaren från databasen och jämför lösenordet
void LoggaIn()
{
    Console.Write("Användarnamn: ");
    string username = (Console.ReadLine() ?? "").Trim();
    Console.Write("Lösenord: ");
    string password = Console.ReadLine() ?? "";

    User? user = GetUser(username);

    // Samma meddelande i båda fallen – avslöjar inte om användarnamnet finns
    if (user != null && user.Password == password)
        Console.WriteLine($"Välkommen, {user.Username}!");
    else
        Console.WriteLine("Fel användarnamn eller lösenord.");
}

// Sparar en ny användare (från labbinstruktionen)
void AddUser(string username, string password)
{
    using var context = new UserContext();
    var user = new User { Username = username, Password = password };
    context.Users.Add(user);
    context.SaveChanges();
}

// Hämtar en användare eller null (från labbinstruktionen)
User? GetUser(string username)
{
    using var context = new UserContext();
    return context.Users.FirstOrDefault(u => u.Username == username);
}
```

![Program.cs, 0 fel i Error List](img/steg4-01-program-cs.png)

Tillägg utöver labbinstruktionen:

- **Kontroll av tomma värden och längd upp till 50 tecken.** Utan den ger ett för långt namn undantaget `DbUpdateException` vid `SaveChanges()`.
- **Kontroll att namnet är ledigt.** Tabellen saknar `UNIQUE`, så databasen stoppar inte dubbletter själv.
- **Samma meddelande vid fel namn och fel lösenord.** Programmet avslöjar inte vilka användarnamn som finns.

Lösenorden lagras i klartext, som i labbinstruktionen. Det duger för en övning, men ett riktigt program sparar bara en hash av lösenordet.

Starta programmet:

```cmd
dotnet run
```

---

## Steg 5: testa programmet

Testerna visar att programmet verkligen arbetar mot databasen och inte bara startar.

| # | Åtgärd | Förväntat resultat | Varför |
| --- | --- | --- | --- |
| 1 | Val 1, `Alexander` / `WEBD26JON` | `Kontot har skapats.` | Ny rad sparas via EF Core |
| 2 | Val 2, `Alexander` / `WEBD26JON` | `Välkommen, Alexander!` | Raden läses tillbaka |
| 3 | Val 2, `Anna` / `nyttlosenord` | `Välkommen, Anna!` | Lösenordet ändrades av `UPDATE` i Steg 1 |
| 4 | Val 2, `Anna` / `1234` | `Fel användarnamn eller lösenord.` | Det gamla lösenordet gäller inte längre |
| 5 | Val 2, `Erik` / `abcd` | `Fel användarnamn eller lösenord.` | Erik raderades av `DELETE` i Steg 1 |
| 6 | Val 1, `Alexander` igen | `Användarnamnet är upptaget.` | Dubblettkontrollen fungerar |

![Skapa konto och logga in](img/steg5-01-skapa-konto.png)

![Inloggning: Erik nekas, Anna med nytt lösenord släpps in](img/steg5-02-logga-in.png)

Test 4 och 5 bekräftar att programmet läser den aktuella databasen. Den första resultattabellen i SQL-fönstret visar fortfarande `1234` och `abcd`, men det är en gammal ögonblicksbild (se [1.5](#15-kontrollera-resultatet)).

### Kontrollera i databasen

I SQL Server Object Explorer: högerklicka på **dbo.Users → View Data**. Den nya raden ska synas bredvid Anna. Fönstret uppdateras inte av sig självt: klicka på uppdateringsknappen efter en ny registrering.

![View Data: Anna och den nya användaren med Id 3](img/steg5-03-view-data.png)

Syns inte raden i View Data har programmet anslutit till en annan databas. Jämför connection string (Steg 3.4).

---

## Vanliga fel

De flesta fel i labben beror på tre saker: paketversionen, server- eller databasnamnet, eller klassfiler i ett annat namespace.

| Meddelande | Orsak | Åtgärd |
| --- | --- | --- |
| `... 11.0.1 is not compatible with net10.0` (NU1202) | EF Core-paket i version 11.x | `dotnet remove package ...`, sedan `dotnet add package ... --version 10.0.15` |
| `A network-related or instance-specific error ...` | LocalDB är inte startad eller fel servernamn | `sqllocaldb start MSSQLLocalDB`; jämför `Server=` med SQL Server Object Explorer |
| `Cannot open database "UserDatabase" requested by the login` | Databasen finns inte eller heter något annat | Kontrollera namnet i Object Explorer och `Database=` i connection string |
| `Invalid object name 'Users'` | Tabellen skapades i `master`, inte i `UserDatabase` | Ta bort den ur `master`, kör `CREATE TABLE` igen med `UserDatabase` vald |
| `There is already an object named 'Users'` | Skriptet kördes en andra gång | Kör bara de rader som behövs, eller hoppa över `CREATE TABLE` |
| `CS0246: The type or namespace name 'User' could not be found` | `namespace lab03_sql_app` kvar i `User.cs` | Ta bort `namespace` eller lägg till `using lab03_sql_app;` överst i `Program.cs` |
| `CS0246: ... 'DbContext' could not be found` | `using Microsoft.EntityFrameworkCore;` saknas eller paketen är inte installerade | Lägg till `using`; kontrollera med `dotnet list package` |
| `String or binary data would be truncated` | Namn eller lösenord längre än 50 tecken | Kontrollera längden före `SaveChanges()`, som i Steg 4 |
| `The process cannot access the file ... because it is being used` vid `dotnet build` | Programmet körs fortfarande i ett annat fönster | Stäng den körande konsolen och bygg igen |

---

## Git: vad ska in i repot

| Ska in | Ska inte in |
| --- | --- |
| `lab03-sql-app.csproj`, `*.cs` | `bin\`, `obj\`, `.vs\` |
| `sql\steg1.sql` | `*.mdf`, `*.ldf` (databasfiler) |
| Den här instruktionen och `img\` | |

Lägg till i `.gitignore`:

```gitignore
*.mdf
*.ldf
```

Har databasfilerna redan lagts till i Git (markerade med `+` i Solution Explorer):

```cmd
git restore --staged UserDatabase.mdf UserDatabase.ldf
```
