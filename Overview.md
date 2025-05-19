Welcome to the osysHome-Users wiki!
# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](.gitignore)
- [__init__.py](__init__.py)
- [forms/UserForm.py](forms/UserForm.py)
- [static/Users.png](static/Users.png)
- [templates/user.html](templates/user.html)
- [templates/users.html](templates/users.html)

</details>



This document provides a comprehensive technical overview of the osysHome-Users plugin, a Flask-based user management system designed to integrate with a larger application framework. It covers the plugin's architecture, core components, and primary workflows.

For specific implementation details about forms and data models, see [User Data Models and Forms](#3).

## Purpose and Functionality

The osysHome-Users plugin facilitates user account management within a parent application. It implements a complete user management system with the following capabilities:

- User account creation, modification, and deletion
- Password management and security
- Role-based access control
- User profile customization including avatar images
- API key generation and management

## System Architecture

```mermaid
graph TD
    A["Users Plugin Class"]
    B["Forms Module"]
    C["Templates Module"]
    D["Static Resources"]
    E["Core Application"]
    
    A -->|"Initializes"| B
    A -->|"Renders"| C
    A -->|"References"| D
    A -->|"Integrates with"| E
    
    B -->|"Defines"| B1["UserForm"]
    B -->|"Defines"| B2["PasswordForm"]
    
    C -->|"Includes"| C1["user.html"]
    C -->|"Includes"| C2["users.html"]
    C -->|"Includes"| C3["password.html"]
    
    E -->|"Provides"| E1["Object Management API"]
    E1 -->|"getObjectsByClass()"| A
    E1 -->|"addObject()"| A
    E1 -->|"setProperty()"| A
    E1 -->|"deleteObject()"| A
    
    classDef userComponent fill:#f5f5f5,stroke:#333,stroke-width:1px;
    class A,B,C,D userComponent;
```

Sources: [__init__.py:19-94](), [forms/UserForm.py:1-14]()

## Core Components

The plugin is organized into several key components that work together to provide user management functionality.

### Controller

The main controller is implemented as the `Users` class in `__init__.py`, which extends `BasePlugin`. It handles all administrative operations through the `admin()` method, which processes requests based on the `op` query parameter:

| Operation | Query Parameter | Functionality |
|-----------|----------------|---------------|
| List Users | (default) | Displays all user accounts |
| Add User | `op=add` | Creates a new user account |
| Edit User | `op=edit` | Modifies an existing user account |
| Delete User | `op=delete` | Removes a user account |
| Set Password | `op=setPassword` | Changes a user's password |
| Upload Image | `op=upload_image` | Updates a user's avatar |

Sources: [__init__.py:31-94]()

### Forms

The plugin uses two main form classes to handle data input and validation:

```mermaid
classDiagram
    class FlaskForm {
        <<parent class>>
    }
    
    class UserForm {
        +username: StringField
        +image: StringField
        +role: SelectField
        +home_page: StringField
        +apikey: StringField
        +timezone: StringField
        +submit: SubmitField
    }
    
    class PasswordForm {
        +password: StringField
        +repeat_password: StringField
        +submit: SubmitField
    }
    
    FlaskForm <|-- UserForm
    FlaskForm <|-- PasswordForm
```

Sources: [forms/UserForm.py:1-14](), [__init__.py:14-16]()

### Templates

The plugin includes several Jinja2 templates that render the user interface:

- `users.html`: Lists all users with management options
- `user.html`: Form for creating/editing user profiles
- `password.html`: Form for password management

All templates extend a common `layouts/module_admin.html` template from the parent application.

Sources: [templates/users.html:1-36](), [templates/user.html:1-159]()

## Data Flow

The following diagram illustrates the typical workflow for user management operations:

```mermaid
sequenceDiagram
    participant Admin as "Administrator"
    participant UI as "Web Interface"
    participant Plugin as "Users Plugin"
    participant Core as "Core API"
    participant DB as "Database"
    
    Admin->>UI: Access Users admin panel
    UI->>Plugin: Request user listing
    Plugin->>Core: getObjectsByClass("Users")
    Core->>DB: Query users
    DB-->>Core: User objects
    Core-->>Plugin: User objects
    Plugin->>UI: Render users.html
    
    Alt Add/Edit User
        Admin->>UI: Submit UserForm data
        UI->>Plugin: POST form data
        Plugin->>Plugin: Validate form
        Plugin->>Core: addObject/setProperty
        Core->>DB: Create/Update user
        DB-->>Core: Success
        Core-->>Plugin: Confirmation
        Plugin->>UI: Redirect to user list
    else Set Password
        Admin->>UI: Submit PasswordForm
        UI->>Plugin: POST password data
        Plugin->>Plugin: Validate matching passwords
        Plugin->>Core: setProperty(user, "password", hash)
        Core->>DB: Update password
        DB-->>Core: Success
        Core-->>Plugin: Confirmation
        Plugin->>UI: Redirect
    else Upload Avatar
        Admin->>UI: Upload image file
        UI->>Plugin: POST multipart form
        Plugin->>Plugin: Save file to filesystem
        Plugin->>Core: setProperty(user, "image", url)
        Core->>DB: Update user image path
        DB-->>Core: Success
        Core-->>Plugin: Confirmation
        Plugin->>UI: Return image URL (JSON)
    end
```

Sources: [__init__.py:31-94](), [templates/user.html:117-158]()

## Technical Integration

The plugin integrates with the parent application through several mechanisms:

1. **Object Management API**: Uses core functions like `addObject()`, `getObject()`, `setProperty()`, and `deleteObject()` to manipulate user data

2. **User Model**: Utilizes the core `User` class to represent user entities and handle operations like password hashing

3. **Template Inheritance**: Templates extend base layouts provided by the parent application

4. **Plugin Architecture**: Registers itself as a plugin by inheriting from `BasePlugin` and implementing required methods

Sources: [__init__.py:10-17](), [__init__.py:19-29]()

## User Model Properties

The User model includes the following properties:

| Property | Type | Description |
|----------|------|-------------|
| name | String | Username (unique identifier) |
| role | String | User role (admin/editor/user/guest) |
| image | String | Path to avatar image |
| home_page | String | Default landing page |
| apikey | String | API authentication key |
| timezone | String | User's preferred timezone |
| password | String | Hashed password |
| lastLogin | DateTime | Timestamp of last login |

Sources: [forms/UserForm.py:6-13](), [__init__.py:38-42](), [__init__.py:50-53]()

## Role-Based Access Control

The system implements four predefined roles with different permission levels:

```mermaid
graph TD
    A["Role Hierarchy"]
    A --> B["Administrator"]
    A --> C["Editor"]
    A --> D["User"]
    A --> E["Guest"]
    
    B -->|"Superset of"| C
    C -->|"Superset of"| D
    D -->|"Superset of"| E
```

Sources: [forms/UserForm.py:9]()

## Frontend Features

The user interface includes several advanced features:

1. **Avatar Management**: Users can upload and manage profile images through a modal dialog
2. **API Key Generation**: Secure API keys can be automatically generated using the browser's crypto API
3. **Form Validation**: Client-side and server-side validation ensures data integrity
4. **Responsive Design**: The interface adapts to different screen sizes using Bootstrap components

Sources: [templates/user.html:30-92](), [templates/user.html:117-158](), [templates/users.html:6-35]()

## Summary

The osysHome-Users plugin provides a comprehensive solution for user management within a larger application framework. Its modular design and clear separation of concerns make it maintainable and extensible. The plugin handles all aspects of user management from basic CRUD operations to advanced features like avatar uploading and API key generation.