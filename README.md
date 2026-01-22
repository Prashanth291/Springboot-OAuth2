# Spring Boot OAuth2 Authentication

A Spring Boot application demonstrating OAuth2 social login integration with Google and GitHub authentication providers.

## 📋 Overview

This project showcases a simple yet effective implementation of OAuth2 authentication using Spring Security. Users can authenticate using their Google or GitHub accounts to access the application.

## ✨ Features

- **OAuth2 Social Login**: Support for Google and GitHub authentication
- **Spring Security Integration**: Secured endpoints with modern Spring Security configuration
- **Simple REST API**: Clean RESTful endpoint structure
- **Environment-based Configuration**: Secure credential management using environment variables

## 🛠️ Technologies Used

- **Java 21**
- **Spring Boot 4.0.1**
- **Spring Security OAuth2 Client**
- **Maven** - Dependency management and build tool

## 📸 Screenshots

### OAuth Provider Selection
![OAuth Menu Interface](Screenshots/Menu-Interface.png)

### Google Authentication
![Google Login Interface](Screenshots/Google-Interface.png)

### GitHub Authentication
![GitHub Login Interface](Screenshots/Github-Interface.png)

## 🚀 Getting Started

### Prerequisites

- Java 21 or higher
- Maven 3.6+
- Google OAuth2 credentials ([Google Cloud Console](https://console.cloud.google.com/))
- GitHub OAuth2 credentials ([GitHub Developer Settings](https://github.com/settings/developers))

### Configuration

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd SpringOAuth2
   ```

2. **Set up OAuth2 Credentials**

   Create the following environment variables:
   
   ```bash
   # Google OAuth2
   GOOGLE_CLIENT_ID=your-google-client-id
   GOOGLE_CLIENT_SECRET=your-google-client-secret
   
   # GitHub OAuth2
   GITHUB_CLIENT_ID=your-github-client-id
   GITHUB_CLIENT_SECRET=your-github-client-secret
   ```

3. **Configure OAuth2 Redirect URIs**

   - **Google**: Add `http://localhost:8080/login/oauth2/code/google` to authorized redirect URIs
   - **GitHub**: Add `http://localhost:8080/login/oauth2/code/github` to authorization callback URL

### Running the Application

```bash
# Using Maven Wrapper (recommended)
./mvnw spring-boot:run

# Or using Maven
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## 📂 Project Structure

```
SpringOAuth2/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/security/SpringOAuth2/
│   │   │       ├── SpringOAuth2Application.java
│   │   │       ├── controller/
│   │   │       │   └── HelloController.java
│   │   │       └── security/
│   │   │           └── SecurityConfig.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/
│           └── com/security/SpringOAuth2/
│               └── SpringOAuth2ApplicationTests.java
├── Screenshots/
│   ├── Menu-Interface.png
│   ├── Google-Interface.png
│   └── Github-Interface.png
└── pom.xml
```

## 🔒 Security Configuration

The application uses Spring Security with OAuth2 login configured to:
- Require authentication for all endpoints
- Support multiple OAuth2 providers (Google and GitHub)
- Handle OAuth2 authorization code flow automatically

## 🌐 API Endpoints

| Endpoint | Method | Description | Authentication |
|----------|--------|-------------|----------------|
| `/` | GET | Welcome message | Required |
| `/login` | GET | OAuth2 login page | Public |
| `/logout` | POST | Logout endpoint | Authenticated |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.


## 👤 Author

Created as a demonstration of Spring Boot OAuth2 integration.

## 🙏 Acknowledgments

- Spring Security team for excellent OAuth2 support
- Google and GitHub for providing OAuth2 authentication services
