{{- /* Markdown version of platform-toggle.html: every platform, a bold label then a fenced block. */ -}}
{{- partial "markdown/tabs.html" (dict "tabs" (.InnerDeindent | transform.Unmarshal) "lang" "console") -}}
