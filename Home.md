## Overview

This project is the modernisation and extension of a web-based event venue booking platform, developed as an undergraduate thesis. The work builds upon a prior thesis (original conception and implementation) and substantially expands it with a redesigned UI/UX, a dedicated search layer, stricter booking rules, and full DevOps automation.
The platform allows venue owners to register their spaces, define sub-spaces (rooms or zones) with specific capacities, and create events on top of them. Users can search for events using free-text queries, date ranges, and type or location filters, then complete bookings with immediate real-time availability checks.
The core focus of the thesis is reliability, usability, and performance — ensuring that the search and booking flow is fast, intuitive, and secure.

## Technology Stack

.NET 8.0 (LTS) & ASP.NET Core — upgraded from .NET 6.0 for improved performance and long-term support
Entity Framework Core — database access, migrations, and concurrency-safe operations
ASP.NET Core Identity — authentication and authorisation with roles and access policies
Elasticsearch — search layer supporting fuzzy matching, autocomplete, and optional geo-spatial filters
Docker — fully containerised services for consistent development and production environments
CI/CD pipelines + Watchtower — automated build and deployment; new versions are rolled out to production automatically upon every release


## Core Features

* Venue and sub-space management with capacity definitions
* Intelligent event search with fuzzy matching, autocomplete, and filters (type, date, location)
* Real-time booking with instant availability validation and zero-oversell concurrency control
* Role-based access control for venue owners, regular users, and administrators
* Fully redesigned UI/UX focused on clarity and ease of use
* Complete REST API with documented endpoints, data model mappings, and deployment instructions


## Performance Results

All benchmarks were conducted against a synthetic dataset of approximately 50,000 events.
MetricResultSearch response latency (p95)< 300 msBooking confirmation time (p95)≈ 210 msOversell events (under concurrent load)0Usability score (SUS)82 / 100

## DevOps & Deployment

The platform follows a fully automated software delivery lifecycle. Every commit triggers a CI/CD pipeline that builds, tests, and publishes a new Docker image. Watchtower runs as a companion container in production and automatically detects and applies new image versions — eliminating manual deployment steps. Full deployment instructions are available in the Deployment Guide section of this wiki.

## Future Roadmap

The following extensions are planned for future development:

1. Online payments — integration with a payment gateway for in-platform transactions at booking time
2. Map-based geo search — interactive map UI for discovering nearby venues using spatial queries
3. PWA / Mobile — Progressive Web App support or a dedicated mobile client for on-the-go access
4. Hybrid semantic search — combining keyword search (BM25) with vector-based semantic similarity for more relevant, natural-language results