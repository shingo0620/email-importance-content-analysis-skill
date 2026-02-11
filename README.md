# email-importance-content-analysis (OpenClaw Skill)

A practical email triage workflow for OpenClaw:

**(1) Subject + sender quick triage → (2) technical verification → (3) content analysis**

Designed to be:
- **Fast** (stop early on obvious ads/scams)
- **Safe** (never trust display name/labels; avoid clicking email links)
- **Repeatable** (consistent output: priority, risk, and next step)

## What this skill does

When you ask “Is this email important?” the skill guides the agent to:

1) **Triage using subject + sender** (weak signal)
   - Fast-drop obvious spoof/ads (save time)
   - Escalate only when the subject/sender implies money, account security, downloads, urgency, etc.

2) **Technical verification (only if escalated)**
   - Check SPF/DKIM/DMARC and alignment from raw headers
   - Check From vs Reply-To mismatch
   - Expand link targets / inspect attachments safely

3) **Content analysis (only if technical verification passes)**
   - Extract what the email asks you to do and the impact
   - Detect social engineering patterns (urgency, threats, secrecy, OTP, macro/attachment pressure)
   - Recommend a safe, out-of-band verification path

## How to use

### Trigger phrases (examples)

- 「幫我判斷這封信重不重要」
- 「這封是不是釣魚/詐騙？」
- 「請用標題+寄件人→技術驗證→內容分析的流程審視」

### Best input for strongest verification

To perform full technical verification, provide one of:
- Gmail “Show original” / raw headers (best)
- Or messageId so the agent can fetch headers via `gog`

If headers are not available, the skill will explicitly mark **Technical verdict = Unknown** and keep the risk bar higher.

## Gmail header retrieval (via gog)

If you have `gog` configured:

1) Search and get a message id:
```bash
gog gmail messages search "newer_than:1d" --max 10 --json
```

2) Fetch key headers (metadata):
```bash
gog gmail get <messageId> \
  --format metadata \
  --headers "Authentication-Results,ARC-Authentication-Results,Received,From,Reply-To,Return-Path" \
  --json
```

3) Fetch full raw source (RFC822):
```bash
gog gmail get <messageId> --format raw --json
```

## Output format (what to expect)

The agent should return:
- **Title triage verdict**: Escalate / Ignore / Likely scam/ads
- **Technical verdict**: Pass / Fail / Unknown
- **Importance level**: Critical / High / Medium / Low
- **Risk level**: High / Medium / Low
- **Recommendation**: what to do now, what not to do, and how to verify safely

## Safety principles

- **Never trust sender display name, mailbox labels, or “important” markers** as proof.
- Prefer **out-of-band verification**: type the official URL, use the official app, or call known support numbers.
- Avoid opening risky attachments (zip/iso/js/docm, password-protected archives) unless verified.

## Files

- `SKILL.md` — the OpenClaw skill instructions

## License

This repository contains a workflow description for use with OpenClaw. If you need an explicit license (MIT/Apache-2.0/etc.), add it here.
