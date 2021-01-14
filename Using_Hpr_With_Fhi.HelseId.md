## Bruk av Fhi.HelseId for å trekke ut godkjenninger fra Hpr registeret

Fhi.HelseId komponenten anvender Hpr registeret som del av sin autorisasjonsflyt.  Dette betyr at den har en etablert forbindelse med Hpr registeret, og man kan anvende dette for å trekke ut annen relevant informasjon.

Fhi.HelseId eksponerer fra version 2.3.1 en metode i HprService som henter ut en liste av godkjente og gyldige kategorier for en gitt person. Disse kategoriene er begrenset til det applikasjonen har konfigurert som aktuelle kategorier og dermed autorisert brukeren for.  

Eksempelkode for å trekke ut denne informasjonen:
```cs
    public class Whatever
    {
        private readonly ICurrentUser currentUser;
        private readonly IHprService hprService;

        public Whatever(ICurrentUser currentUser, IHprFactory hprFactory)
        {
            this.currentUser = currentUser;
            hprService = hprFactory.CreateHprService();
        }

        public async Task<HtmlString> HprGodkjenninger()
        {
            var godkjenningsListe = await hprService.HentGodkjenninger(currentUser.HprNummer);
            var beskrivelsesListe = godkjenningsListe.Select(o => o.Description);
            var godkjenningSomString = string.Join(' ', beskrivelsesListe);
            return new HtmlString(godkjenningSomString);
        }
    }
```
Den godkjenningslisten man får tilbake inneholder både kode og beskrivelse. 

Man må sette opp HprFactory som en dependency injection klasse i Startup.cs, så på et dertil egnet sted i `ConfigureServices` metoden :
```cs
    services.AddScoped<IHprFactory, HprFactory>();
```

### Bruk med samtlige kategorier

Dersom man ønsker å få ut samtlige godkjente kategorier på en person, uavhengig av hva som applikasjonen aksepterer for autorisasjon, må disse legges til, og det gjør man enklest som vist under:

Man endrer linje 17 ovenfor til:

```cs
        hprService = hprFactory.CreateHprService().LeggTilAlleKategorier();
```

