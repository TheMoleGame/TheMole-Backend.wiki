# Schutz vor Cross Site Request Forgery (CSRF)

CSRF-Angriffe ermöglichen es einem böswilligen Benutzer, Aktionen mit den Anmeldeinformationen eines anderen Benutzers ohne dessen Wissen oder Zustimmung auszuführen. Django verfügt über einen eingebauten Schutz gegen die meisten Arten von CSRF-Angriffen, vorausgesetzt, dieser wurde vom Entwickler aktiviert und gegebenenfalls verwendet. Allerdings gibt es, wie bei jeder Schutztechnik, Einschränkungen. 

- Das CSRF-Modul kann global oder für bestimmte Ansichten deaktiviert werden<br/>➜**Lösung: Nicht deaktivieren, wenn man keine Ahnung von Sicherheit hat**
- Einschränkungen bei Subdomains der eigenen Website, die außerhalb der eigenen Kontrolle liegen<br/>➜**Lösung: Sicherstellen, dass Verbindungen HTTPS verwenden (unsichere Verbindungsanfragen weiterleiten und HSTS für unterstützte Browser verwenden)**
- Vorsichtig mit der Markierung von Ansichten mit dem Dekorator `csrf_exempt`, es sei denn, es ist absolut notwendig


# Schutz vor Cross-Site-Scripting (XSS)

XSS-Angriffe können von jeder nicht vertrauenswürdigen Datenquelle ausgehen, z.B. von Cookies oder Webdiensten, wenn die Daten vor dem Einfügen in eine Seite nicht ausreichend bereinigt wurden. Die Verwendung von Django-Templates schützt vor der Mehrzahl der XSS-Angriffe. Es ist jedoch wichtig zu verstehen, welche Schutzmechanismen es bietet und wo seine Grenzen liegen.

```html
<style class={{ var }}>...</style>
```

- `var` könnte auf `class1 onmouseover=javascript:func()` gesetzt werden, welches zu einer unzulässigen JavaScript-Ausführung führt<br/>➜**Lösung: Zitieren des Attributwertes**

- Vorsicht, wenn `is_safe`, [`safe`](https://docs.djangoproject.com/en/3.1/ref/templates/builtins/#std:templatefilter-safe) und [`mark_safe`](https://docs.djangoproject.com/en/3.1/ref/utils/#module-django.utils.safestring) mit benutzerdefinierten Template-Tags verwendet werden und autoescape ausgeschaltet ist

- Ausgabe eines anderen Formats als HTML<br/>➜ **Lösung: Zeichen und Wörter [escapen](https://docs.djangoproject.com/en/3.1/ref/templates/language/#automatic-html-escaping)**

- Möglichst kein HTML in der Datenbank speichern, insbesondere nicht, wenn dieses HTML abgerufen und angezeigt wird


### Quelle: <https://docs.djangoproject.com/en/3.1/topics/security/>