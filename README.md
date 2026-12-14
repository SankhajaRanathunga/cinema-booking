# Cinema Booking System

PUSL3120 Full-Stack Development group project.

## Team

| Role | Name | Entity (CRUD) |
|---|---|---|
| DevOps, cloud, GitHub, architecture | Sankhaja | Audit log |
| UI | Thashi | Reviews and ratings |
| Backend 1 | Sandeepa | Users and auth |
| Backend 2 | Kavindya | Bookings and WebSockets |
| Tester and documenter | Gayathma | Offers and coupons |
| Frontend 1 | Jeewa | Movies |
| Frontend 2 | Sayumi | Screenings and seat selection |

## Folders

```
frontend/            React app
services/auth/       Auth service
services/catalog/    Movies, screenings, reviews, coupons
services/booking/    Bookings and WebSockets
gateway/             nginx config
docs/                report, diagrams, evidence
.github/             CI workflows, CODEOWNERS, PR template
```

## How we work

- Branch names: `feature/<area>-<thing>`, for example `feature/auth-login`
- Pull `main` → work on your branch → push → open a pull request → 1 review → merge
- Nobody pushes straight to `main`
