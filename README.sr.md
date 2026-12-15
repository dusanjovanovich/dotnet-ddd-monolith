# DDD monolit: zakazivanje medicinskih konsultacija

[English](README.md) | Srpski

ASP.NET Core Web API izrađen po principima domenski vođenog dizajna (DDD). Sistem upravlja lekarima, pacijentima, sobama i mašinama za lečenje i zakazuje konsultacije između njih, uz poštovanje pravila domena: pacijent sa COVID-19 može da ide samo kod pulmologa, soba za takve pacijente mora da ima mašinu i tako dalje. Projekat je nastao 2021. godine sa ciljem da se sva poslovna logika drži u zasebnom sloju domena, kroz komande, događaje i repozitorijume.

![Swagger interfejs API-ja](docs/images/user_interface.png)

## Ukratko o DDD-u

Domenski vođen dizajn je pristup koji smanjuje složenost poslovnog softvera tako što kod modeluje prema samom poslovnom domenu. Termini koji se koriste u ovom projektu:

- **Model domena.** Znanje, pravila i podaci koji proističu iz problema koji se rešava.
- **Ograničeni kontekst** (bounded context). Granica unutar koje važi određeni model. Ovde je cela aplikacija jedan kontekst: zakazivanje medicinskih konsultacija.
- **Sveprisutni jezik** (ubiquitous language). Programeri i eksperti domena koriste iste termine, a isti termini se koriste i u kodu (`ReserveDoctorCommand`, `TreatmentRoomEquippedWithMachineEvent`).
- **Entiteti** imaju identitet i ponašanje. **Objekti vrednosti** imaju samo atribute.
- **Agregati** su grupe objekata koje se menjaju zajedno, kao jedna celina, preko jednog korena.
- **Servisi domena** sadrže logiku domena koja ne pripada jednom entitetu. **Servisi aplikacije** su iznad domena i samo koordinišu rad, bez poslovnih pravila.
- **Repozitorijumi** skrivaju pristup podacima, pa model domena ne zavisi od baze.

## Arhitektura

```
 DDDMedical.API                 kontroleri, Swagger, migracije
       |
       v
 DDDMedical.Application         servisi aplikacije, view modeli,
       |                        AutoMapper profili
       v
 DDDMedical.Domain              komande + handleri, događaji +
       |                        handleri, modeli, interfejsi
       |                        repozitorijuma, validacija
       v
 DDDMedical.Domain.Core         osnovni tipovi: Entity, Command,
                                Event, interfejs medijatora
       ^
       |
 DDDMedical.Infrastructure.Data EF Core konteksti, repozitorijumi,
                                skladište događaja (SQL Server)
```

![Slojevita arhitektura](docs/images/architecture.png)

Kontroleri pozivaju samo servise aplikacije. Servis zahtev pretvara u komandu i šalje je kroz MediatR. Handler komande proverava pravila domena preko repozitorijuma, primenjuje promenu i objavljuje događaje domena. Agregati se menjaju isključivo kroz te događaje, pa je svaki bočni efekat eksplicitan.

```
 POST /consultation-management
        |
        v
 ConsultationService.Register()
        |  view model -> RegisterConsultationCommand
        v
 mediator.SendCommand()
        |
        v
 RegisterConsultationCommandHandler
        |  ispravna? (FluentValidation)      -- ne --> obaveštenje
        |  lekar slobodan u tom terminu?     -- ne --> obaveštenje
        |  dodaj konsultaciju, commit
        v
 objavi  ConsultationRegisteredEvent
 pošalji ReserveDoctorCommand
 pošalji ReserveTreatmentRoomCommand
```

`GET` zahtevi preskaču komande i čitaju podatke direktno preko repozitorijuma.

![Tok obrade zahteva](docs/images/flow.png)

## Domen

### Entiteti

| Entitet | Atributi | Tipovi |
|---|---|---|
| `Doctor` | `Id`, `Name`, `Email`, `Reservations` (zauzeti datumi) | `Pulmonologist`, `GeneralPractitioner` |
| `Patient` | `Id`, `Name`, `Email`, `RegistrationDate`, `PatientType` | `Covid19Patient`, `FluPatient` |
| `Consultation` | `Id`, `DoctorId`, `PatientId`, `TreatmentRoomId`, `RegistrationDate`, `ConsultationDate` | |
| `TreatmentRoom` | `Id`, `Name`, `TreatmentMachineId` | |
| `TreatmentMachine` | `Id`, `Name`, `TreatmentMachineType` | `Advanced`, `Simple` |

Svi entiteti nasleđuju klasu `EntityAudit`, koja dodaje `CreatedAt`, `UpdatedAt`, `CreatedBy` i `UpdatedBy`. Na toj osnovnoj klasi je izgrađen generički repozitorijum.

### Pravila domena

1. Konsultacija traje jedan dan, pa lekar može da ima najviše jednu konsultaciju dnevno.
2. Pacijenti tipa `Covid19Patient` mogu biti dodeljeni samo lekaru tipa `Pulmonologist`, a pacijenti sa gripom lekaru tipa `GeneralPractitioner`.
3. Soba za lečenje ima najviše jednu mašinu.
4. Za konsultaciju sa pacijentom tipa `Covid19Patient` soba mora da ima mašinu.
5. Prilikom dodavanja lekara, pacijenta, sobe ili mašine svi atributi su obavezni.
6. Lekar ne može biti obrisan dok ima zakazane konsultacije u budućnosti.
7. Soba ili mašina ne može biti obrisana dok ima rezervacije u budućnosti.
8. Lekari moraju imati jedinstvene e-mail adrese.
9. Pacijenti moraju imati jedinstvene e-mail adrese.
10. Sobe i mašine moraju imati jedinstvena imena.

### Repozitorijumi

Svi repozitorijumi implementiraju isti generički interfejs, a repozitorijumi pojedinačnih agregata dodaju upite koji su potrebni za pravila domena:

```csharp
public interface IRepository<TEntity> : IDisposable where TEntity : class
{
    void Add(TEntity obj);
    TEntity GetById(Guid id);
    IQueryable<TEntity> GetAll();
    IQueryable<TEntity> GetAll(ISpecification<TEntity> specification);
    IQueryable<TEntity> GetAllSoftDeleted();
    void Update(TEntity obj);
    void Remove(Guid id);
    int SaveChanges();
}

public interface IDoctorRepository : IRepository<Doctor>
{
    Doctor GetByEmail(string email);
    bool IsDoctorReservedByHour(Guid doctorId, DateTime reservationDate);
    bool IsDoctorPulmonologist(Guid doctorId);
    bool IsDoctorGeneralPractitioner(Guid doctorId);
    bool isDoctorReservedInTheFuture(Guid doctorId);
}
```

### Komande i događaji

| Agregat | Komande | Događaji |
|---|---|---|
| Lekar | `RegisterDoctor`, `RemoveDoctor`, `ReserveDoctor` | `DoctorRegistered`, `DoctorRemoved`, `DoctorReserved` |
| Pacijent | `RegisterCovidPatient`, `RegisterFluPatient`, `RemovePatient` | `PatientCovidRegistered`, `PatientFluRegistered`, `PatientRemoved` |
| Konsultacija | `RegisterConsultation` | `ConsultationRegistered` |
| Soba za lečenje | `RegisterTreatmentRoom`, `RemoveTreatmentRoom`, `ReserveTreatmentRoom`, `EquipTreatmentRoomWithMachine` | `TreatmentRoomRegistered`, `TreatmentRoomRemoved`, `TreatmentRoomReserved`, `TreatmentRoomEquippedWithMachine` |
| Mašina za lečenje | `RegisterAdvancedTreatmentMachine`, `RegisterSimpleTreatmentMachine` | `TreatmentMachineAdvancedRegistered`, `TreatmentMachineSimpleRegistered` |

Puna imena klasa se završavaju sa `Command` i `Event`. Događaji utiču samo na sopstveni agregat. Događaj lekara, na primer, nikada ne menja sobu. Kada korak utiče na drugi agregat, handler za njega šalje zasebnu komandu, kao što `RegisterConsultation` radi u primeru iznad.

Ovo je skraćeni handler za zakazivanje konsultacije:

```csharp
public Task<bool> Handle(RegisterConsultationCommand request, CancellationToken ct)
{
    if (!request.IsValid()) { NotifyValidationErrors(request); return Task.FromResult(false); }

    var consultation = new Consultation(Guid.NewGuid(), request.DoctorId, request.PatientId,
        request.TreatmentRoomId, request.RegistrationDate, request.ConsultationDate);
    var treatmentRoom = _treatmentRoomRepository.GetById(request.TreatmentRoomId);

    if (_doctorRepository.IsDoctorReservedByHour(request.DoctorId, request.ConsultationDate))
    {
        _mediator.RaiseEvent(new DomainNotification(request.MessageType, "Doctor's timetable is already taken."));
        return Task.FromResult(false);
    }

    _consultationRepository.Add(consultation);
    if (!Commit()) return Task.FromResult(true);

    _mediator.RaiseEvent(new ConsultationRegisteredEvent(/* ... */));
    _mediator.SendCommand(new ReserveDoctorCommand(consultation.DoctorId, consultation.ConsultationDate, consultation.Id));
    _mediator.SendCommand(new ReserveTreatmentRoomCommand(consultation.TreatmentRoomId,
        consultation.ConsultationDate, treatmentRoom.TreatmentMachineId));
    return Task.FromResult(true);
}
```

### Perzistencija

SQL Server sa EF Core-om, kroz dva konteksta: `ApplicationDbContext` za entitete i `EventStoreSqlContext`, koji čuva sve događaje domena. Migracije se nalaze u projektu `DDDMedical.API`, koji je podešen kao `MigrationsAssembly`.

## Tehnologije

.NET 5, ASP.NET Core, MediatR, FluentValidation, AutoMapper, Entity Framework Core, SQL Server, Swagger.

## Pokretanje

Pokrenite SQL Server, na primer u Docker-u:

```bash
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=yourStrong(!)Password" \
  -p 1433:1433 -d mcr.microsoft.com/mssql/server:2019-latest
```

String konekcije u `DDDMedical.API/appsettings.Development.json` odgovara ovim podešavanjima. Zatim primenite migracije i pokrenite API:

```bash
cd DDDMedical/DDDMedical.API
dotnet ef database update --context ApplicationDbContext
dotnet ef database update --context EventStoreSqlContext
dotnet run
```

Swagger interfejs je dostupan preko API-ja (podrazumevano na `http://localhost:5000/swagger`).

## Licenca

MIT, pogledajte [LICENSE](LICENSE).
