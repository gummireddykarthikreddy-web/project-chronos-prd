# Project Chronos: Last-Mile Delivery Optimization (Swiggy) ⏱️🚀

**[View the Live PRD & Wireframes Here](https://gummireddykarthikreddy-web.github.io/project-chronos-prd/)**

## 📌 Overview
This repository contains a technical Product Requirement Document (PRD) and system architecture design aimed at optimizing food delivery logistics. The project tackles three core bottlenecks in the food delivery ecosystem:
1. Inaccurate static restaurant prep times.
2. Inefficient order batching causing driver wait times.
3. Last-mile navigation friction at complex apartment layouts.

## 🛠️ Core Features Designed
*   **Dynamic Prep-Time Engine (ML Model):** A predictive framework replacing static 15-minute timers with dynamic ETAs based on live kitchen load, order complexity, and historical baselines.
*   **Prep-Aware Smart Batching:** A routing logic system that evaluates secondary order assignments based on predictive prep synchronization, aiming for zero-wait-time for delivery partners.
*   **100m Micro-Navigation (Geofencing):** A frontend last-mile solution prompting users for exact gate pins and reference photos, triggered via geofence for the driver.

## 🏗️ Technical Architecture Focus
*   Microservices Data Flow (Order Management -> ML Prep Engine -> Geospatial Routing -> Driver UI)
*   Event-driven dispatch logic delaying driver assignment until `T = Predicted Prep Time - Travel Time`.

## 🎨 Interactive Mockups
High-fidelity wireframes are embedded within the live document, showcasing:
*   Customer Checkout modifications for accurate geospatial pins.
*   Driver App UI for zero-wait batching notifications.
*   Last-mile geofence-triggered navigation UI.
