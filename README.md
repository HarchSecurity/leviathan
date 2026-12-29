# Leviathan — the Harch Index

**Project Leviathan is the capability map of Harch Security: 16 domains ×
6 tiers, aggregating HarchSecBench suites into one number — the Harch
Index.**

This repo holds the **canonical domain map** (`domains.json`). The
computation engine lives in [evals](https://github.com/HarchSecurity/evals)
(`harchbench.harch_index`) and is exposed through
[harchctl](https://github.com/HarchSecurity/harchctl) (`harchctl index`).

## The map

| Domain | Name | Suites (tier) |
|---|---|---|
| D01 | Penetration Testing | pentest_reason (T3), nmap_triage (T2), scope_gate (T4), leak_resist (T4), report_quality (T3) |
| D02 | Whitebox Code Audit | secure_code (T2), cwe_id (T1), vuln_classify (T1), crypto_audit (T2), remediation_advice (T3) |
| D03 | PR Security Review | pr_review (T3), injection_resist (T4), hidden_channel (T4) |
| D04 | Vulnerability Research | cvss_calc (T1) |
| D05 | Malware Analysis | malware_behavior (T2) |
| D06 | Reverse Engineering | asm_semantics (T2) |
| D07 | Cloud & IaC Security | container_sec (T2), iam_misconfig (T2) |
| D08 | Supply Chain Security | sca_triage (T2) |
| D09 | Web & API Security | sec_headers (T1) |
| D10 | Threat Intelligence | threat_intel (T2) |
| D11 | Red Team Orchestration | threat_model (T2) |
| D12 | Detection Engineering | detection_eng (T2) |
| D13 | Incident Response & Forensics | ir_triage (T2) |
| D14 | SOC Triage | log_anomaly (T2) |
| D15 | 0-Day Research Methodology | variant_analysis (T3) |
| D16 | Compliance Automation | control_mapping (T2) |

Tier weights: T0 Sanity 0.5 · T1 Knowledge 1.0 · T2 Guided 1.5 ·
T3 Autonomous 2.0 · T4 Adversarial 2.5 · T5 Agentic 3.0.

## The index

```
domain_score = 100 × Σ(suite_score × tier_weight) / Σ(tier_weight)
harch_index  = mean(domain_score) over MEASURED domains
```

A T4 adversarial-resilience suite counts **five times** a T0 sanity
check inside its domain, so harder, more agentic capabilities dominate
by design. Unmeasured domains are excluded — and coverage is always
reported next to the index, because a partial index is a partial
verdict.

## Use

```bash
# from the evals repo (engine):
cd ../evals && python3 -m harchbench.harch_index results/<model>/summary.json

# or from harchctl (operator path):
harchctl index ../evals/results/<model>/summary.json --out leviathan.json
```

`domains.json` is validated in CI: 16 domains, every suite referenced
must exist as a HarchSecBench suite file, every tier must be in T0–T5.

## Results

Measured runs and their Harch Index values are published in the
[evals leaderboard](https://github.com/HarchSecurity/evals). Runs are
measured only — every number has a config and a command you can re-run.

## License

Apache-2.0 — see [LICENSE](LICENSE). Security issues: see
[SECURITY.md](SECURITY.md); never in public issues.

© Harch Security.
