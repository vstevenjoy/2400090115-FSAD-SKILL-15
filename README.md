# Skill 15 - Implementing JWT-Based Authentication & Role Authorization

Spring Boot backend with JWT login and role-based authorization for `ADMIN` and `EMPLOYEE`.

## Demo Users
- `admin` / `admin123` -> `ADMIN`
- `employee` / `employee123` -> `EMPLOYEE`

## Run
```bash
cd "/Users/avinashreddypadala/FULL STACK SKILL/Skill-15/backend"
mvn spring-boot:run
```

## Test Flow
1. `POST /login` with username and password to receive a JWT.
2. Use `Authorization: Bearer <token>` for secured endpoints.
3. Test:
   - `POST /admin/add`
   - `DELETE /admin/delete`
   - `GET /employee/profile`
