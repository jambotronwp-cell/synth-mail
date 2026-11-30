# Synth Mail — a mail server in one Docker image

SMTP, IMAP and a synthwave web client in one image, with DKIM, SPF and DMARC. Users and mailboxes are separate:
several personal mailboxes per person, shared mailboxes with members, organizations with their own domains.
Your domain, your server.

- **Website:** https://synth-mail.com
- **Live demo:** https://demo.synth-mail.com (log in as `demo-admin` / `demo-admin` or create an account; nothing
  leaves the demo server, it is reset every night)
- **Docs:** https://synth-mail.com/docs/
- **Docker image:** https://hub.docker.com/r/jambotron/synth-mail

## Try it on your computer

No domain, no DNS — mail stays inside. Save the compose file from
[synth-mail.com](https://synth-mail.com/#try) as `docker-compose.yml`, then:

```bash
docker compose up -d
```

Open `http://localhost:8080` and log in as `admin@example.test` with `admin-password`.
Mail programs (Thunderbird, phone mail) connect with app passwords: Settings → APP PASSWORDS.

Going live — a server with port 25, a domain and six DNS records: see the
[install guide](https://synth-mail.com/docs/install.html).

## License

Free for any use, including commercial.

This repository is a copy of the synth-mail.com site, also served by GitHub Pages.
Made by [Jambotron](https://jambotron.com).
