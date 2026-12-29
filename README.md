# Sales Multitool

A private automation and customer support assistant built to streamline e-commerce sales operations and integrate with marketplace APIs (starting with the Allegro REST API).

## Overview

**Sales Multitool** is designed to improve response times, ensure consistent communication with buyers, and reduce repetitive manual work in daily order handling. The core focus of the initial version is automating post-purchase messages and customer support workflows, while keeping the architecture modular so new sales and management features can be added over time.

## Current & Planned Features

### Customer Support & Messaging (MVP)
- **Automated Post-Purchase Responses:** Detecting new paid orders and automatically sending personalized thank-you messages, order confirmations, and shipping timeline updates.
- **Buyer Communication Support:** Assisting with recurring customer inquiries to keep response times fast and consistent.
- **Duplicate Prevention:** Tracking processed order IDs to ensure buyers never receive duplicate notifications.

### Planned Expansion (Roadmap)
- **Order Management:** Centralizing order status monitoring and internal processing notes.
- **Offer Management:** Tools for creating, updating, and monitoring marketplace listings and stock levels.
- **Workflow Automation:** Rule-based triggers connecting order events, messaging, and future fulfillment tools.

## Security & Privacy

This application is intended for private, internal use. All API credentials (`Client ID`, `Client Secret`), OAuth 2.0 tokens (`access_token`, `refresh_token`), and sensitive configuration values are stored exclusively in local environment variables (`.env`) or encrypted CI/CD secrets (e.g., GitHub Actions Secrets) and are never committed to this repository.

## Documentation & API Usage

This repository serves as the technical overview and documentation reference for the application's API integration. Future updates will include setup instructions, configuration examples, and module documentation as the project evolves.

## License

Private / Internal Use Only.
