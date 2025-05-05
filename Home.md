
# Bezoz Interstellar Travel Wiki - Buche eine Reise ins Weltall  

## Teammitglieder  
- Product Owner - Helena  
- Scrum Master - Marco   
- Frontend Developer - Felix  
- UX/UI Designer - Tim  
- Content Creator/Copywriter - Elena   

## Probleme und Ziele  

### Probleme:  
- Komplexer Buchungsprozess  
- Fehlende transparente Informationen zu Flügen und Sicherheitsstandards  
- Mangel an exklusiven Angeboten und Vernetzungsmöglichkeiten  
- Fehlende Marketing- und Analyse-Tools  

### Ziel:  
- Einfacher und transparenter Buchungsprozess  
- Exklusivität und Prestige hervorheben  
- Integration von Social Media und Gamification  
- Verbesserung der Marktanalyse- und Marketingtools  

## Lösungen und Verbesserungspotential  
- **Gamification des Buchungsprozesses:** Sterne sammeln für Belohnungen  
- **Social Media Integration:** Teilen von Reiseplänen für bessere Reichweite  
- **Exklusive Mitgliedschaftsprogramme:** Zugang zu exklusiven Events auch auf der Erde  
- **Tools zur Marktanalyse:** Effizientere Auswertung von Kundenwünschen und Trends  
- **Interaktiver Buchungsprozess:** Geführt durch Entertainer oder Fachpersonal  

## Zielgruppe  

### Persona: Max von Hohenstein  
- **Alter:** 45  
- **Beruf:** CEO und Gründer einer großen Tech-Firma  
- **Reisegrund:** Prestige  
- **Merkmale:**  
  - Exklusive Sonderwünsche  
  - Sehr beschäftigt  
  - Golfer und Segler  
  - Verheiratet  

### Motivation:  
- **Exklusivität:** Einzigartiges Erlebnis für wenige Auserwählte  
- **Innovation:** Begeisterung für neue Technologien  
- **Netzwerk:** Kontakt mit anderen hochrangigen Persönlichkeiten  

### Frustrationen:  
- **Komplexität:** Möchte schnellen und einfachen Buchungsprozess  
- **Unsicherheit:** Erwartet vollständige Informationen zu Sicherheit und Abläufen  
- **Mangelnde Unterstützung:** Erfordert erstklassigen Kundenservice  

# Projektdokumentation: Weltraumticket-Buchungsprozess

## BPMN-Diagramme (Signavio)
In diesem Abschnitt findest du Geschäftsprozessmodelle des Buchungssystems in BPMN mit Signavio. Diese Diagramme bieten einen detaillierten Überblick über die Nutzerreise sowie die Backend-Abläufe, insbesondere den Buchungsprozess für Weltraumtickets – vom ersten Ticketkauf bis hin zur Zahlungsabwicklung.

## UI-Mockups
Hier findest du hochaufgelöste UI-Mockups der Weboberfläche des Weltraumbuchungssystems. Die Mockups beinhalten die Landingpage, den gesamten Buchungsprozess sowie den Mitgliederbereich, in dem Nutzer ihre Buchungen verwalten und ihre Reisepläne einsehen können.

## Technische Dokumentation inkl. Coverage Report
Dieser Abschnitt beschreibt die Systemarchitektur, APIs, Datenflüsse und enthält einen Coverage Report, der zeigt, welche Codebereiche getestet wurden. Der Fokus liegt auf der Implementierung des Bezahlprozesses für die Weltraumreise, um sicherzustellen, dass alle Transaktionen sicher und effizient abgewickelt werden.

## Endnutzer-Dokumentation
Ein umfassender Guide für Endnutzer zur Nutzung der Buchungsplattform. Der Guide enthält Screenshots und Hinweise zur Fehlerbehebung, damit Kunden den Buchungsprozess für Weltraumreisen problemlos durchführen können.

## Präsentationsfolien und Demoskript
Dieser Abschnitt enthält die Präsentationsfolien unseres Teams sowie ein Demoskript, das dir ermöglicht, das Szenario der Weltraumticketbuchung vorzuführen und die wichtigsten Features der Plattform zu zeigen.

---

## Noch Fragen offen?
Bitte kontaktiere uns direkt bei weiteren Fragen:

---

# Coding

## Code finden und Dateistruktur verstehen
In diesem Abschnitt erklären wir, wo sich der Code im Repository befindet, wie die Ordnerstruktur aussieht und wie man sich als Entwickler im Projekt zurechtfindet. Der Schwerpunkt liegt auf den Bereichen, die den Bezahlprozess betreffen.

---
## Unser Scope

| Scope       | In Scope                                                                                                                                         | Out of Scope                                                                                                                                                                 |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Anmeldeprozess   | UI/Views, Controller, Client-seitige Logik, Verarbeitung ein- und ausgehender API-Aufrufe  <br> Server-seitige Request-Verarbeitung, Login und Session-Handling | –                                                                                                                                                                             |
| Bezahlprozess    | Implementierung der Zahlungsabwicklung für Weltraumtickets  <br> UI/Views für den Buchungsprozess und Mitgliederbereich                              | –                                                                                                                                                                             |
| Sonstiges        | –                                                                                                                                                | Programm-Container mit Sidebar, aber ohne Inhalt <br> Alle anderen Programmteile, die nicht direkt mit der Buchung und Bezahlung von Weltraumtickets zu tun haben, sind außerhalb des Scopes und höchstens gemockt. |
