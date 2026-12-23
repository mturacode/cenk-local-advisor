# Cenk Local Advisor — Karbonat Founder, Agency President & Head of Strategy Edition (v5.4.0)

> **from the xmas gift from Turac to Cenk Gumuscuoglu, Happy New Year!**

> **Türkçe:** Bu paket, **Karbonat** Kurucusu, Ajans Başkanı & **Head of Strategy**'si **Cenk Gümüşçüoğlu** için özel olarak hazırlanmış; **Claude Desktop / Cowork**, Claude Code, Codex, Cursor, OpenCode ve ZCode'da çalışan eksiksiz plugin paketidir: **32 beceri**, 130 komutluk `workbench.py` çalışma zamanı, 15 playbook, sıfır bağımlılıklı test paketi ve 6 host için kurulum aracı. Kurulumdan sonra her şey **çevrimdışı** çalışır. Lisans: **Apache-2.0**.

This package is the complete, installable plugin tailored for **Cenk Gümüşçüoğlu** (Founder, Agency President & Head of Strategy at Karbonat) and engineered for **Claude Desktop / Cowork** + CLI agents: **32 skills**, the 130-command `workbench.py` runtime, 15 playbooks, zero-dependency test suite and an installer for 6 hosts.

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
