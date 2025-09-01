# attendace-system
collaborated with backend developers to build a system to track attendance records for casestudy: RECTEM 

Because of file size limits, the full project files are available via this external link:

👉 [Download Project Files (Google Drive)]([https://drive.google.com/your-file-link-here](https://drive.google.com/file/d/1Kq7F_jaDN0kTlcMYxsvyfgmmzRE2cY4F/view?usp=sharing))

## Features
- Student Management
Add, edit, and remove student records.
Each student has a unique profile with name, matric/ID number, department, and contact info.

-Class & Course Management
Create and manage courses, subjects, and class groups.
Assign students to specific courses.

-Real-Time Reporting
Generate detailed attendance reports by student, class, or date.
Export reports to PDF/Excel for easy record-keeping.

## How to Run
1. Download the project files from the link above.
2. Extract the ZIP.
3. Follow the setup instructions below.

4. git clone https://github.com/tfortofunmi/attendance-system.git
cd attendance-system
Install dependencies with Composer:


Copy code
composer install
Create an environment file :


Copy code
cp .env.example .env




bash
Copy code
php artisan db:seed
Start the development server:

bash
Copy code
php artisan serve
The application will be available at 👉 http://localhost:5000.
