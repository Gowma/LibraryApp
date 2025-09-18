# Library App

## Description
The Library App is a console-based application designed to manage library operations such as patron management, book loans, and membership handling. It follows a clean architecture pattern, separating concerns into core, infrastructure, and presentation layers.

## Project Structure
- **AZ2007LabAppM2.sln**: Solution file for the project.
- **AccelerateDevGHCopilot/**
  - **src/**
    - **Library.ApplicationCore/**: Contains core application logic.
      - `Library.ApplicationCore.csproj`
      - `Entities/`: Domain entities such as `Patron`, `Loan`, and `Book`.
      - `Enums/`: Enumerations used across the application.
      - `Interfaces/`: Interfaces for repositories and services.
      - `Services/`: Core services like `LoanService` and `PatronService`.
    - **Library.Console/**: Console application for user interaction.
      - `Library.Console.csproj`
      - `Program.cs`: Entry point of the application.
      - `ConsoleApp.cs`: Main application logic for managing states and user input.
      - `CommonActions.cs`: Defines common user actions.
      - `ConsoleState.cs`: Enum for application states.
      - `appSettings.json`: Configuration file.
      - `Json/`: Contains sample JSON data files.
    - **Library.Infrastructure/**: Handles data persistence and external integrations.
      - `Library.Infrastructure.csproj`
      - `Data/`: JSON-based repositories and data management classes.
  - **tests/**
    - **UnitTests/**: Contains unit tests for the application.
      - `UnitTests.csproj`
      - `LoanFactory.cs`: Test utilities for creating loan objects.

## Key Classes and Interfaces
- **Core Layer**:
  - `Patron`: Represents a library patron.
  - `Loan`: Represents a book loan.
  - `ILoanService`: Interface for loan-related operations.
  - `IPatronService`: Interface for patron-related operations.
- **Infrastructure Layer**:
  - `JsonData`: Manages data loading and saving from JSON files.
  - `JsonPatronRepository`: Implements `IPatronRepository` for patron data.
  - `JsonLoanRepository`: Implements `ILoanRepository` for loan data.
- **Console Layer**:
  - `ConsoleApp`: Main class for managing application states and user interactions.
  - `Program`: Entry point that sets up dependency injection and starts the app.

## Usage
1. **Build the Project**:
   Run the following command in the root directory:
   ```sh
   dotnet build