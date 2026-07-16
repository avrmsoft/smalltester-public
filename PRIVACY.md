# Privacy Policy for Smalltester

## Introduction

Smalltester is an AI web manual test automation tool that runs in your browser as a Chrome extension. This Privacy Policy outlines how Smalltester treats your data and protects your privacy.

## Data Usage and Handling

### On-Device Operation

- Smalltester runs locally in your browser as a Chrome extension.
- It does not extract or transmit login credentials, cookies, or any other browser data.
- No user data is collected, stored, or processed by the Smalltester development team, with one opt-in exception: anonymous usage statistics, described below, which are sent only if you explicitly agree.

### Anonymous Usage Statistics (Opt-in)

Smalltester can send anonymous usage statistics to help us understand which features are used and decide what to improve. This is **disabled by default** and happens **only after you explicitly agree** in the consent dialog or in Settings → General → Privacy. Declining or ignoring the prompt keeps collection disabled.

**What is collected (anonymous events only):**

- Lifecycle events: extension installed, extension updated, consent granted, telemetry disabled.
- Test execution events: a test run started or finished (with its status — completed/failed/cancelled —, duration, and step count) and error categories (e.g. "authorization error"), never error message texts.
- Test authoring events: a test case was created, deleted, imported, or exported (with the number of items).
- Feature usage: which LLM provider type was configured (e.g. "openai"), never the model configuration itself.

**What is never collected:**

- URLs or page contents
- Test case names, steps, or any test case data
- Prompts or AI conversation contents
- API keys or any credentials
- Your identity, email, or IP-derived location profiles

Events carry a random anonymous identifier generated locally in your browser. It is never derived from your data and it is deleted when you turn telemetry off, so re-enabling starts with a fresh identifier.

**How to turn it off:** open Settings → General → Privacy and switch off "Share anonymous usage statistics" at any time. A final "telemetry disabled" event is sent, after which nothing more is transmitted.

### AI Feature Usage

- If you use the AI features of Smalltester, web content (such as HTML and screenshots) is sent to the large language model (LLM) provider you select.
- This exchange is essential for enabling the AI-based automation functionality.
- Only your chosen LLM provider receives this data; no other third party has access.
- Please consult your LLM provider's privacy policy for details on how your data is handled on their side.

## API Key Storage

- Smalltester requires you to provide your own API keys for the LLM provider of your choice.
- These keys are stored exclusively in your browser and are never sent to Smalltester or its developers.
- You are solely responsible for managing and securing your API keys in line with the LLM provider’s terms of service.

## Your Control and Rights

- You retain full control over your data within the extension.
- You may delete your conversation history and reset all settings at any time through the extension interface.
- Uninstalling the extension removes all data stored locally on your device.

## Policy Updates

We may revise this Privacy Policy from time to time to reflect updates in our practices, legal requirements, or feature set. You are encouraged to review this policy periodically for any changes.

## Contact Us

If you have any questions or concerns about this Privacy Policy, please contact us at avrm.soft@gmail.com

Last Updated: July 16, 2026
