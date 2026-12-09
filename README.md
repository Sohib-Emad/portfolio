# Sohib Emad

Mobile developer. I build Flutter apps end to end: the screens, the state management, the local database and sync, and the release on Google Play. I'm a founder at Plexativa, a small software studio I run with a partner.

Most of my work is client or product code and stays private, so this repo is what I can show: what each project does, and screenshots of the running apps. No source code here.

- LinkedIn: https://www.linkedin.com/in/sohib-emad-3ba11a285
- Google Play: https://play.google.com/store/apps/details?id=com.dedlines.app

## Work

Junior Flutter developer at Buildyounique (remote) for about a year, on a hospital management app: the UI, API integration with Dio, clean architecture, testing, and shipping releases. Since then I've been freelancing and building my own products.

## Projects

### Fakarni (فكرني): reminders and deadlines for students

A Flutter app on Google Play. Tasks and deadlines with reminders before each one, a calendar of what's coming, study groups where classmates share deadlines and talk in a group chat, tasks organised by course, and adding a task by voice. Everything is stored on the phone, so it works with no connection.

Flutter, Riverpod, Freezed, encrypted Hive.

![Fakarni features](https://github.com/user-attachments/assets/cfd8f252-0d39-4eef-bacd-02304f52bec2)

![Fakarni reminders](https://github.com/user-attachments/assets/746a59f5-cc1d-4ff7-98fa-d0dff49c489f)

On Google Play: https://play.google.com/store/apps/details?id=com.dedlines.app

### Durusi (دروسي): a teacher platform with a web dashboard, a teacher app, and a student and parent app

A platform for private tutors and small tutoring centers, on a Supabase backend. One database, three clients.

- The web dashboard is where the teacher runs the day: groups with seat counts, attendance sessions, monthly fees and exemptions, exams, homework, messages.
- The teacher app records attendance by scanning the student's QR code in a session, and follows each group's students, fees and exams.
- The student and parent app shows grades, attendance and fees, and the student takes the exam from the phone.

The exam builder in the dashboard publishes straight to the student app: a teacher writes a question with its choices and the correct answer, or pastes the whole exam text, and it goes out to the group.

Source is private. These are screens from the running web dashboard, in Arabic and English, then the teacher app, the student app and the parent app. Names of students and teachers are masked or left out.

Teacher dashboard:

![Teacher dashboard sign-in, Arabic](https://github.com/user-attachments/assets/8b6e9fbb-be09-4e8c-bd40-e0b45ef2ceaf)

![Teacher dashboard sign-in, English](https://github.com/user-attachments/assets/89309045-f5f6-4a13-8965-2235df0bd033)

![Groups screen](https://github.com/user-attachments/assets/e64f57bf-b39a-450e-900b-7564a24c830b)

![Exams screen](https://github.com/user-attachments/assets/fe53c5c6-cfed-45ed-9e85-05978df856e1)

![Exam builder](https://github.com/user-attachments/assets/d551ec53-00b0-4e75-b43c-33a4966f5ae2)

Teacher app:

![Teacher app: groups with seats and monthly fee](https://github.com/user-attachments/assets/e21272cc-7084-4d6a-b869-f07c65338bd7)

![Teacher app: starting an attendance session](https://github.com/user-attachments/assets/0ebee9ec-19d7-49ce-86fd-bfccd7423d3f)

![Teacher app: building a new exam](https://github.com/user-attachments/assets/9721c122-3152-4f7a-b563-caa7c76f5e67)

Student app:

![Student app: exams to take, with the score](https://github.com/user-attachments/assets/5aacbc42-bdfb-4ee6-86d5-c5b4e1a69a33)

![Student app: attendance, with the QR code to show in class](https://github.com/user-attachments/assets/5dc1ad2b-ad0c-4b30-b611-5a25f2c81c33)

![Student app: progress and rank](https://github.com/user-attachments/assets/9ad70867-f5b1-4109-8159-d2233ed80920)

Parent app:

![Parent app: chat with the teacher](https://github.com/user-attachments/assets/6440e172-2cfb-421a-9fd0-e3f6e01bc03a)

![Parent app: attendance](https://github.com/user-attachments/assets/49bafd60-5e18-4c6b-ab77-d0691ebaf42c)

![Parent app: fees](https://github.com/user-attachments/assets/1010779a-7e7c-4c2e-b97f-27ffafc4e5b6)

### Rslane Online (رسلان أونلاين): an online course app for students and parents

A Flutter app for an online teaching account. The student or parent signs in, sees the courses on offer with their prices, opens a course and subscribes to it. A wallet screen takes a recharge card and keeps the balance and the history, and a reports screen tracks lessons done, study hours, exam results, streak days and study hours per day. Supabase and Firebase behind it.

Four repos: the app, the landing page that serves the APK, the student admin dashboard on Vercel and Supabase, and the admin side of the app.

Screens from the app, in Arabic:

![Rslane: splash](https://github.com/user-attachments/assets/f8c96392-5fff-45d1-8de8-d5a5c6dd9323)

![Rslane: sign-in, student or parent](https://github.com/user-attachments/assets/1c3ef0b8-b1ac-4d15-872e-06f6fe485baf)

![Rslane: home, the courses and their prices](https://github.com/user-attachments/assets/7af3b8ec-8f65-4bf1-9eb8-07c3ba4d65c3)

![Rslane: course detail and subscribe](https://github.com/user-attachments/assets/1bb72c66-6cbe-4bf4-80eb-c1d98120f519)

![Rslane: all courses, filterable](https://github.com/user-attachments/assets/d54050f2-6a8d-4d64-92fa-f9e9be6e00cd)

![Rslane: wallet and recharge cards](https://github.com/user-attachments/assets/4f5d4e3a-f53c-4af3-a928-c83105c22198)

![Rslane: progress and study hours](https://github.com/user-attachments/assets/61a79685-2821-4147-ae92-f644d0f0fb81)

### Growvy: a course platform, with a student app and an admin dashboard

Two pieces on one backend. The student app is Flutter: courses, activation codes that unlock them, and exams. The admin side is Flutter web: courses, lessons that play from YouTube or Dailymotion, exams, activation codes, and each student's progress through the material. A prototype built on mock data, not released.

### Attendance and payments app for a tutoring center

Client work, code private. The center takes attendance, tracks fees and records payments for hundreds of students on it. A scan of the student's QR code records the session, the app keeps what each student owes, and the payments screen shows what's collected and what's still outstanding.

### Daftary (دفتري): invoicing for sales reps and small merchants

Client work, code private. A rep keeps his invoices, what he collected, each merchant's account statement and his visit plan in one app, on Firebase. Built in Flutter for Android.

### Hekaya (حكاية): cultural events in Egypt

A Flutter app for finding theatre, music, art and cultural trips: browse and save events, book with a QR ticket, follow organizers. Organizers publish and manage their events from a separate web dashboard. Supabase backend with SQL migrations and seed data, and a sample-data fallback so the app still opens offline.

### Esma3 (إسمع): a podcast app

A Flutter app for listening to podcasts, with the episode player and the browse screens built around it.

### Sender SMS: sending results to parents by SMS

An app for schools and tutoring centers that send grades and results to parents by SMS. The center loads the class and the marks, and the app sends each parent their child's result from the phone instead of typing every message by hand.

### Live Order: orders and delivery, followed live

Real-time management of orders and deliveries: an order comes in, the team follows it through to delivery on a live board, and the customer side stays in step. Android, iOS and the web from one codebase. Under a proprietary licence, so the code is not public.

### Nada (ندى): an online store and its dashboard

A storefront for a modest-clothing brand, in Arabic right to left: catalogue, cart and an order flow, plus a separate dashboard for products and orders.

![Nada storefront](https://github.com/user-attachments/assets/0ab7b14a-e64e-465a-ab32-38229d779d32)

### Plexativa (بليكساتيفا): my studio's site

The site for the software studio I run with a partner: bilingual, with the services, the process and the team.

![Plexativa site](https://github.com/user-attachments/assets/485726c8-2d99-482f-88a8-e123f9e15eb7)

- Site: https://plexativa.vercel.app
- Facebook: https://www.facebook.com/share/1AQDs7Mm22/
- Instagram: https://www.instagram.com/plexativa
- TikTok: https://www.tiktok.com/@plexativaa

### Plexativa Finance: the studio's numbers in one dashboard

The dashboard I keep the studio's money in: what came in, what went out, what is still owed and where it went, in Arabic right to left. Plain HTML, CSS and JavaScript, no framework and no build step.

### NAS: a landing page for a hosting and infrastructure company

A bilingual landing page, Arabic right to left and English, for a company that sells servers, hosting and infrastructure. Written as static files with no build step.

### Learn to code: a programming course site in Egyptian Arabic

A web app that teaches programming the way it's actually explained here, in Egyptian Arabic.

## Stack

- Flutter and Dart for the apps; Riverpod and BLoC/Cubit for state.
- Clean architecture, split by feature.
- Supabase (Postgres, auth, row-level security, SQL migrations) and Firebase as backends.
- Local storage and offline-first sync: Hive, SQLite.
- Releasing: signing, versioning, and publishing to Google Play.
- Web dashboards in Flutter web and in plain HTML, CSS and JavaScript when that is enough.

## Earlier work

Practice apps from when I was learning, in public repos on this account, all in Flutter: an e-commerce app, a second e-commerce app with its own storefront, a Spotify UI clone, a news app, a second news app, a meals app, a doctors app, a tourist guide app, a second tourist guide app, a finance UI, and a posts app built with clean architecture.
