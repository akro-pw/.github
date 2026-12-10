<p align="center">
  <a href="https://akro.pw"><img alt="Akro: what is yours stays yours. Private mail and files, one account." src="images/banner.png"></a>
</p>

<p align="center">
  <a href="https://akro.pw"><img alt="Website: akro.pw" src="https://img.shields.io/badge/website-akro.pw-2E236C?style=flat-square"></a>
  <a href="#mail"><img alt="Mail: encrypted at rest" src="https://img.shields.io/badge/mail-encrypted_at_rest-5B48C8?style=flat-square"></a>
  <a href="#drive"><img alt="Drive: end to end encrypted" src="https://img.shields.io/badge/drive-end_to_end_encrypted-5B48C8?style=flat-square"></a>
  <a href="https://akro.pw/privacy"><img alt="Third party trackers: none" src="https://img.shields.io/badge/third_party_trackers-none-2F7D5B?style=flat-square"></a>
  <a href="https://akro.pw/pricing"><img alt="Price: free to start" src="https://img.shields.io/badge/price-free_to_start-2F7D5B?style=flat-square"></a>
</p>

# Akro

**What is yours stays yours.**

Akro is a set of private online services that share one account. So far there are two, Mail and Drive. Your data is encrypted when stored, and we don't sell it or use it for ads. Any service we add later has to meet the same standard.

[Website](https://akro.pw) · [Pricing](https://akro.pw/pricing) · [Developers](https://developers.akro.pw) · [Support](https://support.akro.pw)

## Who we are

Akro is an independent project run from Germany. We build the whole service ourselves, from the mail server to the web app.

Free accounts get the same encryption as paid ones. Paying gets you more storage, higher limits and extras such as your own domain.

There are no ads or third party trackers, and our pages load no outside scripts, fonts or analytics. Some of your data does stay readable to us. [What we can see](#what-we-can-see) lists it.

## What we offer

| | |
| --- | --- |
| [Mail](https://akro.pw/mail) | Email you can use with any other provider. It has aliases, filters, scheduled send, OpenPGP and secure links. Paid plans add your own domain, plus IMAP and SMTP for other mail apps. |
| [Drive](https://akro.pw/drive) | End to end encrypted file storage with a built in viewer. You can set a password and an expiry on a share link, and revoke it later. |
| [Organizations](https://org.akro.pw) | Work accounts on your own domain, a shared Drive, and one dashboard to manage people. |
| [Developers](https://developers.akro.pw) | A free, public Mail API with OAuth, scoped permissions and personal tokens. |

<p align="center">
  <a href="https://akro.pw/mail"><img width="49%" alt="Akro Mail: folders, an inbox and an open message marked as sender checked" src="images/mail.png"></a>
  <a href="https://akro.pw/drive"><img width="49%" alt="Akro Drive: folders and files, with one file being sealed during upload" src="images/drive.png"></a>
</p>

Mail and Drive both have a free plan. The paid plans are on the [pricing page](https://akro.pw/pricing), but you can't buy one yet: checkout opens soon.

## How it works

### Mail

Each account has its own X25519 key pair. We store the private key only in wrapped form, once under your password (through Argon2id) and once under a recovery key that we show you a single time.

When a message arrives, we encrypt it with a fresh AES-256-GCM key and seal that key to your public key. After that, opening it takes your password, your recovery key, or a session or app you approved. To make search work, we store blinded tokens in place of your words.

### Drive

Your browser encrypts your files, their names and your folder tree before anything is uploaded, so our servers store only ciphertext. Each file has its own key. Large files are split into pieces, and Drive detects if a piece has been swapped, reordered or cut off.

### Sharing

A Drive share link carries its key after the `#`, and browsers never send that part to a server. You can revoke a link at any time.

### Cryptography

| | |
| --- | --- |
| Encryption | <img alt="AES-256-GCM" src="https://img.shields.io/badge/AES--256--GCM-5B48C8?style=flat-square"> <img alt="OpenPGP" src="https://img.shields.io/badge/OpenPGP-5B48C8?style=flat-square"> |
| Key exchange | <img alt="X25519" src="https://img.shields.io/badge/X25519-5B48C8?style=flat-square"> <img alt="ECDH P-256" src="https://img.shields.io/badge/ECDH_P--256-5B48C8?style=flat-square"> |
| Keys and hashing | <img alt="Argon2id" src="https://img.shields.io/badge/Argon2id-2E236C?style=flat-square"> <img alt="PBKDF2-SHA256" src="https://img.shields.io/badge/PBKDF2--SHA256-2E236C?style=flat-square"> <img alt="scrypt" src="https://img.shields.io/badge/scrypt-2E236C?style=flat-square"> <img alt="HKDF-SHA256" src="https://img.shields.io/badge/HKDF--SHA256-2E236C?style=flat-square"> <img alt="HMAC-SHA256" src="https://img.shields.io/badge/HMAC--SHA256-2E236C?style=flat-square"> <img alt="OPRF P-256" src="https://img.shields.io/badge/OPRF_P--256-2E236C?style=flat-square"> |
| Sign in | <img alt="TOTP" src="https://img.shields.io/badge/TOTP-2F7D5B?style=flat-square"> <img alt="OAuth PKCE" src="https://img.shields.io/badge/OAuth_PKCE-2F7D5B?style=flat-square"> |
| Mail and transport | <img alt="TLS 1.2 and 1.3" src="https://img.shields.io/badge/TLS_1.2_and_1.3-2F7D5B?style=flat-square"> <img alt="DKIM RSA-2048" src="https://img.shields.io/badge/DKIM_RSA--2048-2F7D5B?style=flat-square"> <img alt="SPF" src="https://img.shields.io/badge/SPF-2F7D5B?style=flat-square"> <img alt="DMARC" src="https://img.shields.io/badge/DMARC-2F7D5B?style=flat-square"> |

### Security in practice

- We sign every outgoing message with DKIM and check incoming mail with SPF, DKIM and DMARC.
- HTML mail is sanitized and shown in a sandbox that cannot run scripts. Remote images stay blocked until you allow them.
- You can turn on two factor sign in on the web, and end any of your sessions from a list.
- Apps get only the permissions you approve. Changing your password signs all of them out.

### What we can see

- Addresses, dates, sizes, read flags and sender check results stay readable, because we need them to deliver and sort your mail.
- Our servers handle a message in the clear as it arrives, and again while you are signed in to read it. OpenPGP messages are the exception: your browser encrypts what you send and decrypts what you receive, so we never see the subject, text or attachments. That holds once you pick OpenPGP for a message, and unless you choose to make decrypted mail searchable.
- A secure link hides the content from your recipient's mail provider. The email carrying that link still passes through our server.
- By default, Drive unlocks with your account password, which passes through our server when you sign in. You can set a separate passphrase that never leaves your browser.
- In an organization's shared Drive we can see which folder each item is in, but not its name or contents.
- An organization's owner, and any admins they choose, can open its work mailboxes. Each time is logged and shown to the person whose mailbox it is.

If you lose both your password and your recovery key, we cannot get your data back.

### What it is built with

<p>
  <a href="https://www.python.org"><img alt="Python" src="https://img.shields.io/badge/Python-2E236C?style=flat-square&logo=python&logoColor=white"></a>
  <a href="https://fastapi.tiangolo.com"><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-2E236C?style=flat-square&logo=fastapi&logoColor=white"></a>
  <a href="https://www.postgresql.org"><img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-2E236C?style=flat-square&logo=postgresql&logoColor=white"></a>
  <a href="https://developer.mozilla.org/docs/Web/JavaScript"><img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-2E236C?style=flat-square&logo=javascript&logoColor=white"></a>
  <a href="https://developer.mozilla.org/docs/Web/HTML"><img alt="HTML" src="https://img.shields.io/badge/HTML-2E236C?style=flat-square&logo=html5&logoColor=white"></a>
  <a href="https://developer.mozilla.org/docs/Web/CSS"><img alt="CSS" src="https://img.shields.io/badge/CSS-2E236C?style=flat-square&logo=css&logoColor=white"></a>
  <a href="https://animejs.com"><img alt="anime.js" src="https://img.shields.io/badge/anime.js-2E236C?style=flat-square&logo=animedotjs&logoColor=white"></a>
  <a href="https://developer.mozilla.org/docs/Web/API/WebGL_API"><img alt="WebGL" src="https://img.shields.io/badge/WebGL-2E236C?style=flat-square&logo=webgl&logoColor=white"></a>
  <a href="https://developer.mozilla.org/docs/Web/API/WebSockets_API"><img alt="WebSocket" src="https://img.shields.io/badge/WebSocket-2E236C?style=flat-square"></a>
  <a href="https://developer.mozilla.org/docs/Web/API/Web_Crypto_API"><img alt="WebCrypto" src="https://img.shields.io/badge/WebCrypto-2E236C?style=flat-square"></a>
  <a href="https://developer.mozilla.org/docs/Web/API/Service_Worker_API"><img alt="Service Workers" src="https://img.shields.io/badge/Service_Workers-2E236C?style=flat-square"></a>
  <a href="https://openpgpjs.org"><img alt="OpenPGP.js" src="https://img.shields.io/badge/OpenPGP.js-2E236C?style=flat-square"></a>
  <a href="https://nginx.org"><img alt="nginx" src="https://img.shields.io/badge/nginx-2E236C?style=flat-square&logo=nginx&logoColor=white"></a>
</p>

We wrote our own SMTP and IMAP servers and the API in Python, using FastAPI and asyncio, with PostgreSQL behind them. The web app is plain HTML, CSS and JavaScript with no framework. It uses anime.js for motion, WebGL for the glass effects, WebSockets for live updates and the browser's built in WebCrypto for Drive encryption.

## Contact

Write to [hello@akro.pw](mailto:hello@akro.pw) with questions or feedback. If you find a security problem, please email us instead of opening a public issue.

[Terms](https://akro.pw/terms) · [Privacy](https://akro.pw/privacy) · [Imprint](https://akro.pw/imprint)
