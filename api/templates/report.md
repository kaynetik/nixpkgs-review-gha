## {% if success %}:white_check_mark:{% else %}:x:{% endif %} `nixpkgs-review` [#{{ pr }}](https://github.com/NixOS/nixpkgs/pull/{{ pr }})

[`{{ head | truncate(length=7, end="") }}`](https://github.com/NixOS/nixpkgs/commit/{{ head }}) ([+changes](https://github.com/NixOS/nixpkgs/compare/{{ head }}..pull/{{ pr }}/head)) · merge [`{{ merge | truncate(length=7, end="") }}`](https://github.com/NixOS/nixpkgs/commit/{{ merge }}) · by @{{ actor }} · [logs]({{ logs_url }}) · [nixpkgs-review-gha](https://github.com/{{ repository }}) [`{{ workflow_sha | truncate(length=7, end="") }}`](https://github.com/{{ repository }}/commit/{{ workflow_sha }})

| System | Result |
| :-- | :-- |
{% for x in systems -%}
| `{{ x.system }}`{% if x.system is not matching("-linux$") and system_has_rebuilds(report=x) %} <sub>sandbox = {{ x.sandbox }}</sub>{% endif %} | {{ system_summary(report=x) }} |
{% endfor %}

{%- macro pkgs_section(icon, attrs, msg, kind="package", open=false) %}
{%- if attrs | length != 0 -%}
<details{% if open %} open{% endif %}><summary>{{ icon }} {{ attrs | length }} {{ kind }}{{ attrs | length | pluralize }} {{ msg }}:</summary><ul>
{%- for attr in attrs %}
<li>{{ attr.name }}{% if attr.aliases | length != 0 %} ({{ attr.aliases | join(sep=", ") }}){% endif %}</li>
{%- endfor %}
</ul></details>
{% endif -%}
{% endmacro pkgs_section -%}

{%- macro fetch_cmds() -%}
{%- for x in systems -%}
{%- if not x.fetch_cmd %}{% continue %}{% endif -%}
<li><details><summary><code>{{ x.system }}</code></summary>

```shell
{{ x.fetch_cmd }}
```

</details></li>
{% endfor %}
{%- endmacro fetch_cmds %}

{% if has_rebuilds -%}
<details{% if not success %} open{% endif %}><summary>Packages</summary>
{% for x in systems %}{% if system_has_rebuilds(report=x) %}
**`{{ x.system }}`**

{{ self::pkgs_section(icon=":fast_forward:", attrs=x.broken, msg="marked as broken and skipped") -}}
{{ self::pkgs_section(icon=":fast_forward:", attrs=x.non_existent, msg="present in ofBorgs evaluation, but not found in the checkout") -}}
{{ self::pkgs_section(icon=":fast_forward:", attrs=x.blacklisted, msg="blacklisted") -}}
{{ self::pkgs_section(icon=":x:", attrs=x.failed, msg="failed to build", open=true) -}}
{{ self::pkgs_section(icon=":x:", attrs=x.still_failing, msg="still failing to build (also failed on " ~ base_ref ~ ")", open=true) -}}
{{ self::pkgs_section(icon=":white_check_mark:", attrs=x.tests, msg="built", kind="test") -}}
{{ self::pkgs_section(icon=":white_check_mark:", attrs=x.built, msg="built") -}}
{{ self::pkgs_section(icon=":grey_question:", attrs=x.unsupported, msg="not supported on this runner") -}}
{% endif %}{% endfor %}
</details>

{% endif -%}
<details><summary>Command</summary>

```shell
nixpkgs-review pr {{ pr }}{% if extra_args != '' %} {{ extra_args }}{% endif %}{% if extra_build_args != '' %} --build-args='{{ extra_build_args }}'{% endif %}
```

</details>
{% if self::fetch_cmds() %}
<details><summary>Fetch from cache</summary><ul>
{{ self::fetch_cmds() -}}
</ul></details>
{%- endif %}
