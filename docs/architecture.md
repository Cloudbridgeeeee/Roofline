# Roofline: proposed AWS architecture

Roofline runs on AWS so imagery for a whole state can be processed in parallel, each client's data stays isolated in its agreed region, and every footprint and valuation can be traced to its source.

## Request flow

1. Satellite and drone imagery
2. Amazon S3
3. Step Functions
4. SageMaker AI
5. Aurora PostgreSQL
6. Location Service
7. Valuer review
8. API Gateway

## Services

### Amazon S3

**Role:** Store imagery and registers

Keeps satellite tiles, drone surveys and register extracts encrypted and versioned, with a separate prefix for each state or local government.

### AWS Step Functions

**Role:** Run imagery processing jobs

Coordinates tiling, footprint extraction, matching and valuation runs so a whole local government can be processed reliably in parallel.

### Amazon SageMaker AI

**Role:** Train and host vision and valuation models

Trains footprint, roof-type and valuation models on verified properties, and evaluates each new version before it maps live imagery.

### Amazon Aurora PostgreSQL

**Role:** Match footprints to parcels

Stores footprints, parcels and the property register with spatial indexes, so structures can be matched to records and changes found quickly.

### Amazon Location Service

**Role:** Show maps and plan visits

Renders property maps in the workspace and helps group field verification visits by ward and route.

### Amazon API Gateway

**Role:** Serve the valuation API

Exposes the per-property lookup for lenders and valuers, with authentication, usage metering and a log of every request.

## Principles

- **Data stays with the state**. Imagery, registers and valuations remain in the AWS region agreed with each client, isolated from others.
- **Every figure is traceable**. Each proposal links to the image, footprint and comparables behind it, so it can be checked and challenged.
- **Scales to a whole state**. Parallel processing handles new imagery for large areas without idle infrastructure.

## Safeguards

- **Valuers and officers confirm**. Roofline proposes valuations and lists unbilled properties. Qualified valuers and revenue officers confirm every assessment before any bill is issued.
- **Owners keep the right to object**. Assessments follow the normal notice and objection process, with the evidence available to the owner.
- **Evidence on every property**. Each record shows the imagery, footprint, confidence and comparables used, so mistakes can be spotted and fixed.
- **Privacy and least privilege**. Imagery is used to map buildings, not people. Role-based access, encrypted data and a full audit log.

## MVP scope

We start with a single local government area. Roofline maps every visible building from recent imagery, matches it to your register, and proposes valuations for a sample of wards that your valuers review against field visits.

- Imagery processing for one LGA
- Footprint and roof-type extraction
- Register matching and unbilled list
- Valuation proposals for sample wards
- Pilot findings report
