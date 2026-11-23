# Stoic Block user disclosure

**Draft for release review.** Check this disclosure against the final extension and Chrome Web Store requirements before relying on it for release.

Stoic Block lets you choose hostnames to block. For supported top-level navigations to those hostnames and their subdomains, Chrome uses the extension's rules to show a bundled quote page instead.

- **What is saved:** Your chosen hostnames, blocking preference, consent, and configuration revisions are stored locally in your Chrome profile. A previous configuration may be kept temporarily for recovery. Chrome stores redirect rules derived from your blocklist.
- **Site access:** The extension requests access to HTTP and HTTPS sites so it can redirect supported navigations for sites you choose. Access is requested broadly because you can choose the sites.
- **Browsing activity:** Stoic Block does not record visited URLs, browsing history, visit counts, or quote selections, and does not send browsing activity to the developer.
- **Network use:** The extension's quotes and assets are bundled. The extension does not make external requests as part of its operation. Chrome services and links you choose to open are separate.
- **Your controls:** You can remove sites, disable blocking while keeping your list, reset settings through the recovery screen, or remove the extension.
- **Limits:** Incognito is excluded. Already-open pages remain, and some offline, service-worker, restored history, and protected browser pages may not be redirected.

Read the [privacy policy](Privacy-Policy) for more detail, or [contact support](https://github.com/mueller-k/stoic-block/issues).
