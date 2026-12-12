# SPF, DKIM and DMARC explained, and what self-hosting email really takes

Practical notes maintained by [PhantomVPS](https://phantomvps.com/?ref=github).

## SPF, DKIM and DMARC Explained With Examples

SPF, DKIM and DMARC are DNS records that help receivers decide whether a message really comes from your domain. They make forgery harder and help your real mail get accepted. They do not encrypt mail or guarantee it reaches the inbox.

### What each one checks

| Name | Question it answers |
|---|---|
| SPF | Is this server allowed to send for the domain used in the delivery envelope? |
| DKIM | Does the message carry a valid signature from a domain, and are the signed parts unchanged? |
| DMARC | Does SPF or DKIM pass for a domain that matches the visible From address, and what should happen if not? |

The match in the last row is called **alignment**, and it is the detail people miss. A newsletter tool can pass SPF and DKIM for its own domain while your DMARC check still fails, because neither matches your From address. The fix is usually to set up the tool's custom DKIM for your domain.

Before changing anything, list every system that sends as you: your mail provider, website forms, billing software, newsletter and monitoring tools.

### SPF

SPF is a TXT record on the domain itself:

```
example.com.  TXT  "v=spf1 mx ip4:203.0.113.10 include:_spf.mailprovider.example -all"
```

- **mx** allows your MX hosts, **ip4** allows an address, **include** pulls in a provider's list. Use the exact value your provider documents.
- **-all** says others are not authorized. **~all** (softfail) says they are probably not authorized; start there if unsure.
- Publish **only one** SPF record per name. Two records cause a permanent error. Merge them.
- There is a limit of 10 DNS-querying terms (include, a, mx, ptr, exists, redirect), counting nested includes. Going over also causes a permanent error.
- Do not use the ptr mechanism; the standard advises against it.

SPF can fail when mail is forwarded, because the forwarding server is not on your list. This is why DKIM matters.

### DKIM

Your mail server or provider signs each message with a private key. The public key sits in DNS under a name chosen by a **selector**:

```
s2026._domainkey.example.com.  TXT  "v=DKIM1; k=rsa; p=MIIBIjANBgkq..."
```

The p value above is shortened; paste the full key your system gives you. Never publish the private key.

- Use 2048-bit RSA keys where supported.
- Long keys are split into several quoted strings inside **one** TXT record. Many DNS panels do this for you.
- To rotate, add a new selector, switch signing to it, and keep the old record for a while so mail already in transit can still verify.
- An empty p= value marks a key as revoked.

Some mailing lists change the subject or add a footer, which can break the signature.

### DMARC and a safe rollout

DMARC is a TXT record at _dmarc:

```
_dmarc.example.com.  TXT  "v=DMARC1; p=none; rua=mailto:dmarc@example.com"
```

- **p=none** asks for no action and lets you collect reports.
- **p=quarantine** asks receivers to treat failures as suspicious.
- **p=reject** asks them to refuse failures.
- **rua** receives summary reports in XML. If that mailbox is on a different domain, that domain must publish a DNS record authorizing the reports.
- **sp** sets a policy for subdomains.

The current standard is RFC 9989, which replaced RFC 7489. It removed the old pct tag and added t=y, a test mode flag. Older guides still mention pct. Receivers may not all have caught up.

1. Publish p=none and read reports for several weeks.
2. Fix every legitimate sender that fails.
3. Move to quarantine, watch again, then consider reject.

If your users post to mailing lists, the standard says you should not publish p=reject, because list mail may be rejected.

### How to test

Look up what the world sees:

```
dig +short TXT example.com
dig +short TXT s2026._domainkey.example.com
dig +short TXT _dmarc.example.com
```

Then send a message to a mailbox elsewhere. In Gmail, open it, choose the More menu, then Show original. Check for spf=pass, dkim=pass and dmarc=pass, and check **which domain** passed. Test every sending system separately, not only your own mail program.

Typical results and what they usually mean:

- **SPF fails:** the sending address is missing from your record, or you are looking at forwarded mail.
- **SPF permerror:** two SPF records, a syntax mistake or too many DNS lookups.
- **DKIM fails:** the selector record is missing or mistyped, or something changed the message after signing.
- **SPF and DKIM pass but DMARC fails:** neither passing domain matches your From address.

Allow for DNS caching after changes. A lower TTL set well in advance makes corrections quicker. Also check your DNS panel does not add your domain twice to a record name, which creates names such as _dmarc.example.com.example.com.

### Domains that send no mail

Parked domains can be forged too. If a domain never sends or receives mail, you can say so:

```
parked.example.  TXT  "v=spf1 -all"
_dmarc.parked.example.  TXT  "v=DMARC1; p=reject"
parked.example.  MX  0 .
```

The last line is a "null MX". It means the domain accepts no mail, so remove other MX records first, and never use it on a domain that appears in your sender addresses.

If you run your sending server on a VPS, you also need correct reverse DNS and an open port 25. Ask support before ordering; our [test IPs page](https://phantomvps.com/network?ref=github) lets you check reachability.

### Questions

**Do I need all three?**

It is the sensible setup. Requirements differ by receiver and by sending volume, and large providers ask bulk senders for all three.

**Does DMARC stop all phishing in my name?**

No. It addresses forgery of your exact domain. It does not stop lookalike domains or fake display names.

**Why does DMARC pass when SPF fails?**

Only one of SPF or DKIM needs to pass with alignment. This is common with forwarded mail, where the DKIM signature survives.

**Can I jump straight to p=reject?**

For a domain that sends nothing, yes. For a domain in use, start with p=none or you may block your own legitimate mail.

Web version: https://phantomvps.com/blog/spf-dkim-dmarc-explained?ref=github

## Self-Hosting Email: What It Really Takes

Installing mail server software is the easy part. Getting your messages accepted by other providers, and keeping the server safe for years, is the real work. Here is what to check before you start.

### Check port 25 first

Mail servers deliver to each other on TCP port 25. Many hosting and cloud providers block it by default to limit spam. Some open it on request, some never do. Ask before you order, and describe your use honestly.

Ports 465 and 587 are for your mail program submitting messages with a login. They do not replace port 25 for receiving mail from the rest of the internet.

Once you have a server, test outgoing connectivity to a mail host's port 25, for example with **nc**:

```
nc -vz mx.example.net 25
```

Replace the name with a real mail host that you find with **dig MX** followed by a domain. A timeout often means the port is filtered somewhere along the way.

If port 25 is closed, one alternative is to receive and store mail yourself but send through an authenticated relay service. You then trust that relay with your outgoing mail.

### DNS records you need

- **A (and optionally AAAA)** for the mail host, such as mail.example.com.
- **MX** pointing your domain to that host name.
- **PTR (reverse DNS)** for the server's IP, pointing to the mail host name. The name must resolve back to the same IP. PTR is set by whoever controls the IP address, usually in the hosting panel or through a support ticket, not at your domain registrar.
- **SPF, DKIM and DMARC** to authenticate your mail.

Check both directions:

```
dig +short mail.example.com
dig +short -x 203.0.113.10
```

Google's sender guidelines require valid forward and reverse DNS, TLS, and SPF or DKIM from all senders to personal Gmail accounts, with more for bulk senders.

A common trap: publishing an IPv6 address without setting its PTR and including it in SPF. Mail may then leave over IPv6 and be rejected. Either configure IPv6 fully or do not send over it.

### IP reputation

Receivers judge the address you send from, not only your settings. A new IP has no history, and a previously used one may carry someone else's.

1. Before installing anything, look up the IP at the official [Spamhaus reputation checker](https://check.spamhaus.org).
2. If it is listed, read the reason. Some lists, such as the Policy Blocklist, describe address ranges that are not expected to send mail directly, and have their own removal rules.
3. If you cannot get it cleared, ask for help before building on that address.

Even a clean server with perfect records can land in spam folders for a while. Send normal, wanted mail to people who expect it. Never send unsolicited bulk mail; it is abuse and it will ruin the address.

Google offers Postmaster Tools for senders to see how Gmail views their domain, though small senders may see little data.

### Security and ongoing work

- **Never run an open relay.** Only logged-in users and your own machine should be able to send to outside domains. Postfix controls this with relay restrictions; do not loosen them to make a test pass.
- **Strong passwords.** A single guessed mailbox password can be used to send spam and damage your reputation quickly.
- **Updates.** See [automatic security updates](https://phantomvps.com/blog/automatic-security-updates-on-a-vps?ref=github), and still read release notes for the mail software.
- **Certificates** must renew without your help. Alert yourself before they expire.
- **Firewall.** Open only what you use. Follow our [UFW guide](https://phantomvps.com/blog/ufw-firewall-on-a-vps?ref=github) and allow SSH before enabling it, or you can lock yourself out.
- **Backups** of mail, configuration and DKIM keys, with a tested restore. See [backups with restic](https://phantomvps.com/blog/backups-on-a-vps-with-restic?ref=github).
- **Monitoring** of disk space and the mail queue. On Postfix, **postqueue -p** shows queued messages.

Keep addresses such as postmaster working and read them. Review DMARC reports and logs.

### When not to self-host

Think twice if any of these apply:

- Missing one message would cost you money or a deadline.
- Your password resets for the server's own hosting account or domain would go to that same server. An outage then locks you out of the fix.
- Nobody can respond when it breaks while you travel.
- You expect better privacy by default. Mail to other providers is still readable by them, and a server provider controls the physical machine.

A middle path works well: use a hosted mail provider with your own domain. You keep control of your address and can move later, without running the server.

If you still want to learn, start with a spare domain that nothing important depends on, run it for several weeks, and only then move real mail. We offer VPS with root access; ask support about port 25 and reverse DNS before ordering, and use the server within the [acceptable use policy](https://phantomvps.com/aup?ref=github).

### Questions

**Can I host email on any VPS?**

Not necessarily. You need outgoing and incoming port 25, a correct PTR record and an IP without serious listings. Confirm these with the provider first.

**Why does my mail go to spam even though SPF, DKIM and DMARC pass?**

Authentication proves who sent it, not that it is wanted. IP and domain history, message content and recipient complaints also count.

**What happens to incoming mail if my server is down?**

Sending servers normally queue and retry for a limited time, then return an error. Do not rely on this for long outages.

**Should I use an all-in-one mail package?**

It saves setup work and usually configures the parts together. You still own updates, backups, reputation and troubleshooting.

Web version: https://phantomvps.com/blog/self-hosting-email-what-it-really-takes?ref=github

---

Text licensed under [CC BY 4.0](LICENSE). More guides: [phantomvps.com/blog](https://phantomvps.com/blog?ref=github) and [phantomvps.github.io](https://phantomvps.github.io/).

## Docs and mirrors

- Docs: [Reverse DNS docs](https://phantomvps.com/docs/reverse-dns?ref=github)
- Primary repository: [GitHub](https://github.com/phantomvps/email-dns-records). Read-only mirror: [GitLab](https://gitlab.com/phantomvps/email-dns-records), synced daily. Please open issues and pull requests on GitHub.
