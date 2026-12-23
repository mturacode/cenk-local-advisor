# Cenk Local Advisor — Karbonat President & Creative Director Edition (v5.3.0)

> **from the xmas gift from Turac to Cenk Gumuscuoglu, Happy New Year!**

> **Türkçe:** Bu paket, **Karbonat** Ajans Başkanı & Creative Director'ı **Cenk Gümüşçüoğlu** için özel olarak hazırlanmış; **Claude Desktop / Cowork**, Claude Code, Codex, Cursor, OpenCode ve ZCode'da çalışan eksiksiz plugin paketidir: **29 beceri**, 116 komutluk `workbench.py` çalışma zamanı, 12 playbook, sıfır bağımlılıklı test paketi ve 6 host için kurulum aracı. Kurulumdan sonra her şey **çevrimdışı** çalışır. Lisans: **Apache-2.0**.

This package is the complete, installable plugin tailored for **Cenk Gümüşçüoğlu** (Karbonat) and engineered for **Claude Desktop / Cowork** + CLI agents: **29 skills**, the 116-command `workbench.py` runtime, 12 playbooks, zero-dependency test suite and an installer for 6 hosts.

## 1) Claude Code kurulumu

```text
/plugin marketplace add https://github.com/mturacode/cenk-local-advisor
/plugin install cenk-local-advisor@cenk-local-advisor
```

## 2) Diğer hostlar (Codex, Cursor, OpenCode, ZCode, generic)

```bash
python3 suite/install.py --project ~/my-workspace --gitignore
python3 suite/install.py --project ~/my-workspace --hosts claude,codex,cursor
python3 suite/install.py --project ~/my-workspace --uninstall
```

## 3) Doğrulama / Verify

```bash
cd suite
python3 workbench.py doctor
python3 workbench.py selfcheck
./run_tests.sh
```

Full documentation: `README.md` · `suite/README.md` · `suite/CHANGELOG.md` · License: Apache-2.0 (`suite/LICENSE`).
