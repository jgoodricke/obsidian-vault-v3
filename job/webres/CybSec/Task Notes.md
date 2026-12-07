## Agent Notes

Confirmed decisions

- Use a Microsoft 365 demo tenant and synthetic directory users and devices so developers can control the test data without using client data.
- Keep production tenant setup outside development. A different department handles production onboarding.
- Prepare the test tenant selected in WEB-161 and hand over authorised access without credentials in the ticket.
- This setup is required for live import tests. Development with fixtures can continue.

Agent decisions

- Keep the setup separate from WEB-161 because it selects a test tenant but does not prepare it or grant access.