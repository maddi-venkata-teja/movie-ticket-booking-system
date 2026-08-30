# Movie Ticket Booking Management Application

A comprehensive, enterprise-grade Pega application built for the National Internship Program (NIP) designed to automate, streamline, and manage end-to-end movie ticket reservations and customer workflows.

---

## 📌 Project Overview
* **Application Name:** `NIP-MovieTicket-MaddiVenkataTeja`
* **Developer:** Maddi Venkata Teja
* **Organization Hierarchy:** Cinewave (Organization), MoviesTickets (Division), Default (Unit)
* **Platform:** Pega Platform / Pega App Studio & Dev Studio

---

## 🚀 Case Lifecycle Stages
The application follows a structured 5-stage lifecycle:
1. **Booking Intake:** Captures initial ticket request details.
2. **Availability:** Validates seat count and show status.
3. **Customer Approval:** Handles customer review and confirmation/cancellation branching.
4. **Booking Execution:** Manages final seat allocation and ticket generation.
5. **Resolution Stage:** Sends confirmation emails and resolves the case.

---

## 📋 User Stories Implementation (US-001 to US-010)

### **US-001: Submit Movie Ticket Request**
* **Description:** Initiates the case lifecycle by collecting essential booking parameters.
* **Implementation:** Configured form fields for Movie Name, Show Date, Show Time, and Number of Tickets with mandatory field validations.

### **US-002: Check Show Availability**
* **Description:** Ensures tickets can only be booked if seats are available.
* **Implementation:** Built an availability verification step capturing Seat Availability Status and Available Seats Count before permitting the workflow to proceed.

### **US-003: Calculate Booking Cost**
* **Description:** Automates financial computations for ticket orders.
* **Implementation:** Implemented a Declare Expression rule multiplying `.NumberOfTickets` by the unit ticket price to calculate `.TotalCost` automatically.

### **US-004: Confirm Booking Request**
* **Description:** Provides customer touchpoints for validation and approval.
* **Implementation:** Routed the review assignment to the customer persona, capturing the booking status and branching the flow based on confirmation or cancellation.

### **US-005: Maintain Movie and Show Data**
* **Description:** Structures reusable catalog data for movies and showtimes.
* **Implementation:** Created structured Data Objects containing Movie Name, Genre, Show Date, Show Time, Seat Capacity, and Pricing, linked dynamically to cases.

### **US-006: Review Booking Details**
* **Description:** Displays summary screens before final execution.
* **Implementation:** Designed a comprehensive review screen showing Movie Name, Show Timing, Number of Tickets, and Total Cost clearly to the user.

### **US-007: Process Ticket Booking**
* **Description:** Executes back-office or automated seat fulfillment.
* **Implementation:** Configured the Booking Execution stage to assign unique Ticket IDs, allocate specific seat numbers, and update the booking status.

### **US-008: Notify Booking Confirmation**
* **Description:** Automates customer communication upon case resolution.
* **Implementation:** Triggered an email correspondence rule on case resolution containing detailed booking parameters, movie titles, and seat allocations.

### **US-009: Define Booking SLA**
* **Description:** Implements time-bound governance and task escalation.
* **Implementation:** Configured Service-Level Agreements (SLAs) with a Goal of 1 day and Deadline of 2 days, ensuring priority escalation on breaches.

### **US-010: Route Booking Request by Show Type**
* **Description:** Directs work items to appropriate fulfillment queues based on ticket categories.
* **Implementation:** Created custom work queues (**Premium Queue** and **Standard Queue**) under the `Cinewave` organization structure and configured routing logic to direct premium bookings accordingly.

---

## ⚙️ Key Rules & Data Assets
* **Declare Expressions:** `CalculateTotalCost` (Computes total price)
* **Work Queues:** `Premium Queue`, `Standard Queue` (Mapped to Cinewave organization)
* **Data Objects:** `MovieShow` (Managed movie catalogs and seat metrics)
