# SparkleForge - UPNGVWL

<p align="center">
  <img src="https://via.placeholder.com/800x250/2E8B57/FFFFFF?text=SparkleForge+-+UPNGVWL" alt="SparkleForge Logo Banner">
</p>

## ✨ About the Project

Welcome to **SparkleForge - UPNGVWL**, an ambitious and innovative Ruby on Rails application meticulously crafted to revolutionize the virtual learning experience for students and educators at the University of Papua New Guinea (UPNG). Born from a vision to bridge geographical divides, foster collaborative learning, and empower academic excellence, SparkleForge serves as the central hub for all virtual learning activities within the UPNG Virtual Learning environment.

In an era where remote education is paramount, SparkleForge addresses the critical need for a robust, intuitive, and highly accessible platform that seamlessly integrates course management, interactive learning tools, community engagement, and comprehensive administrative oversight. Our mission is to transform the traditional learning landscape into a dynamic, interconnected digital ecosystem where knowledge creation, sharing, and assessment thrive.

SparkleForge isn't just another Learning Management System (LMS); it's a vibrant digital campus. We've focused on delivering an engaging user experience, powerful administrative controls, and a scalable architecture designed to support UPNG's growing academic community. From managing complex course curricula and facilitating real-time discussions to tracking student progress and providing actionable insights for educators, SparkleForge is engineered to be the bedrock of UPNG's virtual academic future.

This project embodies a commitment to open-source principles, collaboration, and continuous improvement. We believe that by leveraging the power and flexibility of Ruby on Rails, alongside a modern frontend stack, we can provide an unparalleled learning platform that is both technologically advanced and deeply user-centric.

## 🚀 Key Features

SparkleForge - UPNGVWL is packed with features designed to enhance every facet of the virtual learning journey:

### 🎓 **Comprehensive Course Management**
*   **Dynamic Course Creation:** Lecturers can effortlessly create, configure, and manage multiple courses with intuitive drag-and-drop interfaces for content organization.
*   **Modular Content Delivery:** Support for diverse content types including video lectures, audio recordings, downloadable documents (PDF, DOCX, PPTX), external links, and interactive web pages.
*   **Structured Learning Paths:** Define prerequisites, sequential module access, and progress checkpoints to guide students through their learning journey.
*   **Multimedia Integration:** Seamless embedding of rich media directly into course materials, supporting engaging and varied instructional methods.
*   **Course Announcements:** Lecturers can broadcast real-time announcements and critical updates directly to enrolled students.

### 📚 **Interactive Learning & Assessment Tools**
*   **Assignment Submission & Grading:** Robust system for students to submit assignments in various formats, with lecturers able to provide rich feedback, annotate submissions, and assign grades.
*   **Advanced Quiz Engine:** Create a wide array of quiz types (multiple choice, true/false, short answer, essay, matching, fill-in-the-blank) with configurable time limits, question pools, and automated grading for objective questions.
*   **Peer Review System:** Facilitate collaborative learning and critical thinking through structured peer review workflows for assignments and projects.
*   **Interactive Simulations & Labs (Planned):** Integration points for external simulation tools or in-built basic interactive exercises.
*   **Progress Tracking:** Detailed dashboards for students to monitor their completion status, assignment grades, and overall course progress. Lecturers get an overview of class performance.

### 🤝 **Community & Collaboration**
*   **Discussion Forums:** Dedicated discussion boards for each course, fostering student-to-student and student-to-lecturer interaction, question-asking, and collaborative problem-solving.
*   **Live Chat & Messaging:** Real-time messaging capabilities for instant communication within courses or direct messages between users. Powered by ActionCable for a seamless experience.
*   **Group Project Management:** Tools to facilitate group formation, task assignment, shared document repositories, and communication channels for collaborative projects.
*   **Event Calendar:** A centralized calendar displaying course deadlines, virtual classes, university events, and personal reminders, keeping everyone organized.
*   **Lecturer Office Hours Scheduler:** Students can easily view lecturer availability and book virtual office hour slots.

### 👤 **User Management & Personalization**
*   **Role-Based Access Control:** Granular permissions for students, lecturers, and administrators, ensuring appropriate access to features and data.
*   **Personalized Dashboards:** Tailored homepages for each user role, displaying relevant courses, upcoming deadlines, notifications, and quick links.
*   **User Profiles:** Rich user profiles showcasing academic history, contact information, and public contributions (e.g., forum posts).
*   **Notification System:** Configurable email and in-app notifications for new assignments, grades, announcements, forum replies, and more.
*   **Multi-factor Authentication (MFA):** Enhanced security options for user logins.

### 📊 **Reporting & Analytics**
*   **Student Performance Analytics:** Lecturers can access detailed reports on student engagement, performance trends, assignment completion rates, and quiz scores.
*   **Course Engagement Metrics:** Insights into which course materials are most accessed, popular discussion topics, and overall participation levels.
*   **Administrative Dashboards:** High-level overview for administrators on platform usage, user activity, course creation trends, and system health.
*   **Exportable Data:** Ability to export various reports and student data for further analysis or archiving.

### 🛠️ **Technical Infrastructure & Enhancements**
*   **Robust Authentication:** Secure user authentication powered by `Devise` with advanced security features.
*   **Responsive Design:** A beautifully designed interface built with **Tailwind CSS** ensuring optimal experience across all devices (desktop, tablet, mobile).
*   **Efficient Asset Management:** Utilizes **Webpacker** for modern JavaScript and CSS asset bundling, ensuring fast load times.
*   **Background Job Processing:** Leverages `Sidekiq` and `Redis` for handling time-consuming tasks like email sending, report generation, and video encoding without impacting user experience.
*   **Scalable File Storage:** Integrated with `Active Storage` for handling file uploads (assignments, course materials) with support for local disk storage and cloud services like AWS S3 or Google Cloud Storage.
*   **Real-time Interactions:** `ActionCable` provides real-time features such as live chat, instant notifications, and dynamic content updates.
*   **API Readiness:** A well-structured backend designed with API endpoints in mind, facilitating future integrations with other UPNG systems.
*   **Search Functionality:** Powered by `PgSearch` for efficient and comprehensive search across courses, documents, and discussions.

## ⚙️ Technical Stack

SparkleForge - UPNGVWL is built upon a modern, robust, and scalable technology stack:

*   **Ruby:** `3.2.2`
*   **Rails:** `7.0.8`
*   **Database:** PostgreSQL `14.x`
*   **Frontend Framework:** `Tailwind CSS` for utility-first styling, `Stimulus.js` for lightweight JavaScript interactions.
*   **Asset Bundling:** `Propshaft` (Rails 7 default) or `Webpacker` (for projects initialized with it previously, typically Rails 6.x)
*   **Authentication:** `Devise`
*   **Authorization:** `Pundit` (for granular access control)
*   **Background Jobs:** `Sidekiq`
*   **In-memory Data Store/Queue:** `Redis`
*   **File Storage:** `Active Storage`
*   **Real-time Features:** `ActionCable`
*   **Testing Frameworks:** `RSpec` (for unit/integration tests), `Capybara` (for feature tests), `FactoryBot` (for test data generation)
*   **Code Quality:** `RuboCop`
*   **Deployment (Production):** Heroku, AWS EC2, or DigitalOcean Droplets (with Docker/Kubernetes in more advanced setups)
*   **Environment Management:** `dotenv-rails`
*   **Search:** `PgSearch`
*   **Image Processing:** `ImageMagick` (via `Active Storage`)
*   **Data Serialization:** `Active Model Serializers` (if API is heavily used)

## 💻 Installation

Follow these steps to get SparkleForge - UPNGVWL up and running on your local machine for development and testing purposes.

### Prerequisites

Before you begin, ensure you have the following installed:

*   **Ruby:** Version `3.2.2` or newer. We recommend using a Ruby version manager like `rbenv` or `RVM`.
*   **Rails:** Version `7.0.x` or newer.
*   **PostgreSQL:** Version `14.x` or newer. Make sure it's running.
*   **Node.js:** Version `16.x` or newer.
*   **Yarn:** Version `1.x` (if using Webpacker) or `npm` (for modern Rails 7+ with esbuild/rollup.js/webpack)
*   **ImageMagick:** For `Active Storage` image processing.
    *   On macOS: `brew install imagemagick`
    *   On Debian/Ubuntu: `sudo apt-get install imagemagick`
    *   On Fedora: `sudo dnf install ImageMagick`

### Step-by-Step Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-organization/sparkleforge-upngvwl.git
    cd sparkleforge-upngvwl
    ```

2.  **Install Ruby Dependencies:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript Dependencies:**
    ```bash
    yarn install # or npm install if your Rails setup uses npm directly
    ```

4.  **Database Setup:**
    *   **Configure Database:** SparkleForge uses PostgreSQL. Copy the example database configuration and adjust it if necessary.
        ```bash
        cp config/database.yml.example config/database.yml
        # Edit config/database.yml if your PostgreSQL username/password differs
        ```
    *   **Create Databases:**
        ```bash
        rails db:create
        ```
    *   **Run Migrations:**
        ```bash
        rails db:migrate
        ```
    *   **Seed Data (Optional):** If there's seed data available for initial setup (e.g., admin users, sample courses), run:
        ```bash
        rails db:seed
        ```

5.  **Environment Variables:**
    SparkleForge uses `dotenv-rails` for managing environment variables.
    *   Create a `.env` file in the root directory:
        ```bash
        cp .env.example .env
        ```
    *   Open `.env` and configure necessary variables (e.g., `SECRET_KEY_BASE`, cloud storage credentials if using, mailer settings, etc.).
        *   Generate a `SECRET_KEY_BASE` if one isn't already in `.env.example`:
            ```bash
            rails secret
            ```
            Then copy the output into your `.env` file for `SECRET_KEY_BASE`.

6.  **Run Tests (Recommended):**
    Ensure everything is working correctly by running the test suite:
    ```bash
    bundle exec rspec
    ```

7.  **Start Background Workers (for Sidekiq):**
    Open a new terminal tab/window and start Sidekiq:
    ```bash
    bundle exec sidekiq
    ```

8.  **Start the Rails Server:**
    In your primary terminal, start the Rails application server:
    ```bash
    rails s
    ```

9.  **Access the Application:**
    Open your web browser and navigate to: `http://localhost:3000`

    You should now see the SparkleForge - UPNGVWL login/registration page.

## ➡️ Usage

Once SparkleForge is running locally, here's a quick guide to getting started:

1.  **Register an Account:** Click on "Sign Up" and create a new user account. For testing different roles, you might need to manually update your `role` in the database (e.g., `User.last.update(role: :lecturer)` or `User.last.update(role: :admin)`) if `db:seed` didn't provide role selection.
2.  **Explore Dashboards:**
    *   **Student:** View enrolled courses, upcoming assignments, and grades.
    *   **Lecturer:** Access course creation tools, manage existing courses, view student submissions, and participate in forums.
    *   **Admin:** Access the administrative panel for managing users, roles, system settings, and reviewing platform analytics.
3.  **Create a Course (as a Lecturer):** Navigate to your lecturer dashboard and create a new course. Add modules, lectures, assignments, and quizzes.
4.  **Enroll in a Course (as a Student):** As a student, browse available courses and enroll.
5.  **Submit an Assignment:** As an enrolled student, navigate to an assignment, complete it, and submit your work.
6.  **Participate in Forums:** Engage in discussions within courses or general university forums.
7.  **Explore Settings:** Customize your profile and notification preferences.

## 🤝 Contributing

We welcome contributions to SparkleForge - UPNGVWL! Your help is invaluable in making this platform even better for the UPNG community.

Please take a moment to review our guidelines before making a contribution.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `sparkleforge-upngvwl` repository to your GitHub account.
2.  **Clone Your Fork:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/sparkleforge-upngvwl.git
    cd sparkleforge-upngvwl
    ```
3.  **Create a New Branch:**
    Always create a new branch for your work. Use a descriptive name:
    ```bash
    git checkout -b feature/your-feature-name-or-bugfix/issue-number
    ```
4.  **Make Your Changes:**
    *   Implement your feature or fix the bug.
    *   Ensure your code adheres to our [Code Style Guidelines](#-code-style-guidelines).
    *   Write comprehensive tests for your changes.
    *   Run all tests (`bundle exec rspec`) to ensure no existing functionality is broken.
5.  **Commit Your Changes:**
    Write clear and concise commit messages. Follow the [Commit Message Guidelines](#-commit-message-guidelines).
    ```bash
    git add .
    git commit -m "feat: Add user profile editing functionality"
    ```
6.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-feature-name
    ```
7.  **Create a Pull Request (PR):**
    *   Go to your forked repository on GitHub and open a new Pull Request.
    *   Target the `main` branch of the `sparkleforge-upngvwl` repository.
    *   Provide a detailed description of your changes, including why they were made and any relevant issue numbers.
    *   Ensure all CI/CD checks pass before requesting a review.

### 🐞 Reporting Bugs

If you find a bug, please open an issue on our [GitHub Issues](https://github.com/your-organization/sparkleforge-upngvwl/issues) page.
When reporting a bug, please include:
*   A clear and concise description of the bug.
*   Steps to reproduce the behavior.
*   Expected behavior.
*   Screenshots or videos if applicable.
*   Your environment details (OS, browser, Ruby/Rails versions).

### ✨ Suggesting Features

We love new ideas! If you have a feature request, please open an issue on our [GitHub Issues](https://github.com/your-organization/sparkleforge-upngvwl/issues) page.
When suggesting a feature, please include:
*   A clear and concise description of the feature.
*   Why you think this feature would be valuable.
*   Any potential use cases or examples.

### 📏 Code Style Guidelines

*   We adhere to the [Ruby Style Guide](https://rubystyle.guide/) enforced by `RuboCop`. Ensure your code passes `bundle exec rubocop` before committing.
*   For frontend code, follow standard best practices for HTML, Tailwind CSS, and Stimulus.js.
*   Write clear, self-documenting code. Add comments where complexity warrants it.

### 📝 Commit Message Guidelines

We follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.
Examples:
*   `feat: Add assignment submission feature`
*   `fix: Correct typo in course description`
*   `docs: Update installation instructions`
*   `chore: Upgrade Rails to 7.0.8`
*   `refactor: Improve performance of dashboard queries`

### ❤️ Code of Conduct

Please note that SparkleForge - UPNGVWL has a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## 🗺️ Roadmap

Our journey with SparkleForge - UPNGVWL is continuous. Here's a glimpse of what's on the horizon:

*   **Mobile Application Integration:** Developing native iOS and Android applications to enhance accessibility and user experience.
*   **Offline Mode for Content:** Enabling students to download course materials for offline access.
*   **Enhanced Reporting & Analytics:** More sophisticated data visualization and predictive analytics for student success and course effectiveness.
*   **Integration with UPNG's SIS:** Seamless integration with the university's Student Information System for automated enrollment and record synchronization.
*   **Gamification Elements:** Incorporating badges, leaderboards, and progress rewards to boost student engagement.
*   **Accessibility Improvements:** Continuous effort to meet WCAG 2.1 AA standards for all users.
*   **Multi-language Support:** Implementing internationalization (I18n) to support various languages spoken within the UPNG community.
*   **AI-Powered Tutoring/Feedback (Research Phase):** Exploring the integration of AI tools for personalized learning paths or automated feedback on assignments.
*   **Virtual Classroom (Video Conferencing Integration):** Direct integration with popular video conferencing tools for live online classes.

## 📄 License

This project is licensed under the [MIT License](LICENSE.md) - see the `LICENSE.md` file for details.

## 📧 Contact & Support

For any inquiries, support, or further information, please reach out to the project maintainers:

*   **Email:** support@sparkleforge-upngvwl.org
*   **GitHub Issues:** [https://github.com/your-organization/sparkleforge-upngvwl/issues](https://github.com/your-organization/sparkleforge-upngvwl/issues)

## 🙏 Acknowledgements

We extend our sincere gratitude to:

*   The entire open-source community, whose incredible tools and libraries make projects like SparkleForge possible.
*   The University of Papua New Guinea (UPNG) administration and academic staff for their vision and support.
*   All past, present, and future contributors to SparkleForge - UPNGVWL.
*   The Ruby on Rails core team for creating such an elegant and powerful framework.