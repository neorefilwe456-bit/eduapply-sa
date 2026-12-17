# EduApply SA

EduApply SA is a student application management platform developed to explore how technology can make it easier for students to find educational opportunities and manage applications.

The project brings together student accounts, institution and bursary information, application management and document handling.

## Technologies Used

- Next.js 14
- React
- TypeScript
- Tailwind CSS
- Supabase
- PostgreSQL

## Project Features

The source code includes the following areas:

- Student registration and authentication
- Student dashboard
- Institution and bursary listings
- Student application management
- Document upload and review
- Administrative dashboard
- CV builder

Some features were developed as part of the project, while others remain incomplete or require further testing.

## Project Structure

```text
eduapply-sa/
├── src/
│   ├── app/
│   ├── components/
│   └── lib/
├── supabase/
│   └── migrations/
├── public/
├── package.json
└── README.md
```

## Getting Started

### Requirements

- Node.js
- npm
- A Supabase account

### Installation

1. Clone the repository:

```bash
git clone https://github.com/neorefilwe456-bit/eduapply-sa.git
```

2. Open the project directory:

```bash
cd eduapply-sa
```

3. Install the dependencies:

```bash
npm install
```

4. Create a `.env.local` file using `.env.local.example` as a reference.

5. Add the required Supabase project URL and public key.

6. Configure the database using the SQL migration files in `supabase/migrations/`.

7. Start the development server:

```bash
npm run dev
```

8. Open `http://localhost:3000` in your browser.

## Database

The project uses Supabase and PostgreSQL for authentication and data storage.

Database migrations are located in:

```text
supabase/migrations/
```

These files contain the database schema, security policies and storage configuration.

## Project Status

Development has been paused. The repository is retained as a record of the project, its source code and the technologies used.

The application is not currently maintained as a live service.

## Learning Areas

This project provided practical exposure to:

- Full-stack web development
- Database design
- Authentication and user management
- Role-based access control
- File storage
- Building user interfaces
- Working with a relational database
