# Quick Start (10 Minutes)

## Goal

Get one domain and one subdomain online quickly.

## Prerequisites

- DomNexDomain is already running as a service
- Ports `80` and `443` are forwarded to your server
- You can access the Web UI

## Step 1: Log in

- Open the admin UI
- Sign in with your admin account

## Step 2: Add a domain

- Go to `Domains`
- Start the Domain Wizard
- Choose your provider (`Cloudflare`, `Strato`, `manual`)
- Follow the DNS instructions

## Step 3: Add a subdomain

- Go to `Subdomains`
- Select an existing domain
- Enter a subdomain name (for example `app`)
- Enter an internal target (for example `http://192.168.1.20:3000`)
- Optional: enable `SSH Bastion` (admin only) to register this FQDN in SSH Bastion flow without a manual upstream field
- Wait for green checks, then click `Create`

## Step 4: Verify

- Open `https://<subdomain>.<your-domain>`
- If the page loads, setup is complete

## Recommended next step

- Enable `Auth Page` for sensitive services
- Use `Maintenance` mode for planned changes without exposing half-broken services to the public
- Create additional user accounts instead of using only `admin`
- Set retention policy in `Settings -> Advanced` (start with defaults)
