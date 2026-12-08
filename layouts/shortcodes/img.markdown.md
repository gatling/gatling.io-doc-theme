{{- /* Markdown version of img.html: the full-size image, then its caption. */ -}}
{{- $path := .Get "src" -}}
{{- $image := .Page.Resources.GetMatch (printf "**/%s" $path) | default (.Page.Resources.GetMatch $path) -}}
{{- if not $image -}}
  {{- errorf "[%s] no image matching %s." .Page.Path $path -}}
{{- end -}}
{{- $markdown := printf "![%s](%s)" (.Get "alt") $image.Permalink -}}
{{- with .Get "caption" -}}
  {{- $markdown = printf "%s\n\n%s" $markdown (plainify .) -}}
{{- end -}}
{{- partial "markdown/indent.html" (dict "shortcode" . "text" $markdown) -}}
