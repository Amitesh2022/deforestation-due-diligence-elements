# Deforestation Due Diligence Elements

## One-sentence benefit

Helps supply-chain teams prove that regulated commodities are not linked to deforestation.

## Live demo

[Watch the product demo](docs/demo.webm).

## Screenshots

![Deforestation Due Diligence Elements](docs/screenshot.png)

## Main features

- Search commodity due-diligence cases.
- Add a new evidence review.
- See urgent cases and approval progress.
- Move cases through review and approval.

## Technology used

Lit and standard Web Components run the web experience. Java and Spring Boot provide the shared service.

## Installation instructions

Run `cd backend && mvn spring-boot:run`. In another terminal run `npm install` and `npm run dev`.

## Commercial licensing/contact

For commercial use or questions, contact the owner through the GitHub profile or repository issues.

## Business problem and users

Companies need clear origin and geolocation evidence for commodities such as cocoa, coffee and wood. Importers, suppliers and compliance teams use this product to coordinate that proof.

## Key workflows

Review the case list, search a commodity, add a case, assign ownership and follow it to approval.

## Lit and Web Components highlights

Reusable browser components keep their own design and can work in many kinds of websites. They share information through clear properties and events.

## Java backend highlights

The Java service lists, searches, creates and updates real due-diligence records. It checks requests, gives clear errors, has a health check and includes tests.

## Architecture and state flow

The browser components call the Java service. The service checks and stores each case, then returns the result so the components update.

## Accessibility and responsive behaviour

Clear labels, keyboard-friendly controls, readable status text and flexible layouts support different users, screens and host pages.

## Verification commands

Use `npm test`, `npm run build` and `cd backend && mvn test package`.

## Project structure

`src` contains reusable components, `backend` contains Java, and `docs` contains the media.

## Tradeoffs

The example stores data in memory. A live service would use protected accounts, maps, official declarations and signed evidence.

## Roadmap

Add geolocation maps, supplier evidence, risk scoring, declaration exports, audit history and multilingual guidance.
