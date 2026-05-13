
## Weekly Meeting Minutes - Team 404 NOT FOUND

Our team usually fixed meeting date on every monday 4-6pm. And when we have mid term break, we did online meeting via zoom, and we kept the Weekly Meeting note and wechat group chat as evidences as followed:

### Week 1: Project Kick-off (March 16, 2026)

* **Attendees**: All members

* **Main Content**:

* **Project Topic Selection**: **UoaSwap**, a campus resource exchange platform.

* **Initialization of the GitHub repository, completing [Personalized repo setup].

* **Initial discussion of MVP features:** User login, document upload, and points system.

* **This Week's Goals**: Improve the Wiki basic documentation and functional requirements analysis.

### Week 2: Requirement Analysis & Design (March 23, 2026)

<img width="713" height="1314" alt="image" src="https://github.com/user-attachments/assets/9a52e985-2f8b-4c0f-8b16-570f508b2959" />


* **Attendees:** All members

* **Main Content:**

* Refine functionalities: Confirm that credits are only used for downloads and do not involve cash transactions.

* Technology stack selection: Next.js (Frontend) + Express (Backend) + MongoDB.

* Discuss UI style and preliminary planning of the Wiki sidebar structure.

* **This Week's Goal:** Complete the database schema design.

### Week 3: Backend Foundation (March 30, 2026)
<img width="832" height="910" alt="734521b29bf2490b14e644be6f140ee9" src="https://github.com/user-attachments/assets/974a7ab6-6f4e-438f-86fc-036bc721c3b7" />


* **Attendees:** All members

* **Main Content:**

* Backend environment setup and configuration of `package.json`.

* Begin writing the core API: [User Authentication (JWT)] and data validation logic.

* `sueee-seul` is responsible for building the main API routing skeleton.

* **This Week's Goal**: Ensure smooth user registration and login processes.

### Week 4: Feature Expansion & Initial Frontend (2026-04-06)
<img width="1214" height="974" alt="41c4916f66abc061a3caff6a3481f7bc" src="https://github.com/user-attachments/assets/d8eafc38-5f32-4e57-9a57-5614e137b177" />

* **Attendees**: All members

* **Main Content**:

* Advance the [Admin Course Patch] feature.

* Initial front-end page integration, handling cross-domain (CORS) policy adjustments.

* Confirmed user profile editing and deletion logic.

* **This Week's Goal**: Implement complete CRUD user management.

### Week 5: Integration & MVP Core (2026-04-13)
<img width="1134" height="932" alt="17a2db99b1890b21bf744bec763e0c9e" src="https://github.com/user-attachments/assets/85ab969e-3a6a-47c6-a95f-9157336f9433" />


* **Attendees**: All members

* **Main Content**:

* **Key Commits**: Completed integration with [MarketPlacePage] and the document upload function.

* Implemented credit history tracking.

* Fixed a Priority bug causing inconsistencies in ID generation and field naming.

* **This Week's Goal**: Ensure a closed loop for the MVP core process (upload-search-download).

### Week 6: Database Migration & Refactoring (April 27, 2026)
<img width="1168" height="830" alt="image" src="https://github.com/user-attachments/assets/eaf07f58-8be6-41fa-81f6-6c4207313f04" />

* **Attendees:** All members

* **Main Content:**

* **Architecture Upgrade:** Migrating the data access layer from memory to [Mongoose/MongoDB].

* Introducing a database initialization script (Seeding script) to automatically populate test data.

* Optimizing the Admin Dashboard, adding a course management field.

* **This Week's Goal:** Complete the MongoDB persistence of all data.

### Week 7: Final Polish & Testing (May 11, 2026)
<img width="911" height="626" alt="image" src="https://github.com/user-attachments/assets/cb5da5ac-3715-4be2-b44b-b57f3b0cf519" />
<img width="911" height="626" alt="image" src="https://github.com/user-attachments/assets/cf41fd9d-24ff-45ab-b98c-dc48501f5cf5" />


* **Attendees:** All members

* **Main Content:**

* **Feature Optimization:** Introduced Google Verify CAPTCHA functionality ([commit cb2d737]).

* **Testing & Deployment:** Built a front-end testing environment using Vitest and the Testing Library, and completed the [LandingPage test].

* Cleaned up redundant code and improved the README deployment documentation.

**This Week's Goal:** Submit the project and prepare for the final presentation.