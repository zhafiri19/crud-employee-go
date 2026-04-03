# Employee CRUD Application with Go

A simple web-based CRUD (Create, Read, Update, Delete) application for managing employee data built with Go and Bootstrap.

## Features

- ✅ **Create** - Add new employees with name, NPWP, and address
- ✅ **Read** - View list of all employees
- ✅ **Update** - Edit existing employee information
- ✅ **Delete** - Remove employees from the system
- 🎨 **Responsive Design** - Mobile-friendly Bootstrap 5 UI
- 📝 **Simple Interface** - Clean and intuitive user experience

## Tech Stack

- **Backend**: Go (Golang)
- **Frontend**: HTML5 with Bootstrap 5
- **Icons**: Bootstrap Icons
- **Styling**: Bootstrap CSS framework

## Project Structure

```
crud-employee-go/
├── views/
│   ├── index.html      # Employee list page
│   ├── create.html     # Create new employee form
│   └── update.html     # Edit employee form
├── main.go           # Main application entry point
├── go.mod           # Go module file
└── README.md        # This file
```

## Installation

### Prerequisites
- Go 1.19 or higher
- Modern web browser

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/crud-employee-go.git
   cd crud-employee-go
   ```

2. **Install dependencies**
   ```bash
   go mod tidy
   ```

3. **Run the application**
   ```bash
   go run main.go
   ```

4. **Access the application**
   Open your web browser and navigate to `http://localhost:8080`

## Usage

### Adding a New Employee
1. Click the "Add Employee" button on the main page
2. Fill in the required fields:
   - **Name**: Full name of the employee
   - **NPWP**: Tax identification number (format: XX.XXX.XXX.X-XXX.XXX.XXX)
   - **Address**: Complete residential address
3. Click "Save Employee"

### Viewing Employees
- The main page displays all employees in a table format
- Each employee shows their name, NPWP, and address

### Editing Employee Information
1. Click the pencil icon (✏️) next to the employee you want to edit
2. Modify the desired fields
3. Click "Save Employee" to update the information

### Deleting an Employee
1. Click the trash icon (🗑️) next to the employee you want to delete
2. Confirm the deletion when prompted

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/employee` | Display list of all employees |
| GET | `/employee/create` | Show create employee form |
| POST | `/employee/create` | Process new employee creation |
| GET | `/employee/update?id={id}` | Show edit form for specific employee |
| POST | `/employee/update?id={id}` | Process employee update |
| GET | `/employee/delete?id={id}` | Delete specific employee |

## Data Model

Each employee contains the following fields:

```go
type Employee struct {
    ID      int    `json:"id"`
    Name    string `json:"name"`
    NPWP    string `json:"npwp"`
    Address string `json:"address"`
}
```

## Screenshots

### Employee List
- Clean table view with all employee data
- Action buttons for edit and delete operations
- Responsive design for mobile devices

### Create/Edit Form
- Simple form with validation
- Bootstrap-styled input fields
- Navigation buttons for better UX

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Future Enhancements

- [ ] Add search functionality
- [ ] Implement pagination for large datasets
- [ ] Add data validation on the backend
- [ ] Implement user authentication
- [ ] Add export functionality (CSV/PDF)
- [ ] Include employee photo upload
- [ ] Add database persistence (SQLite/PostgreSQL)

## Troubleshooting

### Common Issues

1. **Port already in use**
   - Change the port in `main.go` or stop the conflicting service

2. **Template not found errors**
   - Ensure all HTML files are in the `views/` directory
   - Check file permissions

3. **CSS/JS not loading**
   - Verify internet connection for CDN resources
   - Check Bootstrap CDN links in HTML files

## Support

If you encounter any issues or have questions, please:
1. Check the [Issues](https://github.com/yourusername/crud-employee-go/issues) page
2. Create a new issue with detailed information
3. Include error messages and steps to reproduce

---

**Built with ❤️ using Go and Bootstrap**
