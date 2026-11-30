# Practical 7 – Feedback Management Module

**Student:** Vansh Lalwani  
**Enrollment No.:** 92410103154  
**Subject:** 01CE1523 – .NET Technologies  
**Experiment 7:** Develop Feedback Management Module using MVC Layout, Partial View & Validation (HTML Helpers, Validation, Layouts).

## Framework
This practical uses classic ASP.NET MVC 5 (System.Web.Mvc) and targets .NET Framework 4.8.

## Features
- Feedback submission using MVC HTML Helpers.
- Model validation using Data Annotations.
- Shared MVC layout with navigation.
- Reusable feedback-card partial view.
- Feedback listing ordered by submission date.
- In-memory sample feedback records; no database is required.

## Run in Visual Studio
1. Use Windows with Visual Studio and the .NET Framework 4.8 Developer Pack.
2. Restore the NuGet packages listed in packages.config.
3. Open FeedbackManagement.sln.
4. Run using IIS Express.
5. Use Give Feedback to submit a new item. Valid submissions return to the All Feedback list.

## Important note
Feedback is stored in a static in-memory list. New submissions are not persisted to a database and may be lost when the application restarts or its application domain recycles.
