

# Authorization App

A Ruby on Rails application demonstrating user authentication and role-based authorization using **Devise** and **Pundit**. This app manages users with distinct roles (`user`, `editor`, `admin`) and enforces granular, policy-based access control over user records.

## Features
- 🔐 User authentication (registration, login, password recovery) via [Devise](https://github.com/heartcombo/devise)
- 🛡️ Object-level authorization via [Pundit](https://github.com/varvet/pundit)
- 👥 Role-based permissions (`user`, `editor`, `admin`)
- 📝 User management (list, show, update, destroy) with strict access rules
- 🧪 Comprehensive test suite using RSpec, Capybara, and FactoryGirl
- 🗄️ PostgreSQL database backend

## Tech Stack
- Ruby on Rails
- PostgreSQL
- Devise (Authentication)
- Pundit (Authorization)
- RSpec & Capybara (Testing)
- FactoryGirl

## Installation

**Prerequisites:**
- Ruby
- PostgreSQL
- Bundler

1. Clone the repository:
   ```bash
   git clone https://github.com/adamyarger/authorization_app.git
   cd authorization_app
   ```

2. Install dependencies:
   ```bash
   bundle install
   ```

3. Set up the database:
   ```bash
   bundle exec rake db:create
   bundle exec rake db:migrate
   ```

4. (Optional) Seed the database with sample users:
   ```bash
   bundle exec rake db:seed
   ```
   *Note: The seed script creates 15 users with the email `example-{n}@example.org` and password `password`.*

## Usage

Start the Rails development server:
```bash
rails server
```
Visit `http://localhost:3000` in your browser.

### User Roles & Permissions
Authorization rules are defined in `app/policies/user_policy.rb`:
- **Index (`/users`)**: Only `admin` users can view the full user list.
- **Show (`/users/:id`)**: Regular users can only view their own profile. `admin` users can view any profile.
- **Update (`/users/:id`)**: Only `admin` users can update user attributes (currently `role`).
- **Destroy (`/users/:id`)**: Only `admin` users can delete other accounts. Users are prevented from deleting their own account.

Access attempts that violate these policies will trigger an `Access denied` alert and redirect the user to the referrer or root path.

## Testing

The application includes feature, model, policy, and controller specs. Run the full test suite with:
```bash
bundle exec rspec
```

## Environment Configuration (Production)
For production deployments, ensure the following environment variables are set:
- `DATABASE_URL` or `PUNDIT_APP_DATABASE_PASSWORD` (for PostgreSQL)
- `SECRET_KEY_BASE` (for session/cookie security)

## License
This project is open source and available under the MIT License.
