# Big Receptionist Agent

Gini answers when you can't, and books the job. Part of the Agints "Big [Job] Agent" series, alongside Big Documents Agent.

Turn missed calls into booked appointments. See who called while you were busy, queue a callback with a script you've approved, and book a confirmed time in your calendar.

## What's inside

Four skills, each built for one kind of business:

- **Missed Call Rescuer for HVAC:** turn missed HVAC calls into booked service visits.
- **Consult Booker for Med Spas:** turn missed calls into booked consultations.
- **Salon Rebooker:** turn missed salon calls into booked appointments.
- **Intake Taker for Law Firms:** turn missed calls into booked intake appointments.

## What it connects to

The skills use the Big Receptionist Agent connector, a remote service run by the Agints team at `https://revenue.agints.com/mcp`. It reads your account's missed calls, books appointments you confirm, and queues callbacks only to callers with recorded consent. Booking and callback details are sent to that service; nothing is sent anywhere else. The plugin runs no local code and installs no packages.

Every booking and callback needs your confirmation first. The skills don't diagnose, give legal advice, or collect medical history.

## Install in Claude Code

```
/plugin marketplace add Mikey-Rodriguez/agints-claude-plugins
/plugin install agints-gini@agints
```

## Support

Built and supported by the Agints team: info@agints.com, [agints.com/support](https://agints.com/support/). Learn more at [agints.com/free](https://agints.com/free).
