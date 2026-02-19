## Risk Table

| #  | Description / Impact                                   | Prob (%) | Impact (L, M, H, VH) | Risk Code | Mitigation Plan / Contingency Plan                                | Status (to be checked periodically) |
|----|------------------------------------------------------|----------|----------------------|-----------|----------------------------------------------------------------|------------------------------------|
| 01 | **Team Availability:** Personal constraints (reserve duty, maternity leave, etc.) affecting the development pace. | 60% | H (3) | 1.8 | Cross-train team members on critical tasks and maintain a flexible schedule.| Monitored |
| 02 | **Technological Gap:** Learning new tools (like React) while actively developing the system.| 60% | M (2) | 1.2 | Allocate specific time in the project schedule for the learning curve and use proven open-source libraries to accelerate implementation. | Planned |
| 03 | **System Adoption:** Stakeholders preferring existing tools (Excel) over the new application. | 40% | VH (4) | 1.6 | Conduct early reviews to demonstrate specific advantages and efficiency gains over current Excel workflows. | Planned |
| 03 | **System Adoption and Customer Satisfaction:** Stakeholders preferring Excel over the new system or requesting late design or adjustments changes. | 40% | VH (4) | 1.6 | Use frequent feedback loops to validate features early and demonstrate efficiency gains over current Excel workflows. | Planned |
| 04 | **External Dependencies:** Failures in syncing with Google Calendars or Gmail. | 60% | H (3) | 1.8 | Handle connection failures gracefully in the code and allow users to manually trigger updates if automatic syncing fails. | Planned |
| 05 | **Customer Satisfaction:** Late-stage requests for feature adjustments or design tweaks from the NGO. | 40% | M (2) | 0.8 | Use frequent feedback loops to validate features early and set a strict deadline for final design adjustments. | Monitored |
 
## Monitoring & Review

- **Weekly** review of high-risk items  
- **Monthly** review of medium-risk items  
- **Immediate** review upon incident occurrence