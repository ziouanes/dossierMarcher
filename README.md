# Dossier Marché (Public Procurement File Tracking)

A Windows desktop application for following public procurement files (marchés publics) from the initial study to final acceptance. Each file goes through a sequence of steps (study, publication, bid opening, approval, guarantee, service orders, provisional and final acceptance), and the application keeps track of dates, deadlines and the remaining execution time. The interface is in French and built with DevExpress WinForms.

## Features

- **Study (Etude)**: create, edit, cancel, validate and archive studies with subject, estimate, amount, date sent to the treasury, execution time, locality, contract type, nature and FDR flag
- **Publication**: record the open call for tenders (A.O.O. number) with newspaper, portal, convocation and opening dates; edit, validate or cancel it
- **Opening (Ouverture)**: record the awarded bidder (attributaire), amount, contract number, visa and approval dates, execution time, final guarantee and its return, and the notification date
- **Validation steps**: validate the approval, confirm the guarantee (caution) and validate the service order, each with its date
- **Service orders**: create the start order, then follow stop and resume orders, provisional and final acceptance; the remaining execution time is computed by the `dbo.suivi_delai` stored procedure
- **Progress view**: a step progress bar shows where a file stands among the eight steps
- **Printable report** (DevExpress XtraReports) of a file's status: public entity, subject, A.O.O. number, estimate, procedure type, service orders, initial and remaining time
- **Situation plan**: an embedded spreadsheet based on `Document/situation.xlsx`, filled from the database
- **Calendar**: a DevExpress Scheduler whose appointments and resources are stored in SQL Server (Google Calendar sync code is included but currently disabled)
- Deadlines refreshed through the `dbo.p1_cursor` stored procedure, splash screen and toast notifications

## Tech Stack

- C# / .NET Framework 4.6.1 (Windows Forms)
- DevExpress WinForms 20.1 (Ribbon, Grid, Layout, Editors, Scheduler, Spreadsheet, XtraReports, Step Progress Bar)
- Dapper and ADO.NET (`System.Data.SqlClient`), typed DataSet for the scheduler
- Microsoft SQL Server (tables and stored procedures)
- Google APIs client libraries (Calendar v3)

## Project Structure

```
dossierMarcher.sln
DXApplication2/                 # Main application
├── Program.cs                  # Entry point and database connection
├── Form1.cs                    # Main window: grids for each step, ribbon actions
├── Etude.cs                    # Study form
├── publication.cs              # Publication form
├── overt.cs                    # Bid opening / award form
├── Valide_approbation.cs       # Approval validation
├── valide caution.cs           # Guarantee confirmation
├── openOrderService.cs         # Start service order
├── suivi_des_order.cs          # Service order follow-up (stop, resume, acceptance)
├── change Operation.cs         # Change a file's operation
├── report.cs, ReportEtat.cs, form_report.cs   # Progress view and printable report
├── situation.cs                # Situation plan spreadsheet
├── calendrier.cs               # Calendar
├── Document/situation.xlsx     # Situation plan template
└── ClassEtude.cs, Class_publication.cs, ClassSIMPLE_overture.cs, class_EtatOrder.cs, class_reportData.cs
DXApplication1/, dossierMarcher/  # Initial template projects
```

## Getting Started

### Prerequisites

- Windows with Visual Studio
- .NET Framework 4.6.1
- DevExpress WinForms 20.1 (licensed)
- Microsoft SQL Server with the `dossierMarcher` database (tables such as `etude`, `publication`, `SIMPLE_overture`, `order_service`, `Etat_order`, `Appointments`, `Resources` and the `suivi_delai` and `p1_cursor` stored procedures). The database script is not included in this repository.

### Build and run

1. Open `dossierMarcher.sln` in Visual Studio.
2. Restore the NuGet packages (Dapper, Google APIs).
3. In `DXApplication2`, copy `DXApplication2/connectionStrings.example.config` to `DXApplication2/connectionStrings.config` and put your own SQL Server server, database and credentials in it. `connectionStrings.config` is ignored by git, so the password stays on your machine. The Google Calendar scheduler also needs your own OAuth client file: save it as `DXApplication2/credentials.json` (see `credentials.example.json`); it is ignored by git as well.
4. Build and run the `DXApplication2` project.

## Usage

1. Create a new study from the **Etude** button.
2. Once validated, add its **Publication**, then the **Ouverture** with the awarded bidder.
3. Use the right-click menus in the grids to validate the approval, confirm the guarantee and validate the service order.
4. Open **Suivi Order de Service** to record stop and resume orders and the acceptance steps; the remaining time is updated automatically.
5. Use **Imprimer Report**, **Plan de Situation** and **Calendrier** for reports, the situation spreadsheet and the calendar.
