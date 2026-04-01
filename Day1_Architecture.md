# My Spring Boot Architecture - Day 1

## Controllers (8 total)
1. AuthController
2. UserController
3. AuditController
4. OrganisationController
5. OutletController
6. UserInternalController
7. OrganisationInternalController
8. OutletInternalController

## Services (9 total)
1. AuthService
2. UserService
3. AuditLogService
4. OrganisationService
5. OutletService
6. JwtService
7. PasswordPolicyService
8. RefreshTokenService
9. SuperAdminInitService

## Repositories (5 total)
1. UserRepository
2. AuthRepository
3. OrganisationRepository
4. OutletRepository
5. AuditRepository

## Database Entities
1. User
2. Organisation
3. Outlet
4. Role
5. AuditLog
6. RefreshToken

## Key Relationships
- User (M) → (1) Organisation
- User (1) → (1) Outlet
- Organisation (1) → (M) Outlet

## Authentication Flow (Traced)
When user logs in:
1. AuthController.login() receives POST /login
2. AuthService.login() validates password + generates JWT
3. JwtService creates token with userId, email, role
4. RefreshTokenService stores refresh token
5. AuditService logs the login
6. Returns token to client
7. Client stores in localStorage
8. Next requests include: Authorization: Bearer <token>

## Key Learnings
- 3-layer architecture: Controller → Service → Repository
- JWT tokens for stateless authentication
- Password hashing (never store plain text)
- Audit logging for compliance
- Role-based access control

