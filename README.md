# quant-data

A data-quality project for a firm's own files: ingest each delivery as a read-only original, fix it into versions, check it against saved rules, and report what was found. This is a template pack for [pytemplate-uv](https://github.com/yuxuzi/pytemplate-uv), listed on [pytemplate-hub](https://yuxuzi.github.io/pytemplate-hub/).

**This repository is a generated mirror, so please don't send changes here.** The source is
`src/quant_app_factory/packs/quant-data` in
[quant-agent-os](https://github.com/yuxuzi/quant-agent-os), at commit `9145fab6723fb9eea7417588dad4a733171d9d4b`.

```bash
uvx pytemplate-uv@latest list-profiles -h yuxuzi/quant-data@v1.0.0
uvx pytemplate-uv@latest create my-project -h yuxuzi/quant-data@v1.0.0 -p data-quality -y
```

`-h` (pytemplate-uv 3.5 or later) reads the commit and digest the hub checked for this tag, and refuses the pack if anything changed.
Generating a project and running its checks runs code, including its dependencies. Read the pack first.
