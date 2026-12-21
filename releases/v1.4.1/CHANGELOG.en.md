# v1.4.1 Changelog

Release date: 2026-12-18

## Highlights

- Added a unified entry point for tower, shell, chassis, and camera/power-board maintenance services, including startup, shutdown, health checks, and port avoidance.
- Modules can be opened independently from the test center while preserving the current feature page, safely restorable forms, check results, and backend session state. Passwords are never stored and device commands are not replayed automatically.
- Centralized Chinese, English, and German interface switching in the test center and synchronized the selected language with already opened test and maintenance modules.
- Added downloadable tower, shell, and camera-maintenance reports, separated runtime caches from application scripts, and added multilingual shell report attachments with history access.
- Updated tower acceptance naming, report entry points, the onboarding guide, the 3D project preview, module navigation, and computer-migration instructions.
- Added launch queuing, external-service reuse protection, localhost re-registration, and responsive layout checks.

## Validation

- Full-platform integration: 20 checks passed;
- Cross-platform browser workflows: 10/10 passed with no JavaScript errors;
- Shell report delivery: 23/23 passed;
- Camera maintenance bridge: 40/40 passed;
- 3D preview: 12 checks passed;
- Onboarding guide screenshots: 9 checks passed and 5 screenshots updated.

Regression used isolated loopback services and sample data. No real robot connection, power-on, motion, recording, display-pattern, or flashing action was executed.
