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







