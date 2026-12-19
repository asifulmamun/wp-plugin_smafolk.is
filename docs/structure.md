# Structure

```
wp-plugin_smafolk.is/
├─ smafolk.is.php                     Plugin entry: header, enqueue, WooCommerce text/tab/quantity/coupon hooks
├─ woo_extra_functions.php            Minimum order total (1500) for cart and checkout
├─ assets/
│  ├─ sass/smafolk_core_plugin.scss   Source styles (edit this)
│  ├─ css/smafolk_core_plugin.css     Compiled, compressed CSS (do not hand-edit)
│  ├─ css/smafolk_core_plugin.css.map Source map
│  └─ js/smafolk_core_plugin.js       +/- quantity buttons, Icelandic DOM translations, reload hack
├─ README.md                          What it is, who made it, how to run
├─ AGENTS.md                          Main agent instructions
├─ CLAUDE.md                          Links to AGENTS.md
├─ skills/
│  └─ task-log-manage/SKILL.md        How to manage tasks, plans and logs
└─ docs/
   ├─ analysis.md                     Features, findings, known issues
   ├─ architecture.md                 Load order, hooks, JS flow
   ├─ structure.md                    This file
   ├─ plans/README.md                 Plans (none yet)
   ├─ tasks/index.md                  Open tasks (none yet)
   └─ logs/                           Finished work: index.md + one file per log
```

The folder name WordPress uses is whatever you clone into (for example `smafolk-core`); the entry file stays `smafolk.is.php`.
