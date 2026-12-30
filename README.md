Settings for Each Environment – Development and Production Configuration

In this task, I separated the Django project settings into two different environments: Development and Production to improve application management and security.

Configured separate settings files for each environment and used environment variables to manage sensitive information such as secret keys and database credentials. Enabled DEBUG mode in the development environment for testing and disabled it in the production environment for better security.

Also configured ALLOWED_HOSTS and database settings separately. Added ".env" and ".gitignore" files to ensure that sensitive information is not exposed or uploaded to the GitHub repository.

Verified the production configuration to confirm that "DEBUG = False" and checked that both environments work with their respective settings.

Key Features:

- Separate Development Settings
- Separate Production Settings
- Environment Variable Configuration
- Secret Key Protection
- DEBUG Mode Enabled in Development
- DEBUG Mode Disabled in Production
- ALLOWED_HOSTS Configuration
- Separate Database Configuration
- ".env" File Integration
- ".gitignore" Configuration
- Production Security Verification

Technologies Used:

Python | Django | SQLite | PostgreSQL | Environment Variables | Git | GitHub | VS Code

What I Learned:

Learned how to manage multiple Django environments, separate development and production configurations, protect sensitive information using environment variables, configure database settings, and improve application security by disabling DEBUG mode in production.

#Python #Django #EnvironmentSettings #DevelopmentEnvironment #ProductionEnvironment #DebugMode #EnvironmentVariables #SecretKeyProtection #GitHub #GitIgnore #DatabaseConfiguration #WebSecurity #BackendDevelopment #FullStackDevelopment #InternshipProject #CodingJourney #LearningAndDevelopment# Settings-for-each-environment