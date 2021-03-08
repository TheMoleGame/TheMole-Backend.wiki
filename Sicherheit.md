# Schutz vor Cross-Site-Scripting (XSS)

XSS-Angriffe können von jeder nicht vertrauenswürdigen Datenquelle ausgehen, z.B. von Cookies oder Webdiensten, wenn die Daten vor dem Einfügen in eine Seite nicht ausreichend bereinigt wurden. Die Verwendung von Django-Templates schützt vor der Mehrzahl der XSS-Angriffe. Es ist jedoch wichtig zu verstehen, welche Schutzmechanismen es bietet und wo seine Grenzen liegen[1].

```html
<style class={{ var }}>...</style>
```

Wenn var auf `class1 onmouseover=javascript:func()` gesetzt ist, kann dies zu einer unzulässigen JavaScript-Ausführung führen. Das Zitieren des Attributwertes würde diesen Fall beheben[1].

Außerdem muss man besonders vorsichtig sein, wenn `is_safe`, `safe` und `mark_safe` mit benutzerdefinierten Template-Tags verwendet werden und wenn autoescape ausgeschaltet ist[1].

Wenn etwas anderes als HTML ausgegeben werden soll, müssen die Zeichen und Wörter escaped werden[1].

Es sollte möglichst kein HTML in der Datenbank gespeichert werden, insbesondere nicht, wenn dieses HTML abgerufen und angezeigt wird[1].

[1]: https://docs.djangoproject.com/en/3.1/topics/security/