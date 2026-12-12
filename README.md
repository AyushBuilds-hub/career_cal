# CareerCal – Placement & Internship Calendar

> A centralized platform to discover, track, and manage placement and internship opportunities.

**CareerCal** is a full-stack web application designed to help college students discover placement drives, internship opportunities, and recruitment programs from tech companies, startups, and other organizations through a centralized calendar.

Instead of searching across multiple websites, social media platforms, and college groups, students can explore opportunities in one place.

**Project Status:** 🚧 In Development

---

## 🎯 Problem Statement

Students often miss valuable internship and placement opportunities because recruitment information is scattered across multiple platforms.

CareerCal aims to solve this problem by providing a centralized platform where students can discover upcoming opportunities, check eligibility, track application deadlines, and directly apply through official registration links.

---

## ✨ Planned Features

### 1. Opportunity Calendar
- Monthly and weekly calendar views.
- Live and upcoming placement opportunities.
- Internship and full-time job listings.
- Recruitment deadlines and opening dates.

### 2. Opportunity Details
Each opportunity will contain:
- Company name.
- Job role and description.
- CTC or internship stipend.
- Job location.
- Eligible branches and graduation years.
- Application opening and closing dates.
- Direct registration link.

### 3. User Authentication
- Email-based OTP authentication.
- Secure user accounts.
- Personalized user profiles.

### 4. Personal Events
- Add personal calendar events.
- Manage individual schedules.
- Keep personal events separate from shared opportunities.

### 5. Community Submissions
- Students can submit internship and placement opportunities.
- Startup hiring opportunities can be shared.
- Submitted opportunities require administrator approval before publication.

### 6. Admin Dashboard
- Review submitted opportunities.
- Approve or reject submissions.
- Manage published opportunities.
- Maintain accurate opportunity information.

### 7. Application Tracking
- Save interesting opportunities.
- Track application status.
- Manage applied opportunities.
- Monitor upcoming deadlines.

### 8. Notifications
- Upcoming deadline reminders.
- New opportunity alerts.
- Application-related notifications.

---

## 🛠️ Technology Stack

The following technologies are planned for development:

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and layouts |
| JavaScript | Application logic |
| React.js | Component-based frontend |
| Next.js | Full-stack web framework |
| Tailwind CSS | Responsive UI styling |
| PostgreSQL | Relational database |
| Supabase | Authentication and database services |
| Git | Version control |
| GitHub | Source code management |
| Vercel | Deployment |

---

## 🏗️ Application Architecture

CareerCal will follow a client-server architecture.

```text
             STUDENT
                |
                v
        NEXT.JS FRONTEND
                |
                v
        APPLICATION LOGIC
                |
                v
          SUPABASE
                |
        +-------+-------+
        |       |       |
        v       v       v
      AUTH   DATABASE  STORAGE
        |       |
        v       v
      USERS  OPPORTUNITIES
             PERSONAL EVENTS
             APPLICATIONS
             SUBMISSIONS
                |
                v
          ADMIN APPROVAL
```

---

## 👥 User Roles

| Role | Permissions |
|---|---|
| Student | View opportunities, create personal events, submit opportunities and track applications |
| Administrator | Verify, approve, reject and manage published opportunities |
| Company Representative | Potential future role for submitting official recruitment opportunities |

Published opportunities will be protected from unauthorized modifications by ordinary users.

---

## 📂 Planned Project Structure

```text
CareerCal/
│
├── public/
│
├── src/
│   ├── app/
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   └── styles/
│
├── database/
│
├── documentation/
│
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

## 🚀 Development Roadmap

- [ ] HTML, CSS and JavaScript fundamentals
- [ ] Initial website design
- [ ] Calendar interface
- [ ] Opportunity listing and details pages
- [ ] React and Next.js integration
- [ ] Supabase database integration
- [ ] Email OTP authentication
- [ ] Personal event management
- [ ] Community opportunity submissions
- [ ] Admin approval system
- [ ] Search and filtering
- [ ] Application tracking
- [ ] Notification system
- [ ] Testing and debugging
- [ ] GitHub and Vercel deployment

---

## 🔒 Security Considerations

Security will be an important part of CareerCal.

Planned measures include:

- Secure authentication.
- Role-based access control.
- Supabase Row Level Security (RLS).
- Protected administrative operations.
- Environment variables for sensitive configuration.
- Validation of user-submitted information.

---

## 🎯 Project Goals

1. Simplify internship and placement opportunity discovery.
2. Help students avoid missing recruitment deadlines.
3. Provide opportunities from both established companies and startups.
4. Create a collaborative opportunity-sharing platform.
5. Build a practical, scalable full-stack web application.

---

## 🔮 Future Improvements

- Personalized opportunity recommendations.
- Campus ambassador program.
- Company verification system.
- Automated opportunity status updates.
- Advanced analytics dashboard.
- Browser push notifications.

---

## 👨‍💻 Development

CareerCal is being developed as a learning and portfolio project with a focus on practical full-stack development, database management, authentication, security, and software engineering principles.

**Developer:** Ayush Singh

**Project:** CareerCal

**Status:** Under Development

---

*Helping students discover opportunities before they miss them.*