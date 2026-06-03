# GSoC 2026 Proposal: Edit Request Wizard

## Personal Information

| Field | Information |
|-------|-------------|
| **Name** | Ifeanyi Chima |
| **Email** | chimaifeanyi29@gmail.com |
| **GitHub** | [https://github.com/masterifeanyi](https://github.com/masterifeanyi) |
| **Timezone** | UTC+1 |
| **Typical working hours** | 10 AM - 6 PM local time |

## Project Overview

The Edit Request Wizard aims to make Wikipedia editing more accessible by creating a step-by-step form that guides beginners through submitting edit requests. Currently, the process is confusing, with multiple rules about reliable sources, formatting, and policies. This project will lower the barrier to entry for new contributors.

## Microtasks Completed

I have completed the following microtasks to demonstrate my understanding and skills:

### Microtask #3: Quote Form with Validation

**Description:** Built a form that allows users to input a quote from a source, with comprehensive validation including:
- Empty quote detection
- Minimum/maximum length requirements (10-2000 characters)
- Letter content verification
- Placeholder text detection (e.g., "lorem ipsum")

**Bonus Features:**
- Modal popup on successful submission showing the quote in italics
- Integration with the validation API
- Fallback message when quote verification is unavailable

**Repository:** [https://github.com/masterifeanyi/edit-request-quote-form](https://github.com/masterifeanyi/edit-request-quote-form)

**Technologies:** HTML, CSS, JavaScript (vanilla)

### Microtask #4: URL Validation API

**Description:** Built a Node.js/Express backend API that validates URLs with:
- Search engine result page detection (Google, Bing, DuckDuckGo, Yahoo, Yandex, Ecosia)
- DRY configuration-based approach for easy extension
- Special allowlist for legitimate documentation pages (e.g., Google's "How Search Works")
- Quote existence verification using JSONPlaceholder test API

**Repository:** [https://github.com/masterifeanyi/edit-request-url-validator](https://github.com/masterifeanyi/edit-request-url-validator)

**Technologies:** Node.js, Express, JavaScript

**API Endpoint:** `POST /validate-url`
**Request Body:** `{ "url": "string", "quote": "string" }`
**Response:** `{ "valid": boolean, "reason": "string", "quoteVerified": object }`

## Integration Demo

The two microtasks work together: the quote form calls the validation API to check URLs before accepting a submission. When both pass, a modal confirms success.


![a screenshot of the working modal ](image.png)

## Proposed Timeline

| Week | Tasks |
|------|-------|
| **Week 1** (Community Bonding) | Meet mentors, finalize UI mockups, set up development environment |
| **Week 2-3** | Build frontend form components (based on Microtask #3) |
| **Week 4-5** | Build backend validation service (based on Microtask #4) |
| **Week 6** | Integrate frontend with backend API |
| **Week 7** | Create Wikipedia User Script wrapper |
| **Week 8** | Testing and bug fixes |
| **Week 9** | Documentation and user guide |
| **Week 10** | Final polish and submission |

## Why Me?

- **Frontend experience:** I have hands on experience with HTML, CSS, and JavaScript through teaching web development at NIIT, building personal projects, and actively exploring frontend engineering opportunities. My experience is strongly project based, with a focus on creating responsive user interfaces, solving real development problems, and understanding how design and code work together. Beyond coding, I also have UI/UX knowledge, which helps me think about usability and user experience while building products. I am continuously expanding my skills through open source exploration, internships, and real world development work.
- **Backend experience:** I have experience with Node.js and Express, having built a URL validation API for a personal project. I have also worked on a Node.js project for a startup, where I was responsible for building a RESTful API using Node.js and Express. I have a good understanding of how to structure and organize code, and I am familiar with best practices for writing clean, maintainable code. I am also familiar with databases, having worked with MongoDB and PostgreSQL in the past. I am confident that I can contribute to the backend development of the Edit Request Wizard project.

- **Attention to detail:** My microtasks show thorough validation and error handling
- **Understanding of the problem:** I personally experienced the confusion of edit requests (Microtask #1)

## Availability

I will be available for **40 hours per week** throughout the coding period. I have no exams or major conflicts during this time.

## Additional Notes

I understand that this project has received strong applications. I am prepared to work hard and learn quickly. Even if not selected, this experience has already taught me valuable skills about API design and frontend validation.

---

*Thank you for considering my application!*