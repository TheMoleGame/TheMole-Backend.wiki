# Schutz vor SQL-Injection

SQL-Injection ist eine Angriffsart, bei der ein böswilliger Benutzer in der Lage ist, beliebigen SQL-Code auf einer Datenbank auszuführen. Die Querysets von Django sind vor SQL-Injection geschützt, da ihre Abfragen mithilfe von Query-Parametrisierung konstruiert werden. Der SQL-Code einer Abfrage wird getrennt von den Parametern der Abfrage definiert. Da Parameter vom Benutzer bereitgestellt werden können und daher unsicher sind, werden sie vom zugrunde liegenden Datenbanktreiber escaped.

Django gibt Entwicklern auch die Möglichkeit, rohe Abfragen zu schreiben oder benutzerdefiniertes SQL auszuführen. Diese Fähigkeiten sollten sparsam eingesetzt werden und es sollte immer darauf geachtet werden, alle Parameter, die der Benutzer kontrollieren kann, richtig zu escapen. Darüber hinaus ist bei der Verwendung von [`extra()`](https://docs.djangoproject.com/en/3.1/ref/models/querysets/#django.db.models.query.QuerySet.extra) und [`RawSQL`](https://docs.djangoproject.com/en/3.1/ref/models/expressions/#django.db.models.expressions.RawSQL) Vorsicht geboten.



# Schutz vor Cross Site Request Forgery (CSRF)

CSRF-Angriffe ermöglichen es einem böswilligen Benutzer, Aktionen mit den Anmeldeinformationen eines anderen Benutzers ohne dessen Wissen oder Zustimmung auszuführen. Django verfügt über einen eingebauten Schutz gegen die meisten Arten von CSRF-Angriffen, vorausgesetzt, dieser wurde vom Entwickler [aktiviert und gegebenenfalls verwendet](https://docs.djangoproject.com/en/3.1/ref/csrf/#using-csrf). Allerdings gibt es, wie bei jeder Schutztechnik, [Einschränkungen](https://docs.djangoproject.com/en/3.1/ref/csrf/#csrf-limitations). 

- Das CSRF-Modul kann global oder für bestimmte Ansichten deaktiviert werden<br/>➜**Lösung: Nicht deaktivieren, wenn man keine Ahnung von Sicherheit hat**
- Einschränkungen bei Subdomains der eigenen Website, die außerhalb der eigenen Kontrolle liegen<br/>➜**Lösung: Sicherstellen, dass Verbindungen [HTTPS](https://docs.djangoproject.com/en/3.1/topics/security/#security-recommendation-ssl) verwenden (unsichere Verbindungsanfragen weiterleiten und HSTS für unterstützte Browser verwenden)**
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



# Schutz vor Clickjacking

Clickjacking ist eine Angriffsart, bei der eine bösartige Website eine andere Website in einen Rahmen einbettet. Django enthält einen [Clickjacking-Schutz](https://docs.djangoproject.com/en/3.1/ref/clickjacking/#clickjacking-prevention) in Form der [X-Frame-Options-Middleware](https://docs.djangoproject.com/en/3.1/ref/middleware/#django.middleware.clickjacking.XFrameOptionsMiddleware), die in einem unterstützenden Browser verhindern kann, dass eine Site innerhalb eines Frames gerendert wird. 

Es ist allerdings möglich, den Schutz pro Ansicht zu deaktivieren oder den genauen Header-Wert zu konfigurieren, der gesendet wird. Die Middleware wird dringend für jede Site empfohlen, deren Seiten nicht von Drittanbietern in einen Frame eingebettet werden müssen oder die dies nur für einen kleinen Teil der Site zulassen muss.



### Quelle: <https://docs.djangoproject.com/en/3.1/topics/security/>