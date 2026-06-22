# Neon Fortress VPN

## Private WireGuard VPN Infrastructure

A lightweight and secure VPN infrastructure project built using WireGuard on Ubuntu Server. The project demonstrates VPN deployment, cryptographic key management, tunnel configuration, and secure network communication.

## Project Overview

This project was developed to understand the fundamentals of VPN technologies and secure remote access. WireGuard was deployed on Ubuntu Server and configured with a dedicated VPN interface for encrypted communication.

## Technologies Used

* Ubuntu Server 24.04 LTS
* WireGuard
* Linux Networking
* VMware Workstation

## Features

* Secure VPN tunnel creation
* Cryptographic public/private key authentication
* Dedicated VPN interface (wg0)
* UDP Port 51820 configuration
* Lightweight and high-performance VPN deployment

## Configuration

VPN Interface:

* Interface Name: wg0
* VPN Network: 10.10.10.0/24
* Server IP: 10.10.10.1
* Listening Port: 51820

## Screenshots

Screenshots demonstrating installation, configuration, and VPN deployment are available in the Screenshots folder.

## Skills Demonstrated

* Linux Administration
* Network Security
* VPN Deployment
* WireGuard Configuration
* Infrastructure Hardening
* Troubleshooting and Validation

## Architecture

![Architecture Diagram](Architecture/architecture-diagram.png)


## Project Outcome

Successfully deployed a functional WireGuard VPN server on Ubuntu and validated secure tunnel creation through the wg0 interface.


