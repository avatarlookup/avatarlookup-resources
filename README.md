# AvatarLookup resources

AvatarLookup analyzes uploaded images and looks up avatars by email address or phone number. Portrait attributes are estimates and cannot establish identity.

- **Website:** https://avatarlookup.com
- **Blog:** https://avatarlookup.com/blog
- **API documentation:** https://avatarlookup.com/api-docs
- **Pricing:** https://avatarlookup.com/pricing

## What is in this repository

This repository is the public home for AvatarLookup technical writing that is published outside the website:

- **[Issues](../../issues)** — short technical notes on integration, result interpretation and operational practice.
- **[Discussions](../../discussions)** — longer announcements and product guidance under the *Announcements* category.

The canonical version of every product fact lives on the website. Where an article and the site disagree, the site wins.

## Official API example repositories

Each repository has an OpenAPI contract, a machine-readable `product.json`, an `llms.txt` summary and runnable examples in seven languages.

| Service | Product code | Input | Minimum billable entries per file |
|---|---|---|---|
| [Email avatar analysis](https://github.com/avatarlookup/email-avatar-profile-api) | `email_profile` | email | — |
| [Image profile analysis](https://github.com/avatarlookup/image-profile-analysis-api) | `image_profile` | image | — |
| [LINE avatar analysis (bulk)](https://github.com/avatarlookup/line-bulk-profile-api) | `line_profile_batch` | Phone file | 2,000 |
| [Telegram number profile (bulk)](https://github.com/avatarlookup/telegram-bulk-number-profile-api) | `tg_profile_batch` | Phone file | 1,000 |
| [Viber number profile (bulk)](https://github.com/avatarlookup/viber-bulk-profile-api) | `viber_profile_batch` | Phone file | 500 |
| [WhatsApp avatar analysis](https://github.com/avatarlookup/whatsapp-avatar-profile-api) | `ws_profile` | phone | — |
| [WhatsApp avatar analysis (bulk)](https://github.com/avatarlookup/whatsapp-bulk-avatar-api) | `ws_profile_batch` | Phone file | 500 |
| [Zalo number profile (bulk)](https://github.com/avatarlookup/zalo-bulk-profile-api) | `zalo_profile_batch` | Phone file | 500 |

### Choose an endpoint

- Upload an image with `POST /api/v1/image/profile` using multipart fields `service_type` and `file`.
- Check one WhatsApp number or supported email address with `POST /api/v1/check`. For 1–100 inputs of one type, use `POST /api/v1/batch-check`. Treat `exists: false` as unresolved. Email avatar results cannot establish mailbox validity.
- Submit 1–500,000 phone numbers in TXT or CSV format to `POST /api/v1/bulk-tasks` (default limit 20 MB). Send `country` before `file`. Include the country code in each number using digits only. Minimum charges apply only to tasks with billable results.
- Poll `GET /api/v1/bulk-tasks/{id}` at intervals of at least 30 seconds. Download `data.result_url` when `data.status` is `success`.

## Responsible use

AvatarLookup results are **point-in-time signals**. A result describes what a provider reported at the moment of the check — it is not identity verification, not proof of ownership, and not permission to contact anyone. Use the API only for identifiers you are authorized to process, and comply with applicable privacy laws and platform terms.

Third-party trademarks belong to their respective owners; no affiliation or endorsement is implied.

---

*Maintained by AvatarLookup. Questions and integration problems: https://avatarlookup.com/contact*
