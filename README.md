# Last Deploy of 2026

A 25-second animated New Year short about a tired on-call engineer, a wildcard IAM policy, and the pigeons who exploited it.

---

## Demo

https://github.com/user-attachments/assets/825d20d6-ccff-4082-9379-7a38de85e209

[▶ Download demo/newyear-linkedin.mp4](demo/newyear-linkedin.mp4)

> **Note:** The MP4 was edited after rendering (bill counter text, one persistent pigeon, and a sound track were added in post). A fresh render from `index.html` will produce a clean but slightly different result.

---

## The story

| # | Time | Scene |
|---|------|-------|
| 1 | 0–4 s | **Dec 31, 23:59.** The engineer spots a policy on screen — Sid `"QuickFix"`, Action `"*"`, created in March. |
| 2 | 4–8 s | Pigeons are partying on the server racks. The cloud bill climbs. |
| 3 | 8–18 s | The robot helper counts down from 10. On each beat it revokes one permission (`ec2:RunInstances`, `s3:DeleteBucket`, `iam:CreateUser` …) and stamps **ACCESS DENIED**. One pigeon flies out per beat, faster and faster. |
| 4 | 18–21 s | **00:00.** Fireworks outside the window. The only permissions left are `s3:GetObject` and `logs:PutLogEvents`. Title: **Happy Least-Privilege New Year**. |
| 5 | 21–25 s | One pigeon is still there, holding a long-lived access key. Text: *"2027 resolution: rotate keys."* |

---

## The IAM lesson

- **Least privilege** — `Action: "*"` grants everything to everyone. Write the exact actions you need, nothing more.
- **Temporary access needs an expiry** — a key "created in March" with no rotation date is a key that will outlive the person who created it.
- **Owner and purpose** — `Sid: "QuickFix"` is a warning sign. Every policy and key should carry a Jira ticket, a team name, or a linked resource. If you cannot explain why it exists, revoke it.
- **Check what is running** — before midnight, verify there are no unintended compute resources (`ec2:DescribeInstances`, `rds:DescribeDBInstances`) still billing you.

---

## Tools

| Tool | Role |
|------|------|
| HTML + CSS | Scene layout and typography |
| Inline SVG | All characters and backgrounds — no external images |
| [GSAP 3](https://gsap.com/) | Animation timeline (paused, deterministic, seekable) |
| [HyperFrames](https://hyperframes.heygen.com/) | Frame-accurate rendering to MP4 (`npx hyperframes render`) |
| FFmpeg | Post-render audio mix and caption burn |
| AI assistance | Character design, timeline planning, code iteration |

---

## Run it locally

**Preview in the browser (live scrub):**

```bash
cd newyear
npx hyperframes preview .
# then open http://127.0.0.1:3002 in your browser
# or open preview.html directly for the built-in scrubber UI
```

**Render to MP4:**

```bash
mkdir -p renders
npx hyperframes render -o renders/last-deploy-2026.mp4
```

**Lint the composition:**

```bash
npx hyperframes lint index.html
# expected: 0 errors, 6 structural warnings (sub-composition style hints — not render blockers)
```

---

## Credit

Inspired by Oliver Bühler's Christmas story: <https://lnkd.in/p/eKiaMpzg>
