# Dashwise for Unraid: Your Homelab Dashboard

Dashwise is a self-hosted homelab dashboard that brings all your tools, links, and monitoring into one place with a clean and customizable interface.  

> **Disclaimer:** This app is under active development. Some features may change, and new integrations are planned.  

---

## Features
- **GUI Editing:** Manage links, wallpapers, and settings directly via the web interface.  
- **Built-in Authentication:** Dashwise includes authentication via PocketBase.  
- **SSO Support (OIDC):** Works with PocketId and other OIDC providers.  
- **Links & Groups:** Organize your important links for quick access.  
- **Monitor Links:** Optional uptime monitoring for your endpoints.  
- **Glanceables:** Customizable one-line widgets next to the clock.  
- **Wallpapers:** Upload directly or mount custom wallpapers via Unraid.  
- **Spotlight-like Search:** Press Ctrl+K to search your links and integrations.  
- **Integrations:** Currently supports Karakeep; more planned.

---

## Installation on Unraid

Dashwise consists of **three containers**, each with its own template:

1. **PocketBase** – the database backend. Requires persistent storage.  
2. **Dashwise (frontend)** – the web dashboard interface.  
3. **Jobs** – background jobs and schedulers for monitoring and indexing.  

### Steps:

1. Open **Community Apps** on your Unraid server.  
2. Search for **Dashwise** and install the three templates **in order**:  
   1. `pocketbase`  
   2. `dashwise`  
   3. `jobs`  
3. Configure environment variables in each template as needed.  
4. Start all containers. Dashwise should now be accessible via the frontend WebUI port.

---

## Environment Variables

### **PocketBase**
| Name | Default | Description |
| --- | --- | --- |
| PB_ADMIN_EMAIL | `default@dashwise.local` | Admin email for PocketBase |
| PB_ADMIN_PASSWORD | `DashwiseIsAwesome` | Admin password for PocketBase |

### **Dashwise (Frontend)**
| Name | Default | Description |
| --- | --- | --- |
| PB_ADMIN_EMAIL | `default@dashwise.local` | Admin email for PocketBase |
| PB_ADMIN_PASSWORD | `DashwiseIsAwesome` | Admin password for PocketBase |
| NEXT_PUBLIC_PB_URL | `http://pocketbase:8090` | Internal PocketBase URL |

### **Jobs**
| Name | Default | Description |
| --- | --- | --- |
| PB_URL | `http://pocketbase:8090` | Internal PocketBase URL |
| DASHWISE_URL | `http://dashwise:3000` | Dashwise frontend URL |
| PB_ADMIN_EMAIL | `default@dashwise.local` | Admin email for PocketBase |
| PB_ADMIN_PASSWORD | `DashwiseIsAwesome` | Admin password for PocketBase |
| SEARCHITEMS_SCHEDULE | `*/10 * * * *` | Cron schedule for search indexing |
| MONITORING_INDEXER_SCHEDULE | `*/10 * * * *` | Cron schedule for monitoring indexer |
| MONITORING_RUNNER_SCHEDULE | `*/1 * * * *` | Cron schedule for monitoring runner |
| ALLOW_SSL | `false` | Enable SSL for internal services |

> **Tip:** Only PocketBase requires persistent storage. Frontend and Jobs containers can remain ephemeral.

---

## WebUI

- **Dashwise frontend:** `http://[UNRAID-IP]:3016`  
- **Jobs:** No UI  
- **PocketBase admin panel:** `http://[UNRAID-IP]:8092/_/`  

---

## Tech Stack
- Frontend & API: Next.js  
- Backend: PocketBase  

---

## Contributions & Support
- [GitHub Repository](https://github.com/andreasmolnardev/dashwise-next)  
- Feel free to submit issues or contribute via PR.  
