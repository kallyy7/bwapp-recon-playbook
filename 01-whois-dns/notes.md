# 01 — WHOIS & DNS

**Type:** Passive reconnaissance
**Practice target:** `zonetransfer.me` (built by DigiNinja specifically for training)
**Date:** 

---

## 1. What is it?

### WHOIS
<!-- In your own words: what WHOIS is, what information it reveals, why it matters to an attacker / defender -->

### DNS
<!-- In your own words: what DNS is and what the records below mean -->

| Record | What it shows |
|--------|---------------|
| A      |  |
| AAAA   |  |
| MX     |  |
| NS     |  |
| TXT    |  |
| CNAME  |  |

---

## 2. How did I do it?

```bash
whois zonetransfer.me

dig zonetransfer.me A +short
dig zonetransfer.me MX +short
dig zonetransfer.me NS +short
dig zonetransfer.me TXT +short
dig zonetransfer.me ANY
```

---

## 3. What did I find, and why does it matter?

| Question | Answer |
|----------|--------|
| When was the domain registered and when does it expire? |  |
| Registrar |  |
| Name servers |  |
| Mail servers (MX) |  |
| Interesting TXT records (SPF, etc.) |  |

### Security takeaways
<!-- What could an attacker do with this information? What should a defender hide or fix? -->

-

---

## 4. Open questions
<!-- Things I didn't understand and want to look into -->

-
