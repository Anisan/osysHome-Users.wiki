# User Data Models and Forms

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [forms/PasswordForm.py](forms/PasswordForm.py)
- [forms/UserForm.py](forms/UserForm.py)

</details>



## Purpose and Scope

This document describes the data structures and forms used to represent and interact with user information in the osysHome-Users plugin. It covers the user data model, form implementations for creating and editing user profiles, and the password management form. For information about the user interfaces that utilize these forms, see [User Interface Components](#4), and for details about plugin initialization and operations, see [User Management Plugin](#2).

## User Data Model

The osysHome-Users plugin uses a User model to represent user information in the system. While the model itself is not explicitly defined in a separate file, its structure can be inferred from the form definitions and plugin operations.

The core User model includes the following properties:

| Property | Type | Description |
|----------|------|-------------|
| name | String | User's unique identifier/username |
| image | String | Path or URL to user's avatar image |
| role | String | User's role in the system (admin, editor, user, guest) |
| home_page | String | User's preferred landing page |
| apikey | String | API key for authentication |
| timezone | String | User's timezone setting |
| password | String | User's password (stored securely) |
| lastLogin | DateTime | Timestamp of user's last login |

```mermaid
classDiagram
    class User {
        +String name
        +String image
        +String role
        +String home_page
        +String apikey
        +String timezone
        +String password
        +DateTime lastLogin
    }
    
    User -- "1" UserForm : "updated by"
    User -- "1" PasswordForm : "password updated by"
    
    class UserForm {
        +StringField username
        +StringField image
        +SelectField role
        +StringField home_page
        +StringField apikey
        +StringField timezone
        +SubmitField submit
    }
    
    class PasswordForm {
        +StringField password
        +StringField repeat_password
        +SubmitField submit
    }
```

**Diagram: User Data Model and Related Forms**

Sources: [forms/UserForm.py](forms/UserForm.py), [forms/PasswordForm.py](forms/PasswordForm.py)

## User Form Implementation

The `UserForm` class defined in `forms/UserForm.py` is used to create and edit user information. It leverages Flask-WTF for form handling and validation.

### Form Fields

The UserForm includes the following fields:

| Field | Type | Description | Validators |
|-------|------|-------------|------------|
| username | StringField | User's identifier | DataRequired |
| image | StringField | Avatar image path/URL | None |
| role | SelectField | User's role with predefined options | DataRequired |
| home_page | StringField | User's landing page | None |
| apikey | StringField | Authentication key | None |
| timezone | StringField | User's timezone | None |
| submit | SubmitField | Form submission button | N/A |

The role field is particularly important as it offers four predefined options:
- "user": Standard user
- "guest": Guest user with limited access
- "editor": User with content editing privileges
- "admin": Administrator with full system access

```mermaid
graph TD
    subgraph "UserForm Structure"
        A["UserForm Class"] --> B["username (Required)"]
        A --> C["image"]
        A --> D["role (Required)"]
        A --> E["home_page"]
        A --> F["apikey"]
        A --> G["timezone"]
        A --> H["submit button"]
        
        D --> D1["user"]
        D --> D2["guest"]
        D --> D3["editor"]
        D --> D4["admin"]
    end
```

**Diagram: UserForm Field Structure**

Sources: [forms/UserForm.py:6-13](forms/UserForm.py)

## Password Management Form

The `PasswordForm` class defined in `forms/PasswordForm.py` is specifically designed for password change operations. It's simpler than the UserForm but includes important validation for password confirmation.

### Form Fields

The PasswordForm includes the following fields:

| Field | Type | Description | Validators | Widget |
|-------|------|-------------|------------|--------|
| password | StringField | New password | DataRequired | PasswordInput |
| repeat_password | StringField | Password confirmation | DataRequired | PasswordInput |
| submit | SubmitField | Form submission button | N/A | Default |

The password fields use the `PasswordInput` widget with `hide_value=False`, which allows toggling visibility of the password during entry.

```mermaid
flowchart LR
    subgraph "Password Change Flow"
        A["User accesses\npassword form"] --> B["User enters\nnew password"]
        B --> C["User confirms\npassword"]
        C --> D["Form validation"]
        D -- "Passwords match" --> E["Password\nupdated"]
        D -- "Passwords don't match" --> F["Error\ndisplayed"]
        F --> B
    end
```

**Diagram: Password Change Process**

Sources: [forms/PasswordForm.py:6-9](forms/PasswordForm.py)

## Form Validation and Processing

Both forms use WTForms validators to ensure data integrity:

1. The `DataRequired()` validator ensures critical fields are not submitted empty
2. The SelectField for roles restricts input to the predefined choices
3. When forms are submitted, server-side validation occurs before processing

While not explicitly defined in the form classes, the form processing likely includes:

1. Validation of input data
2. Transformation of data if needed (e.g., password hashing)
3. Updating the user object in the database
4. Providing feedback to the user interface

```mermaid
sequenceDiagram
    participant UI as "User Interface"
    participant Form as "Form Class"
    participant Controller as "Controller Logic"
    participant DB as "Data Store"
    
    UI->>Form: User submits form data
    Form->>Form: Client-side validation
    Form->>Controller: Submit validated data
    Controller->>Form: Server-side validation
    
    alt Validation fails
        Form-->>UI: Return errors
    else Validation succeeds
        Controller->>DB: Update user data
        DB-->>Controller: Confirmation
        Controller-->>UI: Success response
    end
```

**Diagram: Form Processing Sequence**

Sources: [forms/UserForm.py](forms/UserForm.py), [forms/PasswordForm.py](forms/PasswordForm.py)

## Integration with Templates

The forms defined in these files are used in corresponding HTML templates:

- `UserForm` is used in the user.html template for creating and editing users
- `PasswordForm` is used in the password.html template for changing passwords

The forms are instantiated in the controller logic, populated with existing data when editing a user, and then passed to the templates for rendering.

## Technical Implementation Notes

Both forms extend the `FlaskForm` class from Flask-WTF, which provides:

1. CSRF protection
2. Form validation
3. Error handling
4. Integration with Flask's request handling

The implementation follows a standard pattern for Flask applications:

1. Define form classes with appropriate fields and validators
2. Instantiate forms in route handlers
3. Populate forms with existing data when editing
4. Validate submitted form data
5. Process valid form submissions to update data

Sources: [forms/UserForm.py:1-3](forms/UserForm.py), [forms/PasswordForm.py:1-4](forms/PasswordForm.py)