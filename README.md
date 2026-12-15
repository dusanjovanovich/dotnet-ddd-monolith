# DDD monolith: medical scheduling

English | [Srpski](README.sr.md)

An ASP.NET Core Web API built with domain-driven design (DDD). It manages doctors, patients, treatment rooms and treatment machines, and schedules consultations between them while enforcing a set of domain rules: a COVID-19 patient can only see a pulmonologist, a room needs a machine for COVID-19 cases, and so on. The point of the project, built in 2021, was to practice keeping all business logic inside a separate domain layer, using commands, events and repositories.

![Swagger UI of the API](docs/images/user_interface.png)

## DDD in a few words

Domain-driven design is a way of keeping complex business software manageable by modeling the code on the business domain itself. The terms used in this project:

- **Domain model.** The knowledge, rules and data that come from the problem being solved.
- **Bounded context.** The boundary inside which a particular model applies. Here the whole app is one context: medical scheduling.
- **Ubiquitous language.** Developers and domain experts use the same terms, and the code uses them too (`ReserveDoctorCommand`, `TreatmentRoomEquippedWithMachineEvent`).
- **Entities** have an identity and behavior. **Value objects** only have attributes.
- **Aggregates** are groups of objects that change together as one unit, through a single root.
- **Domain services** hold domain logic that doesn't belong to a single entity. **Application services** sit above the domain and only coordinate work. They contain no business rules.
- **Repositories** hide data access, so the domain model doesn't depend on the database.

## Architecture

```
 DDDMedical.API                 controllers, Swagger, migrations
       |
       v
 DDDMedical.Application         application services, view models,
       |                        AutoMapper profiles
       v
 DDDMedical.Domain              commands + handlers, events +
       |                        handlers, models, repository
       |                        interfaces, validation
       v
 DDDMedical.Domain.Core         base types: Entity, Command,
                                Event, mediator interface
       ^
       |
 DDDMedical.Infrastructure.Data EF Core contexts, repositories,
                                event store (SQL Server)
```

![Layered architecture](docs/images/architecture.png)

Controllers only call application services. A service maps the request to a command and sends it through MediatR. The command's handler checks the domain rules against the repositories, makes the change, and raises domain events. Aggregates are changed only through those events, and every side effect is explicit.

```
 POST /consultation-management
        |
        v
 ConsultationService.Register()
        |  map view model -> RegisterConsultationCommand
        v
 mediator.SendCommand()
        |
        v
 RegisterConsultationCommandHandler
        |  valid? (FluentValidation)            -- no --> notification
        |  doctor free at that time?            -- no --> notification
        |  add consultation, commit
        v
 raise ConsultationRegisteredEvent
 send  ReserveDoctorCommand
 send  ReserveTreatmentRoomCommand
```

GET requests skip the commands and read directly through the repositories.

![Request flow](docs/images/flow.png)

## Domain

### Entities

| Entity | Attributes | Types |
|---|---|---|
| `Doctor` | `Id`, `Name`, `Email`, `Reservations` (booked dates) | `Pulmonologist`, `GeneralPractitioner` |
| `Patient` | `Id`, `Name`, `Email`, `RegistrationDate`, `PatientType` | `Covid19Patient`, `FluPatient` |
| `Consultation` | `Id`, `DoctorId`, `PatientId`, `TreatmentRoomId`, `RegistrationDate`, `ConsultationDate` | |
| `TreatmentRoom` | `Id`, `Name`, `TreatmentMachineId` | |
| `TreatmentMachine` | `Id`, `Name`, `TreatmentMachineType` | `Advanced`, `Simple` |

Every entity inherits from `EntityAudit`, which adds `CreatedAt`, `UpdatedAt`, `CreatedBy` and `UpdatedBy`. The generic repository is built on that base class.

### Domain rules

1. A consultation lasts one day, so a doctor can have at most one consultation per day.
2. `Covid19Patient` patients can only be assigned to a `Pulmonologist`, and flu patients to a `GeneralPractitioner`.
3. A treatment room has at most one machine.
4. A consultation for a `Covid19Patient` needs a room with a machine.
5. All attributes are required when a doctor, patient, room or machine is added.
6. A doctor can't be removed while they have future consultations.
7. A room or machine can't be removed while it has future reservations.
8. Doctors must have unique email addresses.
9. Patients must have unique email addresses.
10. Rooms and machines must have unique names.

### Repositories

Every repository implements the same generic interface, and the aggregate-specific ones add the queries that the domain rules need:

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

### Commands and events

| Aggregate | Commands | Events |
|---|---|---|
| Doctor | `RegisterDoctor`, `RemoveDoctor`, `ReserveDoctor` | `DoctorRegistered`, `DoctorRemoved`, `DoctorReserved` |
| Patient | `RegisterCovidPatient`, `RegisterFluPatient`, `RemovePatient` | `PatientCovidRegistered`, `PatientFluRegistered`, `PatientRemoved` |
| Consultation | `RegisterConsultation` | `ConsultationRegistered` |
| Treatment room | `RegisterTreatmentRoom`, `RemoveTreatmentRoom`, `ReserveTreatmentRoom`, `EquipTreatmentRoomWithMachine` | `TreatmentRoomRegistered`, `TreatmentRoomRemoved`, `TreatmentRoomReserved`, `TreatmentRoomEquippedWithMachine` |
| Treatment machine | `RegisterAdvancedTreatmentMachine`, `RegisterSimpleTreatmentMachine` | `TreatmentMachineAdvancedRegistered`, `TreatmentMachineSimpleRegistered` |

The full class names end in `Command` and `Event`. Events only touch their own aggregate. A doctor event never changes a room, for example. When a step affects another aggregate, the handler sends a separate command for it, as `RegisterConsultation` does above.

This is the consultation handler, trimmed:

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

### Persistence

SQL Server with EF Core, through two contexts: `ApplicationDbContext` for the entities, and `EventStoreSqlContext`, which stores every domain event. The migrations live in `DDDMedical.API`, which is set as the `MigrationsAssembly`.

## Tech stack

.NET 5, ASP.NET Core, MediatR, FluentValidation, AutoMapper, Entity Framework Core, SQL Server, Swagger.

## Running

Start SQL Server, for example in Docker:

```bash
docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=yourStrong(!)Password" \
  -p 1433:1433 -d mcr.microsoft.com/mssql/server:2019-latest
```

The connection string in `DDDMedical.API/appsettings.Development.json` matches those settings. Then apply the migrations and run the API:

```bash
cd DDDMedical/DDDMedical.API
dotnet ef database update --context ApplicationDbContext
dotnet ef database update --context EventStoreSqlContext
dotnet run
```

Swagger UI is served by the API (by default at `http://localhost:5000/swagger`).

## License

MIT, see [LICENSE](LICENSE).
