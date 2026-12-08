{{- /* Markdown version of code-toggle.html: every tab, a bold label then a fenced block. */ -}}
{{- partial "markdown/tabs.html" (dict "tabs" (.InnerDeindent | transform.Unmarshal) "lang" (.Get "lang" | default "console")) -}}
