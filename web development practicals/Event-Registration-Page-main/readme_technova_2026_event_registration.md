# TechNova 2026 — Online Event Registration Page

A responsive, modern HTML5 online event registration webpage for **TechNova 2026** (Annual College Tech & Cultural Fest), featuring native HTML5 form validation, accessible category selection, an interactive Terms & Conditions modal, and an instant **Digital Event Pass** confirmation view.

## Project Structure

```text
online-event-registration/
├── event_registration.html      # Complete HTML5 registration page (Tailwind CSS, SVG emblem & JS)
└── README_event_registration.md # Project documentation
```

## Requirements Implemented

- **Event Heading & Description:** Features a main `<h1>` heading, custom inline SVG event emblem, event summary, and an event details bar (Date, Venue, and Entry).
- **Participant Form Fields:**
  - **Full Name:** `<input type="text">` with `required` and `minlength="2"`.
  - **Email Address:** `<input type="email">` with `required`.
  - **Phone Number:** `<input type="tel">` with `required` and `pattern="[0-9]{10}"` for 10-digit validation.
  - **Date of Birth:** `<input type="date">` with `required`, `min="1990-01-01"`, and `max="2012-12-31"`.
- **Event Category Selection:** Accessible radio buttons grouped inside `<fieldset>` and `<legend>` covering four categories (*AI & Coding Hackathon*, *Web Design Sprint*, *Robotics Showdown*, and *Cultural & Dance Showcase*).
- **Terms & Conditions:** Required `<input type="checkbox">` paired with an interactive modal displaying the event rules.
- **Submit & Reset Buttons:** Native `<button type="submit">` and `<button type="reset">` controls.
- **Interactive Digital Event Pass:** On valid form submission, displays a confirmation card with a generated Registration ID (`TN26-XXXX`) and a summary of the participant's details, plus an option to register another participant.

## How to Run

1. Save `event_registration.html` on your computer.
2. Double-click the file or open it in any modern web browser (Chrome, Firefox, Safari, or Edge).
3. Fill out the form fields, accept the Terms & Conditions, and click **Complete Registration** to view your Digital Event Pass.

## Author

- **Name:** Priya Rani
- **GitHub:** [https://github.com/priyarani49](https://github.com/priyarani49)