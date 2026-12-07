# Online Food Ordering System

A collaborative Software Project Management Lab web application that allows customers to register or log in, browse food items, add items to a shopping cart, place orders, and track order status.

> Built with plain HTML, CSS, and JavaScript (no Django or server framework required).

## Team Members & Responsibilities

| Team Member | Role | Primary Responsibilities |
|---|---|---|
| **Student A** | Project Manager | Requirement analysis, GitHub & Asana setup, progress monitoring, status reporting, final deployment |
| **Student B** | Frontend Developer | UI design, Registration, Login, Food Menu, Shopping Cart, Order Tracking pages |
| **Student C** | Backend Developer | Database design, client/data persistence logic, order processing, system integration |
| **Student D** | Tester | End-to-end testing, order tracking verification, defect logging & regression checks |

## Features

- **Customer Registration (`register.html`)**: Name, email, and password validation with confirmation feedback.
- **Customer Login (`login.html`)**: Credential verification, error handling for invalid logins, and active session state.
- **Food Menu (`index.html`)**: Categorized food items with search, prices, descriptions, and one-click add-to-cart.
- **Shopping Cart (`index.html` drawer / section)**: Quantity adjustment, item removal, subtotal/tax calculation, and order placement.
- **Order Tracking (`orders.html`)**: Live order status progression (`Order Placed` → `Preparing` → `Out for Delivery` → `Delivered`).

## Project Management Workflow (GitHub + Asana)

- **GitHub** tracks requirements as Issues, organizes releases with Labels and Milestones, and manages code via Feature Branches (`login-feature`) and Pull Requests (`Add Login Feature`).
- **Asana** organizes Tasks (`T1`–`T9`), Subtasks, Assignees, Deadlines, Dependencies, Timeline/Gantt schedule, Workload allocation, and Status Updates.
- See [docs/ASANA_AND_GITHUB_PLAN.md](docs/ASANA_AND_GITHUB_PLAN.md) for the complete lab plan, manual Gantt chart, workload allocation table, status report, and GitHub–Asana traceability matrix.
- See [docs/asana-import.csv](docs/asana-import.csv) for a ready-to-import Asana CSV containing all sections, tasks, subtasks, dates, and descriptions.

## Running Locally

Open `index.html` directly in any modern web browser, or serve the folder with any static file server.
