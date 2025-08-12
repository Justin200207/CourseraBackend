# User Management API

This project is a simple ASP.NET Core Web API for managing users. It provides endpoints for creating, retrieving, updating, and deleting user information.

## Project Structure

- **Controllers**: Contains the `UsersController` which handles HTTP requests related to user management.
- **Models**: Contains the `User` model that defines the properties of a user.
- **Services**: Contains the `UserService` which encapsulates the business logic for user management.
- **Program.cs**: The entry point of the application that configures and runs the web host.
- **Startup.cs**: Configures services and the app's request pipeline.
- **UserManagementAPI.csproj**: The project file that contains information about the project, including dependencies and build settings.

## Setup Instructions

1. Clone the repository or download the project files.
2. Open the project in your preferred IDE.
3. Restore the project dependencies by running:
   ```
   dotnet restore
   ```
4. Run the application using:
   ```
   dotnet run
   ```
5. The API will be available at `http://localhost:5000` by default.

## Usage

The API provides the following endpoints:

- `GET /api/users/{id}`: Retrieve a user by ID.
- `POST /api/users`: Create a new user.
- `PUT /api/users/{id}`: Update an existing user.
- `DELETE /api/users/{id}`: Delete a user by ID.

## Contributing

Contributions are welcome! Please feel free to submit a pull request or open an issue for any enhancements or bug fixes.