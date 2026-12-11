# Student Portal

The React app reads and updates student records through a Node.js API backed by MySQL or MariaDB.

## Run with Laragon

1. Start Laragon and make sure MySQL is running.
2. In phpMyAdmin, select the database containing your student table. The API defaults to `student_portal_db` and `students`.
3. Copy `.env.example` to `.env` if you do not already have a `.env`. Set `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, and `DB_TABLE` to match Laragon and your table. The default local Laragon setup uses `127.0.0.1`, port `3306`, and user `root`.
4. Run `npm.cmd run dev`. This starts both the API and frontend; keep the terminal open and open the Vite URL it prints.

The existing table must contain `id`, `student_name`, `student_id`, `course`, `year_level`, `section`, `email`, and `is_deleted` columns. If you need a new compatible table, run [`database/schema.sql`](./database/schema.sql) in phpMyAdmin. It will not replace an existing table.

Keep `.env` private; it is ignored by Git. The Vite proxy in `vite.config.ts` is for local development only.

## Deploy

Build the frontend with `npm.cmd run build` and serve the generated `dist` folder with your web server. Run the Node.js API as a persistent service and configure the web server to forward `/api` requests to it. Set database credentials only in the API's server-side environment. Do not expose them in frontend variables or public files.

Limit database access to the API host, use a dedicated database user with only the permissions the app needs, and keep regular database backups.
