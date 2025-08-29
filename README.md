🛰 Network Complaint Management System

This project was developed during my internship at DRDO (Defence Research and Development Organisation). It is a simple web-based application designed to register, track, and resolve network-related complaints in an organized and efficient manner.

🚀 Features

User-friendly interface for logging network complaints.

Admin dashboard to view, manage, and update complaints.

Complaint status tracking (Pending, In-progress, Resolved).

Secure login system for both users and administrators.

Database integration for storing complaints and user details.

🛠 Tech Stack

Frontend: HTML, CSS, ASP.NET Web Forms

Backend: C# (.NET Framework)

Database: SQL Server

IDE/Tools: Visual Studio

Hosting/Configuration: IIS / Localhost (via Visual Studio)

Project Structure
Network_complaint-master/
├── .gitattributes
├── .gitignore
├── README.md
├── WebApplication3.sln          # Visual Studio Solution file
├── WebApplication3/             # Main application folder
│   ├── About.aspx               # About page
│   ├── admin.aspx               # Admin panel
│   ├── App_Start/               # App configuration (routes, bundles)
│   │   ├── BundleConfig.cs
│   │   ├── RouteConfig.cs
│   ├── Bundle.config
│   ├── Contact.aspx             # Contact page
│   ├── Content/                 # CSS & styling (Bootstrap etc.)
│   ├── Default.aspx             # Homepage
│   ├── Global.asax              # Application lifecycle settings
│   ├── Scripts/                 # JavaScript files
│   ├── Site.Master              # Master layout
│   ├── Site.Mobile.Master       # Mobile layout
│   ├── tech.aspx                # Technician panel
│   ├── ViewSwitcher.ascx        # Mobile/Desktop switcher
│   ├── Web.config               # App configuration (DB, Auth, etc.)
│   ├── Web.Debug.config
│   ├── Web.Release.config
│   ├── welcome.aspx             # Welcome page
│   ├── WebApplication3.csproj   # Project file

Future Enhancements

Email/SMS notifications for complaint updates.

Role-based access control with multiple admin levels.

Analytics dashboard to analyze complaint trends.

Cloud deployment (AWS).

🏆 Internship Note

This project was created as part of my Internship at DRDO, where I gained hands-on experience in understanding network complaint workflows and developing a system to simplify and streamline the entire process.
