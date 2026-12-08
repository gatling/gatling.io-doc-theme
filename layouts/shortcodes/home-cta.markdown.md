{{- /* Markdown version of home-cta.html: a heading, the text, the links and the note. */ -}}
## {{ with .Get "eyebrow" }}{{ . }}: {{ end }}{{ .Get "title" }}

{{ strings.TrimSpace .Inner }}
{{- $links := slice -}}
{{- with .Get "primary_url" }}{{ $links = $links | append (printf "[%s](%s)" ($.Get "primary_label") .) }}{{ end -}}
{{- with .Get "secondary_url" }}{{ $links = $links | append (printf "[%s](%s)" ($.Get "secondary_label") .) }}{{ end -}}
{{- with $links }}{{ printf "\n\n%s" (delimit . ", ") }}{{ end -}}
{{- with .Get "note" }}{{ printf "\n\n%s" . }}{{ end -}}
