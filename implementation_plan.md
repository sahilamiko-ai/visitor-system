# Police Visitor Management System Implementation Plan (New Features)

## Goal Description
Enhance the existing system with powerful new features: 
1. **Office Management** for Admin (CRUD offices).
2. **Dynamic Office Dropdown** in Reception visitor registration based on managed offices.
3. **Printable Visitor Receipt** (pass) showing all details plus the generated QR code.
4. **Advanced Reporting** (Excel/CSV and PDF formats) available to both Admin and Reception with different scopes and professional layouts.

## Proposed Changes

### 1. Database Model Additions (`models.py`)
- **[NEW] `Office` model**: `id`, `name`, `created_at`.
- Initialize database with default offices (Mapokezi, Traffic Office, OCS Office, Investigation Office, Records Office) if table is empty.

### 2. Office Management (Admin)
- **`routes/admin.py`**: Add `/admin/offices` for listing and managing offices (Create, Edit, Delete).
- **`templates/admin/offices_list.html`**: UI to display and manage the offices.
- **`templates/base_admin.html`**: Add "Manage Offices" link to the sidebar.

### 3. Dynamic Office Dropdown (Reception)
- **`routes/reception.py`**: Update `/visitor/register` route to pass the existing `Office` records to the template.
- **`templates/reception/register_visitor.html`**: Change `<input type="text" name="office">` to a `<select>` dropdown populated with `Office.name` records.

### 4. Printable Visitor Receipt
- **`routes/reception.py`**: Add a route `/visitor/receipt/<int:id>` to render the receipt template. This route will be triggered immediately after registering a visitor or accessible via a "Print Pass" button on the dashboard.
- **`templates/reception/receipt.html`**: Design a professional, printable receipt that includes the police logo, visitor details, system name, and the embedded QR code. Provide a `window.print()` behavior upon loading.

### 5. Advanced Reporting (PDF / Excel)
- **Dependencies**: Install `Flask-WeasyPrint` or similar for PDF generation, but since `pdfkit`/`WeasyPrint` require binary installations which might complicate Render deployment, the easiest and most robust method is to render HTML that looks exactly like a PDF report and trigger `window.print()` to save as PDF. Excel exports will use `pandas`.
- **`utils.py` / new helper**: We will create a robust Excel generator using `pandas`.
- **`routes/admin.py`**: Add multi-format export routes (`/admin/reports/excel`, `/admin/reports/pdf`). Support filtering by ranges (Daily, Weekly, Monthly, All).
- **`routes/reception.py`**: Add Reception-specific export routes (`/reception/reports/excel`, `/reception/reports/pdf`) restricted to displaying today's visitors or their registered visitors.
- **Templates**: Create a `report_template.html` that contains professional headers (Logo, "Police Visitor Management System", "Daily Report", Generation Time) designed for neat A4 PDF printing.

## Verification
- Test creating, editing, and deleting an office as Admin.
- Verify the Reception registration form loads the new office list.
- Register a visitor and verify redirect to the printable receipt page, verifying logo and QR code presence.
- Test Excel generation for both Admin (all data ranges) and Reception (daily).
- Test PDF (HTML-print) generation for both roles.
