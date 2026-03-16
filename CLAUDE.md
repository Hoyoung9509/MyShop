# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run

```bash
# Build WAR file
mvn clean package

# Output: target/ch4-1.0.0-BUILD-SNAPSHOT.war
# Deploy the WAR to Tomcat 9+
```

**Prerequisites:** JDK 21, Maven, MySQL, Tomcat 9+

**Database setup:**
1. Create MySQL database `loginout`
2. Run SQL scripts from `src/main/resources/`
3. Update credentials in `src/main/resources/application.properties`
4. Update SMTP credentials in `src/main/resources/mail.properties`

## Architecture

**Spring MVC 5.3.30** web application using traditional XML-based configuration.

**Request flow:**
```
HTTP → DispatcherServlet → Controller → Service → DAO/Mapper → MySQL
                                                              ↓
HTTP ← JSP View ←────────────────────────────────────────────
```

**Package structure:** `com.fastcampus.shop`
- `controller/` — 16 Spring MVC controllers (one per feature area)
- `service/` + `service/impl/` — Business logic interfaces and implementations
- `dao/` — MyBatis mapper interfaces (some traditional DAO, some direct mapper pattern)
- `dto/` — 18 DTOs passed between layers
- `domain/` — Additional domain objects
- `AppConfig/` — Java-based config (BCrypt, JavaMail beans)

**Spring XML config files** in `src/main/webapp/WEB-INF/spring/`:
- `root-context.xml` — DataSource, SqlSessionFactory, TransactionManager
- `servlet-context.xml` — MVC config, ViewResolver, component scan for controllers
- `applicationContext.xml` — Alternative config with properties integration

**MyBatis** XML mappers live in `src/main/resources/mappers/` with corresponding Java interfaces in `dao/`.

## Key Feature Notes

- **Authentication**: Session-based (not Spring Security filters). BCrypt via `AppConfig`. Login attempt tracking with account lock after 3 failures.
- **Cart**: Session-backed for guests, DB-backed for members.
- **Email verification**: JavaMail with Mailtrap SMTP (sandbox) — update `mail.properties` for real SMTP.
- **Mixed DAO patterns**: Some DAOs use traditional interface+impl, others use MyBatis mapper interfaces directly.
- **Two DataSource beans** exist in `root-context.xml` (`dataSource`, `dataSourceSecondary`) — check which is active before modifying DB config.
