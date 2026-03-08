# Quick Start (10 Minutes)

## Goal

Get one domain and one subdomain online quickly.

## Prerequisites

- DomNexDomain is running as a service
- Ports `80` and `443` are forwarded to your server
- If you use SSH Bastion, forward port `2222` to your DomNexDomain server
- You can access the admin endpoint

## Step 1: Complete first-boot setup (fresh install only)

- Open admin UI
- If setup assistant appears, unlock with OTS and complete first admin creation
- If login already appears, continue to Step 2

## Step 2: Log in

- Sign in with your admin account

## Step 3: Add a domain

- Go to `Domains`
- Start the Domain Wizard
- Choose provider (`Cloudflare`, `Strato`, `manual`)
- Follow the DNS instructions and complete preflight checks

## Step 4: Add a subdomain

- Go to `Subdomains`
- Select an existing domain
- Enter subdomain name (for example `app`)
- Enter internal target (for example `http://192.168.1.20:3000`)
- Optional: enable `SSH Bastion` (admin only) to register this FQDN in SSH Bastion flow without a manual upstream field
- For Bastion access, connect via `<fqdn>:2222` with assigned key material
- Wait for green checks, then click `Create`

## Step 5: Verify

- Open `https://<subdomain>.<your-domain>`
- If the page loads, setup is complete

## UX Note (Route Persistence)

- The Web UI stores active menu/sub-tab route state in the URL hash.
- Refresh keeps the current page context instead of jumping back to the default start page.

## Recommended next step

- Enable `Auth Page` for sensitive services
- Use `Maintenance` mode for planned changes
- Create additional user accounts instead of using only one admin
- Set retention policy in `Settings -> Advanced`
- Open `Backup` and create your first encrypted `.dnxbak` after go-live
