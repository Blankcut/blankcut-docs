# Email from your domain

Your app can send email from its own domain (`noreply@mybrand.com`) in one of
two ways. Both cover your database's **sign-in emails**: the invitation,
magic-link and password-reset emails that Supabase Auth sends for your app.
Without one of them, those go out through Supabase's built-in sender, which
allows only a few emails an hour and is meant for testing.

| | Through Blank Cut | Your own provider |
|---|---|---|
| Email account needed | None | Yours (Resend, Postmark, Amazon SES, ...) |
| Command | `blankcut email setup` | `blankcut email smtp set` |
| DNS | Written for you (the domain's DNS must be on Blank Cut) | You verify the domain with your provider |
| Sign-in emails | `--auth` | Yes |
| Email your app sends itself | `--secret RESEND_API_KEY` | Set your provider's key with `blankcut secrets set` |

Requires CLI v0.32.0 or later (`blankcut upgrade`; v0.32.1 waits for verification more lightly).

---

## Through Blank Cut

```bash
blankcut email setup mybrand.com --app my-app \
  --auth --from noreply@mybrand.com --name "My Brand"
```

The domain must be in your organization on Blank Cut with its DNS on Blank Cut
([Domains](domains.md); `blankcut domains status mybrand.com` shows it). The
command:

1. adds the domain to Blank Cut's email provider,
2. writes the DNS records email needs (DKIM, SPF, and a monitor-only DMARC
   policy if the domain has none),
3. waits for the provider to verify them, usually a few minutes (`--wait`,
   default 10 minutes),
4. points your sign-in emails at the domain, from `--from` as `--name`.

If verification takes longer than `--wait`, run the same command again later:
it picks up where it stopped and changes nothing that is already in place.

### Email your app sends itself

```bash
blankcut email setup mybrand.com --app my-app --secret RESEND_API_KEY
```

This puts a key in your app's `RESEND_API_KEY` secret that can send email, and
only from `mybrand.com`. Use it with the Resend SDK or API:

```ts
import { Resend } from "resend";

const resend = new Resend(process.env.RESEND_API_KEY);
await resend.emails.send({
  from: "My Brand <hello@mybrand.com>",
  to: user.email,
  subject: "Your receipt",
  html: receiptHtml,
});
```

Declare `RESEND_API_KEY=` in `.env.example` and merge it first, as for any
secret ([Secrets](secrets.md#add-a-new-environment-variable)); the app reads the
key after its next deploy. `--auth` and `--secret` can be given together.

Nobody sees the key, including you and your coding agent. `--rotate` replaces it
with a new one.

### What it won't overwrite

DNS records that already hold other values (often another email provider's DKIM
record), sign-in email settings, and a secret that Blank Cut did not set are
left alone, and the command says so. `--replace` overwrites them. Replacing
another provider's DKIM record stops that provider sending from the domain.

### Check where it stands

```bash
blankcut email status mybrand.com --app my-app
```

---

## Your own provider

If you already send through an email account you manage, point your sign-in
emails at it:

```bash
printf '%s' "$SMTP_KEY" | blankcut email smtp set --app my-app \
  --host smtp.resend.com --port 465 --user resend \
  --from noreply@mybrand.com --name "My Brand" --password-stdin
```

For your own Resend account the password is a Resend API key; give it
**Sending access** restricted to the domain. Without `--password-stdin` the
command reads `BLANKCUT_SMTP_PASSWORD`, or asks for the password without
echoing it. The password goes to your database's auth settings and is not
stored anywhere else.

```bash
blankcut email smtp --app my-app     # what sign-in emails go out through now
```

A domain can be verified with only one Resend account at a time. If
`email setup` says the domain is already set up in another account, keep using
that account with `email smtp set`, or contact the Blank Cut team.

---

## Reference

| Command | Effect |
|---|---|
| `blankcut email setup <domain> --app <APP>` | Set the domain up to send through Blank Cut, and put it to use |
| `blankcut email status <domain> --app <APP>` | Whether the domain is set up, and its DNS records |
| `blankcut email smtp --app <APP>` | The SMTP settings your sign-in emails go out through |
| `blankcut email smtp set --app <APP> ...` | Send your sign-in emails through your own provider |

| Flag | On | Effect |
|---|---|---|
| `--auth` | `setup` | Send your sign-in emails from the domain |
| `--from <address>` | `setup --auth`, `smtp set` | The address they come from (`setup` defaults to `noreply@<domain>`) |
| `--name <name>` | `setup --auth`, `smtp set` | The name they come from |
| `--rate-limit <n>` | `setup --auth`, `smtp set` | Most sign-in emails an hour (default 30) |
| `--secret <KEY>` | `setup` | Put a sending key in this secret of the app |
| `--replace` | `setup` | Overwrite records, settings or a secret Blank Cut did not set |
| `--rotate` | `setup` | Replace the sending keys with new ones |
| `--wait <duration>` | `setup` | How long to wait for verification (default `10m`) |
| `--host`, `--port`, `--user` | `smtp set` | Your provider's SMTP server, port (default 465) and username |
| `--password-stdin` | `smtp set` | Read the SMTP password from stdin |
| `--json` | all | Print the server's answer as JSON |
