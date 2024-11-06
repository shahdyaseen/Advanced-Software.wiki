# Overview
This page provides detailed information about the security configuration of the Rental project, focusing on the components and configurations within the security.config package.
# Components
`Services.UserServices`
The Services.UserServices class is responsible for configuring the application's security-related beans. Key Points:
* **CustomUserDetailsService**: Custom implementation to fetch user details from the database.
* **PasswordEncoder**: Uses `BCryptPasswordEncoder` for hashing passwords.
* **CustomOAuth2UserService**: Configured with the custom UserDetailsService and a password encoder.
* **JWTService**: to generate JSON token.


**JwtAuthenticationFilter**:

This filter intercepts incoming requests to validate JWT tokens and authenticate users. Key Points:
* **CustomUserDetailsService** : Loads user details to verify the token and set up user authentication.


**UserServices**
The `EmailService` class configures the email of users for the application. Key Points:
* **JavaMailSender**: send email notification when user login or creat account.

# Conclusion:
The `security.config` package provides a comprehensive security setup for the Rental project, utilizing Spring Security and JWT for authentication and authorization. This setup enhances the overall security and scalability of the Rental platform.








