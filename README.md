# Cairn

A personal TODO service. Manage TODOs through a Next.js UI or by sending an email to a dedicated address.

## Stack

- **Frontend**: Next.js on Vercel
- **Backend**: AWS API Gateway (HTTP API) + Lambda + DynamoDB
- **Email ingest**: AWS SES inbound &rarr; S3 &rarr; Lambda
- **Region**: eu-west-2 (London)
- **IaC**: Terraform
- **Language**: TypeScript

## Status

In design. See `docs/superpowers/specs/` for the agreed design.
